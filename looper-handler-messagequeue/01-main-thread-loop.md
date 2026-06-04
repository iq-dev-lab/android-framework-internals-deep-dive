# 메인 스레드 루프 — 앱이 종료되지 않는 이유

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `ActivityThread.main()`이 return하지 않는 이유는 무엇인가?
- `Looper.prepareMainLooper()`와 `Looper.loop()`는 정확히 무엇을 하는가?
- 메인 스레드와 UI 스레드는 같은 것인가?
- 콜스택 최하단에 `Looper.loop()`이 있음을 어떻게 직접 확인하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 프로그램이 끝나버린다

Java나 Kotlin으로 작성하는 모든 프로그램은 `main()` 함수에서 시작해 그 함수가 return하면 끝난다. GUI 앱이나 서버 앱이 계속 살아있으려면 무언가가 `main()`을 return하지 않도록 붙잡고 있어야 한다.

데스크탑 Java Swing 앱은 Event Dispatch Thread(EDT)라는 전용 스레드가 이 역할을 한다. 안드로이드는 `Looper`가 그 역할을 담당한다.

```
// 단순 자바 앱:
public static void main(String[] args) {
    System.out.println("Hello");
}  // <-- 여기서 프로세스가 끝난다

// 안드로이드:
public static void main(String[] args) {
    Looper.prepareMainLooper();
    // ... 초기화 ...
    Looper.loop();  // <-- 여기서 무한 루프. 절대 return하지 않는다
}
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "백그라운드 스레드에서 UI를 업데이트해도 된다"

```kotlin
// ❌ 크래시 또는 이상 동작
Thread {
    val result = fetchFromNetwork()
    textView.text = result  // CalledFromWrongThreadException
}.start()
```

이 오류 메시지가 "Only the original thread that created a view hierarchy can touch its views."인 이유는, 뷰 계층을 생성한 스레드가 메인 스레드이기 때문이다. 뷰 그리기는 메인 스레드의 Looper가 처리하는 메시지로만 진행된다.

### Before: "메인 스레드는 CPU를 계속 점유한다"

메시지가 없을 때 메인 스레드가 CPU를 계속 태운다고 생각하지만 실제로는 `epoll_wait`으로 잠든다. 이는 04번 문서에서 자세히 다룬다.

---

## ✨ 올바른 이해와 사용

메인 스레드는 `Looper.loop()` 안에서 **메시지를 하나씩 꺼내 처리하는 단순한 루프**다. 처리할 메시지가 없으면 잠들고, 메시지가 들어오면 깨어나 처리한다.

UI 업데이트, 생명주기 콜백, 터치 이벤트, `Handler.post()` 모두 이 루프를 통해 직렬로 처리된다. "메인 스레드에서만 UI를 다뤄야 한다"는 규칙은 이 루프의 단일 스레드 직렬 처리 보장 위에 세워져 있다.

---

## 🔬 내부 동작 원리

### ActivityThread.main() — 앱의 진짜 진입점

안드로이드 앱은 개발자가 작성하는 `MainActivity`가 아니라 `ActivityThread.main()`에서 시작된다. AOSP 소스를 직접 보자.

```java
// frameworks/base/core/java/android/app/ActivityThread.java

public static void main(String[] args) {
    // 1. 메인 스레드에서는 블로킹 IO를 금지한다
    //    (개발 중 StrictMode 위반 감지용)
    AndroidOs.install();
    CloseGuard.setEnabled(false);

    Environment.initForCurrentUser();

    // 2. 핵심: 메인 Looper를 준비한다
    Looper.prepareMainLooper();

    // ...중략: ActivityThread 인스턴스 생성...

    ActivityThread thread = new ActivityThread();

    // 3. AMS에 attach — 이 시점부터 시스템이 앱과 통신 가능
    thread.attach(false, startSeq);

    // 4. 메인 핸들러 초기화 (H 클래스)
    if (sMainThreadHandler == null) {
        sMainThreadHandler = thread.getHandler();
    }

    // 5. 루프 시작 — 여기서부터 return하지 않는다
    Looper.loop();

    // 여기까지 오면 심각한 오류
    throw new RuntimeException("Main thread loop unexpectedly exited");
}
```

`Looper.loop()` 다음 줄에 `throw new RuntimeException`이 있다. 정상 흐름에서는 절대 도달하지 않는다. `loop()`이 return하면 앱에 치명적인 문제가 생긴 것이다.

### Looper.prepareMainLooper() — 메인 Looper 생성

```java
// frameworks/base/core/java/android/os/Looper.java

public static void prepareMainLooper() {
    prepare(false);  // quitAllowed = false (메인 루프는 종료 불가)
    synchronized (Looper.class) {
        if (sMainLooper != null) {
            throw new IllegalStateException(
                "The main Looper has already been prepared.");
        }
        sMainLooper = myLooper();
    }
}

private static void prepare(boolean quitAllowed) {
    if (sThreadLocal.get() != null) {
        throw new RuntimeException(
            "Only one Looper may be created per thread");
    }
    // 현재 스레드(= 메인 스레드)에 Looper를 바인딩
    sThreadLocal.set(new Looper(quitAllowed));
}

private Looper(boolean quitAllowed) {
    mQueue = new MessageQueue(quitAllowed);  // MessageQueue 생성
    mThread = Thread.currentThread();         // 메인 스레드 참조 저장
}
```

`ThreadLocal`로 Looper를 현재 스레드에 바인딩한다. 메인 스레드의 Looper는 `quitAllowed = false`다. `Looper.quit()`을 호출하려 해도 예외가 발생한다.

### Looper.loop() — 무한 루프의 핵심

```java
// frameworks/base/core/java/android/os/Looper.java

public static void loop() {
    final Looper me = myLooper();
    if (me == null) {
        throw new RuntimeException(
            "No Looper; Looper.prepare() wasn't called on this thread.");
    }

    // 관찰자 패턴으로 루프 시작 알림 (로깅용)
    me.mInLoop = true;

    for (;;) {  // <-- 무한 루프
        if (!loopOnce(me, ident, thresholdOverride)) {
            return;  // 메인 스레드에서는 여기 오지 않음
        }
    }
}

private static boolean loopOnce(final Looper me,
        final long ident, final int thresholdOverride) {
    // 1. 다음 메시지를 꺼낸다 (없으면 여기서 blocking)
    Message msg = me.mQueue.next();

    if (msg == null) {
        // 큐가 종료됨 (quitAllowed=true인 경우에만 발생)
        return false;
    }

    // 2. 디버깅/슬로우 디스패치 감지 (ANR 관련, 06번 문서에서 상세)
    final Printer logging = me.mLogging;
    if (logging != null) {
        logging.println(">>>>> Dispatching to " + msg.target + " "
                + msg.callback + ": " + msg.what);
    }

    // 3. 메시지를 처리한다
    //    msg.target는 메시지를 보낸 Handler
    msg.target.dispatchMessage(msg);

    if (logging != null) {
        logging.println("<<<<< Finished to " + msg.target + " "
                + msg.callback);
    }

    // 4. 메시지 객체를 풀에 반환 (재사용)
    msg.recycleUnchecked();

    return true;
}
```

루프의 본질은 단순하다.

```
for (;;) {
    메시지 꺼내기 → 메시지 처리 → 반복
}
```

### 메인 스레드 = UI 스레드

안드로이드 공식 문서에서 "메인 스레드"와 "UI 스레드"는 동의어다. 뷰 계층은 메인 스레드에서 생성되고, 뷰 그리기(measure/layout/draw) 요청도 메인 스레드의 루프를 통해 처리된다. 공식적으로 하나의 스레드이기 때문에 두 용어를 구분하지 않아도 된다.

### 시퀀스 다이어그램: 앱 시작부터 첫 콜백까지

```
Zygote fork()
     │
     ▼
ActivityThread.main()
     │
     ├─ Looper.prepareMainLooper()   ← MessageQueue 생성
     │
     ├─ thread.attach()              ← AMS에 ApplicationThread Binder 등록
     │
     ├─ Looper.loop() 시작           ← 무한 루프 진입
     │
     │   ┌─────────────────────────────────────────┐
     │   │  MessageQueue.next() blocking...         │
     │   └─────────────────────────────────────────┘
     │
AMS ─┤── Binder → ApplicationThread.bindApplication()
     │                    │
     │                    └─ sendMessage(BIND_APPLICATION)
     │
     │   MessageQueue에 BIND_APPLICATION 도착
     │
     ├─ H.handleMessage(BIND_APPLICATION)
     │       └─ Application.onCreate() 호출
     │
     │   MessageQueue.next() blocking...
     │
AMS ─┤── Binder → ApplicationThread.scheduleLaunchActivity()
     │                    │
     │                    └─ sendMessage(EXECUTE_TRANSACTION)
     │
     ├─ TransactionExecutor → Activity.onCreate() 호출
     │
     │   (이하 반복...)
```

---

## 💻 실험으로 확인하기

### 콜스택 최하단의 Looper.loop() 확인

앱이 실행 중인 상태에서 메인 스레드의 스택 트레이스를 덤프할 수 있다.

```bash
# 1. 앱 PID 확인
adb shell pidof com.example.myapp

# 2. 메인 스레드 스택 덤프 (SIGQUIT)
adb shell kill -3 <pid>

# 3. 덤프 위치 확인
adb shell ls /data/anr/

# 4. 덤프 읽기
adb shell cat /data/anr/traces.txt | head -100
```

출력에서 메인 스레드 섹션을 보면:

```
"main" prio=5 tid=1 Sleeping
  | group="main" sCount=1 dsCount=0 flags=1 obj=0x... self=0x...
  | sysTid=<pid> nice=-10 cgrp=default sched=0/0 handle=0x...
  | state=S schedstat=( ... ) utm=... stm=... core=0 HZ=100
  | stack=0x... stackSize=8192KB
  | held mutexes=
  at sun.misc.Unsafe.park(Native Method)
  - waiting on <0x...> (a java.util.concurrent.locks.AbstractQueuedSynchronizer$ConditionObject)
  at java.util.concurrent.locks.LockSupport.park(LockSupport.java:190)
  at java.util.concurrent.locks.AbstractQueuedSynchronizer$ConditionObject.await(...)
  at android.os.MessageQueue.next(MessageQueue.java:...)
  at android.os.Looper.loopOnce(Looper.java:...)
  at android.os.Looper.loop(Looper.java:...)          <-- 여기
  at android.app.ActivityThread.main(ActivityThread.java:...)  <-- 그리고 여기
  at java.lang.reflect.Method.invoke(Native Method)
  at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(...)
  at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:...)
```

`Looper.loop()` → `ActivityThread.main()` 순서로 콜스택 최하단에 위치한다.

### Logcat으로 메시지 처리 관찰

`Looper.setMessageLogging()`을 사용하면 모든 메시지 처리 전후를 로그로 볼 수 있다.

```kotlin
// 디버깅 목적으로만 사용. 프로덕션에서는 성능 영향 있음
Looper.getMainLooper().setMessageLogging { log ->
    android.util.Log.d("LooperSpy", log)
}
```

로그 출력 예:

```
D/LooperSpy: >>>>> Dispatching to Handler (android.app.ActivityThread$H) {} 110
D/LooperSpy: <<<<< Finished to Handler (android.app.ActivityThread$H) {} 110
```

`110`은 메시지 what 값이다. `ActivityThread.H` 클래스 안의 상수와 매핑된다.

### adb로 ActivityThread 핸들러 메시지 코드 확인

```bash
# ActivityThread의 H 클래스 상수 확인 (AOSP 소스 기준)
# BIND_APPLICATION = 110
# RECEIVER = 113
# CREATE_SERVICE = 114
# EXECUTE_TRANSACTION = 159

adb logcat -v time | grep -i "ActivityThread\|am_\|looper"
```

---

## ⚡ 성능 임팩트

| 항목 | 측정값 | 설명 |
|------|--------|------|
| 메시지 디스패치 오버헤드 | ~수 μs | `dispatchMessage` 호출 자체의 비용 |
| 유휴 시 CPU 점유율 | ~0% | `epoll_wait` blocking으로 잠듦 |
| 메시지 처리 지연 허용치 | 16ms (60Hz) | 이 안에 처리 못하면 프레임 드롭 |
| ANR 기준 | 5초 (입력) | 메인 루프가 응답하지 못하는 시간 상한 |

메인 루프의 성능 핵심은 **각 메시지를 빠르게 처리하는 것**이다. 무거운 연산, 블로킹 IO, 긴 락 대기는 모두 뒤따르는 메시지를 지연시키고 결국 ANR로 이어진다.

---

## 🤔 트레이드오프

**단일 스레드 루프의 장점:**
- 동기화(synchronized) 없이 UI 상태를 일관되게 유지
- 메시지 순서가 보장됨
- 디버깅이 상대적으로 쉬움

**단점:**
- 하나의 무거운 메시지가 전체 루프를 막음
- CPU 코어를 하나만 사용 (UI 렌더링 자체의 병렬화는 RenderThread가 담당)
- 백그라운드 작업은 반드시 별도 스레드나 코루틴으로 위임해야 함

이 트레이드오프 때문에 안드로이드는 `HandlerThread`, `AsyncTask`(deprecated), `Executor`, Kotlin 코루틴 같은 백그라운드 실행 도구를 함께 제공한다.

---

## 📌 핵심 정리

```
앱 시작 흐름
  Zygote.fork()
    → ActivityThread.main()
      → Looper.prepareMainLooper()   // 메인 Looper + MessageQueue 생성
      → thread.attach()              // AMS에 Binder 등록
      → Looper.loop()                // 무한 루프 시작, return하지 않음

Looper.loop()의 본질
  for (;;) {
      msg = MessageQueue.next()      // 없으면 epoll_wait으로 잠듦
      msg.target.dispatchMessage()   // Handler가 처리
      msg.recycleUnchecked()         // 메시지 객체 재사용
  }

메인 스레드 = UI 스레드
  - 동의어. 뷰 계층 생성 및 조작은 이 스레드에서만 가능
  - 무거운 작업을 올리면 뒤따르는 메시지가 전부 밀린다

확인 방법
  adb shell kill -3 <pid>
  → /data/anr/traces.txt 에서 콜스택 최하단 확인
  → Looper.loop() / ActivityThread.main() 순으로 보임
```

---

## 🤔 생각해볼 문제

**Q1.** `Looper.prepareMainLooper()`는 두 번 호출하면 예외를 던진다. 그 이유는 무엇이고, 이 제약이 앱 설계에 미치는 영향은 무엇인가?

> 💡 **해설:** `prepareMainLooper()`는 `sMainLooper`가 이미 설정된 경우 `IllegalStateException`을 던진다. 메인 스레드에 Looper가 오직 하나임을 강제하기 위함이다. 만약 두 개의 Looper가 같은 스레드에서 동작할 수 있다면, 어떤 Looper가 메시지를 처리할지 결정하기 어렵고 메시지 순서 보장이 무너진다. 이 제약 덕분에 `Looper.getMainLooper()`는 어디서 호출해도 항상 동일한 단일 인스턴스를 반환한다. 실무 영향: 애플리케이션 시작 초기(attachBaseContext 등)에 메인 Looper가 이미 준비되어 있으므로, 어느 시점에서든 `Handler(Looper.getMainLooper())`로 메인 스레드에 안전하게 포스트할 수 있다.

**Q2.** `Looper.loop()` 이후에 있는 `throw new RuntimeException("Main thread loop unexpectedly exited")`는 왜 필요한가? 이 예외가 발생하는 상황은 어떤 경우인가?

> 💡 **해설:** `Looper.loop()`는 정상적으로는 절대 return하지 않는다. 만약 return한다면 메인 MessageQueue가 `quit()`되었다는 의미인데, 메인 Looper는 `quitAllowed = false`로 생성되므로 `quit()` 호출 시 예외가 발생한다. 따라서 이 `RuntimeException`은 방어 코드(defensive programming)로, 이론상 도달할 수 없는 코드 경로임을 문서화한다. 실제로 발생하는 경우는 Looper 내부의 치명적 오류나, 테스트 환경에서 메인 루퍼를 교체하는 경우 정도다. 이 줄이 없다면 메인 메서드가 조용히 return하면서 앱이 이유 없이 종료되므로 원인 파악이 극히 어렵다.

**Q3.** 서비스(Service)와 BroadcastReceiver의 콜백(`onStartCommand`, `onReceive`)은 별도 스레드에서 호출되는가, 아니면 메인 스레드의 루프를 통해 호출되는가?

> 💡 **해설:** 메인 스레드의 루프를 통해 호출된다. AMS는 Binder를 통해 앱의 `ApplicationThread`(Binder 스레드에서 실행)에 요청을 보내고, `ApplicationThread`는 이를 `H` 핸들러를 통해 메인 메시지 큐에 포스트한다. 메인 루프가 그 메시지를 꺼내 처리할 때 `Service.onStartCommand()`나 `BroadcastReceiver.onReceive()`가 호출된다. 즉, 메인 스레드를 막는 `onReceive()`는 그 시간만큼 뒤따르는 UI 업데이트와 터치 이벤트를 전부 차단한다. `BroadcastReceiver.onReceive()`의 10초 ANR 타임아웃도 이 이유에서 존재한다. 별도 스레드가 필요하다면 `IntentService`(deprecated)나 `JobIntentService`, 또는 코루틴/WorkManager를 써야 한다.

---

<div align="center">

**[다음: MessageQueue ➡️](./02-message-queue.md)**

</div>
