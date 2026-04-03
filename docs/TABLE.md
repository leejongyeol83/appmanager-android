# Table 서비스 (Android)

서버에 등록된 커스텀 테이블 데이터를 조회한다. SDK는 **조회 전용**이며, 데이터 등록/수정/삭제는 대시보드에서 수행한다.

> Table은 core에 내장되어 있어 별도 모듈 import 없이 `appmanager-core`만으로 사용 가능하다.

## 사용법

### 코루틴 (suspend)

```kotlin
import com.am.core.AppManager
import com.am.core.ApiResult

lifecycleScope.launch {
    val result = AppManager.tableSDK.get("app_version")
    
    when (result) {
        is ApiResult.Success -> {
            val table = result.data
            Log.d("Table", "테이블: ${table.name}")
            Log.d("Table", "컬럼: ${table.columns}")  // [platform, version, force_update]
            
            for (row in table.rows) {
                val id = (row["id"] as? Double)?.toInt()  // 1
                val platform = row["platform"] as? String  // "android"
                val version = row["version"] as? String    // "1.0.1"
                Log.d("Table", "$id: $platform $version")
            }
        }
        is ApiResult.Error -> {
            Log.e("Table", "에러(${result.code}): ${result.message}")
        }
        is ApiResult.NetworkError -> {
            Log.e("Table", "네트워크 에러: ${result.exception.message}")
        }
    }
}
```

### 콜백 (메인 스레드)

```kotlin
AppManager.tableSDK.get("app_version") { result ->
    // 메인 스레드에서 실행 — UI 갱신 바로 가능
    when (result) {
        is ApiResult.Success -> {
            val table = result.data
            textView.text = table.rows.firstOrNull()?.get("version") as? String
        }
        is ApiResult.Error -> {
            showToast(result.message)
        }
        is ApiResult.NetworkError -> {
            showToast("네트워크 오류")
        }
    }
}
```

## API

### `tableSDK.get(tableName: String): ApiResult<TableResponse>` (suspend)

테이블 데이터를 비동기로 조회한다.

- **tableName**: 대시보드에서 생성한 테이블 이름 (예: `"app_version"`, `"notice"`)
- **Returns**: `ApiResult<TableResponse>`

### `tableSDK.get(tableName: String, callback: (ApiResult<TableResponse>) -> Unit)`

콜백 방식으로 조회한다. 콜백은 **메인 스레드**에서 실행된다.

## 응답 모델

### TableResponse

| 프로퍼티 | 타입 | 설명 |
|----------|------|------|
| `name` | `String` | 테이블 이름 |
| `columns` | `List<String>` | 컬럼 이름 목록 (순서 보장) |
| `rows` | `List<Map<String, Any>>` | Row 목록 (서버 JSON 그대로) |

### Row 접근

각 Row는 `Map<String, Any>`이며, 컬럼명을 키로 접근한다:

```kotlin
val row = table.rows[0]
val id = (row["id"] as? Double)?.toInt()  // Int — Row ID (Gson은 숫자를 Double로 파싱)
val platform = row["platform"] as? String  // String — 컬럼 값
val version = row["version"] as? String    // String — 컬럼 값
```

> **참고**: Gson은 JSON 숫자를 `Double`로 파싱하므로 `id` 접근 시 `.toInt()` 변환이 필요하다.

## 에러 처리

| 상황 | ApiResult | code |
|------|-----------|------|
| 정상 조회 | `Success(TableResponse)` | - |
| 테이블 없음 | `Error(404, "테이블을 찾을 수 없습니다")` | 404 |
| API Key 없음/유효하지 않음 | `Error(401, ...)` | 401 |
| 요청 초과 | `Error(429, ...)` | 429 |
| 네트워크 오류 | `NetworkError(Exception)` | - |

## 참고

- SDK는 조회 전용 (insert/update/delete 불가)
- 서버에서 Redis 캐싱 적용 (5분 TTL, 대시보드 변경 시 즉시 갱신)
- `columns` 목록으로 어떤 컬럼이 있는지 확인 가능
- 미입력 컬럼은 빈 문자열(`""`)로 내려옴
