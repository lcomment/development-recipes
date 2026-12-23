# Spring Data JPA의 동작 원리

- `인터페이스만 선언해도` 구현체를 만들어 주는 Spring Data 프로젝트의 JPA 모듈
- JPA를 대체하는 것이 아니라 `EntityManager`를 감싸서 반복 코드를 줄여줌
- 영속성 컨텍스트의 동작은 그대로이므로 [영속성 컨텍스트](https://github.com/lcomment/development-recipes/blob/main/Web-Spring/Jpa/영속성_컨텍스트.md)를 먼저 이해하는 편이 좋음

```java
public interface MemberRepository extends JpaRepository<Member, Long> {

    List<Member> findByNameAndAgeGreaterThan(String name, int age);
}
```

- 구현 클래스가 없는데도 동작하는 이유는 `프록시` 때문

| 호출한 메서드 | 실제로 처리하는 곳 |
| --- | --- |
| `save()`, `findById()` 등 기본 메서드 | `SimpleJpaRepository` |
| `findByName()` 등 직접 선언한 메서드 | `RepositoryQuery` (메서드 이름이나 `@Query`로 생성) |
| 직접 구현한 메서드 | 사용자가 만든 `Impl` 클래스 |

<br>

## 내부 코드로 보는 동작 과정

> Spring Data Commons 3.5.0, Spring Data JPA 3.5.0 기준이며, 로그 등 흐름과 관계없는 부분은 생략했다.

### 1. RepositoryFactoryBeanSupport: Repository를 빈으로 등록

```java
public abstract class RepositoryFactoryBeanSupport<T extends Repository<S, ID>, S, ID>
		// 생략

	public void afterPropertiesSet() {

		this.factory = createRepositoryFactory();
		// 생략
		this.repository = Lazy.of(() -> this.factory.getRepository(repositoryInterface, repositoryFragmentsToUse));
		// 생략
		if (!lazyInit) {
			this.repository.get();
		}
	}

	public T getObject() {
		return this.repository.get();
	}
}
```

- Repository 인터페이스마다 `FactoryBean`이 하나씩 등록됨
- 주입받는 객체는 `getObject()`가 반환하는 프록시
- 지연 초기화가 아니면 `애플리케이션 시작 시점에` 프록시를 생성

### 2. RepositoryFactorySupport: 프록시 생성

```java
public abstract class RepositoryFactorySupport
		// 생략

	public <T> T getRepository(Class<T> repositoryInterface, RepositoryFragments fragments) {
		// 생략
		Object target = getTargetRepository(information);
		// 생략

		// Create proxy
		// 생략
		ProxyFactory result = new ProxyFactory();
		result.setTarget(target);
		result.setInterfaces(repositoryInterface, Repository.class, TransactionalProxy.class);
		// 생략
		result.addAdvice(new QueryExecutorMethodInterceptor(information, getProjectionFactory(), queryLookupStrategy,
				namedQueries, queryPostProcessors, methodInvocationListeners));

		result.addAdvice(
				new ImplementationMethodExecutionInterceptor(information, compositionToUse, methodInvocationListeners));

		T repository = (T) result.getProxy(classLoader);
		// 생략
		return repository;
	}
}
```

- Spring AOP의 `ProxyFactory`를 그대로 사용 — [Spring AOP와 프록시](https://github.com/lcomment/development-recipes/blob/main/Web-Spring/basic/aop.md) 참고
- 두 인터셉터가 순서대로 호출을 처리
  - `QueryExecutorMethodInterceptor`: 직접 선언한 쿼리 메서드
  - `ImplementationMethodExecutionInterceptor`: 기본 메서드와 직접 구현한 메서드

### 3. JpaRepositoryFactory: 기본 구현체 선택

```java
public class JpaRepositoryFactory extends RepositoryFactorySupport {
	// 생략

	protected Class<?> getRepositoryBaseClass(RepositoryMetadata metadata) {
		return SimpleJpaRepository.class;
	}
}
```

- 2번의 `target`이 되는 클래스

### 4. QueryExecutorMethodInterceptor: 쿼리 메서드 실행

```java
class QueryExecutorMethodInterceptor implements MethodInterceptor {

	private final RepositoryInformation repositoryInformation;
	private final Map<Method, RepositoryQuery> queries;
	// 생략

	private Object doInvoke(MethodInvocation invocation) throws Throwable {

		Method method = invocation.getMethod();

		if (hasQueryFor(method)) {
			// 생략
			return invocationMetadata.invoke(repositoryInformation.getRepositoryInterface(), invocationMulticaster,
					invocation.getArguments());
		}

		return invocation.proceed();
	}
}
```

- `queries`는 프록시를 만들 때 `모든 쿼리 메서드를 미리 분석해` 채워 둔 Map
  - 메서드 이름에 없는 필드를 쓰면 호출할 때가 아니라 `시작할 때 실패`하는 이유
- 쿼리 메서드가 아니면 `proceed()`로 다음 인터셉터에 넘김

<br>

## 쿼리 메서드가 쿼리로 바뀌는 과정

### 1. 어떤 쿼리를 쓸지 결정

```java
public final class JpaQueryLookupStrategy {
	// 생략

	private static class CreateIfNotFoundQueryLookupStrategy extends AbstractQueryLookupStrategy {
		// 생략

		protected RepositoryQuery resolveQuery(JpaQueryMethod method, QueryRewriter queryRewriter, EntityManager em,
				NamedQueries namedQueries) {

			RepositoryQuery lookupQuery = lookupStrategy.resolveQuery(method, queryRewriter, em, namedQueries);

			if (lookupQuery != NO_QUERY) {
				return lookupQuery;
			}

			return createStrategy.resolveQuery(method, queryRewriter, em, namedQueries);
		}
	}
}
```

- 기본 전략은 `CREATE_IF_NOT_FOUND`
- `@Query`나 Named Query처럼 `선언된 쿼리를 먼저 찾고`, 없으면 메서드 이름으로 생성

### 2. 메서드 이름 해석

```java
public class PartTree implements Streamable<OrPart> {
	// 생략
	private static final String QUERY_PATTERN = "find|read|get|query|search|stream";
	private static final String COUNT_PATTERN = "count";
	private static final String EXISTS_PATTERN = "exists";
	private static final String DELETE_PATTERN = "delete|remove";
	// 생략
}
```

- 메서드 이름을 `By` 기준으로 나눔
  - 앞부분(Subject): 조회, 개수, 존재 여부, 삭제 중 무엇인지
  - 뒷부분(Predicate): 조건. `And`, `Or`로 나눠 엔티티의 필드와 연결
- `find`, `read`, `get`은 이름만 다르고 `동작은 같음`
- 조건이 3개를 넘어가면 이름이 길어져 읽기 어려우므로 `@Query`나 QueryDSL을 사용하는 편이 좋음

<br>

## SimpleJpaRepository와 트랜잭션

```java
@Repository
@Transactional(readOnly = true)
public class SimpleJpaRepository<T, ID> implements JpaRepositoryImplementation<T, ID> {
	// 생략

	@Transactional
	// 생략
	public <S extends T> S save(S entity) {
		// 생략
	}
}
```

- 클래스에는 `readOnly = true`, 쓰기 메서드에는 `@Transactional`이 선언되어 있음
- Service에 `@Transactional`이 없어도 `save()`가 동작하는 이유
  - 단, 호출할 때마다 `트랜잭션이 따로` 열리고 닫힘
  - 조회한 엔티티가 바로 준영속 상태가 되므로 더티 체킹이 동작하지 않음
- 여러 작업을 하나로 묶으려면 `Service에 트랜잭션을 선언`해야 함
- 직접 선언한 쿼리 메서드에는 이 설정이 적용되지 않음
  - `@Modifying` 쿼리는 `@Transactional`을 직접 선언하거나 Service의 트랜잭션 안에서 호출

<br>

## 직접 구현한 메서드 추가하기

```java
public interface MemberQueryRepository {
    List<Member> search(MemberSearchCondition condition);
}

public class MemberQueryRepositoryImpl implements MemberQueryRepository {
    // QueryDSL 등으로 구현
}

public interface MemberRepository extends JpaRepository<Member, Long>, MemberQueryRepository {
}
```

- `인터페이스 이름 + Impl`이라는 규칙으로 구현체를 찾음
- 찾은 구현체는 `SimpleJpaRepository`와 함께 프록시 뒤에 조합됨

---

### 참고자료

- [Spring Data JPA - Transactionality](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html)
- [Spring Data JPA - JPA Query Methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [Spring Data Commons - Defining Query Methods](https://docs.spring.io/spring-data/commons/reference/repositories/query-methods-details.html)
- [Spring Data Commons - Custom Repository Implementations](https://docs.spring.io/spring-data/commons/reference/repositories/custom-implementations.html)
- Spring Data 3.5.0 소스 코드
  - [RepositoryFactoryBeanSupport](https://github.com/spring-projects/spring-data-commons/blob/3.5.0/src/main/java/org/springframework/data/repository/core/support/RepositoryFactoryBeanSupport.java)
  - [RepositoryFactorySupport](https://github.com/spring-projects/spring-data-commons/blob/3.5.0/src/main/java/org/springframework/data/repository/core/support/RepositoryFactorySupport.java)
  - [QueryExecutorMethodInterceptor](https://github.com/spring-projects/spring-data-commons/blob/3.5.0/src/main/java/org/springframework/data/repository/core/support/QueryExecutorMethodInterceptor.java)
  - [PartTree](https://github.com/spring-projects/spring-data-commons/blob/3.5.0/src/main/java/org/springframework/data/repository/query/parser/PartTree.java)
  - [JpaRepositoryFactory](https://github.com/spring-projects/spring-data-jpa/blob/3.5.0/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/support/JpaRepositoryFactory.java)
  - [JpaQueryLookupStrategy](https://github.com/spring-projects/spring-data-jpa/blob/3.5.0/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/query/JpaQueryLookupStrategy.java)
  - [SimpleJpaRepository](https://github.com/spring-projects/spring-data-jpa/blob/3.5.0/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/support/SimpleJpaRepository.java)
