# dumpsys — 시스템 상태를 텍스트로 들여다보기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `dumpsys`는 어떤 원리로 시스템 서비스의 내부 상태를 텍스트로 뽑아내는가?
- 액티비티 스택과 태스크 구조를 텍스트로 어떻게 읽는가?
- `dumpsys meminfo`의 Native/Dalvik/Other PSS 수치는 각각 무엇을 뜻하는가?
- ANR이나 프리즈가 발생했을 때 가장 먼저 실행해야 할 명령은?

---

## 🔍 왜 이게 존재하는가

### 시스템 서비스의 블랙박스를 여는 열쇠

안드로이드의 핵심 서비스(AMS, WMS, PMS)는 모두 `system_server` 프로세스 안에서 돌아간다. 이들은 외부에서 직접 메모리를 들여다볼 수 없는 격리된 공간이다.

`dumpsys`는 이 문제를 우아하게 해결한다. 각 시스템 서비스는 `IBinder`를 구현하는데, `dump()` 메서드를 오버라이드해서 내부 상태를 문자열로 출력하는 기능을 제공한다. `dumpsys` 명령은 `ServiceManager`에서 해당 서비스의 Binder를 얻어 `dump()` 메서드를 호출하고, 그 출력을 표준 출력으로 넘긴다.

```
사용자 → adb shell dumpsys activity
         ↓
         ServiceManager → ActivityManagerService.Binder.dump()
         ↓
         AMS가 내부 자료구조(ActivityRecord, TaskRecord, ProcessRecord)를
         텍스트로 직렬화해서 출력
```

별도의 디버그 빌드나 루트 권한 없이 이 정도 깊이의 정보를 얻을 수 있다는 게 `dumpsys`의 강점이다. 앱이 왜 이상하게 동작하는지 이론이 아니라 *현재 시스템의 실제 상태*로 확인할 수 있다.

---

## 😱 흔한 오해

### Before: logcat만 본다

```
일반적인 디버깅 흐름:
  증상 발생 → logcat 열기 → Exception 스택 찾기 → 수정

함정:
  logcat은 앱이 로그를 찍어야만 보인다
  시스템이 액티비티를 예상과 다른 태스크에 넣었을 때
  WMS가 포커스를 엉뚱한 윈도우에 줬을 때
  oom_adj가 생각보다 낮아서 프로세스가 일찍 죽을 때
  → 이런 상황은 logcat에 흔적이 없다
  → dumpsys가 없으면 "재현 안 된다"로 끝난다
```

### Before: `dumpsys`를 grep 없이 통째로 출력한다

```bash
# ❌ 이렇게 하면 수만 줄이 쏟아진다
adb shell dumpsys activity

# 핵심 서브커맨드를 모르면 노이즈에 묻힌다
```

---

## ✨ 올바른 접근

### 서브커맨드로 필요한 부분만 뽑기

```bash
# 액티비티 스택과 태스크 목록
adb shell dumpsys activity activities

# 프로세스 목록과 oom_adj
adb shell dumpsys activity processes

# 특정 앱의 메모리 상세
adb shell dumpsys meminfo com.example.myapp

# 윈도우 토큰, 포커스, 입력 라우팅
adb shell dumpsys window

# 패키지 정보 (권한, 인텐트 필터, 서명)
adb shell dumpsys package com.example.myapp
```

각 명령의 출력을 읽는 법을 하나씩 살펴보자.

---

## 🔬 내부 동작 원리

### dumpsys activity activities — 액티비티 스택 읽기

```bash
adb shell dumpsys activity activities
```

실제 출력 (요약):

```
ACTIVITY MANAGER ACTIVITIES (dumpsys activity activities)
Display #0 (activities from top to bottom):

  Stack #1: type=standard mode=fullscreen
  isSleeping=false
  mBounds=Rect(0, 0 - 0, 0)
    Task id #42
    mBounds=Rect(0, 0 - 0, 0)
    mMinWidth=-1 mMinHeight=-1
    mLastNonFullscreenBounds=null
    * TaskRecord{6e8f3a0 #42 A=com.example.myapp U=0 StackId=1 sz=2}
      userId=0 effectiveUid=u0a185 mCallingUid=u0a185 mUserSetupComplete=true
      affinity=com.example.myapp
      intent={act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER]
              flg=0x10200000 cmp=com.example.myapp/.MainActivity}
      realActivity=com.example.myapp/.MainActivity
      Activities=[ActivityRecord{a1b2c3d com.example.myapp/.DetailActivity},
                  ActivityRecord{e4f5a6b com.example.myapp/.MainActivity}]
      askedCompatMode=false vrMode=0 inVrUiMode=false
      * Hist #1: ActivityRecord{a1b2c3d com.example.myapp/.DetailActivity}
          packageName=com.example.myapp processName=com.example.myapp
          launchedFromUid=10185 launchedFromPackage=com.example.myapp
          Intent { cmp=com.example.myapp/.DetailActivity }
          frontOfTask=true task=TaskRecord{6e8f3a0 #42}
          taskAffinity=com.example.myapp
          realActivity=com.example.myapp/.DetailActivity
          state=RESUMED stopped=false delayedResume=false finishing=false
          keysPaused=false inHistory=true visible=true
          connections=[ConnectionRecord{f7a8 com.example.myapp:bindService}]
      * Hist #0: ActivityRecord{e4f5a6b com.example.myapp/.MainActivity}
          state=STOPPED stopped=true finishing=false
          visible=false
```

**읽는 법:**

| 필드 | 의미 |
|------|------|
| `Stack #1` | 태스크 스택 번호. 멀티윈도우에서 여러 스택이 생긴다 |
| `Task id #42` | 태스크 ID. 최근 앱 화면에서 보이는 카드 하나 |
| `Activities=[...]` | 스택 안의 액티비티 목록. 마지막이 Top |
| `state=RESUMED` | 현재 포그라운드에서 실행 중인 액티비티 |
| `state=STOPPED` | 백 스택에 있는 액티비티 |
| `finishing=true` | `finish()` 호출 후 파괴 대기 중 |
| `visible=false` | 화면에 보이지 않는 상태 |

**진단 활용:** 앱이 Back 버튼을 눌렀는데 종료되지 않는다면 `finishing=false`인 액티비티가 스택에 남아 있는지 확인한다. 예상과 다른 태스크에 액티비티가 쌓여 있다면 `launchMode`나 인텐트 플래그 설정을 점검한다.

---

### dumpsys activity processes — 프로세스 상태 읽기

```bash
adb shell dumpsys activity processes
```

실제 출력 (요약):

```
ACTIVITY MANAGER RUNNING PROCESSES (dumpsys activity processes)
  All known processes:
  *APP* UID 10185 ProcessRecord{3a4b5c 18742:com.example.myapp/u0a185}
        class=com.example.myapp.App crashing=false killedByAm=false
        thread=Thread[main,5,main_thread]
        pid=18742 uid=10185 gids={3003, 1015, 1028}
        lastCpuTime=5432 timeUsed=10234
        oom: max=1001 curRaw=300 setRaw=300 cur=300 set=300
        lastActivityTime=-1s385ms
        connections=[ConnectionRecord{f7a8 com.example.myapp}]

  *APP* UID 10042 ProcessRecord{d1e2f3 12345:com.another.app/u0a42}
        oom: max=1001 curRaw=900 setRaw=900 cur=900 set=900
        lastActivityTime=-10m23s
```

**oom_adj 값 해석:**

| oom_adj 값 | 의미 | 생존 가능성 |
|-----------|------|------------|
| -17 ~ 0 | system / persistent 프로세스 | 절대 죽지 않음 |
| 100 | foreground 액티비티 | 죽이지 않음 |
| 200 | visible 액티비티 (다른 앱 위에 보임) | 거의 죽이지 않음 |
| 300 | foreground service 실행 중 | 메모리 매우 부족 시에만 |
| 500 | background service | 메모리 부족 시 |
| 700 | 최근에 사용했으나 서비스 없음 | 부족 시 우선 대상 |
| 900 | cached / empty 프로세스 | LMK가 제일 먼저 죽임 |

`lastActivityTime=-10m23s`는 이 프로세스가 마지막으로 포그라운드에 있었던 시간. 오래될수록 oom_adj가 올라가고(더 잘 죽는 쪽으로) LMK 대상이 된다.

---

### dumpsys meminfo — 메모리 상세 분석

```bash
adb shell dumpsys meminfo com.example.myapp
```

실제 출력:

```
Applications Memory Usage (in Kilobytes):
Uptime: 3847293 ms, Realtime: 12034872 ms

** MEMINFO in pid 18742 [com.example.myapp] **
                   Pss  Private  Private  SwapPss      Rss     Heap     Heap     Heap
                 Total    Dirty    Clean    Dirty    Total     Size    Alloc     Free
                ------   ------   ------   ------   ------   ------   ------   ------
  Native Heap    12348    12104        0      324    15232    20480    14201     1836
  Dalvik Heap     8192     7944        0      124    10240    12000     9012      988
 Dalvik Other     1024      896        0        0     1024
        Stack      648      648        0        0      648
       Ashmem        0        0        0        0        0
      Gfx dev     3412     3412        0        0     3412
    Other dev       12        0       12        0       20
     .so mmap     2134       48     1024        0     5232
    .jar mmap        0        0        0        0     1232
    .apk mmap      256        0      128        0      512
    .ttf mmap       64        0       32        0      128
    .dex mmap     3072        0     3072        0     3072
    .oat mmap      512        0      256        0     1024
    .art mmap     1048      124      128        0     1536
   Other mmap      384        0      128        0      640
      Unknown      512      508        0       12      512
        TOTAL    33618    25684     4780      460    43944    32480    23213     2824

 App Summary
                       Pss(KB)                        Rss(KB)
                        ------                         ------
           Java Heap:    8068                          10240
         Native Heap:   12104                          15232
                Code:    4668                          11232
               Stack:      648                            648
            Graphics:    3412                           3412
       Private Other:    1524                              0
              System:    3194                              0
             Unknown:       0                          13132

           TOTAL PSS:   33618            TOTAL RSS: 53896       TOTAL SWAP PSS:      460
```

**핵심 수치 읽기:**

| 항목 | 의미 |
|------|------|
| `Native Heap` | C/C++ `malloc`으로 할당된 메모리. JNI 라이브러리, 이미지 디코더 등 |
| `Dalvik Heap` | Java/Kotlin 객체가 사는 힙. GC가 관리 |
| `Pss (Proportional Set Size)` | 공유 메모리를 공유 개수로 나눈 실질 점유량. 가장 정확한 지표 |
| `Private Dirty` | 이 프로세스만 가진 수정된 페이지. 실제 RAM 사용량 |
| `Gfx dev` | GPU 드라이버가 할당한 그래픽 버퍼 |
| `.dex mmap` | DEX 바이트코드 (여러 프로세스가 공유) |

`Private Dirty`의 합계가 실제로 이 앱만 차지하는 물리 메모리다. `Pss Total`은 공유 영역을 감안한 공정한 측정값이다.

---

### dumpsys window — 윈도우와 포커스

```bash
adb shell dumpsys window | grep -A 5 "mCurrentFocus\|mFocusedApp\|mInputMethodTarget"
```

실제 출력:

```
  mCurrentFocus=Window{a1b2c3d u0 com.example.myapp/com.example.myapp.MainActivity}
  mFocusedApp=ActivityRecord{e4f5a6b u0 com.example.myapp/.MainActivity t42}
  mInputMethodTarget=Window{a1b2c3d u0 com.example.myapp/com.example.myapp.MainActivity}
  mInputMethodInputTarget=Window{a1b2c3d u0 com.example.myapp/com.example.myapp.MainActivity}
```

**진단 활용:** 터치가 의도한 뷰에 전달되지 않을 때 `mCurrentFocus`가 예상한 윈도우인지 확인한다. 다이얼로그가 닫혔는데도 입력이 막힌다면 `mInputMethodTarget`이 이미 사라진 윈도우를 가리키고 있을 수 있다.

전체 윈도우 목록:

```bash
adb shell dumpsys window windows | grep -E "Window #|isVisible|isFocused"
```

---

### dumpsys package — 패키지 정보

```bash
adb shell dumpsys package com.example.myapp
```

실제 출력 (주요 부분):

```
Packages:
  Package [com.example.myapp] (3a4b5c6d):
    userId=10185
    pkg=Package{7e8f9a0 com.example.myapp}
    codePath=/data/app/~~RandomBase64==/com.example.myapp-AnotherBase64==/
    versionCode=42 minSdk=26 targetSdk=34
    versionName=2.1.0
    splits=[base]
    apkSigningVersion=3
    applicationInfo=ApplicationInfo{d1e2f3 com.example.myapp}
    flags=[ HAS_CODE ALLOW_CLEAR_USER_DATA ALLOW_BACKUP ]
    privateFlags=[ PRIVATE_FLAG_ACTIVITIES_RESIZE_MODE_RESIZEABLE ]
    forceQueryable=false
    queriesIntentFilters=[]
    dataDir=/data/user/0/com.example.myapp
    supportsScreens=[small, medium, large, xlarge, resizeable, anyDensity]
    libraries:null
    usesLibraries:null
    usesOptionalLibraries:null
    usesLibraryFiles:null

  declared permissions:
    com.example.myapp.permission.SEND_NOTIFICATION: prot=signature
    
  requested permissions:
    android.permission.INTERNET
    android.permission.CAMERA
    android.permission.READ_EXTERNAL_STORAGE

  install permissions:
    android.permission.INTERNET: granted=true

  runtime permissions:
    android.permission.CAMERA: granted=true, flags=[ USER_SET]
    android.permission.READ_EXTERNAL_STORAGE: granted=false, flags=[ USER_SET]

  User 0: ceDataInode=131073 installed=true hidden=false suspended=false
          distractionFlags=0 stopped=false notLaunched=false enabled=0
          subCeDataInode=0
          grantedPermissions=... 
```

**진단 활용:**
- `granted=false`인 권한이 있으면 왜 기능이 안 되는지 바로 확인된다
- `versionCode`와 `targetSdk`로 빌드 설정이 반영됐는지 확인
- `flags`에서 앱이 실제로 어떤 특성으로 설치됐는지 볼 수 있다

---

## 💻 실험으로 확인하기

### 시나리오 1: 액티비티 스택 디버깅

```bash
# 1. 앱을 실행하고 몇 개 화면으로 이동
# 2. 스택 상태 확인
adb shell dumpsys activity activities | grep -E "Task id|Hist|state=|finishing="

# 예상 출력 분석
# Task id #42 → 하나의 태스크
# Hist #1: ...DetailActivity ... state=RESUMED  → 현재 화면
# Hist #0: ...MainActivity   ... state=STOPPED → 백 스택
```

### 시나리오 2: 메모리 누수 의심 시

```bash
# 앱 시작 직후 기준선 측정
adb shell dumpsys meminfo com.example.myapp | grep -E "TOTAL|Java Heap|Native Heap"

# 화면 여러 번 열고 닫기 (누수 유발)

# 다시 측정
adb shell dumpsys meminfo com.example.myapp | grep -E "TOTAL|Java Heap|Native Heap"

# Java Heap의 Private Dirty가 계속 오르면 Dalvik 힙 누수
# Native Heap이 계속 오르면 JNI/NDK 쪽 누수
```

### 시나리오 3: 앱이 예상보다 자주 죽는 경우

```bash
# oom_adj 확인
adb shell dumpsys activity processes | grep -A 3 "com.example.myapp"

# oom: max=1001 curRaw=700 → background 우선 순위
# → Foreground Service가 제대로 실행 중인지 확인 필요
# → Foreground Service 중이면 curRaw=300이어야 함
```

---

## ⚡ 성능 임팩트

```
dumpsys 자체의 비용:
  dumpsys activity activities:  ~50-100ms (시스템 락 잠깐 잡음)
  dumpsys meminfo <package>:    ~200-500ms (procfs 조회 포함)
  dumpsys window:               ~30-80ms

프로덕션에서의 활용:
  dumpsys는 개발/디버깅 도구 — 프로덕션 앱 코드에서 직접 호출하지 않는다
  CI/CD 테스트 파이프라인에서 앱 상태 검증 자동화에 활용 가능
  QA 리포팅 시 "현재 상태 스냅샷" 으로 첨부하면 재현에 도움

주의:
  루트 없는 일반 기기에서도 자신의 앱 정보는 볼 수 있다
  다른 앱의 상세 정보는 일부 제한될 수 있음 (Android 9+)
  `dumpsys activity processes` 전체 목록은 shell 권한으로만 가능
```

---

## 🤔 트레이드오프

**dumpsys의 강점:**
- 추가 인스트루먼테이션 없이 시스템의 실제 내부 상태 확인
- 모든 Android 기기에서 동작하는 표준 도구
- 텍스트 기반이라 스크립트로 자동화 가능

**한계:**
- 스냅샷이다 — 시간의 흐름에 따른 변화는 보이지 않는다 (이를 위해 Perfetto가 필요)
- 출력 형식이 Android 버전마다 조금씩 다를 수 있어 파싱 스크립트가 깨질 수 있다
- 일부 필드는 문서화가 부족해 직접 AOSP 소스를 읽어야 의미를 파악할 수 있다

**언제 다른 도구를 택하나:**
- 시간 흐름이 중요한 성능 이슈 → Perfetto/systrace (Ch7-03)
- 앱이 ANR로 멈춘 원인 → traces.txt (Ch7-04)
- 메모리 누수의 구체적인 참조 체인 → LeakCanary (Ch7-05)

---

## 📌 핵심 정리

```
dumpsys 핵심 명령 치트시트

# 액티비티 스택
adb shell dumpsys activity activities

# 프로세스 + oom_adj
adb shell dumpsys activity processes

# 메모리 상세 (PSS)
adb shell dumpsys meminfo <package>

# 윈도우 포커스
adb shell dumpsys window | grep mCurrentFocus

# 권한 상태
adb shell dumpsys package <package> | grep -A 2 "runtime permissions"

읽을 때 주목할 필드:
  액티비티: state=RESUMED/STOPPED/DESTROYED, finishing=true/false
  프로세스: oom adj 수치, lastActivityTime
  메모리:   Java Heap Private Dirty, Native Heap Private Dirty, TOTAL PSS
  윈도우:   mCurrentFocus, mFocusedApp
  패키지:   granted=true/false
```

---

## 🤔 생각해볼 문제

**Q1.** `dumpsys activity activities`에서 하나의 앱이 두 개의 Task id에 걸쳐 있는 상황은 언제 발생하며, 이게 문제가 될 수 있는 시나리오는?

> 💡 **해설**
> 같은 앱의 액티비티가 두 태스크에 나뉘는 경우는 주로 세 가지다. 첫째, `Intent.FLAG_ACTIVITY_NEW_TASK`를 사용해서 액티비티를 새 태스크로 강제로 띄운 경우. 둘째, `android:taskAffinity`를 다르게 설정해서 자연스럽게 다른 태스크로 분리된 경우. 셋째, 알림(Notification)에서 `FLAG_ACTIVITY_NEW_TASK`로 앱을 열 때. 문제가 되는 시나리오는 주로 딥링크나 알림에서 앱을 열 때 기존 태스크와 새 태스크가 분리되어, 뒤로 가기를 눌렀을 때 사용자가 기대하는 화면이 아닌 홈 화면으로 나가는 경험이다. `dumpsys activity activities`로 두 Task가 보인다면 `taskAffinity`와 인텐트 플래그를 점검해야 한다.

**Q2.** `dumpsys meminfo`에서 `Private Dirty`가 낮고 `Pss Total`은 높은 경우, 이 앱의 실제 메모리 점유는 어느 쪽에 가깝고 그 이유는?

> 💡 **해설**
> 이 경우 실제 점유는 `Pss Total`에 더 가깝게 봐야 한다. `Private Dirty`는 이 프로세스만 가진 독점적인 수정 페이지만 집계한다. 반면 `Pss`는 공유 메모리(예: 시스템 라이브러리, ART 런타임)를 공유 프로세스 수로 나눠서 이 앱의 기여분만큼 더한다. `Private Dirty`가 낮고 `Pss`가 높다는 뜻은 이 앱이 많은 공유 라이브러리를 사용하고 있다는 의미다. 예를 들어 대형 NDK 라이브러리를 여러 프로세스가 공유하거나, 앱이 많은 시스템 서비스와 Binder로 연결되어 있을 때 나타난다. 메모리 최적화 관점에서는 `Private Dirty` 감소가 직접적인 물리 RAM 절약이고, 공유 메모리 최적화는 시스템 전체 차원에서의 절약이다.

**Q3.** 앱이 Foreground Service를 실행 중인데도 `dumpsys activity processes`에서 `oom_adj`가 500 이상으로 나온다면, 어떤 원인을 의심하고 어떻게 확인하는가?

> 💡 **해설**
> Foreground Service가 제대로 동작 중이라면 `oom_adj`는 300 이하여야 한다. 500 이상이 나온다는 건 AMS가 이 프로세스를 Foreground Service 상태로 인식하지 않는다는 뜻이다. 원인을 확인하려면 먼저 `adb shell dumpsys activity services | grep <package>`로 서비스가 AMS에 등록됐는지, `isForeground=true`로 되어 있는지 확인한다. 이어서 `adb shell dumpsys notification | grep <package>`로 Foreground Service에 필요한 알림이 실제로 표시되고 있는지 본다. Android 12+에서는 Foreground Service 시작 시점 제한이 강화됐으므로, 백그라운드에서 `startForegroundService()`를 호출한 뒤 5초 안에 `startForeground()`를 호출하지 않으면 서비스가 자동 종료된다. 이 경우 logcat에 `Context.startForegroundService() did not then call Service.startForeground()` 메시지가 남는다.

---

<div align="center">

**[다음: Binder 추적 ➡️](./02-binder-tracing.md)**

</div>
