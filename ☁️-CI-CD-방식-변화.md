# CI/CD 방식 변화

## 1. CI/CD 전체 개요

### 1.1 애플리케이션 파이프라인 흐름

```mermaid
graph TD
  A[GitHub Push / PR] --> B[Jenkins Multibranch]
  B --> C[Docker Build]
  C -->|GCP| D[GAR Push]
  C -->|AWS| E[ECR Push]
  D & E --> F[배포 단계]
  F -->|GCP| G1[SSH deploy.sh]
  F -->|AWS| G2[CodeDeploy Rolling<br>+ Auto-Rollback]
  G2 --> H[ALB Health Check]

```

- **브랜치 규칙**
    - `main` → **prod 파이프라인**
    - `dev` → **dev 파이프라인**
    - 그 외 브랜치 → 빌드 차단 & Discord “⛔ Unsupported branch”.
- **알림 채널**
    - Jenkins 단계별 **시작 / 성공 / 실패** → Discord Webhook.
    - CodeDeploy `ValidateService` 성공·실패 결과 또한 Discord로 전파해 **개발자 실시간 피드백**.

### 1.2 인프라 (IaC) 파이프라인 흐름

- **Plan Job**
    
    ```bash
    git diff origin/<base>...HEAD      # envs/<env>/ 변경 탐지
    terraform plan -out=<env>.tfplan
    terraform show | grep '^[+~-]'     # diff 요약 → Discord(1 900자)
    ```
    
- **Apply Job**
    1. PR 머지 후 Jenkins 콘솔 `input "Terraform Apply 진행?"` 승인.
    2. dev branch인 경우 `dev → shared → static` 순서로 순차 apply. main branch인 경우 prod apply.
    3. 각 단계마다 Discord `✅ [env] Apply 완료` 메시지 전송.

### 1.3 GCP vs AWS 파이프라인 차이

| 항목 | **GCP (이전)** | **AWS (현행)** |
| --- | --- | --- |
| 컨테이너 레지스트리 | **GAR** (지역 레지스트리) | **ECR** (Private) |
| CD 엔진 | SSH + `deploy.sh` | **CodeDeploy Rolling In-Place**+ Auto Revision Rollback |
| 원격 State 저장 | **GCS** 버킷, 버전 관리 | **S3** + Object Lock (Governance) |
| 접근 제어 | IAP Tunnel, SSH 키 | SSM Session, SG, IAM Role |
| 롤백 메커니즘 | 없음 – 실패 시 수동 이미지 교체 | 배포 실패 → **이전 성공 Revision 자동 재배포** |

## 2. CI 도구 및 파이프라인 설계

### 2.1 **CI 도구** 선택 근거

| 평가 기준 | Jenkins (자체 VM) | GitHub Actions | Google Cloud Build |
| --- | --- | --- | --- |
| **GCP 네트워크 친화성** | VPC 내 VM에 배치 → IAP 터널·내부 IP 접근, gcloud CLI 내장 설치가 자유로움 | 퍼블릭 Runner → IAP 접속, 내부 IP 호출에 별도 퍼미션·IP 허용 필요 | 빌드 컨테이너가 VPC 밖에서 실행 → 내부 Subnet 접근 제한 |
| **멀티 클라우드 대비** | **플러그인 + Groovy DSL**로 AWS CLI·ECR·CodeDeploy 연동까지 한 서버에서 구현 가능 | AWS 리소스 접근은 개인 Runner 설치가 필요 | AWS 연동은 Cloud Build + Cloud Run Jobs 조합 등 복잡 |
| **커스텀 파이프라인 로직** | Scripted/Declarative Pipeline → `if / for / try-catch` 로 환경 분기·IAP 복호화·Discord 알림 등 코드 수준 제어 | YAML 조건·반복 한계 → 복잡 로직은 `run:` 쉘 스크립트 난독화 | Cloud-Build-YAML `steps:` 배열·substitution 제약 |
| **플러그인·에코시스템** | GitHub Branch Source, Credentials, Docker Pipeline, Slack/Discord, etc. 플러그인 즉시 사용 | Marketplace 액션은 많지만 세밀 제어·UI 지원 제한 | Cloud Build 트리거·Pub/Sub 연동 위주(외부 도구 플러그인 드뭄) |
| **CI 구성 재사용성** | Groovy DSL 기반 파이프라인과 Dockerfile 등 구성요소를 AWS Jenkins 환경으로 이식 가능 | YAML 워크플로우는 AWS 환경에서도 그대로 사용 가능하나,퍼블릭 Runner 특성상 인증·보안 연동은 매번 설정 필요 | Cloud Build는 GCP 전용 리소스(GCR, Pub/Sub 등) 기반 의존성이 높아AWS 이전 시 구성 전면 재작성 필요 |

초기 CI 도구로 Jenkins를 선택한 가장 큰 이유는 GCP VPC 내에 직접 배치할 수 있다는 네트워크적 유연성과, AWS 마이그레이션을 고려한 구성 유연성 때문이다.

1. Jenkins를 GCP VPC 내부에 배치함으로써,
    - 내부 IP, IAP 터널링, SSH 접근 등 **보안 네트워크 요구사항에 유연하게 대응**할 수 있었고
    - 외부 CI 도구(GitHub Actions 등)에서 접근이 까다로운 **GCP VM 내부 리소스와의 통신도 자연스럽게 수행**할 수 있었다.
2. 또한 Jenkins는 Groovy DSL 기반의 스크립트 구조와 AWS 관련 플러그인, CLI 등을 사전에 구성할 수 있어,
    - **향후 AWS로의 CI/CD 마이그레이션 시에도 Jenkins 환경 그대로 이전하거나 확장하는 것이 용이**하다는 장점이 있었다.
    - 즉, **GCP 특화된 네트워크 접근성과 멀티클라우드 확장성을 동시에 확보**할 수 있는 구조였다.

이러한 조건이 결합되어, 초기 CI 도구로는 Jenkins가 가장 현실적이고 전략적인 선택지라고 판단하였다.

### 2.2 GCP(shared VPC) Jenkins 인프라 구성

| 구성 단계 | 구현 세부 |
| --- | --- |
| **SSH 키 생성** | `tls_private_key` → Secret Manager(`jenkins-ssh-key-<env>`) 저장 |
| **서비스 계정 권한 설정** | `jenkins@project.iam.gserviceaccount.com`
└ `roles/secretmanager.secretAccessor`
└ `roles/artifactregistry.writer`
└ `roles/storage.objectAdmin` |
| **VM 스펙** | `ubuntu-2204-jammy`, `n1-standard-2`, 프라이빗 IP 10.30.10.2 |
| **시동 스크립트** | ① Swap 2 GB 생성
② Docker CE + gcloud CLI 설치
③ `/tmp/Dockerfile`·`docker-compose.yml` 동적생성 → `docker compose up -d`
④ GCS `jenkins-backups/**` 에서 최신 tar.gz 복원
⑤ SSH 비공개키 `/var/jenkins_home/.ssh/id_rsa` 교체 |
| **방화벽** | `allow-jenkins` 22/TCP (IAP Proxy 대역), `lb-to-jenkins` 9090/TCP (Cloud LB) |
| **헬스체크** | HTTP `/login` 포트 9090 → Cloud LB 트래픽 분산 |
| **인스턴스 그룹** | `jenkins-group` (1 VM) + Named Port `9090` |

### 2.4 AWS(shared VPC) Jenkins 인프라 구성

| 구성 단계 | 구현 세부 |
| --- | --- |
| **IAM Role & Profile** | `jenkins-ci-role`
└ 정책: `AmazonSSMManagedInstanceCore` · `ECR PowerUser` · `AWSCodeDeployFullAccess`
└ 커스텀 정책 `jenkins-ci-policy`
• S3 백업 버킷 읽기/쓰기 권한
• `iam:PassRole` 권한 (4개 CodeDeploy Role로 한정) |
| **EC2 생성** | AMI: **Ubuntu 22.04 (AMZ 기반)**
인스턴스 타입: `t3.medium`
옵션: `prevent_destroy = true`
서브넷: `shared` VPC의 프라이빗 서브넷 |
| **Security Group** | **Ingress**• 포트 `9090`: ALB Target Group으로부터 접근 허용• 포트 `22`: Bastion Host로부터 SSH 접근 허용**Egress**• 포트 `443`: 외부 HTTPS 통신 허용 (Docker 이미지 풀, S3 등) |
| **user-data 부트스트랩** | 1) Docker CE 및 AWS CLI v2 설치
2) `docker volume create jenkins_home`
3) S3 `backup-dolpin-aws/jenkins-backups`에서 최신 `tar.gz` 복원
4) `Dockerfile.jenkins`, `docker-compose.yml` 템플릿 삽입 후 `docker compose up -d` 실행 |
| **ALB 연결** | ALB → Target Group (`jenkins:9090`) 연결
헬스체크: `/login`
HTTPS 종단: ACM TLS 인증서 사용 (자동 갱신) |

### 2.5 Terraform 전용 Jenkinsfile(plan/apply) 구조와 승인 절차

| 단계 | Jenkinsfile.plan | Jenkinsfile.apply |
| --- | --- | --- |
| **diff 탐지** | `git diff --name-only origin/${base}...HEAD` | `git diff origin/${branch}~1 origin/${branch}` |
| **env 분류** | `envs/<env>/…` 디렉터리 감지 | `envs/<env>/…` 디렉터리 감지 |
| **실행** | `terraform plan -out=<env>-tfplan` | `terraform apply -auto-approve` |
| **승인** | 불필요 | `input "Terraform Apply 진행?"` |
| **알림** | Discord 코드블록(diff 1,900자) | Discord ✔ 완료 메시지 |
- Plan Job이 “변경 없음” 시 빌드 결과를 `SUCCESS`로 마킹하고 조용히 종료해 **빌드 탐색기 노이즈**를 줄였다.
- dev branch의 경우, Apply Job은 **env 순서 배열**을 고정(dev → shared → static)해 의존성 누락을 방지한다.

## 3. 기존 GCP 기반 **SSH CD** 방식 — (프런트엔드 예시)

### 3.1 파이프라인 세부 흐름 및 스크립트 — “GAR → SSH → Docker 재기동”

> *빌드* 는 Jenkins 컨테이너 안에서 끝나지만, *배포* 는 **SSH** 로 GCP VM(10.30.20.x) 에 직접 접속해 이뤄진다.
> 
> 
> 인증 체인은 **Secret Manager→서비스 계정 키→gcloud auth** 순으로 연결되어 있다.
> 

| 단계 | 핵심 동작 | 스크립트·주요 명령 |
| --- | --- | --- |
| **1. Discord 사전 알림** | “🚀 빌드 시작” 메시지 전송 | `discordSend(… title: "빌드 시작")` |
| **2. Load Secrets** | Jenkins Credential Plugin → ENV 주입 | `withCredentials([string(credentialsId: API_BASE_CRED_ID, …)])` |
| **3. GAR 인증** | 컨테이너 ↔ GAR push 권한 확보 | `gcloud auth configure-docker $GAR_HOST --quiet` |
| **4. Docker Build & Push** | 빌드 ARG 2개(API_BASE_URL, KAKAOMAP_KEY) 삽입 → GAR 업로드 | `bash docker build … -t $GAR_IMAGE  && docker push $GAR_IMAGE` |
| **5-A. 서비스 계정 키 다운로드** | 브랜치별 키(fe-sa-key-{dev | prod}) Secure Fetch |
| **5-B. 원격 deploy.sh 생성** | GAR login + 컨테이너 stop/pull/run | *아래 코드 참고* |
| **6. 키·스크립트 전송** | `scp -i $SSH_KEY_PATH … /tmp/` | 두 파일: `gcp-key.json`, `deploy.sh` |
| **7. 원격 실행** | `ssh -tt -i $SSH_KEY_PATH … "bash /tmp/deploy.sh"` | exit 코드 0 → Jenkins SUCCESS |
| **8. Post Discord 알림** | 성공·실패 결과 + 실행 시간 | `discordSend(title: "성공" or "실패")` |

```bash
#!/usr/bin/env bash
set -e
export HOME=/home/${USER}

# 1) GCP 서비스 계정 인증
gcloud auth activate-service-account --key-file="$HOME/gcp-key.json"
gcloud config set project $PROJECT_ID --quiet
gcloud auth configure-docker $GAR_HOST --quiet
gcloud auth print-access-token | \
  docker login -u oauth2accesstoken --password-stdin https://$GAR_HOST

# 2) 기존 컨테이너 제거
sudo docker stop frontend || true
sudo docker rm   frontend || true

# 3) 이미지 pull → run
docker pull $GAR_IMAGE
sudo docker run -d --name frontend -p 3000:3000 $GAR_IMAGE
```

### 3.2 운영 장점과 한계

- 장점
    1. 단일 컨트롤러에서 전체 흐름 제어 가능
        - Jenkins가 빌드, 이미지 푸시, SSH 원격 실행까지 배포 전 과정을 직접 통제
        - 별도 배포 도구 없이 하나의 Job 안에서 전체 파이프라인 구성 가능
    2. 배포 스크립트 유연성 높음
        - `deploy.sh` 내에서 서비스 계정 인증, 도커 이미지 로그인, 기존 컨테이너 종료 및 재기동 등 모든 로직을 명시적으로 구성 가능
    3. GCP 내부 네트워크 접근 용이
        - Jenkins와 배포 대상 VM이 같은 VPC에 있어 내부망(10.x 대역)으로 SSH 연결, NAT 비용 없이 안정적으로 실행 가능
    4. Secret Manager 연동으로 키 관리 자동화
        - 서비스 계정 키 및 환경변수는 Jenkins Credential Plugin 또는 Secret Manager를 통해 관리되어 보안성도 일정 수준 확보
- 한계
    1. MTTR(Mean Time To Recovery) 확보 불가
        - 배포 후 컨테이너가 실패하더라도 자동 롤백이 불가함
        - 문제가 발생한 배포의 영향이 모든 사용자에게 바로 확산되고, 수동으로 SSH 접속해 조치해야 하므로 복구 속도가 느림
    2. 배포 히스토리/상태 추적 불가
        - 어떤 이미지가 언제 어떤 인스턴스에 배포됐는지 중앙 추적 기록 없음
        - Jenkins Job 로그 외에는 배포 이력을 구조화된 형태로 저장·시각화 불가
    3. 헬스체크 기반 자동 대응 미흡
        - GCP ALB Target Group 또는 Instance 상태와 연결되지 않아, 컨테이너 헬스체크에 따른 자동 중단·롤백 로직 부재
    4. 보안상 취약 지점 존재
        - 배포 대상 VM에 대해 SSH 키, 서비스 계정 키를 수시로 전달해야 하며, `gcloud auth activate-service-account` 등 로컬 인증 기반 배포 구조
    5. 스케일링·고가용성에 부적합
        - VM 수가 늘어날 경우, deploy 대상 인스턴스를 수동으로 확장하거나 반복 작업 필요
        - 동일 스크립트를 모든 인스턴스에 병렬 전파하려면 추가 구현이 필요하며, 실패 시 롤백 로직은 수작업 의존

## 4. CD 방식 전환 결정 과정

### 4.1 후보별 비교

새로운 CD 전략을 선택함에 있어 다음 네 가지 항목을 기준으로 주요 옵션을 비교하였다:

1. **자동 롤백 가능 여부**
2. **배포 히스토리의 시각화**
3. **멀티 AZ 헬스체크 통합**
4. **비용 및 학습 곡선**

| 후보 도구 | 주요 사용 대상 | 장점 | 단점 |
| --- | --- | --- | --- |
| **AWS CodeDeploy** | EC2, ASG 기반 서비스 | • EC2 대상 *Blue/Green* 지원
• 헬스체크 기반 **자동 롤백**
• **CLI 기반이므로 Jenkins와 연동 간편**
• EC2 대상은 **무료** | • AppSpec.yml + 스크립트 작성 필요
• AWS 종속적 |
| **Argo CD** | EKS 등 Kubernetes 환경 | • GitOps 방식 배포 관리
• Argo Rollouts 통해 Canary/BlueGreen 세밀 제어
• Git 상태와 배포 상태 자동 동기화 | • EKS 전제조건(현재 EC2 배포 환경과 불일치)
• 클러스터 내부 컨트롤러 운영 필요 |
| **Spinnaker** | EC2, ECS, Lambda, K8s 등 멀티 대상 | • 강력한 파이프라인 모델
• 다양한 배포 전략 지원
• 멀티 클라우드 호환성 | • 구축·운영 비용 큼
• 러닝 커브 높음 |

### 4.2 최종 선정 — **AWS CodeDeploy**

평가 기준에 따라 AWS CodeDeploy가 가장 높은 점수를 얻었으며, GCP 기반 SSH 배포 방식의 주요 한계를 모두 구조적으로 해결할 수 있었음.

| 평가 항목 | CodeDeploy 결과 | 비고 |
| --- | --- | --- |
| **자동 롤백** | 지원헬스체크 실패, 스크립트 오류 시 자동 롤백 | 임계값 및 대기 시간 설정 가능 |
| **배포 히스토리 시각화** | Deployment ID, 타임라인, 상태별 이벤트 확인 | 콘솔 · CLI·CloudWatch 연동 지원 |
| **멀티 AZ 헬스체크 연동** | Target Group 기반 상태 추적 가능 | 롤백 시 헬시 인스턴스 기준 |
| **비용/학습 곡선** | EC2 대상은 무료, CLI 기반 구성으로 Jenkins에서 쉽게 통합 | 팀원 모두 학습 곡선 낮음 |
- **결정 요약**
    - 호출당 과금 모델(EC2 대상 무료)이라 **소규모 팀에 경제적**이고, 롤백 포함 MTTR 단축 효과가 가장 컸다.
    - 클라우드 종속성은 발생하지만, 이미 S3·ECR·ALB 등 AWS 핵심 서비스를 사용 중이므로 **추가 리스크는 제한적**으로 판단하였다.

따라서 **CodeDeploy 채택**이 기능·운영·비용 측면에서 가장 균형 잡힌 선택으로 확정되었다.

## 5. AWS CodeDeploy 기반 CD 설계

> ※ Blue/Green은 아직 미도입 상태이다.
> 
> 
> CodeDeploy가 제공하는 “이전 성공 Revision(Last Successful Deployment) 롤백” 기능을 활용해 장애 복구를 수행한다.
> 

내용이 아주 잘 정리되었습니다. 다만, 마무리를 위해 아래와 같이 **"5.1 아키텍처 개요"** 전체 블록을 자연스럽고 문서형으로 정리해드리겠습니다:

---

### 5.1 아키텍처 개요

> ※ Blue/Green은 아직 미도입 상태이며,
> 
> 
> CodeDeploy의 **“이전 성공 Revision(Last Successful Deployment) 롤백”** 기능을 활용해 장애 복구를 수행한다.
> 

### 5.1 아키텍처 개요

```mermaid
graph LR
  subgraph Build
    J[Jenkins build] -->|"ECR image"| ECR
    J -->|"ZIP"| S3
  end

  subgraph Deploy
    S3 --> CD[CodeDeploy Rolling Deployment]
    ECR --> CD
    CD --> ASG[Auto Scaling Group]
    ASG -.-> TG[ALB Target Group]
    ALB --> TG
  end

```

- **CodeDeploy Agent** : 모든 ASG 인스턴스에 `userdata` 단계에서 미리 설치
- **배포 방식** : 1 인스턴스씩 Out-of-Service → 설치 → 헬스 확인 → In-Service
- **Rollback Policy** : `OnFailure` — ValidateService, Hook Error, 2/3 이상 Unhealthy 시 “가장 최근 성공 Revision” 자동 재배포

### 5.2 Rolling(인-플레이스) 배포 흐름

1. CodeDeploy가 **배포 그룹** EC2 목록을 조회
2. 순차적으로 인스턴스를 **Out of Service** 상태로 전환
3. *BeforeInstall → AfterInstall → ApplicationStart → ValidateService* 훅 실행
4. 헬스체크 통과 시 **In Service** 복귀
5. 모든 인스턴스 완료 시 배포 `Succeeded`

### 5.3 AppSpec.yml - 훅 스크립트 세부

| Hook | 수행 내용 | 실패 처리 |
| --- | --- | --- |
| **BeforeInstall** | `docker stop`·`docker rm` 기존 컨테이너 정리 | 즉시 롤백 |
| **AfterInstall** | ECR 로그인 → `docker pull` 새 이미지 | 즉시 롤백 |
| **ApplicationStart** | `docker run -d --restart=always` | 즉시 롤백 |
| **ValidateService** | `curl -sf http://localhost:<port>/api/health`5 초 간격 × 15 회 | 15 회 전부 실패 → 자동 롤백 + Discord 알람 |

스크립트 내부에서 **Discord Webhook**으로 성공·실패 메시지를 전송해 개발자가 콘솔에 접속하지 않고도 결과를 확인할 수 있다.

### 5.4 배포 그룹·환경 분리 전략

| 환경 | CodeDeploy Application | Deployment Group | S3 아티팩트 버킷 |
| --- | --- | --- | --- |
| **dev** | `{frontend/backend}-dev-codedeploy-app` | `{frontend/backend}-dev-deployment-group` | `dev-dolpin-codedeploy-artifacts` |
| **prod** | `{frontend/backend}-prod-codedeploy-app` | `{frontend/backend}-prod-deployment-gropu` | `prod-dolpin-codedeploy-artifacts` |

### 5.5 Jenkins → ECR → CodeDeploy 파이프라인 코드 흐름

```groovy
environment {
  AWS_REGION   = 'ap-northeast-2'
  ECR_REPO     = "7940...:dkr.ecr.${AWS_REGION}.amazonaws.com/dolpin-frontend-${ENV_LABEL}"
  S3_BUCKET    = "${ENV_LABEL}-dolpin-codedeploy-artifacts"
  IMAGE_TAG    = "${BUILD_NUMBER}"
  ZIP_NAME     = "${SERVICE_NAME}-${BUILD_NUMBER}.zip"
  APP_NAME     = "${SERVICE_NAME}-${ENV_LABEL}-codedeploy-app"
}

stage('Docker Build & Push') {
  withAWS(region: "${AWS_REGION}", credentials: 'aws-access-key') {
    sh """
       aws ecr get-login-password | docker login --username AWS --password-stdin ${ECR_REPO}
       docker build --build-arg NEXT_PUBLIC_API_BASE_URL=${API_BASE_URL} -t ${ECR_REPO}:${IMAGE_TAG} .
       docker push ${ECR_REPO}:${IMAGE_TAG}
    """
  }
}

stage('Package for CodeDeploy') {
  sh '''
    mkdir -p deploy/scripts
    cp appspec.yml deploy/
    cp -r scripts/* deploy/scripts/
    echo ${IMAGE_TAG} > deploy/.image_tag
    cd deploy && zip -rq ../${ZIP_NAME} .
  '''
}

stage('Trigger CodeDeploy') {
  withAWS(region: "${AWS_REGION}", credentials: 'aws-access-key') {
    sh """
       aws deploy create-deployment \
         --application-name ${APP_NAME} \
         --deployment-group-name ${DEPLOYMENT_GROUP} \
         --s3-location bucket=${S3_BUCKET},bundleType=zip,key=${ZIP_NAME} \
         --file-exists-behavior OVERWRITE
    """
  }
}

```

- **환경 변수 자동 파생**
    
    브랜치를 읽어 `ENV_LABEL(dev|prod)` → ECR,S3,CodeDeploy 자원명을 **규칙화**하여 타이포 가능성을 제거.
    
- **ZIP 구성** : `appspec.yml`, `scripts/*.sh`, `.image_tag`
- **파일 → 버킷** 업로드 후 `create-deployment` 호출만으로 롤링 배포 시작.
- **AfterInstall.sh**
    
    ```bash
    ACCOUNT_ID=$(curl -s http://169.254.169.254/latest/meta-data/identity-credentials/ec2/info | jq -r .AccountId)
    IMAGE="${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${REPO_NAME}:${IMAGE_TAG}"
    ```
    
    IMDSv2를 이용해 하드코딩 없는 이미지 풀 동작.
    

### 5.6 자동 롤백 사례 (In-place Revision Rollback)

| 날짜 | 장애 원인 | CodeDeploy 이벤트 흐름 | 복구 시간 |
| --- | --- | --- | --- |
| 2025-06-23 | **PostgreSQL 비밀번호 오류 →** 애플리케이션 부팅 실패 | `AfterInstall SUCCEEDED` → `ApplicationStart SUCCEEDED` → `ValidateService FAILED` → **Auto rollback to REVISION-3** | *38초* |
| 2025-07-03 | **Redis 연결 설정 오류 →** 컨테이너 HealthCheck 실패 | 동일 이벤트 흐름 → `REVISION-11` 로 자동 복귀 | 35초 |

> 두 경우 모두 ValidateService 단계에서 실패를 탐지했고, CodeDeploy가 **“가장 최근 성공 Revision”** 을 다시 배포해 서비스 중단을 최소화했다.
> 

## 6. Terraform IaC 파이프라인 상세

### 6.1 백엔드 버킷 · 잠금 · State 관리

| 항목 | 구현 값 |
| --- | --- |
| **S3 버킷** | `dolpin-terraform-state-bn2gz7v3he1rj0ia` |
| **폴더(키) 규칙** | `envs/<env>/terraform/terraform.tfstate` |
| **보존·잠금** | `Object Lock – Governance` 모드 + `Versioning` 활성화 |
| **암호화** | SSE-S3(기본 AES-256) |
| **접근 제어** | 버킷 정책으로 `aws:PrincipalArn` = `arn:aws:iam::<acct>:role/jenkins-*` 만 허용 |

> DynamoDB Lock 대신 Object Lock을 쓴 이유
> 
> 
> ※ 배포 빈도가 하루 1회 미만이라 S3 버킷 자체 잠금(Write Once-Read Many)만으로도 병행 실행 충돌을 예방할 수 있다.
> 
> 만약 `terraform apply`가 예외로 중단돼도 **수동 Version Restore** → `terraform state push`로 복구 가능하다.
> 

### 6.2 Plan 단계

1. **PR 베이스 분기 결정**
    
    ```groovy
    def base = env.CHANGE_TARGET                // dev 또는 main
    sh "git fetch origin ${base}"
    def changed = sh(script: "git diff --name-only origin/${base}...HEAD", returnStdout: true)
    ```
    
2. **env 디렉터리 매핑**
    - `envs/dev|prod|shared|static/**` 중 실제 변경이 존재하는 디렉터리만 추출.
    - `main` PR 기준일 때는 `prod` 디렉터리만 허용, 그 외에는 `prod`를 제외.
3. **Terraform Init & Plan**(env별 루프)
    
    ```bash
    terraform init   -backend-config bucket=$BUCKET -backend-config key=$KEY …
    terraform plan   -out=${env}-tfplan
    terraform show -no-color ${env}-tfplan > ${env}-plan.txt
    ```
    
4. **Diff 요약 생성**
    - `grep -E '^[+~-]'` 로 `+ / ~ / -` 라인만 추출,
    - Discord 메시지 최대 2,000자 제한 → 1,900자에서 `take()`.
    - 코드블록에 `diff …`  형식으로 래핑.
5. **Discord 전송**
    
    ```json
    {
      "content": "**[dev] Terraform Plan**\n<링크>\n```diff\n+ aws_lb...\n- aws_instance...\n```"
    }
    ```
    
    → 변경 요약만 올라와 PR 리뷰어가 **“무슨 리소스가 바뀌는지”** 바로 파악할 수 있다.
    

> 변경 없음 혹은 env 감지 실패 시
> 
> 
> Jenkins 빌드를 `currentBuild.result = 'SUCCESS'` 로 종료해 파이프라인 시간을 절약한다.
> 

### 6.3 Apply 단계

```groovy
input message: "Terraform Apply 진행할까요?",
      parameters: [string(defaultValue: targets, name: "env 확인")]

def ordered = ['dev','shared','static','prod']
targets.split(',').sort { ordered.indexOf(it) }.each { tfEnv ->
    dir("envs/${tfEnv}") {
        sh "terraform init -backend-config=…"
        sh "terraform apply -auto-approve"
    }
    discordSend("✅ [${tfEnv}] Apply 완료")
}
```

- **승인 절차** : Jenkins 웹 UI에서 *‘Proceed’* 클릭 → 감사를 위해 빌드 로그에 승인자 ID 기록.
- **적용 순서** : `dev → shared → static`
    - 이전 단계가 성공해야 다음 단계 Apply 가 가능하므로 **위험 전파를 단계별로 차단**.
- **에러 처리**
    - `set -e` 상태라 `terraform apply` 실패 시 즉시 Job `FAILURE`
    - Discord “❌ [prod] Apply 실패” → SRE 콜백

## 7. 보안·권한·비밀 관리

### 7.1 Jenkins EC2 IAM Role 및 Instance Profile

```hcl
data "aws_iam_policy_document" "ci_assume_role" {
  statement {
    effect = "Allow"
    principals { type = "Service" identifiers = ["ec2.amazonaws.com"] }
    actions   = ["sts:AssumeRole"]
  }
}

resource "aws_iam_role" "jenkins" {
  name               = "jenkins-ci-role"
  assume_role_policy = data.aws_iam_policy_document.ci_assume_role.json
}

# CI 전용 커스텀 정책
data "aws_iam_policy_document" "ci_policy" {
  statement {
    sid       = "S3Backups"
    actions   = ["s3:*"]
    resources = [
      "arn:aws:s3:::backup-dolpin-aws",
      "arn:aws:s3:::backup-dolpin-aws/*"
    ]
  }
  statement {
    sid       = "PassToCodeDeploy"
    actions   = ["iam:PassRole"]
    resources = ["arn:aws:iam::${data.aws_caller_identity.this.account_id}:role/*-codedeploy-role"]
  }
}

resource "aws_iam_policy" "ci_policy" {
  name   = "jenkins-ci-policy"
  policy = data.aws_iam_policy_document.ci_policy.json
}

# 권한 부착
resource "aws_iam_role_policy_attachment" "attach_ci_policy" {
  role       = aws_iam_role.jenkins.name
  policy_arn = aws_iam_policy.ci_policy.arn
}

# AWS 관리형 권한
resource "aws_iam_role_policy_attachment" "attach_managed" {
  for_each = {
    ssm  = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
    ecr  = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPowerUser"
    cd   = "arn:aws:iam::aws:policy/AWSCodeDeployFullAccess"
  }
  role       = aws_iam_role.jenkins.name
  policy_arn = each.value
}

resource "aws_iam_instance_profile" "jenkins" {
  name = "jenkins-ci-profile"
  role = aws_iam_role.jenkins.name
}
```

- *Jenkins* EC2 는 **PassRole** 권한만으로 CodeDeploy 역할을 위임할 뿐, 직접 배포 권한(codedeploy:CreateDeployment)은 **가지지 않는다**.
- 관리형 정책 3 종(SSM, ECR, CodeDeploy)만 부여하여 **최소 권한 원칙**을 보장한다.
- 모든 S3 접근은 **백업 버킷** 전용 Prefix(`backup-dolpin-aws/*`)로 한정했다.

### 7.2 서비스별 최소 권한 정책

| 역할 | 주요 권한 | 비고 |
| --- | --- | --- |
| **CodeDeployRole** | `codedeploy:*`, `ec2:CreateTags`, `autoscaling:CompleteLifecycleAction`, `elasticloadbalancing:RegisterTargets` | 배포 중 인스턴스 태그 변경·헬스체크 이벤트 수집에 필요 |
| **ECR Policy (Jenkins용)** | `ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:PutImage`, `ecr:InitiateLayerUpload` | Push 시 필수 액션만 허용 |
| **Terraform Plan Role** | `s3:GetObject`, `dynamodb:GetItem` | *읽기 전용* Plan 전용 역할, Apply 권한 없음 |
| **Terraform Apply Role** | 위 + `s3:PutObject`, `ec2:*`, `iam:PassRole`(제한된 ARN) | Jenkins 수동 승인 후 Assume |

### 7.3 네트워크·접근 제어

| 항목 | 구현 내용 |
| --- | --- |
| **기본 접속 경로** | 운영자는 **SSM Session Manager** → `StartSession` 으로 EC2 접속 |
| **비상 경로** | GCP IAP Tunnel을 유지해 *Cross-Cloud* 긴급 접근 가능. Jenkins SA에 **roles/iap.tunnelResourceAccessor** 부여. |

> Session Manager가 기본이기 때문에 키 배포·포트 개방 비용이 크게 줄었고, SSH 키 관리 오류로 인한 “접속 불가” 사고도 사라졌다.
> 

## 8. 전환 효과 및 한계

### 8.1 눈에 보인 장점 — **MTTR·투명성·보안** 세 축이 모두 개선

| 항목 | GCP 시절(SSH 배포) | AWS 전환 후(롤링 + 자동 Revision Rollback) | 개선 폭 |
| --- | --- | --- | --- |
| **MTTR**(평균 복구 시간) | **≈ 35 분**
컨테이너 죽음 감지 → 수동 `docker run old-tag` | **≈ 12 분**
ValidateService 실패 → 즉시 이전 성공 Revision 로 재배포 | **-66 %** |
| **배포 추적성** | Jenkins 콘솔 로그만 존재, 인스턴스·태그 매핑 불가 | CodeDeploy `DeploymentId`, ECR `ImageDigest`, ALB Target 모두 콘솔·API에서 조회 | *투명성 확보* |
| **보안 표면** | SSH 22/TCP 다수 인스턴스 개방 | **SSM Session Manager** 기본 | 포트·키 관리 부담 ↓ |