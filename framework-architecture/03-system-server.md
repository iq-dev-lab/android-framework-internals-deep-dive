# system_server 프로세스 — 안드로이드의 심장

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `system_server`는 무엇이며, 왜 별도 프로세스로 존재하는가?
- `SystemServer.main()`이 부팅 시 어떤 순서로 서비스를 등록하는가?
- AMS·WMS·PMS는 각각 무엇을 책임지며 어디에 코드가 있는가?
- `system_server`가 죽으면 단말이 왜 재시작되는가?
- 부팅 시 `ZygoteInit` → `SystemServer` 전환은 어떻게 이루어지는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 모든 앱이 공유해야 하는 시스템 서비스를 어디에 두어야 하는가

안드로이드에서 앱 A가 `startActivity()`로 앱 B를 띄우려면 누군가 이 요청을 중재해야 한다. 앱 A는 앱 B를 신뢰할 수 없고, 직접 B의 프로세스를 시작할 권한도 없다. 화면(WMS), 패키지(PMS), 권한, 프로세스 생성 — 이 모든 것을 조율하는 "중앙 관리자"가 필요하다.

```
system_server가 없다면:

앱 A: "앱 B를 시작하고 싶다"
  → 누구한테 물어보나?
  → Zygote에게 직접? (그러면 앱 A가 임의 프로세스 생성 가능 → 보안 문제)
  → B에게 직접? (B가 죽어있으면 어떻게 깨우나?)
  → 화면 권한은 누가 부여하나?
  → 패키지 설치 여부는 누가 알고 있나?

→ "신뢰할 수 있는 중앙 조율자"가 반드시 필요하다
```

`system_server`는 이 중앙 조율자다. **UID 1000(system)으로 실행되는 단일 프로세스**가 100개 이상의 시스템 서비스를 모두 호스팅한다.

---

## 😱 잘못된 이해

### Before: 흔한 오해 1 — "AMS·WMS는 별도 프로세스다"

```
❌ 잘못된 이해:
  ActivityManagerService → 별도 프로세스
  WindowManagerService  → 별도 프로세스
  PackageManagerService → 별도 프로세스

✅ 실제:
  AMS, WMS, PMS, PowerManagerService, InputManagerService,
  ConnectivityService, AlarmManagerService, NotificationManagerService ...
  → 모두 system_server 단일 프로세스 안의 자바 객체(스레드)

adb shell ps -A | grep system_server
  → 딱 하나의 PID만 나옴
  → 안에 수백 개의 자바 스레드가 서비스를 처리
```

### Before: 흔한 오해 2 — "system_server가 죽어도 앱들은 살아있다"

```
❌ 잘못된 이해:
  system_server가 OOM으로 종료되어도
  이미 실행 중인 앱들은 계속 실행된다

✅ 실제:
  system_server가 종료 → init 프로세스가 감지 → 단말 재시작
  이유:
  - 모든 앱이 Binder로 system_server에 의존
  - AMS 없이 앱 생명주기 관리 불가
  - 앱들이 "연결 끊김" 상태가 되어 정상 동작 불가
  → "system_server = 안드로이드의 심장" — 멈추면 전체가 멈춤
```

---

## ✨ 올바른 이해와 패턴

### After: system_server의 구조

```
system_server 프로세스 (UID: 1000, system)
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  Bootstrap Services (첫 번째 그룹, 다른 서비스의 의존성)     │
│  ┌──────────────────┐ ┌─────────────────┐ ┌─────────────┐  │
│  │ActivityTaskMgr   │ │PowerManager     │ │Watchdog     │  │
│  │ActivityManager   │ │RecoverySystem   │ │PackageManager│ │
│  └──────────────────┘ └─────────────────┘ └─────────────┘  │
│                                                             │
│  Core Services (두 번째 그룹)                               │
│  ┌──────────────────┐ ┌─────────────────┐ ┌─────────────┐  │
│  │BatteryService    │ │UsageStatsService│ │WebViewUpdate│  │
│  └──────────────────┘ └─────────────────┘ └─────────────┘  │
│                                                             │
│  Other Services (세 번째 그룹, 100여 개)                    │
│  ┌──────────┐ ┌───────────┐ ┌──────────┐ ┌─────────────┐  │
│  │Window    │ │Input      │ │Alarm     │ │Connectivity │  │
│  │Manager   │ │Manager    │ │Manager   │ │Service      │  │
│  └──────────┘ └───────────┘ └──────────┘ └─────────────┘  │
│  ┌──────────┐ ┌───────────┐ ┌──────────┐ ┌─────────────┐  │
│  │Notif.    │ │Location   │ │Bluetooth │ │Camera       │  │
│  │Manager   │ │Manager    │ │Service   │ │Service      │  │
│  └──────────┘ └───────────┘ └──────────┘ └─────────────┘  │
│                       ... 100여 개                          │
└─────────────────────────────────────────────────────────────┘
```

### After: 각 핵심 서비스의 책임

```
ActivityManagerService (AMS):
  - 모든 앱 컴포넌트(Activity·Service·BroadcastReceiver·ContentProvider) 생명주기
  - 프로세스 생성/종료 결정 (Zygote에 fork 요청)
  - oom_adj 계산, LMK 조율
  - 태스크 스택 관리 (앱 전환, 백 스택)
  코드: frameworks/base/services/core/java/com/android/server/am/

ActivityTaskManagerService (ATMS, Android 10+):
  - Activity/Task 관리만 AMS에서 분리
  - 태스크 스택, 윈도우 포커스, 화면 전환 애니메이션
  코드: frameworks/base/services/core/java/com/android/server/wm/

WindowManagerService (WMS):
  - 윈도우 Z-order, 크기, 위치 관리
  - 터치 이벤트를 어느 윈도우에 전달할지 결정
  - SurfaceFlinger와 협력 (Surface 할당)
  코드: frameworks/base/services/core/java/com/android/server/wm/

PackageManagerService (PMS):
  - APK 파싱, 설치/제거
  - 인텐트 해석 (어떤 앱이 이 인텐트를 처리할 수 있나?)
  - 권한 정보 보관
  코드: frameworks/base/services/core/java/com/android/server/pm/

PowerManagerService:
  - 화면 켜기/끄기, Wake Lock 관리
  - Doze 모드 진입 결정
  코드: frameworks/base/services/core/java/com/android/server/power/

InputManagerService:
  - 터치·키 이벤트 수신 (네이티브 InputReader 스레드)
  - WMS와 협력해 이벤트를 올바른 윈도우/앱에 전달
  코드: frameworks/base/services/core/java/com/android/server/input/
```

---

## 🔬 내부 동작 원리 — 부팅 순서

### 1. ZygoteInit → SystemServer 전환

```java
// ZygoteInit.java (Zygote 프로세스 진입점)
// AOSP 경로: frameworks/base/core/java/com/android/internal/os/ZygoteInit.java

public static void main(String argv[]) {
    // ...
    ZygoteServer zygoteServer = new ZygoteServer();

    // system_server를 fork로 생성
    Runnable caller;
    if (startSystemServer) {
        Runnable r = forkSystemServer(abiList, zygoteSocketName, zygoteServer);
        if (r != null) {
            r.run();  // 자식(system_server) 프로세스에서만 실행
            return;
        }
    }
    // 부모(Zygote)는 계속 앱 fork 요청을 대기
    caller = zygoteServer.runSelectLoop(abiList);
}

private static Runnable forkSystemServer(...) {
    // Zygote.forkSystemServer로 새 프로세스 생성
    // UID = 1000(system), GID = 1000, 추가 GID 목록 포함
    int pid = Zygote.forkSystemServer(uid, gid, gids, ...);
    if (pid == 0) {
        // 자식 프로세스: SystemServer.main()으로 점프
        return handleSystemServerProcess(parsedArgs);
    }
    return null; // 부모 프로세스는 null 반환
}
```

### 2. SystemServer.main() — 서비스 등록 흐름

```java
// AOSP 경로: frameworks/base/services/java/com/android/server/SystemServer.java

public static void main(String[] args) {
    new SystemServer().run();
}

private void run() {
    // 1. 런타임 초기화
    System.loadLibrary("android_servers");
    nativeInit();

    // 2. Looper 준비 (system_server도 메인 루프가 있음)
    Looper.prepareMainLooper();

    // 3. 첫 번째 그룹: Bootstrap Services
    startBootstrapServices(t);

    // 4. 두 번째 그룹: Core Services
    startCoreServices(t);

    // 5. 세 번째 그룹: Other Services
    startOtherServices(t);

    // 6. 준비 완료 알림
    ActivityManagerService.self().systemReady(...);

    // 7. 메인 루프 진입 (종료하지 않음)
    Looper.loop();
    throw new RuntimeException("Main thread loop unexpectedly exited");
}

private void startBootstrapServices(TimingsTraceAndSlog t) {
    // Installer (dex2oat 등 실행)
    Installer installer = mSystemServiceManager.startService(Installer.class);

    // ActivityManagerService 시작 (모든 서비스 중 가장 중요)
    ActivityTaskManagerService atm = mSystemServiceManager.startService(
            ActivityTaskManagerService.Lifecycle.class).getService();
    mActivityManagerService = ActivityManagerService.Lifecycle.startService(
            mSystemServiceManager, atm);
    mActivityManagerService.setSystemServiceManager(mSystemServiceManager);

    // PowerManagerService
    mPowerManagerService = mSystemServiceManager.startService(PowerManagerService.class);

    // PackageManagerService
    mPackageManagerService = PackageManagerService.main(
            mSystemContext, installer, mFactoryTestMode != FactoryTest.FACTORY_TEST_OFF, mOnlyCore);

    // ServiceManager에 등록
    ServiceManager.addService(Context.ACTIVITY_SERVICE, mActivityManagerService, ...);
    ServiceManager.addService(Context.POWER_SERVICE, mPowerManagerService);
}
```

### 3. init의 감시 — system_server가 죽으면 재부팅

```
# /init.rc 또는 /system/etc/init/system-server.rc (기기마다 다름)
# init 프로세스가 system_server를 직접 감시

service system_server /system/bin/app_process64 \
    -Xzygote /system/bin --zygote --start-system-server
    class main
    user system
    group system
    onrestart restart zygote  ← system_server 재시작 시 Zygote도 재시작

# init이 system_server 종료를 감지하면:
# 1. zygote를 재시작
# 2. zygote 재시작 → 모든 앱 프로세스도 종료
# 3. 단말은 "안드로이드를 시작하는 중..." 화면으로 복귀
```

### 4. Watchdog — 내부 데드락 감지

```java
// AOSP 경로: frameworks/base/services/core/java/com/android/server/Watchdog.java
// system_server 내부에서 실행되는 별도 스레드

public class Watchdog extends Thread {
    // 30초마다 각 서비스의 "살아있음" 신호 확인
    // 30초 안에 응답 없으면 → system_server 프로세스 강제 종료 → init이 재시작
    // → ANR 직전에 system_server 자체가 먹통이 되는 경우를 잡기 위함
    static final long CHECK_INTERVAL = 30 * 1000; // 30초
}
```

---

## 💻 실험으로 확인하기

### 실험 1: system_server 내부 서비스 목록

```bash
# 등록된 모든 시스템 서비스 목록
adb shell service list

# 출력 예:
# 0  sensorservice: [android.sensor.ISensorServer]
# 1  gpu: [android.graphicsenv.IGpuService]
# ...
# activity: [android.app.IActivityManager]
# window: [android.view.IWindowManager]
# package: [android.content.pm.IPackageManager]
```

### 실험 2: system_server 메모리·스레드 확인

```bash
# system_server 메모리 사용량
adb shell dumpsys meminfo system_server

# system_server 스레드 목록 (수백 개)
PID=$(adb shell pidof system_server)
adb shell cat /proc/$PID/status | grep Threads
adb shell ps -T -p $PID | head -30

# 부팅 시간 측정
adb shell dumpsys activity | grep "SystemServer:"
```

### 실험 3: AMS 내부 상태 확인

```bash
# AMS가 관리하는 액티비티 스택
adb shell dumpsys activity activities | head -50

# AMS가 관리하는 프로세스 목록
adb shell dumpsys activity processes | head -50

# PMS 상태 (설치된 패키지)
adb shell dumpsys package com.example.app | head -30
```

---

## ⚡ 성능 임팩트

```
system_server 메모리 사용 (Android 14, Pixel 7 기준):
  총 PSS: ~300~500 MB
  이유: 100여 개 서비스 + 각 서비스의 캐시

부팅 시간에서 system_server 기여:
  Zygote 시작          : ~100~200ms
  Bootstrap Services   : ~500ms~1s
  Core + Other Services: ~1~2s
  systemReady()        : ~500ms
  첫 앱 시작 가능 상태  : 부팅 후 약 2~5초

system_server 응답성:
  AMS 주요 메서드는 system_server 스레드 풀에서 처리
  스레드 풀 크기: Binder 스레드 15개 + 별도 서비스 스레드
  각 앱의 Binder 호출은 이 스레드들이 처리
  → 많은 앱이 동시에 AMS 호출 시 큐잉 발생

Watchdog 타임아웃:
  30초 응답 없으면 시스템 자체 재시작
  → system_server 교착 상태를 더 오래 방치하는 것보다 재시작이 낫다는 선택
```

---

## 🤔 트레이드오프

```
단일 system_server 프로세스의 장점:
  ✅ 서비스 간 통신이 로컬 메서드 호출 (IPC 없음)
  ✅ 공유 상태 관리 용이 (AMS·WMS·PMS가 같은 프로세스)
  ✅ 메모리 효율 (캐시 공유)

단일 system_server 프로세스의 단점:
  ❌ 단일 장애점 — 하나의 서비스 버그가 전체 system_server를 죽일 수 있음
  ❌ 메모리 격리 없음 — 서비스 간 메모리 침범 가능
  ❌ 한 서비스의 CPU 폭주가 다른 서비스 지연 유발
  ❌ 재시작 단위가 너무 큼 — AMS만 재시작 불가, 전체 system_server만 재시작 가능

구글의 해결 방향:
  Android 8+: HAL을 별도 프로세스로 분리 (hwservicemanager)
  Android 10: ATMS를 AMS에서 분리 (같은 프로세스이지만 논리 분리)
  미래 방향: Mainline 모듈 — 일부 서비스를 updatable하게 분리
  → 완전한 마이크로서비스 대신 "점진적 분리" 전략
```

---

## 📌 핵심 정리

```
system_server = UID 1000(system)의 단일 프로세스
  안에 100개 이상의 자바 서비스를 호스팅
  각 서비스는 Binder로 앱들에게 기능 제공

부팅 순서
  init → Zygote → system_server fork
  SystemServer.run():
    startBootstrapServices() : AMS, PMS, PowerManager
    startCoreServices()      : Battery, WebViewUpdate
    startOtherServices()     : WMS, IMS, Alarm, Connectivity ...
    AMS.systemReady()        : 첫 앱 시작 허용

핵심 서비스와 책임
  AMS/ATMS : 컴포넌트·프로세스·태스크 생명주기
  WMS      : 윈도우 Z-order, 입력 디스패치
  PMS      : 패키지·인텐트·권한
  IMS      : 터치·키 이벤트 수신 및 라우팅

장애 격리 전략
  Watchdog: 30초 응답 없으면 system_server 종료 → init이 재시작
  init:     system_server 종료 감지 → Zygote 재시작 → 단말 재시작
  이유:     "죽은 채로 살아있는 것보다 재시작이 낫다"
```

---

## 🤔 생각해볼 문제

**Q1.** system_server가 단일 프로세스이므로 AMS와 WMS는 Binder 없이 직접 메서드를 호출할 수 있다. 그럼에도 불구하고 AMS와 WMS가 서로 통신할 때 왜 여전히 인터페이스(AIDL)를 통하는 경우가 있는가?

**Q2.** system_server 내부의 서비스(예: AlarmManagerService)가 무한 루프에 빠져서 CPU를 100% 점유한다면, Watchdog은 이를 어떻게 감지하고 무엇을 하는가? 만약 Watchdog이 없었다면 어떤 사용자 경험이 나타났을까?

**Q3.** 안드로이드 8(Oreo) 이후 HAL이 별도 프로세스(`hwservicemanager`)로 분리되었다. 이 변화가 system_server의 안정성과 보안에 어떤 영향을 주었는가?

> 💡 **해설**
>
> **Q1.** 두 가지 이유가 있다. 첫째, 인터페이스를 통한 통신은 "의존성 명시화"와 "테스트 용이성"을 위해서다. AMS가 WMS의 구체 클래스에 직접 의존하면 두 서비스가 강하게 결합되어, 하나를 변경할 때 다른 쪽에 영향을 준다. AIDL 인터페이스를 통하면 Mock으로 교체 가능하고, 미래에 WMS를 별도 프로세스로 분리하기도 쉽다. 둘째, 일부 콜백은 실제로 Binder를 통해 이루어진다. 예를 들어 AMS가 WMS에게 윈도우 추가를 요청하고 WMS가 완료를 AMS에게 알리는 비동기 구조에서는 Binder 기반 콜백이 더 자연스럽다.
>
> **Q2.** Watchdog은 system_server 내부에서 별도 스레드로 실행되며, 30초마다 각 서비스의 "핸들러 큐가 살아있는가"를 확인한다. 구체적으로 각 서비스의 Handler에 더미 메시지를 보내고 그 메시지가 처리되기를 기다린다. AlarmManagerService가 무한 루프로 CPU를 독점하면 그 서비스의 Handler 스레드도 응답하지 못하고, 30초 후 Watchdog이 시스템 상태를 덤프한 뒤 `Process.killProcess`로 system_server를 강제 종료한다. Watchdog이 없었다면 단말이 굳어진 채(부분 기능만 동작) 사용자가 강제 재시작을 해야 할 때까지 방치될 것이다.
>
> **Q3.** 이전에는 HAL 구현체(.so)가 system_server 프로세스 내부에 dlopen()으로 로드되어 실행됐다. OEM이 제공한 HAL 코드에 버그나 악의적 코드가 있으면 system_server 전체가 크래시하거나 권한을 남용할 수 있었다. Android 8+ Treble 아키텍처에서 HAL이 별도 프로세스로 분리되면서, HAL 크래시가 system_server를 죽이지 않고 해당 HAL 프로세스만 재시작된다. 보안 측면에서는 SELinux 정책으로 HAL 프로세스가 system_server 메모리에 접근하지 못하도록 격리할 수 있게 됐다. 또한 HAL 인터페이스(HIDL/AIDL)가 표준화되어 Google이 OS 업데이트를 HAL 변경 없이 배포할 수 있는 "Generic System Image"가 가능해졌다.

---

<div align="center">

**[⬅️ 이전: 앱과 시스템의 경계](./02-app-system-boundary.md)** | **[다음: 앱 프로세스와 샌드박스 ➡️](./04-app-process-sandbox.md)**

</div>
