# @Transactional과 트랜잭션 전파

- `@Transactional`은 메서드 실행을 `하나의 트랜잭션으로 묶어주는` 선언적 트랜잭션 방식
- Spring AOP 프록시로 동작하므로, 프록시의 제약을 그대로 가짐 — [Spring AOP와 프록시](https://github.com/lcomment/development-recipes/blob/main/Web-Spring/basic/aop.md) 참고
- 트랜잭션 자체의 개념은 [트랜잭션(Transaction)과 ACID](https://github.com/lcomment/development-recipes/blob/main/Computer%20Science/Database/transaction.md) 참고

<br>

## 동작 원리

1. 호출자가 프록시의 메서드를 호출
2. 프록시의 `TransactionInterceptor`가 호출을 가로챔
3. `PlatformTransactionManager`가 전파 속성에 따라 트랜잭션을 `새로 시작하거나 기존 것에 참여`
4. 커넥션을 `ThreadLocal`에 보관 (`TransactionSynchronizationManager`)
5. 실제 메서드 실행
6. 정상 종료면 `커밋`, 롤백 대상 예외면 `롤백`

- 같은 스레드의 Repository들이 같은 트랜잭션을 쓰는 이유는 `4번`에서 보관한 커넥션을 함께 쓰기 때문

### 내부 코드로 보기

> Spring Framework 6.2.8, Hibernate 6.6.15 기준이며, 로그 등 흐름과 관계없는 부분은 생략했다.

#### 1. TransactionInterceptor

```java
public class TransactionInterceptor extends TransactionAspectSupport implements MethodInterceptor, Serializable {
	// 생략

	public Object invoke(MethodInvocation invocation) throws Throwable {
		Class<?> targetClass = (invocation.getThis() != null ? AopUtils.getTargetClass(invocation.getThis()) : null);

		// Adapt to TransactionAspectSupport's invokeWithinTransaction...
		return invokeWithinTransaction(invocation.getMethod(), targetClass, invocation::proceed);
	}
}
```

- 프록시의 인터셉터 체인에서 실행되는 Advice
- `invocation::proceed`(다음 인터셉터 또는 실제 메서드)를 넘겨 트랜잭션 안에서 실행하게 함

#### 2. TransactionAspectSupport

```java
public abstract class TransactionAspectSupport implements BeanFactoryAware, InitializingBean {
	// 생략

	protected Object invokeWithinTransaction(Method method, @Nullable Class<?> targetClass,
			final InvocationCallback invocation) throws Throwable {
		// 생략
			TransactionInfo txInfo = createTransactionIfNecessary(ptm, txAttr, joinpointIdentification);

			Object retVal;
			try {
				// This is an around advice: Invoke the next interceptor in the chain.
				// This will normally result in a target object being invoked.
				retVal = invocation.proceedWithInvocation();
			}
			catch (Throwable ex) {
				// target invocation exception
				completeTransactionAfterThrowing(txInfo, ex);
				throw ex;
			}
			finally {
				cleanupTransactionInfo(txInfo);
			}
			// 생략

			commitTransactionAfterReturning(txInfo);
			return retVal;
		// 생략
	}
}
```

- 트랜잭션 시작 → 실제 메서드 실행 → 커밋 또는 예외 처리로 이어지는 `핵심 흐름`
- `catch`는 메서드 `밖으로 나온 예외`만 볼 수 있음 → 메서드 안에서 잡은 예외는 롤백으로 이어지지 않음

#### 3. JpaTransactionManager와 TransactionSynchronizationManager

```java
public class JpaTransactionManager extends AbstractPlatformTransactionManager
		implements ResourceTransactionManager, BeanFactoryAware, InitializingBean {
	// 생략

	protected void doBegin(Object transaction, TransactionDefinition definition) {
		// 생략
				EntityManager newEm = createEntityManagerForTransaction();
				// 생략
				txObject.setEntityManagerHolder(new EntityManagerHolder(newEm), true);
			// 생략
					TransactionSynchronizationManager.bindResource(getDataSource(), conHolder);
			// 생략
				TransactionSynchronizationManager.bindResource(
						obtainEntityManagerFactory(), txObject.getEntityManagerHolder());
		// 생략
	}
}
```

```java
public abstract class TransactionSynchronizationManager {

	private static final ThreadLocal<Map<Object, Object>> resources =
			new NamedThreadLocal<>("Transactional resources");
	// 생략
}
```

- 트랜잭션을 시작할 때 `EntityManager를 새로 만들고`, 커넥션과 함께 ThreadLocal에 보관
  - 영속성 컨텍스트의 생명주기가 트랜잭션과 같은 이유
  - `다른 스레드로 트랜잭션이 전파되지 않는` 이유

<br>

## 롤백 규칙

| 예외 | 기본 동작 |
| --- | --- |
| `RuntimeException`, `Error` | 롤백 |
| Checked Exception (`IOException` 등) | `커밋` |

```java
public class DefaultTransactionAttribute extends DefaultTransactionDefinition implements TransactionAttribute {
	// 생략

	public boolean rollbackOn(Throwable ex) {
		return (ex instanceof RuntimeException || ex instanceof Error);
	}
}
```

```java
// TransactionAspectSupport
	protected void completeTransactionAfterThrowing(@Nullable TransactionInfo txInfo, Throwable ex) {
		if (txInfo != null && txInfo.getTransactionStatus() != null) {
			// 생략
			if (txInfo.transactionAttribute != null && txInfo.transactionAttribute.rollbackOn(ex)) {
				// 생략
					txInfo.getTransactionManager().rollback(txInfo.getTransactionStatus());
				// 생략
			}
			else {
				// We don't roll back on this exception.
				// Will still roll back if TransactionStatus.isRollbackOnly() is true.
				// 생략
					txInfo.getTransactionManager().commit(txInfo.getTransactionStatus());
				// 생략
			}
		}
	}
```

- 예외가 발생해도 `rollbackOn()`이 `false`면 `commit()`을 호출하는 것을 볼 수 있음
- Checked Exception에도 롤백하려면 `rollbackFor`를 지정

```java
@Transactional(rollbackFor = Exception.class)
public void upload() throws IOException {
    // 생략
}
```

- 메서드 안에서 예외를 `catch하고 다시 던지지 않으면` 프록시는 예외를 알 수 없으므로 커밋됨

> Kotlin은 Checked Exception 처리를 강제하지 않지만 `롤백 규칙은 그대로 적용`된다. `IOException`이 조용히 밖으로 나가면서 커밋될 수 있으니 주의하자.

<br>

## 전파 속성 (Propagation)

: 이미 진행 중인 트랜잭션이 있을 때 어떻게 할지 정하는 속성

| 속성 | 기존 트랜잭션 있음 | 기존 트랜잭션 없음 |
| --- | --- | --- |
| `REQUIRED` (기본값) | 참여 | 새로 시작 |
| `REQUIRES_NEW` | 기존 것을 보류하고 새로 시작 | 새로 시작 |
| `NESTED` | Savepoint를 만들어 중첩 | 새로 시작 |
| `SUPPORTS` | 참여 | 트랜잭션 없이 실행 |
| `NOT_SUPPORTED` | 기존 것을 보류하고 트랜잭션 없이 실행 | 트랜잭션 없이 실행 |
| `MANDATORY` | 참여 | 예외 발생 |
| `NEVER` | 예외 발생 | 트랜잭션 없이 실행 |

### 내부 코드로 보기

```java
public abstract class AbstractPlatformTransactionManager
		implements PlatformTransactionManager, ConfigurableTransactionManager, Serializable {
	// 생략

	private TransactionStatus handleExistingTransaction(
			TransactionDefinition definition, Object transaction, boolean debugEnabled)
			throws TransactionException {
		// 생략

		if (definition.getPropagationBehavior() == TransactionDefinition.PROPAGATION_REQUIRES_NEW) {
			// 생략
			SuspendedResourcesHolder suspendedResources = suspend(transaction);
			try {
				return startTransaction(definition, transaction, false, debugEnabled, suspendedResources);
			}
			// 생략
		}
		// 생략

		// PROPAGATION_REQUIRED, PROPAGATION_SUPPORTS, PROPAGATION_MANDATORY:
		// regular participation in existing transaction.
		// 생략
		boolean newSynchronization = (getTransactionSynchronization() != SYNCHRONIZATION_NEVER);
		return prepareTransactionStatus(definition, transaction, false, newSynchronization, debugEnabled, null);
	}
}
```

- 이미 트랜잭션이 있을 때 호출되는 메서드
- `REQUIRES_NEW`: 기존 트랜잭션을 `suspend()`로 보류하고 `startTransaction()`으로 새로 시작
  - 보류는 ThreadLocal에서 `잠시 떼어두는 것`일 뿐, 기존 커넥션을 풀에 반납하지 않음
- `REQUIRED`: 새로 시작하지 않고 기존 트랜잭션을 그대로 사용
  - `prepareTransactionStatus()`의 세 번째 인자 `false`는 `새 트랜잭션이 아니라는 뜻`

### 물리 트랜잭션과 논리 트랜잭션

- `물리 트랜잭션`: 실제 DB 커넥션에서 시작하고 커밋하는 트랜잭션
- `논리 트랜잭션`: `@Transactional` 메서드마다 생기는 범위

```
REQUIRED      [ 물리 트랜잭션 1 : 외부 논리 + 내부 논리 ]

REQUIRES_NEW  [ 물리 트랜잭션 1 : 외부 ] ─ 보류 ─ [ 이어서 진행 ]
                                   [ 물리 트랜잭션 2 : 내부 ]
```

### REQUIRED: 내부 예외를 잡아도 전체가 롤백된다

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final PointService pointService;

    @Transactional
    public void order() {
        // 주문 저장 생략

        try {
            pointService.accumulate();  // @Transactional(REQUIRED), RuntimeException 발생
        } catch (RuntimeException e) {
            log.warn("포인트 적립 실패", e);
        }
    }  // 커밋 시점에 UnexpectedRollbackException 발생
}
```

- 내부 프록시가 예외를 보고 물리 트랜잭션에 `rollback-only` 표시를 남김
- 외부에서 예외를 잡아도 표시는 그대로이므로, 커밋하려는 순간 `UnexpectedRollbackException`이 발생하고 `주문까지 롤백`됨
- 포인트 적립이 실패해도 주문을 살리려면 트랜잭션을 분리해야 함

```java
// AbstractPlatformTransactionManager
	private void processRollback(DefaultTransactionStatus status, boolean unexpected) {
		// 생략
				else if (status.isNewTransaction()) {
					// 생략
					doRollback(status);
				}
				else {
					// Participating in larger transaction
					if (status.hasTransaction()) {
						if (status.isLocalRollbackOnly() || isGlobalRollbackOnParticipationFailure()) {
							// 생략
							doSetRollbackOnly(status);
						}
						// 생략
					}
					// 생략
				}
		// 생략
	}

	private void processCommit(DefaultTransactionStatus status) throws TransactionException {
		// 생략
				else if (status.isNewTransaction()) {
					// 생략
					unexpectedRollback = status.isGlobalRollbackOnly();
					// 생략
					doCommit(status);
				}
				// 생략
				if (unexpectedRollback) {
					throw new UnexpectedRollbackException(
							"Transaction silently rolled back because it has been marked as rollback-only");
				}
		// 생략
	}
```

1. 내부 메서드는 트랜잭션을 시작한 쪽이 아니므로(`isNewTransaction() == false`) 직접 롤백하지 못하고 `doSetRollbackOnly()`로 표시만 남김
2. 외부 메서드가 정상 종료되어 `processCommit()` 실행
3. `doCommit()`을 호출하지만, Hibernate는 rollback-only 표시를 보고 `커밋 대신 롤백`
4. Spring이 이를 알리기 위해 `UnexpectedRollbackException`을 던짐

### REQUIRES_NEW: 커넥션을 하나 더 쓴다

- 독립된 물리 트랜잭션이므로 내부가 롤백돼도 외부는 커밋할 수 있음
  - 단, 내부에서 던진 예외를 외부에서 잡지 않으면 외부도 롤백됨
- 반대로 외부가 롤백돼도 `이미 커밋된 내부는 되돌릴 수 없음`
- 외부 트랜잭션이 커넥션을 쥔 채로 새 커넥션을 요청하므로 `커넥션 풀 데드락`이 생길 수 있음
  - 모든 스레드가 첫 번째 커넥션을 쥐고 두 번째 커넥션을 기다리는 상황
  - Spring 문서는 풀 크기를 `동시 스레드 수보다 최소 1 이상 크게` 잡지 못한다면 쓰지 말라고 안내

```
데드락을 피하는 최소 풀 크기 = 스레드 수 × (작업 하나가 동시에 쓰는 커넥션 수 - 1) + 1
```

- HikariCP가 안내하는 공식으로, `최적값이 아니라 데드락을 피하기 위한 최솟값`
- 예: 스레드 8개가 커넥션을 3개씩 쓰면 `8 × (3 - 1) + 1 = 17`

### NESTED: JPA에서는 쓰기 어렵다

- 하나의 물리 트랜잭션 안에서 JDBC `Savepoint`까지만 부분 롤백
- JPA에서는 이미 트랜잭션이 있을 때 `NestedTransactionNotSupportedException` 발생
  - Savepoint는 JDBC 커넥션에만 적용되고, 영속성 컨텍스트의 엔티티는 되돌아가지 않음

```java
// JpaTransactionManager의 내부 클래스 JpaTransactionObject
		private SavepointManager getSavepointManager() {
			// 생략
			SavepointManager savepointManager = getEntityManagerHolder().getSavepointManager();
			if (savepointManager == null) {
				throw new NestedTransactionNotSupportedException(
						"JpaDialect does not support savepoints - check your JPA provider's capabilities");
			}
			return savepointManager;
		}
```

- Hibernate용 구현인 `HibernateJpaDialect`가 `SavepointManager`를 제공하지 않아 예외가 발생

> `JpaTransactionManager`의 Javadoc에는 `nestedTransactionAllowed`의 기본값이 `false`라고 적혀 있지만, 실제 생성자는 `setNestedTransactionAllowed(true)`를 호출한다. 그래서 이 설정이 아니라 위 코드에서 막힌다.

<br>

## readOnly = true

- 조회 전용이라는 `힌트`로, 쓰기를 반드시 막아준다는 보장은 아님
- JPA(Hibernate)를 쓸 때의 효과
  - 자동 플러시를 하지 않아 `더티 체킹 비용이 줄어듦`
  - 엔티티를 수정해도 DB에 반영되지 않음

```java
public class HibernateJpaDialect extends DefaultJpaDialect {
	// 생략

	protected FlushMode prepareFlushMode(Session session, boolean readOnly) throws PersistenceException {
		FlushMode flushMode = session.getHibernateFlushMode();
		if (readOnly) {
			// We should suppress flushing for a read-only transaction.
			if (!flushMode.equals(FlushMode.MANUAL)) {
				session.setHibernateFlushMode(FlushMode.MANUAL);
				return flushMode;
			}
		}
		// 생략
	}
}
```

- 플러시 모드를 `MANUAL`로 바꾸므로, `em.flush()`를 직접 호출하지 않는 한 플러시가 일어나지 않음
- 트랜잭션이 EntityManager를 새로 만든 경우에는 `session.setDefaultReadOnly(true)`도 호출해, 조회한 엔티티의 `스냅샷을 유지하지 않음`
- Reader/Writer DB를 나눠 쓴다면 라우팅 기준으로도 활용

```java
@Service
@Transactional(readOnly = true)  // 클래스 기본값
public class MemberService {

    public Member find(final Long id) { /* 생략 */ }

    @Transactional                   // 쓰기 메서드만 덮어씀
    public void changeName(final Long id, final String name) { /* 생략 */ }
}
```

<br>

## 비동기와 트랜잭션

- 트랜잭션은 ThreadLocal에 묶여 있으므로 `다른 스레드로 전파되지 않음`

| 트랜잭션 안에서 호출한 것 | 결과 |
| --- | --- |
| `@Async` 메서드 | 호출된 쪽은 트랜잭션 없음 |
| `@Async` + `@Transactional` 메서드 | 호출한 쪽과 `별개의 트랜잭션` |
| `CompletableFuture`에서 다른 빈의 `@Transactional` 메서드 | 호출한 쪽과 `별개의 트랜잭션` |

- 비동기 작업은 호출한 쪽이 `커밋하기 전에 실행될 수 있음`
  - 방금 저장한 데이터를 조회하지 못하는 문제가 생김
  - 커밋 이후에 실행해야 한다면 `@TransactionalEventListener`(기본값 `AFTER_COMMIT`)를 활용
- `@TransactionalEventListener` 사용 시 주의할 점
  - 진행 중인 트랜잭션이 없으면 `리스너가 호출되지 않음` (`fallbackExecution = true`로 변경 가능)
  - `AFTER_COMMIT` 리스너에서 DB에 쓰면 이미 끝난 트랜잭션에 참여하게 되어 `커밋되지 않음`
    - 쓰기가 필요하면 `REQUIRES_NEW`로 새 트랜잭션을 시작
- 커밋과 이벤트 발행 사이에 서버가 죽으면 이벤트는 유실됨
  - 유실되면 안 되는 이벤트라면 Transactional Outbox 패턴을 고려

<br>

## 자주 하는 실수

- 같은 클래스 안에서 `@Transactional` 메서드 호출 → 트랜잭션이 시작되지 않음
- `private` 메서드에 선언 → 적용되지 않음
  - Spring 6.0부터 클래스 기반 프록시는 `protected`, `package-private` 메서드도 지원
  - 인터페이스 기반 프록시는 인터페이스에 정의된 `public` 메서드만 가능
- 트랜잭션 안에서 `외부 API 호출` → 응답을 기다리는 동안 커넥션을 계속 점유
  - 외부 API가 느려지면 커넥션 풀이 고갈될 수 있으므로 트랜잭션 밖으로 분리

---

### 참고자료

- [Spring Framework - Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [Spring Framework - Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)
- [Spring Framework - Rolling Back a Declarative Transaction](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)
- [Spring Framework - Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
- [Spring Javadoc - TransactionalEventListener](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/event/TransactionalEventListener.html)
- [Spring Javadoc - JpaTransactionManager](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/orm/jpa/JpaTransactionManager.html)
- Spring Framework 6.2.8 소스 코드
  - [TransactionInterceptor](https://github.com/spring-projects/spring-framework/blob/v6.2.8/spring-tx/src/main/java/org/springframework/transaction/interceptor/TransactionInterceptor.java)
  - [TransactionAspectSupport](https://github.com/spring-projects/spring-framework/blob/v6.2.8/spring-tx/src/main/java/org/springframework/transaction/interceptor/TransactionAspectSupport.java)
  - [AbstractPlatformTransactionManager](https://github.com/spring-projects/spring-framework/blob/v6.2.8/spring-tx/src/main/java/org/springframework/transaction/support/AbstractPlatformTransactionManager.java)
  - [JpaTransactionManager](https://github.com/spring-projects/spring-framework/blob/v6.2.8/spring-orm/src/main/java/org/springframework/orm/jpa/JpaTransactionManager.java)
  - [HibernateJpaDialect](https://github.com/spring-projects/spring-framework/blob/v6.2.8/spring-orm/src/main/java/org/springframework/orm/jpa/vendor/HibernateJpaDialect.java)
- [Hibernate 6.6.15 소스 코드 - JdbcResourceLocalTransactionCoordinatorImpl](https://github.com/hibernate/hibernate-orm/blob/6.6.15/hibernate-core/src/main/java/org/hibernate/resource/transaction/backend/jdbc/internal/JdbcResourceLocalTransactionCoordinatorImpl.java)
- [HikariCP - About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)
