# Zygote — 미리 부팅된 JVM 템플릿

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- Zygote는 정확히 무엇이고, 언제 어떻게 시작되는가?
- `preloaded-classes`는 왜 존재하며 부팅이 느려지는 이유와 어떤 관계인가?
- 새 앱 프로세스가 왜 JVM을 다시 부팅할 필요가 없는가?
- Zygote 소켓은 어떤 구조로 fork 요청을 받는가?
- 32비트 Zygote와 64비트 Zygote가 동시에 뜨는 이유는 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 앱 시작마다 JVM을 통째로 초기화하면 어떻게 되는가?

안드로이드 앱은 ART(Android Runtime) 위에서 실행된다. 이 런타임이 가동되려면 수천 개의 프레임워크 클래스를 로드하고, 리소스 테이블을 초기화하고, 시스템 폰트·drawables를 메모리에 올려야 한다. 이 과정은 고성능 기기에서도 수백 밀리초가 걸린다.

```
가상의 세계: 앱 시작마다 처음부터 초기화
  startActivity() 호출
    → 새 프로세스 생성
    → ART 런타임 초기화 (수십 ms)
    → 클래스 로더 초기화 (수백 ms)
    → 프레임워크 클래스 3,000여 개 로드 (수백 ms)
    → 리소스 파싱 (수십 ms)
    → Application.onCreate() 호출
    → Activity.onCreate() 호출

총 앱 콜드 스타트: 2~3초 or 그 이상
```

이것은 사용자 경험 측면에서 재앙이다. 안드로이드 팀이 내린 해법이 **"미리 만들어 놓고 복사해서 쓰자"** — 그것이 Zygote다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "앱 프로세스는 각자 독립적으로 JVM을 부팅한다"

많은 개발자가 앱이 시작될 때 각 앱이 완전히 독립적인 런타임을 새로 초기화한다고 생각한다.

```
❌ 잘못된 이해:
  AMS가 "새 앱 시작해" 명령
    → 커널이 새 프로세스 생성 (exec)
    → /system/bin/app_process 실행
    → ART 런타임 새로 초기화
    → 클래스 로딩 처음부터 시작

✅ 실제 과정:
  AMS가 Zygote에 "fork해줘" 요청
    → Zygote가 자신을 fork() (이미 초기화된 JVM 그대로 복사)
    → 자식 프로세스에서 앱별 설정만 변경
    → Application.onCreate() 호출
```

---

## ✨ 올바른 이해와 사용

Zygote는 **"미리 완전히 초기화된 JVM 인스턴스"** 를 상시 대기시켜, 새 앱 요청이 오면 `fork()`로 복사해 주는 템플릿 프로세스다.

```
init 프로세스 (PID 1)
  └── init.rc 파싱
       └── zygote 서비스 시작 → /system/bin/app_process 실행
            ├── ART 런타임 초기화
            ├── preloaded-classes 3,000여 개 로드
            ├── preloaded-drawables 로드
            ├── /dev/socket/zygote 소켓 바인딩
            └── ZygoteServer.runSelectLoop() 대기
                  ↑
       (이후 새 앱 요청마다 fork만 수행)
```

---

## 🔬 내부 동작 원리

### 1. init.rc에서 app_process로 Zygote 시작

`/init.rc` 또는 `/system/etc/init/zygote64_32.rc` 파일에 Zygote 서비스가 정의된다.

```rc
# /system/etc/init/zygote64_32.rc (Android 12+)
service zygote /system/bin/app_process64 -Xzygote /system/bin \
    --zygote --start-system-server --socket-name=zygote
    class main
    priority -20
    user root
    group root readproc reserved_disk
    socket zygote stream 660 root system
    socket usap_pool_primary stream 660 root system
    onrestart exec_background - system system -- /system/bin/vdc volume abort_fuse
    onrestart write /sys/power/state on
    onrestart restart audioserver
    onrestart restart cameraserver
    ...

service zygote_secondary /system/bin/app_process32 -Xzygote /system/bin \
    --zygote --socket-name=zygote_secondary
    class main
    priority -20
    user root
    group root readproc reserved_disk
    socket zygote_secondary stream 660 root system
    socket usap_pool_secondary stream 660 root system
    ...
```

`app_process`(또는 `app_process64`)는 `--zygote` 플래그를 보고 `ZygoteInit.main()`으로 진입한다.

```java
// frameworks/base/cmds/app_process/app_main.cpp (간략화)
// --zygote 플래그 존재 시:
runtime.start("com.android.internal.os.ZygoteInit", args, zygote);
// 일반 앱 실행 시에는 "com.android.internal.os.RuntimeInit"
```

### 2. ZygoteInit — 클래스와 리소스 사전 로드

`ZygoteInit.main()`이 수행하는 핵심 작업은 세 가지다: 소켓 생성, 사전 로드, system_server 포크.

```java
// frameworks/base/core/java/com/android/internal/os/ZygoteInit.java

public static void main(String[] argv) {
    ZygoteServer zygoteServer = null;

    // 소켓 이름 파싱 (zygote 또는 zygote_secondary)
    String socketName = "zygote";
    // ... argv 파싱 생략

    // 1) Zygote 소켓 생성
    zygoteServer = new ZygoteServer(isPrimaryZygote);

    // 2) 사전 로드 — 가장 시간이 오래 걸리는 단계
    preload(bootTimingsTraceLog);

    // 3) system_server 포크 (primary Zygote만)
    if (startSystemServer) {
        forkSystemServer(abiList, zygoteSocketName, zygoteServer);
    }

    // 4) 이후 앱 fork 요청을 계속 대기
    caller = zygoteServer.runSelectLoop(abiList);
    // caller가 null이 아니면 fork된 자식 프로세스
    if (caller != null) {
        caller.run();  // 자식 프로세스: 앱 메인 진입
    }
}

static void preload(BootTimingsTraceLog bootTimingsTraceLog) {
    // a. 클래스 사전 로드
    preloadClasses();

    // b. 리소스 사전 로드 (drawable, color state list)
    preloadResources();

    // c. OpenGL ES 라이브러리 초기화
    preloadOpenGL();

    // d. 공유 라이브러리 로드
    preloadSharedLibraries();

    // e. 텍스트 레이아웃 사전 초기화
    preloadTextResources();

    // f. WebView 팩토리 준비
    WebViewFactory.prepareWebViewInZygote();
}
```

### 3. preloaded-classes — 왜 부팅이 느린가

`preloadClasses()`는 `/system/etc/preloaded-classes` 파일에 나열된 클래스들을 `Class.forName()`으로 순차 로드한다.

```java
// frameworks/base/core/java/com/android/internal/os/ZygoteInit.java
private static void preloadClasses() {
    final VMRuntime runtime = VMRuntime.getRuntime();

    InputStream is;
    try {
        is = new FileInputStream(PRELOADED_CLASSES);
        // PRELOADED_CLASSES = "/system/etc/preloaded-classes"
    } catch (FileNotFoundException e) { ... }

    BufferedReader br = new BufferedReader(new InputStreamReader(is), 256);
    int count = 0;
    String line;
    while ((line = br.readLine()) != null) {
        line = line.trim();
        if (line.startsWith("#") || line.isEmpty()) continue;
        try {
            Class.forName(line, true, null);  // 클래스 로드 + 초기화
            count++;
        } catch (ClassNotFoundException e) { ... }
    }
    // 수천 개 클래스 로드 완료
}
```

`/system/etc/preloaded-classes`는 안드로이드 빌드 시 생성되며, 약 **3,500~4,000개**의 프레임워크 클래스가 나열된다.

```bash
# 실 기기에서 확인
adb shell wc -l /system/etc/preloaded-classes
# 출력 예: 3886 /system/etc/preloaded-classes

adb shell head -20 /system/etc/preloaded-classes
# android.app.Activity
# android.app.ActivityGroup
# android.app.ActivityManager
# android.app.ActivityManagerNative
# android.app.ActivityOptions
# android.app.ActivityThread
# android.app.Application
# android.app.Fragment
# android.content.Context
# android.content.Intent
# ...
```

이 목록에 포함된 클래스일수록 앱이 사용할 때 로딩 비용 없이 즉시 쓸 수 있다. 반대로 **부팅 시점**에는 이것들을 전부 로드해야 하므로 안드로이드 부팅이 느린 핵심 원인 중 하나가 된다.

### 4. Zygote 소켓 구조

Zygote는 유닉스 도메인 소켓으로 AMS(정확히는 `Process.start`를 통해 `ZygoteProcess`)로부터 fork 요청을 받는다.

```java
// frameworks/base/core/java/com/android/internal/os/ZygoteServer.java

Runnable runSelectLoop(String abiList) {
    while (true) {
        // select/poll로 여러 소켓 fd를 동시에 대기
        ZygoteConnection[] peers = ...;

        // 새 연결 또는 기존 연결에서 데이터 수신
        for (int i = pollFDs.length - 1; i >= 0; --i) {
            if (i == 0) {
                // 새 클라이언트 연결 수락
                ZygoteConnection newPeer = acceptCommandPeer(abiList);
                peers.add(newPeer);
            } else {
                // 기존 연결에서 fork 명령 처리
                final Runnable command = peers.get(i).processOneCommand(this);
                if (command != null) {
                    return command;  // 자식 프로세스가 실행할 Runnable 반환
                }
            }
        }
    }
}
```

```bash
# 실 기기에서 Zygote 소켓 확인
adb shell ls -la /dev/socket/zygote*
# srw-rw---- 1 root system   0 2024-01-01 00:00 /dev/socket/zygote
# srw-rw---- 1 root system   0 2024-01-01 00:00 /dev/socket/zygote_secondary
# srw-rw---- 1 root system   0 2024-01-01 00:00 /dev/socket/usap_pool_primary
# srw-rw---- 1 root system   0 2024-01-01 00:00 /dev/socket/usap_pool_secondary
```

### 5. 32비트 Zygote와 64비트 Zygote 두 개

현대 안드로이드 기기는 64비트 CPU를 쓰지만, 32비트 전용 네이티브 라이브러리를 포함한 앱도 실행해야 한다. 그래서 두 종류의 Zygote를 운영한다.

| 이름 | 바이너리 | 소켓 | 용도 |
|------|---------|------|------|
| `zygote` (또는 `zygote64`) | `/system/bin/app_process64` | `/dev/socket/zygote` | 64비트 앱 fork |
| `zygote_secondary` | `/system/bin/app_process32` | `/dev/socket/zygote_secondary` | 32비트 앱 fork |

```bash
# 실 기기에서 두 Zygote 확인
adb shell ps -A | grep zygote
# root       581     1 ...  zygote64
# root       582     1 ...  zygote
```

AMS는 앱의 ABI를 보고 어느 Zygote 소켓에 연결할지 결정한다.

```java
// frameworks/base/core/java/android/os/ZygoteProcess.java
private ZygoteState openZygoteSocketIfNeeded(String abi)
        throws ZygoteStartFailedEx {
    if (primaryZygoteState == null || primaryZygoteState.isClosed()) {
        primaryZygoteState = ZygoteState.connect(mZygoteSocketAddress, ...);
    }
    if (primaryZygoteState.matches(abi)) {
        return primaryZygoteState;
    }
    // primary가 맞지 않으면 secondary 연결
    if (secondaryZygoteState == null || secondaryZygoteState.isClosed()) {
        secondaryZygoteState = ZygoteState.connect(mZygoteSecondarySocketAddress, ...);
    }
    if (secondaryZygoteState.matches(abi)) {
        return secondaryZygoteState;
    }
    throw new ZygoteStartFailedEx("Unsupported zygote ABI: " + abi);
}
```

---

## 💻 실험으로 확인하기

```bash
# 1. Zygote 프로세스 트리 확인
adb shell ps -A --forest | grep -A 20 zygote64

# 2. Zygote가 로드한 클래스 수 확인 (preloaded-classes 줄 수)
adb shell cat /system/etc/preloaded-classes | grep -v '#' | grep -v '^$' | wc -l

# 3. Zygote 소켓 목록 확인
adb shell ls -la /dev/socket/

# 4. Zygote의 메모리 맵 확인 (공유 영역)
adb shell cat /proc/$(adb shell pidof zygote64)/maps | grep -E 'boot.art|framework.jar'

# 5. 부팅 타이밍 로그에서 Zygote preload 시간 확인
adb shell logcat -d | grep -i 'Zygote\|preload' | head -30

# 6. 앱 시작 후 자식 프로세스 확인 (PID가 Zygote의 자식인지)
ZYGOTE_PID=$(adb shell pidof zygote64)
adb shell cat /proc/$ZYGOTE_PID/status | grep PPid
# → 자식 앱 프로세스의 PPid가 Zygote의 PID와 일치
```

---

## ⚡ 성능 임팩트

```
Zygote 방식의 앱 시작 비용 절감:
  ┌─────────────────────────────────────────┐
  │ 작업                       시간 절감    │
  │ ART 런타임 초기화          ~150ms 절감  │
  │ 프레임워크 클래스 로딩     ~200ms 절감  │
  │ 리소스 파싱                ~50ms 절감   │
  │ 공유 메모리 (CoW 페이지)   물리 메모리  │
  │                            수십 MB 절감 │
  └─────────────────────────────────────────┘

실제 측정 (Pixel 기기 기준):
  fork() + specialize 비용:    ~50~100ms
  Cold start without Zygote:  ~800ms~2000ms (추정)
  Cold start with Zygote:     ~200~400ms
  → Zygote로 약 4~5배 단축

공유 메모리 효과:
  Zygote가 로드한 클래스들의 코드 페이지는
  모든 앱이 CoW(Copy-on-Write)로 공유.
  수십 개 앱이 동시 실행 시에도
  프레임워크 클래스 코드 영역은 물리 메모리 하나로 공유됨.
```

---

## 🤔 트레이드오프

```
Zygote 방식의 장점:
  ✅ 앱 시작 시간 수백 ms 단축
  ✅ 프레임워크 코드 페이지 공유 → 물리 메모리 절감
  ✅ 모든 앱이 동일한 초기화 상태에서 시작 → 일관성

Zygote 방식의 단점:
  ❌ 부팅 시 Zygote 초기화에 수백 ms 소요
     (preloaded-classes 로딩 시간이 부팅 시간에 추가됨)
  ❌ preloaded-classes에 없는 클래스는 앱 시작 시 여전히 로딩 필요
  ❌ Zygote가 죽으면 system_server도 재시작됨 (기기 전체 재시작)
  ❌ fork() 특성상 멀티스레드 환경에서 주의 필요
     (Zygote는 단일 스레드로 동작 — GC 스레드도 fork 전에 멈춤)

설계 선택:
  부팅이 한 번 느린 대신, 앱 실행이 수백 번 빨라진다.
  안드로이드의 사용 패턴(부팅은 드물고, 앱 실행은 잦다)에 최적화된 설계.
```

---

## 📌 핵심 정리

```
Zygote = 미리 완전히 초기화된 JVM 템플릿 프로세스

시작 경로:
  init → init.rc → app_process --zygote → ZygoteInit.main()
    → preload() (클래스 ~3,500개 + 리소스 + GL)
    → ZygoteServer.runSelectLoop() 대기

소켓 구조:
  /dev/socket/zygote          ← 64비트 앱 요청
  /dev/socket/zygote_secondary ← 32비트 앱 요청
  /dev/socket/usap_pool_*     ← USAP 풀 (Android 10+)

핵심 효과:
  fork()로 복사 → 클래스 로딩 생략
  CoW 공유 → 물리 메모리 절감
  preloaded-classes가 많을수록 앱이 빨리 뜨지만 부팅은 느려짐
```

---

## 🤔 생각해볼 문제

**Q1.** Zygote가 `preload()`를 수행하는 동안 GC가 발생하면 어떤 문제가 생길 수 있을까? Zygote는 이를 어떻게 처리하는가?

> 💡 **해설**
> Zygote의 preload 단계에서 수천 개의 클래스와 리소스가 힙에 적재된다. 이 시점에 GC가 발생하면 힙 레이아웃이 바뀌어 이후 fork된 자식 프로세스가 사용해야 할 공유 메모리 페이지가 더티(dirty) 상태가 될 수 있다. 페이지가 더티 상태면 CoW가 작동해 물리 메모리가 별도로 할당되는데, 이는 공유 메모리 이점을 크게 줄인다. 이를 방지하기 위해 Zygote는 `preload()` 완료 후 명시적으로 `System.gc()`를 호출해 힙을 정리하고, 이후 ART의 `ZygotePreloading` 플래그로 preloaded 객체들이 GC 이동 대상에서 제외되도록 처리한다. 또한 Zygote 자체는 단일 스레드로만 동작해 GC 경합을 최소화한다.

**Q2.** `preloaded-classes` 목록에 존재하지 않는 서드파티 라이브러리 클래스는 어떤 시점에 로드되는가? 앱 시작 성능에 어떤 영향을 주는가?

> 💡 **해설**
> `preloaded-classes`는 AOSP 빌드 시 포함되는 시스템 프레임워크 클래스만 담고 있다. 서드파티 라이브러리(Retrofit, OkHttp, Room, Coroutines 등)는 앱 자신의 APK 내 classes.dex에 있으므로, fork 이후 앱 프로세스가 초기화되는 시점에 별도로 로드된다. 이 로딩은 `Application.onCreate()` 내부 코드나 라이브러리 초기화 블록에서 이뤄지며, 앱의 콜드 스타트 시간에 직접 영향을 준다. 대형 라이브러리를 많이 쓰는 앱에서 콜드 스타트가 느린 이유가 바로 여기에 있다. 이를 줄이기 위해 지연 초기화(lazy init), App Startup 라이브러리 활용, Baseline Profile 생성 등의 기법을 사용한다.

**Q3.** 만약 Zygote가 단일 프로세스가 아니라 여러 인스턴스로 클러스터링된 구조였다면, 안드로이드 메모리 관리에서 어떤 문제가 생겼을까?

> 💡 **해설**
> Zygote가 여러 인스턴스라면 각 인스턴스가 독립적으로 `preload()`를 수행하므로 같은 프레임워크 클래스가 여러 Zygote 인스턴스에서 각각 물리 메모리를 점유한다. 현재 구조에서는 단일 Zygote가 로드한 페이지를 모든 자식 앱이 CoW로 공유하기 때문에 수십 개의 앱이 동시에 실행돼도 프레임워크 클래스의 코드 페이지는 물리 메모리 하나로 공유된다. 멀티 Zygote 클러스터 구조에서는 이 공유 이점이 깨지며, 메모리 사용량이 Zygote 인스턴스 수에 비례해 증가한다. 안드로이드가 64비트와 32비트를 위해 딱 두 개의 Zygote만 운용하는 이유도 이 공유 메모리 이점을 최대한 보존하기 위해서다.

---

<div align="center">

**[다음: 프로세스 생성 ➡️](./02-fork-and-specialize.md)**

</div>
