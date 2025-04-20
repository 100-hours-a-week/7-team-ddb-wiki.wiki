## 목차
> - [🧠 장소 키워드 추출 API 명세서](#🧠-장소-키워드-추출-API-명세서)
>   - [🔗 엔드포인트](##🔗-엔드포인트)
>   - [📥 요청 (Request)](##-📥-요청-(Request))
>   - [📤 응답 (Response)](##-📤-응답-(Response))
>   - [🔌 전체 서비스 흐름에서의 API 역할](##-🔌-전체-서비스-흐름에서의-API-역할)
>   - [🧪 테스트 호출 예시](##🧪-테스트-호출-예시)
> - [📍 장소 추천 API 명세서](#📍-장소-추천-API-명세서)
>   - [🔗 엔드포인트](##🔗-엔드포인트)
>   - [📥 요청 (Request)](##-📥-요청-(Request))
>   - [📤 응답 (Response)](##-📤-응답-(Response))
>   - [🔌 전체 서비스 흐름에서의 API 역할](##-🔌-전체-서비스-흐름에서의-API-역할)
>   - [🧪 테스트 호출 예시](##🧪-테스트-호출-예시)

# 🧠 장소 키워드 추출 API 명세서

## 🔗 엔드포인트

| Method | Endpoint         | 설명                                 |
|--------|------------------|--------------------------------------|
| POST   | `keyword/extract` | 장소 정보 데이터로부터 키워드 및 소개 문장 추출 |

## 📥 요청 (Request)

- **Content-Type**: `application/json`

- **Body 예시**:
```json
{
  "placeId": "12345",
  "category": "음식점 > 한식 > 해물,생선 > 회",
  "placeName": "영덕강구항",
  "originKey": "예약가능, 배달가능, 포장가능, 와이파이, 주차가능",
  "menus": [
    { "menu": "참가자미", "price": "75,000원" },
    { "menu": "통문어", "price": "70,000원" },
    { "menu": "통골뱅이", "price": "70,000원" },
    { "menu": "문어+골뱅이", "price": "75,000원" }
  ],
  "reviews": [
    "최고의 맛집. 문어골뱅이 짱",
    "최고의 맛집. 문어골뱅이 짱",
    "최고의 맛집. 문어골뱅이 짱",
    "최고의 맛집. 문어골뱅이 짱"
  ]
}
```

- **파라미터 설명**:

| 필드명      | 타입             | 필수 여부 | 설명 |
|-------------|------------------|-----------|------|
| `placeId`   | String           | ✅        | 장소의 고유 ID |
| `category`  | String           | ✅        | 카테고리 정보 (예: 음식점 > 한식 > 회) |
| `placeName` | String           | ✅        | 장소명 |
| `originKey` | String           | ❌        | 예약/주차/와이파이 등 부가 정보 (쉼표로 구분) |
| `menus`     | List of Object   | ❌        | 메뉴 이름 및 가격 리스트<br>예: `{ "menu": "통문어", "price": "70,000원" }` |
| `reviews`   | List of String   | ❌        | 리뷰 문장 리스트 (자연어 텍스트) |

## 📤 응답 (Response)

#### ✅ 200 OK
```json
{
  "place_id": "12345",
  "keywords": ["회", "해물", "한식", "맛집", "주차", "포장", "예약", "와이파이", "회식", "바다향", "신선함"],
  "introduction": "신선한 회와 해산물, 편의시설까지 완비된 회식 맛집 '영덕강구항'에서 바다의 맛을 즐겨보세요!"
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

## 🔌 전체 서비스 흐름에서의 API 역할

이 API는 장소에 대한 상세 정보를 입력받아,  
**장소의 특징을 대표하는 키워드**와 **자연어 소개 문장**을 자동으로 생성합니다.

생성된 키워드는 추천 시스템이나 검색 필터에 사용될 수 있고,  
소개 문장은 UI에 노출하여 사용자의 이해를 돕거나 콘텐츠를 보완하는 데 활용됩니다.

```mermaid
sequenceDiagram
    participant Backoffice
    participant Backend
    participant AI_Server

    Backoffice->>Backend: 장소 정보 등록 or 수정
    Backend->>AI_Server: POST /keyword/extract
    AI_Server-->>Backend: 키워드 & 소개 문장 생성
    Backend-->>Backoffice: 키워드 및 요약 저장 or 표시
```

## 🧪 테스트 호출 예시
- 실제 테스트 후 변경 예정

**요청 예시**
```bash
curl -X POST http://yourdomain.com/keyword/extract \
  -H "Content-Type: application/json" \
  -d '{
    "placeId": "12345",
    "category": "음식점 > 한식 > 해물,생선 > 회",
    "placeName": "영덕강구항",
    "originKey": "예약가능, 배달가능, 포장가능, 와이파이, 주차가능",
    "menus": [
      { "menu": "참가자미", "price": "75,000원" },
      { "menu": "통문어", "price": "70,000원" },
      { "menu": "통골뱅이", "price": "70,000원" },
      { "menu": "문어+골뱅이", "price": "75,000원" }
    ],
    "reviews": [
      "최고의 맛집. 문어골뱅이 짱",
      "최고의 맛집. 문어골뱅이 짱",
      "최고의 맛집. 문어골뱅이 짱",
      "최고의 맛집. 문어골뱅이 짱"
    ]
  }'
```

**응답 예시**
```json
{
  "place_id": "12345",
  "keywords": ["회", "해물", "한식", "맛집", "주차", "포장", "예약", "와이파이", "회식", "바다향", "신선함"],
  "introduction": "신선한 회와 해산물, 편의시설까지 완비된 회식 맛집 '영덕강구항'에서 바다의 맛을 즐겨보세요!"
}
```
---




# 📍 장소 추천 API 명세서

## 🔗 엔드포인트

| Method | Endpoint            | 설명                     |
|--------|---------------------|--------------------------|
| POST   | `keyword/search`  | 사용자 쿼리를 기반으로 유사 키워드 리스트 반환 |


## 📥 요청 (Request)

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



## 📤 응답 (Response)

#### ✅ 200 OK
- **의미**: 유사 키워드 추출 성공
- **예시**:
```json
{
    "time": {"day": "금", "hour": 19},
    "data": [
        {"keyword_id": 21, "similarity_score": 0.92},
        {"keyword_id": 36, "similarity_score": 0.86},
        {"keyword_id": 16, "similarity_score": 0.87},
        {"keyword_id": 41, "similarity_score": 0.93},
        {"keyword_id": 12, "similarity_score": 0.91}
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

이 API는 사용자의 자연어 쿼리를 기반으로, AI 추천 시스템과 백엔드 서버 간의 연동을 통해 **개인화된 장소 추천을 위한 핵심 키워드**를 생성하고 반환하는 핵심 역할을 수행합니다.

- 사용자의 쿼리는 먼저 백엔드 서버로 전달되며,
- 백엔드는 이를 AI 서버에 전달하여 **시간, 유사 키워드 리스트**(time, keyword_id, score 등)을 받습니다.
- 받은 결과를 사용자 위치, 시간, 유사도, 필터 조건 등에 따라 정렬하거나 가공한 후,
- 최종적으로 프론트엔드에 전달합니다.

이렇게 API는 AI 모델과 서비스 로직을 연결하는 **중간 허브 역할**을 하며, 다양한 부가 로직(정렬, 필터링, 로그 저장 등)의 진입점으로 동작합니다.

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant AI_Server

    User->>Frontend: 자연어 쿼리 입력
    Frontend->>Backend: POST /keyword/search
    Backend->>AI_Server: 쿼리 전달
    AI_Server-->>Backend: 시간, 유사 키워드 리스트 (time, keyword_id, score 등)
    Backend-->>Frontend: 위치, 시간, 유사도 기반 정렬된 최종 장소 목록
    Frontend-->>User: 추천 결과 표시
```


## 🧪 테스트 호출 예시
- 실제 테스트 후 변경 예정

**요청 예시**
```bash
curl -X POST http://yourdomain.com/keyword/search \
  -H "Content-Type: application/json" \
  -d '{"userQuery": "내일 저녁에 예약 가능한 회식장소 알려줘, 메뉴는 해산물로"}'
```

**응답 예시**
```json
{
    "time": {"day": "금", "hour": 19},
    "data": [
        {"keyword_id": 21, "similarity_score": 0.92},
        {"keyword_id": 36, "similarity_score": 0.86},
        {"keyword_id": 16, "similarity_score": 0.87},
        {"keyword_id": 41, "similarity_score": 0.93},
        {"keyword_id": 12, "similarity_score": 0.91}
    ]
}
```
