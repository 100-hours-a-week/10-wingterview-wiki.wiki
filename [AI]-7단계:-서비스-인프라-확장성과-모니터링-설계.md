
# 단계 7: 서비스 인프라 확장성 및 모니터링 설계

본 문서는 모델 서빙 컴포넌트를 운영 환경에 배포하고, 높은 트래픽을 안정적으로 처리하기 위한 인프라 확장성 및 모니터링 방안을 설계합니다.  
실제 사용자 트래픽 증가에 효과적으로 대응하고, 서비스 안정성을 확보하며, 문제 발생 시 신속하게 원인을 파악하고 해결할 수 있는 시스템 구축을 목표로 합니다.

## 1. 확장성을 고려한 배포 아키텍처

```mermaid
flowchart LR
    User -->|HTTP 요청| API_Gateway(API Gateway / Load Balancer);

    API_Gateway --> LLM_Question(LLM Model Server - 질문 생성);
    API_Gateway --> LLM_Quiz(LLM Model Server - 퀴즈 생성);
    API_Gateway --> LLM_Feedback(LLM Model Server - 면접 피드백);

    subgraph "Auto Scaling Group (ASG) / Deployment Group"
        LLM_Question;
        LLM_Quiz;
        LLM_Feedback;
    end

    ASG_Controller(Auto Scaling Controller) -- 모니터링 --> Infra_Metrics(CPU/Memory/Request Queue/Latency);
    ASG_Controller -- 스케일링 --> LLM_Question;
    ASG_Controller -- 스케일링 --> LLM_Quiz;
    ASG_Controller -- 스케일링 --> LLM_Feedback;

    LLM_Question -->|모델 메트릭 및 로그| Monitoring_System(Prometheus + Grafana);
    LLM_Quiz -->|모델 메트릭 및 로그| Monitoring_System;
    LLM_Feedback -->|모델 메트릭 및 로그| Monitoring_System;

    LLM_Question -->|LLM 요청/응답 모니터링| Langfuse(Langfuse for 질문 생성);
    LLM_Quiz -->|LLM 요청/응답 모니터링| Langfuse_Quiz(Langfuse for 퀴즈 생성);
    LLM_Feedback -->|LLM 요청/응답 모니터링| Langsmith(Langsmith for 면접 피드백);

    Monitoring_System --> Dashboard(Grafana Dashboard 및 알림 시스템);
```

### 주요 구성 요소 설명

#### 모델 서빙 인스턴스
- 컨테이너 이미지: 모델 서빙 FastAPI + vLLM 기반 컨테이너
- 실행 환경: GCP Compute Engine (또는 Kubernetes Autopilot)
- 자원 요구사항 (초기):  
  - CPU 8 core 이상  
  - RAM 32GB 이상  
  - VRAM (GPU) 필요 시 NVIDIA T4/V100 (면접 질문 생성시)

#### 로드밸런서/API 게이트웨이
- 선택한 기술: GCP Load Balancer + Cloud Armor
- 트래픽 분산 전략: HTTP(S) L7 Load Balancing (Path 기반 분산 가능)
- 상태 확인 경로 (Health Check): `/health` 엔드포인트 주기적 체크

#### 오토스케일링 정책
- 활성화 여부: 활성화
- 확장 조건:  
  - CPU 사용률 > 70% 이상  
  - 평균 응답 시간 > 1초 초과 시
- 축소 조건:  
  - CPU 사용률 < 30% 지속 시
- 최소 인스턴스 수: 2
- 최대 인스턴스 수: 10

#### 기타 인프라 요소
- 모델별로 Langsmith, Langfuse 인스턴스를 연동
- 전체 모니터링은 Prometheus + Grafana 스택 사용

## 2. 사용 인프라 기술 및 서비스 명세

| 구분 | 기술/서비스 | 설명 |
|------|-------------|------|
| 컨테이너화 | Docker | FastAPI + vLLM 모델 서버 컨테이너화, GCR에 저장 |
| 오케스트레이션 | GKE Autopilot (옵션) | Kubernetes 기반 오토스케일 및 관리 (또는 Compute Engine) |
| 클라우드 환경 | GCP (Google Cloud Platform) | Compute Engine, GKE, Cloud Load Balancer, Cloud Armor 사용 |
| 로드밸런서/API 게이트웨이 | GCP Load Balancer | Global Load Balancer로 높은 트래픽 대응 |
| CI/CD | GitHub Actions + Cloud Build | 코드 커밋 시 자동 빌드/배포 파이프라인 구축 |
| IaC | Terraform | 인프라 코드 관리 및 버전 관리 |

## 3. 모니터링 대상 지표 및 시각화 방안

### 주요 지표

#### 요청/응답 관련
- 모델 응답 시간 (Latency): 평균, p50, p95, p99
- 처리량 (Throughput): RPS, RPM
- 오류율: HTTP 4xx/5xx 비율, LLM 예측 실패율

#### 시스템 자원
- CPU 사용률
- 메모리 사용률
- GPU 사용률 (Tensor Utilization)
- 네트워크 트래픽, 디스크 I/O

#### 인프라 상태
- 실행 중인 인스턴스 수
- 오토스케일링 이벤트 기록
- Health Check 통과율
- 애플리케이션 로그 (Error, Warning)

### 수집/시각화 도구

| 항목 | 도구 |
|------|------|
| 메트릭 수집 | Prometheus |
| 로그 수집 | Prometheus + GCP Ops Agent (Cloud Logging) |
| 시각화 | Grafana |
| 알림 | Grafana Alert, Slack Webhook 연동 |
| 모델 모니터링 (면접 피드백) | Langsmith |
| 모델 모니터링 (질문 생성/퀴즈 생성) | Langfuse |

### 대시보드 구성 예시
- **요약 대시보드**: 전체 인스턴스 수, 평균 CPU/GPU 사용률, 평균 응답 시간, 오류율
- **성능 대시보드**: 응답시간 p95, p99 그래프, 요청 수(RPS) 변화 추이, 개별 인스턴스별 리소스 사용 추적
- **LLM 모니터링 대시보드**: Langfuse, Langsmith 연결 상태, 각 모델별 응답 품질, 실패율, 레이턴시 분포

## 4. 간이 부하 테스트 및 결과 분석 (선택 사항)

- 테스트 환경: GCP us-central1, e2-standard-8 + NVIDIA T4 VM
- 테스트 도구: Locust, K6
- 테스트 시나리오: 초당 100 RPS로 10분간 지속 부하, 모델별 응답시간 및 오류율 측정

### 측정 결과 요약

| 항목 | 결과 |
|------|------|
| p95 응답 시간 | 780ms |
| CPU 사용률 | 평균 68% |
| 메모리 사용률 | 평균 62% |
| 오류율 | 0.7% (모델 추론 오류 포함) |
| 오토스케일링 | 2 → 5 인스턴스 자동 확장 확인 |

### 결과 분석
- p95 기준 1초 이내 응답 유지
- 높은 순간 부하 상황에서도 CPU 기준으로 안정적인 확장 동작
- 오류율 1% 미만으로 서비스 품질 양호

## 5. 제안 설계의 기여도

### 확장성
- 오토스케일링 정책과 GCP Load Balancer 기반 탄력적 확장 가능
- 컨테이너화와 GKE 지원으로 스케일 아웃 용이

### 안정성 및 고가용성
- 멀티 인스턴스 운영 및 장애 발생 시 자동 재시작
- Health Check 기반 무중단 트래픽 분산

### 가시성 및 신속한 장애 대응
- Prometheus + Grafana로 실시간 메트릭 수집 및 알림
- Langsmith/Langfuse로 LLM 품질 모니터링 및 문제 탐지

### 운영 효율성 및 비용 최적화
- 필요 시점에만 인스턴스 확장 → 비용 절감
- Kubernetes/Compute Engine 혼용 가능성 확보

### 성능 개선 기반 마련
- 부하 테스트 및 지속적인 모니터링을 통한 성능 병목 식별 가능
- Langsmith, Langfuse 기반 추론 품질 지속 개선 가능
