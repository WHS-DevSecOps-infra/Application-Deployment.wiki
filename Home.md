## 1. 아키텍처 문서화 목적

본 문서는 200명 이하 규모의 초기 기업을 대상으로, AWS 기반 DevSecOps 아키텍처의 설계 원칙과 구현 방안을 체계적으로 정리한 가이드입니다.

문서의 목적은 다음과 같습니다:

- 안정적이고 보안이 내재화된 인프라 제공: 초기 기업이 별도의 전문 인력 없이도 안전한 클라우드 환경을 즉시 활용 가능
- 표준화된 환경 제시: IaC 기반으로 모든 리소스와 정책을 코드로 관리하여 환경 간 일관성을 확보
- 운영 효율성 강화: 배포 자동화, 보안 점검 자동화로 운영 리스크를 최소화
- 협업 기반 제공: 개발팀·운영팀·보안팀 간 원활한 협업이 가능한 프로세스 제공



## 2. DevSecOps가 무엇인가?

### 1) DevSecOps의 개념
**DevSecOps**는 **개발(Development), 운영(Operations), 보안(Security)을** 하나의 프로세스로 통합하는 접근 방식입니다. 즉, 보안은 더 이상 배포 후 검증하는 요소가 아니라, 개발 초기부터 코드와 자동화 파이프라인에 내재화된 필수 요소입니다.

이 프로젝트에서는 Terraform 기반 IaC, GitHub Actions CI/CD, 자동화된 보안 점검을 통해 이를 구현했습니다.

### 2) DevOps와의 차이점

구분 | DevOps | DevSecOps
-- | -- | --
핵심 목표 | 개발과 운영 자동화, 효율성 강화 | 개발·운영 + 보안 내재화, 규제 대응, 취약점 사전 차단
보안 접근 방식 | 배포 이후 점검(Post-Security) | 개발 단계에서 보안 검증(Shift-Left Security)
자동화 범위 | 빌드, 테스트, 배포 | 빌드, 테스트, 배포 + 보안 스캔(tfsec), 취약점 탐지, 정책 준수 검증


### 3) DevSecOps의 필요성

- 보안 인력 부족: 초기 기업은 전담 보안팀이 없는 경우가 많아 수동 검증은 비효율적
- 설정 실수 리스크: 하나의 권한 설정 오류나 잘못된 네트워크 구성 → 심각한 보안 사고로 이어질 수 있음
- Shift-Left 비용 절감: 초기 단계에서 보안 취약점 제거 → 사후 대응 비용 대비 훨씬 경제적임



## 3. 아키텍처 개요

- **전체 아키텍처 설계도**
<img width="100%" height="100%" alt="cloudfence-architecture" src="https://github.com/user-attachments/assets/d7e40853-9556-42ed-adfe-c7f0a0bc9537" />


- **아키텍처 동작 흐름**
    - **CI/CD 파이프라인**
        - 개발자가 GitHub Repository에 코드를 push
        - GitHub Actions가 실행되어 tfsec으로 보안 스캔 수행
        - 인증은 IAM OIDC를 통해 AWS에 위임
    - **인프라 프로비저닝**
        - Terraform을 통해 각 계정별 리소스 배포
        - Remote State는 Identity Account의 S3 버킷 + DynamoDB로 관리
    - **AMI 빌드 및 배포**
        - Packer가 표준 AMI 빌드
        - Ansible로 구성 관리 후 AMI Repository에 저장
        - ECS Task가 최신 AMI 또는 컨테이너 이미지 기반으로 실행
    - **로그 및 보안 모니터링**
        - 모든 API 로그는 CloudTrail에서 Operation Account의 S3 Log Bucket으로 전달
        - EventBridge가 이벤트 트리거 → Lambda가 처리 → OpenSearch로 분석 및 Slack 알림
        - Amazon Inspector가 EC2 및 컨테이너 취약점 스캔 후 결과 알림
    - **애플리케이션 트래픽 처리**
        - 외부 트래픽 → WAF → ALB → ECS 서비스로 라우팅
        - ECS는 Auto Scaling을 통해 컨테이너 워크로드 조정
### 1) 어카운트 개요

- **멀티 어카운트**
    
    AWS Multi-Account 전략은 역할별로 계정을 분리하고, 각 계정에 최소 권한을 적용해 보안과 운영 효율성을 강화하는 방법입니다. 이를 통해 보안 강화, 운영 단순화, 비용 가시성 확보, 확장성 보장이 가능합니다.
    

- **Management Account**
    - 역할
        - AWS Organizations 상위 관리 계정
        - IAM Identity Center를 통한 중앙 인증 관리
        - 감사 및 비용 관리
    - 주요 리소스
        - CloudTrail: 모든 계정의 API 활동 로깅
        - IAM Identity Center: 사용자 접근 제어
        - Cost & Usage Report, Cost Explorer: 비용 분석 및 보고
        - S3 & DynamoDB (Terraform State 관리)
    
- **Identity Account**
    - 역할
        - IAM Identity Center 기반 인증 및 접근 제어 관리
        - 조직 사용자 계정 및 권한 정책 중앙 관리
    - 주요 리소스
        - AWS Organizations
        - IAM Identity Center (Identity Store & SSO)
        - S3 & DynamoDB (Terraform State 관리)

- **Operation Account**
    - 역할
        - 중앙 로그 수집 및 운영 리소스 관리
        - 로그 분석 후 보안·운영 모니터링
    - 주요 리소스
        - CloudTrail
        - OpenSearch
        - Amazon EventBridge: 보안 이벤트 트리거
        - S3 CloudTrail Logs (로그 저장용 S3 버킷)
        - Lambda Log Processor (CloudTrail 로그 파싱 및 분석 처리)
        - AWS Lambda: 로그 처리 및 알림
        - Packer & Ansible: AMI 빌드 및 설정 관리
        - S3 & DynamoDB (Terraform State 관리)

- **Production Account**
    - 역할
        - 애플리케이션 실행 환경 제공
    - 주요 리소스
        - S3: 애플리케이션 아티팩트 저장
        - WAF + ALB: 트래픽 보안 및 로드밸런싱
        - ECS: 컨테이너 기반 애플리케이션 실행
        - Task Definitions: 애플리케이션 구성 정의



## 4. IaC

### 1) IaC 개요

IaC(Infrastructure as Code)는 인프라 구성을 코드로 정의하고 관리하는 방식입니다. DevSecOps 환경에서 IaC는 인프라 자동화와 보안 내재화를 구현하여, 운영과 개발 간의 불일치를 제거하는 핵심 요소로 작용합니다. 

**[IaC의 특징]**

- 자동화: 인프라 배포를 자동화하여 운영 효율성 극대화
- 일관성 보장: 동일한 코드를 통해 모든 환경에서 동일한 인프라 재현 능
- 투명성: 모든 변경 사항은 코드로 관리되어, Git을 통해 이력 추적 가능

### 2) IaC 필요성

- 기존 방식: 서버, 네트워크, 스토리지를 수동으로 설정하여, 작업 시간이 증가하고 인적 오류가 발생할 수 있었음
- 현대 환경: 클라우드 활용 확산으로 인해, 배포 빈도 및 환경 복잡성이 증가함

**[IaC 도입 효과]**

- 비용 절감 및 배포 속도 향상
- 인프라 구성의 표준화 및 일관성 확보
- 보안 강화 (암호화, 접근 제어 등 정책 코드화)
- 변경 사항 자동 추적 및 감사 로그 확보

### 3) 기술 스택

- IaC 도구: Terraform
- Backend: AWS S3 (State 저장), DynamoDB (State Lock)


### 4) Account Baseline

Account Baseline은 본 ****DevSecOps 아키텍처의 멀티 어카운트 구조에서 모든 계정에 공통으로 적용되는 보안 및 운영 표준 설정입니다. 이 설정은 IaC 기반으로 자동화되며, 각 계정의 안전성과 일관성을 보장합니다.

**[각 계정 기본 구성 요소]**

- S3 버킷: Terraform State 저장소 (각 계정의 리소스의 상태 파일을 저장함)
- DynamoDB 테이블: State Lock 관리 (동시 실행 방지)
- KMS Key: S3 암호화를 위한 고객 관리형 키
- IAM Role & Policy: 최소 권한 원칙 기반 Terraform 실행 권한

**[목적]**

- IaC 기반 인프라 관리 표준화
- 보안 내재화 (암호화, 접근 제어, 감사 로깅)
- 협업 시 충돌 방지 및 변경 이력 관리

### **5) Terraform State 관리**

Terraform은 인프라의 실제 상태를 State 파일에 저장하여 변경 사항을 추적합니다.

State 파일은 ‘Source of Truth’ 이므로 안전한 관리가 필수입니다.

**[Remote State 장점]**

- S3
    - 중앙 집중형 저장 방식: 모든 팀원이 동일한 State 파일을 참조하여 환경 불일치 방지
    - 멀티 환경 관리 용이: 계정별로 state를 분리하여 관리 가능
    - 협업 효율성 향상: 로컬 State 공유 불필요
- DynamoDB
    - State Lock: 동시 실행으로 인한 충돌 및 데이터 손상 방지

**[예시 Backend 설정]**
```hcl
# identity 계정의 state를 저장하는 S3 버킷의 baceknd 설정 
terraform {
  backend "s3" {
    bucket         = "cloudfence-identity-state"
    key            = "prod/terraform.tfstate"
    region         = "ap-northeast-2"
    dynamodb_table = "terraform-lock"
    encrypt        = true
  }
}
```



## 5. CI/CD

- CI/CD 정의 및 사용 목적
    - CI (Continuous Integration)
        - 개발자가 변경한 코드를 지속적으로 통합하여 충돌을 조기에 발견
    - CD (Continuous Deployment)
        - CI 이후의 코드를 자동화된 절차를 통해 운영 환경에 배포
    - 목적
        - 코드 변경 사항을 빠르게 검증하고 배포함으로써 배포 속도 향상
        - 자동화로 사람에 의한 실수 감소
        - 품질 유지 및 관리 효율화
- 사용 도구 및 기술
    - Github Actions
    - AWS Credential → OIDC (코드화 내용도 함께 명시)
    - infracost
    - trivy(tfsec)
- CI/CD 파이프라인 단계 설명
    - **ci.yml**
        - 단계별 설명
            - CI 코드 실행
                - main으로 PR이 날라오면 실행
                - 각 repository에서 사용하는 디렉토리의 경로가 변경되었을 경우에만 실행
                
                [변경된 파일 감지]
                
                - main 브랜치의 코드와 PR날린 코드를 비교해 변경된 파일을 감지
                - 디렉토리명과 IAM Role 키와 매핑
                - 변경된 디렉토리들 중 .tf 파일이 있는 디렉토리만 필터링
                    
                    이때 .tf 파일만 감지하는 이유는 각 repository에는 인프라 리소스 관련 파일 뿐만 아니라 ci.yml이나 템플릿,
                    
                - 변경된 디렉토리명을 matrix 에 담아 배열로 저장
                
                terraform ci 진행
                
                - OIDC를 통한 인증 진행
                - Terraform CLI를 설치
                - 보안스캐너인 tfsec을 설치하여 스캔 진행
                
                → HIGH 이상의 취약점 발견 시, 실행 실패
                
                → LOW와 MEDIUM의 경우, slack으로 알림 전송( 여기서 보완해야함> 단순히 보안 알림 정도면 부족함)
                
                - terraform init을 통한 백엔드 설정 초기화
                - 코드 포맷 및 문법 오류 검사
                - terraform plan을 통해 실제 배포 전 변경사항 확인 가능, 변경사항 적용 전 오류 확인 가능
                - PR comment를 통해 terraform plan 결과와 오류 내용, infracost 비용 분석 결과, drift 발생 시 확인 가능
        - [PR comment] Terraform Plan 결과 출력
            
            테이블에서 Plan의 상태, 실행한 파일의 경로와 시간을 파악할 수 있습니다. 
            
            - Status
                - success: Terraform plan 시 변경사항이 오류 없이 정상적으로 적용될 계획일 때 표시됩니다.
                - failed:  Terraform plan 시 변경사항이 정상적으로 적용되지 않고, 오류가 발생할 때 표시됩니다. 구체적인 오류 내용은 아래의 Plan Error에서 확인할 수 있습니다.
            - Directory: 변경된 인프라 파일 중 plan을 실행한 파일 경로를 표시합니다.
            - Executed At: Terraform plan 명령어가 실행된 날짜와 시간을 표시합니다.

<img width="100%" height="100%" alt="image1" src="https://github.com/user-attachments/assets/08e589a9-9422-452f-a6c6-8158956becc7" />


  1. 리소스 비용이 없는 경우

<img width="100%" height="100%" alt="image2" src="https://github.com/user-attachments/assets/496bb3b6-b694-4917-8634-c65bef07550a" />

  2. 리소스 비용이 나온 경우

<img width="100%" height="100%" alt="image3" src="https://github.com/user-attachments/assets/d2b72e29-ce19-42c4-9f71-4caffbc35f8a" />

- **cd.yml**
    - 단계별 설명
        - main 브랜치에 push 될 때 실행
        - 변경 경로 감지
            - dorny/paths-filter 액션으로 어떤 디렉토리가 변경되었는지 확인
            - 변경이 감지되면 해당 경로들을 matrix 형식으로 정리
            - .terraform 폴더나 modules 하위는 무시하도록 설정
            - 변경된 경로에 .tf 파일이 1개 이상 있어야 적용
        - matrix 기반 반복 실행 (terraform apply)
            - 각 변경 디렉토리에 대해 반복적으로 terraform 적용
            - OIDC 기반으로 각 AWS 계정에 인증 후 적용