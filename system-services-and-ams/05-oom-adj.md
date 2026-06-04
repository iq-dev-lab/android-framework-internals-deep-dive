# 프로세스 우선순위 — oom_adj와 LMK

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있다.

- `oom_adj` 값은 무엇이며, 값이 낮을수록 높은 우선순위인 이유는?
- AMS가 `ProcessList.updateOomAdjLocked()`를 언제 호출하는가?
- `/proc/<pid>/oom_score_adj`에 기록된 값이 실제로 어떻게 사용되는가?
- LMKD는 메모리 압박 시 어떤 프로세스를 어떤 기준으로 죽이는가?
- 내 앱의 백그라운드 프로세스가 언제 죽는지 예측할 수 있는가?

---

## 🔍 왜 이게 존재하는가

안드로이드는 사용자가 앱을 명시적으로 종료하지 않아도 된다. 앱을 홈 버튼으로 나가도 프로세스는 살아있다가, 메모리가 필요하면 시스템이 알아서 프로세스를 종료한다. 이 메커니즘이 없으면 두 가지 문제가 생긴다.

```
문제 1: 메모리 부족
  → 모든 앱 프로세스가 살아있으면 메모리가 금방 소진
  → 포어그라운드 앱도 메모리를 못 받아 OOM(Out Of Memory) 크래시

문제 2: 어떤 프로세스를 죽일 것인가?
  → 무작위로 죽이면 현재 보고 있는 앱이 죽을 수 있음
  → 중요도(우선순위)가 낮은 프로세스부터 죽여야 함
```

이 우선순위 체계가 `oom_adj`다. AMS가 각 프로세스의 중요도를 계산해 `oom_adj` 값으로 표현하고, 커널 레벨의 LMK(Low Memory Killer) 또는 사용자 공간의 LMKD가 이 값을 기준으로 종료 대상을 결정한다.

---

## 😱 흔한 오해

### Before: "백그라운드 앱은 즉시 종료된다"

```
❌ 잘못된 이해:
   홈 버튼 → 앱 프로세스가 바로 종료됨
   → 다시 앱을 열면 항상 콜드 스타트

✅ 실제:
   홈 버튼 → 앱의 oom_adj가 높아짐 (낮은 우선순위)
   → 메모리 여유가 있으면 프로세스 유지
   → 다시 앱 열면 빠른 웜 스타트
   → 메모리 압박 시에만 종료 (LMKD 결정)
```

### Before: "Foreground Service를 쓰면 절대 안 죽는다"

```
❌ 잘못된 이해:
   Foreground Service = 프로세스가 절대 종료되지 않음

✅ 실제:
   Foreground Service의 oom_adj는 PERCEPTIBLE_APP_ADJ (~200)
   → 매우 심한 메모리 압박 시 시스템이 종료할 수 있음
   → 단, 우선순위가 높아 일반 백그라운드 앱보다 훨씬 오래 생존
   → 종료 후 START_STICKY 서비스는 메모리 여유 생기면 재시작
```

---

## ✨ oom_adj 등급 체계

```java
// frameworks/base/services/core/java/com/android/server/am/ProcessList.java

// 값이 낮을수록 높은 우선순위 (절대 죽이지 않음)
// 값이 높을수록 낮은 우선순위 (먼저 죽임)

static final int INVALID_ADJ = -10000;

// 시스템 프로세스 — 절대 종료되지 않음
static final int NATIVE_ADJ = -1000;        // Native 데몬 (surfaceflinger 등)
static final int SYSTEM_ADJ = -900;         // system_server
static final int PERSISTENT_PROC_ADJ = -800; // persistent=true 앱
static final int PERSISTENT_SERVICE_ADJ = -700; // persistent 앱에 바인딩된 서비스

// 현재 사용자가 상호작용 중 — 거의 종료되지 않음
static final int FOREGROUND_APP_ADJ = 0;    // 현재 포어그라운드 액티비티

// 사용자가 인식 가능한 프로세스
static final int VISIBLE_APP_ADJ = 100;     // 화면에 보이는 액티비티
static final int PERCEPTIBLE_APP_ADJ = 200; // Foreground Service 실행 중
static final int PERCEPTIBLE_MEDIUM_APP_ADJ = 225; // 중요 백그라운드 서비스
static final int PERCEPTIBLE_LOW_APP_ADJ = 250; // 미디어 등 사용자 인지 가능

// 백그라운드 서비스
static final int BACKUP_APP_ADJ = 300;      // 백업 중인 앱
static final int HEAVY_WEIGHT_APP_ADJ = 400; // 무거운 앱
static final int SERVICE_ADJ = 500;         // 백그라운드 서비스 실행 중
static final int HOME_APP_ADJ = 600;        // 홈 앱
static final int PREVIOUS_APP_ADJ = 700;    // 직전 포어그라운드 앱

// 캐시된 프로세스 — 메모리 압박 시 가장 먼저 종료
static final int SERVICE_B_ADJ = 800;       // 오래된 서비스
static final int CACHED_APP_MIN_ADJ = 900;  // 캐시 프로세스 시작
static final int CACHED_APP_MAX_ADJ = 999;  // 캐시 프로세스 최대
```

### 각 등급의 실제 의미

```
FOREGROUND_APP_ADJ (0):
  - 현재 화면에서 사용자가 상호작용 중인 앱
  - 절대 종료하지 않음 (OOM 직전까지)

VISIBLE_APP_ADJ (100):
  - 화면에 보이지만 포커스 없음 (다이얼로그 뒤에 가려진 앱)
  - 사용자가 볼 수 있으므로 거의 종료하지 않음

PERCEPTIBLE_APP_ADJ (200):
  - Foreground Service 실행 중
  - 알림 표시 + 서비스 실행 → 사용자가 인지
  - 음악 재생, GPS 위치 추적 앱이 여기에 해당

SERVICE_ADJ (500):
  - 백그라운드 서비스만 실행 중
  - 메모리 압박 시 종료 후보

CACHED_APP (900~999):
  - 백그라운드에 있고 서비스도 없는 앱
  - LRU 기반으로 오래된 것부터 종료
  - 홈 화면 → 다른 앱 → 또 다른 앱 열면 첫 번째 앱이 높은 값
```

---

## 🔬 내부 동작 원리

### updateOomAdjLocked 호출 시점

```java
// frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java

// oom_adj는 다음 이벤트마다 재계산된다:
// 1. 액티비티 상태 변화 (포어그라운드 ↔ 백그라운드)
// 2. 서비스 시작/종료
// 3. 바인딩 변화 (bindService/unbindService)
// 4. 브로드캐스트 처리 시작/종료
// 5. ContentProvider 연결 변화

// updateOomAdjLocked는 모든 프로세스를 순회하는 O(n) 작업
void updateOomAdjLocked(String oomAdjReason) {
    // 1. 각 ProcessRecord의 현재 상태 평가
    //    - 실행 중인 액티비티가 있는가? (FOREGROUND_APP_ADJ)
    //    - Foreground Service가 있는가? (PERCEPTIBLE_APP_ADJ)
    //    - 다른 프로세스와 바인딩 관계는? (바인딩한 쪽의 adj 상속)
    //    - 얼마나 최근에 포어그라운드였나? (LRU 순위)

    // 2. 계산된 adj를 /proc/<pid>/oom_score_adj에 기록
    Process.setOomAdj(pid, app.info.uid, adj);
    // → 내부적으로 /proc/<pid>/oom_score_adj 파일 쓰기
}
```

### 바인딩에 의한 adj 상속

```
중요한 동작: bindService가 adj에 영향을 미친다

예시:
  앱 A (포어그라운드, adj=0)가 앱 B의 서비스에 bindService
  → 앱 B는 앱 A가 살아있는 동안 같은 adj(또는 +1 레벨) 유지
  → 앱 A가 백그라운드로 가면 앱 B도 adj 상승

이 규칙이 중요한 이유:
  - 포어그라운드 앱이 의존하는 서비스가 죽으면 앱도 망가짐
  - 시스템이 이 의존성을 adj로 표현해 LMK에서 보호
  - 반대로 불필요한 bindService를 오래 유지하면
    백그라운드 프로세스가 죽지 않아 메모리 낭비
```

### /proc/<pid>/oom_score_adj

```bash
# 실제로 확인해보기
adb shell cat /proc/$(adb shell pidof com.example.app)/oom_score_adj
# 포어그라운드 앱: 0
# 백그라운드 앱: 700~999

# oom_score_adj vs oom_adj:
# oom_adj: AMS 내부 표현 (-17 ~ 15, 구버전 리눅스 인터페이스)
# oom_score_adj: 현대 인터페이스 (-1000 ~ 1000)
# Android는 oom_score_adj를 사용 (ProcessList 상수값과 다른 스케일)
# FOREGROUND_APP_ADJ(0) → oom_score_adj 0
# CACHED_APP_MAX_ADJ(999) → oom_score_adj 1000 부근
```

### LMKD의 동작

```
커널 LMK vs 사용자 공간 LMKD:

구버전 (Android 9 이전):
  → 커널 모듈 lowmemorykiller
  → 메모리 임계값(minfree) 도달 시 가장 높은 oom_score_adj 프로세스 종료

Android 10+ (기본):
  → 사용자 공간 데몬 lmkd
  → /dev/memcg (memory cgroup) 또는 PSI (Pressure Stall Information) 감시
  → 더 정교한 정책: 메모리 압박 수준에 따라 단계적 종료

lmkd의 결정 과정:
  1. PSI 또는 메모리 이벤트로 압박 감지
  2. /proc/<pid>/oom_score_adj를 읽어 후보 목록 작성
  3. adj가 가장 높은 프로세스 그룹에서 시작
  4. 해당 그룹에서 메모리 사용량이 많은 프로세스를 먼저 종료
  5. 메모리가 충분해질 때까지 반복
```

### 백그라운드 프로세스가 죽는 시나리오

```
시나리오 1: 일반 앱 사용 중 메모리 부족

상황:
  - 앱 10개가 백그라운드에 캐시 상태
  - 새 앱을 열 때 메모리 필요
  - LMKD 개입

죽는 순서:
  1. CACHED_APP_MAX_ADJ 그룹 중 메모리 많이 쓰는 프로세스
  2. 그다음 adj 그룹으로 단계적 진행
  3. SERVICE_ADJ(500)까지 죽여야 할 정도면 메모리 심각

시나리오 2: Foreground Service 앱이 죽는 경우

상황:
  - 앱이 Foreground Service 실행 (adj=200)
  - 메모리 압박이 극심 (다른 캐시 프로세스 전부 죽인 후에도 부족)
  - LMKD가 adj 200 그룹으로 진행

결과:
  - Foreground Service도 종료될 수 있음
  - START_STICKY이면 메모리 여유 생기면 재시작
  - 음악 재생 중단 등 사용자 경험 영향

시나리오 3: 앱이 백그라운드 서비스로 살아남으려는 시도

상황:
  - 앱이 불필요한 백그라운드 서비스를 계속 유지
  - adj=500(SERVICE_ADJ) 유지
  - 다른 캐시 프로세스보다 오래 생존

문제:
  - 전체 메모리 가용량 줄어 다른 앱 경험 저하
  - Android 8+ 백그라운드 서비스 제한 (5초 내 시작 금지)의 이유
```

---

## 💻 실험으로 확인하기

```bash
# 전체 프로세스의 oom_adj 실시간 확인
adb shell dumpsys activity processes | grep -E "adj|ProcessRecord"

# 특정 앱의 adj 변화 추적 (포어그라운드 ↔ 백그라운드)
watch -n 1 'adb shell cat /proc/$(adb shell pidof com.example.app)/oom_score_adj'

# LMKD 로그 확인
adb logcat -s lmkd
# 또는
adb logcat | grep -i "lowmemory\|lmk"

# 메모리 상태 전반
adb shell cat /proc/meminfo

# PSI (Pressure Stall Information) - LMKD가 모니터링하는 값
adb shell cat /proc/pressure/memory

# 앱 메모리 사용량 (OOM 후보 판단에 사용)
adb shell dumpsys meminfo com.example.app

# ProcessList의 adj 할당 로직 추적
adb shell dumpsys activity processes | grep -A5 "Oom adj"
```

```
// AOSP 소스 경로:
// frameworks/base/services/core/java/com/android/server/am/ProcessList.java
// frameworks/base/services/core/java/com/android/server/am/OomAdjuster.java
//   (Android 11+에서 updateOomAdj 로직이 별도 클래스로 분리됨)
// system/memory/lmkd/lmkd.cpp  ← 사용자 공간 LMKD 구현
```

---

## ⚡ 성능 임팩트

```
updateOomAdjLocked 비용:
  - 모든 ProcessRecord를 순회: O(프로세스 수)
  - 컴포넌트 상태 변화마다 호출 → 자주 실행됨
  - 수백 개 앱이 설치된 기기에서 수 ms 소요 가능
  - AMS 락 보유 중 실행 → 다른 작업 블로킹

LMKD 반응 시간:
  - PSI 이벤트 → lmkd 깨어남 → 프로세스 종료: ~수십 ms
  - 너무 공격적으로 죽이면 콜드 스타트 증가 → UX 저하
  - 너무 보수적으로 죽이면 메모리 부족 → 포어그라운드 크래시

캐시 프로세스 유지의 이점:
  - 웜 스타트: 캐시 프로세스 복귀 ~100ms
  - 콜드 스타트: 새 프로세스 시작 ~500ms~1s
  → LMKD가 너무 공격적이면 웜 스타트 이점이 사라짐
```

---

## 🤔 트레이드오프

```
oom_adj 기반 우선순위 시스템:
  ✅ 커널(리눅스)이 이해하는 표준 인터페이스 활용
  ✅ 사용자 경험 우선 (포어그라운드 앱 절대 보호)
  ✅ AMS가 중앙에서 관리 → 일관된 정책
  ❌ 앱이 우선순위를 조작할 수 없음 (직접 oom_score_adj 쓰기 불가)
  ❌ 일부 앱이 불필요한 서비스로 adj를 인위적으로 낮게 유지하는 남용

사용자 공간 LMKD의 장단점:
  ✅ 정책을 커널 패치 없이 업데이트 가능
  ✅ PSI 기반으로 더 정확한 메모리 압박 감지
  ✅ A/B 실험으로 정책 튜닝 가능
  ❌ 사용자 공간이므로 커널 LMK보다 반응이 약간 느림
  ❌ lmkd 자체가 크래시하면 메모리 관리 불능 → 시스템 불안정
```

---

## 📌 핵심 정리

```
oom_adj 등급 (낮을수록 높은 우선순위):
  -1000 ~ -700: 시스템 프로세스 (절대 종료 안 함)
  0:            FOREGROUND_APP (현재 사용 중인 앱)
  100:          VISIBLE_APP (보이는 앱)
  200:          PERCEPTIBLE (Foreground Service)
  500:          SERVICE (백그라운드 서비스)
  700:          PREVIOUS (직전 앱)
  900~999:      CACHED (캐시, 가장 먼저 종료)

AMS → LMKD 협조:
  AMS: updateOomAdjLocked → /proc/<pid>/oom_score_adj 기록
  LMKD: PSI/memcg 감시 → oom_score_adj 높은 순으로 종료

백그라운드 앱 생존 규칙:
  - 바인딩된 서비스 있으면 adj 상속 (낮아짐)
  - Foreground Service로 adj 200 유지 가능
  - 캐시 상태면 메모리 압박 시 언제든 죽을 수 있음
```

---

## 🤔 생각해볼 문제

**Q1.** 앱이 `bindService()`로 다른 앱의 서비스에 바인딩하면 피바인딩 앱의 `oom_adj`가 낮아진다. 이를 악용해 백그라운드에서 오래 살아남으려는 앱이 있다면 어떻게 방지할 수 있는가?

**Q2.** `CACHED_APP_MAX_ADJ(999)`에 있는 프로세스가 죽지 않고 오래 살아있는 상황은 어떤 경우인가? 이것이 사용자 경험에 어떤 영향을 주는가?

**Q3.** Foreground Service를 실행해도 `oom_adj = 200(PERCEPTIBLE_APP_ADJ)`이기 때문에 극심한 메모리 압박 시 종료될 수 있다고 했다. 그렇다면 "절대 죽지 않아야 하는 앱"은 안드로이드에서 어떻게 구현하는가?

> 💡 **해설**
>
> **Q1.** Android는 이미 이 남용을 제한하고 있다. 바인딩에 의한 adj 상속은 바인딩이 유효한 동안만 유지된다. 포어그라운드 앱이 백그라운드로 가면 그 앱에 바인딩된 서비스의 adj도 올라간다. 또한 Android 8+ 백그라운드 서비스 제한으로 백그라운드 앱이 startService로 서비스를 시작하는 것 자체가 제한된다. `JobScheduler`를 통해야 하는 규칙이 이 남용을 구조적으로 방지한다. 그럼에도 일부 앱이 불필요한 Foreground Service를 띄우는 형태의 남용은 Android 12+에서 Foreground Service 시작 조건을 강화하며 더 제한하고 있다.
>
> **Q2.** 메모리 여유가 충분하면 CACHED 프로세스도 죽이지 않는다. 플래그십 기기처럼 RAM이 12GB~16GB인 경우, 백그라운드에서 10~20개 앱이 캐시 상태로 수 시간씩 살아있을 수 있다. 이는 사용자 경험 측면에서 긍정적이다. 오래 쓰던 앱을 다시 열면 콜드 스타트 없이 바로 웜 스타트로 돌아온다. 반대로 RAM이 3~4GB인 저사양 기기에서는 CACHED 프로세스가 몇 분 안에 종료돼 매번 콜드 스타트 경험을 한다. RAM 용량이 사용자 경험 체감에 직결되는 이유다.
>
> **Q3.** `persistent=true` 매니페스트 속성을 사용하면 `PERSISTENT_PROC_ADJ(-800)`로 설정돼 LMKD가 절대 종료하지 않는다. 그러나 이 속성은 시스템 앱(`android:sharedUserId="android.uid.system"`)에만 허용된다. 일반 앱은 이 속성을 사용해도 무시된다. 결론적으로 안드로이드 플랫폼에서 "절대 죽지 않는 앱"은 시스템 서비스 레벨에서만 가능하다. OEM이 번들한 시스템 앱이나 통신사 앱이 persistent=true를 쓰는 경우가 있으며, 이것이 OEM 기기에서 특정 앱이 절대 백그라운드에서 죽지 않는 이유다.

---

<div align="center">

**[⬅️ 이전: PackageManager와 WindowManager](./04-pms-and-wms.md)** | **[다음: 권한 시스템 ➡️](./06-permission-system.md)**

</div>
