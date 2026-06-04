# 비동기 패턴 — HandlerThread와 마샬링

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `HandlerThread`는 `Thread`와 무엇이 다른가?
- 백그라운드 작업 결과를 메인 스레드로 전달하는 올바른 방법은?
- Kotlin 코루틴의 `Dispatchers.Main`은 내부적으로 무엇을 하는가?
- `Choreographer.postFrameCallback`은 어떻게 VSync와 연동되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 메인 스레드를 블로킹하지 않으면서 백그라운드 작업을 안전하게 처리해야 한다

메인 스레드에서 네트워크, DB, 파일 IO를 처리하면 Looper가 블로킹되어 입력 이벤트와 UI 업데이트가 모두 지연된다. 5초가 넘으면 ANR이 발생한다.

백그라운드 스레드에서 작업하면 되지만, 작업 결과를 UI에 반영하려면 다시 메인 스레드로 "건너와야" 한다. 이 스레드 전환을 **마샬링(marshaling)**이라 한다.

```
문제:
  백그라운드 스레드 → textView.text = result  ← 크래시!

해결:
  백그라운드 스레드 → Handler.post { textView.text = result }
                              ↑ 메인 스레드로 마샬링
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 일반 Thread에서 백그라운드 루프 구현

```kotlin
// ❌ 직접 스레드 관리 — 취약한 구현
class BackgroundWorker {
    private var thread: Thread? = null
    private val taskQueue = LinkedList<Runnable>()
    private val lock = Object()

    fun start() {
        thread = Thread {
            while (true) {
                val task: Runnable?
                synchronized(lock) {
                    task = taskQueue.poll()
                    if (task == null) lock.wait()  // 수동 대기
                }
                task?.run()
            }
        }.also { it.start() }
    }

    fun submit(r: Runnable) {
        synchronized(lock) {
            taskQueue.add(r)
            lock.notify()
        }
    }
}
// → HandlerThread가 이미 이걸 올바르게 구현해 놨다
```

### Before: `runOnUiThread` 남발

```kotlin
// ❌ 이미 메인 스레드라면 직접 실행, 아니면 post
// 내부 구현: if (Thread.currentThread() == mainThread) r.run() else mainHandler.post(r)
// 이미 메인 스레드라면 즉시 실행이지만, 호출 위치에 따라 동작이 달라져 예측이 어렵다
Thread {
    val result = compute()
    runOnUiThread { textView.text = result }
}.start()
```

---

## ✨ 올바른 이해와 사용

### HandlerThread + Handler 조합

```kotlin
// ✅ HandlerThread: Looper가 준비된 백그라운드 스레드
class NetworkManager {
    private val handlerThread = HandlerThread("NetworkThread")
    private lateinit var bgHandler: Handler
    private val mainHandler = Handler(Looper.getMainLooper())

    fun start() {
        handlerThread.start()
        bgHandler = Handler(handlerThread.looper)
    }

    fun fetchData(url: String, callback: (String) -> Unit) {
        bgHandler.post {
            // 백그라운드 스레드에서 실행
            val result = URL(url).readText()
            // 메인 스레드로 마샬링
            mainHandler.post {
                callback(result)
            }
        }
    }

    fun stop() {
        handlerThread.quitSafely()
    }
}
```

---

## 🔬 내부 동작 원리

### HandlerThread 구조

```java
// frameworks/base/core/java/android/os/HandlerThread.java

public class HandlerThread extends Thread {
    int mPriority;
    int mTid = -1;
    Looper mLooper;       // 이 스레드의 Looper
    private Handler mHandler;

    public HandlerThread(String name) {
        super(name);
        mPriority = Process.THREAD_PRIORITY_DEFAULT;
    }

    public HandlerThread(String name, int priority) {
        super(name);
        mPriority = priority;
    }

    @Override
    public void run() {
        mTid = Process.myTid();

        // 핵심: 이 스레드에 Looper를 준비
        Looper.prepare();

        synchronized (this) {
            mLooper = Looper.myLooper();
            notifyAll();  // getLooper()에서 기다리는 스레드 깨우기
        }

        // 스레드 우선순위 설정
        Process.setThreadPriority(mPriority);

        onLooperPrepared();  // 서브클래스 훅

        // Looper 시작 — 여기서 무한 루프
        Looper.loop();

        mTid = -1;
    }

    // Looper가 준비될 때까지 기다린 후 반환
    public Looper getLooper() {
        if (!isAlive()) {
            return null;
        }
        synchronized (this) {
            while (isAlive() && mLooper == null) {
                try {
                    wait();  // Looper 준비될 때까지 대기
                } catch (InterruptedException e) {}
            }
        }
        return mLooper;
    }

    // 큐에 남은 메시지를 모두 처리하고 종료
    public boolean quitSafely() {
        Looper looper = getLooper();
        if (looper != null) {
            looper.quitSafely();
            return true;
        }
        return false;
    }
}
```

`HandlerThread.start()` → `run()` → `Looper.prepare()` → `Looper.loop()`

`getLooper()`는 `Looper.prepare()`가 완료될 때까지 `wait()`으로 기다린다. 이 동기화가 없으면 `start()` 직후 `getLooper()`가 null을 반환할 수 있다.

### 마샬링 패턴 — 백그라운드 → 메인

#### 방법 1: Handler 직접 사용

```kotlin
private val mainHandler = Handler(Looper.getMainLooper())

fun doWorkAndUpdate() {
    Thread {
        val result = heavyWork()
        mainHandler.post {
            // 메인 스레드에서 실행
            textView.text = result
        }
    }.start()
}
```

#### 방법 2: Activity.runOnUiThread

```java
// frameworks/base/core/java/android/app/Activity.java

public final void runOnUiThread(Runnable action) {
    if (Thread.currentThread() != mUiThread) {
        // 현재 스레드가 메인 스레드가 아니면 → post
        mHandler.post(action);
    } else {
        // 이미 메인 스레드라면 → 즉시 실행
        action.run();
    }
}
```

`runOnUiThread`는 내부적으로 `Activity`의 메인 Handler에 post하는 것과 동일하다.

#### 방법 3: View.post

```java
// frameworks/base/core/java/android/view/View.java

public boolean post(Runnable action) {
    final AttachInfo attachInfo = mAttachInfo;
    if (attachInfo != null) {
        return attachInfo.mHandler.post(action);  // ViewRootImpl의 Handler
    }
    // 뷰가 아직 윈도우에 붙지 않았으면 대기 큐에 저장
    getRunQueue().post(action);
    return true;
}
```

뷰가 윈도우에 붙어 있으면 메인 스레드 Handler에 post한다.

### Kotlin 코루틴 Dispatchers.Main

```kotlin
// Kotlin 코루틴이 메인 스레드에 dispatching하는 방법

// kotlinx.coroutines.android.HandlerContext (단순화)
internal class HandlerContext(
    private val handler: Handler,
    private val name: String? = null
) : CoroutineDispatcher(), Delay {

    override fun dispatch(context: CoroutineContext, block: Runnable) {
        // 핵심: 그냥 handler.post(block) 호출
        if (!handler.post(block)) {
            throw RejectedExecutionException("$handler.post() returned false")
        }
    }

    override fun scheduleResumeAfterDelay(
        timeMillis: Long,
        continuation: CancellableContinuation<Unit>
    ) {
        // postDelayed로 지연 resume
        val block = Runnable {
            with(continuation) { resumeUndispatched(Unit) }
        }
        handler.postDelayed(block, timeMillis.coerceAtMost(MAX_DELAY))
        continuation.invokeOnCancellation {
            handler.removeCallbacks(block)
        }
    }
}

// Dispatchers.Main 실제 초기화:
// val Main: MainCoroutineDispatcher = HandlerContext(
//     Handler(Looper.getMainLooper()), "Main"
// )
```

`withContext(Dispatchers.Main) { ... }`은 결국 `Handler(Looper.getMainLooper()).post(block)`을 호출하는 것과 같다. 코루틴이 추가로 제공하는 것은:

- `invokeOnCancellation`으로 코루틴 취소 시 `removeCallbacks` 자동 호출
- `suspend`로 메인 스레드를 필요한 순간에만 점유
- 구조화된 예외 처리

### Choreographer.postFrameCallback — VSync 콜백

```java
// frameworks/base/core/java/android/view/Choreographer.java

public void postFrameCallback(FrameCallback callback) {
    postFrameCallbackDelayed(callback, 0);
}

public void postFrameCallbackDelayed(FrameCallback callback, long delayMillis) {
    // ...
    postCallbackDelayedInternal(CALLBACK_ANIMATION, callback, FRAME_CALLBACK_TOKEN, delayMillis);
}
```

`FrameCallback`은 다음 VSync가 도착할 때 호출된다.

```kotlin
// 사용 예: 다음 프레임에 맞춰 애니메이션 업데이트
Choreographer.getInstance().postFrameCallback { frameTimeNanos ->
    // frameTimeNanos: VSync 타임스탬프 (나노초)
    val deltaMs = (frameTimeNanos - lastFrameNanos) / 1_000_000f
    updateAnimation(deltaMs)
    // 다음 프레임도 콜백 필요하면 재등록
    if (!animationDone) {
        Choreographer.getInstance().postFrameCallback(this)
    }
}
```

VSync 기반 애니메이션에서 Choreographer를 사용하면 `postDelayed(16)`보다 정확하다. `postDelayed(16)`은 실행 타이밍이 VSync와 맞지 않을 수 있고, 누적 오차가 생긴다.

내부 흐름:

```
postFrameCallback(callback) 호출
    │
    ├─ 동기 배리어 삽입
    │
    ├─ SurfaceFlinger에 VSync 구독 요청
    │
VSync 신호 (16ms 주기)
    │
    ├─ DisplayEventReceiver.onVsync() (네이티브 → Java)
    │
    ├─ 비동기 Message로 mFrameDisplayEventReceiver 등록
    │
    ├─ dispatchVsync()
    │
    └─ doFrame()
           ├─ CALLBACK_INPUT 처리
           ├─ CALLBACK_ANIMATION 처리  ← postFrameCallback 콜백 여기
           ├─ CALLBACK_INSETS_ANIMATION
           ├─ CALLBACK_TRAVERSAL (measure/layout/draw)
           └─ CALLBACK_COMMIT
```

### HandlerThread 우선순위 설정

```kotlin
// 일반 백그라운드 작업
HandlerThread("IoThread", Process.THREAD_PRIORITY_BACKGROUND)

// 오디오 처리 (더 높은 우선순위)
HandlerThread("AudioThread", Process.THREAD_PRIORITY_AUDIO)

// 기본값 (메인 스레드와 동일)
HandlerThread("DefaultThread")  // THREAD_PRIORITY_DEFAULT

// 우선순위 상수 (낮을수록 높은 우선순위)
// THREAD_PRIORITY_URGENT_AUDIO = -19
// THREAD_PRIORITY_AUDIO       = -16
// THREAD_PRIORITY_FOREGROUND  = -2
// THREAD_PRIORITY_DEFAULT     =  0
// THREAD_PRIORITY_BACKGROUND  = 10 (가장 낮음)
```

---

## 💻 실험으로 확인하기

### HandlerThread 생명 확인

```bash
# HandlerThread 이름으로 스레드 확인
adb shell ps -T -p <pid> | grep -E "NetworkThread|IoThread"

# 스레드 목록과 우선순위 확인
adb shell cat /proc/<pid>/task/*/stat | \
  awk '{print $1, $2, $18}' | head -20
# 출력: tid (name) priority
```

### 코루틴 디스패치 측정

```kotlin
// Dispatchers.Main 디스패치 오버헤드 측정
val start = SystemClock.elapsedRealtimeNanos()
withContext(Dispatchers.Main) {
    val end = SystemClock.elapsedRealtimeNanos()
    Log.d("Dispatch", "Dispatchers.Main 전환 비용: ${(end - start) / 1000}μs")
}
// 일반적으로 수십 ~ 수백 μs 범위
```

### Choreographer 콜백 타이밍 측정

```kotlin
var lastFrameNanos = 0L
var frameCount = 0

val frameCallback = object : Choreographer.FrameCallback {
    override fun doFrame(frameTimeNanos: Long) {
        if (lastFrameNanos != 0L) {
            val deltaMs = (frameTimeNanos - lastFrameNanos) / 1_000_000
            Log.d("Frame", "프레임 간격: ${deltaMs}ms (목표: 16ms)")
        }
        lastFrameNanos = frameTimeNanos
        frameCount++
        if (frameCount < 120) {  // 2초 동안 측정
            Choreographer.getInstance().postFrameCallback(this)
        }
    }
}
Choreographer.getInstance().postFrameCallback(frameCallback)
```

```bash
# logcat으로 프레임 간격 확인
adb logcat -v time | grep "Frame: 프레임 간격"
```

### Perfetto로 HandlerThread 작업 가시화

```bash
adb shell perfetto -o /data/misc/perfetto-traces/trace.pb -t 5s \
  sched freq idle am gfx

# ui.perfetto.dev에서:
# - "NetworkThread" 트랙에서 백그라운드 작업 슬라이스 확인
# - "main" 트랙에서 마샬링 후 UI 업데이트 슬라이스 확인
# - 두 트랙의 시간 관계로 마샬링 지연 측정
```

---

## ⚡ 성능 임팩트

| 패턴 | 마샬링 비용 | 추천 상황 |
|------|-----------|----------|
| `mainHandler.post()` | ~수십 μs | 단순 결과 전달 |
| `runOnUiThread()` | ~수십 μs | Activity 내부 |
| `Dispatchers.Main` | ~수십~수백 μs | Kotlin 코루틴 사용 시 |
| `View.post()` | ~수십 μs | 특정 뷰 업데이트 |

마샬링 자체의 비용은 무시할 수 있다. 진짜 비용은 메인 스레드가 해당 post를 처리할 준비가 되기까지의 **대기 시간**이다. 메인 스레드가 다른 메시지를 처리 중이라면, post한 Runnable은 그게 끝날 때까지 큐에서 기다린다.

### HandlerThread vs ExecutorService

| 항목 | HandlerThread | ExecutorService |
|------|--------------|-----------------|
| 스레드 수 | 1 (단일) | 설정 가능 (풀) |
| 메시지 순서 | 보장 | 보장 안 됨 |
| 지연 실행 | `postDelayed` 지원 | 별도 구현 필요 |
| 취소 | `removeCallbacks` | `Future.cancel` |
| 오버헤드 | 낮음 | 낮음 |
| 사용 사례 | 순서 중요, 단일 배경 스레드 | 병렬 처리, 스레드 풀 |

---

## 🤔 트레이드오프

**HandlerThread의 장점:**
- Looper를 가진 완전한 스레드 — Handler와 완벽하게 통합
- 메시지 순서 보장
- `postDelayed` 기본 지원
- 공식 프레임워크 클래스로 안정적

**단점:**
- 단일 스레드 — 병렬 처리 불가
- Kotlin 코루틴 시대에는 `Dispatchers.IO` + `Dispatchers.Main`이 더 간결

**현대적 권장 패턴:**
```kotlin
// Kotlin 코루틴으로 같은 패턴을 더 간결하게
viewModelScope.launch {
    val result = withContext(Dispatchers.IO) {
        fetchFromNetwork()  // IO 스레드에서 실행
    }
    // 코루틴 스코프가 Main이므로 이미 메인 스레드
    textView.text = result
}
```

이 코드에서 `withContext(Dispatchers.IO)`는 스레드 풀에서 실행되고, `withContext` 블록이 끝나면 자동으로 `Dispatchers.Main`(메인 Looper)으로 돌아온다. HandlerThread를 직접 관리할 필요가 없다.

---

## 📌 핵심 정리

```
HandlerThread
  = Thread + Looper + 동기화된 초기화
  start() 후 getLooper()로 Looper 취득
  Handler(handlerThread.looper)로 백그라운드에 작업 전달
  quitSafely()로 종료 (처리 중 메시지 완료 후)

메인 스레드 마샬링 방법 (모두 동일한 메커니즘)
  Handler(Looper.getMainLooper()).post { ... }
  Activity.runOnUiThread { ... }
  View.post { ... }
  withContext(Dispatchers.Main) { ... }
  LiveData.postValue(value)

Dispatchers.Main 내부
  = Handler(Looper.getMainLooper()).post(block)
  코루틴 취소 시 removeCallbacks 자동 호출

Choreographer.postFrameCallback
  다음 VSync에 콜백 실행 (≈ 16ms 후)
  postDelayed(16)보다 정확: VSync 타임스탬프 기준
  애니메이션 루프에 권장

핵심 규칙
  백그라운드 스레드에서 UI 접근 금지
  무거운 작업은 HandlerThread / Dispatchers.IO로 위임
  결과는 반드시 mainHandler.post 또는 Dispatchers.Main으로 마샬링
```

---

## 🤔 생각해볼 문제

**Q1.** `HandlerThread.quitSafely()`와 `quit()`의 차이는 무엇이며, 언제 각각을 써야 하는가?

> 💡 **해설:** `quit()`은 큐에 남아있는 메시지를 모두 버리고 즉시 Looper를 종료한다. `quitSafely()`는 현재 시각(`SystemClock.uptimeMillis()`)보다 미래 시각(`when`)의 메시지만 버리고, 이미 실행 가능한(현재 시각 이전) 메시지는 모두 처리한 후 종료한다. 일반적으로 `quitSafely()`가 안전하다. 예를 들어 DB 쓰기 작업이 큐에 남아있는 상황에서 `quit()`을 호출하면 데이터가 유실될 수 있다. `quit()`을 써야 하는 경우는 즉각적인 종료가 필요하고 미처리 메시지가 안전하게 버려도 되는 것임을 보장할 수 있을 때다. `onDestroy()`에서는 항상 `quitSafely()`를 권장한다.

**Q2.** `Dispatchers.Main.immediate`는 일반 `Dispatchers.Main`과 무엇이 다른가?

> 💡 **해설:** `Dispatchers.Main`은 항상 `Handler.post(block)`으로 디스패치한다. 즉, 이미 메인 스레드에 있어도 현재 콜스택을 완료한 후 다음 루프 사이클에서 실행된다. `Dispatchers.Main.immediate`는 이미 메인 스레드에 있다면 즉시(`immediate`) 실행하고, 아니면 `post()`로 디스패치한다. 이는 `Activity.runOnUiThread()`의 동작과 같다. 성능 면에서 `Dispatchers.Main.immediate`가 불필요한 메시지 큐 라운드트립을 피할 수 있어 유리하다. Jetpack Compose, Lifecycle, ViewModel 등 Jetpack 라이브러리 내부에서는 `Dispatchers.Main.immediate`를 선호한다.

**Q3.** `Choreographer.postFrameCallback`으로 등록한 콜백이 실행되지 않는 경우는 어떤 상황인가?

> 💡 **해설:** 세 가지 주요 상황이 있다. 첫째, 앱이 포커스를 잃거나 Surface가 비활성화되면 Choreographer는 VSync를 받지 않으므로 콜백이 실행되지 않는다. 등록된 콜백은 다시 포커스를 받을 때까지 보류된다. 둘째, 화면이 꺼지거나(`SCREEN_OFF`) DisplayPowerController가 디스플레이를 끄면 VSync 공급이 중단된다. 셋째, `postFrameCallback`을 호출한 Looper가 `quit()`되면 콜백이 처리되지 않는다. 이런 경우를 다루기 위해 애니메이션 라이브러리는 `ObjectAnimator`나 `ValueAnimator` 같은 고수준 API를 사용하며, 이 API들은 화면 상태를 `AnimationHandler`가 추적해 VSync가 없을 때 콜백을 보관하고 복원된 후 다시 스케줄한다.

---

<div align="center">

**[⬅️ 이전: 메시지 처리와 epoll](./04-epoll-wait.md)** | **[다음: ANR의 메커니즘 ➡️](./06-anr-mechanism.md)**

</div>
