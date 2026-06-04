<div align="center">

# 🤖 Android Framework Internals Deep Dive

**"앱 코드가 어떻게 시스템과 대화하며 화면 위 한 픽셀까지 도달하는가"**

<br/>

> *"생명주기 콜백을 구현하는 것과, 시스템이 Binder로 앱과 통신하며 그 콜백을 호출하는 흐름을 아는 것은 다르다"*

Binder IPC부터 ActivityManagerService, Looper·Handler·MessageQueue, 액티비티 생명주기의 실제 호출 경로까지
**누가 호출하나** 라는 질문으로 안드로이드 프레임워크의 내부를 끝까지 파헤칩니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-dev--book--lab-181717?style=flat-square&logo=github)](https://github.com/dev-book-lab)
[![Android](https://img.shields.io/badge/Android-14%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)
[![AOSP](https://img.shields.io/badge/AOSP-cs.android.com-A4C639?style=flat-square&logo=android&logoColor=white)](https://cs.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Perfetto](https://img.shields.io/badge/Perfetto-Tracing-6E40C9?style=flat-square&logo=googlechrome&logoColor=white)](https://ui.perfetto.dev)
[![Docs](https://img.shields.io/badge/Docs-40개-blue?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

안드로이드 자료는 넘쳐납니다. 하지만 대부분은 **"콜백을 구현하는 법"** 에서 멈춥니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "`onCreate`에서 뷰를 설정하세요" | `onCreate`를 누가 호출하는지 — Intent → AMS → Binder → ActivityThread → 메시지 큐 → 콜백 디스패치, 전체 경로를 시퀀스로 |
| "`startActivity()`는 새 액티비티를 띄웁니다" | 호출이 Binder 프록시 → `system_server`의 AMS → Zygote fork → 새 프로세스 → `bindApplication` → `scheduleLaunchActivity`로 돌아오는 IPC 왕복 |
| "Binder는 IPC 메커니즘입니다" | 드라이버(`/dev/binder`)·Parcel·스레드 풀·트랜잭션 토큰, 왜 소켓·파이프로는 안 됐는지, ~1MB 제한이 어디서 오는지 |
| "메인 스레드에서 무거운 작업 금지" | `Looper.loop()`이 `epoll_wait`로 도는 구조, `MessageQueue`의 지연·동기 배리어, 한 메시지가 5초 넘으면 ANR이 정확히 *어떻게* 트리거되는지 |
| "Context는 앱의 환경입니다" | Application/Activity Context의 실체, `static`이 Activity Context를 잡으면 GC가 못 끊는 참조 체인, leak을 LeakCanary로 재현 |
| 추상 설명 | 실행 가능한 `adb`/`dumpsys`/Perfetto 명령 + AOSP 소스 직접 추적 + 트레이스 캡처 분석 |

> **선행 학습 권장**: [Linux for Backend Deep Dive](https://github.com/dev-book-lab/linux-for-backend-deep-dive) — 프로세스·IPC·스케줄링이 Binder의 토대입니다. [Android Runtime Deep Dive](https://github.com/dev-book-lab/android-runtime-deep-dive) — ART 위에서 프레임워크가 동작합니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Framework](https://img.shields.io/badge/🔹_Ch1-프레임워크_구조-3DDC84?style=for-the-badge&logo=android&logoColor=white)](./framework-architecture/01-layered-architecture.md)
[![Binder](https://img.shields.io/badge/🔹_Ch2-Binder_IPC-FF6B35?style=for-the-badge)](./binder-ipc/01-why-binder.md)
[![AMS](https://img.shields.io/badge/🔹_Ch3-System_Service_와_AMS-0052CC?style=for-the-badge)](./system-services-and-ams/01-service-manager.md)
[![Looper](https://img.shields.io/badge/🔹_Ch4-Looper_Handler_MessageQueue-764ABC?style=for-the-badge)](./looper-handler-messagequeue/01-main-thread-loop.md)
[![Lifecycle](https://img.shields.io/badge/🔹_Ch5-생명주기_실제_흐름-F7B500?style=for-the-badge)](./lifecycle-real-flow/01-activity-launch-path.md)
[![Zygote](https://img.shields.io/badge/🔹_Ch6-Zygote_와_프로세스-A4C639?style=for-the-badge)](./zygote-and-process/01-zygote.md)
[![Tracing](https://img.shields.io/badge/🔹_Ch7-측정과_디버깅-DC143C?style=for-the-badge)](./measurement-and-debugging/01-dumpsys.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🔹 Chapter 1: 안드로이드 프레임워크 구조

> **핵심 질문:** 앱이 화면을 띄우려면 어떤 계층들을 거쳐야 하며, 각 계층은 누구의 코드인가?

<details>
<summary><b>계층 구조, 앱과 시스템의 경계, system_server, UID 샌드박스까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 계층 구조](./framework-architecture/01-layered-architecture.md) | 앱 → 자바 프레임워크 → 네이티브(`libbinder`·`libgui`) → HAL → 리눅스 커널, 각 계층이 누구의 코드이고 무엇을 책임지는지 |
| [02. 앱과 시스템의 경계](./framework-architecture/02-app-system-boundary.md) | 앱은 별도 프로세스(UID 격리)에서 실행, 시스템 서비스와는 반드시 IPC로만 대화하는 구조, 직접 호출처럼 보이는 API가 실제로는 프록시인 이유 |
| [03. system_server 프로세스](./framework-architecture/03-system-server.md) | AMS·WMS·PMS·PowerManager 등 핵심 서비스의 거처, `SystemServer.main`이 부팅 시 서비스를 등록하는 흐름, 죽으면 단말이 재시작되는 이유 |
| [04. 앱 프로세스와 샌드박스](./framework-architecture/04-app-process-sandbox.md) | 앱마다 부여되는 UID, SELinux 정책, 파일 시스템 격리, 앱이 *가질 수 없는* 것(다른 앱 메모리·시스템 콜)과 *가질 수 있는* 것 |
| [05. 전체 그림 — 탭 한 번의 여정](./framework-architecture/05-tap-to-callback.md) | 사용자가 아이콘을 탭한 순간부터 `onCreate`가 불릴 때까지 거치는 시스템 서버·Binder·Zygote·메시지 큐의 전체 경로 미리보기 |

</details>

<br/>

### 🔹 Chapter 2: Binder IPC

> **핵심 질문:** 왜 안드로이드는 소켓·파이프가 아닌 Binder를 만들었고, 그것은 정확히 어떻게 작동하는가?

<details>
<summary><b>Binder의 동기, 아키텍처, AIDL, 트랜잭션, 토큰, 함정까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Binder가 푸는 문제](./binder-ipc/01-why-binder.md) | 프로세스 격리 + 효율적 통신이라는 모순된 요구, 소켓·파이프·공유 메모리의 한계, "메서드 호출처럼 보이는 IPC"가 필요했던 이유 |
| [02. Binder 아키텍처](./binder-ipc/02-binder-architecture.md) | `/dev/binder` 커널 드라이버, 클라이언트–프록시–스텁–서비스 모델, `IBinder` 인터페이스가 모든 것의 기반인 구조 |
| [03. AIDL — 인터페이스 정의와 코드 생성](./binder-ipc/03-aidl.md) | `.aidl` 파일에서 자동 생성되는 Stub/Proxy, `transact`/`onTransact`의 역할 분담, 마샬링·언마샬링 코드를 직접 읽어보기 |
| [04. Binder 트랜잭션](./binder-ipc/04-binder-transaction.md) | `Parcel`로 인자 직렬화, 커널이 페이지 단위로 복사하는 방식, 서비스 측 스레드 풀(기본 16개), 동기/비동기(`FLAG_ONEWAY`) 호출 |
| [05. Binder 토큰과 권한](./binder-ipc/05-binder-token-and-permission.md) | Binder 객체 자체가 신원 역할을 하는 capability 모델, `checkCallingPermission`·`Binder.clearCallingIdentity`의 의미, 보안 경계 설정 |
| [06. 한계와 함정](./binder-ipc/06-limits-and-pitfalls.md) | `TransactionTooLargeException`(~1MB 제한)이 어디서 오는지, `oneway` 큐 한계, 데드락 시나리오(서로의 Binder 호출 대기) |

</details>

<br/>

### 🔹 Chapter 3: 시스템 서비스와 AMS

> **핵심 질문:** AMS는 어떻게 모든 앱의 컴포넌트·프로세스·태스크를 한 곳에서 관리하는가?

<details>
<summary><b>ServiceManager, AMS, 컴포넌트 시작, PMS·WMS, oom_adj, 권한까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. ServiceManager](./system-services-and-ams/01-service-manager.md) | Binder 디렉토리 역할, `servicemanager` 데몬이 PID 0번처럼 일찍 뜨는 이유, `addService`·`getService`의 흐름과 `IBinder` 토큰 교환 |
| [02. ActivityManagerService(AMS)](./system-services-and-ams/02-ams.md) | 컴포넌트·프로세스·태스크 관리의 중심, `ActivityRecord`·`ProcessRecord`·`TaskRecord` 자료구조, 거의 모든 상태 변화의 종착점 |
| [03. 컴포넌트 시작 흐름](./system-services-and-ams/03-component-start-flow.md) | `Activity#startActivity`에서 시작해 `Instrumentation` → `ActivityTaskManager` → AMS → 대상 프로세스의 `ApplicationThread`로 돌아오는 왕복 |
| [04. PackageManager와 WindowManager](./system-services-and-ams/04-pms-and-wms.md) | PMS의 매니페스트 파싱·인텐트 해석, WMS의 윈도우 토큰·z-order·입력 디스패치, AMS와 협조하는 지점 |
| [05. 프로세스 우선순위 — oom_adj](./system-services-and-ams/05-oom-adj.md) | foreground/visible/service/cached 등급, `oom_adj` 값과 LMK(Low Memory Killer)의 결정, 백그라운드 프로세스가 *언제* 죽는지 |
| [06. 권한 시스템](./system-services-and-ams/06-permission-system.md) | install-time vs runtime 권한, `checkPermission` 호출이 AMS·PMS를 거쳐 검증되는 경로, 권한 그룹과 그룹 동의의 함정 |

</details>

<br/>

### 🔹 Chapter 4: Looper / Handler / MessageQueue

> **핵심 질문:** 메인 스레드는 어떻게 무한히 돌면서 콜백을 처리하며, 5초가 넘으면 무슨 일이 벌어지는가?

<details>
<summary><b>메인 루프, MessageQueue, Handler, epoll, HandlerThread, ANR까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 메인 스레드 루프](./looper-handler-messagequeue/01-main-thread-loop.md) | `ActivityThread.main` → `Looper.prepareMainLooper` → `Looper.loop`, 앱이 종료되지 않고 도는 이유, 콜스택 최하단에 있는 `loop()` 직접 확인 |
| [02. MessageQueue](./looper-handler-messagequeue/02-message-queue.md) | 정렬된 단방향 연결 리스트, 지연 메시지(`when`)·우선순위, **동기 배리어**(sync barrier)가 어떻게 일반 메시지를 차단하고 비동기 메시지만 통과시키는지 |
| [03. Handler](./looper-handler-messagequeue/03-handler.md) | 송신(`post`/`sendMessage`)과 수신(`handleMessage`)의 양면, Looper 바인딩, 스레드 간 통신 패턴, 이벤트 핸들러가 누수되는 흔한 실수 |
| [04. 메시지 처리와 epoll](./looper-handler-messagequeue/04-epoll-wait.md) | 네이티브 `MessageQueue#nativePollOnce`가 `epoll_wait`로 잠드는 구조, 입력·센서·VSync 같은 외부 fd가 메시지 큐를 깨우는 방식 |
| [05. 비동기 패턴 — HandlerThread와 마샬링](./looper-handler-messagequeue/05-async-patterns.md) | `HandlerThread`로 백그라운드 Looper 만들기, `runOnUiThread`/`Handler(mainLooper).post`로 메인 스레드에 결과 마샬링, Choreographer 살짝 |
| [06. ANR의 메커니즘](./looper-handler-messagequeue/06-anr-mechanism.md) | AMS가 입력·브로드캐스트 디스패치 후 타임아웃을 거는 방식, 5초/10초/20초의 출처, `traces.txt` 덤프가 채워지는 흐름과 분석 시작점 |

</details>

<br/>

### 🔹 Chapter 5: 생명주기 실제 흐름

> **핵심 질문:** `onCreate`는 정확히 누가, 어디서, 어떤 메시지를 통해 호출하는가?

<details>
<summary><b>액티비티 시작, ActivityThread, 구성 변경, 프로세스 사망, Context의 실체까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 액티비티 시작 전체 경로](./lifecycle-real-flow/01-activity-launch-path.md) | `Intent` → `Instrumentation` → AMS → (프로세스 없으면 Zygote fork) → `bindApplication` → `scheduleLaunchActivity` → 메인 메시지 큐 → `onCreate` 까지 시퀀스 다이어그램으로 |
| [02. ActivityThread와 ApplicationThread](./lifecycle-real-flow/02-activity-thread.md) | 앱 프로세스의 진정한 메인 클래스, `ApplicationThread`가 AMS의 콜백을 Binder로 받아 `H` 핸들러로 메인 스레드에 마샬링하는 구조 |
| [03. 생명주기 콜백의 출처](./lifecycle-real-flow/03-lifecycle-callback-origin.md) | `onCreate`/`onStart`/`onResume`/`onPause`/`onStop`/`onDestroy`를 각각 어떤 메시지(`LAUNCH_ACTIVITY`, `RESUME_ACTIVITY` 등)가 트리거하는지, AOSP 소스로 확인 |
| [04. 구성 변경과 재생성](./lifecycle-real-flow/04-config-change-recreate.md) | 회전·다크모드·언어 변경 시 액티비티 재생성 흐름, `ViewModel`이 살아남는 이유(`NonConfigurationInstances`), `configChanges` 매니페스트 옵션의 정확한 의미 |
| [05. 프로세스 사망과 복원](./lifecycle-real-flow/05-process-death-restore.md) | 백그라운드 프로세스가 LMK에 의해 죽는 시점, `savedInstanceState` 복원 흐름, "Don't keep activities"로 시뮬레이션하기 |
| [06. Context의 실체](./lifecycle-real-flow/06-context-truth.md) | `Application` Context vs `Activity` Context, `ContextImpl`·`ContextWrapper` 구조, `static`이 Activity Context를 잡았을 때 GC 루트가 끊기지 않는 참조 체인 시각화 |

</details>

<br/>

### 🔹 Chapter 6: Zygote와 프로세스

> **핵심 질문:** 앱을 시작할 때마다 JVM을 통째로 부팅하지 않는 마법은 어디서 오는가?

<details>
<summary><b>Zygote, fork·specialize, Application 생명, 멀티 프로세스, 백그라운드 제한까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Zygote](./zygote-and-process/01-zygote.md) | 미리 클래스를 로드해 둔 템플릿 프로세스, `init`이 띄우는 `app_process`, 새 앱은 Zygote에서 `fork`로 만들어져 시작 비용을 극적으로 줄이는 구조 |
| [02. 프로세스 생성 — fork와 specialize](./zygote-and-process/02-fork-and-specialize.md) | `Zygote.forkAndSpecialize`의 인자(UID·GID·SELinux 컨텍스트), copy-on-write로 공유되는 클래스·리소스 메모리, fork 직후 무엇을 바꾸는지 |
| [03. Application 객체와 앱 생명](./zygote-and-process/03-application-and-app-life.md) | `Application#onCreate`가 *프로세스당 한 번* 호출되는 이유, "앱이 살아있다"의 의미(액티비티 X, 프로세스 O), `attachBaseContext`의 위치 |
| [04. 멀티 프로세스 앱](./zygote-and-process/04-multi-process-app.md) | 매니페스트 `android:process`로 컴포넌트를 별도 프로세스에 두는 구조, Application 객체가 프로세스마다 다시 만들어지는 함정, IPC 비용 |
| [05. 백그라운드 실행 제한](./zygote-and-process/05-background-restrictions.md) | Doze·App Standby·백그라운드 서비스 제한의 단계적 강화, `JobScheduler`/`WorkManager`로 위임해야 하는 이유, Foreground Service의 조건 |

</details>

<br/>

### 🔹 Chapter 7: 측정과 디버깅

> **핵심 질문:** 느린 앱·ANR·메모리 누수를 마주했을 때, *무엇부터* 봐야 하는가?

<details>
<summary><b>dumpsys, Binder 추적, Perfetto, ANR 분석, 누수 추적, 종합 시나리오까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. dumpsys — 시스템 상태 들여다보기](./measurement-and-debugging/01-dumpsys.md) | `dumpsys activity activities`·`activity processes`·`meminfo`·`window`를 읽는 법, AMS 내부 상태를 텍스트로 확인하기 |
| [02. Binder 추적](./measurement-and-debugging/02-binder-tracing.md) | `/sys/kernel/debug/binder/stats`·`transactions`로 트랜잭션 흐름 관찰, 과도한 IPC·잘못된 `oneway` 누락 진단, `binder_use_case` 분석 |
| [03. Perfetto와 systrace](./measurement-and-debugging/03-perfetto-systrace.md) | system trace 캡처(`perfetto -c` 또는 `ui.perfetto.dev`), 메인 스레드·Binder 트랜잭션·생명주기 슬라이스를 한 화면에서 잇기 |
| [04. ANR 분석](./measurement-and-debugging/04-anr-analysis.md) | `/data/anr/traces.txt` 구조, 메인 스레드 스택에서 원인 특정, lock contention·IO·과도한 IPC를 식별하는 패턴, Play Console ANR 리포트 읽기 |
| [05. 메모리와 Context 누수](./measurement-and-debugging/05-memory-and-context-leaks.md) | `dumpsys meminfo`·`adb shell am dumpheap`로 힙 덤프, LeakCanary로 leak trace 읽기, Activity 참조 체인을 끊는 패턴 |
| [06. 종합 — 탭에서 화면 전환까지 Perfetto로 해부](./measurement-and-debugging/06-end-to-end-perfetto.md) | 사용자가 아이콘을 탭한 순간부터 첫 프레임이 그려질 때까지의 전 과정을 한 트레이스에 캡처, 시스템 서버·Zygote·Binder·메인 스레드를 하나의 타임라인으로 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "생명주기 콜백을 누가 호출하나" 만 정확히 알고 싶다 — 면접/실무 의문 해소 (2주)</b></summary>

<br/>

**Week 1 — 시스템 경계와 Binder의 윤곽**
```
Ch1-02  앱과 시스템의 경계
Ch1-05  탭 한 번의 여정
Ch2-01  Binder가 푸는 문제
Ch2-02  Binder 아키텍처
```

**Week 2 — 생명주기의 실체**
```
Ch4-01  메인 스레드 루프
Ch5-01  액티비티 시작 전체 경로
Ch5-02  ActivityThread와 ApplicationThread
Ch5-03  생명주기 콜백의 출처
```

</details>

<details>
<summary><b>🔵 안드로이드 프레임워크 내부를 원리로 이해하고 싶은 개발자 (6주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 프레임워크 구조와 경계
Week 2  Chapter 2 전체 — Binder IPC
Week 3  Chapter 3 전체 — 시스템 서비스와 AMS
Week 4  Chapter 4 전체 — Looper / Handler / MessageQueue
Week 5  Chapter 5 전체 — 생명주기 실제 흐름
Week 6  Chapter 6 + Chapter 7 — Zygote·프로세스 + 측정과 디버깅
```

</details>

<details>
<summary><b>🔴 ANR·메모리 누수 진단이 목표인 개발자 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (Perfetto·dumpsys·LeakCanary로 측정하며 진행)

Step 1  Ch7-01  dumpsys — 현재 상태 파악부터
Step 2  Ch4-01  메인 스레드 루프 + Ch4-02 MessageQueue
Step 3  Ch4-06  ANR 메커니즘 — 5초의 정체
Step 4  Ch7-03  Perfetto/systrace — 메인 스레드 시각화
Step 5  Ch7-04  ANR 분석 — traces.txt 읽기
Step 6  Ch5-06  Context의 실체 — 누수의 뿌리
Step 7  Ch7-05  메모리와 Context 누수 — LeakCanary 실전
Step 8  Ch7-06  종합 — 탭에서 화면 전환까지 해부

각 문서의 "⚡ 성능 임팩트" 섹션에서 dumpsys/Perfetto 수치를 확인하세요.
```

</details>

---

## 📖 각 문서 구성 방식

모든 문서는 동일한 구조로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서를 읽고 나면 답할 수 있는 질문 |
| 🔍 **왜 이게 존재하는가** | 문제 상황과 설계 배경 |
| 😱 **흔한 오해 또는 잘못된 사용** | Before — 많은 개발자가 틀리는 방식 |
| ✨ **올바른 이해와 사용** | After — 원리를 알고 난 후의 올바른 접근 |
| 🔬 **내부 동작 원리** | AOSP 소스(`ActivityThread`·`Binder`·`Looper`·`AMS`) 직접 추적 + 시퀀스 다이어그램 |
| 💻 **실험으로 확인하기** | 실행 가능한 `adb` / `dumpsys` 명령 + Perfetto 트레이스 캡처 + AOSP 코드 링크 |
| ⚡ **성능 임팩트** | IPC 비용·시작 단계 시간·메시지 처리 지연 측정 |
| 🤔 **트레이드오프** | 이 설계의 장단점, 언제 다른 방법을 택할 것인가 |
| 📌 **핵심 정리** | 한 화면 요약 |
| 🤔 **생각해볼 문제** | 개념을 더 깊이 이해하기 위한 질문 + 해설 |

---

## 🔬 검증 환경

> Docker 불필요. **Android Studio + 실 기기/에뮬레이터 + adb + AOSP 소스 읽기**가 검증 도구입니다.

```bash
# 시스템 상태 덤프
adb shell dumpsys activity activities | head     # 액티비티·태스크
adb shell dumpsys activity processes | head      # 프로세스·oom_adj
adb shell dumpsys meminfo com.example.app
adb shell dumpsys window | head                  # 윈도우·포커스

# 생명주기·ANR 관찰
adb logcat -v time | grep -i 'ActivityThread\|Lifecycle\|am_'
adb shell cat /data/anr/traces.txt               # ANR 덤프 (권한·시점 필요)

# Binder 트랜잭션 (debugfs)
adb shell cat /sys/kernel/debug/binder/stats     # 통계
adb shell cat /sys/kernel/debug/binder/transactions  # 진행 중 트랜잭션
```

```bash
# Perfetto: ui.perfetto.dev 에서 system trace 캡처·분석
#  - 'system_server', 'binder', 앱 메인 스레드, Choreographer 트랙
#  - 'Activity start' / 'lifecycle' 슬라이스로 콜백 출처 추적

adb shell perfetto -o /data/misc/perfetto-traces/trace -t 10s \
  sched freq idle am wm gfx view input camera

# AOSP 소스: cs.android.com 에서 핵심 클래스 읽기
#  - frameworks/base/core/java/android/app/ActivityThread.java
#  - frameworks/base/services/core/java/com/android/server/am/
#  - frameworks/base/core/java/android/os/Looper.java
#  - frameworks/native/libs/binder/
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  linux-for-backend-deep-dive    → 프로세스·IPC·스케줄링이 Binder의 토대
  android-runtime-deep-dive      → ART 위에서 프레임워크가 동작

🤝 시너지
  android-architecture-deep-dive    → 생명주기 위의 MVVM·Clean Architecture
  jetpack-compose-internals-deep-dive → Choreographer·메인 스레드를 공유
  android-performance-deep-dive     → ANR·콜드 스타트·프레임 드롭 최적화

🧬 수렴 (다른 시스템과의 비교)
  concurrency-models-compared       → 메시지 루프 ↔ Goroutine · Actor · async/await
  distributed-systems-theory-deep-dive → Binder IPC = 한 단말 안의 작은 분산 시스템
```

---

## 🙏 Reference

- [Android 공식 문서 — 프로세스와 스레드](https://developer.android.com/guide/components/processes-and-threads)
- [Android 공식 문서 — 액티비티 생명주기](https://developer.android.com/guide/components/activities/activity-lifecycle)
- [AOSP 소스 검색 — cs.android.com](https://cs.android.com/)
- [*Android Internals* — Jonathan Levin](http://newandroidbook.com/)
- ["Android Binder" — Thorsten Schreiber](https://www.nds.ruhr-uni-bochum.de/media/attachments/files/2012/03/binder.pdf)
- [Gityuan 블로그 — AMS·Binder 심층 (中)](http://gityuan.com/)
- [Perfetto 공식 문서](https://perfetto.dev/docs/)

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with ❤️ by [Dev Book Lab](https://github.com/dev-book-lab)

<br/>

**"생명주기 콜백을 구현하는 것과, 시스템이 Binder로 앱과 통신하며 그 콜백을 호출하는 흐름을 아는 것은 다르다"**

</div>
