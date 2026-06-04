# 계층 구조 — 앱부터 커널까지 누구의 코드인가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 안드로이드 시스템은 몇 개의 계층으로 나뉘며 각 계층은 누구(구글/OEM/앱 개발자)의 코드인가?
- `TextView.setText()`를 호출했을 때 실제로 몇 개의 계층을 거치는가?
- JNI 경계는 어디에 있으며 왜 그 지점에서 자바와 C++을 나누는가?
- HAL이 존재하는 이유는 무엇이며, 없으면 무슨 일이 벌어지는가?
- "앱 개발자가 절대 건드릴 수 없는 계층"은 어디부터인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 단일 코드베이스로는 수천 종류의 하드웨어를 지원할 수 없다

안드로이드는 스마트폰·태블릿·TV·자동차·웨어러블에서 동시에 실행된다. 삼성·구글·샤오미 기기는 GPU, 카메라 센서, 블루투스 칩이 모두 다르다. 앱 개발자는 이 모든 차이를 모른 채 `camera.takePicture()`를 호출하면 되어야 한다.

```
문제 상황: 계층 없는 가상의 시스템

앱 코드
  ↓ 직접 호출
삼성 카메라 드라이버 코드
  ↓
리눅스 커널 (삼성 전용 패치 포함)

→ 앱을 구글 픽셀에서 실행하면? 즉시 불가.
→ 새 칩셋이 나올 때마다 모든 앱을 재컴파일? 현실 불가.
→ 앱에 보안 취약한 드라이버 직접 접근? 재앙.
```

안드로이드는 이 문제를 **계층화(layering)** 로 푼다. 각 계층은 자신 아래 계층의 차이를 흡수하고, 위 계층에는 안정적인 API만 노출한다.

---

## 😱 잘못된 이해

### Before: 흔한 오해 1 — "안드로이드 = 자바 VM"

```java
// ❌ 잘못된 이해
// "안드로이드는 자바(코틀린)로 돌아가는 시스템이다"
// "시스템 서비스도 자바로 짜여 있고, 화면 렌더링도 자바가 한다"

// ✅ 실제:
// 자바/코틀린 코드는 가장 바깥 계층일 뿐
// SurfaceFlinger (화면 합성)   → C++
// Binder 드라이버             → C 커널 모듈
// OpenGL ES / Vulkan 구현     → C++, GPU 벤더 바이너리
// 오디오 HAL                  → C/C++, OEM 제공
// 앱이 보는 자바 API는 그 아래 C++ 엔진의 얇은 래퍼
```

### Before: 흔한 오해 2 — "HAL은 그냥 드라이버"

```
❌ 잘못된 이해:
  HAL = 리눅스 커널 드라이버의 다른 이름

✅ 실제:
  드라이버 = 커널 공간 코드 (커널 모듈)
  HAL      = 유저 공간 코드 (공유 라이브러리, .so)

  HAL이 없으면?
  - 구글은 커널 코드(GPL)에서 OEM 비밀 알고리즘을 공개해야 함
  - HAL은 "GPL 오염 방화벽" + "OEM 맞춤 구현 캡슐화"
  - HIDL → AIDL 기반 HAL(Android 11+)로 프로세스 격리까지 추가
```

---

## ✨ 올바른 이해와 패턴

### After: 5개 계층과 책임 주체

```
┌──────────────────────────────────────────────────┐
│  Layer 5: 앱 계층                                 │
│  코드 주인: 앱 개발자                              │
│  언어: Kotlin / Java                              │
│  대표 코드: Activity, ViewModel, Retrofit         │
├──────────────────────────────────────────────────┤
│  Layer 4: 자바 프레임워크 계층                     │
│  코드 주인: Google (AOSP)                         │
│  언어: Java (일부 Kotlin)                         │
│  대표: ActivityManagerService, WindowManager,     │
│        View, Canvas, PackageManager              │
│  위치: frameworks/base/                           │
├──────────────────────────────────────────────────┤
│  Layer 3: 네이티브 라이브러리 계층                  │
│  코드 주인: Google (AOSP) + 일부 오픈소스           │
│  언어: C / C++                                    │
│  대표: libbinder, libgui, SurfaceFlinger,         │
│        Skia, OpenGL ES, libc, libmedia           │
│  위치: frameworks/native/, external/skia/         │
├──────────────────────────────────────────────────┤
│  Layer 2: HAL (Hardware Abstraction Layer)        │
│  코드 주인: OEM (삼성·퀄컴·미디어텍 등)             │
│  언어: C / C++                                    │
│  대표: camera.default.so, audio.primary.*.so,    │
│        sensors.*.so                              │
│  위치: hardware/interfaces/ (인터페이스만 AOSP)    │
├──────────────────────────────────────────────────┤
│  Layer 1: 리눅스 커널                              │
│  코드 주인: Linux + Google 패치 + OEM 패치         │
│  언어: C                                          │
│  대표: Binder 드라이버, ION/DMA-BUF, ashmem,     │
│        scheduler, /dev/binder                    │
└──────────────────────────────────────────────────┘
```

### After: 계층 간 경계를 넘는 두 가지 방법

```
자바 → 네이티브 경계: JNI
  frameworks/base/core/jni/ 에 수천 개의 JNI 메서드 등록
  예) android_view_Surface.cpp, android_os_Binder.cpp

네이티브 → 커널 경계: 시스템 콜 / ioctl
  Binder: open("/dev/binder") + ioctl(BINDER_WRITE_READ)
  그래픽: DRM/KMS ioctl
  앱은 이 경계를 직접 넘을 수 없음 (권한 없음)
```

---

## 🔬 내부 동작 원리 — TextView.setText()의 여정

### 1. 앱 계층 → 자바 프레임워크

```java
// 앱 개발자 코드 (Layer 5)
textView.setText("Hello");

// frameworks/base/core/java/android/widget/TextView.java (Layer 4)
// AOSP 경로: frameworks/base/core/java/android/widget/TextView.java
public final void setText(CharSequence text) {
    setText(text, mBufferType);
}

private void setText(CharSequence text, BufferType type, ...) {
    // 텍스트 레이아웃 계산, 측정 무효화
    requestLayout();   // View 계층에 레이아웃 재계산 요청
    invalidate();      // 화면 갱신 요청 → Choreographer → SurfaceFlinger
}
```

### 2. 자바 프레임워크 → 네이티브 (JNI 경계)

```java
// frameworks/base/core/java/android/view/Surface.java
// AOSP 경로: frameworks/base/core/java/android/view/Surface.java

// Canvas.drawText 최종적으로 네이티브 Skia 호출
// JNI 진입점은 native 키워드로 선언
private static native long nativeGetFromSurface(Surface surface);
```

```cpp
// frameworks/base/core/jni/android_view_Surface.cpp
// AOSP 경로: frameworks/base/core/jni/android_view_Surface.cpp
static jlong nativeGetFromSurface(JNIEnv* env, jclass clazz, jobject surfaceObj) {
    sp<Surface> surface(android_view_Surface_getSurface(env, surfaceObj));
    // ... 네이티브 Surface 포인터 반환
}
```

### 3. 네이티브 라이브러리 → HAL → 커널

```cpp
// SurfaceFlinger (프레임 합성)
// AOSP 경로: frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp
void SurfaceFlinger::onComposerHalHotplug(...) {
    // HWComposer HAL을 통해 디스플레이 하드웨어에 접근
    // HAL 인터페이스: android.hardware.graphics.composer@2.4
}

// HAL 아래는 OEM 제공 .so (비공개 가능)
// HAL 아래 커널 DRM/KMS ioctl로 실제 픽셀 출력
```

### 4. JNI 경계가 그 위치에 있는 이유

```
JNI 경계는 "성능이 필요한 곳"과 "안전·이식성이 필요한 곳"의 경계다.

자바/코틀린이 담당하는 것:
  - 앱 로직, 생명주기, UI 바인딩
  - 가비지 컬렉션, 타입 안전성
  - 개발 속도, 유지보수성

네이티브(C/C++)가 담당하는 것:
  - 픽셀 연산 (Skia), 코덱 (MediaCodec)
  - IPC 전송 (libbinder)
  - 하드웨어 직접 제어
  - 마이크로초 단위 레이턴시가 필요한 경로

JNI 호출 비용: ~수 마이크로초 (컨텍스트 스위치 없음, 같은 프로세스)
IPC 비용: ~0.1ms (프로세스 경계 초과, 커널 진입 필요)
→ JNI는 "비싸지만 IPC보다는 싸다"
```

---

## 💻 실험으로 확인하기

### 실험 1: 계층 구조를 adb로 직접 확인

```bash
# 현재 실행 중인 시스템 서비스 목록 (자바 프레임워크 계층)
adb shell service list | head -30

# 네이티브 데몬 확인 (네이티브 계층)
adb shell ps -A | grep -E "surfaceflinger|mediaserver|audioserver"

# HAL 서비스 목록 (Android 11+ AIDL HAL)
adb shell lshal 2>/dev/null | head -20
```

### 실험 2: JNI 호출 흔적 보기

```bash
# 앱의 네이티브 라이브러리 목록
adb shell cat /proc/$(adb shell pidof com.example.app)/maps | grep "\.so"

# JNI 등록된 메서드 확인 (개발 빌드)
adb shell logcat -s "JNIHelp:*" | head -20
```

### 실험 3: 계층별 소스 코드 위치 탐색

```bash
# AOSP 소스를 로컬에 받은 경우
# 자바 프레임워크
ls $AOSP/frameworks/base/core/java/android/

# JNI 바인딩
ls $AOSP/frameworks/base/core/jni/

# 네이티브 라이브러리
ls $AOSP/frameworks/native/libs/binder/
ls $AOSP/frameworks/native/services/surfaceflinger/

# HAL 인터페이스 정의
ls $AOSP/hardware/interfaces/
```

---

## ⚡ 성능 임팩트

```
계층 간 비용 비교 (레이턴시 기준):

  같은 계층 내 메서드 호출:    ~수 나노초 (ns)
  JNI 호출 (자바 → 네이티브): ~1~5 마이크로초 (μs)
  IPC (Binder, 프로세스 경계): ~0.1~0.5 밀리초 (ms)  ← 100~500배 더 비쌈
  HAL → 커널 ioctl:          ~수 마이크로초 (μs)

계층화의 비용:
  View.invalidate() → Choreographer → SurfaceFlinger → HAL → 커널
  이 체인 전체가 한 프레임(16.67ms) 안에 끝나야 함
  각 계층의 오버헤드를 최소화하도록 네이티브 코드로 최적화

계층화의 이점:
  OEM이 HAL만 교체하면 → 새 카메라 칩 지원 (앱 수정 0)
  Google이 프레임워크 업데이트 → 앱 재컴파일 불필요
  보안: 앱은 커널 드라이버를 ioctl로 직접 찌를 수 없음
```

---

## 🤔 트레이드오프

```
계층화의 장점:
  ✅ OEM 다양성 흡수 — 수천 가지 기기에 같은 앱이 실행
  ✅ 보안 경계 — 앱은 HAL·커널에 직접 접근 불가
  ✅ 독립 업데이트 — Google OS 업데이트가 앱에 투명
  ✅ GPL 격리 — HAL로 OEM 비공개 코드 보호

계층화의 단점:
  ❌ 레이턴시 누적 — 계층마다 함수 호출·데이터 변환 비용
  ❌ 디버깅 어려움 — 버그가 어느 계층에 있는지 추적 복잡
  ❌ HAL 버전 파편화 — OEM이 HAL 업데이트를 늦추면 시스템 업데이트 지연
  ❌ JNI 경계 복잡성 — 자바-C++ 사이 객체 생명주기 관리 실수 → 네이티브 크래시

안드로이드가 "퍼포먼스 vs 추상화" 사이에서 내린 선택:
  내부(SurfaceFlinger·ART·Binder)는 C++로 최대한 빠르게
  바깥(앱 API)은 Java/Kotlin으로 최대한 안전하게
  경계(JNI)는 최소한으로 — 필요한 곳에만 뚫음
```

---

## 📌 핵심 정리

```
5개 계층 요약

  Layer 5 앱             → 앱 개발자 코드, Kotlin/Java
  Layer 4 자바 프레임워크 → Google AOSP, Java, frameworks/base/
  Layer 3 네이티브        → Google AOSP + 오픈소스, C/C++, frameworks/native/
  Layer 2 HAL            → OEM 제공, C/C++, 유저 공간 라이브러리
  Layer 1 리눅스 커널     → Linux + Google + OEM 패치, C

계층 간 경계

  자바 ↔ C++: JNI (같은 프로세스, μs 비용)
  프로세스 ↔ 프로세스: Binder IPC (ms 비용) ← 챕터 2에서 상세
  유저 공간 ↔ 커널: 시스템 콜 / ioctl

"누구의 코드인가"

  앱 개발자: Layer 5만
  Google:    Layer 3~4 + HAL 인터페이스 정의
  OEM:       Layer 2 구현체 + Layer 1 일부 패치
  앱 개발자는 Layer 4(자바 SDK)까지만 접근 가능
  Layer 3 이하는 SDK가 추상화해서 노출

핵심 포인트

  HAL = GPL 방화벽 + OEM 하드웨어 캡슐화
  JNI = 성능이 필요한 경계에만 뚫린 자바-C++ 다리
  SurfaceFlinger 등 핵심 서비스는 모두 C++, 별도 프로세스
```

---

## 🤔 생각해볼 문제

**Q1.** 안드로이드가 HAL 계층을 두지 않고 리눅스 드라이버를 자바 프레임워크에서 직접 호출하는 구조로 만들었다면 어떤 문제가 생겼을까? 오픈소스 라이선스 관점과 보안 관점 각각에서 설명하라.

**Q2.** JNI 호출은 "같은 프로세스 내"에서 일어나는데 왜 오버헤드가 발생하는가? Binder IPC와 비교했을 때 JNI의 비용이 훨씬 작은 이유는?

**Q3.** `TextView.setText()`를 호출하면 결국 리눅스 커널의 DRM/KMS 서브시스템까지 도달한다. 그런데 그 경로 전체가 앱의 메인 스레드에서 동기적으로 실행되지는 않는다. 어느 지점에서 비동기가 되며, 그 이유는 무엇인가?

> 💡 **해설**
>
> **Q1.** 라이선스 관점: 리눅스 커널은 GPL v2 라이선스다. 커널 드라이버를 직접 호출하는 코드가 AOSP 프레임워크에 포함되면 그 코드도 GPL의 영향을 받을 수 있어, OEM이 독점적인 카메라·오디오 알고리즘을 비공개로 유지하기 어려워진다. HAL은 커널과 프레임워크 사이 격리 계층으로, OEM이 HAL 구현체(유저 공간 .so)를 비공개로 배포할 수 있게 한다. 보안 관점: HAL 없이 앱이 커널 드라이버를 ioctl로 직접 호출하게 되면, 하나의 악성 앱이 잘못된 ioctl 명령으로 하드웨어를 망가뜨리거나 다른 앱의 카메라 데이터에 접근할 수 있다. HAL을 별도 프로세스(Android 11+ AIDL HAL)로 실행하면 SELinux 정책으로 접근을 통제하고, 크래시가 나도 다른 프로세스에 영향을 주지 않는다.
>
> **Q2.** JNI 호출은 프로세스 경계를 넘지 않으므로 컨텍스트 스위치가 없다. 그러나 자바 VM과 네이티브 코드는 타입 시스템과 메모리 모델이 다르기 때문에, JNI 진입 시 JNIEnv 포인터 획득, 자바 객체를 네이티브 포인터로 언박싱, 글로벌 레퍼런스 관리 등의 처리가 필요하다. 이 비용이 수 마이크로초다. 반면 Binder IPC는 커널의 `/dev/binder`에 ioctl을 보내야 하고, 커널이 두 프로세스 사이에서 데이터를 복사(또는 mmap)하며, 수신 프로세스를 깨우는 스케줄링 비용까지 추가된다. 프로세스 경계를 넘는 컨텍스트 스위치만으로도 수십 마이크로초가 걸리므로 JNI보다 100배 이상 비싸다.
>
> **Q3.** `View.invalidate()`까지는 앱 메인 스레드에서 동기적으로 실행된다. 그러나 실제 픽셀 그리기는 Choreographer가 VSync 신호를 받은 후 스케줄링한다. 즉 `invalidate()`는 "다음 VSync 때 다시 그려달라"는 요청을 등록하는 것이고, 실제 `onDraw()` → Skia → SurfaceFlinger로 이어지는 렌더링은 VSync 인터럽트 이후에 별도로 실행된다. SurfaceFlinger 자체는 완전히 다른 프로세스에서 돌아가므로, 앱이 버퍼에 그린 내용을 SurfaceFlinger가 합성하는 것도 비동기적이다. 이 분리 덕분에 앱 메인 스레드가 VSync 주기(16.67ms)보다 약간 느려도 이전 프레임을 계속 보여줄 수 있는 "트리플 버퍼링"이 가능하다.

---

<div align="center">

**[다음: 앱과 시스템의 경계 ➡️](./02-app-system-boundary.md)**

</div>
