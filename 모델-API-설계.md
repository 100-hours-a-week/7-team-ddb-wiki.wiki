## 목차
> - [1. 장소 키워드 추출 API 명세서](#keyword-extract-api)
>   - [🔗 엔드포인트](#extract-endpoint)
>   - [📥 요청 (Request)](#extract-request)
>   - [📤 응답 (Response)](#extract-response)
>   - [🔌 전체 서비스 흐름에서의 API 역할](#extract-role)
>   - [🧪 테스트 호출 예시](#extract-test)
> - [2. 유사 키워드 검색 API 명세서](#keyword-search-api)
>   - [🔗 엔드포인트](#search-endpoint)
>   - [📥 요청 (Request)](#search-request)
>   - [📤 응답 (Response)](#search-response)
>   - [🔌 전체 서비스 흐름에서의 API 역할](#search-role)
>   - [🧪 테스트 호출 예시](#search-test)

<br/>

---

<br/>

# 1. 장소 키워드 추출 API 명세서 <a name="keyword-extract-api"></a>

## 🔗 엔드포인트 <a name="extract-endpoint"></a>

| Method | Endpoint         | 설명                                 |
|--------|------------------|--------------------------------------|
| POST   | `keyword/extract` | 장소 정보 데이터로부터 키워드 및 소개 문장 추출 |

## 📥 요청 (Request) <a name="extract-request"></a>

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
| `menus`     | List of Object   | ❌        | 메뉴 이름 및 가격 리스트 |
| `reviews`   | List of String   | ❌        | 리뷰 문장 리스트 |

## 📤 응답 (Response) <a name="extract-response"></a>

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

## 🔌 전체 서비스 흐름에서의 API 역할 <a name="extract-role"></a>

이 API는 장소에 대한 상세 정보를 입력받아,  
**장소의 특징을 대표하는 키워드**와 **자연어 소개 문장**을 자동으로 생성합니다.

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

## 🧪 테스트 호출 예시 <a name="extract-test"></a>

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

<br/>

---

<br/>

# 2. 유사 키워드 검색 API 명세서 <a name="keyword-search-api"></a>

## 🔗 엔드포인트 <a name="search-endpoint"></a>

| Method | Endpoint            | 설명                     |
|--------|---------------------|--------------------------|
| POST   | `keyword/search`  | 사용자 쿼리를 기반으로 유사 키워드 리스트 반환 |

## 📥 요청 (Request) <a name="search-request"></a>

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

## 📤 응답 (Response) <a name="search-response"></a>

#### ✅ 200 OK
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

## 🔌 전체 서비스 흐름에서의 API 역할 <a name="search-role"></a>

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant AI_Server

    User->>Frontend: 자연어 쿼리 입력
    Frontend->>Backend: POST /keyword/search
    Backend->>AI_Server: 쿼리 전달
    AI_Server-->>Backend: 시간, 유사 키워드 리스트
    Backend-->>Frontend: 필터링된 결과 전달
    Frontend-->>User: 추천 결과 표시
```

## 🧪 테스트 호출 예시 <a name="search-test"></a>

```bash
curl -X POST http://yourdomain.com/keyword/search \
  -H "Content-Type: application/json" \
  -d '{"userQuery": "내일 저녁에 예약 가능한 회식장소 알려줘, 메뉴는 해산물로"}'
```
