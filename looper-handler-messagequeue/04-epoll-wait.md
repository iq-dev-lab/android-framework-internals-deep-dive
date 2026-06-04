# 메시지 처리와 epoll — 큐가 비면 잠든다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- 메인 스레드는 대기 중에 CPU를 얼마나 사용하는가?
- `nativePollOnce`는 정확히 무엇을 하는가?
- 외부 이벤트(입력·VSync·센서)는 어떻게 메시지 큐를 깨우는가?
- `postDelayed`의 타임아웃은 어떻게 정확히 계산되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 메시지가 없을 때 어떻게 해야 하는가

메인 루프가 `for (;;)`로 무한히 돌고 있다면, 처리할 메시지가 없는 순간에도 CPU를 계속 소모하게 된다. 이를 **바쁜 대기(busy-waiting)**라고 한다. 스마트폰에서 이런 방식을 쓰면 배터리가 순식간에 소진된다.

해결책은 처리할 메시지가 없을 때 커널 수준에서 스레드를 잠재우고, 새 메시지나 이벤트가 도착하면 깨우는 것이다. 이것이 `epoll`이 담당하는 역할이다.

```
바쁜 대기 (❌):
  while (true) { 메시지 있나? 없으면 다시 확인... }
  → CPU 100% 점유, 배터리 소진

epoll 기반 대기 (✅):
  epoll_wait() → 커널이 스레드 재워둠 → 이벤트 오면 깨워줌
  → CPU 0%, 배터리 절약
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "Looper.loop()은 CPU를 계속 잡아먹는다"

많은 개발자가 메인 스레드가 `for (;;)` 루프 안에 있으므로 항상 CPU를 소모한다고 오해한다. 실제로는 메시지가 없을 때 `MessageQueue.next()` 안에서 `epoll_wait`으로 블록되어 CPU를 전혀 사용하지 않는다.

### Before: "sleep(ms)로 다음 메시지까지 대기한다"

`Thread.sleep()`이 아니다. `Thread.sleep()`은 자바 수준의 대기로 시그널에 의해 깨어날 수 없다. `epoll_wait`은 커널 레벨에서 특정 파일 디스크립터(fd)에 이벤트가 발생하면 즉시 깨어나는 정밀한 대기 메커니즘이다.

---

## ✨ 올바른 이해와 사용

메인 스레드의 대기는 `MessageQueue.nativePollOnce()`가 담당하며, 이는 네이티브 코드에서 `epoll_wait`을 호출한다. 입력 이벤트, VSync, 센서 데이터 등이 도착하는 fd가 epoll에 등록되어 있으므로, 어떤 이벤트가 도착해도 즉시 깨어난다.

---

## 🔬 내부 동작 원리

### Java → Native 경로

```java
// frameworks/base/core/java/android/os/MessageQueue.java

Message next() {
    final long ptr = mPtr;  // 네이티브 NativeMessageQueue 포인터
    // ...

    for (;;) {
        // Java → JNI → 네이티브 epoll_wait
        // nextPollTimeoutMillis:
        //   0  → 즉시 반환 (처리할 메시지가 있을 수 있음)
        //  -1  → 무기한 대기 (새 메시지 올 때까지)
        //  N>0 → 최대 N밀리초 대기 (지연 메시지 타임아웃)
        nativePollOnce(ptr, nextPollTimeoutMillis);

        synchronized (this) {
            final long now = SystemClock.uptimeMillis();
            // ...

            if (msg != null) {
                if (now < msg.when) {
                    // 다음 메시지의 실행 시각까지 남은 시간 계산
                    nextPollTimeoutMillis = (int) Math.min(
                        msg.when - now, Integer.MAX_VALUE);
                } else {
                    mBlocked = false;
                    // 메시지 반환 (처리)
                    return msg;
                }
            } else {
                // 처리할 메시지 없음 → 무기한 대기
                nextPollTimeoutMillis = -1;
            }
        }
    }
}
```

`nextPollTimeoutMillis`가 `postDelayed`와 직접 연결된다. 100ms 후 메시지가 있다면 `nextPollTimeoutMillis = 100`으로 설정하고 `epoll_wait(timeout=100ms)`을 호출한다.

### 네이티브 Looper — epoll 핵심

```cpp
// system/core/libutils/Looper.cpp (단순화)

int Looper::pollInner(int timeoutMillis) {
    // ...

    struct epoll_event eventItems[EPOLL_MAX_EVENTS];

    // 핵심: epoll_wait 호출
    // mEpollFd: epoll 인스턴스
    // eventItems: 이벤트가 담길 버퍼
    // EPOLL_MAX_EVENTS: 한 번에 처리할 최대 이벤트 수
    // timeoutMillis: 대기 시간 (-1이면 무기한)
    int eventCount = epoll_wait(mEpollFd, eventItems,
                                EPOLL_MAX_EVENTS, timeoutMillis);

    if (eventCount < 0) {
        // 오류 또는 EINTR (시그널에 의한 인터럽트)
        result = POLL_ERROR;
        goto Done;
    }

    if (eventCount == 0) {
        // 타임아웃: 지연 메시지의 실행 시각 도달
        result = POLL_TIMEOUT;
        goto Done;
    }

    // 이벤트 처리
    for (int i = 0; i < eventCount; i++) {
        int fd = eventItems[i].data.fd;
        uint32_t epollEvents = eventItems[i].events;

        if (fd == mWakeEventFd) {
            // Java 측이 nativeWake()를 호출해 깨운 경우
            // (새 메시지 enqueue 시)
            awoken();  // eventfd 값 초기화
        } else {
            // 외부 fd의 이벤트 처리
            // ...
        }
    }

Done:
    // 등록된 MessageEnvelope와 Response 처리
    // ...
    return result;
}
```

### epoll 인스턴스 초기화

```cpp
// system/core/libutils/Looper.cpp

Looper::Looper(bool allowNonCallbacks) : ... {
    // 1. wakeEventFd 생성: Java가 Looper를 깨울 때 사용
    mWakeEventFd = eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC);

    // 2. epoll 인스턴스 생성
    mEpollFd = epoll_create1(EPOLL_CLOEXEC);

    // 3. wakeEventFd를 epoll에 등록
    struct epoll_event wakeEvent;
    wakeEvent.events = EPOLLIN;
    wakeEvent.data.fd = mWakeEventFd;
    epoll_ctl(mEpollFd, EPOLL_CTL_ADD, mWakeEventFd, &wakeEvent);
}
```

### 외부 fd 등록 — 입력·센서·VSync 깨우기

안드로이드 입력 시스템(`InputDispatcher`), 센서 HAL, `DisplayEventReceiver`(VSync)는 각자의 fd를 Looper의 epoll에 등록한다.

```cpp
// system/core/libutils/Looper.cpp

int Looper::addFd(int fd, int ident, int events,
                  const sp<LooperCallback>& callback, void* data) {
    // fd를 epoll에 EPOLLIN/EPOLLOUT 등 이벤트와 함께 등록
    struct epoll_event eventItem;
    eventItem.events = epollEvents;
    eventItem.data.fd = fd;
    epoll_ctl(mEpollFd, EPOLL_CTL_ADD, fd, &eventItem);
    // ...
}
```

#### 입력 이벤트 흐름

```
터치 발생
    │
    ▼
Linux kernel input subsystem
    │  /dev/input/eventX
    ▼
InputReader (system_server, InputFlinger)
    │
    ▼
InputDispatcher (system_server)
    │  socket 또는 shared memory
    ▼
앱 프로세스의 InputChannel fd
    │
    ▼
Looper.addFd(inputChannel.fd, ...)   ← epoll에 등록
    │
    ▼
터치 발생 → fd에 데이터 → epoll_wait 깨어남
    │
    ▼
NativeInputEventReceiver::handleEvent()
    │
    ▼
ViewRootImpl → View.dispatchTouchEvent()
```

#### VSync 흐름

```
DisplayEventReceiver.scheduleVsync() 호출
    │
    ▼
SurfaceFlinger에 VSync 구독 등록
    │
VSync 도착 (16ms 주기)
    │
    ▼
앱 프로세스의 DisplayEventReceiver fd에 데이터
    │  (epoll에 등록된 fd)
    ▼
epoll_wait 즉시 깨어남
    │
    ▼
Choreographer.onVsync()
    │
    ▼
프레임 콜백 처리 → doFrame() → measure/layout/draw
```

### Java 측에서 Looper를 깨우는 방법

새 메시지를 큐에 삽입할 때 Looper가 `epoll_wait`에서 자고 있다면 깨워야 한다.

```java
// frameworks/base/core/java/android/os/MessageQueue.java

boolean enqueueMessage(Message msg, long when) {
    synchronized (this) {
        // ...삽입 로직...

        boolean needWake = mBlocked && p.target == null;

        if (needWake) {
            nativeWake(mPtr);  // native 호출
        }
    }
}
```

```cpp
// system/core/libutils/Looper.cpp

void Looper::wake() {
    // mWakeEventFd에 1을 쓴다
    // → epoll이 EPOLLIN 이벤트를 감지 → epoll_wait 반환
    uint64_t inc = 1;
    ssize_t nWrite = TEMP_FAILURE_RETRY(
        write(mWakeEventFd, &inc, sizeof(uint64_t)));
    // ...
}
```

`eventfd`에 쓰기 → epoll이 즉시 감지 → `epoll_wait` 반환 → 메시지 처리. 이것이 새 메시지가 즉시 처리되는 메커니즘이다.

### 전체 흐름 시각화

```
메인 스레드 상태 전환:

RUNNING (메시지 처리 중)
    │
    │ 메시지 처리 완료
    ▼
next() 호출
    │
    │ 다음 메시지까지 시간 계산
    ▼
nativePollOnce(timeout)
    │
    │ epoll_wait(mEpollFd, events, timeout)
    ▼
SLEEPING (커널이 스레드 블록)
    │
    │ 이벤트 발생:
    │  ① 새 메시지 → nativeWake → mWakeEventFd write
    │  ② 지연 메시지 타임아웃 도달
    │  ③ 입력 이벤트 → InputChannel fd
    │  ④ VSync → DisplayEventReceiver fd
    │  ⑤ 센서 데이터 → SensorEventQueue fd
    ▼
epoll_wait 반환 (eventCount > 0 또는 timeout)
    │
    ▼
RUNNING (메시지 또는 이벤트 처리)
```

---

## 💻 실험으로 확인하기

### CPU 사용량 측정: 유휴 vs 처리 중

```bash
# 앱이 유휴 상태일 때 CPU 측정
adb shell top -p <pid> -d 1

# 메인 스레드만 확인 (tid = pid = 메인 스레드)
adb shell cat /proc/<pid>/task/<tid>/stat

# 예시 출력 (S = Sleeping, 유휴 시)
# <pid> (main) S ...
# R = Running, D = Uninterruptible sleep
```

유휴 상태에서 메인 스레드는 `S` (Sleeping) 상태를 보인다.

### epoll fd 확인

```bash
# 앱의 열린 fd 목록
adb shell ls -la /proc/<pid>/fd | grep -E "epoll|event"

# 또는
adb shell cat /proc/<pid>/fdinfo/<epoll_fd>
# epoll에 등록된 fd와 이벤트 목록 출력
```

### Perfetto로 sleep/wake 주기 관찰

```bash
adb shell perfetto -o /data/misc/perfetto-traces/trace.pb -t 10s \
  sched freq idle am gfx view input

# ui.perfetto.dev에서 트레이스 열기
# "메인 스레드" 트랙에서:
#   - 파란색 슬라이스: RUNNING (메시지 처리 중)
#   - 회색/비어있음: SLEEPING (epoll_wait)
# 터치 이벤트 발생 시 즉시 슬라이스가 시작되는 것을 확인
```

### nativePollOnce 타임아웃 관찰

```kotlin
// 이 코드를 메인 스레드에서 실행하면
// MessageQueue는 정확히 2000ms 후를 계산해 epoll_wait 설정
Handler(Looper.getMainLooper()).postDelayed({
    Log.d("Timer", "2초 후 실행")
}, 2000)

// Perfetto의 "Looper" 또는 "nativePollOnce" 트랙에서
// 2초 동안 슬리핑 후 깨어나는 것을 확인할 수 있음
```

---

## ⚡ 성능 임팩트

| 상황 | CPU 사용률 | 설명 |
|------|-----------|------|
| 유휴 (메시지 없음) | ~0% | `epoll_wait` blocking |
| 16ms 프레임 처리 | 짧은 스파이크 | measure/layout/draw 동안만 |
| 60fps 애니메이션 | 프레임당 16ms 이내 | 나머지 시간은 sleep |
| 무거운 메시지 처리 | 높음 (1 코어) | 다른 메시지 처리 차단 |

`epoll_wait`에서 깨어나는 비용(context switch)은 수십 마이크로초 수준으로 매우 낮다. 이것이 안드로이드 앱이 유휴 시 배터리를 거의 소모하지 않는 핵심 이유다.

### postDelayed 타임아웃 정밀도

`postDelayed(r, 100)`의 타임아웃은 정확히 100ms가 아닐 수 있다.

```
오차 원인:
  1. epoll_wait 자체의 커널 스케줄링 지연 (~수ms)
  2. 현재 처리 중인 메시지가 길면 그만큼 지연
  3. 다른 앱의 CPU 경쟁으로 스케줄링 지연

실측:
  postDelayed(r, 100) → 실제 실행: 100ms ~ 115ms 범위
  (일반적인 조건에서)
```

정밀한 타이밍이 필요하다면 `AlarmManager`(시스템 알람) 또는 `System.nanoTime()` 기반 검증을 사용해야 한다.

---

## 🤔 트레이드오프

**epoll 기반 대기의 장점:**
- CPU 사용량 0% (유휴 시)
- 여러 fd를 동시에 감시 가능 (입력·VSync·센서 모두)
- 이벤트 발생 시 즉각적인 깨어남
- 타임아웃 지원으로 `postDelayed` 정밀 구현

**제약:**
- 한 스레드의 epoll이므로 단일 스레드 처리
- 하나의 무거운 콜백이 다른 모든 이벤트 응답을 차단
- ANR의 근본 원인: 입력 이벤트가 epoll로 도착했어도 현재 메시지 처리 중이면 대기해야 함

**설계 함의:**
메인 스레드에서 블로킹 IO나 무거운 연산을 하면 안 되는 이유가 여기에 있다. epoll이 아무리 빠르게 이벤트를 감지해도, 메인 스레드가 다른 일을 하고 있으면 그 이벤트는 처리될 수 없다.

---

## 📌 핵심 정리

```
epoll 기반 메시지 대기 흐름
  MessageQueue.next()
    → nativePollOnce(timeout)  ← JNI
    → Looper::pollInner()
    → epoll_wait(mEpollFd, events, timeout)
    → SLEEPING

깨어나는 조건
  ① 새 메시지 → enqueueMessage → nativeWake → eventfd write
  ② postDelayed 타임아웃 → epoll_wait timeout 반환
  ③ 입력 이벤트 → InputChannel fd 활성화
  ④ VSync → DisplayEventReceiver fd 활성화
  ⑤ 센서 데이터 → SensorEventQueue fd 활성화

타임아웃 계산
  nextPollTimeoutMillis = msg.when - SystemClock.uptimeMillis()
  없으면 -1 (무기한), 즉시면 0

CPU 사용량
  유휴: ~0% (epoll_wait blocking)
  처리: 처리하는 동안만 스파이크

핵심 결론
  메인 스레드가 "무한 루프"라도 배터리를 소모하지 않는 이유
  = epoll_wait으로 커널 레벨에서 잠자고 있기 때문
```

---

## 🤔 생각해볼 문제

**Q1.** `postDelayed(r, 0)`을 호출할 때와 `post(r)`을 호출할 때 `epoll_wait`에 주는 timeout 값은 어떻게 다른가?

> 💡 **해설:** 사실상 동일하다. 두 메서드 모두 `when = SystemClock.uptimeMillis() + 0 = 현재 시각`으로 메시지를 삽입한다. `next()`에서 `now >= msg.when`이 성립하므로 즉시 메시지를 반환하고, `epoll_wait`을 호출할 때 `nextPollTimeoutMillis = 0`으로 설정한다. `timeout = 0`인 `epoll_wait`은 즉시 반환한다(논블로킹 폴). 즉, 즉시 처리 메시지가 큐에 있으면 sleep 없이 곧바로 처리한다. 단, 현재 처리 중인 메시지가 있으면 그것이 끝날 때까지 기다린 후 처리된다.

**Q2.** 여러 fd(입력·센서·VSync)를 모두 하나의 epoll 인스턴스로 감시한다. 동시에 두 이벤트(입력 + VSync)가 발생하면 어떻게 처리되는가?

> 💡 **해설:** `epoll_wait`은 이벤트가 발생한 fd 목록을 `eventItems` 배열에 담아 반환한다. 두 이벤트가 동시에 발생하면 `eventCount = 2`로 반환되고, 루프에서 순서대로 처리한다. 단, 각 fd의 콜백은 메인 스레드에서 순차적으로 실행되며 병렬 처리되지 않는다. VSync와 입력 이벤트가 동시에 도착했을 경우, 처리 순서는 `eventItems` 배열의 순서에 따르며, 이는 일반적으로 epoll 이벤트가 준비된 순서로 결정된다. Choreographer의 동기 배리어가 없는 상황에서는 어떤 이벤트가 먼저 처리될지 보장되지 않는다. 바로 이 때문에 Choreographer는 VSync 처리를 보장하기 위해 동기 배리어를 사용한다(02번 문서 참조).

**Q3.** 배터리 최적화 관점에서, 앱이 백그라운드로 가면 메인 스레드의 epoll 상태는 어떻게 변하는가?

> 💡 **해설:** 앱이 백그라운드로 가면 입력 이벤트와 VSync가 더 이상 해당 앱으로 전달되지 않는다. `InputDispatcher`는 포커스 창을 가진 앱에만 입력을 보내고, Choreographer는 Surface가 비활성화되면 VSync를 요청하지 않는다. 따라서 메인 스레드의 epoll에 등록된 fd들에 이벤트가 발생하지 않고, MessageQueue에 새 메시지도 없다면 `epoll_wait`은 `-1`(무기한) 타임아웃으로 완전히 잠든다. CPU 사용량은 0%에 가까워진다. 단, 백그라운드에서도 `Handler.postDelayed()`로 예약된 작업이 있으면 해당 시각에 깨어나 처리한다. 이것이 Doze 모드가 필요한 이유다. Doze는 앱의 `postDelayed` 등의 알람을 일괄 처리 시간으로 연기해 배터리를 더 절약한다.

---

<div align="center">

**[⬅️ 이전: Handler](./03-handler.md)** | **[다음: 비동기 패턴 ➡️](./05-async-patterns.md)**

</div>
