# 프로세스 생성 — fork와 specialize

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `Zygote.forkAndSpecialize`는 어떤 인자를 받고, 각 인자가 무엇을 의미하는가?
- fork 직후 자식 프로세스에서 무엇이 바뀌는가?
- copy-on-write는 메모리 공유에서 어떻게 작동하고, 실제로 얼마나 공유되는가?
- USAP(Unspecialized App Process)이란 무엇이고 어떤 문제를 해결하는가?
- fork 후 첫 GC를 어떻게 최대한 피하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: fork만으로는 앱을 실행할 수 없다

`fork()`는 부모 프로세스를 그대로 복사한다. 하지만 복사된 자식은 부모(Zygote)의 상태 그대로다. 새 앱이 실행되려면 다음을 변경해야 한다.

```
fork() 직후 자식 프로세스의 상태 (아직 Zygote 상태):
  UID    = root
  GID    = root
  process name = zygote64
  SELinux context = u:r:zygote:s0
  capabilities = 모든 권한 (CAP_ALL)
  클래스 메모리 = Zygote와 동일한 CoW 공유

필요한 변환 (specialize):
  UID    → 앱 UID (예: 10152)
  GID    → 앱 GID
  process name → com.example.myapp
  SELinux context → u:r:untrusted_app:s0:...
  capabilities → 제한된 권한만
  nice name → 프로세스 이름 변경
```

이 "변환" 단계를 specialize라고 부른다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "fork하면 바로 앱이 실행된다"

```
❌ 잘못된 이해:
  Zygote.forkAndSpecialize() 호출
    → fork() 완료
    → 앱 바로 실행

✅ 실제 흐름:
  Zygote.forkAndSpecialize() 호출
    → fork()          [커널: 주소 공간 복사, CoW 설정]
    → specializeAppProcess()   [AMS가 전달한 uid, gid, seInfo 적용]
    → RuntimeInit.commonInit()
    → ActivityThread.main()   [이제서야 앱 코드 실행]
```

### Before: "fork하면 모든 메모리가 복사된다"

```
❌ 잘못된 이해:
  fork() → Zygote의 수백 MB 메모리가 통째로 자식에게 복사됨

✅ 실제:
  fork() → 가상 주소 공간 매핑 테이블만 복사 (CoW 설정)
  실제 물리 페이지는 읽기 전용으로 공유
  자식이 페이지를 수정할 때만 그 페이지를 물리적으로 복사 (CoW 발동)
```

---

## ✨ 올바른 이해와 사용

```
forkAndSpecialize의 전체 흐름:

AMS/ZygoteProcess
  │ (소켓으로 인자 전달)
  ▼
Zygote (부모)
  ├── fork()
  │     ├── 부모: 자식 PID 반환, 소켓 루프 계속
  │     └── 자식: pid = 0 반환
  │
  └── (자식 프로세스 계속)
       ├── specializeAppProcess(uid, gid, gids, runtimeFlags, ...)
       │     ├── setuid(uid), setgid(gid)
       │     ├── setgroups(gids)
       │     ├── selinux_android_setcontext(seInfo)
       │     ├── prctl(PR_SET_NAME, niceName)
       │     └── dropCapabilities()
       ├── 앱별 런타임 설정 (디버그 모드, 프로파일링 등)
       └── ActivityThread.main() 진입
```

---

## 🔬 내부 동작 원리

### 1. forkAndSpecialize의 인자

AMS가 Zygote 소켓으로 전달하는 인자 목록은 다음과 같다.

```java
// frameworks/base/core/java/com/android/internal/os/Zygote.java

static int forkAndSpecialize(
    int uid,             // 앱 UID (예: 10152)
    int gid,             // 앱 기본 GID
    int[] gids,          // 보조 GID 목록 (inet, bluetooth, sdcard_r 등)
    int runtimeFlags,    // 디버그·프로파일·JIT 옵션 플래그
    int[][] rlimits,     // 리소스 제한 (RLIMIT_NOFILE 등)
    int mountExternal,   // 외부 스토리지 마운트 방식
    String seInfo,       // SELinux 정보 ("default:targetSdkVersion=33" 등)
    String niceName,     // 프로세스 이름 (패키지명)
    int[] fdsToClose,    // fork 후 자식에서 닫을 fd 목록
    int[] fdsToIgnore,   // ignore할 fd 목록
    boolean startChildZygote,  // true면 자식도 Zygote처럼 동작 (WebView용)
    String instructionSet,     // "arm64" 등 ISA
    String appDataDir,   // /data/data/com.example.app 경로
    boolean isTopApp,    // 최상위 앱 여부 (CPU affinity 조정용)
    String[] pkgDataInfoList, // 패키지 데이터 경로 정보
    String[] allowlistedDataInfoList, // 화이트리스트 데이터 경로
    boolean bindMountAppDataDirs,     // 앱 데이터 바인드 마운트 여부
    boolean bindMountAppStorageDirs   // 스토리지 바인드 마운트 여부
)
```

### 2. 네이티브 fork 수행

실제 `fork()` 시스템 콜은 네이티브 레이어에서 이뤄진다.

```java
// frameworks/base/core/java/com/android/internal/os/Zygote.java

public static int forkAndSpecialize(...) {
    ZygoteHooks.preFork();
    // GC 일시 정지, 스레드 상태 정리 (fork 전 필수)

    int pid = nativeForkAndSpecialize(uid, gid, gids, runtimeFlags,
            rlimits, mountExternal, seInfo, niceName, fdsToClose,
            fdsToIgnore, startChildZygote, instructionSet, appDataDir,
            isTopApp, pkgDataInfoList, allowlistedDataInfoList,
            bindMountAppDataDirs, bindMountAppStorageDirs);

    if (pid == 0) {
        // 자식 프로세스
        Zygote.nativeUnmountStorageOnInit();
        IoUtils.closeQuietly(serverPipeFd);
    }

    ZygoteHooks.postForkCommon();
    return pid;
}
```

`nativeForkAndSpecialize`는 C++ 레이어(`com_android_internal_os_Zygote.cpp`)에서 최종적으로 `fork()` 시스템 콜을 호출한다.

### 3. specializeAppProcess — 권한과 정체성 변환

fork 직후 자식 프로세스에서 수행되는 specialize 단계의 핵심 작업들.

```c
// frameworks/base/core/jni/com_android_internal_os_Zygote.cpp (간략화)

static void SpecializeCommon(JNIEnv* env, uid_t uid, gid_t gid,
        jintArray javaGids, jint runtime_flags, ...,
        jstring java_se_info, jstring java_nice_name, ...) {

    // 1. 보조 그룹 설정
    SetGids(env, javaGids, is_system_server, fail_fn);

    // 2. 리소스 제한 설정
    SetRLimits(env, javaRlimits, fail_fn);

    // 3. 스케줄러 우선순위 조정 (isTopApp이면 CPU 큰 코어 친화성)
    if (is_top_app) {
        SetSchedulerPolicy(fail_fn, true);
    }

    // 4. UID/GID 변경 (가장 중요한 단계)
    if (setresgid(gid, gid, gid) == -1) fail("setresgid failed");
    if (setresuid(uid, uid, uid) == -1) fail("setresuid failed");

    // 5. capabilities 드롭 (root 권한 제거)
    DropCapabilitiesBoundingSet(fail_fn);
    SetCapabilities(permitted_capabilities, effective_capabilities,
            permitted_capabilities, fail_fn);

    // 6. SELinux 컨텍스트 변경
    selinux_android_setcontext(uid, is_system_server, se_info_c_str,
            nice_name_c_str);

    // 7. 프로세스 이름 변경
    if (nice_name_c_str != nullptr) {
        SetThreadName(nice_name_c_str);  // /proc/self/comm 갱신
    }

    // 8. 앱 데이터 디렉토리 바인드 마운트
    if (bind_mount_app_data_dirs) {
        BindMountAppDataDirs(...);
    }
}
```

### 4. copy-on-write — 실제 공유 메모리 확인

fork 후 자식 프로세스의 메모리 맵에서 Zygote와 공유되는 영역을 직접 확인할 수 있다.

```bash
# 앱 PID 확인
APP_PID=$(adb shell pidof com.example.myapp)

# 메모리 맵 확인 (framework.jar, boot.oat 등이 공유됨)
adb shell cat /proc/$APP_PID/maps | grep -E '\.art|\.oat|\.vdex|framework'

# 출력 예:
# 71a4000000-71a5000000 r--p 00000000 fd:00 1234  /apex/com.android.art/javalib/boot.art
# 71a5000000-71c0000000 r-xp 01000000 fd:00 1234  /apex/com.android.art/javalib/boot.oat
# ...

# PSS(Proportional Set Size) 측정으로 공유 비율 확인
adb shell dumpsys meminfo $APP_PID
# → "Pss Total", "Private Dirty", "Shared Dirty" 항목 비교
# Shared Dirty가 클수록 Zygote와 공유 중인 더티 페이지가 많은 것
```

실제 측정에서 `boot.art`, `boot.oat` 등 프레임워크 관련 파일들이 여러 앱 프로세스 간에 공유된다. 메모리 맵의 퍼미션이 `r--p` 또는 `r-xp`(읽기 전용, 실행 가능)인 페이지들이 CoW 공유 대상이다. 앱이 이 페이지를 쓰는 순간 커널이 private copy를 생성한다.

```bash
# 공유 페이지 비율 더 자세히: smaps
adb shell cat /proc/$APP_PID/smaps | grep -A 15 'boot.art'
# Shared_Clean: 공유되는 읽기 전용 페이지 (CoW 미발동)
# Private_Dirty: 앱이 수정해서 자기 것이 된 페이지
```

### 5. USAP — Unspecialized App Process

Android 10(Q)에서 도입된 USAP는 Zygote fork의 레이턴시를 더 줄이기 위한 메커니즘이다.

```
기존 방식:
  앱 시작 요청 → Zygote fork() → specialize → 앱 실행
  fork() 자체는 빠르지만 Zygote가 단일 스레드이므로
  요청이 많아지면 순차 처리됨

USAP 방식:
  시스템 idle 상태일 때 Zygote가 미리 fork해둠
  → Unspecialized App Process 풀 유지
  → 앱 요청 오면 풀에서 꺼내 specialize만 수행
  → fork() 레이턴시 제거

Zygote (부모)
  ├── USAP 풀 관리
  │     ├── unspecialized process 1 (대기 중)
  │     ├── unspecialized process 2 (대기 중)
  │     └── unspecialized process 3 (대기 중)
  │
  └── 앱 요청 수신
        → 풀에서 프로세스 선택
        → specialize만 수행 (fork 생략)
        → 비어진 풀은 idle 시 보충
```

```bash
# USAP 풀 관련 소켓 확인
adb shell ls /dev/socket/usap_pool_*
# /dev/socket/usap_pool_primary
# /dev/socket/usap_pool_secondary

# USAP 관련 시스템 속성
adb shell getprop | grep usap
# ro.zygote.disable_gl_preload, persist.device_config.runtime_native.usap_pool_enabled 등
```

```java
// frameworks/base/core/java/com/android/internal/os/ZygoteServer.java

// USAP 풀 크기 결정
private int getUsapPoolSize() {
    // 기본값: 1~10 프로세스
    return SystemProperties.getInt("persist.device_config.runtime_native.usap_pool_size",
            USAP_POOL_SIZE_DEFAULT);
}
```

### 6. fork 후 첫 GC 회피

Zygote에서 preload된 객체들은 ART의 `ZygoteSpace`에 위치한다. 이 영역은 읽기 전용으로 표시되어 GC의 이동 대상에서 제외된다.

```java
// frameworks/base/core/java/com/android/internal/os/ZygoteInit.java

private static void preloadClasses() {
    // ... 클래스 로딩 ...

    // 로딩 완료 후 GC 수행 → 힙 정리
    runtime.gcSoftReferences();
    runtime.runFinalization();
    System.gc();  // 명시적 GC

    // 이후 Zygote 힙의 preloaded 영역을 읽기 전용으로 변환
    // → fork된 자식들이 이 영역을 건드리지 않아 CoW 미발동
    // → 자식에서의 첫 GC 부담 최소화
}
```

ART 런타임은 Zygote의 힙을 `ImageSpace`(boot.art)와 `ZygoteSpace`로 나눈다. fork된 자식 프로세스는 이 영역들을 읽기 전용으로 공유하며, GC가 이 영역을 스캔할 때 수정하지 않으므로 CoW가 발동하지 않는다.

---

## 💻 실험으로 확인하기

```bash
# 1. fork 직후 자식 프로세스의 UID 변화 확인
APP_PID=$(adb shell pidof com.example.myapp)
adb shell cat /proc/$APP_PID/status | grep -E 'Uid|Gid|Name|SELinux'

# 출력 예:
# Name:   com.example.myapp
# Uid:    10152  10152  10152  10152
# Gid:    10152  10152  10152  10152

# 2. SELinux 컨텍스트 확인
adb shell cat /proc/$APP_PID/attr/current
# u:r:untrusted_app:s0:c152,c256,c512,c768

# Zygote의 SELinux 컨텍스트
ZYGOTE_PID=$(adb shell pidof zygote64)
adb shell cat /proc/$ZYGOTE_PID/attr/current
# u:r:zygote:s0

# 3. 메모리 공유 현황
adb shell dumpsys meminfo com.example.myapp
# → "Shared Clean", "Shared Dirty" 확인
# → Shared Clean이 클수록 CoW 미발동 공유 메모리가 많은 것

# 4. /proc/$PID/maps로 공유 영역 직접 확인
adb shell cat /proc/$APP_PID/maps | grep -c 'framework'
# 공유된 framework 관련 매핑 수

# 5. USAP 활성화 여부 확인
adb shell getprop persist.device_config.runtime_native.usap_pool_enabled
```

---

## ⚡ 성능 임팩트

```
fork vs exec의 비용 차이:
  exec (처음부터 JVM 초기화): ~500~2000ms
  fork (Zygote 복사):          ~10~30ms
  specialize 추가 비용:         ~30~80ms
  총 fork+specialize:           ~40~110ms

USAP를 쓰면:
  fork 비용 제거 → specialize만 ~30~80ms
  체감 앱 시작이 30~50ms 추가 단축

CoW 효과:
  앱 시작 직후 RSS(Resident Set Size) vs PSS 비교:
  실제 물리 메모리 점유(PSS): ~30~60MB
  가상 메모리 크기(VSS): ~500MB 이상
  → 대부분의 가상 주소는 Zygote와 공유되는 CoW 페이지

공유 클래스 메모리 통계 (픽셀 기기 참고):
  boot.art: ~10~20MB (공유)
  boot.oat: ~30~50MB (공유, 읽기 전용)
  앱별 추가 물리 메모리: ~20~40MB
```

---

## 🤔 트레이드오프

```
fork 기반 방식의 장점:
  ✅ 앱 시작 속도 극적 단축 (수백 ms 절감)
  ✅ CoW로 물리 메모리 공유 → 동시 앱 수 증가 가능
  ✅ USAP로 추가 레이턴시 제거 가능

fork 기반 방식의 단점:
  ❌ Zygote 자체가 POSIX fork 안전 조건 맞춰야 함
     (fork 전 멀티스레드 금지, 뮤텍스 상태 정리 등)
  ❌ Zygote 힙 오염 시 모든 앱에 영향
  ❌ USAP 유지 비용 (미리 fork된 프로세스들이 메모리 점유)
  ❌ specialize 이후에도 완전한 격리가 안 된 엣지케이스
     (파일 디스크립터 누수 등)

USAP 트레이드오프:
  ✅ fork 레이턴시 제거 → 빠른 앱 시작
  ❌ 유휴 프로세스들이 메모리 점유 (기기 메모리에 따라 비활성화)
  ❌ 풀 보충 비용 발생 (USAP 사용 후 새로 fork해야 함)
```

---

## 📌 핵심 정리

```
forkAndSpecialize = fork() + specialize() 두 단계

주요 인자:
  uid, gid, gids → 앱의 리눅스 신원
  seInfo         → SELinux 컨텍스트 변환 정보
  niceName       → 프로세스 이름
  runtimeFlags   → JIT·디버그 옵션

fork 직후 자식에서 바뀌는 것:
  UID/GID → 앱 전용 값 (root에서 앱 UID로)
  SELinux → u:r:untrusted_app:s0:...
  process name → 패키지명
  capabilities → 대부분 드롭됨

메모리 공유:
  boot.art, boot.oat 등 CoW 공유
  앱이 수정하는 페이지만 물리 복사
  → 앱별 추가 메모리 수십 MB 수준

USAP (Android 10+):
  미리 fork해 둔 프로세스 풀
  요청 시 specialize만 수행 → fork 레이턴시 제거
```

---

## 🤔 생각해볼 문제

**Q1.** `forkAndSpecialize`가 호출되기 직전에 Zygote는 왜 GC 스레드를 포함한 모든 스레드를 멈춰야 하는가?

> 💡 **해설**
> `fork()`는 호출한 스레드만 자식 프로세스에 복사된다. 만약 GC 스레드나 다른 백그라운드 스레드가 실행 중에 fork되면, 자식 프로세스에는 그 스레드들이 없는데 해당 스레드들이 잡고 있던 뮤텍스(mutex)는 여전히 잠금 상태로 복사된다. 자식 프로세스가 그 뮤텍스를 획득하려 하면 아무도 잠금을 풀어줄 스레드가 없으므로 영원히 대기하게 된다(데드락). 이를 "pthread mutex after fork" 문제라고 한다. Zygote가 `preFork()`에서 GC를 일시 정지하고 모든 스레드를 안전한 상태로 만든 후 fork하는 이유가 바로 이것이다.

**Q2.** USAP 풀에 있는 프로세스들은 아직 specialize되지 않은 상태인데, 이 프로세스들의 SELinux 컨텍스트는 어떻게 되어 있을까? 그리고 보안 관점에서 어떤 위험이 있을 수 있는가?

> 💡 **해설**
> USAP 프로세스들은 아직 specialize되지 않았으므로 Zygote에서 fork된 직후 상태, 즉 Zygote와 유사한 SELinux 컨텍스트(`u:r:zygote:s0` 또는 `u:r:app_zygote:s0`)를 갖는다. 이 상태에서는 아직 앱 UID나 SELinux 제약이 적용되지 않아 일반 앱보다 넓은 권한을 가진다. 보안 관점에서 이 창이 짧게 열려 있으므로, USAP 프로세스가 specialize되기 전에 어떤 코드도 실행하지 않도록 설계되어 있다. 실제로 USAP 프로세스는 소켓을 통해 specialize 명령을 기다릴 뿐 다른 동작을 하지 않으며, SELinux 정책으로 그 외의 접근이 차단된다. 그럼에도 USAP 관련 취약점이 가끔 발견되어 패치되고 있어 주의가 필요하다.

**Q3.** copy-on-write 덕분에 앱들이 프레임워크 클래스 코드 페이지를 공유하는데, 앱이 reflection으로 프레임워크 클래스를 수정(접근 제한 우회 등)하면 CoW가 발동해 물리 메모리가 복사될까?

> 💡 **해설**
> 클래스의 코드 자체(`boot.oat` 내 기계 코드)는 읽기 전용(`r-xp`)으로 매핑되어 있어 수정할 수 없으므로 CoW가 발동하지 않는다. Reflection으로 필드 값을 변경하거나 private 메서드에 접근하는 행위는 클래스 객체의 힙 데이터(쓰기 가능 영역)를 건드리는 것이므로, 해당 힙 페이지에 대해 CoW가 발동해 그 페이지는 앱 전용 물리 복사본이 생긴다. 즉 코드 페이지는 공유된 채로 유지되고, 클래스 객체의 메타데이터 페이지만 CoW가 발동한다. Android 9+에서 non-SDK API 제한이 강화된 이유 중 하나가 이런 reflection을 통한 내부 상태 변경이 예측 불가능한 동작을 유발할 수 있기 때문이다.

---

<div align="center">

**[⬅️ 이전: Zygote](./01-zygote.md)** | **[다음: Application 객체와 앱 생명 ➡️](./03-application-and-app-life.md)**

</div>
