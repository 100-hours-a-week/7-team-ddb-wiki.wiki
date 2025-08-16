## 1. Network

### 1.1 VPC 및 서브넷 구성

**1.1.1 VPC 구조**

모든 환경(dev, prod, shared)에는 `10.x.0.0/16` 대역의 고유한 CIDR 블록을 갖는 독립된 VPC가 구성된다. 각 VPC는 내부 네트워크 통신 및 서비스 운영을 위한 기반 네트워크로 다음과 같은 공통 설정을 따른다.

- **내부 도메인 이름 해석 기능 지원**
    
    각 VPC에서는 내부 IP에 대해 도메인 이름을 사용한 접근이 가능하도록 DNS 해석 기능이 활성화되어 있다.
    
- **인스턴스에 자동 호스트 이름 할당**
    
    생성되는 각 인스턴스에는 자동으로 호스트 이름이 부여되며, 이를 통해 네트워크 상에서 보다 쉽게 식별하고 관리할 수 있다.
    
- **명명 규칙 표준화**
    
    모든 VPC는 환경별로 `vpc-dev`, `vpc-prod`, `vpc-shared`와 같이 이름이 지정되어, 관리와 구분이 용이하도록 구성된다.
    

**1.1.2 VPC CIDR 할당**

| 환경 | VPC CIDR |
| --- | --- |
| prod | 10.10.0.0/16 |
| dev | 10.20.0.0/16 |
| shared | 10.30.0.0/16 |

### 1.2 Public Subnet 구성

**1.2.1 가용영역(AZ) 및 CIDR 설계**

Public Subnet은 각 환경에서 1~2개 가용영역에 분산 배치되며, 외부 인터넷 통신이 필요한 리소스에 사용된다.

| 환경 | 서브넷 이름 | AZ | CIDR | 퍼블릭 IP 자동 할당 |
| --- | --- | --- | --- | --- |
| prod | tool-a | ap-northeast-2a | 10.10.1.0/24 | true |
| prod | tool-b | ap-northeast-2c | 10.10.2.0/24 | true |
| dev | tool-a | ap-northeast-2a | 10.20.1.0/24 | true |
| dev | tool-c | ap-northeast-2c | 10.20.2.0/24 | true |
| shared | tool-a | ap-northeast-2a | 10.30.1.0/24 | true |
| shared | tool-b | ap-northeast-2c | 10.30.2.0/24 | true |

**1.2.2 인터넷 게이트웨이 구성**

각 VPC에는 인터넷 게이트웨이(IGW)가 연결되며, Public Subnet의 기본 경로(`0.0.0.0/0`)는 IGW를 통해 외부와 통신한다.

### 1.3 Private Subnet 구성

Private Subnet은 인터넷에 직접 연결되지 않고 내부 통신을 위한 서브넷으로, NAT Gateway와 연결된 라우팅 테이블을 통해 외부 통신을 제한적으로 허용한다. 프론트엔드, 백엔드, DB, Redis 등 주요 컴포넌트가 이 영역에 위치한다.

**prod**

| 역할 | AZ | CIDR |
| --- | --- | --- |
| fe-a | ap-northeast-2a | 10.10.10.0/24 |
| fe-b | ap-northeast-2c | 10.10.20.0/24 |
| be-a | ap-northeast-2a | 10.10.110.0/24 |
| be-b | ap-northeast-2c | 10.10.120.0/24 |
| db-a | ap-northeast-2a | 10.10.210.0/24 |
| db-b | ap-northeast-2c | 10.10.220.0/24 |
| redis-a | ap-northeast-2a | 10.10.230.0/24 |
| redis-b | ap-northeast-2c | 10.10.240.0/24 |

**dev**

| 역할 | AZ | CIDR |
| --- | --- | --- |
| fe-a | ap-northeast-2a | 10.20.10.0/24 |
| fe-c | ap-northeast-2c | 10.20.20.0/24 |
| be-a | ap-northeast-2a | 10.20.110.0/24 |
| be-c | ap-northeast-2c | 10.20.120.0/24 |
| db-a | ap-northeast-2a | 10.20.210.0/24 |
| db-c | ap-northeast-2c | 10.20.220.0/24 |
| redis-a | ap-northeast-2a | 10.20.230.0/24 |
| redis-c | ap-northeast-2c | 10.20.240.0/24 |

**shared**

| 역할 | AZ | CIDR |
| --- | --- | --- |
| cicd | ap-northeast-2a | 10.30.10.0/24 |
| monitoring | ap-northeast-2a | 10.30.110.0/24 |

### 1.4 라우팅 테이블 및 인터넷 연결

**1.4.1 Public Route Table**

- 각 VPC에 Public Route Table이 1개씩 생성되며, Public Subnet은 IGW를 통해 외부와 직접 통신한다.
- 연결 대상은 tool-a, tool-c 등의 Public Subnet이다.
- Public Route Table 명명 규칙: `public-rt-{env}`이다.

**1.4.2 Private Route Table**

- Private Subnet은 NAT Gateway를 통해 외부와 통신하며, AZ별로 Private Route Table이 별도로 구성된다.
- 단일 NAT AZ만 사용하는 경우 모든 서브넷은 해당 AZ의 Route Table과 연결된다.
- 다중 NAT AZ인 prod 환경은 AZ별로 NAT Gateway와 라우팅 테이블이 1:1 매핑된다.
- 명명 규칙: `private-rt-{AZ}-{env}`이다.

### 1.5 NAT Gateway 및 Elastic IP 구성

**1.5.1 Elastic IP 할당**

- NAT Gateway는 퍼블릭 인터넷과 통신이 필요하므로, AZ별로 고정 IP(EIP)가 할당된다.
- 각 NAT Gateway는 EIP와 함께 Public Subnet에 배치된다.

**1.5.2 NAT Gateway 설계**

| 환경 | 배치 AZ | NAT Gateway 개수 |
| --- | --- | --- |
| dev | ap-northeast-2a | 1 |
| prod | ap-northeast-2a, 2c | 2 |
| shared | ap-northeast-2a | 1 |

<br> 

## 2. VPC Peering

### 2.1 목적

**Shared ↔ Dev/Prod 간 연동**: CICD, 모니터링 등 관리용 자원이 위치한 shared VPC와 서비스용 리소스가 배치된 dev/prod VPC 간 통신을 위해 Peering을 구성한다.

### 2.2 Peering 세부 구성

**2.2.1 VPC Peering 연결 설정**

- 연결 명칭은 환경 간 구분을 명확히 하기 위해 `shared-to-dev`, `shared-to-prod` 형식으로 지정한다.
- 연결 주체는 항상 `shared` VPC가 요청을 보내는 쪽이며(dev, prod는 수락), 이를 통해 중앙 집중형 리소스를 다른 환경에서 안전하게 사용할 수 있다.
- DNS 해석 기능은 피어링된 양쪽 VPC 모두에서 활성화되어 있으며, 서로의 리소스에 대해 프라이빗 도메인 이름을 통한 접근이 가능하다. 이를 통해 서비스 간 통신 시 IP가 아닌 도메인 기반으로 안정적인 네트워킹을 구현할 수 있다.

**2.2.2 연결 리소스 목록**

| 구성 요소 | 공유 대상 | 설명 |
| --- | --- | --- |
| VPC Peering | dev, prod | shared VPC에서 dev/prod VPC로 Peering 요청 |
| Routing Table | dev, prod | 요청자와 수락자 양쪽 모두 라우팅 설정 필요 |
| CIDR 공유 범위 | 전체 CIDR | 각 VPC의 전체 네트워크 범위에 대해 라우팅 |

### 2.3 라우팅 테이블 설정

**2.3.1 Requester → Accepter 라우팅**

shared VPC의 private route table에 다음과 같은 경로를 추가한다:

- 목적지 CIDR: dev/prod VPC의 CIDR (`10.20.0.0/16`, `10.10.0.0/16`)
- 대상: VPC Peering 연결 ID
- 적용 대상 Route Table: `ap-northeast-2a` AZ의 private route table

**2.3.2 Accepter → Requester 라우팅**

dev/prod VPC의 모든 private route table에 다음 경로를 추가한다:

- 목적지 CIDR: shared VPC의 CIDR (`10.30.0.0/16`)
- 대상: 동일한 Peering 연결 ID
- 적용 대상 Route Table: dev/prod VPC의 모든 역할별 private route table (예: fe, be, db, redis 등)

<br> 

## 3. Route 53

### 3.1 목적 및 개요

**3.1.1 도입 목적**

- ALB, CloudFront 등 AWS 리소스를 사용자 도메인과 연결하기 위한 DNS 구성이 필요하다.
- Route 53을 기반으로 서비스별 도메인을 자동 등록하여 운영자 개입을 최소화한다.
- ALB/CloudFront 등의 DNS 기반 자원을 ALIAS 레코드를 통해 연결함으로써, IP 변경 없이 안정적으로 운영할 수 있다.
- 고정 IP 기반 백엔드 리소스에 대해서는 일반 A 레코드 등록을 통해 통신을 보장한다.

**3.1.2 주요 구성 요소**

- `A - ALIAS` 레코드: ALB, CloudFront 등 AWS 리소스에 연결
- `A` 레코드: 정적 IP 기반 리소스 또는 외부 엔드포인트에 연결

### 3.2 ALIAS 레코드 구성

각 도메인 이름에 대해 AWS 리소스(ALB, CloudFront 등)의 DNS 이름과 연결되는 `A - ALIAS` 레코드를 생성한다. 이는 AWS 내부 DNS와 연계되어 고가용성과 자동 장애 조치 기능을 제공한다.

| 환경 | 도메인 이름 | 연결 대상 리소스 | 리소스 타입 |
| --- | --- | --- | --- |
| prod | dolpin.site | ALB DNS (be-alb-prod) | Application Load Balancer |
| prod | be.dolpin.site | ALB DNS (be-alb-prod) | Application Load Balancer |
| prod | cdn.dolpin.site | CloudFront 도메인 | CloudFront |
| dev | fe.dev.dolpin.site | ALB DNS (be-alb-dev) | Application Load Balancer |
| dev | be.dev.dolpin.site | ALB DNS (be-alb-dev) | Application Load Balancer |
| dev | cdn.dev.dolpin.site | CloudFront 도메인 | CloudFront |
| shared | jenkins.shared.dolpin.site | ALB DNS (be-alb-shared) | Application Load Balancer |
| shared | monitoring.shared.dolpin.site | ALB DNS (be-alb-shared) | Application Load Balancer |

<br> 

## 4. ACM

### 4.1 목적 및 개요

**4.1.1 도입 목적**

- HTTPS 통신 보안을 위한 SSL/TLS 인증서를 자동으로 발급한다.
- 개발/운영 환경 및 공유 인프라 환경에 따른 도메인 분리를 적용한다.
- 수동 갱신이 필요 없는 자동 인증서 관리를 제공한다.
- Route 53 기반 도메인 소유권 검증을 통해 자동화된 발급 절차를 구축한다.

**4.1.2 적용 도메인 구조**

인증서는 각 환경별 루트 도메인과 해당 서브도메인 전체를 포함하는 와일드카드 인증서 형태로 발급한다.

| 환경 | 기본 도메인 | 와일드카드 도메인 |
| --- | --- | --- |
| prod | dolpin.site | `*.dolpin.site` |
| dev | dev.dolpin.site | `*.dev.dolpin.site` |
| shared | shared.dolpin.site | `*.shared.dolpin.site` |

### 4.2 Route 53 기반 DNS 검증 방식

**4.2.1 인증서 요청 및 검증 방식**

- ACM 인증서는 `DNS` 방식으로 검증된다.
- 인증서 요청 시, 각 도메인에 대해 검증용 CNAME 레코드가 요구되며, 이를 Route 53에 등록하면 자동으로 검증이 완료된다.

**4.2.2 DNS 검증 레코드 예시 (dev 환경)**

| 도메인 | 레코드 이름 | 타입 | 값 (검증 토큰) |
| --- | --- | --- | --- |
| dev.dolpin.site | `_xyz.dev.dolpin.site.` | CNAME | `_abc.acm-validations.aws.` |
| *.dev.dolpin.site | `_xyz2.dev.dolpin.site.` | CNAME | `_def.acm-validations.aws.` |

ACM이 요구한 레코드를 기준으로, Route 53 내에 검증 레코드가 자동으로 등록되며, `TTL = 300`으로 설정된다.

### 4.3 ACM 인증서 리소스 구성

**4.3.1 인증서 생성**

- 각 환경별 루트 도메인과 와일드카드 도메인을 포함하여 하나의 인증서를 발급한다.
- 단일 인증서로 다양한 서브도메인을 함께 커버할 수 있으므로, 하위 서비스 추가 시 인증서를 재발급할 필요가 없다.
- `create_before_destroy = true` 설정을 통해 인증서 교체 시 다운타임 없이 롤링 방식의 변경이 이뤄진다.

**4.3.2 인증서 검증**

- `aws_acm_certificate_validation` 리소스를 통해 Route 53에 등록된 검증 레코드와 연결하여 인증서를 최종적으로 검증한다.
- 검증이 완료되면 ACM 인증서는 사용 가능한 상태로 전환되며, 이후 ALB, CloudFront, API Gateway 등에서 HTTPS 엔드포인트 설정 시 참조된다.

### 4.4 관리 및 확장 고려사항

- ACM 인증서는 자동으로 갱신되므로, ALB 등에서 참조하고 있는 경우 자동으로 새로운 인증서로 교체된다.
- 인증서 갱신 실패를 방지하려면 Route 53의 검증 레코드를 삭제하지 않도록 주의해야 한다.
- Terraform destroy 시 인증서가 제거되며, 기존에 할당된 HTTPS 엔드포인트에 영향을 줄 수 있으므로 보존 전략을 마련해야 한다.

<br> 

## 5. Application Load Balancer

### 5.1. 목적 및 개요

**5.1.1 도입 목적**

- 클라이언트 요청을 백엔드 서비스로 안전하게 전달하기 위한 HTTPS 기반 로드 밸런서를 구성한다.
- HTTP 요청은 자동으로 HTTPS로 리디렉션 처리하여 보안 접속을 강제한다.
- 가용영역(AZ) 단위로 분산된 Public Subnet에 ALB를 배치하여 고가용성을 확보한다.
- ACM 인증서를 연동하여 TLS 종료를 처리한다.

**5.1.2 서비스 아키텍처 내 위치**

ALB는 프론트엔드 또는 외부 사용자의 트래픽을 수신하여 백엔드 인스턴스 혹은 Target Group으로 전달하는 진입 지점 역할을 수행한다. 기본적으로 HTTP(80) 요청은 HTTPS(443)으로 강제 리디렉션되며, HTTPS는 TLS 종료 후 내부 서비스로 전달된다.

### 5.2. 보안 그룹(Security Group) 구성

**5.2.1 인바운드 규칙**

ALB에 연결된 보안 그룹은 다음과 같은 인바운드 트래픽을 허용한다:

| 프로토콜 | 포트 | 소스 | 설명 |
| --- | --- | --- | --- |
| TCP | 80 | 0.0.0.0/0 | HTTP 요청 허용 |
| TCP | 443 | 0.0.0.0/0 | HTTPS 요청 허용 |

**5.2.2 아웃바운드 규칙**

모든 포트, 모든 대상에 대한 아웃바운드 트래픽을 허용한다.

| 프로토콜 | 포트 범위 | 목적지 | 설명 |
| --- | --- | --- | --- |
| All | All | 0.0.0.0/0 | 제한 없이 허용 |

### 5.3 HTTPS 리스너 구성

**5.3.1 HTTPS(443) Listener**

- 포트: 443
- 프로토콜: HTTPS
- SSL 정책: `ELBSecurityPolicy-TLS13-1-2-2021-06` (최신 TLS 1.3 정책)
- 인증서: ACM으로부터 발급받은 도메인 인증서를 연결한다 (`cert_arn` 활용).
- 기본 동작: 명시적 Target Group이 설정되지 않은 경우, 404 Fixed Response를 반환한다.

**5.3.2 HTTP(80) Listener - 리디렉션**

- 포트: 80
- 프로토콜: HTTP
- 동작: HTTPS(443)으로 리디렉션한다.
- 리디렉션 코드: HTTP 301 (Permanent Redirect)

<br> 

## 6. Auto Scaling Group

### 6.1 목적

- 서비스 트래픽 변동에 따라 인프라 자원을 자동으로 확장/축소하여 비용 최적화를 달성한다.
- 헬스체크 및 Lifecycle Hook을 통해 인스턴스 상태를 관리하여 무중단 배포와 고가용성을 보장한다.
- IAM, 보안 그룹, Launch Template을 통해 인스턴스 구성을 표준화하여 보안성과 운영 효율성을 확보한다.

### 6.2 IAM 역할 및 인스턴스 프로파일 구성

**6.2.1 EC2 실행 역할 (IAM Role)**

각 컴포넌트(FE, BE)의 EC2 인스턴스가 AWS 리소스에 안전하게 접근할 수 있도록 IAM 역할을 생성한다. 해당 역할은 EC2 서비스에 의해 Assumed될 수 있도록 설정되며, 다음과 같은 정책이 기본적으로 부여된다:

- AmazonSSMManagedInstanceCore: SSM Session Manager 접근
- AmazonEC2RoleforAWSCodeDeploy: CodeDeploy 에이전트 실행
- AmazonEC2ContainerRegistryReadOnly: ECR Pull 권한

추가적으로, FE/BE 컴포넌트에 따라 정책을 동적으로 지정할 수 있도록 구성하며, Backend에는 `AmazonS3ReadOnlyAccess` 권한이 부여된다.

**6.2.2 Secrets Manager 접근 정책**

인스턴스가 Secrets Manager에서 환경변수 및 자격증명을 안전하게 읽어올 수 있도록 하기 위해, `secretsmanager:GetSecretValue` 권한을 허용하는 커스텀 IAM Policy를 구성하고 IAM Role에 Attach한다.

### 6.3 보안 그룹 구성

**6.3.1 FE/BE 인스턴스 보안 그룹**

프론트엔드 및 백엔드 인스턴스는 각 컴포넌트별 보안 그룹을 가지며, 다음과 같은 규칙이 적용된다:

- 아웃바운드: 전체 허용
- 인바운드:
    - ALB로부터의 트래픽만 허용한다 (포트 3000, 8080 등).
    - Peering CIDR 또는 내부 접근용 추가 CIDR 목록에 대해 인가된 포트를 허용한다.

**6.3.2 모니터링 전용 보안 그룹**

Node Exporter 접근을 위한 별도 보안 그룹을 생성하며, 특정 CIDR에서 지정된 포트(9100 등)에만 접근 가능하도록 제한한다.

### 6.4 Launch Template 구성

**6.4.1 공통 설정**

각 인스턴스는 다음과 같은 기본 구성을 가지며 Launch Template을 통해 관리된다:

- 이미지: Ubuntu 기반 사용자 지정 AMI
- 인스턴스 타입: t3.small(FE), t3.medium(BE)
- 루트 디바이스: 30GB, gp3, 암호화 적용

**6.4.2 IAM 및 보안 설정**

- IAM Instance Profile을 연결한다.
- VPC 보안 그룹을 설정한다: 애플리케이션 보안 그룹 + 모니터링 보안 그룹
- Enhanced Monitoring을 활성화한다.

**6.4.3 사용자 데이터 (startup.sh)**

- 시스템 패키지 및 Docker 설치
- CodeDeploy Agent 및 AWS CLI 설치
- Node Exporter 컨테이너 실행
- Docker 그룹 권한 추가 및 부팅 자동 실행 설정

### 6.5 Target Group 및 ALB Listener Rule 구성

**6.5.1 Target Group (Blue/Green)**

서비스는 블루/그린 배포 전략을 지원하기 위해 두 개의 Target Group을 정의한다:

- Blue Target Group: 기본 서비스 처리 대상
- Green Target Group: Blue-Green 배포 시 신규 배포 대상

각 Target Group은 다음과 같은 헬스체크 설정을 가진다:

- 경로: FE → `/api/health`, BE → `/api/v1/health`
- 상태 코드 매칭: 200–399
- 주기: 30초
- 비정상 임계치: 5회

**6.5.2 ALB Listener Rule**

ALB Listener는 Host Header 기반으로 요청을 분기한다:

- FE: `dolpin.site`
- BE: `be.dolpin.site`

각 Rule은 Blue Target Group으로 트래픽을 포워딩하며, 그린 배포 시 `/__green__codedeploy__probe__` 경로는 Green Target Group으로 분기된다.

### 6.6 Auto Scaling Group 및 오토스케일링 정책

**6.6.1 Auto Scaling Group 정의**

서비스는 Launch Template 기반의 Auto Scaling Group으로 구성되며 다음과 같은 설정을 적용한다:

- 서브넷 배치: 프라이빗 서브넷에 다중 AZ 분산
- 초기 용량: FE/BE 공통 1개
- 최대 용량: 2개
- 생성 전략: create_before_destroy
- 대상 Target Group을 연결한다.

**6.6.2 오토스케일링 정책**

**CPU 기반 정책 (BE 전용)**

- 목표 CPU 사용률: 70%
- ASGAverageCPUUtilization 메트릭 기준
- 필요 시 자동 확장 및 축소한다.

**ALB 요청 수 기반 정책 (FE 전용)**

- Target당 요청 수: 60건
- ALBRequestCountPerTarget 메트릭 기준
- 트래픽 급증 시 인스턴스를 자동으로 확장한다.

<br> 

## 7. CodeDeploy

### 7.1 목적

- EC2 및 Auto Scaling Group 환경에서 무중단 배포를 지원한다.
- 배포 실패 시 자동 롤백 기능을 통해 서비스 안정성을 보장한다.
- 환경별(개발/운영) 배포 전략 차별화(Blue/Green, In-Place)를 지원한다.

### 7.2 IAM 역할 구성

CodeDeploy가 배포 시 EC2 인스턴스 및 Auto Scaling Group을 제어할 수 있도록 하기 위해, 다음 조건을 만족하는 IAM 역할을 생성한다:

- 신뢰 정책: `codedeploy.amazonaws.com` 서비스가 `sts:AssumeRole`을 수행할 수 있도록 허용한다.
- 정책 연결:
    - `AWSCodeDeployRole`
    - 커스텀 정책 (`autoscaling:*`, `elasticloadbalancing:*`, `ec2:Describe*`)을 포함한 정책을 부착한다.
- 태그 관리: 각 리소스는 `Name`, `env`, `component` 태그를 포함하여 일관되게 관리한다.

### 7.3 CodeDeploy 애플리케이션 구성

CodeDeploy 배포 그룹이 연결될 CodeDeploy 애플리케이션은 `Server` 컴퓨팅 플랫폼을 기준으로 생성한다. 프론트엔드 및 백엔드 각각의 서비스에 대해 별도의 애플리케이션을 정의하며, 운영 환경(PROD), 개발 환경(DEV)을 구분하여 네이밍 규칙에 따라 명명한다.

예:

- `frontend-prod-codedeploy-app`
- `backend-dev-codedeploy-app`

### 7.4 CodeDeploy 배포 그룹 구성

**7.4.1 공통 설정**

모든 배포 그룹은 다음과 같은 속성을 기본적으로 가진다:

- Deployment Group 이름: `${name_prefix}-deployment-group`
- Service Role: 앞서 정의한 IAM 역할을 사용한다.
- 자동 롤백: 배포 실패 및 수동 중단 이벤트 발생 시 자동 롤백을 수행한다.
- 태그 관리: `Name`, `component`, `env` 등 공통 태그를 일괄 적용한다.

**7.4.2 배포 방식: Blue/Green 또는 In-Place**

배포 전략은 `enable_blue_green` 변수에 따라 자동으로 전환된다.

**Blue/Green 배포 (`enable_blue_green = true`)**

무중단 배포를 위한 트래픽 전환 및 Green Fleet 복제 구조를 다음과 같이 자동으로 구성한다:

- ASG 연동: 지정된 Auto Scaling Group을 배포 대상 Green Fleet으로 활용한다.
- Target Group 설정: Blue / Green 각각에 대한 Target Group을 지정한다.
- 트래픽 라우팅: ALB Listener ARN을 활용하여 배포 성공 시 Green으로 트래픽을 전환한다.
- 배포 스타일: `BLUE_GREEN` + `WITH_TRAFFIC_CONTROL`
- Green Fleet 구성 방식: 기존 ASG를 복사하여 생성한다.
- Blue 인스턴스 처리: 배포 성공 후 5분 내 자동으로 종료한다.
- 배포 준비 옵션: 제한 시간 초과 시 자동으로 진행된다.

**In-Place 배포 (`enable_blue_green = false`)**

무중단 트래픽 제어가 필요 없는 dev 환경에서는 간단한 롤링 배포를 사용하며, 다음과 같은 방식을 적용한다:

- EC2 태그 매칭: `Name` 태그를 기준으로 대상 인스턴스를 직접 지정한다.
- ASG 연동 없음
- 배포 스타일: `IN_PLACE` + `WITHOUT_TRAFFIC_CONTROL`

### 7.5 S3 버킷 구성

**7.5.1 버킷 생성 및 이름 지정**

CodeDeploy의 배포 아티팩트를 저장하는 중앙 저장소 역할을 수행할 S3 버킷을 생성한다:

- 운영 환경: `prod-dolpin-codedeploy-artifacts`
- 개발 환경: `dev-dolpin-codedeploy-artifacts`

**7.5.2 버킷 정책 구성**

CodeDeploy 서비스가 배포 시 필요한 객체를 S3에서 직접 가져올 수 있도록 하기 위해, 다음과 같은 정책을 버킷에 적용한다:

- 주체(Principal): `codedeploy.amazonaws.com` 서비스
- 허용 액션:
    - `s3:GetObject`: 객체 다운로드
    - `s3:ListBucket`: 버킷 내부 객체 목록 조회
- 리소스:
    - 버킷 ARN 전체(`arn:aws:s3:::버킷명`)

이를 통해 CodeDeploy가 배포 시점에 `AppSpec.yml` 및 실행 스크립트 등을 정상적으로 읽을 수 있도록 보장한다.

<br> 

## 8. Amazon Elastic Container Registry

### 8.1 목적

- 서비스 배포에 필요한 도커 이미지를 안전하게 저장하고 관리한다.
- 환경별로 독립된 저장소를 운영하여 운영 안정성과 관리 효율성을 확보한다.
- CI/CD 파이프라인과 연동하여 자동화된 이미지 배포 프로세스를 지원한다.

### 8.2 ECR 리포지토리 구성

도커 이미지를 안전하게 저장하고 배포하기 위해, 환경별로 전용 ECR 리포지토리를 구성한다. 개발(dev) 및 운영(prod) 환경 모두 프론트엔드와 백엔드 서비스를 각각 구분하여 다음과 같이 생성한다:

| 환경 | 리포지토리 이름 |
| --- | --- |
| dev | `dolpin-backend-dev` / `dolpin-frontend-dev` |
| prod | `dolpin-backend-prod` / `dolpin-frontend-prod` |

환경별로 명확히 분리된 구조를 통해 CI/CD 파이프라인을 보다 명확하고 안정적으로 구성한다.

### 8.3 보안 및 관리 설정

**8.3.1 이미지 스캔 설정**

- `scan_on_push` 값이 `true`로 설정됨에 따라, 이미지가 푸시될 때마다 Amazon ECR의 보안 취약점 자동 스캔이 실행된다.
- 이를 통해 잠재적 보안 이슈를 조기에 탐지할 수 있어, CI/CD 파이프라인에서 안전한 이미지 배포가 가능하다.

**8.3.2 태그 불변성 정책**

- `image_tag_mutability` 값은 기본적으로 `IMMUTABLE`로 설정되어 있다.
- 동일 태그로 이미지를 푸시하는 것이 불가능하므로, 동일 버전의 이미지가 덮어써지는 것을 방지할 수 있다.

### 8.4 암호화 구성

**8.4.1 암호화 방식**

- 기본적으로 `AES256` 방식의 서버 측 암호화를 적용한다.
- 변수 `encryption_type`을 `KMS`로 설정할 경우, 지정한 `KMS Key ARN`을 사용한 암호화 방식으로 자동 전환된다.
- 민감한 이미지의 보안을 강화하고, 컴플라이언스 요건을 충족해야 하는 환경에서도 유연하게 적용할 수 있다.

### 8.5 리포지토리 정책 및 IAM 제어

**8.5.1 정책 적용**

- 변수 `repository_policy` 값이 존재할 경우, 해당 JSON 정책을 리포지토리에 적용한다.
- 이를 통해 ECR 접근 권한을 IAM 사용자, 역할, 서비스 등에 대해 세밀하게 제어할 수 있다.
- 정책이 지정되지 않을 경우 해당 리소스는 생성되지 않는다.

### 8.6 라이프사이클 정책 설정

`enable_lifecycle_policy`가 `true`인 경우, 다음과 같은 정책을 적용한다:

| 우선순위 | 대상 태그 | 조건 (N일 경과 시) | 조치 |
| --- | --- | --- | --- |
| 1 | untagged | 푸시 후 10일 경과 | expire |

이는 태그가 없는 오래된 이미지로 인해 리포지토리 공간이 불필요하게 증가하는 것을 방지하며, 비용 최적화 및 관리 효율성을 높인다.

<br> 

## 9. S3 + CloudFront CDN

### 9.1 목적

- 정적 리소스를 안정적이고 확장성 있게 제공한다.
- S3를 안전한 저장소로 사용하고, CloudFront CDN을 통해 전 세계 사용자에게 빠르고 안정적으로 콘텐츠를 전달한다.
- 보안 정책 및 접근 제어를 통해 안전한 객체 관리와 효율적인 캐시 전략을 구현한다.

### 9.2 S3 버킷 구성

**9.2.1 버킷 생성 및 삭제 정책**

이미지 저장용 S3 버킷은 환경별로 각각 생성되며, 다음과 같은 이름을 가진다:

- 운영환경: `s3-dolpin-image-prod`
- 개발환경: `s3-dolpin-image-dev`

**9.2.2 태그 및 소유권 설정**

- 공통 태그(`env`, `component`, `managedBy`, `Name`)를 일관성 있게 적용한다.
- 객체 소유권은 `BucketOwnerPreferred`로 설정되며, 외부 주체가 업로드하더라도 버킷 소유자가 해당 객체를 자동으로 소유한다.

### 9.3 S3 보안 및 정책 설정

**9.3.1 퍼블릭 접근 차단**

다음 설정을 통해 S3 버킷의 퍼블릭 접근을 원천적으로 차단한다:

| 항목 | 설정 |
| --- | --- |
| block_public_acls | true |
| ignore_public_acls | true |
| block_public_policy | true |
| restrict_public_buckets | true |

이러한 설정을 통해 CloudFront나 프리사인드 URL을 통해서만 객체에 접근할 수 있도록 제한한다.

**9.3.2 버전 관리 및 암호화**

- 버킷 내 객체는 자동으로 버전 관리되며, 변경 이력 추적 및 롤백이 가능하다.
- 서버 측 암호화는 `AES256` 알고리즘을 사용하여, 모든 객체는 저장 시 자동으로 암호화된다.

**9.3.3 CORS 정책**

웹에서 S3 객체를 직접 호출할 수 있도록 다음과 같은 CORS 설정을 적용한다:

- 허용 메서드: `GET`, `HEAD`, `PUT`, `POST`
- 허용 Origin: 환경별 변수로 설정한다. (예: `https://dolpin.site`, `https://fe.dev.dolpin.site`)
- 허용 Header: 지정된 항목만 허용한다.
- 노출 Header: `ETag`, `x-amz-request-id`
- 캐시 유효기간: 3600초

### 9.4 CloudFront CDN 구성

CloudFront는 단일 도메인(`cdn.dolpin.site`, `cdn.dev.dolpin.site`)을 통해 이미지 파일과 Next.js 앱 리소스를 통합 제공하며, 오리진 및 캐시 전략은 아래와 같이 구성된다.

**9.4.1 오리진 구성**

| 오리진 ID | 오리진 도메인 | 용도 |
| --- | --- | --- |
| S3-버킷ID | S3 Regional Domain (`.s3.ap-northeast-2...`) | 기본 이미지 제공 |
| NextJS-App | Next.js 앱 도메인 (예: `fe.dev.dolpin.site`) | `/_next/image` 경로 대응 |

S3 오리진에는 Origin Access Control (OAC)을 적용하며, CloudFront에서만 S3 객체에 접근할 수 있도록 제한한다. OAC는 `sigv4` 방식의 요청 서명을 수행하며, `"always"` 서명 정책을 적용하여 모든 요청을 인증한다.

**9.4.2 기본 캐시 정책**

- `default_cache_behavior`는 S3 오리진에 적용된다.
    - TTL: 기본 1시간, 최대 1일
    - 응답 압축: `compress = true`
    - 허용 메서드: `GET`, `HEAD`
    - CachePolicy: `image-cdn-cache-{env}`를 사용한다.

**9.4.3 Next.js 이미지 최적화 대응 캐시 정책**

- `/_next/image` 경로에 대해 별도의 캐시 전략 및 오리진 분기를 수행한다.
    - 허용 Query: `url`, `w`, `q` (이미지 리사이즈 및 품질 요청)
    - CachePolicy: `next-image-cache-{env}`
    - OriginRequestPolicy: `next-image-request-{env}`

이를 통해 Next.js의 `next/image` 기능을 사용할 때도 CloudFront가 최적화된 캐시 동작을 수행하도록 보장한다.

### 9.5 CloudFront → S3 접근 제어 정책

S3 버킷 정책을 통해 다음 두 가지 유형의 접근을 허용한다:

**9.5.1 CloudFront Origin Access Control**

- 주체: `cloudfront.amazonaws.com`
- 조건: `AWS:SourceArn`이 해당 CloudFront 배포의 ARN과 일치하는 경우
- 권한: `s3:GetObject`

이를 통해 오직 CloudFront에서만 S3 객체를 요청할 수 있도록 보장한다.

**9.5.2 Presigned URL 기반 업로드**

- 주체: 모든 외부 사용자
- 조건: `s3:x-amz-acl = bucket-owner-full-control`인 경우만 허용
- 권한: `s3:PutObject`

이는 서버 측에서 생성된 Presigned URL을 통해 외부 클라이언트가 S3에 직접 이미지를 업로드할 수 있도록 하기 위한 설정이다.

<br> 

## 10. AWS RDS (PostgreSQL)

### 10.1 목적

- 관계형 데이터베이스(PostgreSQL)를 안정적으로 운영한다.
- 다중 AZ 및 백업 정책을 활용하여 데이터의 안정성과 가용성을 확보한다.
- 보안 그룹과 네트워크 제어를 통해 최소 권한 원칙에 따라 안전한 데이터 접근을 보장한다.

### 10.2 DB 보안 그룹 구성

데이터베이스 인스턴스는 전용 보안 그룹을 사용하며, 다음과 같은 규칙을 적용한다:

- **이름**: `db-sg-{env}` (예: `db-sg-prod`)
- **인바운드 규칙**:
    - 허용 포트: `5432` (PostgreSQL 기본 포트)
    - 허용 대상:
        - 지정된 CIDR 블록 (모니터링 서버의 사설 IP 대역)
        - 지정된 보안 그룹 ID (백엔드 인스턴스의 보안 그룹)
- **아웃바운드 규칙**:
    - 모든 트래픽을 외부로 허용한다 (`0.0.0.0/0`)

이를 통해 DB는 지정된 소스로부터만 접근 가능하도록 제한되며, 모니터링 및 백엔드 인스턴스가 접근 가능한 최소 권한 구조로 설정된다.

### 10.3 RDS 인스턴스 구성

**10.3.1 인스턴스 속성**

RDS 인스턴스는 PostgreSQL 15.7 버전을 기반으로 다음과 같은 속성으로 구성된다:

| 항목 | 설정 값 |
| --- | --- |
| 식별자 | `db-{env}` (예: `db-prod`) |
| 엔진 | `postgres` |
| 엔진 버전 | `15.7` |
| 인스턴스 타입 | `db.t3.micro` |
| 다중 AZ 구성 | 환경에 따라 설정한다 (`prod`: true, `dev`: false) |
| 퍼블릭 접근 여부 | false (인터넷 비공개) |

**10.3.2 백업 정책**

| 항목 | prod 환경 | dev 환경 |
| --- | --- | --- |
| 백업 보관일 | 3일 | 0일 (비활성화) |
| 백업 시간대 | 10:00–11:00 UTC |  |

운영환경에서는 최소 3일간의 자동 백업이 활성화되며, 개발환경은 백업이 비활성화되어 비용 및 자원 최적화에 집중된다.

<br> 

## 11. Redis (ElastiCache) 클러스터

### 11.1 목적

- 세션, 캐시, 토큰 저장소 등 빠른 데이터 액세스가 필요한 기능을 지원한다.
- 관리형 Redis 서비스를 통해 운영 부담을 줄이고 고가용성을 확보한다.
- 사용자 그룹 및 인증 정책을 활용하여 Redis 접근을 안전하게 제어한다.

### 11.2 Redis 보안 그룹 구성

Redis 인스턴스는 접근 제어를 위해 별도의 보안 그룹을 사용하며, 다음과 같은 정책을 적용한다:

- **이름**: `redis-sg-{env}`
- **인바운드 규칙**:
    - 포트: `6379` (Redis 기본 포트)
    - 허용 대상:
        - CIDR 목록 (예: 특정 네트워크 대역에서 접근 허용)
        - 특정 보안 그룹 ID (예: 백엔드 인스턴스)
- **아웃바운드 규칙**:
    - 전체 트래픽을 허용한다 (`0.0.0.0/0`)

이 보안 그룹은 Redis에 대한 접근 경로를 제한하고, 백엔드 서버 등 인가된 컴포넌트만 연결할 수 있도록 구성된다.

### 11.3 Redis 사용자 및 사용자 그룹 설정

**11.3.1 Redis 인증 계정 구성**

Redis는 IAM 기반 인증이 아닌 사용자 기반 인증 방식(Redis ACL)을 지원하며, 이를 위해 다음과 같은 인증 계정을 구성한다:

- **기본 사용자(`default`)**:
    - 사용자 ID: `default-user-{env}`
    - 사용자명: `default`
    - 권한: `on ~* +@all` (모든 키에 대한 모든 권한)
- **관리자 사용자(`refresh`)**:
    - 사용자 ID: `refresh-token-user-{env}`
    - 사용자명: `refresh`
    - 권한: `on ~* +@all`

두 사용자는 공통의 암호(32자리 특수문자 포함 랜덤 비밀번호)를 공유하며, ElastiCache 사용자 그룹에 포함된다.

**11.3.2 Redis 사용자 그룹 구성**

- **이름**: `refresh-token-group-{env}`
- **엔진**: Redis
- **포함 사용자**:
    - `default-user-{env}`
    - `refresh-token-user-{env}`
- **주의**: `user_ids` 항목은 lifecycle 정책을 통해 변경사항을 무시하도록 설정되어 있으므로, 수동으로 수정하거나 추가할 필요가 없다.

사용자 그룹은 클러스터에 직접 연결되며, 인증된 사용자만 Redis 클러스터에 접근 가능하도록 제한된다.

### 11.4 Redis 클러스터(Replication Group) 구성

| 항목 | 설정값 |
| --- | --- |
| 클러스터 ID | `{redis_prefix}-{env}` (예: `refresh-token-rg-prod`) |
| 엔진 | Redis 7.0 |
| 노드 타입 | `cache.t3.micro` |
| 클러스터 구성 수 | 1 (Primary 단일 노드 / 개발환경) 또는 복수 노드 (운영환경에 따라 확장 가능) |
| 보안 그룹 | 위에서 구성한 `redis-sg-{env}` |
| 사용자 그룹 | `refresh-token-group-{env}` |
| 포트 | 6379 |
| 파라미터 그룹 | `default.redis7` |
| 트랜짓 암호화 | 활성화됨 (`transit_encryption_enabled = true`) |
| 스냅샷 설정 | 운영환경에서는 유지 개수 1개, 개발환경에서는 미보관 |
| 스냅샷 시간 | 17:00–18:00 UTC |