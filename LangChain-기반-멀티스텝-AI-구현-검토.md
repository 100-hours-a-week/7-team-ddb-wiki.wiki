# 📘 LangChain 기반 멀티스텝 장소 추천 체인 설계

## ✅ Why: 왜 체인이 필요한가?

돌핀은 사용자 입력을 바탕으로 장소를 추천하는 기능을 제공함  
이때 추천 결과의 정확도를 높이기 위해 다음과 같은 **여러 단계의 추론 및 외부 정보 활용**이 필요함:

- 사용자의 입력에서 **키워드 및 이용 시간 추출**
- 추출된 키워드의 **임베딩 벡터화**
- **기존 키워드 벡터 DB와 유사도 비교**를 통한 가중 평균 벡터 생성
- 최종적으로 **장소 대표 임베딩 벡터와의 유사도 계산**을 통해 추천 결과를 도출

이처럼 복수의 모델 호출 및 유사도 연산, DB 검색 등이 포함되므로, 단일 LLM 호출로는 부족함  
따라서 **LangChain 기반의 멀티스텝 체인 구성**이 필수적임

## 🛠️ 체인 구성 흐름도

```mermaid
graph TD
    A[사용자 입력] --> B[LLM: 키워드 + 이용 시간 추출]
    B --> C[임베딩 모델: 키워드 벡터화]
    C --> D[키워드 벡터 DB: 유사 키워드 검색]
    D --> E[가중 평균 임베딩 계산]
    E --> F[장소 벡터 DB: 유사도 비교]
    F --> G[상위 추천 장소, 이용 시간 반환]
```

## 🔧 체인 구성 상세

### 🔹 Step 1: 사용자 입력 → 키워드 및 이용 시간 추출

- **모델**: LLM (Gemini / 경량 LLM)
- **프롬프트 예시**
```
당신은 장소 검색 키워드 추출 AI입니다.
장소 검색을 위한 사용자 쿼리에서 사용자의 요구를 나타내는 키워드를 추출하세요.

**입력 데이터 설명**
input_query : 사용자가 장소를 검색하기 위해 검색한 입력어
input_time : 사용자가 검색을 시도한 시간(yyyy-mm-dd hh)
keyword_list : AI가 반환할 수 있는 키워드 리스트

**출력 데이터 설명**
user_keyword : AI가 input_query를 기반으로 keyword_list에서 추출한 키워드 목록
user_time : 사용자가 해당 장소를 이용할 시간

**유의사항**
user_keyword는 사용자의 요구를 잘 표현해야 합니다.
keyword_list에 존재하지 않는 키워드는 반환하면 안됩니다.
user_time은 input_time을 기준으로 사용자 쿼리에 맞게 계산해야 합니다.
출력 형식을 반드시 지켜서 응답해야 합니다.

**입력 데이터**
input_query : 내일 저녁에 예약 되는 회식 장소 알아봐줘, 해산물 메뉴로.

input_time : 2025-04-18 16

keyword_list : ['예약 가능', '주차 가능', '회식 장소', '데이트 장소', '가족 모임', '소고기', '해산물', '일식', '한식', '양식', '분위기 좋음', '조용함']

**출력 형식**
{{
    user_keyword: ['키워드1', '키워드2', '키워드3', ...],
    user_time: 'yyyy-mm-dd hh'
}}
```

### 🔹 Step 2: 키워드 임베딩 생성

- **모델**: Sentence Transformer / Korean SBERT 계열
- **설명**: 키워드를 벡터화하여 유사도 비교를 위한 임베딩 생성


### 🔹 Step 3: 키워드 유사도 기반 검색

- **도구**: FAISS 기반 벡터 DB (기 등록된 키워드 임베딩 포함)
- **출력**: 상위 N개 유사 키워드 + 각 유사도 점수


### 🔹 Step 4: 가중 평균 임베딩 계산

- **로직**
```python
weighted_vector = sum([vec * sim for vec, sim in zip(vectors, similarities)]) / sum(similarities)
```

- **설명**: 유사 키워드 벡터의 유사도를 가중치로 반영하여 평균 임베딩 생성


### 🔹 Step 5: 장소 대표 임베딩 벡터와 유사도 비교

- **도구**: 장소 벡터 DB (장소별 대표 키워드 임베딩)
- **출력**: 추천 장소 TOP K 리스트

## 🔗 외부 리소스 및 도구

| 단계 | 사용 도구 / 모델 | 역할 |
|------|------------------|------|
| 1    | LLM (Gemini) | 키워드 및 이용 시간 추출 |
| 2    | 임베딩 모델      | 키워드 벡터화 |
| 3    | FAISS            | 키워드 유사도 검색 |
| 4    | Python 계산      | 가중 평균 임베딩 생성 |
| 5    | FAISS            | 장소 유사도 계산 |

## ✅ 체인 도입 효과 및 서비스 연관성

| 항목 | 설명 |
|------|------|
| 🔄 유연한 확장 | 필터 조건(기록 기반, 분위기 등) 추가도 체인 확장만으로 대응 가능 |
| 🧩 단계별 관리 | 각 단계를 모듈화하여 디버깅, A/B 테스트, 리팩토링이 용이 |
| ⚙ 실시간 대응 | 체인 구성을 통해 사용자 요청에 빠르게 응답 가능 |

## 🧭 향후 확장 계획

- 사용자 히스토리 기반 맥락 추천 → ConversationalRetrievalChain으로 확장
- 추천 이유 생성 → LLM 응답으로 자연어 형태 보완

## 📝 참고: 일부 구현 예시 코드

```python
# ✅ 필요 패키지
# pip install langchain langchain-community google-generativeai sentence-transformers faiss-cpu

from langchain_community.llms import GoogleGenerativeAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain, SequentialChain
from langchain.embeddings import HuggingFaceEmbeddings
from langchain.tools import tool
import faiss
import json
import numpy as np
import pickle

# ✅ Step 1. Gemini LLM 연결
llm = GoogleGenerativeAI(
    model="models/gemini-2.0-flash-lite",
    google_api_key="YOUR_GEMINI_API_KEY"
)

# ✅ Step 2. 프롬프트 (키워드/시간 추출)
keyword_prompt = PromptTemplate(
    input_variables=['input_query', 'input_time', 'keyword_list'],
    template=prompt_template # 상단 참고
)

# ✅ Step 3. 체인: 키워드 추출
keyword_chain = LLMChain(
    llm=llm,
    prompt=keyword_prompt,
    output_key="parsed_keywords"
)

# ✅ Step 4. KR-SBERT 임베딩 모델
embedding_model = HuggingFaceEmbeddings(model_name="snunlp/KR-SBERT-V40K-klueNLI-augSTS")

# ✅ Step 5. 유사 키워드 검색 (Tool로 구성)
@tool
def search_similar_keywords(parsed_keywords: str) -> str:
    data = json.loads(parsed_keywords)
    keywords = data["keywords"]

    index = faiss.read_index("keyword_vectors.index")
    with open("keyword_meta.pkl", "rb") as f:
        keyword_meta = pickle.load(f)

    vectors = embedding_model.embed_documents(keywords)
    query = np.mean(vectors, axis=0).astype("float32").reshape(1, -1)

    D, I = index.search(query, 5)
    results = [(keyword_meta[i], float(D[0][j])) for j, i in enumerate(I[0])]
    return json.dumps(results)

# ✅ Step 6. 가중 평균 벡터 계산
@tool
def compute_user_embedding(similar_keywords_json: str) -> str:
    similar = json.loads(similar_keywords_json)
    vectors = [embedding_model.embed_query(kw[0]) for kw in similar]
    sims = [kw[1] for kw in similar]
    weighted = sum([np.array(vec) * sim for vec, sim in zip(vectors, sims)])
    weighted_vector = weighted / sum(sims)
    return json.dumps(weighted_vector.tolist())

# ✅ Step 7. 장소 검색
@tool
def search_places(user_vector_json: str) -> str:
    index = faiss.read_index("place_vectors.index")
    with open("place_meta.pkl", "rb") as f:
        place_meta = pickle.load(f)

    vec = np.array(json.loads(user_vector_json)).astype("float32").reshape(1, -1)
    D, I = index.search(vec, 5)
    return json.dumps([place_meta[i] for i in I[0]])

# ✅ Step 8. 전체 체인 조합
def run_place_recommendation(user_input: str):
    print(f"\n📝 사용자 입력: {user_input}")

    # Step 1: 키워드 추출
    parsed_keywords = keyword_chain.run({"user_input": user_input})
    print("🔍 추출된 키워드/시간:", parsed_keywords)

    # Step 2: 유사 키워드 검색
    similar_keywords = search_similar_keywords(parsed_keywords)
    print("🔁 유사 키워드:", similar_keywords)

    # Step 3: 가중 평균 벡터 생성
    user_vector = compute_user_embedding(similar_keywords)

    # Step 4: 장소 추천
    recommended_places = search_places(user_vector)
    print("🏆 추천 장소:")
    print(recommended_places)

# ✅ 실행 테스트
run_place_recommendation("내일 저녁에 분위기 좋은 데이트 장소 추천해줘")
```
