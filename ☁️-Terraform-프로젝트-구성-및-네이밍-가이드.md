# Terraform 프로젝트 구성 및 네이밍 가이드

## 1. 개요

이 문서는 Terraform 기반 멀티 클라우드 인프라 구축을 위한 디렉터리 구조, 상태 파일 관리, 버전 정책, 네이밍 규칙을 표준화하기 위해 작성되었다.

AWS와 GCP 환경을 분리하여 관리하며, 환경별 디렉터리와 공통 모듈 구조를 통해 유지보수성과 확장성을 높였다.

또한, 리소스와 변수, 태그 등에 일관된 명명 규칙을 적용하여 협업 및 자동화에 최적화된 인프라 운영을 지원한다.

## 2. 프로젝트 구조

Terraform 프로젝트는 AWS와 GCP 환경을 분리하여 구성하며, 각 환경(envs), 공통 모듈(modules), 그리고 빌드/배포 설정 등을 별도의 디렉터리로 관리한다.

### AWS 프로젝트 (`7-TEAM-DDB-TF-AWS`)

```
.github/
backend/
envs/
  ├── dev/
  ├── prod/
  ├── shared/
  └── static/
modules/
  ├── acm/
  ├── asg/
  ├── codedeploy/
  ├── ecr/
  ├── loadbalancer/
  ├── network/
  ├── rds/
  ├── redis/
  ├── route53/
  ├── s3_cloudfront/
  ├── s3_deployment/
  └── vpc_peering/
jenkinsfile/
.gitignore
.gitmessage.txt
```

### GCP 프로젝트 (`7-TEAM-DDB-TF-GCP`)

```
.github/
envs/
  ├── dev/
  ├── prod/
  ├── shared/
  ├── static/
  └── loadtest/
modules/
  ├── ai/
  ├── be/
  ├── cloud_sql/
  ├── cloud_storage/
  ├── dns/
  ├── fe/
  ├── gar/
  ├── nat_gateway/
  ├── network/
  └── vpc_peering/
secrets/
.gitignore
.gitmessage.txt
```

## 3. 버전 명세

본 프로젝트는 AWS 및 GCP 환경 모두에서 Terraform을 기반으로 인프라를 관리하며, 다음 버전의 Terraform과 Provider를 사용한다:

- **Terraform CLI 버전**: 1.11.4 → CLI 기능 및 상태 잠금 지원 기준 버전
- **AWS Provider 버전**: hashicorp/aws 5.99.1 → provider 변경에 따른 인프라 변화 방지를 위해 고정
- **GCP Provider 버전:** hashicorp/google 6.31.1 → GCS 백엔드, Cloud SQL, GCE 등 리소스 생성 시 호환성을 확보하기 위해 고정

모든 실행 환경(local, CI/CD)은 이 버전에 맞춰야 하며, 실제 설치된 provider 버전은 `.terraform.lock.hcl` 파일에 기록되어 재현성을 보장한다.

## 4. Terraform 상태 파일 관리

### 저장소 및 환경 분리

Terraform 상태 파일은 AWS S3 버킷에 저장되며, `dev`, `prod`, `shared` 등 **환경별 디렉터리로 구분**해 관리한다. 이를 통해 환경 간 충돌을 방지하고, 동시에 안정적인 병렬 작업이 가능해진다.

### 보안 및 복구 설정

상태 파일이 저장되는 S3 버킷은 다음 기준에 따라 구성되어 있다:

- **버전 관리(Versioning)**: 모든 변경 이력을 보존하여 언제든지 특정 시점으로 복원 가능
- **서버 측 암호화**: AES256 알고리즘 기반 암호화를 통해 보안 유지
- **퍼블릭 접근 차단**: 모든 퍼블릭 접근을 차단하여 외부 노출 방지

이를 통해 민감한 인프라 정보에 대한 **무단 접근을 방지하고**, 실수나 오류 발생 시 **과거 상태로의 복구가 가능하다**.

### 상태 파일 잠금(Locking)

Terraform v1.11.4 이상에서는 S3 backend 자체적으로 상태 잠금 기능을 제공하여, 별도의 DynamoDB를 구성하지 않아도 **동시 실행에 대한 충돌을 자동으로 방지**할 수 있다.

## 5. 네이밍 규칙

### 5.1 일반 원칙

| 항목 | 규칙 |
| --- | --- |
| 문자 사용 | 소문자(a–z), 숫자(0–9) |
| 구분자 | HCL 식별자: `snake_case` / 클라우드 리소스 이름: `kebab-case` |
| 명명 방식 | 단수 명사, 30자 이내 권장 |
| 중복 제거 | 리소스 블록 이름에 리소스 타입 중복 금지 |
| 환경 접미사 | 글로벌 리소스에만 `dev`, `prod` 등 접미사 사용 |

### 5.2 Terraform 리소스 블록 이름

- **snake_case** 사용
- **간결하고 의미 있는 단수 명사**로 작성
- 리소스 타입 중복 제거 (예: `aws_lb.backend` → O, `aws_backend_lb.backend` → X)
- 환경명은 name 속성에만 포함 (식별자에는 사용하지 않음)

### 5.3 리소스의 `name` 속성

- **kebab-case 사용**
- 패턴: `<component>-<type>-<env>` (type은 명확할 경우 생략 가능)
- 서비스별 길이 제한 준수
    - ELB ≤ 32, IAM ≤ 128, S3 ≤ 63

### 5.4 태그(tags) 규칙

- **태그 키**: snake_case
- **태그 값**: kebab-case 또는 PascalCase (한 방식으로 통일)

**필수 태그 키**

| 키 | 예시 값 | 설명 |
| --- | --- | --- |
| Name | `prod-backend-alb` | 콘솔에서 식별 가능한 이름 |
| environment | `dev`, `prod` | 환경 구분 |
| component | `backend`, `ai` | 논리 단위 |
| type | `alb`, `rds` | 리소스 타입 |
| managed_by | `terraform` | 관리 주체 명시 |

### 5.5 변수, 출력, 모듈 이름

- **snake_case** 사용
- 클라우드 벤더명을 포함하지 않음
- 변수 정의 시 필드 순서: `description`, `type`, `default`, `validation`

### 5.6 파일 및 디렉터리 이름

- 모든 이름은 **소문자 + kebab-case**로 작성
- 모듈과 환경 디렉터리 구조는 **논리적 경계 단위로 일치**시킴