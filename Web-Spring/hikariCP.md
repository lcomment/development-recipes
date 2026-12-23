# HikariCP와 커넥션 풀

- `커넥션 풀`: DB 커넥션을 미리 만들어 두고 `빌려 쓰고 반납하는` 방식
  - 커넥션을 새로 만들려면 TCP 연결, 인증 등이 필요해 비용이 큼
  - DB에 동시에 연결되는 커넥션 수를 제한하는 역할도 함
- `HikariCP`: Spring Boot가 가장 먼저 선택하는 커넥션 풀 구현체

<br>

## 동작 흐름

1. 스레드가 `getConnection()` 호출
2. 놀고 있는 커넥션이 있으면 바로 반환
3. 없으면 `connectionTimeout`(기본 30초)까지 대기
4. 사용 후 `close()`를 호출하면 연결을 끊지 않고 `풀에 반납`
5. 시간 안에 얻지 못하면 예외 발생

<br>

## 내부 코드로 보는 동작 과정

> HikariCP 6.3.0 기준이며, 로그 등 흐름과 관계없는 부분은 생략했다.

### 1. HikariPool: 커넥션 빌리기

```java
public final class HikariPool extends PoolBase implements HikariPoolMXBean, IBagStateListener
{
   // 생략

   public Connection getConnection(final long hardTimeout) throws SQLException
   {
      // 생략
         do {
            var poolEntry = connectionBag.borrow(timeout, MILLISECONDS);
            if (poolEntry == null) {
               break; // We timed out... break and throw exception
            }

            final var now = currentTime();
            if (poolEntry.isMarkedEvicted() || (elapsedMillis(poolEntry.lastAccessed, now) > aliveBypassWindowMs && isConnectionDead(poolEntry.connection))) {
               closeConnection(poolEntry, poolEntry.isMarkedEvicted() ? EVICTED_CONNECTION_MESSAGE : DEAD_CONNECTION_MESSAGE);
               timeout = hardTimeout - elapsedMillis(startTime);
            }
            else {
               // 생략
               return poolEntry.createProxyConnection(leakTaskFactory.schedule(poolEntry));
            }
         } while (timeout > 0L);

         metricsTracker.recordBorrowTimeoutStats(startTime);
         throw createTimeoutException(startTime);
      // 생략
   }
}
```

- 빌리기 전에 `죽은 커넥션인지 확인`하고, 죽었으면 버린 뒤 다시 시도
  - 단, 마지막 사용 후 `500ms`(`aliveBypassWindowMs`)가 지나지 않았으면 확인을 생략해 비용을 줄임
- 실제 커넥션이 아니라 `ProxyConnection`을 반환

### 2. ConcurrentBag: 락 없이 커넥션 찾기

```java
public class ConcurrentBag<T extends IConcurrentBagEntry> implements AutoCloseable
{
   // 생략

   public T borrow(long timeout, final TimeUnit timeUnit) throws InterruptedException
   {
      // Try the thread-local list first
      final var list = threadLocalList.get();
      for (var i = list.size() - 1; i >= 0; i--) {
         final var entry = list.remove(i);
         // 생략
         if (bagEntry != null && bagEntry.compareAndSet(STATE_NOT_IN_USE, STATE_IN_USE)) {
            return bagEntry;
         }
      }

      // Otherwise, scan the shared list ... then poll the handoff queue
      final var waiting = waiters.incrementAndGet();
      try {
         for (T bagEntry : sharedList) {
            if (bagEntry.compareAndSet(STATE_NOT_IN_USE, STATE_IN_USE)) {
               // 생략
               return bagEntry;
            }
         }

         listener.addBagItem(waiting);

         timeout = timeUnit.toNanos(timeout);
         do {
            final var start = currentTime();
            final T bagEntry = handoffQueue.poll(timeout, NANOSECONDS);
            if (bagEntry == null || bagEntry.compareAndSet(STATE_NOT_IN_USE, STATE_IN_USE)) {
               return bagEntry;
            }

            timeout -= elapsedNanos(start);
         } while (timeout > 10_000);

         return null;
      }
      // 생략
   }
}
```

1. `threadLocalList`: 이 스레드가 전에 썼던 커넥션을 먼저 확인
2. `sharedList`: 전체 커넥션에서 놀고 있는 것을 찾음
3. `handoffQueue`: 없으면 커넥션 추가를 요청하고, 다른 스레드가 반납하거나 새로 만들어질 때까지 대기

- 커넥션의 상태를 `CAS`(`compareAndSet`)로 바꾸기 때문에, 락 없이도 두 스레드가 같은 커넥션을 가져가지 않음

### 3. ProxyConnection: 반납하기

```java
public abstract class ProxyConnection implements Connection
{
   // 생략

   public final void close() throws SQLException
   {
      // Closing statements can cause connection eviction, so this must run before the conditional below
      closeStatements();

      if (delegate != ClosedConnection.CLOSED_CONNECTION) {
         leakTask.cancel();

         try {
            if (isCommitStateDirty && !isAutoCommit) {
               delegate.rollback();
               // 생략
            }

            if (dirtyBits != 0) {
               poolEntry.resetConnectionState(this, dirtyBits);
            }
            // 생략
         }
         // 생략
         finally {
            delegate = ClosedConnection.CLOSED_CONNECTION;
            poolEntry.recycle();
         }
      }
   }
}
```

- `close()`를 호출해도 실제 연결은 끊지 않고 `recycle()`로 풀에 돌려줌
- 커밋하지 않은 변경이 있으면 `롤백`하고, 바뀐 설정(readOnly, 격리 수준 등)을 되돌려 다음 사용자에게 영향이 가지 않게 함

<br>

## 주요 설정

| 설정 | 기본값 | 의미 |
| --- | --- | --- |
| `maximumPoolSize` | 10 | 사용 중인 것을 포함한 최대 커넥션 수 |
| `minimumIdle` | `maximumPoolSize`와 같음 | 유지할 유휴 커넥션 수 |
| `connectionTimeout` | 30초 | 커넥션을 얻기 위해 기다리는 최대 시간 |
| `maxLifetime` | 30분 | 커넥션의 최대 수명 |
| `idleTimeout` | 10분 | 유휴 커넥션을 정리하기까지의 시간 |
| `keepaliveTime` | 2분 | 유휴 커넥션이 끊기지 않도록 확인하는 주기 |
| `leakDetectionThreshold` | 0 (사용 안 함) | 이 시간 넘게 반납되지 않으면 경고 로그 |

- `minimumIdle`은 따로 설정하지 않고 `고정 크기 풀`로 쓰는 것을 공식적으로 권장
  - `idleTimeout`은 `minimumIdle`이 `maximumPoolSize`보다 작을 때만 적용됨
- `maxLifetime`은 DB나 인프라의 연결 제한 시간보다 `몇 초 이상 짧게` 설정
  - MySQL의 `wait_timeout`이 더 짧으면, DB가 먼저 끊은 커넥션을 사용하다 오류가 날 수 있음

```java
// HikariPool
         final var maxLifetime = config.getMaxLifetime();
         if (maxLifetime > 0) {
            // default variance upto 25% of the maxLifetime (random)
            final var variance = maxLifetime > 10_000L ? ThreadLocalRandom.current().nextLong( maxLifetime / lifeTimeVarianceFactor ) : 0L;
            final var lifetime = maxLifetime - variance;
```

- 실제 수명은 커넥션마다 `무작위로 줄여서` 정함 → 모든 커넥션이 한꺼번에 만료되는 상황을 막음

<br>

## 풀 크기 정하기

- 크다고 좋은 것이 아님
  - DB가 동시에 처리할 수 있는 양은 CPU와 디스크에 달려 있어, 커넥션만 늘리면 `컨텍스트 스위칭과 자원 경쟁`이 늘어남
- HikariCP 위키가 제시하는 `시작점`

```
connections = (core_count × 2) + effective_spindle_count
```

- `core_count`는 애플리케이션이 아니라 `DB 서버의 코어 수`
- `effective_spindle_count`는 동시에 일할 수 있는 디스크 수. 데이터가 모두 캐시에 있으면 0
- 여러 서버가 같은 DB를 쓴다면 `서버 수 × 풀 크기`가 DB의 최대 커넥션 수를 넘지 않는지 확인
- 정답은 없으므로 예상 부하로 테스트하며 조정

### 데드락을 피하는 최소 크기

```
pool size = Tn × (Cm - 1) + 1
```

- `Tn`: 최대 스레드 수, `Cm`: 스레드 하나가 동시에 쓰는 커넥션 수
- 한 스레드가 커넥션을 여러 개 쓰는 대표적인 경우가 `REQUIRES_NEW` — [@Transactional과 트랜잭션 전파](https://github.com/lcomment/development-recipes/blob/main/Web-Spring/basic/transactional.md) 참고

<br>

## 커넥션이 고갈됐을 때

```
HikariPool-1 - Connection is not available, request timed out after 30000ms (total=10, active=10, idle=0, waiting=25)
```

- `active`가 `total`과 같고 `waiting`이 쌓이면 풀이 고갈된 상태
- 풀 크기를 늘리기 전에 `커넥션을 오래 쥐고 있는 원인`부터 확인

| 원인 | 해결 |
| --- | --- |
| 트랜잭션 안에서 외부 API 호출 | 트랜잭션 밖으로 분리 |
| 느린 쿼리 | 실행 계획 확인, 인덱스 추가 |
| 락 대기 | 트랜잭션을 짧게, 락 범위 축소 |
| OSIV로 응답이 끝날 때까지 점유 | `spring.jpa.open-in-view=false` |
| 반납 누락 | `leakDetectionThreshold`로 위치 확인 |

- `connectionTimeout`이 30초면 장애 때 `요청 스레드도 30초씩 묶임`
  - 빠르게 실패하도록 줄이는 것도 방법
- Micrometer를 쓰면 `hikaricp.connections.active`, `hikaricp.connections.pending` 등의 지표로 미리 확인할 수 있음

---

### 참고자료

- [HikariCP - README](https://github.com/brettwooldridge/HikariCP/tree/HikariCP-6.3.0)
- [HikariCP - About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)
- [Spring Boot - SQL Databases](https://docs.spring.io/spring-boot/reference/data/sql.html)
- HikariCP 6.3.0 소스 코드
  - [HikariPool](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-6.3.0/src/main/java/com/zaxxer/hikari/pool/HikariPool.java)
  - [ConcurrentBag](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-6.3.0/src/main/java/com/zaxxer/hikari/util/ConcurrentBag.java)
  - [ProxyConnection](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-6.3.0/src/main/java/com/zaxxer/hikari/pool/ProxyConnection.java)
