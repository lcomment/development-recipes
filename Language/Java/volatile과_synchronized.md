# volatile과 synchronized

| | `volatile` | `synchronized` |
| --- | --- | --- |
| 가시성 | 보장 | 보장 |
| 원자성 | 읽기, 쓰기 각각만 보장 | 블록 전체를 보장 |
| 다른 스레드의 대기 | 없음 | 있음 |
| 적용 대상 | 필드 | 메서드, 블록 |

## volatile 키워드

- `volatile` 키워드는 `멀티쓰레드 환경`에서 변수의 `가시성`을 보장하는 키워드
- 한 쓰레드가 volatile 변수에 쓴 값은, 이후 그 변수를 읽는 다른 쓰레드에 반드시 보임
  - Java 명세는 이를 `happens-before` 관계로 정의
  - 흔히 "CPU Cache가 아닌 Main Memory에서 읽고 쓴다"고 설명하지만 이해를 돕기 위한 비유이고, 명세가 보장하는 것은 `보이는 순서`
- `count++`처럼 읽고 쓰는 연산의 `원자성은 보장하지 않음`
  - 여러 쓰레드가 값을 변경할 때는 `synchronized`나 `Atomic`을 사용
- 활용 예시는 [락 없이 동시성 제어하기](https://github.com/lcomment/development-recipes/blob/main/Language/Java/락_없는_동시성_제어.md) 참고

## synchronized

- 멀티 스레드 환경에서는 여러 스레드가 공유자원에 동시에 접근할 수 있음
- `경쟁 상태`(race condition)이 발생할 수 있음
- synchronized는 임계영역(Critical Section)에 대해 Lock을 걸어 공유자원에 대한 `동시접근을 막는 동기화`

### 원자성과 가시성을 함께 보장

- 원자성: 같은 락을 쓰는 블록은 `한 번에 한 스레드만` 실행
- 가시성: 락을 해제하기 전에 변경한 내용은, `같은 락을 다음에 얻은 스레드`에 보임 (happens-before)

```java
public class Counter {

    private int count;

    public synchronized void increment() {
        count++;
    }

    public synchronized int get() {  // 읽기에도 필요
        return count;
    }
}
```

- 쓰기에만 걸고 읽기에는 걸지 않으면, 읽는 스레드가 `이전 값을 볼 수 있음`

## synchronized 내부

### 모니터 락(Monitor Lock)

- synchronized는 `모니터 락(Monitor Lock)`을 사용
- 모니터 락은 `객체 단위`로 존재
  - Java의 모든 객체는 `모니터`와 연결됨
- 모니터 락은 `오직 하나의 스레드만 소유`할 수 있음
- 모니터 락을 소유한 스레드가 모니터 락을 해제하기 전까지 다른 스레드는 `대기`

### 모니터의 구조

```
  락을 얻으려는 스레드
        │
        ▼
  [ Entry Set ] ── 락 획득 ──▶ [ Owner ] ── 블록 종료 ──▶ 락 해제
        ▲                         │
        │                       wait()
   notify() 등으로                 ▼
   깨어나면 다시 경쟁 ◀──────── [ Wait Set ]
```

| | Entry Set | Wait Set |
| --- | --- | --- |
| 들어가는 이유 | 다른 스레드가 락을 가지고 있음 | `wait()`를 호출함 |
| 스레드 상태 | `BLOCKED` | `WAITING`, `TIMED_WAITING` |
| 나오는 조건 | 락이 해제됨 | `notify()`, `notifyAll()`, 타임아웃, 인터럽트 |

- 스레드 덤프에 `BLOCKED`가 많다면 `락 경쟁`이 일어나고 있다는 신호

### 바이트코드

- 블록: `monitorenter`와 `monitorexit` 명령어로 구현
  - monitorenter
    - 스레드가 객체의 모니터를 `획득`할 때 호출
    - 만약 모니터가 다른 스레드에 의해 이미 잠겨 있다면, 해당 스레드는 모니터를 획득할 때까지 대기
  - monitorexit
    - 스레드가 모니터를 `해제`할 때 호출
    - 정상 종료와 예외 발생, 두 경로에 모두 들어감 → `예외가 발생해도 락이 해제`됨
- 메서드: 명령어 대신 `ACC_SYNCHRONIZED` 플래그가 붙고, JVM이 호출과 반환 시점에 락을 처리

```
// synchronized (this) { count++; } 를 javap -c로 확인한 결과
 3: monitorenter
    // 생략
15: monitorexit
16: goto          24
19: astore_2
20: aload_1
21: monitorexit       // 예외가 발생한 경우
22: aload_2
23: athrow
24: return
```

### 재진입 (Reentrant)

```java
public synchronized void outer() {
    inner();  // 같은 객체의 락을 다시 얻음
}

public synchronized void inner() {
    // 생략
}
```

- 이미 락을 가진 스레드는 `같은 락을 다시 얻을 수 있음`
- 얻은 횟수만큼 해제해야 다른 스레드가 얻을 수 있음 (`synchronized`는 자동으로 처리)
- 재진입이 안 된다면 위 코드는 `자기 자신을 기다리는 데드락`이 됨

## HotSpot 내부 코드로 보기

> OpenJDK 21의 HotSpot 기준이며, 흐름과 관계없는 부분은 생략했다. 구현 방식은 JDK 버전마다 다르다.

### 1. ObjectSynchronizer: 가벼운 방식부터 시도

```cpp
void ObjectSynchronizer::enter(Handle obj, BasicLock* lock, JavaThread* current) {
  // 생략
    } else if (LockingMode == LM_LEGACY) {
      markWord mark = obj->mark();
      if (mark.is_neutral()) {
        // 생략
        lock->set_displaced_header(mark);
        if (mark == obj()->cas_set_mark(markWord::from_pointer(lock), mark)) {
          return;
        }
        // Fall through to inflate() ...
      } else if (mark.has_locker() &&
                 current->is_lock_owned((address) mark.locker())) {
        // 생략
        lock->set_displaced_header(markWord::from_pointer(nullptr));
        return;
      }
      // 생략
    }
  // 생략
  while (true) {
    ObjectMonitor* monitor = inflate(current, obj(), inflate_cause_monitor_enter);
    if (monitor->enter(current)) {
      return;
    }
  }
}
```

1. 락이 비어 있으면 객체 헤더(Mark Word)를 `CAS`로 바꿔서 획득 → 모니터 객체가 필요 없음
2. 이미 내가 가진 락이면 바로 통과 (재진입)
3. 경쟁이 있으면 `inflate()`로 `ObjectMonitor`를 만들어 사용

- 경쟁이 없는 `synchronized`는 생각보다 비싸지 않음

### 2. ObjectMonitor: 경쟁이 있을 때

```cpp
bool ObjectMonitor::enter(JavaThread* current) {
  // 생략
  void* cur = try_set_owner_from(nullptr, current);
  if (cur == nullptr) {
    // 생략
    return true;
  }

  if (cur == current) {
    // 생략
    _recursions++;
    return true;
  }
  // 생략

  // Try one round of spinning *before* enqueueing current
  // 생략
  if (TrySpin(current) > 0) {
    // 생략
    return true;
  }
  // 생략
}
```

| 필드 | 역할 |
| --- | --- |
| `_owner` | 락을 가진 스레드 |
| `_recursions` | 재진입 횟수 |
| `_cxq`, `_EntryList` | 락을 기다리는 스레드 (Entry Set) |
| `_WaitSet` | `wait()`를 호출한 스레드 |

- 바로 잠들지 않고 `잠시 스핀`하며 락이 풀리기를 기다림
- 그래도 얻지 못하면 스레드를 재우고, 이때 `Context Switching 비용`이 발생

> 예전 자료에 나오는 편향 락(Biased Locking)은 JDK 15부터 기본으로 꺼졌다. (JEP 374)

## Lock의 범위

### 메서드에 synchronized 키워드 추가

```java
public class Test {
	public synchronized void test() {
		// 생략
	}
}
```

- 메서드가 포함된 객체(this)에 Lock이 걸림
- Object 레벨의 Lock → `인스턴스가 다르면 서로 막지 않음`
- 만약 `static 메서드`에 synchronized 키워드를 추가하면 Class 레벨의 Lock

### 블록에 synchronized 키워드 추가

```java
public class Test {
	public void test() {
		synchronized (Product.class) {
            // 생략
        }
		
		// 생략
	}
}
```

- 괄호안에 인자로 넣는 객체가 Lock이 걸림
- `Product.class`를 넣으면 Class 레벨의 Lock
- 만약 인스턴스 레벨의 Lock을 걸고 싶다면 `this`를 넣으면 됨

### 락 객체 고르기

```java
private final Object lock = new Object();

public void test() {
    synchronized (lock) {
        // 생략
    }
}
```

- `private final` 전용 객체를 쓰면 외부 코드가 같은 락을 잡는 일을 막을 수 있음
- 피해야 할 락 객체
  - 문자열 리터럴, `Integer` 등: 다른 코드와 `같은 객체를 공유`할 수 있음
  - 값이 바뀌는 필드: 객체가 교체되면 서로 다른 락을 잡게 됨
- 범위는 `필요한 만큼만 좁게`. 락 안에서 외부 API 호출이나 DB 조회를 하지 않기

## wait(), notify(), notifyAll()

- Object에 정의되어 있는 메서드
- synchronized 블록 내에서만 사용 가능 → 락 없이 호출하면 `IllegalMonitorStateException` 발생
- `wait()`: `락을 반납하고` Wait Set으로 이동
- `notify()`: Wait Set에서 임의의 스레드 하나만 깨움
- `notifyAll()`: Wait Set의 모든 스레드를 깨움
- 깨어난 스레드는 바로 실행되지 않고 `락을 다시 얻어야` 진행할 수 있음

### 조건은 while로 확인

```java
public synchronized T take() throws InterruptedException {
    while (queue.isEmpty()) {  // if가 아니라 while
        wait();
    }
    return queue.poll();
}

public synchronized void put(final T item) {
    queue.add(item);
    notifyAll();
}
```

- `if`로 확인하면 안 되는 이유
  - 깨어나서 락을 다시 얻는 사이에 `다른 스레드가 먼저 꺼내갈 수 있음`
  - `notify()` 없이 깨어나는 `가짜 깨어남`(Spurious Wakeup)이 명세상 허용됨
- 기다리는 조건이 여러 종류라면 `notify()`는 엉뚱한 스레드를 깨울 수 있으므로 `notifyAll()`이 안전
- 실무에서는 직접 구현하기보다 `BlockingQueue`, `CountDownLatch` 등을 사용

## synchronized의 한계

- 락을 얻을 때까지 `무한정 대기`. 타임아웃을 줄 수 없고, 기다리는 중에 인터럽트로 취소할 수 없음
- 어떤 스레드가 먼저 얻을지 `순서를 보장하지 않음` → 특정 스레드가 계속 밀리는 `기아 상태`(Starvation)가 생길 수 있음
- 읽기만 하는 스레드끼리도 서로 막음
- 여러 락을 서로 다른 순서로 잡으면 `데드락` 발생
- `서버 한 대 안에서만` 유효 → 서버가 여러 대면 DB 락이나 분산 락이 필요

### ReentrantLock과 비교

| | `synchronized` | `ReentrantLock` |
| --- | --- | --- |
| 해제 | 자동 | `finally`에서 직접 `unlock()` |
| 재진입 | 가능 | 가능 |
| 타임아웃 | 불가능 | `tryLock(시간, 단위)` |
| 대기 중 인터럽트 | 불가능 | `lockInterruptibly()` |
| 공정성 | 보장하지 않음 | `new ReentrantLock(true)`로 선택 |
| 대기 조건 | 객체당 1개 | `Condition`을 여러 개 생성 |

```java
if (lock.tryLock(1, TimeUnit.SECONDS)) {
    try {
        // 임계영역
    } finally {
        lock.unlock();
    }
}
```

- 위 기능이 필요 없다면 해제를 빠뜨릴 일이 없는 `synchronized`가 단순함
- 공정한 락은 기아 상태를 막지만 `전체 처리량이 줄어들 수 있음`
- 읽기가 훨씬 많다면 `ReentrantReadWriteLock`이나 `StampedLock`을 고려
  - `StampedLock`은 `재진입이 되지 않으므로` 주의

## 함께 쓸 때 주의할 점

### @Transactional

```java
@Transactional
public synchronized void decrease(final Long productId) {
    // 재고 조회 후 차감
}
```

```
스레드 A: 트랜잭션 시작 → 락 획득 → 차감 → 락 해제 ──────────▶ 커밋
스레드 B:                                    락 획득 → 재고 조회 (A의 변경이 보이지 않음)
```

- 트랜잭션은 `프록시가 메서드 바깥에서` 시작하고 커밋하므로, `커밋하기 전에 락이 풀림`
- 락이 트랜잭션을 `감싸도록` 순서를 바꿔야 함

```java
@Service
@RequiredArgsConstructor
public class StockFacade {

    private final StockService stockService;  // decrease()에 @Transactional

    public synchronized void decrease(final Long productId) {
        stockService.decrease(productId);     // 커밋까지 끝난 뒤 락 해제
    }
}
```

- 이렇게 해도 `서버가 여러 대면 해결되지 않음` — [DB 락과 동시성 제어](https://github.com/lcomment/development-recipes/blob/main/Computer%20Science/Database/락과_동시성_제어.md) 참고
- 프록시의 동작은 [@Transactional과 트랜잭션 전파](https://github.com/lcomment/development-recipes/blob/main/Web-Spring/basic/transactional.md) 참고

### 가상 스레드 (Virtual Thread)

- JDK 21~23: `synchronized` 안에서 I/O 등으로 멈추면 가상 스레드가 `캐리어 스레드에 고정`(Pinning)됨
  - 캐리어 스레드까지 함께 묶여서 가상 스레드의 장점이 사라짐
  - 오래 걸리는 I/O를 감싼다면 `ReentrantLock`으로 교체
- JDK 24부터는 `synchronized`로 인한 고정이 대부분 해결됨 (JEP 491)

---

### 참고자료

- [Java Language Specification 21 - Threads and Locks](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html)
- [JVM Specification 21 - monitorenter, monitorexit](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-6.html)
- [Java 21 API - Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html)
- [Java 21 API - ReentrantLock](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)
- [Java 21 API - StampedLock](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/StampedLock.html)
- [JEP 374: Deprecate and Disable Biased Locking](https://openjdk.org/jeps/374)
- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
- [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
- OpenJDK 21 소스 코드
  - [synchronizer.cpp](https://github.com/openjdk/jdk/blob/jdk-21-ga/src/hotspot/share/runtime/synchronizer.cpp)
  - [objectMonitor.cpp](https://github.com/openjdk/jdk/blob/jdk-21-ga/src/hotspot/share/runtime/objectMonitor.cpp)
  - [objectMonitor.hpp](https://github.com/openjdk/jdk/blob/jdk-21-ga/src/hotspot/share/runtime/objectMonitor.hpp)
