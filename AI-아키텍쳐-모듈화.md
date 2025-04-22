<h2>전체 프로젝트 구조</h2>
<pre><code class="language-python">dolpin_ai/
├── app/
│   ├── main.py                      # FastAPI 진입점
│   ├── api/                         # 엔드포인트 정의
│   │   ├── deps.py                  # Depends 의존성
│   │   └── v1/
│   │       ├── endpoints/
│   │       │   ├── recommend.py     # 추천 요청 엔드포인트
│   │       │   └── embed.py         # 임베딩 처리용 (장소, 사용자 요청 임베딩)
│   │       └── router.py            # v1 router 통합
│   ├── services/                    # 서비스 로직
│   │   ├── recommender.py           # 추천 알고리즘
│   │   ├── rag_engine.py            # RAG 체인 또는 프롬프트 체인
│   │   ├── prompt_manager.py        # 프롬프트 구성 및 템플릿 처리
│   │   └── vector_store.py          # FAISS/Chroma 등 벡터DB 연동
│   ├── ml/                          # 모델 로딩 및 추론
│   │   ├── model_loader.py          # LLM 또는 embedding 모델 로딩
│   │   └── inference.py             # 추론 엔진 실행 (gemini -&gt; local llm)
│   ├── schemas/                     # Pydantic 모델
│   │   ├── recommend_schema.py      # 입력/출력 스키마
│   │   └── embed_schema.py
│   ├── core/                        # 설정, 보안, CORS 등
│   │   ├── config.py
│   │   └── init_app.py              # 로거, DB 초기화 등 FastAPI 앱 부트스트랩 함수
---------------------------------------v1----------------------------------------
│   ├── utils/                       # 보조 유틸 함수
│   │   ├── logger.py                # loguru 또는 structlog 기반 로거 설정
│   │   ├── text_cleaner.py          # 텍스트 전처리 유틸 (이모지 제거, 정규화 등)
│   │   └── timer.py                 # 추론 시간 측정 데코레이터 함수
├── workers/                         # 메시지 큐/비동기 워커 (선택)
│   ├── embedding_worker.py          # 임베딩 생성 및 DB 저장 등의 비동기 처리 전용 워커 (ex. Celery/RQ)
│   └── celery_app.py                # Celery 인스턴스 정의 및 설정 로딩
├── tests/                           # 테스트
│   ├── unit/                        # 단위 테스트: prompt_manager, recommender, vector_store 등
│   └── integration/                 # 통합 테스트: /recommend API 호출 시 end-to-end 확인
├── config/                          # 환경 설정 파일
│   ├── .env.dev                     # 개발 환경 설정 파일
│   ├── .env.prod                    # 운영 환경 설정 파일
│   └── gunicorn_conf.py            # Gunicorn 프로세스 관리 설정 (Docker 배포 시 사용)
├── Dockerfile                       # FastAPI 서버 + 모델 종속 패키지 포함 컨테이너 설정
├── docker-compose.yml              # API 서버 + 벡터DB + Redis (옵션) 등 여러 컨테이너 정의
├── requirements.txt                # 필수 패키지 리스트 (FastAPI, pydantic, openai, langchain, chromadb 등)
└── README.md                        # 서비스 개요, 설치 방법, API 설명 등 문서

</code></pre>
<hr>
<h2><strong>모듈별 책임 및 기능</strong></h2>

모듈명 | 책임(도메인) | 주요 기능
-- | -- | --
API Gateway (main.py) | FastAPI 진입점 | - HTTP 요청 수신- CORS 및 미들웨어 설정- API Router 통합
Routers (/api/v1/endpoints) | API 인터페이스 | - /recommend, /embed 등의 REST 엔드포인트 정의- 요청 파라미터 바인딩- 스키마 유효성 검사
Router (/api/v1/router.py) | API 버전 통합 | - v1 라우터 묶음 등록- /api/v1 경로 하위로 각 기능 연결
Dependencies (api/deps.py) | 공통 의존성 관리 | - DB 세션, 인증 토큰 검증 등 공통 Depends() 제공
Services:Recommender | 추천 생성 | - 사용자 입력 기반 프롬프트 구성- 벡터 검색 결과 반영- LLM 결과 파싱 후 추천 생성
Services:RAG Engine | 검색 기반 생성 (RAG) | - 프롬프트 + 벡터 기반 context 조합- LLM 호출용 텍스트 생성
Services:Prompt Manager | 프롬프트 템플릿 관리 | - 사용자 입력, 태그, 히스토리 기반 템플릿 구성- 다양한 입력 포맷에 대한 유연한 포맷팅
Services:Vector Store | 유사도 기반 검색 | - 사용자 텍스트 임베딩- FAISS/Chroma 검색 연동- 관련 context 추출
Model Loader (ml/model_loader.py) | 모델 준비 | - embedding 모델 또는 LLM API 초기화- GPU/CPU 설정 고려한 로딩
Inference (ml/inference.py) | LLM 추론 호출 | - OpenAI / HuggingFace / local 등 LLM 인터페이스- 응답 파싱 및 오류 처리
Schemas (schemas/) | 데이터 구조 정의 | - RecommendationInput, RecommendationOutput 정의- Pydantic 기반 입력/출력 검증
Core (core/config.py) | 환경 설정 | - .env 기반 설정 로드- API Key, 호스트 주소 등 관리
V2 |   |  
Core (core/init_app.py) | 앱 초기화 | - 로깅 설정- DB 및 기타 모듈 초기화 훅 제공
Utils (utils/) | 유틸 함수 모음 | - 로거 설정- 텍스트 정제- 실행 시간 측정 데코레이터 등
Workers (workers/) | 비동기 백그라운드 작업 | - 임베딩 생성 작업 처리- Celery task 등록
Tests (tests/) | 유닛/통합 테스트 | - 서비스 단위 유닛 테스트- 전체 추천 흐름에 대한 API 통합 테스트


<hr>
<h3>2. 📄 주요 API 인터페이스 및 데이터 포맷</h3>
<h3>🔹 <code>/api/v1/recommend</code> – 추천 요청</h3>
<p><strong>Request (Pydantic: <code>RecommendationInput</code>)</strong></p>
<pre><code class="language-json">{
  &quot;userQuery&quot;: &quot;내일 저녁에 예약 가능한 회식장소 알려줘, 메뉴는 해산물로&quot;
}
</code></pre>
<p><strong>Response (Pydantic: <code>RecommendationOutput</code>)</strong></p>
<pre><code class="language-json">{
    &quot;time&quot;: {&quot;day&quot;: &quot;금&quot;, &quot;hour&quot;: 19},
    &quot;data&quot;: [
        {&quot;place_id&quot;: 21, &quot;similarity_score&quot;: 0.92},
        {&quot;place_id&quot;: 36, &quot;similarity_score&quot;: 0.86},
        {&quot;place_id&quot;: 16, &quot;similarity_score&quot;: 0.87},
        {&quot;place_id&quot;: 41, &quot;similarity_score&quot;: 0.93},
        {&quot;place_id&quot;: 12, &quot;similarity_score&quot;: 0.91}
    ]
}
</code></pre>
<hr>
<h3>3. 내부 모듈 간 인터페이스 예시</h3>
<ul>
<li><code>recommender.py</code></li>
</ul>
<pre><code class="language-python">def generate_recommendation(input: RecommendationInput) -&gt; RecommendationOutput:
    prompt = build_prompt(input)
    context = retrieve_context(input)
    result = call_llm(prompt, context)
    return parse_response(result)

</code></pre>
<ul>
<li><code>prompt_manager.py</code></li>
</ul>
<pre><code class="language-python">def build_prompt(input: RecommendationInput) -&gt; str:
    return f&quot;&quot;&quot;
    ...
    &quot;&quot;&quot;

</code></pre>
<hr>
<h2>모듈화의 기대 효과 및 장점</h2>
<h3>1. 유지보수 용이성</h3>
<ul>
<li>모듈별 책임이 명확 → 기능 수정 시 영향 최소화</li>
<li><code>prompt_manager</code>, <code>recommender</code>, <code>inference</code> 등 독립 단위별 변경 가능</li>
</ul>
<h3>2. 확장성 확보</h3>
<ul>
<li><code>/api/v2/</code> 추가 시, <code>v2/</code> 디렉토리만 생성하면 버전 분리 가능</li>
<li>Vector DB 교체(예: Chroma → Weaviate) 시 <code>vector_store.py</code>만 수정</li>
</ul>
<h3>3. 테스트 및 디버깅 최적화</h3>
<ul>
<li>단위별 유닛 테스트 가능 (<code>prompt_manager</code>, <code>rag_engine</code>, <code>recommender</code>)</li>
<li>오류 추적 범위 축소 → 디버깅 속도 향상</li>
</ul>
<h3>4. 팀 개발 효율성 증가</h3>
<ul>
<li>API, 서비스, 모델 영역 분리 → 역할 기반 협업 구조 형성</li>
<li>프론트/모델/백엔드 간 작업 병렬화 가능</li>
</ul>
<h3>5. 운영 안정성 확보</h3>
<ul>
<li>서비스 장애 시 해당 모듈만 Hotfix 가능</li>
<li>설정, 모델, 로그 등 인프라 코드도 분리되어 배포 충돌 최소화</li>
</ul>
<hr>
