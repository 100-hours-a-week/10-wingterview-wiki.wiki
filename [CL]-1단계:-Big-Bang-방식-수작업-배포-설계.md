
# 1단계: Bigbang 방식 수작업 배포

> ## 0. 목차
1. [아키텍처](#아키텍처)
2. [Bigbang 방식 수작업 배포 도입 배경](#2-bigbang-방식-수작업-배포-도입-배경)
3. [Rollback](#3-수작업-배포-프로세스-설계)
4. [Dockerfile](#4-rollback)
5. [수작업 배포 한계 및 개선 방향](#5-수작업-배포-한계-및-개선-방향)
 
</br>

> ## 1. 아키텍처
<img width="1118" alt="Image" src="https://github.com/user-attachments/assets/dab152bb-6197-4cec-ab05-369ef6a1024f" />


>> ### 1.1. 기술 스택

| 구분         | 기술 스택                                      | 추가 설명 |
|--------------|-------------------------------------------------|------------|
| **Cloud(AWS)**    | EC2, EBS, S3, Route53, IAM                | 인프라 구축 및 운영 (EC2: 서버, EBS: 스토리지, S3: 정적 파일 저장, Route53: 도메인 연결, IAM: 권한 관리) |
| **Cloud(GCP)**  | Compute Engine                         | AI 기능을 위한 GPU 서버 환경 제공 |
| **Database** | MySQL 8.0                                       | 백엔드 데이터 저장소로 사용 |
| **Web Server** | Nginx                                         | 정적 파일 서빙 및 리버스 프록시 설정 |
| **GPU Driver** | NVIDIA 535.230.02                             | GCP에서 Python 기반 AI 모델 구동을 위한 GPU 드라이버 |

>>> #### 1.1.1. GCP 도입 배경 및 멀티 클라우드 사용 이유 
- 무료 크레딧 활용: GCP의 40만 원 무료 크레딧을 활용해 90일간 GPU 포함 인프라를 무상으로 테스트 및 AI 실험 가능 

>>> #### 1.1.2. AWS 단독 vs 멀티 클라우드(AWS + GCP) 비용 비교

| 항목                     | AWS 단독 사용                                             | 멀티 클라우드 사용 (AWS + GCP)                                |
|--------------------------|-----------------------------------------------------------|---------------------------------------------------------------|
| **AI 연산 인스턴스**       | AWS EC2 g4dn.xlarge<br>약 1.2~1.4 USD/시간<br>월 50시간 사용 시 약 9~10만 원 | GCP GPU 인스턴스<br>GCP 무료 크레딧 40만 원 사용 |         |
| **총 AI 관련 인프라 비용**   | **월 약 9~10만 원**                                      | **월 0원 (무료 크레딧 내 전액 커버)**                             |

</br>

---
> ## 2. Bigbang 방식 수작업 배포 도입 배경

>> ### 2.1. 빅뱅 배포 정의 
- 빅뱅 배포는 초기 서비스에서 단일 서버에 수작업으로 배포해 빠르게 런칭하는 전략

>> ### 2.2. 서비스 운영 환경 
| 항목        | 내용                                 
|--------------|-------------------------------------------------
| 초기 사용자 수    | 약 50명 예상
| 사용 패턴  | 빅뱅 배포 단계에서는 실제 사용자보다는 개발/운영팀의 내부 테스트 위주 사용
| 배포 빈도 | 기능 변경이 있을 시 수동 반영  

>> ### 2.3. 빅뱅 배포 선택 이유
| 항목        | 내용                                 
|--------------|-------------------------------------------------
| 단순한 배포 절차    | FE/BE/DB를 하나의 서버에서 통합 빌드/배포
| 적은 리소스 운영  | EC2 + GCP instance로 전체 구성 가능
| 초기 비용 절감 | 초기 비용 절감 가능 

</br>

---
> ## 3. 수작업 배포 프로세스 설계 

>> ### 3.1. 배포 전 점검 리스트

| 항목               | 확인 여부 | 비고                  |
|--------------------|-----------|-----------------------|
| 서버 접근 권한 확인 | ☐         | `EC2 SSH`               |
| Git 브랜치 상태     | ☐         | `main` 최신 여부         |
| 환경 변수 설정      | ☐         | `.env` 파일 확인         |
| DB 연결 상태        | ☐         | `MySQL` 정상 연결        |
| FE/BE/AI 빌드 확인    | ☐         | `build` 성공 확인 |
| 백업 확인           | ☐         | 이전 버전 보관     |


>> ### 3.2. 배포 시나리오

| 단계 | 작업 내용            | 명령어                                             
|------|---------------------|----------------------------------------------------------
| 1    | SSH 접속        | `ssh ec2-user@<IP>`                                      
| 2    | Git pull            | `git pull origin main`                                   
| 3    | BE/FE/AI 빌드    |                
| 4    | BE/AI 서버 프로세스 중단   | `pkill -f <pid>`                                          
| 5    | FE nginx 재시작      | `sudo systemctl restart nginx`               
| 6    | 서버 상태 확인       | `curl <서버 IP:Port>`                             

<br>

- 총 예상 소요 시간: 약 10~15분  
- 다운타임 예상: 23:30 ~ 00:00 서비스 중단 후 점검 진행  


>> ### 3.3. 배포 스크립트 

>>> #### 3.3.1. BE 배포 스크립트

```bash
#!/bin/bash

echo "BE 배포 시작"

echo "[1] 기존 BE 프로세스 중지"
pkill -f 'java -jar'

# Git 업데이트
echo "[2] 최신 코드 pull"
cd /home/ec2-user/apps/backend
git pull origin main

# 빌드
echo "[3] Gradle 빌드"
./gradlew clean build -x test

echo "[4] JAR 실행"
nohup java -jar build/libs/wingterview-0.0.1-SNAPSHOT.jar > ~/logs/app.log 2>&1 &

echo "[5] 서버 상태 확인"
sleep 5
curl -f http://localhost:8080

echo BE 배포 완료"
```

>>> #### 3.3.2. FE 배포 스크립트

```bash
#!/bin/bash

echo "[FE] 프론트엔드 배포 시작..."

# 코드 위치로 이동 및 업데이트
cd /home/ec2-user/apps/frontend
echo "[1] Git pull"
git pull origin main

# 빌드 및 배포
echo "[2] React 앱 빌드"
npm install
npm run build

echo "[3] 빌드 결과 복사"
sudo rm -rf /usr/share/nginx/html/*
sudo cp -r dist/* /usr/share/nginx/html/

# Nginx 재시작
sudo systemctl restart nginx

echo "[FE] 프론트엔드 배포 완료"
```

>>> #### 3.3.3. AI 배포 스크립트

```bash
# git pull
cd ~/10-team-matching-quiz-ai  
git pull origin dev  

# .env 파일 gcp에 올리기 (gcloud는 로컬 터미널 나머지는 vm 인스턴스)
gcloud compute scp ~/gcp_upload/env wingterview10@ai-server:~/10-team-matching-quiz-ai/env --zone=asia-northeast3-a
mv env .env

# requirements.txt 설치
pip install -r requirements.txt

# uvicorn으로 배포
cd ~/10-team-matching-quiz-ai
nohup uvicorn app.main:app --host=0.0.0.0 --port=8000 > server.log 2>&1 &
```

</br>

> ## 4. Rollback

>> ### 4.1. Rollback 개요
- Big Bang 배포는 전체 서비스가 한 번에 배포되므로, 오류 발생 시 전체 중단 위험이 있어 수동 롤백 시나리오가 필요

>> ### 4.2. Rollback 전략 
- 백업 구조: 배포 전에 기존 JAR, React 빌드 파일을 /home/ec2-user/backup 디렉토리에 보관
- 파일 네이밍: 백업 파일명에 타임스탬프 또는 Git 커밋 해시 포함
- 실행 방식: 오류 발생 시 백업 파일 복구 → 서버 재시작 → 헬스체크

>> ### 4.3. Rollback Script

```bash
#!/bin/bash
echo "롤백 작업 시작"
//롤백 대상 버전 명시 (예: 20250421_2100)
VERSION="20250501_2330"
//BE 롤백
echo "[1] BE 롤백"
pkill -f 'java -jar'
cp /home/ec2-user/backup/backend_$VERSION.jar /home/ec2-user/backend/build/libs/app.jar
nohup java -jar /home/ec2-user/backend/build/libs/app.jar > /home/ec2-user/logs/backend.log 2>&1 &

//FE 롤백
echo "[2] FE 롤백"
rm -rf /var/www/html/*
cp -r /home/ec2-user/backup/frontend_$VERSION/* /var/www/html/

//헬스체크
echo "[3] 서버 상태 확인"
sleep 5
curl -f http://localhost:8080 || echo "백엔드 헬스체크 실패"
echo "ROLLBACK 완료 (버전: $VERSION)"
```

</br>

> ## 5. 수작업 배포 한계 및 개선 방향

>> ### 5.1. Big Bang 수작업 배포의 한계

| 항목               | 설명                                           |
|--------------------|------------------------------------------------|
| 인적 오류 가능성    | 명령어 오타, git 브랜치 실수 등                  |
| 배포 시간 증가      | 프로세스 중단~기동까지 평균 10분 소요             |
| 사용자 서비스 중단  | 실시간 사용자에게 오류 노출 위험                  |
| 확장성 한계         | 사용자 증가 시 EC2 수동 관리 어려움               |
| 협업 비효율         | 특정 인원에게만 배포 작업 집중됨  

>> ### 5.2. 향후 개선 방향
- CI 도구(Jenkins, GitHub Actions) 도입으로 자동화
- Blue/Green 배포 전략을 통해 무중단 배포 설계
- EC2 분리 또는 ECS/EKS 등 컨테이너 기반 전환
- 배포 로그 저장 및 롤백 전략 수립
- IaC (Terraform 등) 및 Ansible 도입 검토