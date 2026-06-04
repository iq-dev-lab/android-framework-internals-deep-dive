# PackageManager와 WindowManager

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- PMS는 매니페스트를 어디서 언제 파싱하며, 결과를 어디에 저장하는가?
- `resolveActivity`가 인텐트를 실제 컴포넌트로 바꾸는 과정은 무엇인가?
- WMS의 윈도우 토큰과 z-order가 SurfaceFlinger와 어떻게 연결되는가?
- AMS·PMS·WMS 세 서비스는 어떤 지점에서 서로를 필요로 하는가?
- 입력 이벤트가 어떻게 올바른 앱 윈도우로 전달되는가?

---

## 🔍 왜 이게 존재하는가

안드로이드에서 앱은 APK 파일로 설치되고, 화면 위에 윈도우를 띄운다. 이 두 가지 역할을 전담하는 서비스가 PMS와 WMS다.

```
PMS (PackageManagerService):
  "이 기기에 어떤 앱이 설치돼 있는가?"
  "이 Intent를 처리할 수 있는 앱·컴포넌트는 무엇인가?"
  "이 앱은 어떤 권한을 요청했고, 사용자가 허락했는가?"

WMS (WindowManagerService):
  "현재 화면에 어떤 윈도우가 있는가?"
  "각 윈도우의 크기·위치·z-order는?"
  "포커스 윈도우는 어디인가? 입력은 어디로 보낼까?"
  "SurfaceFlinger에 어떤 레이어를 합성하라고 알릴까?"
```

AMS 혼자서는 앱을 시작할 수 없다. 인텐트에서 실제 컴포넌트를 찾으려면 PMS가 필요하고, 화면에 창을 띄우려면 WMS가 필요하다. 세 서비스가 삼각형을 이루며 안드로이드의 앱 실행 환경을 구성한다.

---

## 😱 흔한 오해

### Before: "PMS는 설치 시 한 번만 동작한다"

```
❌ 잘못된 이해:
   PMS는 앱 설치/삭제 때만 관여
   이미 설치된 앱 실행 시엔 관여하지 않음

✅ 실제:
   - startActivity마다 PMS.resolveIntent() 호출
   - sendBroadcast마다 PMS.queryIntentReceivers()
   - ContentResolver.query마다 PMS에서 provider 정보 조회
   - checkPermission도 PMS/PermissionManager 경유
   → 앱이 실행되는 동안 PMS는 계속 호출된다
```

### Before: "WMS가 화면을 그린다"

```
❌ 잘못된 이해:
   WMS = 화면 렌더링 서비스

✅ 실제:
   WMS = 윈도우 메타데이터 관리 (크기·위치·z-order·포커스)
   실제 렌더링: 각 앱의 RenderThread → GPU → SurfaceFlinger가 합성
   WMS는 SurfaceFlinger에 "어떤 Surface를 어느 순서로 합성하라"고 지시
   → WMS는 렌더링을 하지 않고, 렌더링 정책을 결정한다
```

---

## ✨ 올바른 이해와 패턴

PMS와 WMS는 각각 독립된 서비스지만 액티비티 시작·윈도우 표시 순간 AMS와 협력한다. PMS는 "이 Intent를 누가 처리하는가"를, WMS는 "그 화면을 어디에 어떻게 띄우는가"를 책임진다. 차례로 본다.

### PMS — 매니페스트 파싱

```
설치 시 흐름:
  APK 파일 → PackageInstaller → PMS

  PMS 내부:
  1. APK 서명 검증 (패키지 서명 검사)
  2. AndroidManifest.xml 파싱
     → activity, service, receiver, provider 태그
     → intent-filter, permission 태그
     → uses-permission 선언
  3. 파싱 결과를 PackageInfo / ApplicationInfo 등 자료구조에 저장
  4. /data/system/packages.xml 에 영구 저장
  5. 메모리 내 캐시 갱신 (mPackages: ArrayMap<String, AndroidPackage>)
```

```java
// frameworks/base/services/core/java/com/android/server/pm/PackageManagerService.java

// 핵심 자료구조
final ArrayMap<String, AndroidPackage> mPackages = new ArrayMap<>();
// key: 패키지 이름 ("com.example.app")
// value: AndroidPackage (매니페스트 파싱 결과 전체)

// 인텐트 필터 인덱스 (빠른 resolveIntent를 위해)
final ActivityIntentResolver mActivities;
final ActivityIntentResolver mReceivers;
final ServiceIntentResolver mServices;
final ProviderIntentResolver mProviders;
```

### PMS — resolveIntent 동작

```java
// PMS.resolveIntent 단순화

public ResolveInfo resolveIntent(Intent intent, String resolvedType,
        long flags, int userId) {

    // 1. 명시적 인텐트: ComponentName이 있으면 바로 해당 패키지 조회
    if (intent.getComponent() != null) {
        return resolveComponentInfo(intent.getComponent(), ...);
    }

    // 2. 암시적 인텐트: action + category + data 조합으로 필터 매칭
    List<ResolveInfo> query = queryIntentActivities(intent, ...);

    if (query.isEmpty()) return null;
    if (query.size() == 1) return query.get(0);

    // 3. 여러 앱이 매칭: 우선순위 비교
    //    → android:priority 속성
    //    → 시스템 앱 vs 일반 앱
    //    → 사용자가 기본 앱으로 선택한 앱
    return chooseBestActivity(intent, query, userId);
    // 아무도 기본 앱으로 설정 안 됐으면 → 앱 선택 다이얼로그
}
```

### PMS — /data/system/packages.xml

```xml
<!-- 실제 파일 구조 (단순화) -->
<packages>
  <package
    name="com.example.app"
    codePath="/data/app/com.example.app-1"
    nativeLibraryPath="/data/app/com.example.app-1/lib"
    flags="572996"
    userId="10142"
    version="42">
    <sigs count="1">
      <cert index="0" key="ABCD1234..." />
    </sigs>
    <perms>
      <!-- 앱이 uses-permission으로 요청한 권한 -->
      <item name="android.permission.CAMERA" granted="true" flags="0" />
      <item name="android.permission.READ_CONTACTS" granted="false" flags="2" />
    </perms>
  </package>
</packages>
```

이 파일이 시스템의 "설치된 앱 원부(原簿)"다. 부팅 시 PMS가 이 파일을 읽어 메모리 캐시를 구성한다.

---

### WMS — 윈도우 토큰과 z-order

```
윈도우 추가 흐름:
  앱 프로세스 (ViewRootImpl)
    → WindowSession.addToDisplay()  [Binder →]
      → WMS.addWindow()
        → WindowToken 확인 (AMS가 이미 등록해 둔 토큰)
        → WindowState 생성 (이 윈도우의 모든 상태)
        → SurfaceControl 생성 → SurfaceFlinger에 레이어 등록
        → z-order 계산 (TYPE_APPLICATION, TYPE_STATUS_BAR 등 타입 기반)
```

```java
// frameworks/base/services/core/java/com/android/server/wm/WindowManagerService.java

// 윈도우 토큰 맵
final HashMap<IBinder, WindowToken> mWindowMap = new HashMap<>();

// z-order 결정:
// TYPE_WALLPAPER < TYPE_APPLICATION < TYPE_STATUS_BAR < TYPE_NAVIGATION_BAR
// < TYPE_SYSTEM_ALERT < TYPE_KEYGUARD
// 각 타입에 기본 z값 부여, 같은 타입 내에서는 추가/순서로 결정
```

### WMS — AMS와의 윈도우 토큰 협조

```
핵심: AMS가 먼저 토큰을 WMS에 등록해야 앱이 윈도우를 추가할 수 있다

흐름:
  1. AMS: 액티비티 시작 결정
  2. AMS → WMS: startActivity 중 ActivityRecord의 토큰을 WMS에 등록
     wm.addStartingWindow(token, ...)
  3. 앱 프로세스가 뜨면 ViewRootImpl이 WMS에 addWindow() 요청
  4. WMS: 요청된 토큰이 등록된 것과 일치하는지 검증
     → 미등록 토큰이면 거부 (악성 앱이 임의 윈도우 띄우는 것 방지)
  5. 검증 통과 → WindowState 생성 → SurfaceFlinger 레이어
```

### WMS — SurfaceFlinger와의 IPC

```
WMS는 SurfaceFlinger와 직접 통신한다:

WMS (system_server)
  → SurfaceComposerClient (네이티브)
    → /dev/binder (또는 hwbinder)
      → SurfaceFlinger 프로세스

SurfaceFlinger:
  - 각 앱의 Surface(실제 픽셀 버퍼)를 z-order대로 합성
  - VSync에 맞춰 디스플레이에 출력
  - WMS의 지시에 따라 레이어 크기·위치·투명도 설정

앱이 뷰를 그릴 때:
  앱 RenderThread → GPU 렌더링 → Surface(BufferQueue)에 버퍼 제출
  SurfaceFlinger가 VSync 시 버퍼를 꺼내 합성
  → WMS는 이 과정에 직접 개입하지 않음 (레이아웃/정책만 담당)
```

---

## 🔬 AMS·PMS·WMS 삼각 관계

```
startActivity 시 세 서비스의 역할 분담:

AMS/ATMS:
  "이 Intent를 처리할 컴포넌트는?" → PMS에 질의
  "화면에 표시할 준비가 됐다" → WMS에 통보
  "프로세스와 생명주기를 조율한다"

PMS:
  "이 Intent를 처리하는 앱·컴포넌트는 X다" → AMS에 반환
  "X는 Y 권한이 필요하고, 그 권한은 허용됐다" → 권한 판단

WMS:
  "AMS가 등록한 토큰이 있어야 윈도우 추가를 허용한다"
  "z-order, 포커스, 애니메이션 전환을 관리한다"
  "SurfaceFlinger에 레이어 합성을 지시한다"

데이터 흐름:
  Intent → PMS.resolveIntent → ComponentName
  AMS: token = new Binder(); WMS.addWindowToken(token, TYPE_APPLICATION)
  앱: ViewRootImpl.addWindow(token) → WMS 검증 통과
  앱: RenderThread → SurfaceFlinger (WMS의 레이아웃 정책 안에서)
```

### InputManagerService가 끼어드는 입력 흐름

```
터치 이벤트 경로:

Linux 입력 드라이버
  → /dev/input/eventX (이벤트 노드)
    → InputReader (InputFlinger 프로세스)
      → InputDispatcher
        → WMS에 포커스 윈도우 문의
          WMS.getInputFocusedWindowLocked()
        → 포커스 윈도우의 InputChannel(소켓 쌍)로 이벤트 전달
          → 앱 프로세스 Looper → ViewRootImpl.processInputEvents()
            → View.dispatchTouchEvent()

WMS의 역할:
  - 각 윈도우에 InputChannel(소켓 쌍)을 연결해 줌
  - 현재 포커스 윈도우를 InputDispatcher에 알림
  - 터치 영역(WindowState.touchableRegion)을 관리
  → 어떤 앱에 터치가 가는지를 WMS가 결정한다
```

---

## 💻 실험으로 확인하기

```bash
# PMS: 설치된 패키지 정보 확인
adb shell dumpsys package com.example.app
# 권한, 서명, codePath, versionCode 등 전부 출력

# PMS: Intent 해석 결과 확인
adb shell dumpsys package resolvers activity
# 등록된 모든 Activity intent-filter 매핑 출력

# PMS: 특정 Intent를 해석
adb shell am start -a android.intent.action.VIEW -d "http://example.com"
# 브라우저 앱이 어떻게 선택되는지 확인

# WMS: 현재 윈도우 목록 및 상태
adb shell dumpsys window windows
# Window #N: com.example.app/com.example.app.MainActivity
#   mAttrs: WM.LayoutParams{type=1 flags=...}
#   Requested: w=1080 h=2340 mLayoutSeq=123

# WMS: 포커스 상태
adb shell dumpsys window | grep -A3 "Current focus"

# WMS: z-order 확인
adb shell dumpsys SurfaceFlinger
# Visible layers (by z-order):
#   + StatusBar ...
#   + com.example.app ...
#   + Wallpaper ...

# 입력 디스패치 상태
adb shell dumpsys input
```

```
// AOSP 소스 경로:
// frameworks/base/services/core/java/com/android/server/pm/PackageManagerService.java
// frameworks/base/services/core/java/com/android/server/wm/WindowManagerService.java
// frameworks/base/services/core/java/com/android/server/input/InputManagerService.java
// frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp
// frameworks/base/core/java/android/view/ViewRootImpl.java
```

---

## ⚡ 성능 임팩트

```
PMS.resolveIntent 비용:
  - 명시적 인텐트: 매우 빠름 (단순 맵 룩업, ~μs)
  - 암시적 인텐트: intent-filter 전체 매칭 (앱 수에 따라 ~수 ms)
  → 암시적 인텐트를 자주 사용하면 성능 영향 있음

WMS.addWindow 비용:
  - SurfaceFlinger와 IPC: ~수 ms
  - 첫 윈도우 추가가 화면 표시 지연에 영향
  → 앱 콜드 스타트 시 "첫 프레임 그리기"의 주요 구성 요소

입력 이벤트 지연:
  InputDispatcher → 앱까지 소켓 IPC: ~수십 μs
  → 이 경로 자체는 매우 빠름
  → 앱 메인 스레드가 바쁘면 이벤트가 큐에서 대기 → 반응 지연
  → 이것이 메인 스레드 블로킹이 "터치 지연"으로 느껴지는 이유
```

---

## 🤔 트레이드오프

```
PMS의 XML 파싱 캐싱 방식:
  ✅ 부팅 후 resolveIntent가 빠름 (메모리 인덱스)
  ✅ packages.xml으로 재부팅 후에도 설치 정보 유지
  ❌ 부팅 시 모든 패키지 파싱 → 느린 부팅 시간의 원인 중 하나
  ❌ 앱 수가 많아질수록 메모리 사용량 증가

WMS의 중앙 집중 레이아웃 관리:
  ✅ 앱 간 윈도우 충돌 방지 (토큰 없이는 윈도우 추가 불가)
  ✅ 시스템 UI(상태바, 내비게이션바)가 항상 정해진 z-order 보장
  ❌ 모든 윈도우 조작이 WMS를 거쳐야 → IPC 오버헤드
  ❌ WMS 락 경합이 애니메이션 끊김으로 나타날 수 있음
```

---

## 📌 핵심 정리

```
PMS (PackageManagerService):
  - 매니페스트 파싱 결과를 메모리 + packages.xml에 유지
  - resolveIntent: 암시적 인텐트 → 실제 컴포넌트 결정
  - 권한 정보 관리 (PermissionManagerService와 협조)
  - startActivity마다, sendBroadcast마다, checkPermission마다 호출됨

WMS (WindowManagerService):
  - 윈도우 토큰: AMS가 등록, 앱이 사용
  - z-order: 타입 기반 레이어 순서 결정
  - SurfaceFlinger와 IPC로 레이어 합성 지시
  - InputManagerService에 포커스 윈도우 정보 제공

삼각 관계:
  Intent → PMS(해석) → ComponentName → AMS(조율)
  AMS → WMS(토큰 등록) → 앱(윈도우 추가) → SurfaceFlinger(합성)
  터치 → InputDispatcher → WMS(포커스) → 앱(이벤트 처리)
```

---

## 🤔 생각해볼 문제

**Q1.** 앱이 설치 중에(installPackage 도중) `resolveIntent`를 호출하면 새로 설치 중인 앱의 컴포넌트가 해석될 수 있는가? PMS는 이를 어떻게 처리하는가?

**Q2.** WMS가 윈도우 토큰을 검증하는 이유는 무엇인가? 토큰 검증이 없다면 어떤 보안 문제가 생기는가?

**Q3.** InputDispatcher가 소켓(InputChannel)을 통해 앱에 이벤트를 전달하는데, Binder를 쓰지 않은 이유는 무엇인가?

> 💡 **해설**
>
> **Q1.** PMS는 설치가 완전히 완료된 후에만 메모리 캐시와 packages.xml을 갱신한다. 설치 중에는 새 패키지가 메모리 구조에 추가되지 않아 `resolveIntent`에서 보이지 않는다. 설치 완료 후 `ACTION_PACKAGE_ADDED` 브로드캐스트가 전파되고, 런처 같은 앱이 이를 받아 아이콘을 추가한다. 설치 롤백이 필요한 경우(공간 부족, 서명 오류 등)를 위해 원자적(atomic) 완료 후 커밋하는 방식이다.
>
> **Q2.** 윈도우 토큰은 AMS가 생성하고 WMS에 사전 등록한다. 앱이 `addWindow()` 시 이 토큰을 제시해야 한다. 토큰 없이 윈도우를 추가할 수 있다면 악성 앱이 화면 어디에든 윈도우를 올릴 수 있다. 피싱 공격, 클릭재킹, 시스템 UI 가로채기가 모두 가능해진다. 토큰 기반 검증으로 "AMS가 승인한 액티비티만 윈도우를 가질 수 있다"는 신뢰 모델이 성립한다. `TYPE_SYSTEM_ALERT` 같은 오버레이 윈도우에 별도 권한(`SYSTEM_ALERT_WINDOW`)이 필요한 이유도 여기서 비롯된다.
>
> **Q3.** 입력 이벤트는 매 터치마다, 매 움직임마다 발생하는 고빈도 데이터다. Binder는 매 호출마다 커널 오버헤드가 있고, 큰 데이터를 빠르게 전달하기보다 메서드 호출 의미론에 최적화돼 있다. 소켓(InputChannel) 방식은 커널의 소켓 버퍼를 통해 데이터를 스트리밍하고, 앱의 Looper가 fd를 epoll로 감시해 데이터가 들어오면 즉시 깨어난다. Binder보다 지연이 낮고 이벤트가 유실 없이 순서대로 전달된다. 이 소켓은 WMS.addWindow() 시 앱과 InputDispatcher 사이에 생성된다.

---

<div align="center">

**[⬅️ 이전: 컴포넌트 시작 흐름](./03-component-start-flow.md)** | **[다음: 프로세스 우선순위 ➡️](./05-oom-adj.md)**

</div>
