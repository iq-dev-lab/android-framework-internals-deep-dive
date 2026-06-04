# ServiceManager — Binder 디렉토리

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `servicemanager` 데몬은 왜 가장 먼저 떠야 하며, `init.rc`에서 어떻게 관리되는가?
- `addService` / `getService` / `checkService` 는 정확히 무슨 일을 하는가?
- Binder 핸들 0번이 ServiceManager 자기 자신인 이유는 무엇인가?
- 자바 코드에서 `ServiceManager.getService("activity")`를 호출하면 어떤 경로를 타는가?

---

## 🔍 왜 이게 존재하는가

안드로이드에서 시스템 서비스(AMS·WMS·PMS 등)는 `system_server` 프로세스 안에 살아있다. 앱이 이 서비스에 접근하려면 Binder 객체 참조가 필요한데, 문제는 앱 프로세스가 서비스 Binder 객체를 처음에 전혀 모른다는 점이다.

운영체제 세계에서 흔히 쓰는 해법은 **이름 서버(name server)** 다. 서비스가 이름을 등록해 두면, 클라이언트는 이름으로 조회해서 참조를 받아 간다. 안드로이드의 이름 서버가 바로 `servicemanager`다.

```
핵심 역할:
  서비스 등록  → addService("activity", IBinder)
  서비스 조회  → getService("activity") → IBinder
  서비스 확인  → checkService("activity") → IBinder? (없으면 null)
```

이 디렉토리가 없으면 앱은 AMS를 찾지 못하고, AMS는 WMS를 찾지 못한다. 시스템 전체가 Binder 객체를 교환하지 못해 부팅조차 완료되지 않는다. 그래서 `servicemanager`는 `init`이 가장 먼저 띄우는 데몬 중 하나다.

---

## 😱 흔한 오해

### Before: "ServiceManager는 그냥 HashMap이다"

```
❌ 잘못된 이해:
   ServiceManager = 이름 → IBinder 매핑 테이블
   서비스를 등록하면 그냥 맵에 저장, 조회하면 그냥 꺼내온다
   → 단순 딕셔너리 서비스
```

실제로는 Binder 드라이버가 개입하는 훨씬 복잡한 구조다. ServiceManager 자체가 Binder 드라이버에 특수하게 등록된 **핸들 0번** 오브젝트이며, 모든 통신은 Binder 트랜잭션을 거친다. 단순 HashMap이었다면 UID 검증도, 접근 제어도 없는 허술한 구조가 됐을 것이다.

### Before: "getService는 동기 반환이니까 항상 빠르다"

```
❌ 잘못된 이해:
   getService("activity") → 즉시 IBinder 반환
   → 캐시처럼 동작하므로 걱정 없다
```

`getService`는 내부적으로 Binder 트랜잭션이다. 서비스가 아직 등록되지 않았으면 `null`을 반환한다. `system_server` 부팅 초기에 빨리 조회하면 null을 받는 이유가 여기에 있다. 재시도 로직(`ServiceManager.waitForService` 또는 `waitForDeclaredService`)이 필요한 이유다.

---

## ✨ 올바른 이해

### ServiceManager의 실제 위치

```
부팅 순서:
  1. init (PID 1) 시작
  2. init이 servicemanager를 fork → 가장 이른 단계
  3. servicemanager가 /dev/binder를 열고 BINDER_SET_CONTEXT_MGR 호출
     → 커널 드라이버가 이 프로세스를 "컨텍스트 매니저"로 등록
     → 핸들 0번 = 이 프로세스의 Binder
  4. system_server 시작 → 서비스들이 addService로 등록
  5. 앱 프로세스 → getService로 조회
```

### init.rc 설정

```
// /system/etc/init/servicemanager.rc (AOSP)

service servicemanager /system/bin/servicemanager
    class core animation
    user system
    group system readproc
    critical
    onrestart restart apexd
    onrestart restart audioserver
    onrestart restart gatekeeperd
    onrestart restart keystore2
    onrestart restart keystore
    onrestart restart neuralnetworks
    onrestart restart nvram
    onrestart restart surfaceflinger
    onrestart restart system_server
    onrestart restart zygote
    onrestart restart zygote_secondary
    writepid /dev/cpuset/system-background/tasks
    shutdown critical
```

`class core`로 지정돼 가장 이른 부팅 클래스에 속한다. `critical`은 이 서비스가 4분 안에 4번 이상 재시작되면 단말이 리커버리 모드로 전환된다는 뜻이다. `onrestart restart system_server`가 있어서 servicemanager가 죽으면 system_server도 재시작된다.

---

## 🔬 내부 동작 원리

### 핸들 0번의 특수성

Binder 드라이버는 프로세스 간 Binder 참조를 **핸들(handle)** 번호로 관리한다. 일반적인 서비스는 드라이버가 동적으로 핸들을 부여하지만, 핸들 0번은 예약된 자리다.

```c
// kernel/drivers/android/binder.c (단순화)
// 클라이언트가 핸들 0으로 트랜잭션을 보내면
// 드라이버는 BINDER_SET_CONTEXT_MGR을 호출한 프로세스로 라우팅

// servicemanager 시작 시:
int fd = open("/dev/binder", O_RDWR);
ioctl(fd, BINDER_SET_CONTEXT_MGR, 0);
// → 이 fd를 가진 프로세스가 컨텍스트 매니저
// → 이후 모든 프로세스의 핸들 0 트랜잭션은 여기로 온다
```

클라이언트는 ServiceManager를 찾기 위해 따로 조회할 필요가 없다. 핸들 0번으로 Binder 트랜잭션을 보내면 무조건 servicemanager에게 간다. 이것이 닭과 달걀 문제를 해결하는 방식이다.

### addService 흐름

```
// frameworks/native/cmds/servicemanager/ServiceManager.cpp

// system_server가 AMS 등록 시:
// 1. Java: ServiceManager.addService("activity", ams)
// 2. → android.os.ServiceManagerProxy.addService()
// 3. → Parcel 직렬화 후 핸들 0으로 Binder 트랜잭션
// 4. → 커널 드라이버 → servicemanager 프로세스
// 5. → ServiceManager::addService() 호출
// 6. → 내부 맵에 {"activity" → Binder 참조} 저장
// 7. → UID 검증 (addService는 시스템 권한 필요)
```

`addService`는 아무나 호출할 수 없다. 내부적으로 호출자의 UID를 검사하며, 허용된 서비스 이름만 등록할 수 있도록 접근 제어 목록(allowlist)이 있다. 앱은 자신의 서비스를 Binder 디렉토리에 등록할 수 없다.

### getService 흐름

```
// frameworks/base/core/java/android/os/ServiceManager.java

public static IBinder getService(String name) {
    // 1. 로컬 캐시 확인 (sCache)
    IBinder service = sCache.get(name);
    if (service != null) return service;

    // 2. IServiceManager 프록시를 통해 조회
    // → 핸들 0으로 GET_SERVICE 트랜잭션
    // → servicemanager가 Binder 참조 반환
    // → 반환된 IBinder를 캐시에 저장
    return rawGetService(name);
}
```

```
자바 호출 체인:

ServiceManager.getService("activity")
  └── IServiceManager (Proxy, 핸들 0)
        └── Binder 트랜잭션 (GET_SERVICE)
              └── 커널 /dev/binder
                    └── servicemanager 데몬
                          └── 내부 맵에서 "activity" 조회
                                └── IBinder 참조 반환
                                      └── Binder 드라이버가 클라이언트 측 프록시 생성
                                            └── Java IBinder 반환
```

### checkService vs getService

```
getService("activity")
  → 서비스가 없으면 블록될 수 있음 (구버전 동작)
  → 현재는 없으면 null 반환

checkService("activity")
  → 항상 즉시 반환 (null이면 null)
  → 블록 없음

waitForService("activity")
  → 서비스가 등록될 때까지 대기 (Android 11+)
  → 부팅 시 서비스가 늦게 뜨는 경우 사용
```

### 자바 측 전체 흐름

```
앱 또는 system_server에서:

IBinder b = ServiceManager.getService("activity");
IActivityManager ams = IActivityManager.Stub.asInterface(b);
ams.startActivity(...);

구체적 경로:
  1. ServiceManager.getService("activity")
     → android.os.ServiceManagerProxy (IServiceManager 구현)
     → BinderProxy (핸들 0을 감싸는 Java 객체)
     → Binder 드라이버 → servicemanager

  2. servicemanager가 "activity" 엔트리 찾아 Binder 참조 반환
     → 드라이버가 받는 쪽 프로세스용 핸들 번호 생성
     → Java BinderProxy 객체로 래핑

  3. IActivityManager.Stub.asInterface(b)
     → IBinder가 로컬이면 캐스팅
     → 원격이면 IActivityManager.Stub.Proxy(b) 생성

  4. ams.startActivity(...)
     → Stub.Proxy.startActivity() → Parcel 직렬화
     → transact() → Binder 드라이버 → system_server의 AMS
```

---

## 💻 실험으로 확인하기

```bash
# 등록된 서비스 목록 확인
adb shell service list
# activity: [android.app.IActivityManager]
# window: [android.view.IWindowManager]
# package: [android.content.pm.IPackageManager]
# ... 수백 개

# 특정 서비스 확인
adb shell service check activity
# Service activity: found

# servicemanager 프로세스 확인
adb shell ps -A | grep servicemanager
# system    servicemanager  ...  /system/bin/servicemanager

# Binder 통계에서 servicemanager 트랜잭션 확인
adb shell cat /sys/kernel/debug/binder/stats | grep -A5 servicemanager

# 서비스 등록 타이밍 (부팅 로그에서)
adb logcat -b system | grep "addService"
```

```
// AOSP 소스 읽기:
// frameworks/native/cmds/servicemanager/ServiceManager.cpp  ← 데몬 구현
// frameworks/base/core/java/android/os/ServiceManager.java  ← Java API
// frameworks/base/core/java/android/os/IServiceManager.aidl ← AIDL 인터페이스
// frameworks/native/libs/binder/IServiceManager.cpp         ← 네이티브 구현
```

---

## ⚡ 성능 임팩트

```
getService 비용:
  - 첫 호출: Binder 트랜잭션 1회 (~수십 μs)
  - 캐시 히트: HashMap lookup (~나노초)
  → 매번 getService를 호출해도 캐시가 있어 사실상 무료

addService 비용:
  - 부팅 시 한 번만 호출
  - 수백 개 서비스가 등록되는 데 수 ms 수준

ServiceManager 자체 오버헤드:
  - 단일 스레드 루프 (Binder 스레드 풀 X)
  - 조회 빈도는 높지 않고 캐시가 흡수
  - 병목이 되는 경우 없음
```

---

## 🤔 트레이드오프

```
중앙화된 이름 서버 방식:
  ✅ 시스템 서비스 조회가 통일된 API로 단순화
  ✅ UID 기반 접근 제어가 한 곳에 집중
  ✅ 서비스 목록을 dumpsys/service list로 쉽게 확인
  ❌ servicemanager가 SPOF (single point of failure)
     → 죽으면 system_server도 재시작해야 함
  ❌ 등록/조회가 모두 직렬화 (단일 스레드 처리)
     → 부팅 초기 대량 addService가 순차 처리

핸들 0 고정 방식:
  ✅ ServiceManager를 찾기 위해 또 다른 이름 서버가 필요 없음
  ✅ 커널 레벨에서 보장 — 누구도 핸들 0을 가로챌 수 없음
  ❌ 유연성 없음 — 컨텍스트 매니저는 시스템당 하나뿐
```

---

## 📌 핵심 정리

```
ServiceManager = Binder 디렉토리 (이름 → IBinder 매핑)

핵심 메커니즘:
  - servicemanager 데몬이 BINDER_SET_CONTEXT_MGR으로 핸들 0 확보
  - 모든 프로세스는 핸들 0으로 ServiceManager에 접근
  - addService: 이름 + IBinder 참조를 등록 (시스템 전용)
  - getService: 이름으로 IBinder 참조를 조회 (캐시 있음)
  - checkService: 블록 없이 즉시 반환

부팅 타이밍:
  init → servicemanager → (나중에) system_server → addService들
  → 앱 프로세스 → getService로 서비스 참조 획득

Java 호출 경로:
  ServiceManager.getService(name)
    → IServiceManager.Proxy (핸들 0)
      → Binder 트랜잭션
        → servicemanager 데몬
          → IBinder 참조 반환
```

---

## 🤔 생각해볼 문제

**Q1.** 앱이 자신의 Binder 서비스를 ServiceManager에 등록할 수 없다면, 앱 간 Binder 통신은 어떻게 이루어지는가? ContentProvider나 AIDL 서비스를 다른 앱이 사용하는 경로는?

**Q2.** servicemanager가 재시작되면 이미 캐시된 IBinder 참조는 여전히 유효한가? 시스템 서비스가 재시작된 후 앱이 DeadObjectException을 받는 이유는?

**Q3.** `waitForService`가 Android 11에서 도입된 이유는 무엇인가? 이전 버전에서는 서비스가 늦게 뜨는 경우를 어떻게 처리했는가?

> 💡 **해설**
>
> **Q1.** 앱 간 Binder 통신은 ServiceManager를 직접 사용하지 않는다. 대신 AMS(ActivityManagerService)가 중개한다. ContentProvider의 경우 `AMS.getContentProvider()`를 통해 provider의 IBinder를 얻는다. AIDL 서비스는 `bindService()`를 통해 AMS가 연결을 중개하고, `onBind()`에서 반환한 IBinder를 AMS가 클라이언트에 전달한다. ServiceManager는 시스템 서비스 전용이고, 앱 레벨 서비스는 AMS가 이름 서버 역할을 대신한다.
>
> **Q2.** servicemanager가 재시작되면 기존에 캐시된 IBinder 참조는 여전히 시스템 서비스를 가리키고 있으므로 바로 무효화되지 않는다. 그러나 servicemanager 재시작 시 `onrestart restart system_server`도 실행되므로 system_server가 재시작되고, 이때 기존 서비스들의 Binder가 죽어 `DeadObjectException`이 발생한다. 앱은 이 예외를 받으면 서비스 참조를 다시 조회해야 한다. `IBinder.linkToDeath()`로 death notification을 등록해 두면 사전에 대응할 수 있다.
>
> **Q3.** Android 11 이전에는 서비스가 아직 등록되지 않았을 때 짧은 sleep + 재시도 루프를 직접 구현해야 했다. 이는 CPU를 낭비하고 타이밍이 불안정했다. `waitForService`는 커널의 Binder notification 메커니즘을 사용해서 서비스가 등록되는 순간 즉시 깨어나는 방식으로, busy-waiting 없이 효율적으로 대기한다. 특히 `init.rc`의 서비스 정의에 `interface` 속성을 추가하면 선언적으로 서비스 가용성을 추적할 수 있게 됐다.

---

<div align="center">

**[다음: ActivityManagerService(AMS) ➡️](./02-ams.md)**

</div>
