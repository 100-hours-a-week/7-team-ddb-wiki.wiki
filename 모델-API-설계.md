## 목차
> - [1. 장소 추천 API 명세서](#place-recommend-api)
>   - [🔗 엔드포인트](#recommend-endpoint)
>   - [📥 요청 (Request)](#recommend-request)
>   - [📤 응답 (Response)](#recommend-response)
>   - [🔌 전체 서비스 흐름에서의 API 역할](#recommend-role)
>   - [🧪 테스트 호출 예시](#recommend-test)

<br/>

---

<br/>

# 1. 장소 추천 API 명세서 <a name="place-recommend-api"></a>

## 🔗 엔드포인트 <a name="recommend-endpoint"></a>

| Method | Endpoint            | 설명                     |
|--------|---------------------|--------------------------|
| POST   | `place/recommend`  | 사용자 쿼리를 기반으로 이용 시간, 추천 장소 리스트 반환 |

## 📥 요청 (Request) <a name="recommend-request"></a>

- **Content-Type**: `application/json`
- **Body** 예시:
```json
{
  "userQuery": "내일 저녁에 예약 가능한 회식장소 알려줘, 메뉴는 해산물로"
}
```

- **파라미터 설명**:

| 필드명     | 타입   | 필수 여부 | 설명                             |
|------------|--------|-----------|----------------------------------|
| userQuery  | String |    ✅     | 사용자의 장소 요청 자연어 입력값 |

## 📤 응답 (Response) <a name="recommend-response"></a>

#### ✅ 200 OK
```json
{
    "time": {"day": "금", "hour": 19},
    "data": [
        {"place_id": 21, "similarity_score": 0.92},
        {"place_id": 36, "similarity_score": 0.86},
        {"place_id": 16, "similarity_score": 0.87},
        {"place_id": 41, "similarity_score": 0.93},
        {"place_id": 12, "similarity_score": 0.91}
    ]
}
```

#### ❌ 400 Bad Request
```json
{
  "message": "invalid_request",
  "data": null
}
```

#### ❌ 500 Internal Server Error
```json
{
  "message": "internal_server_error",
  "data": null
}
```

## 🔌 전체 서비스 흐름에서의 API 역할 <a name="recommend-role"></a>

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant AI_Server

    User->>Frontend: 자연어 쿼리 입력
    Frontend->>Backend: POST /place/recommend
    Backend->>AI_Server: 쿼리 전달
    AI_Server-->>Backend: 시간, 추천 장소 리스트
    Backend-->>Frontend: 필터링된 결과 전달
    Frontend-->>User: 추천 결과 표시
```

## 🧪 테스트 호출 예시 <a name="recommend-test"></a>

```bash
curl -X POST http://yourdomain.com/place/recommend\
  -H "Content-Type: application/json" \
  -d '{"userQuery": "내일 저녁에 예약 가능한 회식장소 알려줘, 메뉴는 해산물로"}'
```
