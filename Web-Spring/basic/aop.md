# Spring AOP와 프록시

- `AOP`(Aspect Oriented Programming, 관점 지향 프로그래밍)는 여러 곳에서 반복되는 `공통 기능을 핵심 로직에서 분리`해 모듈화하는 방식
  - 예: 트랜잭션, 로깅, 권한 검사, 분산락, 실행 시간 측정
- Spring AOP는 `프록시`(대리 객체)로 구현됨
  - 빈을 주입받으면 실제 객체가 아니라, 실제 객체를 감싼 프록시가 들어옴
  - `@Transactional`, `@Async`, `@Cacheable`도 모두 이 방식으로 동작

<br>

## 구성 요소

| 용어 | 의미 |
| --- | --- |
| Target | 부가 기능을 적용할 실제 객체 |
| Advice | 부가 기능 코드. `@Before`, `@AfterReturning`, `@AfterThrowing`, `@After`, `@Around` |
| Join Point | Advice를 적용할 수 있는 지점. Spring AOP에서는 `메서드 실행`만 해당 |
| Pointcut | Join Point 중 실제로 적용할 대상을 고르는 표현식 |
| Aspect | Advice와 Pointcut을 묶은 모듈 |
| Advisor | Advice 1개 + Pointcut 1개. Spring AOP 내부에서 쓰는 단위 |
| Weaving | Target에 Advice를 연결하는 과정. Spring AOP는 `런타임`에 프록시로 처리 |

### 예시 코드

```java
@Slf4j
@Aspect
@Component
public class ExecutionTimeAspect {

    @Around("@annotation(com.example.LogExecutionTime)")
    public Object measure(final ProceedingJoinPoint joinPoint) throws Throwable {
        final long start = System.nanoTime();

        try {
            return joinPoint.proceed();  // 실제 메서드 호출
        } finally {
            final long elapsedMs = (System.nanoTime() - start) / 1_000_000;
            log.info("{} took {}ms", joinPoint.getSignature().toShortString(), elapsedMs);
        }
    }
}
```

- `@Around`에서 `proceed()`를 호출하지 않으면 실제 메서드가 실행되지 않음
- `proceed()`의 반환값을 돌려주지 않으면 호출한 쪽은 `null`을 받음

### 자주 쓰는 Pointcut 표현식

| 지시자 | 고르는 대상 | 예시 |
| --- | --- | --- |
| `execution` | 메서드 시그니처 | `execution(* com.example.service..*.*(..))` |
| `@annotation` | 어노테이션이 붙은 `메서드` | `@annotation(com.example.LogExecutionTime)` |
| `@within` | 어노테이션이 붙은 `클래스`의 메서드 | `@within(org.springframework.stereotype.Service)` |
| `within` | 특정 타입이나 패키지 | `within(com.example.service..*)` |
| `bean` | 빈 이름 (Spring 전용) | `bean(*Service)` |

<br>

## 동작 원리

### 1. 프록시 생성

1. 빈 객체 생성 → 의존관계 주입 → 초기화 콜백(`@PostConstruct`)
2. `AnnotationAwareAspectJAutoProxyCreator`(BeanPostProcessor)가 빈에 적용할 Advisor가 있는지 확인
3. 있으면 프록시를 만들어 `원래 빈 대신 컨테이너에 등록`

- 프록시는 보통 `초기화가 끝난 뒤` 만들어짐
  - 그래서 `@PostConstruct` 메서드에는 `@Transactional` 같은 AOP가 적용되지 않음

### 2. 메서드 호출

```
호출자 ──▶ 프록시 ──▶ Advice 1 ──▶ Advice 2 ──▶ Target 메서드
                        ◀────────────◀────────────┘
```

- 프록시가 호출을 가로채 Advice를 차례로 실행하고, 마지막에 Target을 호출

<br>

## 내부 코드로 보는 동작 과정

> Spring Framework 6.2.8 기준이며, 로그 등 흐름과 관계없는 부분은 생략했다.

### 1. AbstractAutoProxyCreator: 빈을 프록시로 바꾸기

```java
public abstract class AbstractAutoProxyCreator extends ProxyProcessorSupport
		implements SmartInstantiationAwareBeanPostProcessor, BeanFactoryAware {
	// 생략

	public Object postProcessAfterInitialization(@Nullable Object bean, String beanName) {
		if (bean != null) {
			Object cacheKey = getCacheKey(bean.getClass(), beanName);
			if (this.earlyBeanReferences.remove(cacheKey) != bean) {
				return wrapIfNecessary(bean, beanName, cacheKey);
			}
		}
		return bean;
	}

	protected Object wrapIfNecessary(Object bean, String beanName, Object cacheKey) {
		// 생략

		// Create proxy if we have advice.
		Object[] specificInterceptors = getAdvicesAndAdvisorsForBean(bean.getClass(), beanName, null);
		if (specificInterceptors != DO_NOT_PROXY) {
			this.advisedBeans.put(cacheKey, Boolean.TRUE);
			Object proxy = createProxy(
					bean.getClass(), beanName, specificInterceptors, new SingletonTargetSource(bean));
			this.proxyTypes.put(cacheKey, proxy.getClass());
			return proxy;
		}

		this.advisedBeans.put(cacheKey, Boolean.FALSE);
		return bean;
	}
}
```

- `AnnotationAwareAspectJAutoProxyCreator`의 상위 클래스
- 메서드 이름대로 `초기화 이후`(After Initialization)에 실행됨 → `@PostConstruct` 시점에는 아직 프록시가 없는 이유
- 적용할 Advisor가 있으면 원래 빈을 `SingletonTargetSource`로 감싸 프록시를 만들고, `원래 빈 대신 프록시를 반환`
- `earlyBeanReferences`는 순환 참조 때문에 `이미 프록시를 만든 빈`을 다시 감싸지 않기 위한 확인

### 2. DefaultAopProxyFactory: JDK Dynamic Proxy와 CGLIB 중 선택

```java
public class DefaultAopProxyFactory implements AopProxyFactory, Serializable {
	// 생략

	public AopProxy createAopProxy(AdvisedSupport config) throws AopConfigException {
		if (config.isOptimize() || config.isProxyTargetClass() || !config.hasUserSuppliedInterfaces()) {
			Class<?> targetClass = config.getTargetClass();
			// 생략
			if (targetClass == null || targetClass.isInterface() ||
					Proxy.isProxyClass(targetClass) || ClassUtils.isLambdaClass(targetClass)) {
				return new JdkDynamicAopProxy(config);
			}
			return new ObjenesisCglibAopProxy(config);
		}
		else {
			return new JdkDynamicAopProxy(config);
		}
	}
}
```

- `isProxyTargetClass()`가 `true`거나 인터페이스가 없으면 CGLIB
- Spring Boot는 `proxyTargetClass`를 `true`로 설정하므로 인터페이스가 있어도 CGLIB를 사용

### 3. ReflectiveMethodInvocation: Advice를 차례로 실행

```java
public class ReflectiveMethodInvocation implements ProxyMethodInvocation, Cloneable {
	// 생략

	public Object proceed() throws Throwable {
		// We start with an index of -1 and increment early.
		if (this.currentInterceptorIndex == this.interceptorsAndDynamicMethodMatchers.size() - 1) {
			return invokeJoinpoint();
		}

		Object interceptorOrInterceptionAdvice =
				this.interceptorsAndDynamicMethodMatchers.get(++this.currentInterceptorIndex);
		if (interceptorOrInterceptionAdvice instanceof InterceptorAndDynamicMethodMatcher dm) {
			// 생략
		}
		else {
			return ((MethodInterceptor) interceptorOrInterceptionAdvice).invoke(this);
		}
	}
}
```

- 인덱스를 하나씩 올리며 다음 인터셉터를 실행하고, `모두 실행했으면 실제 메서드를 호출`
- 인터셉터에 `this`를 넘기므로, 인터셉터가 다시 `proceed()`를 호출하면 다음 순서로 넘어감
  - `@Around`에서 `proceed()`를 호출하지 않으면 `여기서 체인이 끊겨` 실제 메서드가 실행되지 않는 이유
- 실제 메서드는 `프록시가 아닌 Target 객체`에서 실행됨 → 그 안의 `this` 호출은 이 체인을 다시 거치지 않음

<br>

## JDK Dynamic Proxy와 CGLIB

| | JDK Dynamic Proxy | CGLIB |
| --- | --- | --- |
| 방식 | `인터페이스`를 구현한 프록시 생성 | 대상 `클래스를 상속`한 프록시 생성 |
| 호출을 가로채는 곳 | `InvocationHandler` | `MethodInterceptor` |
| 조건 | 인터페이스 필요 | 인터페이스 불필요 |
| 제약 | 구현 클래스 타입으로 주입받을 수 없음 | `final` 클래스는 프록시 불가, `final`·`private` 메서드는 적용 불가 |

### 무엇이 기본값인가

- `Spring Framework`: 인터페이스가 있으면 JDK Dynamic Proxy, 없으면 CGLIB
- `Spring Boot`: 인터페이스가 있어도 `CGLIB`
  - `spring.aop.proxy-target-class=false`로 JDK Dynamic Proxy를 쓰도록 바꿀 수 있음

> Kotlin 클래스와 메서드는 기본이 `final`이다. CGLIB 프록시를 만들려면 `open`이 필요하고, 보통 `kotlin-spring` 플러그인이 `@Component`, `@Transactional` 등이 붙은 클래스를 자동으로 열어준다.

<br>

## AOP가 적용되지 않는 경우

### 1. 같은 클래스 안에서 호출 (Self-Invocation)

```java
@Service
public class OrderService {

    public void order() {
        this.save();  // 프록시를 거치지 않으므로 트랜잭션이 시작되지 않음
    }

    @Transactional
    public void save() {
        // 생략
    }
}
```

- `this`는 프록시가 아니라 실제 객체이기 때문
- 해결 방법
  - `다른 빈으로 분리` (가장 권장)
  - 자기 자신을 주입받아 프록시를 통해 호출
  - `AopContext.currentProxy()` → 코드가 Spring AOP에 묶이므로 최후의 수단

### 2. 그 외

- `private`, `static`, `final` 메서드
  - CGLIB는 상속으로 동작하므로 `재정의할 수 없는 메서드`에는 끼어들 수 없음
- Spring 빈이 아닌 객체 (`new`로 직접 생성한 경우)
- `@PostConstruct` 등 프록시가 만들어지기 전에 실행되는 코드

<br>

## 사용 시 주의할 점

### Aspect 실행 순서

- `@Order` 값이 `작을수록 바깥쪽`에서 먼저 실행됨
- `@Transactional`의 기본 순서는 가장 낮은 우선순위라서 `가장 안쪽`
- 서로 다른 Aspect의 순서를 지정하지 않으면 `실행 순서가 보장되지 않음`
- 분산락처럼 `커밋 이후에 풀려야 하는` 기능은 `@Order`를 명시해 트랜잭션 바깥에 두어야 함

```
[O] 락 획득 → 트랜잭션 시작 → 로직 → 커밋 → 락 해제
[X] 트랜잭션 시작 → 락 획득 → 로직 → 락 해제 → 커밋   (커밋 전에 다른 스레드가 이전 값을 읽음)
```

### 핵심 로직을 숨기지 않기

- Aspect에서 인자나 반환 객체의 값을 바꾸면, 호출하는 코드만 봐서는 `어디서 바뀌었는지 알기 어려움`
- 비즈니스 규칙은 도메인이나 서비스에 두고, AOP에는 `빠져도 비즈니스 의미가 달라지지 않는 기능`을 두는 편이 좋음

---

### 참고자료

- [Spring Framework - AOP Concepts](https://docs.spring.io/spring-framework/reference/core/aop/introduction-defn.html)
- [Spring Framework - Declaring a Pointcut](https://docs.spring.io/spring-framework/reference/core/aop/ataspectj/pointcuts.html)
- [Spring Framework - Declaring Advice (Advice Ordering)](https://docs.spring.io/spring-framework/reference/core/aop/ataspectj/advice.html)
- [Spring Framework - Proxying Mechanisms](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html)
- [Spring Boot - Aspect-Oriented Programming](https://docs.spring.io/spring-boot/reference/features/aop.html)
- Spring Framework 6.2.8 소스 코드
  - [AbstractAutoProxyCreator](https://github.com/spring-projects/spring-framework/blob/v6.2.8/spring-aop/src/main/java/org/springframework/aop/framework/autoproxy/AbstractAutoProxyCreator.java)
  - [DefaultAopProxyFactory](https://github.com/spring-projects/spring-framework/blob/v6.2.8/spring-aop/src/main/java/org/springframework/aop/framework/DefaultAopProxyFactory.java)
  - [ReflectiveMethodInvocation](https://github.com/spring-projects/spring-framework/blob/v6.2.8/spring-aop/src/main/java/org/springframework/aop/framework/ReflectiveMethodInvocation.java)
- [Kotlin - All-open compiler plugin](https://kotlinlang.org/docs/all-open-plugin.html)
