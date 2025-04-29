
# 4단계: Docker 컨테이너화 배포

## 목차
1. [아키텍처](#아키텍처)
2. [Docker 도입 배경](#docker-도입-배경)
3. [CI/CD 흐름도](#cicd-흐름도)
4. [Dockerfile](#dockerfile)
5. [Docker Compose File](#docker-compose-file)
6. [Docker Hub 이미지 레포지토리 구조](#6-docker-hub-이미지-레포지토리-구조)
7. [모니터링 설정 (Prometheus + Grafana 모니터링 연동)](#7-모니터링-설정-prometheus--grafana-모니터링-연동)
 

> ## 1. 아키텍처

---
> ## 2. Docker 도입 배경

>> ### 2.1. 기존 방식
- 모든 구성 요소를 단일 EC2에 통합 배포 (Big Bang 방식)
- 문제 발생 시 전체 시스템 중단
- 롤백 불가, 배포 자동화 불완전

>> ### 2.2. 개선 효과
- 서비스별 Docker 컨테이너 분리로 장애 격리
- 반복 가능하고 표준화된 배포
- Jenkins + Docker + DockerHub 기반 CI/CD 자동화
- 무중단 배포 구조 적용 가능
---
> ## 3. CI/CD 흐름도

```mermaid
graph TD;
    Dev[Developer]
    Github[GitHub]
    Jenkins[Jenkins CI]
    DockerHub[DockerHub]
    EC2[EC2 배포 서버]

    Dev -->|1. Commit| Github
    Github -->|2. Trigger| Jenkins
    Jenkins -->|3. Docker Build & Push| DockerHub
    DockerHub -->|4. Pull & Run| EC2
```

>> ### 3.1. Jenkins 설정 파일
```groovy
pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/your/repo.git'
            }
        }

        stage('Docker Build & Push') {
            steps {
                script {
                    dockerImage = docker.build("yourname/yourapp:${BUILD_NUMBER}")
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-credentials-id') {
                        dockerImage.push()
                    }
                }
            }
        }

        stage('Deploy to AWS EC2 (WEB Server)') {
            steps {
                sshagent (['aws-web-ssh-key']) {
                    sh '''
                        ssh ec2-user@your-aws-web-ec2-public-ip "
                        cd /home/ec2-user/web &&
                        docker-compose pull frontend &&
                        docker-compose up -d frontend
                        "
                    '''
                }
            }
        }

        stage('Deploy to AWS EC2 (WAS Server)') {
            steps {
                sshagent (['aws-was-ssh-key']) {
                    sh '''
                        ssh ec2-user@your-aws-was-ec2-public-ip "
                        cd /home/ec2-user/was &&
                        docker-compose pull backend &&
                        docker-compose up -d backend
                        "
                    '''
                }
            }
        }

        stage('Deploy to GCP Instance (FastAPI)') {
            steps {
                sshagent (['gcp-fastapi-ssh-key']) {
                    sh '''
                        ssh gcp-user@your-gcp-fastapi-instance-ip "
                        cd /home/gcp-user/fastapi &&
                        docker-compose pull fastapi &&
                        docker-compose up -d fastapi
                        "
                    '''
                }
            }
        }

        stage('Deploy to GCP Instance (Chroma DB)') {
            steps {
                sshagent (['gcp-chroma-ssh-key']) {
                    sh '''
                        ssh gcp-user@your-gcp-chroma-instance-ip "
                        cd /home/gcp-user/chroma &&
                        docker-compose pull chroma &&
                        docker-compose up -d chroma
                        "
                    '''
                }
            }
        }
    }
}

```
---
> ## 4. Dockerfile

>> ### 4.1. Web(React+Nginx) Dockerfile

```Dockerfile
# 1단계: React 앱 빌드
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# 2단계: Nginx에 정적 파일 서빙
FROM nginx:alpine

COPY --from=builder /app/build /usr/share/nginx/html

# 커스텀 Nginx 설정을 사용할 경우
# COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### 4.2. WAS(SpringBoot) Dockerfile
```Dockerfile
FROM openjdk:21-jdk

VOLUME /tmp

ARG JAR_FILE=build/libs/*.jar

COPY ${JAR_FILE} app.jar

ENTRYPOINT ["java","-jar","/app.jar"]

EXPOSE 8080
```

>> ### 4.3. FastAPI DockerFile
```Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

>> ### 4.4. ChromaDB Dockerfile
```Dockerfile
FROM python:3.11-slim

WORKDIR /chroma

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "server.py"]
```
>> ### 4.5 최종 요약 정리

| 서비스 | 베이스 이미지 | 구동 포트 | 빌드 특징 |
|:---|:---|:---|:---|
| Web (React + Nginx) | node:18-alpine → nginx:alpine | 80 | 멀티스테이지 (build → serve) |
| WAS (Spring Boot) | openjdk:21-jdk | 8080 | 단일 빌드된 .jar 파일 |
| FastAPI | python:3.11-slim | 8000 | uvicorn 기반 앱 실행 |
| Chroma | python:3.11-slim | 8000 | python server.py 실행 |

>> ### 4.6. 각 서비스 Build & Push 실행 스크립트

>>> #### 4.6.1. build_push_all.sh 요약

```bash
#!/bin/bash

set -e
DOCKER_USERNAME=yourname

# Web (React + Nginx)
docker build -t $DOCKER_USERNAME/web-app:latest -f ./web/Dockerfile ./web
docker push $DOCKER_USERNAME/web-app:latest

# WAS (Spring Boot)
docker build -t $DOCKER_USERNAME/was-app:latest -f ./was/Dockerfile ./was
docker push $DOCKER_USERNAME/was-app:latest

# FastAPI
docker build -t $DOCKER_USERNAME/fastapi-app:latest -f ./fastapi/Dockerfile ./fastapi
docker push $DOCKER_USERNAME/fastapi-app:latest

# Chroma DB
docker build -t $DOCKER_USERNAME/chroma-app:latest -f ./chroma/Dockerfile ./chroma
docker push $DOCKER_USERNAME/chroma-app:latest

echo "✅ All images built and pushed successfully!"
```

>>> #### 4.6.2. 사용 방법

```bash
chmod +x build_push_all.sh    # (한번만)
./build_push_all.sh
```

- `yourname` 부분을 본인 Docker Hub 계정명으로 수정
- 각 서비스별로 `Dockerfile` 경로 (`./web`, `./was`, `./fastapi`, `./chroma`) 구조가 맞아야 정상 작동

---
> ## 5. Docker Compose File

>> ### 5.1. AWS Web 서버용 docker-compose.yml
```yaml
version: '3.8'

services:
  frontend:
    image: yourname/web-app:latest
    container_name: frontend
    ports:
      - "80:80"
    restart: always
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```
* React + Nginx가 80포트에서 서비스 됨

>> ### 5.2. AWS WAS 서버용 docker-compose.yml
```yaml
version: '3.8'

services:
  backend:
    image: yourname/was-app:latest
    container_name: backend
    ports:
      - "8080:8080"
    restart: always
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```
* SpringBoot WAS가 8080포트에서 구동

>> ### 5.3. GCP FastAPI 서버용 docker-compose.yml
```yaml
version: '3.8'

services:
  fastapi:
    image: yourname/fastapi-app:latest
    container_name: fastapi
    ports:
      - "8000:8000"
    restart: always
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```
* FastAPI 서버 8080 포트에서 구동

>> ### 5.4. GCP Chroma 서버용 docker-compose.yml
```yaml
version: '3.8'

services:
  chroma:
    image: yourname/chroma-app:latest
    container_name: chroma
    ports:
      - "8000:8000"
    restart: always
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```
* Chroma 서버 8000 포트에서 운영 (*만약 FastAPI와 Chroma를 같은 서버에 올릴 경우, 포트 변경 필요)

---
> ## 6. Docker Hub 이미지 레포지토리 구조

>> ### 6.1. DockerHub Repository 구성

| 서비스 | DockerHub Repository 이름 | 예시 이미지 이름 |
|:---|:---|:---|
| Web (React + Nginx) | `yourname/web-app` | `yourname/web-app:latest` |
| WAS (Spring Boot) | `yourname/was-app` | `yourname/was-app:latest` |
| FastAPI | `yourname/fastapi-app` | `yourname/fastapi-app:latest` |
| Chroma DB | `yourname/chroma-app` | `yourname/chroma-app:latest` |

**yourname** → **Docker Hub** 계정명으로 교체 예정

>> ###  6.2. 최종 구성 요약

```
web/
  └─ Dockerfile
  └─ docker-compose.yml (for Web EC2)

was/
  └─ Dockerfile
  └─ docker-compose.yml (for WAS EC2)

fastapi/
  └─ Dockerfile
  └─ docker-compose.yml (for GCP FastAPI)

chroma/
  └─ Dockerfile
  └─ docker-compose.yml (for GCP Chroma)

build_push_all.sh
```

---

> ## 7. 모니터링 설정 (Prometheus + Grafana 모니터링 연동)

>> ### 7.0. 모니터링 흐름
```
[EC2/GCP 서버들] ─▶ [Prometheus 서버] ─▶ [Grafana 대시보드]
         ▲                         │
         └── (로그 수집) ───── [Loki + Promtail] (선택)
```


>> ### 7.1. Prometheus 설치 및 설정

>>> #### 7.1.1. Prometheus Docker Compose 파일

```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
    networks:
      - monitor-network
    restart: always

networks:
  monitor-network:
    driver: bridge
```

>>> #### 7.1.2. prometheus.yml 예시

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'aws-web-server'
    static_configs:
      - targets: ['aws-web-private-ip:9100']

  - job_name: 'aws-was-server'
    static_configs:
      - targets: ['aws-was-private-ip:9100']

  - job_name: 'gcp-fastapi-server'
    static_configs:
      - targets: ['gcp-fastapi-private-ip:9100']

  - job_name: 'gcp-chroma-server'
    static_configs:
      - targets: ['gcp-chroma-private-ip:9100']
```


>>> #### 7.1.3. Node Exporter 설치

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
tar xvfz node_exporter-1.7.0.linux-amd64.tar.gz
cd node_exporter-1.7.0.linux-amd64
./node_exporter &
```


>> ### 7.2. Grafana 설치 및 설정

>>> #### 7.2.1. Grafana Docker Compose 파일

```yaml
version: '3.8'

services:
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    networks:
      - monitor-network
    restart: always

networks:
  monitor-network:
    driver: bridge
```


>>> #### 7.2.2. Grafana 대시보드 Import

- Import ID: `1860` (Node Exporter Full)
- Data Source: Prometheus 연결


>> ### 7.3. Loki + Promtail 구성 문서

>>> #### 7.3.1. Loki + Promtail 아키텍처

```
[서버 (EC2, GCP)] ─▶ [Promtail] ─▶ [Loki] ─▶ [Grafana]
```

>>> #### 7.3.2. Loki + Promtail Docker Compose 예시
```yaml
version: '3.8'

services:
  loki:
    image: grafana/loki:2.9.2
    container_name: loki
    ports:
      - "3100:3100"
    command: -config.file=/etc/loki/local-config.yaml
    networks:
      - monitor-network
    restart: always

  promtail:
    image: grafana/promtail:2.9.2
    container_name: promtail
    volumes:
      - /var/log:/var/log
      - ./promtail-config.yaml:/etc/promtail/promtail-config.yaml
    networks:
      - monitor-network
    restart: always

networks:
  monitor-network:
    driver: bridge
```


>> ### 7.4.Prometheus AlertManager 연동

>>> #### 7.4.1. AlertManager 아키텍처
```
[Prometheus] → [AlertManager] → [Slack, Email, 기타 알림 시스템]
```

Prometheus가 알림을 감지 → AlertManager로 전달 → 외부로 알림 발송


>>> #### 7.4.2. AlertManager Docker Compose 예시
```yaml
version: '3.8'

services:
  alertmanager:
    image: prom/alertmanager:latest
    container_name: alertmanager
    ports:
      - "9093:9093"
    volumes:
      - ./alertmanager.yml:/etc/alertmanager/alertmanager.yml
    networks:
      - monitor-network
    restart: always

networks:
  monitor-network:
    driver: bridge
```


>>> #### 7.4.3. alertmanager.yml 설정 예시

```yaml
global:
  resolve_timeout: 5m

route:
  receiver: 'slack-notifications'

receivers:
  - name: 'slack-notifications'
    slack_configs:
    - api_url: 'https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK'
      channel: '#alerts'
```


>>> #### 7.4.4. Prometheus에 AlertManager 연동 추가

`prometheus.yml`에 다음 추가:

```yaml
alerting:
  alertmanagers:
  - static_configs:
    - targets:
      - 'alertmanager:9093'
```


>>> #### 7.4.5. Alert Rule 설정

`alert-rules.yml` 작성 후 `prometheus.yml`에 include

```yaml
groups:
- name: node_alerts
  rules:
  - alert: HighCPUUsage
    expr: (100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100)) > 80
    for: 2m
    labels:
      severity: warning
    annotations:
      summary: "High CPU Usage detected on {{ $labels.instance }}"
      description: "CPU usage is above 80% for more than 2 minutes."
```

-  CPU 사용률이 80%를 넘고 2분 이상 지속될 경우 Slack으로 알림 전송 

