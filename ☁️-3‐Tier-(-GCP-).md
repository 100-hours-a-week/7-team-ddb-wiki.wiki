## 1. Network

### 1.1 VPC 및 서브넷 구성 전략

**1.1.1 VPC 구조**

각 환경(dev, prod, shared)마다 고유한 VPC 네트워크가 생성되며, 자동 서브넷 생성은 비활성화하여 사용자 정의 서브넷만 존재하도록 설정한다. VPC의 네이밍 규칙은 다음과 같다:

- `vpc-dev`: 개발 환경 VPC
- `vpc-prod`: 운영 환경 VPC
- `vpc-shared`: 공유 인프라용 VPC

각 VPC는 완전히 격리된 네트워크 공간을 제공하며, 서브넷과 라우팅 구성 또한 독립적으로 이루어진다.

**1.1.2 VPC CIDR 할당**

| 환경 | VPC CIDR |
| --- | --- |
| prod | 10.10.0.0/16 |
| dev | 10.20.0.0/16 |
| shared | 10.30.0.0/16 |

### 1.2 Subnet 구성

모든 서브넷은 VPC 내부에 수동으로 생성되며, 각 서브넷은 서비스 계층에 따라 구분된다. 서브넷은 CIDR 블록과 함께 명확한 명명 규칙(`subnet-{서비스명}-{env}`)을 따른다.

**운영 환경 (prod)**

- Frontend Subnet: `10.10.20.0/24`
- Backend Subnet: `10.10.30.0/24`
- AI Subnet: `10.10.40.0/24`

**개발 환경 (dev)**

- Frontend Subnet: `10.20.20.0/24`
- Backend Subnet: `10.20.30.0/24`
- AI Subnet: `10.20.40.0/24`

**공유 환경 (shared)**

- Public Subnet: `10.30.10.0/24` 
Jenkins, Grafana, Prometheus 등 외부 접근이 필요한 인스턴스를 위한 퍼블릭 서브넷으로 활용된다.

> 모든 서브넷은 Private Google Access가 비활성화된 상태이며, Cloud API 접근 시 별도의 NAT 구성이 필요하다.
> 

### 1.3 라우팅 정책

각 VPC에는 기본 인터넷 라우트가 수동으로 구성되며, 외부 인터넷과의 통신을 허용하기 위해 `0.0.0.0/0` 대상 경로를 생성한다. 이 경로는 특정 태그(`public_route_tag`)가 부여된 인스턴스에만 적용된다. 이를 통해 내부 리소스 중에서도 외부 통신이 필요한 대상만 제한적으로 인터넷 접근이 가능하도록 설계한다.

- 목적지: `0.0.0.0/0`
- 다음 홉: GCP 기본 인터넷 게이트웨이
- 적용 대상: `public_route_tag` 태그가 설정된 인스턴스

<br>

## 2. Cloud NAT

### 2.1 구성 목적 및 배경

**2.1.1 NAT Gateway 도입 배경**

GCP에서 프라이빗 서브넷에 위치한 리소스(예: Backend, AI 서버 등)는 기본적으로 외부 인터넷과의 직접 통신이 불가능하다. 하지만 소프트웨어 설치, 외부 API 호출, Docker 이미지 다운로드 등 아웃바운드 인터넷 연결이 필요한 경우가 존재한다.

이를 위해 NAT Gateway를 구성함으로써, 외부에는 노출되지 않으면서도 프라이빗 서브넷의 리소스가 외부 인터넷과 통신할 수 있는 환경을 제공한다.

**2.1.2 설계 원칙**

- 모든 서브넷 대상: 환경 내 모든 서브넷의 모든 IP 범위에 대해 NAT를 적용한다.
- 수동 외부 IP 관리: 고정된 외부 IP를 수동 할당함으로써 안정적인 IP 사용 및 로깅이 가능하다.
- 포트 최적화 및 확장성 고려: 동적 포트 할당 및 최소 포트 수 정의로 리소스를 절약한다.
- 최소 권한의 분리 배포: 환경별 NAT Gateway를 분리 생성하여 격리도 및 가용성을 확보한다.

### 2.2 리소스 구성 개요

**2.2.1 외부 고정 IP (Static External IP)**

환경별로 고유한 고정 외부 IP가 생성되며, Cloud NAT에서 사용하는 공용 IP 주소로 설정된다.

- 리소스명 예시: `nat-ip-prod`, `nat-ip-dev`, `nat-ip-shared`
- IP 타입: External
- 용도: NAT Gateway의 아웃바운드 트래픽 송출 시 사용한다.

**2.2.2 클라우드 라우터 (Cloud Router)**

Cloud NAT 구성의 핵심 요소로, 라우팅 경로 정보를 유지하고 NAT 동작을 중재한다.

환경별로 전용 Cloud Router가 생성되며, NAT Gateway와 직접 연결된다.

- 리소스명 예시: `nat-router-prod`
- 연결된 VPC: 각 환경에 대응되는 VPC (`vpc-prod`, `vpc-dev`, `vpc-shared`)

**2.2.3 Cloud NAT**

Cloud NAT는 Cloud Router와 연결되어 동작하며, 아래의 구성 요소로 설정된다.

| 항목 | 설정 내용 |
| --- | --- |
| NAT 이름 | `cloud-nat-{env}` (`cloud-nat-prod` 등) |
| NAT IP 할당 옵션 | MANUAL_ONLY (수동 할당) |
| 사용 IP | 환경별로 생성된 외부 고정 IP |
| NAT 대상 범위 | 모든 서브넷, 모든 IP 범위 (`ALL_SUBNETWORKS_ALL_IP_RANGES`) |
| 포트 할당 방식 | 동적 할당 (`enable_dynamic_port_allocation = true`) |
| VM당 최소 포트 수 | 64 |
| 네트워크 티어 | STANDARD (기본 티어) |
| 로깅 설정 | 에러 발생 시에만 로그 수집 (`filter = ERRORS_ONLY`) |
| 생성 전략 | 교체 시 다운타임 방지 (`create_before_destroy = true`) |

<br>

## 3. VPC Peering

### 3.1 목적

서비스는 환경별로 완전히 분리된 VPC에 배치되지만, 공통 기능(예: Jenkins 빌드 서비스, 중앙 로그 서버 등)은 공유 VPC(shared)에 위치한다. 이를 위해 환경별(dev, prod) VPC와 shared VPC 간 통신 경로가 필요하며, GCP의 VPC Peering 기능을 활용하여 환경 간 연결을 구성한다.

### 3.2 Peering 세부 구성

**3.2.1 VPC Peering 연결 설정**

| 연결 방향 | 목적지 VPC | 설명 |
| --- | --- | --- |
| shared → prod, dev | prod | Jenkins, Monitoring에서 prod 백엔드 자원 접근 |
| prod, dev → shared | shared | 백엔드에서 공용 자원 접근 |

각 피어링은 양방향 리소스로 정의된다.

- 피어링 이름 형식: `{from}-to-{to}` (예: `shared-to-prod`, `prod-to-shared`)
- 경로 전파 설정:
    - `export_custom_routes = true`
    - `import_custom_routes = true`
- 구성 수량: 총 4개 (shared ↔ dev, shared ↔ prod의 양방향)

**3.2.2 Firewall 정책**

피어링만으로는 트래픽이 허용되지 않기 때문에, 각 VPC에는 피어링 대상의 CIDR 블록을 출발지로 하는 Ingress Firewall Rule이 함께 정의된다.

- Firewall 이름 형식: `allow-peer-{from}-to-{to}` (예: `allow-peer-shared-to-prod`)
- 허용 프로토콜:
    - TCP: 환경 변수로 정의된 포트 목록 (예: `["22"]`)
    - ICMP: 네트워크 진단을 위한 ping 허용
- 대상 태그: 각 환경 VPC에 해당하는 인스턴스 태그 (예: `shared`, `dev`, `prod`)
- 출발지 CIDR: 피어링 대상 VPC의 서브넷 CIDR 목록 전체

### 3.3 환경별 구성

**운영 환경(prod)**

- 피어링 연결:
    - `shared-to-prod`
    - `prod-to-shared`
- 대상 서브넷 대역:
    - prod VPC: `10.10.x.0/24` 대역
    - shared VPC: `10.30.x.0/24` 대역
- 허용 포트: TCP 22 (SSH)

**개발 환경(dev)**

- 피어링 연결:
    - `shared-to-dev`
    - `dev-to-shared`
- 대상 서브넷 대역:
    - dev VPC: `10.20.x.0/24` 대역
    - shared VPC: `10.30.x.0/24` 대역
- 허용 포트: TCP 22 (SSH)

<br>

## 4. HTTPS Load Balancer

### 4.1 목적 및 개요

**4.1.1 도입 목적**

- 멀티 도메인 기반 HTTPS 트래픽을 분산 처리하기 위함이다.
- Next.js, Spring Boot, FastAPI, Jenkins, Grafana 등의 다양한 서비스를 통합한다.
- Google Managed SSL Certificate를 활용하여 HTTPS 인증서를 자동 발급 및 갱신할 수 있다.
- 운영 환경에서는 HTTP 요청에 대해 자동으로 HTTPS로 리디렉션 처리되도록 구성하였다.

**4.1.2 주요 구성 요소**

| 구성 요소 | 역할 및 설명 |
| --- | --- |
| Global IP 주소 | 전역에서 고정된 단일 IP를 발급받아 모든 트래픽의 진입 지점으로 사용한다. |
| DNS 레코드 | 서비스 도메인을 Load Balancer IP로 매핑한다. |
| Managed SSL 인증서 | 서비스 도메인에 대한 HTTPS 인증서를 자동 발급 및 관리한다. |
| Backend Service | 각 서비스 인스턴스 그룹과 연결되는 HTTP 백엔드로 구성한다. |
| URL Map | 도메인 별 라우팅 정책을 정의하고 각 서비스와 매핑한다. |
| Target HTTPS Proxy | URL Map과 SSL 인증서를 참조하여 HTTPS 요청을 처리한다. |
| Forwarding Rule | 외부 요청을 Load Balancer로 전달하는 글로벌 포워딩 설정을 담당한다. |
| Firewall Rule | Load Balancer와 서비스 인스턴스 간 트래픽을 허용한다. |

### 4.2 Global Load Balancer 구성

**4.2.1 Global IP 할당**

환경별로 `lb-ip-{env}` 이름의 고정 Public IP를 생성하며, 모든 HTTPS 트래픽의 진입점으로 사용한다.

- IP 타입: Global (IPv4)
- 할당 위치: 외부 (External)

**4.2.2 DNS 레코드 구성 (Cloud DNS)**

각 서비스는 고유한 도메인을 가지며, 해당 도메인에 대해 Cloud DNS에서 A 레코드를 등록한다.

- 레코드 타입: A
- TTL: 300초
- 도메인을 Global IP로 매핑한다.
- 관리 영역: `dolpin` DNS Zone으로 관리한다.

### 4.3 SSL 인증서 관리

서비스 도메인별로 Google에서 자동 발급 및 갱신되는 Managed SSL 인증서를 생성한다.

- 인증 대상: 각 서비스별 도메인
- 자동 갱신을 지원한다.
- HTTPS 연결 시 Target HTTPS Proxy에 바인딩된다.

### 4.4 백엔드 서비스 및 라우팅 구성

**4.4.1 Backend Service**

각 서비스는 HTTP Backend Service로 다음과 같이 구성된다.

- 이름 규칙: `{service}-backend-{env}`
- 프로토콜: HTTP
- 포트: 서비스별 지정 포트를 사용한다.
- 헬스체크: 각 서비스별 개별 경로를 설정한다.
- 백엔드 대상: Instance Group 기반으로 설정한다.

CDN 서비스(bucket)는 Backend Bucket으로 따로 관리하며 Backend Service에는 포함되지 않는다.

**4.4.2 URL Map 설정**

- Host 기반 라우팅을 사용하여 도메인 이름 기준으로 서비스를 분기한다.
- 각 host는 path_matcher를 통해 고유 서비스와 매핑된다.
- 도메인 미일치 시 fallback 서비스로 라우팅되는 기본 라우팅 대상을 지정할 수 있다.

> 예: dolpin.site → frontend, be.dolpin.site → backend, ai.dolpin.site → ai, jenkins.dolpin.site → jenkins
> 

### 4.5 프록시 및 포워딩 설정

**4.5.1 Target HTTPS Proxy**

HTTPS 요청을 처리하며 SSL 인증서와 URL Map을 참조한다.

- HTTPS Proxy 이름 규칙: `https-proxy-{env}`로 지정한다.

**4.5.2 HTTPS Global Forwarding Rule**

- 포트: 443
- 대상: HTTPS Proxy
- IP: Global IP
- 이름 규칙: `https-fw-{env}`로 지정한다.

**4.5.3 HTTP → HTTPS 리디렉션**

운영 환경(prod)에 한해 HTTP 요청(포트 80)은 자동으로 HTTPS로 리디렉션 처리되도록 추가 설정을 포함한다.

- Redirect URL Map을 생성하여 모든 요청을 HTTPS로 이동시킨다.
- Target HTTP Proxy가 URL Map을 참조한다.
- Global Forwarding Rule이 포트 80을 HTTP Proxy에 연결한다.
- 리디렉션 응답 코드는 301 (Moved Permanently)로 설정한다.

### 4.6 방화벽 설정

Load Balancer가 인스턴스 그룹으로 트래픽을 전달할 수 있도록 아래와 같이 허용한다.

- 방향: Ingress
- 프로토콜: TCP 80, 443
- 출발지:
    - 35.191.0.0/16 (Google Frontend)
    - 130.211.0.0/22 (Google Health Check)
- 대상 태그: 서비스 이름 기반 태그 (예: `be`, `fe`, `ai`, `jenkins` 등)

### 4.7 환경별 도메인 및 백엔드 요약

**4.7.1 운영 환경(prod)**

| 서비스 | 도메인 | 헬스체크 경로 |
| --- | --- | --- |
| frontend | dolpin.site | /api/health |
| backend | be.dolpin.site | /api/v1/health |
| ai | ai.dolpin.site | /health |
| bucket(CDN) | bucket.dolpin.site | 없음 |

**4.7.2 개발 환경(dev)**

| 서비스 | 도메인 | 헬스체크 경로 |
| --- | --- | --- |
| frontend | fe.dev.dolpin.site | /api/health |
| backend | be.dev.dolpin.site | /api/v1/health |
| ai | ai.dev.dolpin.site | /health |
| bucket(CDN) | bucket.dev.dolpin.site | 없음 |

**4.7.3 공유 환경(shared)**

| 서비스 | 도메인 | 헬스체크 경로 |
| --- | --- | --- |
| jenkins | jenkins.dolpin.site | /login |
| monitoring | monitoring.dolpin.site | /login |

<br>

## 5. FE, BE, AI Service Instance(GCE)

### 5.1 공통 구성 요소

**5.1.1 서비스 계정 및 키 관리**

모든 인스턴스는 전용 서비스 계정을 사용하며, 해당 계정의 비공개 키는 Secret Manager에 base64 디코딩된 상태로 저장된다.

| 컴포넌트 | 서비스 계정 이름 | Secret Manager 키 이름 |
| --- | --- | --- |
| FE | `frontend-{env}` | `fe-sa-key-{env}` |
| BE | `backend-{env}` | `be-sa-key-{env}` |
| AI | `ai-service-{env}` | `ai-sa-key-{env}` |

모든 서비스 계정에는 다음과 같은 권한이 부여된다:

- `roles/secretmanager.secretAccessor`
- `roles/iap.tunnelResourceAccessor`
- `roles/artifactregistry.reader` (BE, AI에 한함)

**5.1.2 Jenkins SSH 키 연동**

- Secret 이름은 `jenkins-ssh-key-shared`이다.
- 해당 키는 Jenkins 서버에서 GCE 인스턴스로 SSH 접근을 허용하기 위한 용도이다.
- Terraform 메타데이터의 `ssh-keys` 항목에 삽입하여 구성된다.

### 5.2 컴포넌트별 인프라 구성

**5.2.1 프론트엔드 (FE)**

인스턴스 사양

- 이름: `fe-instance-{env}`
- 머신 타입: `n1-standard-1`
- 이미지: `ubuntu-2204-jammy-v20250425`

**초기화 스크립트**

- Node.js 18을 설치한다.
- Docker 및 Docker Compose를 설치한다.
- Jenkins 사용자에 docker 그룹 권한을 부여한다.
- `/tmp/docker-compose.yml` 파일을 생성한 후 컨테이너를 실행한다.

**5.2.2 백엔드 (BE)**

인스턴스 사양

- 이름: `be-instance-{env}`
- 머신 타입: `n1-standard-1`
- 이미지: `ubuntu-2204-jammy-v20250425`

초기화 스크립트

- JDK 17을 설치한다.
- Docker와 gcloud CLI를 설치한다.
- Jenkins 사용자에 docker 그룹 권한을 부여한다.
- `docker-compose.yml` 및 `promtail.yml` 템플릿을 렌더링하고 실행한다.

**5.2.3 AI 서비스 (AI)**

인스턴스 사양

- 이름: `ai-instance-{env}`
- 머신 타입: `n1-standard-1`
- 이미지: `ubuntu-2204-jammy-v20250425`

초기화 스크립트

- Python, Docker, gcloud CLI를 설치한다.
- Jenkins 공개키를 삽입한다.
- FastAPI 및 Promtail 컨테이너를 실행한다.

### 5.3 방화벽 정책

| 대상 | 규칙 이름 | 포트 | 출발지 | 설명 |
| --- | --- | --- | --- | --- |
| 공통 SSH | `ssh-from-shared-to-*` | 22, 9100 | Shared CIDR | Bastion 또는 IAP 통신 |
| 공통 IAP | `iap-from-shared-to-*` | 22 | 35.235.240.0/20 | IAP 터널을 통한 SSH 접근 |
| FE 앱 | `lb-to-fe` | 3000 | LB 예약 IP 대역 | FE 서비스 접근 허용 |
| BE 앱 | `lb-to-be` | 8080 | LB 예약 IP 대역 | BE 서비스 접근 허용 |
| BE → DB | `cloudsql-to-be` | 5432 | Cloud SQL IP | DB 연결 허용 |
| AI 앱 | `lb-to-ai` | 8000 | LB 예약 IP 대역 | AI 서비스 접근 허용 |

### 5.4 인프라 설계 요약

| 항목 | FE | BE | AI |
| --- | --- | --- | --- |
| 인스턴스 이름 | `fe-instance-{env}` | `be-instance-{env}` | `ai-instance-{env}` |
| 포트 | 3000 | 8080 | 8000 |
| 헬스체크 | `/api/health` | `/api/v1/health` | `/health` |
| Docker | Next.js 앱 | Spring Boot 앱 | FastAPI 앱 |
| Promtail 구성 | 미포함 | 포함 | 포함 |
| Artifact Registry | 불필요 | Reader 권한 보유 | Reader 권한 보유 |
| Startup 자동화 | Docker Compose 기반 | Docker Compose 기반 | Docker Compose 기반 |
| SSH 접근 | IAP + Secret 기반 접근 | IAP + Secret 기반 접근 | IAP + Secret 기반 접근 |

<br>

## 6. Artifact Registry

### 6.1 구축 목적 및 개요

**6.1.1 목적**

- Docker 기반 서비스의 CI/CD 이미지를 저장할 Artifact Registry를 구축한다.
- dev, prod 환경별로 독립된 저장소를 구성한다.
- 이미지 태그의 불변성을 설정하여 배포의 안정성을 확보한다.
- 불필요한 이미지를 자동 정리하는 Cleanup Policy를 적용하여 저장소를 효율적으로 유지한다.

**6.1.2 적용 대상**

- Backend 서비스에서 사용하는 Docker 이미지 저장소이다.
- 저장소는 `asia-northeast3` 리전에 위치한다.

### 6.2 Artifact Registry 저장소 구성

**6.2.1 저장소 기본 정보**

| 항목 | 설정값 |
| --- | --- |
| 저장소 ID | `dolpin-docker-image-{env}` |
| 리전 | `asia-northeast3` |
| 저장소 형식 | `DOCKER` |
| 모드 | `STANDARD_REPOSITORY` |
| 불변 태그 설정 | `true` (환경에 따라 설정 가능) |
| 라벨 | name, env, component, type, managed_by 등 |

환경(`env`)에 따라 독립적으로 저장소가 구성되며, Terraform을 통해 자동으로 생성되고 관리된다.

저장소 이름은 dev, prod 환경에 따라 자동으로 분리되어 생성된다.

**6.2.2 불변 태그 설정 (`immutable_tags`)**

- `immutable_tags = true`로 설정하면 동일한 태그 이름으로 이미지를 덮어쓸 수 없다.
- 예를 들어 `latest`, `v1.0.0` 등의 태그는 한 번 푸시된 이후 변경이 불가능하다.
- 운영 환경(prod)에서는 해당 설정이 필수이며, 개발 환경(dev)에서도 적용할 수 있다.

### 6.3 이미지 자동 정리 정책 (Cleanup Policies)

**6.3.1 정책 개요**

GCP Artifact Registry는 일정 조건에 따라 이미지 또는 태그를 자동 삭제하는 Cleanup Policy를 지원하며, dev/prod 환경 모두에 적용된다.

**6.3.2 적용 정책 목록**

| 정책 ID | 삭제 조건 | 설명 |
| --- | --- | --- |
| delete-untagged | UNTAGGED 상태의 이미지 | 태그가 없는 이미지 자동 삭제 |
| delete-old-tagged | TAGGED 상태, 30일 이상 경과 | 오래된 태그 이미지 자동 삭제 |
- **delete-untagged**: CI 과정에서 실패하거나 누락된 이미지들을 정리한다.
- **delete-old-tagged**: 배포 이력이 있으나 30일 이상 지난 이미지를 자동으로 정리한다.

<br>

## 7. Cloud Storage

### 7.1 구축 목적 및 개요

**7.1.1 구성 목적**

- 사용자 이미지 및 정적 리소스를 저장하기 위한 GCS 버킷을 생성한다.
- Next.js 기반 프론트엔드와 백엔드 서비스에서의 이미지 업로드 및 서빙 기능을 지원한다.
- Cloud CDN을 활용하여 이미지 응답 속도 및 글로벌 배포 성능을 최적화한다.
- CORS 및 IAM 기반 보안 정책을 적용하여 안전한 업로드 및 공개 접근 환경을 구성한다.

**7.1.2 적용 환경**

- **prod 환경**
    - 도메인: `cdn.dolpin.site`
    - CORS origin: `https://dolpin.site`
- **dev 환경**
    - 도메인: `cdn.dev.dolpin.site`
    - CORS origin: `https://fe.dev.dolpin.site`

### 7.2 Cloud Storage 버킷 구성

**7.2.1 버킷 기본 정보**

| 항목 | 설정값 |
| --- | --- |
| 버킷 이름 | `dolpin-image-{env}` |
| 리전 | `ASIA` |
| 버전 관리 | 활성화 (`versioning = true`) |
| 삭제 정책 | `force_destroy = true` |
| 액세스 제어 방식 | `uniform_bucket_level_access = true` |

버킷은 환경별로 고유하게 생성되며, dev와 prod 간 리소스 충돌을 방지한다.

**7.2.2 CORS 정책**

브라우저 기반 이미지 업로드 요청을 허용하기 위해 다음과 같은 CORS 정책을 적용한다:

- 허용 Origin: 환경별 변수인 `cors_origin`을 따른다.
- 허용 메서드: `GET`, `HEAD`, `PUT`, `OPTIONS`
- 허용 헤더: `Content-Type`, `Access-Control-Allow-Origin`, `Access-Control-Allow-Headers`
- 캐시 유지 시간: 3600초

이를 통해 프론트엔드에서의 파일 업로드 요청을 정상적으로 처리하며, 브라우저 보안 정책에 따른 차단을 방지한다.

### 7.3 IAM 권한 구성

백엔드 서버(Spring Boot 등)에서 GCS 버킷에 이미지를 업로드하거나 삭제할 수 있도록 다음과 같은 IAM 권한을 부여한다:

- 역할: `roles/storage.objectAdmin`
- 대상: 백엔드 서비스 계정 이메일인 `backend_service_account_email`
- 권한 범위: 버킷 단위 전체 권한 부여

### 7.4 CDN 연동 구성 (Backend Bucket)

Cloud Storage 버킷은 HTTPS Load Balancer와 연동되도록 `Backend Bucket` 리소스로 구성된다.

| 항목 | 설정값 |
| --- | --- |
| 이름 | `dolpin-image-cdn-backend-{env}` |
| 연결 대상 버킷 | 위에서 생성한 GCS 버킷 |
| CDN 활성화 여부 | `true` → 전 세계 캐시 배포 지원 |

Backend Bucket은 별도의 서비스 인스턴스를 가지지 않으며, Cloud Storage 객체를 정적 콘텐츠로 제공하는 역할을 수행한다.

<br>

## 8. Cloud SQL

### 8.1 구성 목적 및 개요

**8.1.1 도입 목적**

- 서비스의 핵심 데이터를 저장하기 위한 안정적인 관계형 데이터베이스 인프라를 제공한다.
- NAT 기반 보안 통신 환경에서 Cloud SQL 인스턴스에 대한 접근을 제어한다.
- 백업 및 복구를 고려한 IAM 설정과 버킷 통합 구성을 적용한다.
- 비밀번호 및 접속 IP와 같은 민감 정보를 자동화된 방식으로 안전하게 관리한다.

**8.1.2 주요 구성 요소**

| 구성 요소 | 설명 |
| --- | --- |
| Cloud SQL 인스턴스 | PostgreSQL 15, 환경 및 컴포넌트 기반 네이밍 적용 |
| 데이터베이스 사용자 | Secret Manager를 통해 비밀번호를 주입함 |
| 데이터베이스 생성 | 각 서비스에서 사용하는 논리적 데이터베이스를 생성함 |
| 공용 IP 접근 제어 | NAT IP 기반으로만 접속을 허용함 |
| Secret Manager 연동 | 비밀번호 및 IP 정보를 안전하게 관리함 |
| 백업용 GCS 버킷 IAM 설정 | SQL Export/Import 작업을 위해 필요한 권한을 서비스 계정에 부여함 |
| 삭제 방지 설정 | `deletion_protection` 옵션을 통해 인스턴스 보호 가능함 |

### 8.2 Cloud SQL 인스턴스 구성

**8.2.1 인스턴스 기본 정보**

- 인스턴스 이름은 `db-{env}-primary` 형식으로 생성된다.
- 데이터베이스 버전은 PostgreSQL 15이다.
- 머신 타입은 `db-f1-micro`로 설정된다.

**8.2.2 접근 제어 및 연결 방식**

Cloud SQL 인스턴스는 공용 IP를 통해 연결되며, 다음 두 NAT IP 주소에 대해서만 접속을 허용한다:

- 기본 NAT IP: 각 환경별로 구성된 NAT Gateway의 공용 IP이다.
- 공유 NAT IP: shared 환경에서 사용하는 NAT Gateway의 공용 IP이다.

외부 인바운드 접속은 위 두 개의 IP 주소로 제한되며, 원칙적으로 외부의 직접 접근은 차단된다.

### 8.3 Secret Manager 통합

**8.3.1 비밀번호 참조**

- 데이터베이스 비밀번호는 `cloudsql-dolpinuser-password-{env}` 형식으로 저장된 Secret에서 참조된다.
- 애플리케이션은 코드 내에 비밀번호를 직접 포함하지 않고 안전하게 관리할 수 있다.

**8.3.2 Public IP 주소 저장**

- 생성된 Cloud SQL 인스턴스의 공용 IP는 `cloudsql-public-ip-{env}` 이름으로 Secret Manager에 저장된다.
- 운영 및 디버깅 시, 다른 인프라 또는 외부 운영 도구에서 해당 정보를 참조할 수 있다.

### 8.4 GCS 버킷 백업 권한 설정

Cloud SQL 인스턴스의 서비스 계정에는 백업 및 복원을 위한 GCS 접근 권한이 부여된다.

| 권한 유형 | 역할 | 설명 |
| --- | --- | --- |
| Export | `roles/storage.objectCreator` | 백업 파일을 GCS 버킷에 업로드할 수 있음 |
| Import | `roles/storage.objectViewer` | 기존 백업 파일을 읽을 수 있음 |
| 대상 버킷 | `backup_bucket_name` 변수로 지정됨 | 환경별로 분리된 버킷으로 설정 가능함 |