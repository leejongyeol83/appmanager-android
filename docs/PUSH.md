# Push SDK 가이드 (Android)

FCM 기반 푸시 알림 수신, 디바이스 등록, 알림 설정, 수신/열람 확인, 메시지함 조회를 지원합니다.

## Firebase 설정

### 1. google-services.json 배치

Firebase Console에서 `google-services.json`을 다운로드하여 `app/` 디렉토리에 배치합니다.

### 2. Google Services 플러그인 추가

```kotlin
// 루트 build.gradle.kts
plugins {
    id("com.google.gms.google-services") version "4.4.0" apply false
}
```

### 3. Firebase 라이브러리 추가

```kotlin
// app/build.gradle.kts
plugins {
    id("com.google.gms.google-services")
}

dependencies {
    implementation(platform("com.google.firebase:firebase-bom:33.7.0"))
    implementation("com.google.firebase:firebase-messaging-ktx")
}
```

## AndroidManifest.xml 설정

### 알림 권한 + FCM 서비스

```xml
<manifest>
    <!-- 알림 권한 (Android 13+) -->
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <application>
        <!-- FCM 서비스 -->
        <service
            android:name="com.am.push.PushFirebaseMessagingService"
            android:exported="false">
            <intent-filter>
                <action android:name="com.google.firebase.MESSAGING_EVENT" />
            </intent-filter>
        </service>
    </application>
</manifest>
```

### Android 13+ 알림 권한 런타임 요청

Android 13(API 33) 이상에서는 알림 권한을 런타임에 요청해야 합니다.

```kotlin
import android.Manifest
import android.content.pm.PackageManager
import android.os.Build
import androidx.activity.result.contract.ActivityResultContracts
import androidx.core.content.ContextCompat

class MainActivity : AppCompatActivity() {

    private val notificationPermissionLauncher =
        registerForActivityResult(ActivityResultContracts.RequestPermission()) { granted ->
            if (granted) {
                // 권한 허용됨
            } else {
                // 권한 거부됨 — 설정 안내 등 처리
            }
        }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        requestNotificationPermission()
    }

    private fun requestNotificationPermission() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            if (ContextCompat.checkSelfPermission(this, Manifest.permission.POST_NOTIFICATIONS)
                != PackageManager.PERMISSION_GRANTED) {
                notificationPermissionLauncher.launch(Manifest.permission.POST_NOTIFICATIONS)
            }
        }
    }
}
```

## Quick Start

### 1. SDK 초기화 (Application.onCreate)

```kotlin
import com.am.core.AppManager
import com.am.core.AppManagerConfig
import com.am.core.LogLevel

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()

        AppManager.configure(this, AppManagerConfig(
            apiKey = "pk_your_api_key",
            serverUrl = "https://your-platform.com",
            logLevel = LogLevel.DEBUG
        ))
    }
}
```

### 2. FCM 토큰 등록 + 디바이스 등록

```kotlin
import com.am.core.AppManager
import com.am.push.pushSDK
import com.google.firebase.messaging.FirebaseMessaging

// FCM 토큰 설정 + 디바이스 등록
FirebaseMessaging.getInstance().token.addOnSuccessListener { token ->
    AppManager.pushSDK.setDeviceToken(token)
    AppManager.pushSDK.register()  // 비회원(UUID)으로 등록
}

// 로그인 후 회원으로 전환
fun onLoginSuccess(userId: String) {
    AppManager.pushSDK.register(userId)
}
```

### 3. 푸시 핸들러 등록 + 알림 탭 처리 (Activity)

```kotlin
import com.am.core.AppManager
import com.am.push.pushSDK
import com.am.push.PushMessage

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // 푸시 알림 탭 핸들러 등록
        AppManager.pushSDK.setPushHandler { message ->
            handlePushMessage(message)
        }

        // Intent에서 푸시 데이터 추출 + 열람 확인
        AppManager.pushSDK.handleIntent(intent)
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        AppManager.pushSDK.handleIntent(intent)
    }

    private fun handlePushMessage(message: PushMessage) {
        // actionType에 따라 동작 분기
        val actionType = message.data?.get("actionType")?.toString() ?: "0"
        when (actionType) {
            "0" -> { /* 없음 (기본) — 앱 홈 표시 */ }
            "1" -> {
                // 웹 URL 이동
                val webUrl = message.data?.get("webUrl")?.toString()
                webUrl?.let { startActivity(Intent(Intent.ACTION_VIEW, Uri.parse(it))) }
            }
            "2" -> {
                // 앱 화면 이동
                val menuId = message.data?.get("menuId")?.toString()
                // 앱 내 화면 이동 처리
            }
            "3" -> {
                // 팝업
                val popupImgUrl = message.data?.get("popupImgUrl")?.toString()
                val popupUrl = message.data?.get("popupUrl")?.toString()
                // 팝업 표시 처리
            }
        }
    }
}
```

## setPushHandler + handleIntent 패턴

`setPushHandler`로 핸들러를 등록하고, `handleIntent`로 알림 탭 Intent를 처리하는 패턴입니다.

- `handleIntent(intent)`는 Intent에서 푸시 데이터를 추출하여 `PushMessage` 객체를 구성합니다
- 자동으로 열람 확인(`open`)을 전송합니다
- 구성된 `PushMessage`를 등록된 `setPushHandler`의 핸들러로 전달합니다
- `onCreate`와 `onNewIntent` 양쪽 모두에서 호출해야 합니다

```kotlin
// 이전 방식 (수동 extras 파싱)
val messageId = intent.getStringExtra("push_message_id") ?: return
pushSDK.open(messageId)
val actionType = intent.getStringExtra("push_actionType") ?: "0"
// ...수동 분기

// 새로운 방식 (setPushHandler + handleIntent)
AppManager.pushSDK.setPushHandler { message ->
    // PushMessage 객체로 깔끔하게 처리
    val actionType = message.data?.get("actionType")?.toString() ?: "0"
    // ...
}
AppManager.pushSDK.handleIntent(intent)  // 자동 열람 확인 + 핸들러 호출
```

## PushFirebaseMessagingService 커스터마이징

`PushFirebaseMessagingService`를 상속하여 알림 UI와 동작을 커스터마이징할 수 있습니다.

### buildNotification 오버라이드

```kotlin
class MyPushService : PushFirebaseMessagingService() {
    override fun buildNotification(message: PushMessage): NotificationCompat.Builder {
        return super.buildNotification(message)
            .setSmallIcon(R.drawable.ic_notification)
            .setColor(ContextCompat.getColor(this, R.color.primary))
    }
}
```

### getContentIntent 오버라이드

알림 클릭 시 실행할 Intent를 커스터마이징합니다. actionType 등의 동작 정보를 Intent extras에 전달할 때 사용합니다.

```kotlin
class MyPushService : PushFirebaseMessagingService() {
    override fun getContentIntent(message: PushMessage): PendingIntent {
        val intent = Intent(this, MainActivity::class.java)
        intent.putExtra(EXTRA_MESSAGE_ID, message.messageId)
        message.data?.let { data ->
            intent.putExtra("push_actionType", data["actionType"]?.toString() ?: "0")
            intent.putExtra("push_webUrl", data["webUrl"]?.toString())
            intent.putExtra("push_menuId", data["menuId"]?.toString())
            intent.putExtra("push_popupImgUrl", data["popupImgUrl"]?.toString())
            intent.putExtra("push_popupUrl", data["popupUrl"]?.toString())
        }
        intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP or Intent.FLAG_ACTIVITY_SINGLE_TOP)
        return PendingIntent.getActivity(
            this, message.messageId.hashCode(), intent,
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
        )
    }
}
```

### onNewToken 오버라이드

FCM 토큰 갱신 시 추가 처리가 필요할 때 사용합니다. 기본 구현에서 `setDeviceToken` + `register`를 자동 호출합니다.

```kotlin
class MyPushService : PushFirebaseMessagingService() {
    override fun onNewToken(token: String) {
        super.onNewToken(token)  // 기본 동작 유지
        // 추가 처리 (서버에 토큰 동기화 등)
    }
}
```

### AndroidManifest.xml 등록 (커스텀 서비스)

오버라이드한 경우 SDK의 기본 서비스 대신 커스텀 서비스를 등록합니다.

```xml
<service
    android:name=".MyPushService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>
```

## actionType 동작 분기

| 값 | 동작 | 관련 필드 |
|----|------|-----------|
| `"0"` | 없음 (기본) | - |
| `"1"` | 웹 URL 이동 | `webUrl` |
| `"2"` | 앱 화면 이동 | `menuId` |
| `"3"` | 팝업 | `popupImgUrl`, `popupUrl` (선택) |

## Intro/Splash 화면에서 Main으로 extras 전달

대부분의 앱은 런처 Activity가 `IntroActivity`(Splash)이고, 실제 푸시 처리는 `MainActivity`에서 합니다. 앱이 완전히 꺼진 상태(Cold Start)에서 알림을 클릭하면 `IntroActivity`가 열리므로, Intent extras를 Main으로 전달해야 합니다.

### 방법 1: Intro에서 extras 전달 (권장)

```kotlin
// IntroActivity.kt
class IntroActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // 초기화 로직 (스플래시 등) ...

        val mainIntent = Intent(this, MainActivity::class.java)
        // 푸시 알림으로 진입한 경우 extras 전달
        intent.extras?.let { mainIntent.putExtras(it) }
        startActivity(mainIntent)
        finish()
    }
}
```

### 방법 2: getContentIntent()에서 MainActivity 직접 지정

```kotlin
class MyPushService : PushFirebaseMessagingService() {
    override fun getContentIntent(message: PushMessage): PendingIntent {
        val intent = Intent(this, MainActivity::class.java)
        intent.putExtra(EXTRA_MESSAGE_ID, message.messageId)
        intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP or Intent.FLAG_ACTIVITY_SINGLE_TOP)
        return PendingIntent.getActivity(
            this, message.messageId.hashCode(), intent,
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
        )
    }
}
```

방법 1은 Intro의 초기화 로직(로그인 체크 등)을 거치므로 안전합니다. 방법 2는 Intro를 건너뛰므로 초기화가 보장되는 경우에만 사용하세요.

## launchMode 설정

Intro -> Main 구조에서 푸시 클릭 시 MainActivity가 중복 생성되는 문제를 방지합니다.

```xml
<activity
    android:name=".MainActivity"
    android:launchMode="singleTask" />
```

| launchMode | 동작 |
|------------|------|
| `singleTask` | 기존 인스턴스 재사용, `onNewIntent()`로 데이터 전달 (권장) |
| `singleTop` | 최상단에 있을 때만 재사용, 백스택에 있으면 새로 생성 |
| (미설정) | 항상 새 인스턴스 생성 -- 중복 문제 발생 |

`singleTask` 설정 시 반드시 `onNewIntent()`에서도 `handleIntent(intent)`를 호출해야 합니다.

## FCM Payload 구조

서버에서 전송하는 FCM data payload:

```json
{
  "appPush": "{\"messageId\":\"uuid\",\"title\":\"제목\",\"body\":\"내용\",\"imageUrl\":\"https://...\",\"actionType\":\"0\"}"
}
```

`appPush` 키에 JSON 문자열로 페이로드가 전달되며, SDK가 자동으로 파싱하여 `PushMessage` 객체를 생성합니다.

## PushMessage

| Property | Type | 설명 |
|----------|------|------|
| `messageId` | `String` | 메시지 고유 ID |
| `title` | `String?` | 알림 제목 |
| `body` | `String?` | 알림 본문 |
| `imageUrl` | `String?` | 알림 이미지 URL |
| `data` | `Map<String, Any>?` | 추가 데이터 (actionType, webUrl, menuId, popupImgUrl, popupUrl 등) |
| `messageType` | `String?` | 메시지 유형 코드 |
| `status` | `String?` | 메시지 상태 (인박스 조회 시) |
| `sentAt` | `String?` | 발송 시간 (인박스 조회 시) |
| `openedAt` | `String?` | 열람 시간 (인박스 조회 시) |

## 미확인 메시지 자동 복구

FCM 수신 확인 전송이 실패하면 로컬에 저장했다가, 다음 `register()` 성공 시 자동으로 재전송합니다. 네트워크 불안정 환경에서도 수신 확인 누락을 방지합니다.

## API

### 초기화

| 메서드 | 설명 |
|--------|------|
| `AppManager.pushSDK.setDeviceToken(token)` | FCM 토큰 설정 |
| `AppManager.pushSDK.register(userId?)` | 디바이스 등록 (userId 없으면 UUID) |

### 푸시 핸들러

| 메서드 | 설명 |
|--------|------|
| `AppManager.pushSDK.setPushHandler(handler)` | 푸시 알림 탭 핸들러 등록 |
| `AppManager.pushSDK.handleIntent(intent)` | 알림 탭 Intent 처리 + 열람 확인 + 핸들러 호출 |

### 알림 설정

| 메서드 | 설명 |
|--------|------|
| `AppManager.pushSDK.setAllowPush(allow)` | 전체 푸시 수신 on/off |
| `AppManager.pushSDK.setDND(enabled, startTime?, endTime?)` | 방해금지 설정/해제 |
| `AppManager.pushSDK.setAllowType(messageTypeCode, enabled)` | 메시지 유형별 수신 허용/거부 |

### 수신/열람 확인

| 메서드 | 설명 |
|--------|------|
| `AppManager.pushSDK.sendReceiveConfirm(data)` | 수신 확인 (FCM 서비스에서 자동 호출) |
| `AppManager.pushSDK.open(messageId)` | 메시지 열람 확인 |
| `AppManager.pushSDK.openAll()` | 전체 메시지 열람 처리 |

### 메시지함/뱃지

| 메서드 | 설명 |
|--------|------|
| `AppManager.pushSDK.getInbox(page, size, callback)` | 메시지함 조회 (페이지네이션) |
| `AppManager.pushSDK.getMessageDetail(messageId, callback)` | 메시지 상세 조회 |
| `AppManager.pushSDK.getBadgeCount(callback)` | 미열람 메시지 수 조회 |

### 계정

| 메서드 | 설명 |
|--------|------|
| `AppManager.pushSDK.logout(disablePush?)` | 로그아웃 (UUID로 복원) |
| `AppManager.pushSDK.getUserId()` | 저장된 userId 조회 |
| `AppManager.pushSDK.getDeviceId()` | 디바이스 UUID 조회 |
| `AppManager.pushSDK.isConfigured` | 초기화 완료 여부 |
