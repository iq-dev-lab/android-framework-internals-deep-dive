# MessageQueue — 정렬된 단방향 리스트와 동기 배리어

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `Message`는 내부적으로 어떤 자료구조로 관리되는가?
- `postDelayed()`로 보낸 메시지는 큐 어디에 삽입되는가?
- 동기 배리어(sync barrier)란 무엇이며 어떻게 일반 메시지를 차단하는가?
- Choreographer가 왜 동기 배리어와 비동기 메시지를 함께 사용하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 다양한 시점의 메시지를 순서대로 처리해야 한다

메인 스레드에는 다양한 종류의 메시지가 쏟아진다.

- 지금 당장 처리해야 하는 터치 이벤트
- 100ms 후에 처리할 애니메이션 업데이트
- 500ms 후의 `postDelayed` 작업
- VSync 신호가 도착했을 때만 처리해야 하는 프레임 렌더링

이 모든 메시지를 올바른 순서로, 올바른 시점에 처리하는 자료구조가 `MessageQueue`다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "큐는 FIFO 순서로 처리된다"

```kotlin
// 이렇게 올려도 1이 반드시 2보다 먼저 처리된다고 생각하지만...
handler.post { println("1") }
handler.postDelayed({ println("2") }, 100)
handler.postDelayed({ println("3") }, 50)

// 실제 순서: 1 → 3 → 2
// (3은 50ms 후, 2는 100ms 후이므로 3이 먼저 처리된다)
```

MessageQueue는 삽입 순서가 아니라 `when`(실행 예정 시각) 기준으로 정렬된다.

### Before: "Handler.post()는 즉시 실행된다"

```kotlin
handler.post { println("실행됨") }
println("이게 먼저 출력될까?")
// 출력: "이게 먼저 출력될까?" → "실행됨"
```

`post()`는 메시지를 큐에 올릴 뿐이다. 큐에서 꺼내 처리되는 시점은 현재 실행 중인 메시지가 끝난 이후다.

---

## ✨ 올바른 이해와 사용

MessageQueue는 `when` 필드 기준으로 정렬된 **단방향 연결 리스트**(singly linked list)다. 새 메시지는 `when` 값에 맞는 위치에 삽입된다. `Looper`는 항상 리스트 맨 앞(`mMessages`)의 메시지를 꺼내 처리한다. 맨 앞 메시지의 `when`이 아직 오지 않았다면 해당 시각까지 `epoll_wait`으로 잠든다.

동기 배리어는 이 순서 위에 "우선 통로"를 제공하는 특수 메커니즘이다.

---

## 🔬 내부 동작 원리

### Message 자료구조

```java
// frameworks/base/core/java/android/os/Message.java

public final class Message implements Parcelable {
    public int what;           // 메시지 종류 식별자
    public int arg1;           // 간단한 int 인자
    public int arg2;
    public Object obj;         // 복잡한 인자
    public Messenger replyTo;  // 응답 핸들러 (선택)
    public int sendingUid;     // 보낸 앱의 UID

    // 내부 필드
    long when;                 // 처리 예정 시각 (uptimeMillis)
    Bundle data;
    Handler target;            // 처리할 Handler (null이면 배리어)
    Runnable callback;

    // 연결 리스트의 다음 노드
    Message next;

    // 객체 풀 (재사용)
    private static final Object sPoolSync = new Object();
    private static Message sPool;
    private static int sPoolSize = 0;
    private static final int MAX_POOL_SIZE = 50;
    int flags;
    // FLAG_IN_USE = 1 << 0
    // FLAG_ASYNCHRONOUS = 1 << 1  ← 비동기 메시지 표시
}
```

`target == null`인 Message는 동기 배리어다. `FLAG_ASYNCHRONOUS` 플래그가 설정된 Message는 비동기 메시지다.

### enqueueMessage — 정렬 삽입

```java
// frameworks/base/core/java/android/os/MessageQueue.java

boolean enqueueMessage(Message msg, long when) {
    // ...유효성 검사...

    synchronized (this) {
        msg.markInUse();
        msg.when = when;

        Message p = mMessages;  // 현재 큐의 맨 앞
        boolean needWake;

        if (p == null || when == 0 || when < p.when) {
            // 큐가 비어있거나, 즉시 처리이거나,
            // 새 메시지가 맨 앞보다 빠르면 → 맨 앞에 삽입
            msg.next = p;
            mMessages = msg;
            needWake = mBlocked;
        } else {
            // when 기준으로 적절한 위치를 찾아 삽입
            needWake = mBlocked && p.target == null
                    && msg.isAsynchronous();
            Message prev;
            for (;;) {
                prev = p;
                p = p.next;
                if (p == null || when < p.when) {
                    break;  // 삽입 위치 찾음
                }
                if (needWake && p.isAsynchronous()) {
                    needWake = false;
                }
            }
            msg.next = p;
            prev.next = msg;
        }

        if (needWake) {
            nativeWake(mPtr);  // epoll fd에 쓰기 → Looper 깨우기
        }
    }
    return true;
}
```

`postDelayed(r, 100)`은 `when = SystemClock.uptimeMillis() + 100`으로 계산해 이 함수에 전달한다. 100ms 후 메시지가 앞에 있는 메시지들보다 나중이라면 리스트 중간에 끼워 넣는다.

### 연결 리스트 시각화

```
postDelayed(A, 0ms)   → when=1000
postDelayed(B, 500ms) → when=1500
postDelayed(C, 200ms) → when=1200

결과 큐:
mMessages → [A, when=1000] → [C, when=1200] → [B, when=1500] → null

삽입 순서: A, B, C
처리 순서: A(1000ms), C(1200ms), B(1500ms)
```

### next() — 메시지 꺼내기

```java
// frameworks/base/core/java/android/os/MessageQueue.java

Message next() {
    final long ptr = mPtr;
    if (ptr == 0) {
        return null;  // 큐 종료됨
    }

    int pendingIdleHandlerCount = -1;
    int nextPollTimeoutMillis = 0;  // 첫 호출은 즉시 poll

    for (;;) {
        // epoll_wait으로 최대 nextPollTimeoutMillis ms 동안 잠든다
        // 0이면 즉시 반환, -1이면 무기한 대기
        nativePollOnce(ptr, nextPollTimeoutMillis);

        synchronized (this) {
            final long now = SystemClock.uptimeMillis();
            Message prevMsg = null;
            Message msg = mMessages;

            // 동기 배리어 처리
            if (msg != null && msg.target == null) {
                // 배리어 발견. 비동기 메시지가 나올 때까지 건너뜀
                do {
                    prevMsg = msg;
                    msg = msg.next;
                } while (msg != null && !msg.isAsynchronous());
            }

            if (msg != null) {
                if (now < msg.when) {
                    // 아직 시각이 안 됨 → 남은 시간만큼 대기
                    nextPollTimeoutMillis = (int) Math.min(
                        msg.when - now, Integer.MAX_VALUE);
                } else {
                    // 처리할 메시지 반환
                    mBlocked = false;
                    if (prevMsg != null) {
                        prevMsg.next = msg.next;
                    } else {
                        mMessages = msg.next;
                    }
                    msg.next = null;
                    msg.markInUse();
                    return msg;
                }
            } else {
                // 처리할 메시지 없음 → 무기한 대기
                nextPollTimeoutMillis = -1;
            }

            // ... IdleHandler 처리 (큐가 비었을 때 실행) ...
        }
    }
}
```

### 동기 배리어(Sync Barrier) — VSync 우선 처리

동기 배리어는 `target == null`인 특수 Message다. 큐에 배리어가 있으면 `next()`는 일반(동기) 메시지를 건너뛰고 `FLAG_ASYNCHRONOUS`가 설정된 비동기 메시지만 반환한다.

```java
// frameworks/base/core/java/android/os/MessageQueue.java

// 배리어 삽입 (앱이 직접 호출할 수 없음 - @hide)
public int postSyncBarrier() {
    return postSyncBarrier(SystemClock.uptimeMillis());
}

private int postSyncBarrier(long when) {
    synchronized (this) {
        final int token = mNextBarrierToken++;
        final Message msg = Message.obtain();
        msg.markInUse();
        msg.when = when;
        msg.arg1 = token;
        // target을 설정하지 않음 → 배리어임을 표시

        // when 기준으로 삽입
        Message prev = null;
        Message p = mMessages;
        if (when != 0) {
            while (p != null && p.when <= when) {
                prev = p;
                p = p.next;
            }
        }
        if (prev != null) {
            msg.next = p;
            prev.next = msg;
        } else {
            msg.next = p;
            mMessages = msg;
        }
        return token;
    }
}

// 배리어 제거
public void removeSyncBarrier(int token) {
    synchronized (this) {
        // token으로 배리어 Message를 찾아 제거
        // ...
    }
}
```

비동기 메시지로 표시하는 방법:

```java
// frameworks/base/core/java/android/os/Message.java

public void setAsynchronous(boolean async) {
    if (async) {
        flags |= FLAG_ASYNCHRONOUS;
    } else {
        flags &= ~FLAG_ASYNCHRONOUS;
    }
}

public boolean isAsynchronous() {
    return (flags & FLAG_ASYNCHRONOUS) != 0;
}
```

### Choreographer가 동기 배리어를 쓰는 이유

Choreographer는 VSync 신호를 기반으로 프레임 렌더링을 조율한다. VSync가 도착하면 **반드시 이번 프레임 내에** 화면을 그려야 한다. 그런데 큐에 일반 메시지가 쌓여 있으면 렌더링 콜백이 늦게 처리될 수 있다.

```
// 배리어 없이 큐가 이런 상태라면:
[일반 메시지 A, 100ms] → [일반 메시지 B, 100ms] → [렌더링 콜백, 100ms]

→ A, B 처리 후 렌더링 콜백. 16ms를 초과해 프레임 드롭!
```

```java
// frameworks/base/core/java/android/view/Choreographer.java (단순화)

void scheduleFrameLocked(long now) {
    if (!mFrameScheduled) {
        mFrameScheduled = true;

        // 1. 동기 배리어 삽입 → 일반 메시지 차단
        mTraversalBarrier = mHandler.getLooper().getQueue()
                .postSyncBarrier();

        // 2. VSync 요청 (DisplayEventReceiver)
        mDisplayEventReceiver.scheduleVsync();

        // → VSync 도착 시 onVsync() 콜백
    }
}

void onVsync(long timestampNanos, ...) {
    // 3. 비동기 메시지로 프레임 콜백 등록
    //    → 배리어를 뛰어넘어 우선 처리
    Message msg = Message.obtain(mHandler, mFrameDisplayEventReceiver);
    msg.setAsynchronous(true);  // ← 비동기 표시
    mHandler.sendMessageAtTime(msg, timestampNanos / 1000000);
}

// 4. 프레임 처리 후 배리어 제거
void doFrame(...) {
    mHandler.getLooper().getQueue()
            .removeSyncBarrier(mTraversalBarrier);
    // 이제 일반 메시지가 다시 처리됨
    // ...measure, layout, draw...
}
```

전체 흐름:

```
VSync 예정
    │
    ├─ postSyncBarrier()           → 큐에 배리어 삽입
    │
    │  [배리어] → [일반 A] → [일반 B] → [일반 C]
    │
    ├─ VSync 신호 도착
    │
    ├─ 비동기 Message(프레임 콜백) 삽입
    │
    │  [배리어] → [비동기 프레임] → [일반 A] → [일반 B] → [일반 C]
    │
    │  next()가 배리어를 만나 비동기만 통과 → [비동기 프레임] 반환
    │
    ├─ doFrame() 실행 → measure/layout/draw
    │
    └─ removeSyncBarrier()         → 일반 메시지 처리 재개
```

### IdleHandler — 큐가 빌 때 실행되는 훅

MessageQueue가 비었거나 다음 메시지까지 시간이 남았을 때 실행할 수 있는 콜백이다.

```java
// 등록
Looper.myQueue().addIdleHandler(new MessageQueue.IdleHandler() {
    @Override
    public boolean queueIdle() {
        // 큐가 비었을 때 실행
        // true 반환: 다음에도 실행
        // false 반환: 한 번만 실행 후 제거
        return false;
    }
});
```

ActivityThread는 GC 힌트나 트림 작업 등 긴급하지 않은 정리를 IdleHandler로 처리한다.

---

## 💻 실험으로 확인하기

### postDelayed 정렬 순서 직접 확인

```kotlin
val handler = Handler(Looper.getMainLooper())
val start = SystemClock.uptimeMillis()

handler.postDelayed({ Log.d("Q", "C 실행 (500ms)") }, 500)
handler.postDelayed({ Log.d("Q", "A 실행 (100ms)") }, 100)
handler.postDelayed({ Log.d("Q", "B 실행 (300ms)") }, 300)
handler.post { Log.d("Q", "즉시 실행") }

// 출력 순서: 즉시 → A(100ms) → B(300ms) → C(500ms)
```

### 동기 배리어가 적용되는 모습 관찰

Perfetto로 트레이스를 캡처하면 `Choreographer#doFrame`, `traversal`, `draw` 슬라이스를 볼 수 있다.

```bash
adb shell perfetto -o /data/misc/perfetto-traces/trace.pb -t 5s \
  sched gfx view input am

# 캡처 후 ui.perfetto.dev 에서 열기
# "Choreographer#doFrame" 슬라이스: VSync부터 doFrame까지 시간 확인
# 메인 스레드 트랙에서 배리어 구간 동안 일반 메시지가 처리되지 않음을 확인
```

### 큐 상태 간접 확인

```bash
# ANR 덤프에서 큐 상태 관찰
adb shell kill -3 <pid>
adb shell cat /data/anr/traces.txt | grep -A 20 "\"main\""

# Looper 통계 (API 26+)
adb shell dumpsys activity <package> | grep -i "looper\|handler"
```

---

## ⚡ 성능 임팩트

| 항목 | 측정값 | 비고 |
|------|--------|------|
| `enqueueMessage` 시간 | ~수 μs | 정렬 삽입. 큐가 길수록 증가 |
| `next()` 복귀 지연 | ~수 μs | `epoll_wait` 깨어남 비용 |
| 동기 배리어 스캔 비용 | O(비동기 메시지까지 거리) | 큐 앞에 일반 메시지가 많으면 비용 증가 |
| 비동기 메시지 vs 일반 | ~동일 | 배리어가 없으면 차이 없음 |

배리어가 장시간 유지되면 일반 메시지가 처리되지 않아 앱이 응답 불능 상태가 될 수 있다. Choreographer는 항상 `doFrame` 후 배리어를 제거한다.

---

## 🤔 트레이드오프

**단방향 연결 리스트 선택 이유:**
- 삽입이 O(삽입 위치까지)로 우선순위 큐(PriorityQueue)와 비슷하지만 구현이 단순
- 메모리 오버헤드가 적음 (배열 기반 힙 vs 포인터)
- 맨 앞 제거가 O(1)

**배리어의 양날:**
- 장점: 렌더링 우선 처리로 프레임 드롭 방지
- 단점: 배리어 제거 누락 시 모든 일반 메시지가 영원히 차단됨. `removeSyncBarrier`를 `finally` 블록에서 반드시 호출해야 하는 이유가 여기에 있다.

**일반 앱에서 비동기 메시지를 쓰면?**
API 22부터 `Handler(looper, callback, true)`로 비동기 Handler를 만들 수 있지만, 배리어 없는 상황에서는 일반 메시지와 동작이 같다. 배리어를 임의로 삽입하는 `postSyncBarrier()`는 `@hide`(시스템 내부용)이므로 일반 앱에서 사용하면 안 된다.

---

## 📌 핵심 정리

```
MessageQueue 구조
  - when(처리 시각) 기준 정렬된 단방향 연결 리스트
  - FIFO가 아니라 시간 기준 정렬
  - Message.next로 연결, mMessages가 헤드

enqueueMessage
  - when 위치에 정렬 삽입
  - 처리 시각 이전이면 epoll_wait으로 대기 (04번 문서)

동기 배리어 (Sync Barrier)
  - target == null인 특수 Message
  - 활성화되면 next()가 비동기(FLAG_ASYNCHRONOUS) 메시지만 반환
  - Choreographer: VSync 직전 삽입, doFrame 후 제거

비동기 메시지
  - FLAG_ASYNCHRONOUS 설정된 Message
  - 배리어 없으면 일반 메시지와 동일하게 처리
  - 배리어 있으면 일반 메시지를 건너뛰고 우선 처리

핵심 규칙
  - 배리어 삽입 후 반드시 removeSyncBarrier() 호출
  - postSyncBarrier()는 @hide — 앱에서 직접 사용 금지
  - IdleHandler로 큐가 빌 때 긴급하지 않은 작업 처리 가능
```

---

## 🤔 생각해볼 문제

**Q1.** `handler.postDelayed(r, 0)`과 `handler.post(r)`의 차이는 무엇인가? 같은 동작인가?

> 💡 **해설:** 기능적으로 동일하다. `post(r)`은 내부적으로 `sendMessageDelayed(msg, 0)`을 호출하고, 이는 `when = SystemClock.uptimeMillis() + 0`으로 계산해 `enqueueMessage`에 전달한다. `postDelayed(r, 0)`도 동일한 경로를 거친다. 두 메서드 모두 현재 실행 중인 메시지가 끝난 직후 처리된다. 중요한 것은 두 방식 모두 **현재 호출 스택이 아닌 다음 루프 사이클에서 실행된다는 점**이다. 즉, `post(r)`을 호출한 다음 줄의 코드가 `r` 내부 코드보다 먼저 실행된다.

**Q2.** 배리어가 삽입된 상태에서 `postAtFrontOfQueue()`를 호출하면 메시지가 처리되는가?

> 💡 **해설:** `postAtFrontOfQueue()`는 `when = 0`으로 메시지를 큐 맨 앞에 삽입한다. 그런데 배리어도 `when` 기준으로 삽입되며, 배리어의 `when`이 현재 시각으로 설정된다. `when = 0`인 메시지는 배리어보다 앞에 삽입될 수 있다. 그 경우 `next()`가 배리어를 만나기 전에 `when = 0` 메시지를 반환하므로, 그 메시지는 처리된다. 그러나 배리어 이후에 삽입된 메시지는 비동기가 아니라면 차단된다. `postAtFrontOfQueue()`가 항상 배리어를 우회하리라는 보장은 없으며, 배리어 삽입 시각 이후라면 차단될 수 있다. 이것이 Choreographer가 배리어를 `scheduleVsync()` 직전에 삽입하는 이유이기도 하다.

**Q3.** 앱이 백그라운드로 가면 Choreographer는 계속 VSync를 요청하고 배리어를 삽입하는가?

> 💡 **해설:** 그렇지 않다. 앱이 포커스를 잃으면 `WindowManager`는 Surface를 비활성화하고, Choreographer는 더 이상 VSync를 받지 않는다. 정확히는, 백그라운드 앱의 `ViewRootImpl`은 `scheduleTraversals()`를 호출하지 않으므로 Choreographer에 새 프레임 콜백이 등록되지 않고, 배리어도 삽입되지 않는다. 만약 백그라운드에서도 계속 배리어를 삽입하고 제거하지 않으면, 메인 루프의 일반 메시지가 전부 차단되어 `BroadcastReceiver`, `Service` 콜백 등이 처리되지 않고 ANR이 발생할 것이다. 시스템은 이를 방지하기 위해 화면 가시성과 렌더링 스케줄을 긴밀하게 연결한다.

---

<div align="center">

**[⬅️ 이전: 메인 스레드 루프](./01-main-thread-loop.md)** | **[다음: Handler ➡️](./03-handler.md)**

</div>
