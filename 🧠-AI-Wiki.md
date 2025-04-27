# WingTerView AI Wiki

### [서비스 바로가기](https://github.com/100-hours-a-week/10-team-matching-quiz-wiki/)  
[AI Repository](https://github.com/100-hours-a-week/10-team-matching-quiz-ai/)

<br />

우리 서비스는 다음의 세 가지 AI 모델 기능을 기반으로 구성됩니다:
1. **면접 질문 생성**
2. **면접 복습용 퀴즈 생성**
3. **STT 기반 면접 피드백 요약**

## 설계
1. [단계 1: 모델 API 설계](https://shorturl.at/1RGvL)
2. [단계 2: 모델 추론 성능 최적화](https://github.com/100-hours-a-week/10-team-matching-quiz-wiki/wiki/%5BAI%5D-2%EB%8B%A8%EA%B3%84:-%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)
3. [단계 3: 서비스 아키텍처 모듈화](https://github.com/100-hours-a-week/10-team-matching-quiz-wiki/wiki/%5BAI%5D-3%EB%8B%A8%EA%B3%84:-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)
4. [단계 4:  LangChain 기반 멀티스텝 AI 구현 검토](https://github.com/100-hours-a-week/10-team-matching-quiz-wiki/wiki/%5BAI%5D-4%EB%8B%A8%EA%B3%84:-LangChain-%EA%B8%B0%EB%B0%98-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0)
5. [단계 5: RAG (Retrieval Augmented Generation) 적용 설계](https://github.com/100-hours-a-week/10-team-matching-quiz-wiki/wiki/%5BAI%5D-5-%EB%8B%A8%EA%B3%84:-RAG-(Retrieval-Augmented-Generation)-%EC%A0%81%EC%9A%A9-%EC%84%A4%EA%B3%84)
6. [단계 6: MCP (모델 컨텍스트 프로토콜) 활용 설계](https://github.com/100-hours-a-week/10-team-matching-quiz-wiki/wiki/%5BAI%5D-6%EB%8B%A8%EA%B3%84:-MCP-(%EB%AA%A8%EB%8D%B8-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8-%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C)-%ED%99%9C%EC%9A%A9-%EC%84%A4%EA%B3%84)
7. [단계 7: 서비스 인프라 확장성과 모니터링 설계](https://github.com/100-hours-a-week/10-team-matching-quiz-wiki/wiki/%5BAI%5D-7-%EB%8B%A8%EA%B3%84:-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84)
8. [단계 8: 최종 통합 설계 및 회고](https://github.com/100-hours-a-week/10-team-matching-quiz-wiki/wiki/%5BAI%5D-8-%EB%8B%A8%EA%B3%84:-%EC%B5%9C%EC%A2%85-%ED%86%B5%ED%95%A9-%EC%84%A4%EA%B3%84-%EB%B0%8F-%ED%9A%8C%EA%B3%A0)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |

<br />

## 컨벤션 룰

## 모델 아키텍처  
> 모델 구조, 레이어 구성, 파라미터 수 등 기술

<br />

## 데이터셋 정보  
| 항목 | 설명 |
|------|------|
| 이름 |  |
| 출처 |  |
| 크기 |  |
| 전처리 |  |

<br />

## 실험 및 결과  
| 실험명 | 설명 | 주요 Metric | 결과 요약 |
|--------|------|--------------|------------|
|        |      |              |            |

<br />

## 배포 환경 및 MLOps 파이프라인  

### 배포 아키텍처  
- (예: FastAPI + Docker + ECS + S3 + CloudFront)  

### MLOps 구성  
- 데이터 버전 관리: DVC  
- 실험 관리: MLflow  
- 모델 서빙: TorchServe / Triton / FastAPI  
- CI/CD: GitHub Actions, Docker, ECR  
- 모니터링: Prometheus, Grafana, Sentry  

<br />

## 코드 품질 관리 도구  

| 도구 | 역할 | 목적 |
|------|------|------|
| black / isort / flake8 | 파이썬 코드 포맷팅 및 검사 | 코드 일관성 유지 |
| nbqa | Jupyter Notebook 검사 | 노트북 코드 품질 유지 |
| pytest | 유닛 테스트 프레임워크 | 기능 안정성 확보 |
| GitHub Actions | CI/CD 자동화 | 실험 및 배포 자동화 |
| DVC | 데이터/모델 버전 관리 | 실험 재현성 확보 |
| MLflow | 실험 추적 및 시각화 | 모델 성능 관리 |
| SonarCloud | 코드 품질 분석 | 정적 분석 |
