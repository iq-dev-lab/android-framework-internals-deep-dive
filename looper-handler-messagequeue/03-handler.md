# Handler — 송신과 수신의 양면

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `Handler.post()`와 `Handler.sendMessage()`의 차이는 무엇인가?
- `handleMessage()`와 `Callback`과 `Runnable`은 어떤 우선순위로 실행되는가?
- 익명 Handler가 Activity 메모리 누수를 일으키는 정확한 메커니즘은?
- `WeakReference` 패턴으로 어떻게 누수를 막는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 스레드 간에 안전하게 작업을 전달해야 한다

백그라운드 스레드에서 네트워크 요청을 완료한 후 결과를 UI에 반영해야 한다. 그런데 뷰를 직접 수정하면 스레드 안전성이 깨진다. 뮤텍스나 `synchronized`를 직접 쓰면 코드가 복잡해지고 데드락 위험이 생긴다.

`Handler`는 이 문제를 **메시지를 통한 단방향 전달**로 해결한다. 백그라운드 스레드는 메시지를 보내고, 메인 스레드의 Looper가 그 메시지를 꺼내 처리한다. 수신 측에서 동기화를 처리할 필요가 없다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 익명 내부 클래스로 Handler 선언

```kotlin
class MyActivity : Activity() {
    // ❌ 이 Handler는 MyActivity의 암묵적 참조를 갖는다
    private val handler = object : Handler(Looper.getMainLooper()) {
        override fun handleMessage(msg: Message) {
            // msg.what으로 처리
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // 30초 후 처리
        handler.sendEmptyMessageDelayed(MSG_UPDATE, 30_000)
    }
}
```

`handler`가 큐에 살아있는 동안 참조 체인:

```
MessageQueue → Message → Handler(익명 내부 클래스) → MyActivity
```

사용자가 30초 이내에 액티비티를 종료해도 `MessageQueue`가 `Message`를 참조하고, `Message`가 `Handler`를 참조하고, 익명 내부 클래스인 `Handler`가 바깥 클래스인 `MyActivity`를 참조하므로 GC가 `MyActivity`를 회수하지 못한다.

---

## ✨ 올바른 이해와 사용

### After: static + WeakReference 패턴

```kotlin
class MyActivity : Activity() {

    // static 중첩 클래스: 바깥 클래스(Activity)를 암묵적으로 참조하지 않음
    private class MyHandler(activity: MyActivity)
        : Handler(Looper.getMainLooper()) {

        // WeakReference: GC가 Activity를 회수할 수 있도록 약한 참조
        private val weakActivity = WeakReference(activity)

        override fun handleMessage(msg: Message) {
            val activity = weakActivity.get() ?: return  // null이면 무시
            when (msg.what) {
                MSG_UPDATE -> activity.updateUI()
            }
        }
    }

    private lateinit var handler: MyHandler

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        handler = MyHandler(this)
        handler.sendEmptyMessageDelayed(MSG_UPDATE, 30_000)
    }

    override fun onDestroy() {
        super.onDestroy()
        // 큐에서 미처리 메시지 제거 (GC 도움 + 불필요한 처리 방지)
        handler.removeCallbacksAndMessages(null)
    }

    private fun updateUI() { /* ... */ }

    companion object {
        private const val MSG_UPDATE = 1
    }
}
```

참조 체인:

```
MessageQueue → Message → MyHandler → WeakRef → MyActivity
                                              (GC 시 null로 됨)
```

Activity가 `onDestroy`되면 GC가 회수하려 할 때 `WeakReference`가 null이 되므로 참조 체인이 끊긴다.

---

## 🔬 내부 동작 원리

### Handler 생성과 Looper 바인딩

```java
// frameworks/base/core/java/android/os/Handler.java

public class Handler {
    final Looper mLooper;
    final MessageQueue mQueue;
    final Callback mCallback;
    final boolean mAsynchronous;

    // 현재 스레드의 Looper에 바인딩 (deprecated, 권장하지 않음)
    public Handler() {
        this(null, false);
    }

    // 명시적 Looper 지정 (권장)
    public Handler(@NonNull Looper looper) {
        this(looper, null, false);
    }

    public Handler(@NonNull Looper looper, @Nullable Callback callback,
                   boolean async) {
        mLooper = looper;
        mQueue = looper.mQueue;  // Looper의 MessageQueue를 직접 참조
        mCallback = callback;
        mAsynchronous = async;
    }
}
```

`Handler`를 생성할 때 Looper를 명시하지 않으면 현재 스레드의 Looper를 사용한다. 메인 스레드가 아닌 스레드에서 Looper 없이 `new Handler()`를 호출하면 `RuntimeException`이 발생한다.

```kotlin
// 올바른 사용 패턴
val mainHandler = Handler(Looper.getMainLooper())     // 메인 스레드
val bgHandler   = Handler(backgroundLooper)            // 특정 배경 스레드
```

### 송신 측: post vs sendMessage

```java
// frameworks/base/core/java/android/os/Handler.java

// --- Runnable 기반 ---

// 즉시 실행
public final boolean post(@NonNull Runnable r) {
    return sendMessageDelayed(getPostMessage(r), 0);
}

// 지연 실행
public final boolean postDelayed(@NonNull Runnable r, long delayMillis) {
    return sendMessageDelayed(getPostMessage(r), delayMillis);
}

// 절대 시각에 실행
public boolean postAtTime(@NonNull Runnable r, long uptimeMillis) {
    return sendMessageAtTime(getPostMessage(r), uptimeMillis);
}

// Runnable을 Message로 래핑하는 내부 메서드
private static Message getPostMessage(Runnable r) {
    Message m = Message.obtain();
    m.callback = r;  // Runnable을 callback 필드에 저장
    return m;
}

// --- Message 기반 ---

public final boolean sendMessage(@NonNull Message msg) {
    return sendMessageDelayed(msg, 0);
}

public final boolean sendEmptyMessageDelayed(int what, long delayMillis) {
    Message msg = Message.obtain();
    msg.what = what;
    return sendMessageDelayed(msg, delayMillis);
}

public boolean sendMessageDelayed(@NonNull Message msg, long delayMillis) {
    if (delayMillis < 0) {
        delayMillis = 0;
    }
    return sendMessageAtTime(msg,
        SystemClock.uptimeMillis() + delayMillis);
}

public boolean sendMessageAtTime(@NonNull Message msg, long uptimeMillis) {
    MessageQueue queue = mQueue;
    if (queue == null) {
        return false;
    }
    return enqueueMessage(queue, msg, uptimeMillis);
}

private boolean enqueueMessage(@NonNull MessageQueue queue,
                                @NonNull Message msg, long uptimeMillis) {
    msg.target = this;  // 수신자 Handler를 Message에 기록
    msg.workSourceUid = ThreadLocalWorkSource.getUid();
    if (mAsynchronous) {
        msg.setAsynchronous(true);
    }
    return queue.enqueueMessage(msg, uptimeMillis);
}
```

모든 `post*`, `sendMessage*` 메서드는 결국 `sendMessageAtTime()`으로 수렴하고, 최종적으로 `queue.enqueueMessage()`를 호출한다.

### 수신 측: dispatchMessage의 우선순위

```java
// frameworks/base/core/java/android/os/Handler.java

public void dispatchMessage(@NonNull Message msg) {
    // 우선순위 1: Message 자체에 Runnable이 있으면 실행
    if (msg.callback != null) {
        handleCallback(msg);
        return;
    }

    // 우선순위 2: Handler에 Callback이 등록되어 있으면 먼저 시도
    if (mCallback != null) {
        if (mCallback.handleMessage(msg)) {
            return;  // Callback이 true를 반환하면 handleMessage 호출 안 함
        }
    }

    // 우선순위 3: 서브클래스의 handleMessage 호출
    handleMessage(msg);
}

private static void handleCallback(Message message) {
    message.callback.run();  // Runnable 실행
}

// 서브클래스에서 오버라이드
public void handleMessage(@NonNull Message msg) {
    // 기본 구현: 아무것도 하지 않음
}
```

처리 우선순위:
1. `msg.callback` (Runnable) — `post()` 계열이 여기 저장
2. `Handler.Callback.handleMessage()` — Handler 생성자에 전달한 Callback
3. `Handler.handleMessage()` — 서브클래스 오버라이드

### 스레드 간 통신 패턴

#### 백그라운드 → 메인 (가장 흔한 패턴)

```kotlin
class DataRepository {
    private val mainHandler = Handler(Looper.getMainLooper())

    fun fetchData(onResult: (String) -> Unit) {
        Thread {
            val result = performNetworkCall()  // 블로킹 IO
            // 결과를 메인 스레드로 전달
            mainHandler.post {
                onResult(result)  // 메인 스레드에서 실행
            }
        }.start()
    }
}
```

#### Callback 인터페이스 활용

```kotlin
// Callback으로 Handler 서브클래싱 없이 메시지 처리
val handler = Handler(Looper.getMainLooper()) { msg ->
    when (msg.what) {
        MSG_DATA_READY -> {
            val data = msg.obj as String
            updateUI(data)
            true  // 처리 완료. handleMessage는 호출 안 함
        }
        else -> false  // 처리 안 함. handleMessage로 넘어감
    }
}
```

#### HandlerThread와 함께 (05번 문서에서 상세)

```kotlin
val handlerThread = HandlerThread("NetworkThread")
handlerThread.start()

val bgHandler = Handler(handlerThread.looper)
val mainHandler = Handler(Looper.getMainLooper())

bgHandler.post {
    val result = heavyWork()
    mainHandler.post { textView.text = result }
}
```

### H 클래스 — ActivityThread의 메인 Handler

`ActivityThread` 내부에는 `H`라는 이름의 핵심 Handler가 있다. 시스템의 모든 생명주기 콜백이 이 Handler를 거쳐 메인 스레드에 디스패치된다.

```java
// frameworks/base/core/java/android/app/ActivityThread.java (단순화)

class H extends Handler {
    // 메시지 코드 상수
    public static final int BIND_APPLICATION = 110;
    public static final int RECEIVER = 113;
    public static final int CREATE_SERVICE = 114;
    public static final int EXECUTE_TRANSACTION = 159;  // 생명주기 핵심
    // ...

    @Override
    public void handleMessage(Message msg) {
        switch (msg.what) {
            case BIND_APPLICATION:
                handleBindApplication((AppBindData) msg.obj);
                break;
            case EXECUTE_TRANSACTION:
                // onCreate, onStart, onResume 등 생명주기 콜백
                final ClientTransaction transaction = (ClientTransaction) msg.obj;
                mTransactionExecutor.execute(transaction);
                break;
            case CREATE_SERVICE:
                handleCreateService((CreateServiceData) msg.obj);
                break;
            // ...
        }
    }
}
```

`ApplicationThread`(Binder 스레드에서 AMS의 요청을 받는 곳)는 항상 `H` Handler를 통해 메인 스레드에 작업을 위임한다.

```java
// ApplicationThread (Binder 스레드) → H Handler (메인 스레드)
public void scheduleTransaction(ClientTransaction transaction) {
    transaction.preExecute(this);
    sendMessage(ActivityThread.H.EXECUTE_TRANSACTION, transaction);
    // sendMessage는 내부적으로 mH.sendMessage(...)
}
```

---

## 💻 실험으로 확인하기

### 메모리 누수 재현 및 탐지

```bash
# 1. Android Studio Memory Profiler에서 힙 덤프 캡처
# 2. 또는 adb로 힙 덤프
adb shell am dumpheap <pid> /data/local/tmp/heap.hprof
adb pull /data/local/tmp/heap.hprof ./

# 3. Android Studio에서 heap.hprof 열기
# 4. "MyActivity" 인스턴스가 onDestroy 후에도 남아있으면 누수
```

LeakCanary를 프로젝트에 추가하면 누수를 자동 감지한다.

```kotlin
// build.gradle
dependencies {
    debugImplementation("com.squareup.leakcanary:leakcanary-android:2.x")
}
```

LeakCanary는 Handler 누수를 이런 형태로 리포트한다:

```
┬───────────────────────────────────────
│ GC Root: Thread
├─ main thread
│    Leaking: NO
├─ android.os.MessageQueue
│    Leaking: NO
├─ android.os.Message
│    Leaking: UNKNOWN
├─ com.example.MyActivity$1  ← 익명 내부 클래스 Handler
│    Leaking: YES
╰→ com.example.MyActivity
     Leaking: YES (onDestroy() was called)
```

### dispatchMessage 우선순위 확인

```kotlin
val handler = object : Handler(Looper.getMainLooper()) {
    override fun handleMessage(msg: Message) {
        Log.d("Handler", "handleMessage: ${msg.what}")
    }
}

// msg.callback이 있으면 handleMessage 호출 안 됨
val msg = Message.obtain(handler, 0, Runnable {
    Log.d("Handler", "Runnable 실행")  // 이것만 출력됨
})
handler.sendMessage(msg)
```

### logcat으로 H 핸들러 메시지 관찰

```bash
adb logcat -v time | grep -E "ActivityThread|am_|lifecycle"

# 또는 ActivityThread 소스의 로그 태그 직접 필터
adb logcat -v time ActivityThread:D *:S
```

---

## ⚡ 성능 임팩트

| 패턴 | 비용 | 설명 |
|------|------|------|
| `handler.post(r)` | ~수 μs | Message 할당(풀 재사용) + 큐 삽입 |
| `handler.sendMessage(msg)` | ~수 μs | Message 직접 구성 시 약간 절약 |
| `removeCallbacksAndMessages(null)` | O(큐 길이) | 큐 전체 스캔. 정리 비용 |
| WeakReference 역참조 | ~나노초 | GC 부담 없음 |
| 익명 Handler 누수 | 액티비티 전체 메모리 | OOM 위험 |

`Message.obtain()`은 객체 풀에서 재사용하므로 `new Message()`보다 효율적이다. 최대 풀 크기는 50개다.

---

## 🤔 트레이드오프

**Handler 기반 스레드 통신의 장점:**
- 단순한 API
- 메시지 순서 보장
- 지연 실행 지원(`postDelayed`)
- Looper에 종속된 처리 스레드 명확

**단점:**
- 익명 내부 클래스 패턴 시 누수 위험
- 복잡한 데이터 전달 시 `Message.obj`에 타입 캐스팅 필요
- 양방향 통신은 각각의 Handler가 필요
- Kotlin 코루틴(`Dispatchers.Main`)이 더 간결하고 안전한 대안

**현대적 대안:**
- Kotlin `Dispatchers.Main` (내부적으로 메인 Looper에 post)
- LiveData / StateFlow (관찰자 패턴 + 생명주기 인식)
- 위 모두 결국 메인 Looper의 Handler를 사용한다

---

## 📌 핵심 정리

```
Handler 핵심 역할
  - 송신: MessageQueue에 Message 삽입
  - 수신: Looper가 꺼낸 Message를 dispatchMessage로 전달

송신 API 수렴
  post() / sendMessage() / postDelayed() ...
    → 모두 sendMessageAtTime()으로 수렴
    → 최종적으로 queue.enqueueMessage()

수신 우선순위
  1. msg.callback (Runnable) — post() 계열
  2. Handler.Callback.handleMessage() — 생성자 인자
  3. Handler.handleMessage() — 서브클래스 오버라이드

누수 패턴 (❌)
  익명 내부 클래스 Handler → 바깥 Activity 암묵적 참조
  MessageQueue → Message → Handler → Activity (GC 불가)

안전 패턴 (✅)
  static class + WeakReference<Activity>
  onDestroy()에서 removeCallbacksAndMessages(null)

Looper 바인딩
  Handler(Looper.getMainLooper())  → 메인 스레드에서 수신
  Handler(handlerThread.looper)    → 특정 백그라운드 스레드에서 수신
```

---

## 🤔 생각해볼 문제

**Q1.** `Handler.Callback.handleMessage()`가 `true`를 반환하면 어떻게 되는가? 어떤 경우에 이 패턴이 유용한가?

> 💡 **해설:** `Handler.Callback.handleMessage()`가 `true`를 반환하면 `dispatchMessage`는 서브클래스의 `handleMessage()`를 호출하지 않고 즉시 반환한다. 이는 "메시지를 가로채기(intercept)" 패턴으로 사용할 수 있다. 예를 들어, 서드파티 라이브러리가 제공하는 Handler를 서브클래싱할 수 없는 상황에서 특정 메시지만 가로채거나, 로깅 목적으로 모든 메시지를 관찰하면서 처리를 계속 위임할 때(`false` 반환) 활용한다. ActivityThread의 `H` 핸들러 앞에 Callback을 끼워 메시지를 관찰하는 APM(Application Performance Monitoring) 라이브러리가 이 패턴을 사용한다. 단, 이는 비공개 API 의존 우회에 가깝기 때문에 일반 앱에서는 권장하지 않는다.

**Q2.** `handler.post(r)`과 코루틴 `withContext(Dispatchers.Main) { ... }`는 내부 구현이 어떻게 다른가?

> 💡 **해설:** Kotlin 코루틴의 `Dispatchers.Main`은 `HandlerContext`를 통해 `Handler(Looper.getMainLooper())`에 `Runnable`을 `post()`하는 방식으로 구현된다. 즉, 내부적으로 같은 메커니즘을 사용한다. 차이점은 코루틴이 코드를 여러 suspend point로 분리해 메인 스레드를 가능한 짧게 점유하고, 구조화된 취소(structured cancellation)를 제공하며, 예외 처리가 코루틴 스코프와 연결된다는 것이다. `handler.post(r)`은 Runnable 전체가 메인 스레드 하나의 메시지에서 실행되며, 중간에 suspend 없이 완주한다. 성능 측면에서 단순한 UI 업데이트라면 두 방식의 차이가 없지만, 복잡한 비동기 흐름에서는 코루틴이 훨씬 관리하기 쉽다.

**Q3.** `onDestroy()`에서 `handler.removeCallbacksAndMessages(null)`을 호출하지 않으면 WeakReference 패턴만으로 충분한가?

> 💡 **해설:** 메모리 누수 관점에서는 WeakReference만으로도 충분하다. Activity가 소멸되면 WeakReference가 null이 되고, `handleMessage()`에서 `weakActivity.get() ?: return`으로 조기 반환하므로 Activity 참조 체인이 끊긴다. 그러나 두 가지 문제가 남는다. 첫째, 메시지가 큐에 살아있는 동안 Handler 객체 자체는 GC되지 않는다(MessageQueue → Message → Handler). Handler가 대형 객체를 필드로 갖고 있다면 그 메모리는 메시지 처리 전까지 해제되지 않는다. 둘째, Activity가 소멸된 후 지연 메시지가 처리될 때 불필요한 CPU 사이클이 낭비된다. `removeCallbacksAndMessages(null)`은 큐에서 해당 Handler의 미처리 메시지를 모두 제거해 이 두 문제를 함께 해결한다. 따라서 두 가지를 모두 사용하는 것이 가장 안전하다.

---

<div align="center">

**[⬅️ 이전: MessageQueue](./02-message-queue.md)** | **[다음: 메시지 처리와 epoll ➡️](./04-epoll-wait.md)**

</div>
