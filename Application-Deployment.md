### **프로젝트 개요**

이 문서는 AWS 환경에서 ECS 기반 애플리케이션의 인프라(IaC)와 자동 배포 파이프라인을 설명합니다. Terraform을 사용하여 모든 인프라를 코드로 관리하고, GitHub Actions를 통해 CI/CD 파이프라인을 자동화하여, 안전하고 확장 가능한 서비스 운영 환경을 구축하는 것을 목표로 합니다.

### 핵심 요소

- **Infrastructure as Code (IaC): 코드형 인프라**
    
    버전 관리되는 코드를 통해 인프라를 100% 관리하여, 모든 변경 사항에 대한 일관성, 반복성, 그리고 명확한 감사 추적을 보장합니다.
    
- **Automated CI/CD Pipelines: 자동화된 CI/CD 파이프라인**
    
    모든 테스트, 보안 스캐닝, 배포 프로세스를 자동화하여, 인프라 업데이트를 빠르고 안전하게 제공할 수 있도록 합니다.
    
- **Security by Design: 설계 기반 보안**
    
    여러 AWS 계정과 서비스에 걸쳐 역할을 분리하고, 자동화된 보안 검사를 개발 워크플로우에 직접 내장하여, 기본적으로 안전한 환경을 구축합니다.
    
- **Scalability & Resilience: 확장성 및 복원력**
    
    사용자 수요에 따라 자동으로 확장되고 장애에 대한 복원력을 갖춘 견고한 아키텍처를 생성합니다.
    

### **구조 설계: 서비스별 상태 관리**

이 아키텍처의 가장 큰 특징은 각 인프라 구성요소를 독립된 Terraform 구조로 분리한 것입니다. 각 서비스는 자체 상태 파일(.tfstate)을 가지며, 이는 안정성과 독립성을 극대화합니다. 한 서비스의 변경이 다른 서비스에 미치는 영향을 최소화하고, 각 팀이 자신의 책임 영역에만 집중할 수 있도록 합니다.

---

### 목차 (Table of Contents)

1. **Home**
2. **아키텍처 및 배포 전략**
3. **서비스 상세 설명**
    - operation-team-account/deploy/ecr
    - prod-team-account/deploy/acm
    - prod-team-account/deploy/alb
    - prod-team-account/deploy/codedeploy
    - prod-team-account/deploy/ecs
    - prod-team-account/deploy/iam
    - prod-team-account/deploy/vpc
    - prod-team-account/deploy/waf