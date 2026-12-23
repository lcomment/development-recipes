# N+1 문제

: 목록을 조회하는 쿼리 `1번`에 더해, 조회된 N건의 연관 데이터를 가져오는 쿼리가 `N번` 추가로 실행되는 문제

- 객체는 참조로 연관 객체에 바로 접근하지만, RDB는 `쿼리를 실행해야만` 연관 데이터를 가져올 수 있어서 발생
- 데이터가 적은 개발 환경에서는 잘 드러나지 않고, `운영 데이터가 쌓이면서` 느려지는 경우가 많음

<br>

## 발생하는 상황

```java
@Entity
public class Team {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @OneToMany(mappedBy = "team")  // 기본값 LAZY
    private List<Member> members = new ArrayList<>();
}
```

```java
final List<Team> teams = teamRepository.findAll();  // 쿼리 1번

for (final Team team : teams) {
    team.getMembers().size();                       // 팀마다 쿼리 1번 → N번
}
```

```sql
SELECT * FROM team;
SELECT * FROM member WHERE team_id = 1;
SELECT * FROM member WHERE team_id = 2;
SELECT * FROM member WHERE team_id = 3;
-- 팀 수만큼 반복
```

### 내부 코드로 보는 추가 쿼리 발생 지점

> Hibernate 6.6.15 기준이며, 로그 등 흐름과 관계없는 부분은 생략했다.

- `LAZY` 컬렉션에는 우리가 선언한 `ArrayList`가 아니라 Hibernate의 `PersistentBag`이 들어감

```java
public class PersistentBag<E> extends AbstractPersistentCollection<E> implements List<E> {
	// 생략

	public Iterator<E> iterator() {
		read();
		return new IteratorProxy<>( bag.iterator() );
	}
}
```

```java
public abstract class AbstractPersistentCollection<E> implements Serializable, PersistentCollection<E> {
	// 생략

	protected final void read() {
		initialize( false );
	}

	protected final void initialize(final boolean writing) {
		if ( !initialized ) {
			withTemporarySessionIfNeeded(
					() -> {
						session.initializeCollection( this, writing );
						return null;
					}
			);
		}
	}
}
```

```java
public class DefaultInitializeCollectionEventListener implements InitializeCollectionEventListener {
	// 생략

	public void onInitializeCollection(InitializeCollectionEvent event) throws HibernateException {
		// 생략
			final boolean foundInCache = initializeCollectionFromCache( loadedKey, loadedPersister, collection, source );
			if ( foundInCache ) {
				// 생략
			}
			else {
				// 생략
				loadedPersister.initialize( loadedKey, source );
				// 생략
			}
		// 생략
	}
}
```

1. 컬렉션의 내용을 처음 읽으면 `read()` → `initialize()` 호출
   - 위 예시의 `size()`도 내부에서 `read()`를 호출
2. 아직 초기화되지 않았으면 세션에 초기화를 요청
3. 2차 캐시에 없으면 `loadedPersister.initialize()`가 `SELECT 실행`

- `loadedKey`는 컬렉션 하나의 키(팀 식별자)
- 컬렉션마다 `각자 초기화`되므로, 팀이 N개면 이 과정이 N번 반복됨

### EAGER로 바꾸면 해결될까?

- 해결되지 않고, `발생 시점만 앞당겨짐`
- JPQL은 작성한 그대로 SQL로 바뀌고, 그 뒤에 EAGER 연관관계를 채우려고 추가 쿼리를 실행하기 때문
- EAGER는 연관 데이터가 필요 없는 조회에서도 항상 실행되므로 `LAZY를 기본으로` 두는 편이 좋음

| 연관관계 | 기본 로딩 전략 |
| --- | --- |
| `@OneToMany`, `@ManyToMany` | LAZY |
| `@ManyToOne`, `@OneToOne` | `EAGER` → LAZY로 직접 지정 |

<br>

## 해결 방법

### 1. Fetch Join

```java
@Query("select t from Team t left join fetch t.members")
List<Team> findAllWithMembers();
```

- 연관 엔티티를 `JOIN으로 한 번에` 조회
- `join fetch`는 INNER JOIN이라 팀원이 없는 팀은 빠짐 → 포함하려면 `left join fetch`
- 컬렉션을 조인하면 팀이 팀원 수만큼 중복될 수 있음
  - Hibernate 6부터는 중복된 엔티티를 자동으로 제거
  - Hibernate 5 이하는 `select distinct t` 필요

### 2. @EntityGraph

```java
@EntityGraph(attributePaths = "members")
List<Team> findAll();
```

- JPQL 없이 함께 조회할 연관관계를 지정
- `LEFT OUTER JOIN`으로 실행

### 3. Batch Size

```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100
```

```sql
SELECT * FROM team;
SELECT * FROM member WHERE team_id IN (1, 2, 3, ..., 100);
```

- 연관 데이터를 `IN 절로 묶어서` 조회
- 추가 쿼리가 `N번에서 (N / 배치 크기)번`으로 줄어듦 (올림)
  - N+1을 없애는 것이 아니라 완화하는 방식
- 특정 연관관계에만 적용하려면 `@BatchSize(size = 100)`

```java
public abstract class AbstractCollectionBatchLoader implements CollectionBatchLoader {
	// 생략

	public PersistentCollection<?> load(Object key, SharedSessionContractImplementor session) {
		// 생략
		final Object[] keys = resolveKeysToInitialize( key, session );

		if ( hasSingleId( keys ) ) {
			return singleKeyLoader.load( key, session );
		}

		initializeKeys( key, keys, session );
		// 생략
	}
}
```

- 컬렉션 하나를 초기화할 때, 영속성 컨텍스트에 있는 `아직 초기화되지 않은 다른 컬렉션의 키`까지 모아 함께 조회
- 그래서 다음 팀의 `getMembers()`를 읽을 때는 이미 초기화되어 있어 쿼리가 나가지 않음

### 4. Subselect Fetching

```java
@OneToMany(mappedBy = "team")
@Fetch(FetchMode.SUBSELECT)
private List<Member> members = new ArrayList<>();
```

- 처음 실행한 쿼리를 `서브쿼리로 다시 사용`해 연관 데이터를 한 번에 조회 → 추가 쿼리 1번
- Hibernate 전용 기능이고, 처음 쿼리가 무거우면 `같은 비용을 두 번` 치르게 됨

### 5. DTO로 직접 조회

- 화면에 필요한 컬럼만 JPQL이나 QueryDSL로 조회
- 엔티티가 아니므로 지연 로딩 자체가 없음
- 수정하지 않는 `조회 전용 기능`에 적합

<br>

## Fetch Join의 한계

### 컬렉션 Fetch Join과 페이징을 함께 쓰면 안 된다

- JOIN 결과는 팀이 아니라 `팀원 기준으로 행이 늘어나므로` DB에서 LIMIT을 걸 수 없음
- Hibernate는 조인 결과를 `모두 읽어온 뒤 메모리에서 페이징`하고 경고 로그를 남김
  - 데이터가 많으면 OOM으로 이어질 수 있음
  - `hibernate.query.fail_on_pagination_over_collection_fetch=true`로 두면 경고 대신 예외가 발생해 미리 발견할 수 있음

```java
public class QuerySqmImpl<R>
		extends AbstractSqmSelectionQuery<R>
		implements SqmQueryImplementor<R>, InterpretationsKeySource, DomainQueryExecutionContext {
	// 생략

	protected DomainQueryExecutionContext executionContextForDoList(
			boolean containsCollectionFetches, boolean hasLimit, boolean needsDistinct) {
		// 생략
		if ( hasLimit && containsCollectionFetches ) {
			errorOrLogForPaginationWithCollectionFetch();

			originalQueryOptions = getQueryOptions();
			normalizedQueryOptions = needsDistinct
					? omitSqlQueryOptionsWithUniqueSemanticFilter( originalQueryOptions, true, false )
					: omitSqlQueryOptions( originalQueryOptions, true, false );
		}
		// 생략
	}

	private List<R> handleDistinct(boolean hasLimit, SqmSelectStatement<?> statement, List<R> list) {
		// 생략
				final int toIndex = max != -1 ? first + max : resultSize;
				return list.subList( first, Math.min( toIndex, resultSize ) );
		// 생략
	}
}
```

1. 페이징과 컬렉션 Fetch Join이 함께 있으면 경고 로그를 남기거나, 설정에 따라 예외 발생
2. `omitSqlQueryOptions()`의 두 번째 인자 `true`(omitLimit)로 `SQL에서 LIMIT을 제거`
3. 전체 결과를 조회한 뒤 `subList()`로 잘라서 반환

- 해결: 루트 엔티티만 페이징하고, 컬렉션은 `Batch Size`로 조회
- `@ManyToOne`, `@OneToOne`은 행이 늘어나지 않으므로 함께 써도 됨

### 컬렉션 여러 개를 Fetch Join하기 어렵다

- `List` 컬렉션 두 개 이상을 Fetch Join하면 `MultipleBagFetchException` 발생
- `Set`으로 바꾸면 예외는 사라지지만, `카테시안 곱`으로 행이 늘어나는 문제는 그대로
- 해결: 하나만 Fetch Join하고 나머지는 Batch Size로 조회

<br>

## 어떤 방법을 고를까

| 상황 | 방법 |
| --- | --- |
| `@ManyToOne`, `@OneToOne` | Fetch Join |
| 컬렉션 1개, 페이징 없음 | Fetch Join |
| 컬렉션 + 페이징 | Batch Size |
| 컬렉션 여러 개 | Fetch Join 1개 + Batch Size |
| 조회 전용 화면, 필요한 컬럼이 적음 | DTO 직접 조회 |

- `default_batch_fetch_size`를 전역으로 설정해 두고, 필요한 곳에 Fetch Join을 추가하는 조합이 무난함

<br>

## 지연 로딩이 동작하지 않는 @OneToOne

- 양방향 `@OneToOne`에서 `외래 키가 없는 쪽`을 조회하면, LAZY로 지정해도 바로 조회됨
- 자기 테이블에 외래 키가 없어서 상대가 `존재하는지 알 수 없기` 때문
  - 없으면 `null`, 있으면 프록시를 넣어야 하므로 조회해서 확인해야 함
- 목록으로 조회하면 여기서도 N+1이 발생
- 해결
  - `@MapsId`를 사용한 단방향 매핑 (Hibernate 문서 권장)
  - 양방향이 꼭 필요하면 Fetch Join으로 함께 조회하거나, Hibernate의 바이트코드 향상(bytecode enhancement) 적용

<br>

## 발견하는 방법

- 개발 환경에서 SQL 로그 확인 (`logging.level.org.hibernate.SQL=debug`)
- `hibernate.generate_statistics=true`로 실행된 쿼리 수 확인
- 테스트에서 쿼리 수를 검증하거나, APM의 Trace에서 `같은 쿼리가 반복되는지` 확인

---

### 참고자료

- Web
  - [Hibernate 6.6 - Association Fetching](https://docs.hibernate.org/orm/6.6/introduction/html_single/#association-fetching)
  - [Hibernate 6.6 - Batch Fetching and Subselect Fetching](https://docs.hibernate.org/orm/6.6/introduction/html_single/#batch-subselect-fetch)
  - [Hibernate 6.6 - Fetching](https://docs.hibernate.org/orm/6.6/userguide/html_single/#fetching)
  - [Hibernate 6.6 - fail_on_pagination_over_collection_fetch](https://docs.hibernate.org/orm/6.6/userguide/html_single/#settings-hibernate.query.fail_on_pagination_over_collection_fetch)
  - [Hibernate 6.6 Javadoc - MultipleBagFetchException](https://docs.hibernate.org/orm/6.6/javadocs/org/hibernate/loader/MultipleBagFetchException.html)
  - [Hibernate 6.0 Migration Guide - DISTINCT](https://docs.hibernate.org/orm/6.0/migration-guide/#query-sqm-distinct)
  - [Jakarta Persistence 3.1 Specification](https://jakarta.ee/specifications/persistence/3.1/jakarta-persistence-spec-3.1)
  - [Spring Data JPA - Query Methods (EntityGraph)](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
  - Hibernate 6.6.15 소스 코드
    - [PersistentBag](https://github.com/hibernate/hibernate-orm/blob/6.6.15/hibernate-core/src/main/java/org/hibernate/collection/spi/PersistentBag.java)
    - [AbstractPersistentCollection](https://github.com/hibernate/hibernate-orm/blob/6.6.15/hibernate-core/src/main/java/org/hibernate/collection/spi/AbstractPersistentCollection.java)
    - [DefaultInitializeCollectionEventListener](https://github.com/hibernate/hibernate-orm/blob/6.6.15/hibernate-core/src/main/java/org/hibernate/event/internal/DefaultInitializeCollectionEventListener.java)
    - [AbstractCollectionBatchLoader](https://github.com/hibernate/hibernate-orm/blob/6.6.15/hibernate-core/src/main/java/org/hibernate/loader/ast/internal/AbstractCollectionBatchLoader.java)
    - [QuerySqmImpl](https://github.com/hibernate/hibernate-orm/blob/6.6.15/hibernate-core/src/main/java/org/hibernate/query/sqm/internal/QuerySqmImpl.java)
- Book
  - [자바 ORM 표준 JPA, 김영한](http://www.yes24.com/Product/Goods/90439472)
