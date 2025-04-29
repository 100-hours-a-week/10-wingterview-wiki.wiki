
# 🌐 Multi-Cloud 기반 AWS + GCP 3-Tier 아키텍처

## 📁 목차
1. [아키텍처](#아키텍처)
2. [Docker 도입 배경](#docker-도입-배경)
3. [CI/CD 흐름도](#cicd-흐름도)
   - 3.1. [Jenkins 설정 파일](#jenkins-설정-파일)
4. [Dockerfile](#dockerfile)
5. [Docker Compose File](#docker-compose-file)
6. [Monitoring 시스템](#monitoring-시스템)
   - 6.1.[모니터링 흐름도](#모니터링-흐름도)
   - 6.2.[Prometheus 설정](#prometheus-설정)
   - 6.3.[Loki 설정](#loki-설정)

## 1. 아키텍처

### 🔹 AWS 구성
- **Public Subnet**
  - Jenkins (CI)
  - OpenVPN (접속 터널링)
  - NAT Gateway

- **Private Subnet1**
  - EC2 (React + Nginx)
  - EC2 (Monitoring: Prometheus, Grafana, Loki)

- **Private Subnet2**
  - EC2 (Spring Boot)

- **Private Subnet3**
  - RDS MySQL, Read Replica

### 🔸 GCP 구성
- FastAPI (Docker)
- Chroma DB (Docker)

### 🔁 사용자 요청 흐름
User → Route53 → WAF → ALB → Web → WAS → RDS

## 2. Docker 도입 배경

### 2.1. 기존 방식
- 모든 구성 요소를 단일 EC2에 통합 배포 (Big Bang 방식)
- 문제 발생 시 전체 시스템 중단
- 롤백 불가, 배포 자동화 불완전

### 2.2. 개선 효과
- 서비스별 Docker 컨테이너 분리로 장애 격리
- 반복 가능하고 표준화된 배포
- Jenkins + Docker + DockerHub 기반 CI/CD 자동화
- 무중단 배포 구조 적용 가능

## 3. CI/CD 흐름도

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

### 3.1. Jenkins 설정 파일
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

## 4. Dockerfile

### 4.1. Spring Boot

```Dockerfile
FROM openjdk:21-jdk
VOLUME /tmp
COPY build/libs/app.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```
</details>

### 4.2. React
```Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN npm install && npm run build
CMD ["npx", "serve", "-s", "build"]
```


## 5. Docker Compose File

```yaml
version: '3.8'

services:
  frontend:
    image: yourname/react-app
    ports:
      - "80:3000"
    networks:
      - app-network

  backend:
    image: yourname/springboot-app
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

## 6. Monitoring 시스템

### 6.1. 모니터링 흐름도

```mermaid
graph TD;
    WEB[EC2: React + Nginx]
    WAS[EC2: Spring Boot]
    GCP[FastAPI + Chroma]
    Prometheus
    Grafana
    Loki

    WEB --> Prometheus
    WAS --> Prometheus
    GCP --> Prometheus
    Prometheus --> Grafana
    WEB --> Loki
    WAS --> Loki
```

### 6.2. Prometheus 설정

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'ec2-monitoring'
    static_configs:
      - targets: ['web-ec2:9100', 'was-ec2:9100', 'fastapi:9100']
```

### 6.3. Loki 설정

```yaml
server:
  http_listen_port: 3100

positions:
  filename: /tmp/positions.yaml

scrape_configs:
  - job_name: varlogs
    static_configs:
      - targets:
          - localhost
        labels:
          job: varlogs
          __path__: /var/log/*.log
```
