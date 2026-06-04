# 앱 프로세스와 샌드박스 — UID·SELinux·격리

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 앱마다 고유한 UID가 부여되는 이유와 그것이 보안과 어떻게 연결되는가?
- 다중 사용자(Work Profile·멀티 사용자) 환경에서 UID는 어떻게 계산되는가?
- SELinux가 없던 시절 UID 격리만으로는 어떤 것을 막지 못했는가?
- 앱이 절대로 할 수 없는 것과 할 수 있는 것의 경계는 어디인가?
- `/data/data/<package>/` 아래 파일을 다른 앱이 읽을 수 없는 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제: 신뢰할 수 없는 앱이 다른 앱·시스템 데이터에 접근하려 한다

스마트폰에는 뱅킹 앱·메신저·게임이 공존한다. 게임 앱이 뱅킹 앱의 저장 데이터나 메신저의 인증 토큰을 읽을 수 있어선 안 된다. 동시에 앱 개발자는 "나는 안전하게 격리되어 있다"는 보장 아래 앱을 만들어야 한다.

```
격리 없는 가상 시스템:

게임 앱 프로세스
  open("/data/data/com.kakaobank.app/databases/accounts.db")
  → 성공! 다른 앱 DB 읽기 가능

악성 앱
  write("/proc/sys/kernel/...") → 커널 파라미터 변경
  open("/dev/binder")          → Binder 드라이버에 직접 ioctl
  ptrace(뱅킹 앱 PID)         → 다른 앱 메모리 읽기

→ 이 모든 것을 막는 메커니즘이 "샌드박스"
```

안드로이드 샌드박스는 세 겹으로 이루어진다:

```
격리 계층 1: Linux UID/GID 기반 파일 권한
격리 계층 2: SELinux MAC (Mandatory Access Control)
격리 계층 3: 커널 namespace (네트워크·마운트 격리, Android 12+)
```

---

## 😱 잘못된 이해

### Before: 흔한 오해 1 — "루트 권한 없으면 안전하다"

```
❌ 잘못된 이해:
  "앱은 루트가 아니니까 시스템을 건드릴 수 없다"
  "UID 격리만 있으면 다른 앱을 건드릴 수 없다"

✅ 실제:
  UID 격리는 파일 접근을 막는다
  그러나 UID 격리만으로는:
  - 커널 취약점 직접 공격 → 막지 못함
  - 같은 UID를 공유하는 앱끼리 (android:sharedUserId) → 격리 없음
  - /proc 파일시스템 정보 노출 → 다른 프로세스 일부 정보 노출 가능
  
  SELinux가 UID 격리 위에 추가 제어층:
  - 앱이 /proc/sysrq-trigger 에 쓰려는 시도 → SELinux 차단
  - 앱이 /dev/mem 접근 시도 → SELinux 차단
  - UID로는 허용되어도 SELinux 정책이 금지하면 차단
```

### Before: 흔한 오해 2 — "android:sharedUserId는 그냥 편의 기능이다"

```kotlin
// ❌ 잘못된 이해:
// android:sharedUserId="com.example.shared" 는
// 두 앱이 같은 회사 것임을 "표시"하는 것뿐

// ✅ 실제:
// sharedUserId를 공유하면 같은 Linux UID를 부여받음
// → 두 앱이 서로의 파일을 읽고 쓸 수 있음
// → 같은 프로세스에서 실행될 수도 있음
// → 보안 경계가 완전히 무너짐

// Android 9+에서 deprecated된 이유:
// → sharedUserId 앱 간 보안 격리 불가
// → 설치 순서에 따라 UID가 달라지는 버그
// → 대안: AIDL / Content Provider / FileProvider 사용
```

---

## ✨ 올바른 이해와 패턴

### After: UID 계산 방식

```
기본 사용자 (user_id = 0):
  app_id = 10000 + (패키지 설치 순서)
  UID    = app_id

  예) 첫 번째 설치 앱: app_id = 10001, UID = 10001
      두 번째 설치 앱: app_id = 10002, UID = 10002

다중 사용자 환경 (user_id > 0):
  UID = user_id × 100000 + app_id

  예) Work Profile (user_id = 10):
      같은 앱의 Work Profile 인스턴스 UID = 10 × 100000 + 10001 = 1010001

  → 같은 앱이라도 Work Profile 인스턴스와 개인 프로필 인스턴스는
    다른 UID를 가짐 → 완전히 격리된 데이터 공간
```

```
특수 UID:
  0       root     → 시스템 부트 프로세스 (앱은 절대 아님)
  1000    system   → system_server
  1001    radio    → 통화·SMS 데몬
  1002    bluetooth→ 블루투스 데몬
  2000    shell    → adb shell 사용자
  10000+  앱       → 일반 사용자 앱
```

### After: 앱이 가질 수 없는 것 vs 가질 수 있는 것

```
앱이 절대로 할 수 없는 것:
  ❌ 다른 앱의 /data/data/<pkg>/ 읽기/쓰기 (UID + SELinux 차단)
  ❌ 다른 앱의 메모리 공간 직접 읽기 (프로세스 격리)
  ❌ /dev/binder 에 임의 ioctl (SELinux untrusted_app 도메인 차단)
  ❌ 커널 파라미터 변경 (/proc/sys/...)
  ❌ 하드웨어 직접 제어 (/dev/mem, /dev/video 등)
  ❌ 권한 없이 다른 앱의 연락처·위치·카메라 접근
  ❌ 백그라운드에서 무제한 CPU/네트워크 사용 (Android 6+ 제한)

앱이 할 수 있는 것 (권한 허용 후):
  ✅ 자신의 /data/data/<package>/ 읽기/쓰기 (UID 소유권)
  ✅ Binder를 통해 시스템 서비스 호출
  ✅ READ_CONTACTS 권한 후 ContentProvider로 연락처 조회
  ✅ CAMERA 권한 후 CameraManager로 카메라 접근
  ✅ INTERNET 권한 후 소켓 생성 (SELinux는 허용)
  ✅ 자신의 인터넷 트래픽 송수신
  ✅ SharedPreferences, Room DB (자기 data 디렉토리)
  ✅ FileProvider로 공유한 파일을 다른 앱이 읽도록 허용
```

---

## 🔬 내부 동작 원리 — 세 겹의 격리

### 1. Linux UID 기반 파일 권한

```bash
# 기기에서 앱 데이터 디렉토리 권한 확인
# adb shell (루트 권한 필요)
adb shell ls -la /data/data/ | grep com.kakaobank

# 출력 예:
# drwx------  5 u0_a87 u0_a87 4096 2024-01-15 10:23 com.kakaobank.app

# drwx------: 소유자만 읽기/쓰기/진입 가능, 그룹/기타는 전혀 불가
# u0_a87: 카카오뱅크 앱의 Linux 유저 이름 (UID 10087)
# → UID 10088인 다른 앱이 이 디렉토리에 접근하면 EACCES(Permission denied)
```

```java
// PackageManagerService가 앱 설치 시 디렉토리 생성 및 UID 설정
// AOSP 경로: frameworks/base/services/core/java/com/android/server/pm/PackageManagerService.java

// 앱에 새 UID 할당
final int uid = UserHandle.getUid(userId,
        mSettings.newUserIdLPw(pkg));

// Installer를 통해 /data/data/<package>/ 생성
mInstaller.createAppData(volumeUuid, packageName, userId, flags, appId, ...);
// → 실제로는 installd 데몬이 mkdir + chown + chmod 수행
```

### 2. SELinux MAC — untrusted_app 도메인

```
SELinux는 리눅스 UID 위에서 동작하는 추가 정책 계층.
"UID가 허용해도 SELinux가 거부하면 차단"

앱 프로세스의 SELinux 컨텍스트:
  u:r:untrusted_app:s0:c[category1],[category2]

  u       = SELinux user
  r       = 역할 (role)
  untrusted_app = 도메인 (Type Enforcement의 핵심)
  s0      = 민감도 레벨
  c[...]  = MLS 카테고리 (앱마다 고유한 카테고리 부여)

untrusted_app 도메인이 허용받지 못한 것들:
  - 대부분의 /dev/ 파일에 직접 접근 불가
  - /sys/kernel/ 쓰기 불가
  - 다른 앱의 SELinux 카테고리 파일에 접근 불가
  - 네이티브 디버거(ptrace) 다른 앱에 attach 불가
```

```bash
# 앱 프로세스의 SELinux 컨텍스트 확인
adb shell ps -Z | grep com.example.app
# u:r:untrusted_app:s0:c176,c256 ... com.example.app

# 시스템 서버의 컨텍스트 (비교)
adb shell ps -Z | grep system_server
# u:r:system_server:s0 ... system_server

# SELinux 거부 로그 확인
adb shell logcat | grep "avc: denied"
```

### 3. 앱 데이터 경로와 격리

```
앱이 접근할 수 있는 파일 공간:

/data/data/<package>/                  내부 저장소 (UID 소유)
  ├── databases/                       Room/SQLite DB
  ├── shared_prefs/                    SharedPreferences
  ├── files/                           getFilesDir()
  ├── cache/                           getCacheDir()
  └── lib/                             네이티브 .so (읽기 전용)

/sdcard/Android/data/<package>/        외부 저장소 (앱별 경로)
  ├── files/                           getExternalFilesDir()
  └── cache/                           getExternalCacheDir()

/sdcard/ (루트)                        공유 외부 저장소
  → READ_EXTERNAL_STORAGE 권한 필요 (Android 12까지)
  → Android 13+: 미디어별 세분화 권한 (READ_MEDIA_IMAGES 등)

격리 메커니즘:
  내부 저장소: UID 소유권 + SELinux 카테고리 매칭
  외부 저장소: FUSE 파일시스템 + GID 기반 제어 (Android 11+ scoped storage)
```

---

## 💻 실험으로 확인하기

### 실험 1: 앱 UID 확인

```bash
# 앱의 UID 확인
adb shell cat /proc/$(adb shell pidof com.example.app)/status | grep Uid

# 또는 dumpsys로 확인
adb shell dumpsys package com.example.app | grep userId
# userId=10234

# UID → 사용자 이름 변환
adb shell id $(adb shell cat /proc/$(adb shell pidof com.example.app)/status | grep Uid | awk '{print $2}')
```

### 실험 2: 파일 권한으로 격리 확인

```bash
# 루트 권한으로 앱 데이터 디렉토리 확인
adb root
adb shell ls -la /data/data/ | head -20

# 특정 앱 내부 파일 권한
adb shell ls -la /data/data/com.example.app/

# 다른 앱이 접근 시도 (non-root adb에서)
adb unroot
adb shell run-as com.example.app ls /data/data/com.other.app/
# run-as는 대상 앱의 UID로 명령 실행 → 다른 앱 접근 불가
```

### 실험 3: SELinux 정책 확인

```bash
# SELinux 현재 상태
adb shell getenforce
# Enforcing (거부가 실제로 적용됨)

# 최근 SELinux 거부 로그
adb shell logcat -d | grep "avc: denied" | tail -20

# 앱 프로세스의 SELinux 컨텍스트
adb shell cat /proc/$(adb shell pidof com.example.app)/attr/current
# u:r:untrusted_app:s0:c[...] 형태
```

---

## ⚡ 성능 임팩트

```
UID 기반 권한 검사 비용:
  파일 open() 시 커널이 inode의 UID/GID와 호출자 UID 비교
  → 단순 정수 비교, ~나노초 수준
  → 앱 성능에 사실상 영향 없음

SELinux 비용:
  각 시스템 콜마다 SELinux 정책 조회
  안드로이드에서 최적화된 측정치: ~1~3% CPU 오버헤드 (정책 캐싱으로 최소화)
  정책 캐시(AVC cache)가 힛 시: ~나노초
  캐시 미스 + 정책 탐색: ~수 마이크로초

격리의 실질적 비용:
  프로세스 분리 → 데이터 공유를 IPC(Binder/ContentProvider)로 해야 함
  → 직접 메모리 접근 대비 ~100~1000배 느린 공유
  이것이 안드로이드에서 "앱 간 통신은 무겁다"는 근본 이유
```

---

## 🤔 트레이드오프

```
강한 격리(현재 안드로이드)의 장점:
  ✅ 악성 앱이 다른 앱 데이터에 접근 불가
  ✅ 앱 크래시가 다른 앱에 영향 없음
  ✅ 프라이버시 — 앱마다 독립된 데이터 공간

강한 격리의 단점:
  ❌ 앱 간 데이터 공유가 복잡 (ContentProvider, FileProvider, Intent)
  ❌ 격리 경계를 넘는 공유는 성능 비용 (IPC)
  ❌ 기능이 많을수록 권한 요청이 늘어남 → UX 마찰

완화 메커니즘 (격리를 유지하면서 공유를 허용):
  Content Provider: 데이터베이스 레코드 단위 공유
  FileProvider:     특정 파일을 일시적으로 URI로 공유
  Intent/Bundle:    소량의 데이터(~1MB 이하) 전달
  AIDL Service:     기능(API)을 IPC로 공유

SELinux의 트레이드오프:
  ✅ UID로 막지 못하는 커널 접근까지 차단
  ❌ 정책 관리 복잡 — 새 기능 추가 시 새 SELinux 정책 작성 필요
  ❌ 잘못된 정책 → 정상 기능 차단 (개발 중 "avc: denied" 디버깅 필요)
```

---

## 📌 핵심 정리

```
샌드박스 세 겹:
  1. Linux UID/GID: 파일 소유권 기반 접근 제어
  2. SELinux MAC:  UID 위의 추가 정책 (untrusted_app 도메인)
  3. Scoped Storage: 미디어/파일 접근 세분화 (Android 10+)

UID 계산:
  기본 사용자: UID = 10000 + app_id
  다중 사용자: UID = user_id × 100000 + app_id
  → Work Profile 앱은 개인 프로필 앱과 완전히 다른 UID

앱이 가질 수 없는 것:
  다른 앱 /data/data/ 접근 (UID 소유권 차단)
  다른 앱 메모리 (프로세스 격리)
  /dev/ 하드웨어 직접 (SELinux untrusted_app 차단)
  권한 없는 시스템 서비스 기능

앱이 가질 수 있는 것:
  자신의 /data/data/<package>/ 완전 제어
  Binder를 통한 시스템 서비스 (권한 검사 후)
  인터넷 (INTERNET 권한 → SELinux 허용)
  타 앱이 공유한 URI (FileProvider, ContentProvider)
```

---

## 🤔 생각해볼 문제

**Q1.** 같은 개발사(예: 카카오)의 앱들(카카오톡·카카오뱅크·카카오맵)이 데이터를 효율적으로 공유하고 싶다. `android:sharedUserId`가 deprecated된 지금, 어떤 방법들이 있으며 각각의 보안·성능 트레이드오프는?

**Q2.** SELinux가 Enforcing 모드일 때 앱 개발 중 "avc: denied" 오류를 만났다. 이를 Permissive로 바꿔서 해결하면 안 되는 이유는 무엇이며, 올바른 해결 방법은 무엇인가?

**Q3.** Work Profile에서 실행 중인 앱(user_id=10)의 UID와 개인 프로필의 같은 앱(user_id=0)의 UID가 다르다. 이 두 인스턴스가 데이터를 공유하려면 어떤 메커니즘이 필요하며, 안드로이드는 이를 어떻게 지원하는가?

> 💡 **해설**
>
> **Q1.** 세 가지 주요 방법이 있다. 첫째, **ContentProvider**는 데이터베이스 레코드 단위 접근을 허용하며, `android:exported`와 `android:permission`으로 세밀하게 제어할 수 있다. IPC 비용이 있지만 스키마 변경에 유연하다. 둘째, **FileProvider**는 특정 파일의 URI를 Intent에 담아 공유하며, 파일 접근 권한을 일시적으로 부여한다. 대용량 데이터(이미지·동영상) 전달에 적합하다. 셋째, **AIDL 바인드 서비스**는 한 앱이 서비스를 제공하고 다른 앱이 Binder로 메서드를 호출하는 방식으로, 실시간 기능 공유에 적합하다. 보안 면에서 세 방법 모두 명시적 권한 부여가 필요하므로 sharedUserId처럼 경계가 완전히 무너지지 않는다.
>
> **Q2.** Permissive로 바꾸면 SELinux 거부가 로그만 남고 실제 차단은 하지 않는다. 개발 중 일시 사용은 가능하지만, 릴리스 빌드에서는 반드시 Enforcing이어야 한다. Permissive 릴리스는 악성 앱이 커널 취약점을 활용하거나 다른 앱 데이터에 접근하는 것을 막지 못한다. 올바른 해결책은 AOSP의 SELinux 정책 소스(`system/sepolicy/`)에서 해당 앱의 도메인 규칙에 필요한 allow 규칙을 추가하거나, 앱 코드에서 해당 접근이 필요한 이유를 재검토해 더 안전한 대안(Binder API, ContentProvider)으로 대체하는 것이다. 시스템 앱이라면 `platform_app` 도메인으로 격상하거나 별도 커스텀 도메인을 만드는 방법도 있다.
>
> **Q3.** Work Profile과 개인 프로필 사이의 데이터 공유는 안드로이드의 **Cross Profile** 메커니즘으로 이루어진다. 기본적으로 두 프로필은 완전히 격리되어 있어 Binder 호출도 차단된다. 데이터 공유가 필요하면 `DevicePolicyManager`가 허용한 앱만이 크로스 프로필 통신을 할 수 있다. 기술적으로는 `CrossProfileAppsService`가 두 user_id 간 Intent 전달을 중재하며, `CrossProfileIntentForwarder`가 Work Profile Intent를 개인 프로필로 포워딩한다. 연락처 앱처럼 두 프로필을 통합 보여주는 경우에는 `ContactsProvider`가 두 인스턴스의 데이터를 병합해 단일 ContentProvider 인터페이스로 노출한다. 이 모든 교차 접근은 DevicePolicy 허용 여부를 확인한 후에만 가능하다.

---

<div align="center">

**[⬅️ 이전: system_server 프로세스](./03-system-server.md)** | **[다음: 탭 한 번의 여정 ➡️](./05-tap-to-callback.md)**

</div>
