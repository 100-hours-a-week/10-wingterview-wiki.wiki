# 프로젝트 이름 Cloud Wiki
### [서비스 바로가기](여기에_서비스_URL_삽입)  
[Cloud Repository](https://github.com/100-hours-a-week/10-team-matching_quiz-cloud)

<br />

## 목차
> - [개발 일정](#개발-일정)  
> - [컨벤션 룰](#컨벤션-룰)  
> - [트러블 슈팅](#트러블-슈팅)  
> - [인프라 아키텍처](#인프라-아키텍처)  
> - [서비스 구성 및 리소스 관리](#서비스-구성-및-리소스-관리)  
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)  
> - [모니터링 및 관리 도구](#모니터링-및-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드  
> 예시 <br>
1. EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 
end_of_line | lf | 
indent_style | space | 
insert_final_newline | true | 
trim_trailing_whitespace | true | 
max_line_length | 120 | 

### 2. Infra Code Style (예: Terraform / YAML / Shell)

항목 | 규칙
-- | --
리소스 명명 규칙 | kebab-case 사용 (예: `ec2-web-prod`)  
모듈 구조 | 기능/도메인 단위로 분리  
변수명 | snake_case 사용  
출력 변수 (outputs) | 명확하고 일관된 snake_case  
들여쓰기 | 2 spaces 또는 4 spaces (언어에 맞게 설정)  
주석 스타일 | 주요 리소스마다 설명 필수  
provider 버전 고정 | yes  
IAM 정책 | 최소 권한 원칙 적용  

### 3. 커밋 메시지 컨벤션  
> 예시 <br>

** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
build | 인프라 빌드 관련 변경  
chore | 설정 파일 변경, 사소한 수정  
docs | 문서 수정  
feat | 신규 클라우드 리소스 추가  
fix | 리소스 설정 오류 수정  
refactor | 리소스 구성 변경  
style | 포맷 변경 등 비기능 수정  
test | 테스트 리소스 추가  
deploy | 배포 및 파이프라인 관련 수정  

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: S3 버킷 퍼블릭 접근 차단 설정 추가 (#22)

S3 버킷의 정책을 수정하여 공개 접근 방지

</code></pre>

### 4. 추가 규칙  
> 예시 <br>
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 인프라 품질을 유지하고 원활한 협업을 진행합시다!</p>
<!-- notionvc: template-id-placeholder -->

<br />

## 트러블 슈팅
- [1. Terraform apply 시 provider mismatch 오류 해결](링크)
- [2. EC2 SSH 연결 실패 원인 및 해결](링크)

<br />

## 인프라 아키텍처
> 아키텍처 다이어그램 또는 링크 삽입  
- VPC, Subnet, NAT Gateway 구성  
- 보안 그룹 및 IAM 역할 설계  
- 지역 및 가용영역 배치 전략

<br />

## 서비스 구성 및 리소스 관리
1. [S3 버킷 및 스토리지 정책](링크)  
2. [EC2 / ECS 구성 및 오토스케일링](링크)  
3. [RDS / DynamoDB / 기타 DB 구성](링크)  
4. [Lambda 및 이벤트 드리븐 아키텍처](링크)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성  
- GitHub Actions 또는 GitLab CI 기반 IaC 자동 배포  
- 환경 분리 (dev / staging / prod)  
- Terraform Plan/Apply 자동화 및 PR 승인 트리거  
- ArgoCD / FluxCD 등 GitOps 구성 가능

<br />

## 모니터링 및 관리 도구  
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| AWS CloudWatch | 로그/지표 수집 | EC2, Lambda, RDS, ECS 등 모니터링 |
| Grafana | 시각화 | Prometheus, CloudWatch와 연동 |
| Prometheus | 메트릭 수집 | EKS 기반 모니터링 |
| ELK Stack | 로그 분석 | 로그 수집 및 Kibana 시각화 |
| AWS Config | 리소스 컴플라이언스 | 리소스 변경 추적 및 정책 위반 탐지 |