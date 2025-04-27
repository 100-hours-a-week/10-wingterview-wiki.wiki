# 단계 7: 서비스 인프라 확장성 및 모니터링 설계

본 문서는 모델 서빙 컴포넌트를 운영 환경에 배포하고, 높은 트래픽을 안정적으로 처리하기 위한 인프라 확장성 및 모니터링 방안을 설계합니다.  
실제 사용자 트래픽 증가에 효과적으로 대응하고, 서비스 안정성을 확보하며, 문제 발생 시 신속하게 원인을 파악하고 해결할 수 있는 시스템 구축을 목표로 합니다.

## 1. 확장성을 고려한 배포 아키텍처

아래는 제안하는 배포 아키텍처 다이어그램입니다.  
컨테이너화된 모델 서비스 인스턴스, 트래픽 분산을 위한 로드밸런서/API 게이트웨이, 오토스케일링 정책을 포함합니다.

```mermaid
graph LR
    User -->|Request| LB(Load Balancer / API Gateway);
    LB --> AppInstance1(Model Service Instance 1);
    LB --> AppInstance2(Model Service Instance 2);
    LB --> AppInstanceN(Model Service Instance N);

    subgraph "Auto Scaling Group / Deployment"
        AppInstance1;
        AppInstance2;
        AppInstanceN;
    end

    ASG(Auto Scaling Controller) -- Monitors --> Metrics(CPU/Memory/Request Queue);
    ASG -- Scales --> AppInstance1;
    ASG -- Scales --> AppInstance2;
    ASG -- Scales --> AppInstanceN;

    AppInstance1 -->|Logs/Metrics| Monitoring(Monitoring System);
    AppInstance2 -->|Logs/Metrics| Monitoring;
    AppInstanceN -->|Logs/Metrics| Monitoring;

    Monitoring --> Dashboard(Dashboard / Alerting);
```

### 주요 구성 요소 설명

#### 모델 서빙 인스턴스
- 컨테이너 이미지: 
- 실행 환경: 
- 자원 요구사항 (초기): 

#### 로드밸런서/API 게이트웨이
- 선택한 기술: 
- 트래픽 분산 전략: 
- 상태 확인 경로 (Health Check): 

#### 오토스케일링 정책
- 활성화 여부: 
- 확장 조건: 
- 축소 조건: 
- 최소 인스턴스 수: 
- 최대 인스턴스 수: 

#### 기타 인프라 요소
- 

## 2. 사용 인프라 기술 및 서비스 명세

| 구분 | 기술/서비스 | 설명 |
|------|-------------|------|
| 컨테이너화 |  | Dockerfile: , 이미지 저장소: |
| 오케스트레이션 |  |  |
| 클라우드 환경 |  |  |
| 로드밸런서/API 게이트웨이 |  |  |
| CI/CD |  |  |
| IaC |  |  |

## 3. 모니터링 대상 지표 및 시각화 방안

### 주요 지표

#### 요청/응답 관련
- 모델 응답 시간 (Latency): 평균, p50, p95, p99
- 처리량 (Throughput): RPS, RPM
- 오류율: HTTP 4xx/5xx 비율, 예측 실패율

#### 시스템 자원
- CPU / 메모리 / GPU 사용률
- 네트워크 트래픽, 디스크 I/O

#### 인프라 상태
- 실행 중인 인스턴스 수
- 오토스케일링 이벤트 로그
- Health Check 상태
- 애플리케이션 로그 (Error, Warn, Info)

### 수집/시각화 도구

| 항목 | 도구 |
|------|------|
| 메트릭 수집 |  |
| 로그 수집 |  |
| 시각화 |  |
| 알림 |  |

### 대시보드 구성 예시
- 요약 대시보드: KPI, 인스턴스 수, CPU 평균
- 성능 대시보드: Latency 분포, p99 응답 시간, 자원 사용률 추이

## 4. 간이 부하 테스트 및 결과 분석 (선택 사항)

- 테스트 환경: 
- 테스트 도구: 
- 테스트 시나리오: 

### 측정 결과 요약

| 항목 | 결과 |
|------|------|
| p95 응답 시간 |  |
| CPU 사용률 |  |
| 메모리 사용률 |  |
| 오류율 |  |
| 오토스케일링 |  |

### 결과 분석
- 

## 5. 제안 설계의 기여도

### 확장성
- 

### 안정성 및 고가용성
- 

### 가시성 및 신속한 장애 대응
- 

### 운영 효율성 및 비용 최적화
- 

### 성능 개선 기반 마련
- 