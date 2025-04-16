## 📍 장소 추천 API 명세서

### 🔗 엔드포인트

| Method | Endpoint            | 설명                     |
|--------|---------------------|--------------------------|
| POST   | `/places/recommand`  | 사용자 쿼리를 기반으로 장소 추천 결과 반환 |


## 📥 요청 (Request)

- **Content-Type**: `application/json`
- **Body** 예시:
```json
{
  "userQuery": "주차 가능하고 커피가 맛있는 분위기 좋은 카페"
}
```

- **파라미터 설명**:

| 필드명     | 타입   | 필수 여부 | 설명                             |
|------------|--------|-----------|----------------------------------|
| userQuery  | String |    ✅     | 사용자의 장소 요청 자연어 입력값 |



## 📤 응답 (Response)

#### ✅ 200 OK
- **의미**: 장소 추천 성공
- **예시**:
```json
{
  "message": "recommand_success",
  "data": [
    {"place_id": 21, "similarity_score": 2.45},
    {"place_id": 36, "similarity_score": 2.33},
    {"place_id": 16, "similarity_score": 2.21},
    {"place_id": 41, "similarity_score": 1.79},
    {"place_id": 12, "similarity_score": 1.45}
  ]
}
```

#### ❌ 400 Bad Request
- **의미**: 요청 파라미터 오류
- **예시**:
```json
{
  "message": "invalid_request",
  "data": null
}
```

#### ❌ 500 Internal Server Error
- **의미**: 서버 내부 오류
- **예시**:
```json
{
  "message": "internal_server_error",
  "data": null
}
```


## 🧩 시스템 내 역할 및 연동 구조

이 API는 사용자의 자연어 쿼리를 기반으로, AI 추천 시스템과 백엔드 서버 간의 연동을 통해 **개인화된 장소 추천 결과**를 생성하고 반환하는 핵심 역할을 수행합니다.

- 사용자의 쿼리는 먼저 백엔드 서버로 전달되며,
- 백엔드는 이를 AI 서버에 전달하여 **유사도 기반 추천 장소 목록**(place_id, similarity_score 등)을 받습니다.
- 받은 결과를 사용자 위치, 필터 조건 등에 따라 정렬하거나 가공한 후,
- 최종적으로 프론트엔드에 전달합니다.

이렇게 API는 AI 모델과 서비스 로직을 연결하는 **중간 허브 역할**을 하며, 다양한 부가 로직(정렬, 필터링, 로그 저장 등)의 진입점으로 동작합니다.

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant AI_Server

    User->>Frontend: 자연어 쿼리 입력
    Frontend->>Backend: POST /places/recommand
    Backend->>AI_Server: 쿼리 전달
    AI_Server-->>Backend: 추천 장소 리스트 (place_id, score 등)
    Backend-->>Frontend: 위치 기반 정렬된 최종 장소 목록
    Frontend-->>User: 추천 결과 표시
```


## 🧪 테스트 호출 예시
- 실제 테스트 후 변경 예정

**요청 예시**
```bash
curl -X POST http://yourdomain.com/places/recommand \
  -H "Content-Type: application/json" \
  -d '{"userQuery": "주차 가능하고 커피가 맛있는 분위기 좋은 카페"}'
```

**응답 예시**
```json
{
  "message": "recommand_success",
  "data": [
    {"place_id": 21, "similarity_score": 2.45},
    {"place_id": 36, "similarity_score": 2.33}
  ]
}
```
