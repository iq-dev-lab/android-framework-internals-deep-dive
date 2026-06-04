# AIDL — 인터페이스 정의에서 생성되는 Stub과 Proxy

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `.aidl` 파일을 작성하면 어떤 코드가 자동 생성되는가?
- `Stub`과 `Proxy`는 각각 누가 사용하는가?
- `transact()`와 `onTransact()`의 역할 분담은 어떻게 되는가?
- 마샬링(Parcel 직렬화)과 언마샬링(역직렬화) 코드는 어디 있는가?
- AIDL이 지원하는 타입과 지원하지 않는 타입의 기준은 무엇인가?

---

## 🔍 왜 이게 존재하는가

### AIDL 없이 Binder를 쓰면

Binder로 IPC를 구현하려면 클라이언트와 서비스가 같은 "프로토콜"을 공유해야 한다. 트랜잭션 코드 번호, 인자의 직렬화 순서, 반환값의 타입 — 이 모두를 수동으로 맞춰야 한다.

```java
// AIDL 없이 직접 구현한다면 (실제로는 이렇게 쓰지 않음)

// 서비스 측 — onTransact()
@Override
public boolean onTransact(int code, Parcel data, Parcel reply, int flags)
        throws RemoteException {
    switch (code) {
        case 1: {  // "1번이 getName()이다" - 두 프로그래머가 합의해야 함
            data.enforceInterface("com.example.IExample");
            String name = getName();
            reply.writeString(name);
            return true;
        }
        case 2: {  // "2번이 setName()이다"
            data.enforceInterface("com.example.IExample");
            String newName = data.readString();
            setName(newName);
            return true;
        }
    }
    return super.onTransact(code, data, reply, flags);
}

// 클라이언트 측 — transact()
Parcel data = Parcel.obtain();
Parcel reply = Parcel.obtain();
try {
    data.writeInterfaceToken("com.example.IExample");
    mRemote.transact(1, data, reply, 0);  // 1번이 getName()인지 기억해야
    String name = reply.readString();
} finally {
    data.recycle();
    reply.recycle();
}
```

이 코드의 문제는 명백하다. 트랜잭션 코드 번호가 문서화되지 않으면 혼란이 생기고, 인자 순서가 달라지면 조용히 잘못된 데이터를 읽는다. AIDL은 이 보일러플레이트를 완전히 자동화한다.

---

## 😱 잘못된 이해

### Before: AIDL은 "어려운 기능"이라 쓸 일이 없다

```
❌ 잘못된 이해
AIDL은 시스템 서비스 개발자들이나 쓰는 것
앱 개발자는 그냥 Retrofit이나 Room 쓰면 됨

✅ 실제
안드로이드의 모든 시스템 서비스 인터페이스는 AIDL로 정의됨
앱이 startActivity(), getSystemService() 등을 호출할 때
이미 AIDL 생성 코드를 통해 Binder로 통신 중
Bound Service를 다른 프로세스에 노출할 때도 AIDL 필요
```

### Before: `Stub.asInterface()`가 Stub 객체를 반환한다

```java
// ❌ 잘못된 이해
IExample stub = IExample.Stub.asInterface(iBinder);
// "stub"이라는 변수명 → Stub 인스턴스를 받는다고 생각

// ✅ 실제
// 같은 프로세스: 원래 Stub(서비스 구현체)을 반환
// 다른 프로세스: Proxy를 반환 (Stub이 아님!)
// 변수명과 무관하게, 앱 코드가 받는 것은 거의 항상 Proxy
IExample proxy = IExample.Stub.asInterface(iBinder);  // 실제론 Proxy
```

---

## ✨ 올바른 이해와 패턴

### AIDL 파일 하나가 생성하는 것

```java
// IExample.aidl (작성한 파일)
package com.example;

interface IExample {
    String getName();
    void setName(String name);
    int add(int a, int b);
}
```

이 파일을 빌드하면 `IExample.java`가 자동 생성된다. 그 안에는:

```
IExample.java
├── interface IExample extends android.os.IInterface  ← 인터페이스 정의
├── abstract class Stub extends Binder implements IExample  ← 서비스 측
│   ├── asInterface(IBinder) → IExample              ← 클라이언트용 팩토리
│   ├── asBinder() → IBinder
│   └── onTransact(code, data, reply, flags)         ← 역직렬화 + 디스패치
└── private class Proxy implements IExample          ← 클라이언트 측
    ├── getName() → transact() + Parcel 직렬화
    ├── setName() → transact() + Parcel 직렬화
    └── add() → transact() + Parcel 직렬화
```

---

## 🔬 내부 동작 원리

### 1. 생성된 Stub 코드 (서비스 측)

```java
// 자동 생성된 코드 (빌드 디렉토리에서 확인 가능)
// build/generated/aidl_source_output_dir/.../IExample.java

public interface IExample extends android.os.IInterface {

    public static abstract class Stub
            extends android.os.Binder
            implements com.example.IExample {

        private static final java.lang.String DESCRIPTOR =
                "com.example.IExample";

        // 트랜잭션 코드 상수 (AIDL 컴파일러가 자동 할당)
        static final int TRANSACTION_getName = IBinder.FIRST_CALL_TRANSACTION + 0;
        static final int TRANSACTION_setName = IBinder.FIRST_CALL_TRANSACTION + 1;
        static final int TRANSACTION_add     = IBinder.FIRST_CALL_TRANSACTION + 2;

        public Stub() {
            this.attachInterface(this, DESCRIPTOR);
        }

        // 클라이언트가 IBinder를 받아 인터페이스로 변환할 때 사용
        public static com.example.IExample asInterface(
                android.os.IBinder obj) {
            if (obj == null) return null;

            // 같은 프로세스이면 직접 반환 (IPC 없이)
            android.os.IInterface iin = obj.queryLocalInterface(DESCRIPTOR);
            if (iin instanceof com.example.IExample) {
                return (com.example.IExample) iin;
            }

            // 다른 프로세스이면 Proxy 생성
            return new com.example.IExample.Stub.Proxy(obj);
        }

        // 서비스 측: 드라이버에서 트랜잭션이 도착하면 이 메서드가 호출됨
        @Override
        public boolean onTransact(int code, android.os.Parcel data,
                                   android.os.Parcel reply, int flags)
                throws android.os.RemoteException {
            String descriptor = DESCRIPTOR;
            switch (code) {
                case TRANSACTION_getName: {
                    data.enforceInterface(descriptor); // 인터페이스 토큰 검증
                    // getName()은 인자 없음
                    java.lang.String result = this.getName(); // 실제 구현 호출
                    reply.writeNoException();
                    reply.writeString(result);      // 결과 직렬화
                    return true;
                }
                case TRANSACTION_setName: {
                    data.enforceInterface(descriptor);
                    java.lang.String name = data.readString(); // 인자 역직렬화
                    this.setName(name);              // 실제 구현 호출
                    reply.writeNoException();
                    // void이므로 결과 없음
                    return true;
                }
                case TRANSACTION_add: {
                    data.enforceInterface(descriptor);
                    int a = data.readInt();          // 인자 역직렬화
                    int b = data.readInt();
                    int result = this.add(a, b);    // 실제 구현 호출
                    reply.writeNoException();
                    reply.writeInt(result);          // 결과 직렬화
                    return true;
                }
                default: {
                    return super.onTransact(code, data, reply, flags);
                }
            }
        }
    }
```

### 2. 생성된 Proxy 코드 (클라이언트 측)

```java
        // Stub 내부 클래스로 생성됨
        private static class Proxy implements com.example.IExample {
            private android.os.IBinder mRemote;  // BpBinder (원격 핸들)

            Proxy(android.os.IBinder remote) {
                mRemote = remote;
            }

            @Override
            public java.lang.String getName()
                    throws android.os.RemoteException {
                android.os.Parcel _data = android.os.Parcel.obtain();
                android.os.Parcel _reply = android.os.Parcel.obtain();
                java.lang.String _result;
                try {
                    _data.writeInterfaceToken(DESCRIPTOR); // 인터페이스 토큰
                    // getName()은 인자 없음, 직렬화 없음
                    boolean _status = mRemote.transact(
                            Stub.TRANSACTION_getName,
                            _data,
                            _reply,
                            0);                          // 동기 호출
                    if (!_status) {
                        if (getDefaultImpl() != null) {
                            return getDefaultImpl().getName();
                        }
                    }
                    _reply.readException();              // 예외 전파
                    _result = _reply.readString();       // 결과 역직렬화
                } finally {
                    _reply.recycle();
                    _data.recycle();
                }
                return _result;
            }

            @Override
            public int add(int a, int b)
                    throws android.os.RemoteException {
                android.os.Parcel _data = android.os.Parcel.obtain();
                android.os.Parcel _reply = android.os.Parcel.obtain();
                int _result;
                try {
                    _data.writeInterfaceToken(DESCRIPTOR);
                    _data.writeInt(a);               // 인자 직렬화
                    _data.writeInt(b);               // 인자 직렬화
                    boolean _status = mRemote.transact(
                            Stub.TRANSACTION_add, _data, _reply, 0);
                    _reply.readException();
                    _result = _reply.readInt();       // 결과 역직렬화
                } finally {
                    _reply.recycle();
                    _data.recycle();
                }
                return _result;
            }
        }
    }  // end of IExample
```

### 3. transact()와 onTransact()의 흐름

```
클라이언트                         커널              서비스
IExample proxy = ...
proxy.getName()
  └─▶ Proxy.getName()
        writeInterfaceToken()
        mRemote.transact(1, data, reply, 0)
          └─▶ BpBinder.transact()
                └─▶ IPCThreadState.transact()
                      └─▶ ioctl(BINDER_WRITE_READ)
                                        │
                                        ▼
                                [Binder 드라이버]
                                트랜잭션 라우팅
                                신원 주입 (UID/PID)
                                1회 메모리 복사
                                        │
                                        ▼
                                        서비스 스레드 깨움
                                              │
                                              ▼
                                        IPCThreadState.executeCommand()
                                              └─▶ BBinder.transact()
                                                    └─▶ Stub.onTransact(1, ...)
                                                          enforceInterface()
                                                          getName() 호출
                                                          reply.writeString()
                                                    ◀── 반환
                                [드라이버 → 클라이언트 reply 전달]
        reply.readException()
        reply.readString()
        return result     ◀─────────────────────────────
```

### 4. AIDL 지원 타입

```java
// 기본 타입: 직접 지원
boolean, byte, char, short, int, long, float, double
String, CharSequence

// Parcelable: writeParcelable/readParcelable 사용
// (implements Parcelable을 구현한 클래스)
Rect, Point, Intent, Bundle, PersistableBundle, etc.

// 리스트: List<T>, T[]
// → T가 Parcelable이어야 함

// 다른 AIDL 인터페이스: IBinder로 전달
// → 다른 서비스에 대한 참조를 주고받을 수 있음

// 방향성 한정자 (in/out/inout)
void processData(in byte[] input, out byte[] output);
//  in:    클라이언트 → 서비스 (단방향)
//  out:   서비스 → 클라이언트 (결과 채워서 반환)
//  inout: 양방향

// oneway: 비동기 (응답 없음)
interface ICallback {
    oneway void onResult(int code, String message);
}
```

---

## 💻 실험으로 확인하기

```bash
# 빌드 후 생성된 AIDL 파일 위치 확인
find app/build -name "*.java" -path "*/aidl*"
# 또는
find app/build -name "IExample.java"

# AOSP의 실제 AIDL 파일들
# frameworks/base/core/java/android/app/IActivityManager.aidl
# frameworks/base/core/java/android/content/pm/IPackageManager.aidl
# frameworks/base/core/java/android/view/IWindowManager.aidl

# AMS AIDL에서 실제 트랜잭션 코드 확인 (AOSP 소스)
# IActivityManager.aidl → 빌드 시 IActivityManager.java 생성
# TRANSACTION_startActivity 등의 값 확인 가능

# Binder 트랜잭션 코드로 어느 메서드가 호출됐는지 추적
adb shell cat /sys/kernel/debug/binder/transactions
```

```java
// 직접 AIDL 서비스 구현 예시

// MyExampleService.java (서비스 구현체)
public class MyExampleService extends Service {
    private final IExample.Stub mBinder = new IExample.Stub() {
        @Override
        public String getName() { return "MyService"; }

        @Override
        public void setName(String name) {
            // 보안 검사: 호출자 UID 확인
            int callerUid = Binder.getCallingUid();
            Log.d("IPC", "setName called by UID: " + callerUid);
        }

        @Override
        public int add(int a, int b) { return a + b; }
    };

    @Override
    public IBinder onBind(Intent intent) { return mBinder; }
}
```

---

## ⚡ 성능 임팩트

```
Parcel 직렬화 비용:
  writeInt():    ~10 ns (거의 무시)
  writeString(): ~100 ns ~ 1 μs (문자열 길이 비례)
  writeParcelable(복잡한 객체): ~5 ~ 50 μs

Parcel.obtain() / recycle() 주의:
  Parcel은 풀(pool)에서 재사용 → GC 압력 감소
  recycle() 빠뜨리면 매번 새 객체 → GC 빈도 증가

AIDL 생성 코드의 최적화:
  인자 없는 메서드: _data에 토큰만 씀 (최소 비용)
  Parcelable 대신 int/long 배열: 직렬화 비용 대폭 절감
  oneway: reply Parcel 생성 생략 → 클라이언트 대기 시간 0

큰 Parcel의 위험:
  Binder 버퍼 한계 ~1MB
  Bitmap, 긴 byte[] 전달 시 TransactionTooLargeException
  → AshmemMemoryFile 또는 FileDescriptor 사용으로 우회
```

---

## 🤔 트레이드오프

```
AIDL 사용의 장점:
  ✅ 타입 안전한 IPC (컴파일 타임 오류 검출)
  ✅ 보일러플레이트 자동 생성
  ✅ 버전 관리 지원 (AIDL 버전 어노테이션)
  ✅ oneway/in/out/inout 방향성 명시

AIDL 사용의 단점:
  ❌ Parcelable 구현 필요 (자동화되지 않음)
  ❌ 제네릭 타입 제한 (List<T>만 가능, Map 불가)
  ❌ 예외 전파 제한 (RuntimeException은 서비스를 죽임)
  ❌ null 전달 시 명시적 처리 필요

Messenger vs AIDL:
  Messenger: Handler 기반, 단방향, 직렬화 Message 객체 사용
    → 단순 메시지 전달에 적합, 동시 호출 불가 (큐 처리)
  AIDL:      직접 메서드 호출, 동시 다중 호출 가능
    → 복잡한 인터페이스, 동기 반환값이 필요할 때 적합

AIDL 대안 (Android 12+):
  Stable AIDL: ABI 안정화, NDK에서도 사용 가능
  Jetpack IPC / Binder over ContentProvider 패턴
```

---

## 📌 핵심 정리

```
AIDL의 역할
  .aidl 파일 → 빌드 시 Stub + Proxy 자바 코드 자동 생성

Stub (서비스 측)
  extends Binder, implements YourInterface
  onTransact(): 트랜잭션 코드 → 메서드 디스패치 + 역직렬화
  asInterface(): IBinder → YourInterface (로컬이면 직접, 원격이면 Proxy)

Proxy (클라이언트 측)
  implements YourInterface
  각 메서드: Parcel 직렬화 → transact() → reply 역직렬화

transact/onTransact 흐름
  Proxy.method() → writeParcel → transact()
    → BpBinder → ioctl → [드라이버] → 서비스 스레드
    → BBinder → Stub.onTransact() → readParcel → 실제 메서드 호출
    → reply 직렬화 → 역경로로 반환

AIDL 지원 타입
  기본형, String, Parcelable, List<Parcelable>, IBinder, oneway
```

---

## 🤔 생각해볼 문제

**Q1.** 서비스의 `onTransact()`에서 처리하지 않는 트랜잭션 코드(switch의 default 케이스)가 들어오면 어떻게 되는가?

**Q2.** `oneway void callback(int result)` 메서드를 정의했는데, 서비스 측에서 이 메서드를 호출할 때 클라이언트가 죽어있다면 어떤 일이 발생하는가?

**Q3.** AIDL 인터페이스에서 `Bitmap`을 직접 전달하려 한다면 어떤 문제가 생기고, 올바른 해결책은 무엇인가?

> 💡 **해설**
>
> **Q1.** `onTransact()` 기본 구현(`super.onTransact()`)이 호출된다. `BBinder.onTransact()`의 기본 구현은 `INTERFACE_TRANSACTION` 코드(인터페이스 디스크립터 요청)와 `DUMP_TRANSACTION`(dumpsys용)을 처리하고, 나머지는 `UNKNOWN_TRANSACTION`을 반환한다. 클라이언트 측에서는 `transact()`가 false를 반환하고, 생성 코드에서 `getDefaultImpl()`이 있으면 폴백 구현을 호출한다. 없으면 `RemoteException`이 던져질 수 있다. 이것이 AIDL 버전 관리에서 중요한 점이다. 새 메서드를 추가할 때 클라이언트 버전이 더 높으면 서버가 해당 트랜잭션을 모른다.
>
> **Q2.** `oneway` 호출은 클라이언트가 응답을 기다리지 않는 단방향 트랜잭션이다. 서비스가 이미 죽은(DeadBinder 상태) 클라이언트에 `oneway` 트랜잭션을 보내면 드라이버가 `DEAD_OBJECT`를 반환하고, 서비스 측에서 `RemoteException`(DeadObjectException)이 발생한다. 서비스는 이 예외를 잡아 해당 클라이언트 콜백을 등록 해제하는 처리를 해야 한다. `linkToDeath()`로 클라이언트 사망을 미리 감지하는 패턴을 쓰면 더 깔끔하게 처리된다.
>
> **Q3.** `Bitmap`은 `Parcelable`을 구현하므로 AIDL에서 선언은 되지만, 실제로는 문제가 심각하다. `Bitmap`을 `Parcel`로 직렬화하면 픽셀 데이터 전체가 Binder 트랜잭션 버퍼에 들어간다. 1080p 이미지 하나가 8MB를 넘어 `TransactionTooLargeException`이 발생한다. 올바른 해결책은 `Bitmap`을 `ashmem`(익명 공유 메모리)에 올리고 `FileDescriptor`만 AIDL로 전달하는 것이다. Android에서는 `Bitmap.createScaledBitmap()` 후 `SharedMemory` API(Android 8.1+)를 사용하거나, `Surface`/`SurfaceTexture`로 GPU 텍스처를 넘기는 방법이 권장된다.

---

<div align="center">

**[⬅️ 이전: Binder 아키텍처](./02-binder-architecture.md)** | **[다음: Binder 트랜잭션 ➡️](./04-binder-transaction.md)**

</div>
