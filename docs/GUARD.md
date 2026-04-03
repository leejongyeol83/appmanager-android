# Guard SDK 가이드 (Android)

루팅, 에뮬레이터, 디버거, 무결성, 서명, 후킹, USB 디버그, VPN, 화면 캡처 등 9종 보안 위협을 탐지합니다.

## Quick Start

### 1. SDK 초기화 (Application.onCreate)

```kotlin
import com.am.core.AppManager
import com.am.core.AppManagerConfig
import com.am.core.GuardOptions
import com.am.core.LogLevel

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()

        AppManager.configure(this, AppManagerConfig(
            apiKey = "pk_your_api_key",
            serverUrl = "https://your-platform.com",
            logLevel = LogLevel.DEBUG,
            guard = GuardOptions(
                enableRootDetection = true,
                enableEmulatorDetection = true,
                enableDebuggerDetection = true,
                detectionInterval = 60_000
            )
        ))
    }
}
```

### 2. Guard 초기화 + 콜백 등록 + 탐지 시작 (Activity)

```kotlin
import com.am.core.AppManager
import com.am.core.SdkError
import com.am.guard.guardSDK
import com.am.guard.GuardCallback
import com.am.guard.PolicySource
import com.am.guard.detection.DetectAction
import com.am.guard.detection.DetectionResult

class MainActivity : AppCompatActivity(), GuardCallback {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // 서버 정책 수신 + 콜백 등록
        AppManager.guardSDK.initialize(callback = this)
    }

    // ── GuardCallback 구현 ──

    override fun onReady(policySource: PolicySource) {
        // 서버 정책 적용 완료 (또는 캐시/기본 정책 폴백)
        // policySource: SERVER, CACHED, CONFIG
        Log.d("Guard", "정책 준비 완료: $policySource")

        // onReady 후 탐지 시작 (권장)
        AppManager.guardSDK.startDetection()
    }

    override fun onDetection(result: DetectionResult) {
        // 개별 탐지 결과
        if (result.detected) {
            Log.w("Guard", "위협 탐지: ${result.type} (${result.details})")
        }
    }

    override fun onDetectionBatch(results: List<DetectionResult>, action: DetectAction) {
        // 탐지 사이클 완료 — 전체 결과 + 정책 액션
        when (action) {
            DetectAction.BLOCK -> { /* 앱 종료 또는 기능 제한 */ }
            DetectAction.WARN  -> { /* 사용자에게 경고 표시 */ }
            DetectAction.LOG   -> { /* 로깅만 */ }
            DetectAction.NONE  -> { /* 무시 */ }
        }
    }

    override fun onError(error: SdkError) {
        Log.e("Guard", "Guard 에러: $error")
    }
}
```

## initialize()와 startDetection() 관계

### initialize(callback) 호출하는 경우 (권장)

서버에서 보안 정책 + 동적 시그니처를 받아와 적용합니다. 완료 후 `onReady()` 콜백이 호출됩니다.

```kotlin
AppManager.guardSDK.initialize(callback = this)
// onReady() 콜백에서 startDetection() 호출
```

### initialize() 없이 startDetection() 호출하는 경우

서버 정책 수신 없이 GuardOptions 또는 캐시된 정책 기반으로 즉시 탐지를 시작합니다.

```kotlin
// 서버 연결 없이 로컬 정책으로 바로 탐지
AppManager.guardSDK.startDetection()
```

### initialize() 후 바로 startDetection() 호출

서버 정책 수신 전이라도 현재 적용된 정책(GuardOptions/캐시)으로 탐지를 시작하며, 서버 정책이 도착하면 자동으로 반영됩니다.

```kotlin
AppManager.guardSDK.initialize(callback = this)
AppManager.guardSDK.startDetection()  // 즉시 시작, 서버 정책 도착 시 자동 반영
```

## 정책 우선순위

서버 정책이 가장 높은 우선순위를 가지며, 서버 연결 실패 시 캐시 또는 GuardOptions 기반 기본 정책으로 폴백합니다.

```
서버 정책 (SERVER)  >  캐시된 정책 (CACHED)  >  GuardOptions (CONFIG)  >  기본값
```

서버 연결 실패 시에도 `onReady()`는 항상 호출되며, `policySource` 파라미터로 현재 적용된 정책 출처를 확인할 수 있습니다.

## 초기화 2단계

### Phase 1: 로컬 초기화

`initialize()` 또는 `startDetection()` 호출 시 자동 실행됩니다.

- 9종 탐지기 등록
- GuardOptions 기반 초기 정책 적용
- 캐시된 정책이 있으면 덮어쓰기
- `isInitialized = true`
- `startDetection()` 호출 가능

### Phase 2: 서버 정책 수신

`initialize()` 호출 시에만 실행됩니다.

- 서버에서 보안 정책 + 동적 시그니처 수신
- 서버 정책 적용 + 캐시 저장
- `isReady = true`
- `onReady()` 콜백 호출
- 서버 실패 시에도 캐시/기본 정책으로 폴백하여 `onReady()` 호출

## GuardCallback 인터페이스

| 메서드 | 설명 |
|--------|------|
| `onReady(policySource)` | 정책 적용 완료 시 1회 호출. `PolicySource`로 출처 확인 |
| `onDetection(result)` | 개별 탐지 결과. `DetectionResult`에 탐지 유형, 신뢰도, 상세 정보 포함 |
| `onDetectionBatch(results, action)` | 탐지 사이클 완료 시 전체 결과 + 정책 액션 전달 |
| `onError(error)` | SDK 내부 에러 발생 시 호출 |

### PolicySource

| 값 | 설명 |
|----|------|
| `CONFIG` | GuardOptions 기본값만 적용 |
| `CACHED` | 캐시된 서버 정책 적용 |
| `SERVER` | 서버에서 새로 수신한 정책 적용 |

### DetectAction

| 값 | 설명 |
|----|------|
| `BLOCK` | 앱 종료 또는 기능 제한 권장 |
| `WARN` | 사용자에게 경고 표시 |
| `LOG` | 로깅만 (기본) |
| `NONE` | 무시 |

## Detection Types (9종)

| Type | 설명 | 상세 |
|------|------|------|
| `ROOT` | 루팅 탐지 | su 바이너리, Magisk, SuperSU 등 |
| `EMULATOR` | 에뮬레이터 탐지 | Build 속성 검사 |
| `DEBUGGER` | 디버거 연결 탐지 | TracerPid, isDebuggerConnected |
| `INTEGRITY` | 바이너리 무결성 검증 | APK 해시 검사 |
| `SIGNATURE` | 코드 서명 인증서 검증 | 서명 해시 비교 |
| `HOOKING` | 후킹 프레임워크 탐지 | Frida, Xposed, /proc/self/maps |
| `USB_DEBUG` | USB 디버그 활성화 탐지 | ADB 설정 확인 |
| `VPN` | VPN 연결 탐지 | NetworkCapabilities 검사 |
| `SCREEN_CAPTURE` | 화면 캡처 차단 | FLAG_SECURE 적용 |

## GuardOptions

`AppManagerConfig`의 `guard` 파라미터로 전달합니다.

```kotlin
AppManagerConfig(
    apiKey = "pk_your_api_key",
    serverUrl = "https://your-platform.com",
    guard = GuardOptions(
        enableRootDetection = true,
        enableEmulatorDetection = true,
        enableDebuggerDetection = true,
        enableIntegrityCheck = true,
        enableSignatureCheck = true,
        enableHookingDetection = true,
        enableUsbDebugDetection = true,
        enableVpnDetection = true,
        enableScreenCaptureBlock = true,
        detectionInterval = 60_000
    )
)
```

| 옵션 | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| `enableRootDetection` | `Boolean` | `false` | 루팅 탐지 |
| `enableEmulatorDetection` | `Boolean` | `false` | 에뮬레이터 탐지 |
| `enableDebuggerDetection` | `Boolean` | `false` | 디버거 탐지 |
| `enableIntegrityCheck` | `Boolean` | `false` | 무결성 검사 |
| `enableSignatureCheck` | `Boolean` | `false` | 서명 검사 |
| `enableHookingDetection` | `Boolean` | `false` | Hooking 탐지 |
| `enableUsbDebugDetection` | `Boolean` | `false` | USB 디버그 탐지 |
| `enableVpnDetection` | `Boolean` | `false` | VPN 탐지 |
| `enableScreenCaptureBlock` | `Boolean` | `false` | 화면 캡처 차단 |
| `detectionInterval` | `Long` | `60_000` | 탐지 주기 (밀리초) |

> GuardOptions는 서버 정책 수신 전 기본 정책으로 사용됩니다. 서버 정책이 도착하면 서버 설정으로 덮어씌워집니다.

## API

| 메서드 | 설명 |
|--------|------|
| `AppManager.guardSDK.initialize(callback)` | Guard 초기화 + 서버 정책 수신 |
| `AppManager.guardSDK.setCallback(callback)` | 콜백 등록/변경 |
| `AppManager.guardSDK.startDetection()` | 주기적 탐지 시작 |
| `AppManager.guardSDK.stopDetection()` | 탐지 중지 (Guard 상태 유지) |
| `AppManager.guardSDK.runDetection()` | 수동 1회 탐지 |
| `AppManager.guardSDK.stop()` | 완전 종료 및 리소스 해제 |
| `AppManager.guardSDK.isInitialized` | 로컬 초기화 완료 여부 |
| `AppManager.guardSDK.isReady` | 서버 정책 적용 완료 여부 |
| `AppManager.guardSDK.policySource` | 현재 적용된 정책 출처 |
| `AppManager.guardSDK.isDetecting` | 탐지 실행 중 여부 |
