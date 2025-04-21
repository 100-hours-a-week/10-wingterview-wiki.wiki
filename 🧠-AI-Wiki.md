# WingTerView AI Wiki

### [서비스 바로가기](https://github.com/100-hours-a-week/10-team-matching-quiz-wiki/)  
[AI Repository](https://github.com/100-hours-a-week/10-team-matching-quiz-ai/)

<br />

## 목차
> - [개발 일정](#개발-일정)  
> - [컨벤션 룰](#컨벤션-룰)  
> - [트러블 슈팅](#트러블-슈팅)  
> - [모델 아키텍처](#모델-아키텍처)  
> - [데이터셋 정보](#데이터셋-정보)  
> - [실험 및 결과](#실험-및-결과)  
> - [배포 환경 및 MLOps 파이프라인](#배포-환경-및-mlops-파이프라인)  
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드  
| 설정 항목 | 값 | 설명 |
|-----------|-----|------|
| charset |  |  |
| end_of_line |  |  |
| indent_style |  |  |
| insert_final_newline |  |  |
| trim_trailing_whitespace |  |  |
| max_line_length |  |  |

### 2. 코드 포매터 및 린터  
- Python: black, isort, flake8  
- Jupyter Notebook: nbqa 사용 권장  
- YAML/JSON: yamllint, jsonlint  

### 3. 커밋 메시지 컨벤션  

**형식**
```bash
type: 제목 (#이슈번호)

본문 (선택 사항)
```

| 타입 | 설명 |
|------|------|
| build |  |
| chore |  |
| data | 데이터셋 관련 변경 |
| docs |  |
| feat |  |
| fix |  |
| refactor |  |
| style |  |
| test |  |
| experiment | 실험 설정/결과 관련 |
| deploy |  |

### 4. PR 규칙
- PR 제목 형식:  
- 병합 조건:  

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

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
