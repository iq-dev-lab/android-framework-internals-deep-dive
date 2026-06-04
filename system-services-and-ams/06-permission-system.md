# 권한 시스템 — install-time vs runtime

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- install-time 권한과 runtime 권한은 어떻게 다르며, 어느 것이 "더 강력한가"?
- `checkPermission` 호출이 AMS, PMS, PermissionManagerService를 거치는 경로는?
- 권한 그룹(`READ_CONTACTS`와 `WRITE_CONTACTS`가 같은 그룹)은 왜 함정인가?
- SELinux와 안드로이드 권한 시스템은 어떤 관계인가? 하나만 통과하면 되는가?
- `SYSTEM_ALERT_WINDOW`나 `WRITE_SETTINGS` 같은 special permission은 왜 별도 경로인가?

---

## 🔍 왜 이게 존재하는가

안드로이드는 앱 샌드박스 모델에서 출발한다. 각 앱은 고유한 UID로 실행되고, 기본적으로 다른 앱의 데이터나 시스템 기능에 접근할 수 없다. 그러나 현실적인 앱은 카메라, 연락처, 위치, 마이크 등 민감한 리소스에 접근해야 한다. 이 접근을 통제하는 체계가 권한 시스템이다.

```
권한 시스템이 없다면:
  → 모든 앱이 연락처·카메라·위치에 무제한 접근
  → 악성 앱이 사용자 동의 없이 데이터 수집 가능

권한 시스템이 있어서:
  → 앱은 사용하려는 권한을 매니페스트에 선언해야 함
  → 민감한 권한은 사용자가 명시적으로 동의해야 함
  → 시스템이 각 호출마다 권한을 검증
```

---

## 😱 흔한 오해

### Before: "권한을 선언하면 자동으로 허용된다"

```
❌ 잘못된 이해:
   <uses-permission android:name="android.permission.CAMERA"/>
   선언 → 카메라 사용 가능

✅ 실제:
   선언 → 해당 권한의 타입에 따라 다름
   normal 권한: 설치 시 자동 허용
   dangerous 권한: 사용자가 런타임에 명시적으로 허용해야 함
   signature 권한: 서명이 일치해야 허용
   → "선언 = 허용"이 아니라 "선언 = 요청"
```

### Before: "사용자가 LOCATION 그룹을 허용하면 모든 위치 권한이 허용된다"

```
❌ 잘못된 이해:
   권한 그룹 = 그룹 전체 허용/거부
   → ACCESS_FINE_LOCATION 허용 → ACCESS_COARSE_LOCATION도 자동 허용

✅ 실제:
   그룹 허용은 그룹 내 개별 권한 허용과 다르다
   앱이 ACCESS_FINE_LOCATION을 요청하고 허용받으면
   → ACCESS_COARSE_LOCATION도 자동으로 허용 (같은 그룹)
   그러나 앱이 ACCESS_BACKGROUND_LOCATION을 별도로 요청해야 함
   (LOCATION 그룹이지만 별도 요청 필요)
   → Android 10+에서 이 규칙이 더 복잡해짐
```

---

## ✨ 권한 타입 분류

### install-time 권한

```xml
<!-- 설치 시 자동 허용 — 사용자에게 다이얼로그 없음 -->

<!-- Normal 권한: 낮은 위험도 -->
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.VIBRATE"/>
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>

<!-- Signature 권한: 선언한 앱과 같은 서명이어야 허용 -->
<!-- 시스템 서비스 ↔ 같은 서명 앱 간 내부 API 보호에 사용 -->
<uses-permission android:name="android.permission.MANAGE_ACTIVITY_STACKS"/>
<!-- → OEM 앱이나 시스템 앱만 사용 가능 -->
```

### runtime(dangerous) 권한

```xml
<!-- Android 6.0(M)+ 에서 도입 -->
<!-- 실제 사용 시점에 사용자 다이얼로그 -->

<!-- CONTACTS 그룹 -->
<uses-permission android:name="android.permission.READ_CONTACTS"/>
<uses-permission android:name="android.permission.WRITE_CONTACTS"/>

<!-- LOCATION 그룹 -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION"/>
<!-- ↑ Android 10+에서 별도 요청 필요 -->

<!-- CAMERA 그룹 -->
<uses-permission android:name="android.permission.CAMERA"/>

<!-- MICROPHONE 그룹 -->
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
```

### special 권한

```xml
<!-- 사용자가 설정 화면에서 직접 토글 — 다이얼로그 방식 아님 -->
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>
<!-- → Settings > Apps > 특수 앱 권한 > 다른 앱 위에 표시 -->

<uses-permission android:name="android.permission.WRITE_SETTINGS"/>
<!-- → Settings > Apps > 특수 앱 권한 > 시스템 설정 수정 -->

<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES"/>
<!-- → Settings > Apps > 특수 앱 권한 > 알 수 없는 앱 설치 -->
```

---

## 🔬 내부 동작 원리

### checkPermission 호출 경로

```java
// 앱이 연락처를 읽으려 할 때:
// ContentResolver.query(ContactsContract.Contacts.CONTENT_URI, ...)
// → ContactsProvider2 (별도 프로세스)
// → ContactsProvider2.query() 내부:

// frameworks/base/core/java/android/content/Context.java
int result = context.checkCallingPermission(
    "android.permission.READ_CONTACTS"
);

// Context.checkCallingPermission() 구현:
// → ContextImpl.checkCallingPermission()
//   → ActivityManager.checkComponentPermission(permission, pid, uid, ...)
//     [Binder →]
//     → ActivityManagerService.checkPermission()
//       → PermissionManagerServiceInternal.checkPermission()
//         → PackageManagerService (권한 DB 조회)
//           → PermissionState.isGranted() 확인
```

```java
// frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java

public int checkPermission(String permission, int pid, int uid) {
    if (permission == null) return PackageManager.PERMISSION_DENIED;

    return mPermissionManager.checkPermission(
        permission,
        PackageManagerInternal.PERMISSION_DIAG_NONE,
        pid, uid,
        UserHandle.getUserId(uid),
        "ActivityManagerService"
    );
}
```

```java
// frameworks/base/services/core/java/com/android/server/pm/permission/PermissionManagerService.java

public int checkPermission(String permissionName, ..., int uid, ...) {
    // 1. UID가 시스템(1000)이면 즉시 허용
    if (uid == Process.SYSTEM_UID) return PERMISSION_GRANTED;

    // 2. 패키지 권한 상태 확인
    //    → PackageManagerInternal에서 UidPermissionState 조회
    //    → UidPermissionState: 이 UID가 가진 권한 목록 + 허용 여부
    UidPermissionState uidState = getUidStateLocked(uid);
    if (uidState == null) return PERMISSION_DENIED;

    PermissionState permState = uidState.getPermissionState(permissionName);
    if (permState == null) return PERMISSION_DENIED;

    // 3. 허용 여부 반환
    return permState.isGranted() ? PERMISSION_GRANTED : PERMISSION_DENIED;
}
```

### 권한 그룹의 함정

```
권한 그룹 자동 허용 규칙 (Android 6~11):
  앱이 READ_CONTACTS를 요청하고 허용되면
  → CONTACTS 그룹 전체가 허용된 것으로 표시
  → 앱이 이후 WRITE_CONTACTS를 requestPermissions하면
    → 다이얼로그 없이 자동 허용

함정:
  앱이 처음엔 READ_CONTACTS만 필요하다고 했는데
  업데이트 후 WRITE_CONTACTS를 조용히 추가
  → 사용자가 READ_CONTACTS를 허용한 순간
     WRITE_CONTACTS도 자동으로 따라올 수 있음

Android 12+에서 변경:
  새로운 권한이 추가되면 사용자에게 다시 요청
  그룹 자동 허용 규칙이 더 엄격해짐
  → 그룹이어도 개별 권한 요청이 원칙에 가까워지는 방향

개발자 함정:
  checkSelfPermission(READ_CONTACTS) == GRANTED
  → requestPermissions(WRITE_CONTACTS) 안 해도 될 것 같음?
  → 구버전 기기에서는 자동 허용될 수 있으나 Android 12+에선 다를 수 있음
  → 항상 개별 권한을 명시적으로 요청하는 것이 안전
```

### SELinux와 안드로이드 권한의 두 층

```
안드로이드 보안 = 두 개의 독립 레이어

Layer 1: 안드로이드 권한 시스템
  - AMS/PMS/PermissionManager가 런타임에 검사
  - UID·패키지 기반
  - 앱 수준 접근 제어

Layer 2: SELinux
  - 커널 레벨에서 시스템 콜·파일 접근 강제
  - 프로세스의 SELinux 컨텍스트 기반
  - 앱 UID와 무관하게 강제

두 레이어 모두 통과해야 리소스 접근 가능:

예시 — 카메라 접근:
  앱이 CAMERA 권한 있음 → Layer 1 통과
  앱의 SELinux 컨텍스트: untrusted_app
  카메라 디바이스: /dev/video0 → camera_device 레이블
  SELinux 정책: untrusted_app이 camera_device를 열 수 있는가?
    → 정책에 없으면 Layer 2 차단 → EACCES

실제 시나리오:
  일반 앱: CAMERA 권한 허용 + SELinux untrusted_app
    → 카메라 API 사용 가능 (HAL을 통한 접근)
  악성 앱: CAMERA 권한 우회 시도
    → SELinux가 /dev/video0 직접 접근 차단
    → /dev/binder를 통한 Camera HAL 직접 접근도 SELinux 정책으로 차단
```

```bash
# SELinux 컨텍스트 확인
adb shell ps -Z | grep com.example.app
# u:r:untrusted_app:s0:c[UID범위] com.example.app

# 파일 SELinux 레이블
adb shell ls -Z /dev/video0
# crw-rw---- camera camera u:object_r:camera_device:s0 /dev/video0

# SELinux 거부 로그
adb logcat | grep avc
# avc: denied { open } for pid=12345 comm="com.example.app"
#   path="/dev/video0" dev="tmpfs"
#   tcontext=u:object_r:camera_device:s0 tclass=chr_file
```

### special permission의 다른 경로

```java
// SYSTEM_ALERT_WINDOW 등은 AppOpsManager를 통해 처리

// frameworks/base/core/java/android/app/AppOpsManager.java

// 일반 checkPermission과 다른 경로:
// checkPermission: PackageManager → PermissionState.isGranted()
// AppOps 권한: AppOpsManager.checkOpNoThrow()
//              → AppOpsService (AMS 내부 서비스)
//              → 각 앱별 ops 상태 저장 (/data/system/appops.xml)

// SYSTEM_ALERT_WINDOW 체크 예시:
int result = appOpsManager.checkOpNoThrow(
    AppOpsManager.OP_SYSTEM_ALERT_WINDOW,
    uid, packageName
);
// ALLOW / DENY / DEFAULT 반환

// WMS.addWindow 내부:
// → 윈도우 타입이 TYPE_APPLICATION_OVERLAY이면
// → AppOpsManager.checkOpNoThrow(OP_SYSTEM_ALERT_WINDOW, ...) 확인
// → DENY이면 SecurityException 발생
```

```
AppOps의 특징:
  - 권한 부여/거부뿐 아니라 "최근 사용 시간" 추적
  - 사용자가 Settings에서 개별 앱의 특수 권한을 토글
  - 앱은 requestPermissions()가 아니라 Settings으로 유도
    → Settings.ACTION_MANAGE_OVERLAY_PERMISSION Intent 사용
  - 권한 사용 이력을 시스템이 기록 (개인정보 대시보드 기반)
```

---

## 💻 실험으로 확인하기

```bash
# 앱의 모든 권한 상태 확인
adb shell dumpsys package com.example.app | grep -A2 "grantedPermissions\|perms"

# 특정 권한의 granted 상태
adb shell pm check-permission android.permission.CAMERA com.example.app
# Result: granted

# 런타임 권한 강제 부여 (테스트용)
adb shell pm grant com.example.app android.permission.CAMERA

# 런타임 권한 취소
adb shell pm revoke com.example.app android.permission.CAMERA

# AppOps 상태 확인 (special permission)
adb shell appops get com.example.app SYSTEM_ALERT_WINDOW
# android.permission.SYSTEM_ALERT_WINDOW: allow

# AppOps 강제 설정 (테스트용)
adb shell appops set com.example.app SYSTEM_ALERT_WINDOW allow

# 권한 사용 이력 (Android 12+ 개인정보 대시보드)
adb shell dumpsys permission | grep -A5 "permission-use"

# SELinux 상태
adb shell getenforce
# Enforcing (아니면 Permissive)
```

```
// AOSP 소스 경로:
// frameworks/base/services/core/java/com/android/server/pm/permission/PermissionManagerService.java
// frameworks/base/services/core/java/com/android/server/AppOpsService.java
// frameworks/base/core/java/android/app/AppOpsManager.java
// system/sepolicy/  ← SELinux 정책 소스
// frameworks/base/core/java/android/content/pm/PackageManager.java
```

---

## ⚡ 성능 임팩트

```
checkPermission 비용:
  - 시스템 서비스 내부 호출: ~μs
  - 앱 → AMS/PMS Binder 경유: ~수십 μs
  - 캐시(UidPermissionState): 매번 DB 조회 없음
  → 권한 확인 자체는 성능 문제가 아님

requestPermissions 다이얼로그 비용:
  - 사용자 응답 대기 → UI 블로킹 없음 (비동기)
  - onRequestPermissionsResult 콜백으로 결과 수신
  - 잘못된 시점에 요청하면 UX 저하
  → "지금 당장 필요한 시점"에 요청하는 것이 원칙

AppOps 기록 비용:
  - 권한 사용 시마다 AppOpsService에 노트 기록
  - 비동기로 처리되어 호출자 블로킹 없음
  - 과도한 권한 사용은 개인정보 대시보드에 표시 → UX 영향
```

---

## 🤔 트레이드오프

```
install-time vs runtime 권한:
  install-time 장점:
    ✅ 앱 실행 중 다이얼로그 없음 → 매끄러운 UX
    ✅ 개발 간단 (권한 확인 코드 불필요)
  install-time 단점:
    ❌ 사용자가 설치 전에 모든 권한을 알아야 함 (현실적으로 안 읽음)
    ❌ 설치 = 모든 권한 동의 → 취소 불가

  runtime 장점:
    ✅ 사용 시점에 맥락과 함께 요청 → 사용자 이해 높음
    ✅ 개별 권한 허용/거부 가능
    ✅ 나중에 설정에서 취소 가능
  runtime 단점:
    ❌ 개발 복잡 (매번 checkSelfPermission + requestPermissions)
    ❌ 다이얼로그가 나쁜 UX 원인 될 수 있음 (너무 자주 요청)

SELinux 강제 모드 vs 허용 모드:
  Enforcing (출시 기기):
    ✅ 권한 체계 우회 시도를 커널에서 차단
    ❌ 개발 중 예상치 못한 거부 → 디버깅 어려움
  Permissive (개발/디버깅):
    ✅ 거부하지 않고 로그만 남김 → 정책 개발에 유용
    ❌ 보안 보장 없음 → 출시 기기에 사용 금지
```

---

## 📌 핵심 정리

```
권한 타입:
  normal (install-time): 자동 허용, 낮은 위험 (INTERNET 등)
  dangerous (runtime): 사용자 동의 필요 (CAMERA, LOCATION 등)
  signature: 같은 서명 앱만 허용 (시스템 내부 API)
  special: AppOps + 설정 화면 토글 (SYSTEM_ALERT_WINDOW 등)

checkPermission 경로:
  앱 호출 → Context.checkCallingPermission()
    → AMS.checkPermission()
      → PermissionManagerService.checkPermission()
        → UidPermissionState.isGranted()

권한 그룹 함정:
  그룹 내 한 권한 허용 → 같은 그룹 권한 자동 허용 가능
  Android 12+에서 더 엄격해짐 → 개별 권한 명시 요청이 안전

두 층의 보안:
  Layer 1: 안드로이드 권한 (AMS/PMS) — 앱 수준
  Layer 2: SELinux (커널) — 시스템 콜/파일 수준
  → 둘 다 통과해야 리소스 접근 가능

special permission:
  requestPermissions()가 아니라
  Settings 화면으로 유도 + AppOpsManager로 확인
```

---

## 🤔 생각해볼 문제

**Q1.** 앱이 `READ_CONTACTS`를 허용받은 상태에서 사용자가 설정에서 해당 권한을 취소했다. 이미 실행 중인 앱 프로세스는 즉시 연락처 접근이 차단되는가, 아니면 재시작 후에 차단되는가?

**Q2.** 두 앱이 같은 서명을 가지고 있을 때, `signature` 권한을 사용하면 어떤 보안 보장이 가능한가? OEM이 이 메커니즘을 어떻게 활용하는가?

**Q3.** SELinux가 있는데도 안드로이드 권한 시스템이 별도로 필요한 이유는 무엇인가? SELinux만으로는 부족한 것이 무엇인가?

> 💡 **해설**
>
> **Q1.** 즉시 차단된다. `checkPermission`은 매 호출마다 `PermissionManagerService`를 통해 현재 권한 상태를 조회한다. 권한이 취소되는 순간 `UidPermissionState`가 업데이트되고, 이후 앱의 모든 `checkCallingPermission` 호출은 DENIED를 반환한다. `ContentProvider`나 시스템 API는 접근 전에 권한을 확인하므로, 앱이 재시작하지 않아도 즉시 접근이 거부된다. 그러나 앱이 이미 메모리에 로드한 데이터(이미 읽어온 연락처 목록)는 권한 취소로 사라지지 않는다. 앱이 그 데이터를 내부적으로 계속 보유할 수 있다.
>
> **Q2.** 같은 서명을 공유하는 앱끼리만 `signature` 권한이 부여된다. OEM은 자신들이 서명한 시스템 앱들에게만 특권 API를 열어주는 데 활용한다. 예를 들어 삼성이 자체 갤러리 앱에 고해상도 카메라 RAW 파일 접근 API를 `signature` 권한으로 보호하면, 다른 앱은 RAW 접근 불가하고 삼성 갤러리만 허용된다. AOSP 시스템 자체도 `platform` 서명으로 시스템 앱들 간에 내부 API를 공유한다. `signature|privileged` 조합은 서명 + `/system/priv-app`에 설치된 앱이라는 두 조건을 모두 요구해 더 강력하다.
>
> **Q3.** SELinux는 프로세스의 타입(컨텍스트)과 리소스의 레이블을 기반으로 하는 강제 접근 제어(MAC)다. 앱마다 다른 사용자 동의 여부, 런타임에 변경되는 권한 상태, 권한 그룹·요청·취소 흐름 같은 동적인 개념을 SELinux 정책으로 표현하기 어렵다. SELinux 정책은 정적이며, "이 앱이 이 시점에 사용자에게 허락받았는가"를 검사하는 것은 SELinux의 역할이 아니다. 안드로이드 권한 시스템은 동적이고 사용자 의도 기반의 접근 제어를 담당하고, SELinux는 정적이고 앱이 우회할 수 없는 커널 수준 강제를 담당한다. 두 시스템은 서로의 약점을 보완하는 상호보완 관계다.

---

<div align="center">

**[⬅️ 이전: 프로세스 우선순위](./05-oom-adj.md)** | **[홈으로 🏠](../README.md)**

</div>
