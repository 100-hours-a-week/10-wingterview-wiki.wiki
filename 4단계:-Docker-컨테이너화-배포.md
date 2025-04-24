<h2>1. 개요 (Overview)</h2>

<h3>1.1 단계 목표</h3>
<ul>
  <li>기존 All-in-One EC2 배포 구조를 Web, WAS, DB로 분리하여 <strong>3-Tier 아키텍처</strong>로 전환</li>
  <li>각 계층을 <strong>Docker 컨테이너</strong>로 구성하고 Jenkins 기반 자동화 배포 체계 구축</li>
</ul>

<h3>1.2 기존 배포 방식의 한계</h3>
<ul>
  <li>EC2 단일 인스턴스에 FE/BE/DB가 혼재 → 관리 복잡성 증가</li>
  <li>서비스 장애 발생 시 전체 시스템 영향</li>
</ul>

<h3>1.3 Docker 도입의 필요성</h3>
<ul>
  <li>장애 격리 및 자원 분리 가능</li>
  <li>배포 표준화 및 반복성 확보</li>
  <li>서비스별 독립 스케일링 가능</li>
</ul>

<h3>1.4. 시스템 아키텍처</h3>
<pre>
[User]
   ↓ (HTTPS)
[WEB Layer - Nginx (React 정적 파일)]
   ↓ (Proxy)
[WAS Layer - Spring Boot API]
   ↓ (JDBC)
[DB Layer - MySQL]
</pre>
<ul>
  <li>컨테이너 간 <strong>Docker Compose bridge 네트워크</strong> 사용</li>
  <li>Jenkins가 이미지 빌드 및 배포 스크립트 실행</li>
</ul>

<h3>1.5. 3티어 각 계층 설명</h3>
<ol>
  <li>
    <strong>Public Subnet: ALB</strong>
    <ul>
      <li>외부에서 접근 가능한 유일한 진입점</li>
      <li>HTTPS 처리 및 인증서(ACM) 연동</li>
      <li>Path 기반 라우팅: /api/* 등으로 WAS 계층에 요청 분기</li>
    </ul>
  </li>
  <li>
    <strong>Private Subnet A: Web 계층</strong>
    <ul>
      <li>ALB로부터 요청을 수신</li>
      <li>React 등 FE 정적 파일 제공</li>
      <li>WAS 서버로 리버스 프록시 (/api -> WAS)</li>
      <li>포트 분리 또는 SPA 라우팅 처리 가능</li>
    </ul>
  </li>
  <li>
    <strong>Private Subnet B: WAS 계층</strong>
    <ul>
      <li>실제 API 로직 처리</li>
      <li>DB에 접근 가능</li>
      <li>외부 요청은 Web(Nginx) 또는 ALB에서만 수신</li>
    </ul>
  </li>
  <li>
    <strong>Private Subnet C: DB 계층</strong>
    <ul>
      <li>외부 접근 완전 차단</li>
      <li>WAS에서만 접근 가능</li>
      <li>RDS를 사용할 경우 자동 백업, 복구 및 모니터링 혜택</li>
    </ul>
  </li>
</ol>
<ul>
  <li>Private Subnet A: Web 계층</li>
  <li>Private Subnet B: WAS 계층</li>
  <li>Private Subnet C: DB 계층</li>
</ul>


<hr/>

<h2>2. Docker 도입 전략 (Adoption Strategy)</h2>

<h3>2.1 Docker 도입 배경</h3>
<ul>
  <li>환경 간 일관성 유지</li>
  <li>장애 대응력 향상</li>
  <li>멀티 클라우드 및 테스트 환경 용이</li>
</ul>

<h3>2.2 컨테이너화 대상 및 구성</h3>
<table>
  <tr><th>Tier</th><th>컨테이너</th><th>설명</th></tr>
  <tr><td>WEB</td><td>Nginx</td><td>React 빌드 결과 제공</td></tr>
  <tr><td>WAS</td><td>Spring Boot</td><td>REST API 제공</td></tr>
  <tr><td>DB</td><td>MySQL</td><td>데이터 저장</td></tr>
</table>

<h3>2.3 기대 효과 및 개선점</h3>
<table>
  <tr><th>항목</th><th>설명</th></tr>
  <tr><td>배포 자동화</td><td>Jenkins 연계 자동화 가능</td></tr>
  <tr><td>환경 일관성</td><td>Dockerfile 기반 통일된 구성</td></tr>
  <tr><td>확장성</td><td>WAS 계층만 다중화 가능</td></tr>
  <tr><td>운영 효율화</td><td>자원 제어 및 모니터링 용이</td></tr>
</table>

<h3>2.4 고려사항 및 리스크</h3>
<ul>
  <li>Health check 및 wait-for-it로 의존성 해결</li>
  <li>DB 영속성 확보 필요</li>
</ul>

<hr/>

<h2>3. 기술 구성 명세 (Technical Specifications)</h2>

<h3>3.1 컨테이너 목록 및 설정</h3>
<table>
  <tr><th>계층</th><th>이미지</th><th>포트</th><th>비고</th></tr>
  <tr><td>WEB</td><td>nginx</td><td>80</td><td>정적 파일 제공</td></tr>
  <tr><td>WAS</td><td>openjdk</td><td>8080</td><td>Spring Boot JAR</td></tr>
  <tr><td>DB</td><td>mysql:8</td><td>3306</td><td>.env 주입</td></tr>
</table>

<h3>3.2 Dockerfile 예시</h3>

<b>WAS</b>
<pre>
FROM openjdk:17-slim
COPY build/libs/app.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
</pre>

<b>WEB</b>
<pre>
FROM node:18 as builder
WORKDIR /app
COPY . .
RUN npm install && npm run build

FROM nginx:stable-alpine
COPY --from=builder /app/build /usr/share/nginx/html
</pre>

<h3>3.3 환경 변수 전략</h3>
<ul>
  <li>.env 파일을 통해 주입</li>
  <li>DB 변수는 외부 저장</li>
</ul>

<h3>3.4 네트워크 구성</h3>
<ul>
  <li>Bridge 네트워크</li>
  <li>포트: nginx 80 → WAS 8080 → DB 3306</li>
</ul>

<h3>3.5 리소스 제한 예시</h3>
<pre>
deploy:
  resources:
    limits:
      memory: 512M
      cpus: "0.5"
</pre>

<hr/>

<h2>4. 이미지 및 배포 전략 (Image & Deployment Strategy)</h2>

<h3>4.1 이미지 관리</h3>
<ul>
  <li>Jenkins 빌드 → Docker Hub 또는 ECR Push</li>
  <li>태그: latest, 날짜, 커밋 SHA</li>
</ul>

<h3>4.2 Jenkins 배포 흐름</h3>
<pre>
1. Git push → Webhook → Jenkins
2. Jenkinsfile 실행:
   - Docker build
   - Docker push
   - SSH로 EC2 접속 → deploy.sh 실행
</pre>

<h3>4.3 개발 vs 운영 환경 비교</h3>
<table>
  <tr><th>항목</th><th>개발</th><th>운영</th></tr>
  <tr><td>실행</td><td>docker-compose</td><td>Jenkins + deploy.sh</td></tr>
  <tr><td>DB</td><td>컨테이너 내부</td><td>RDS 전환 예정</td></tr>
  <tr><td>로그</td><td>STDOUT</td><td>외부 마운트</td></tr>
</table>

<hr/>

<h2>5. 프로세스 변화 비교</h2>

<h3>5.1 전후 비교표</h3>
<table>
  <tr><th>항목</th><th>기존</th><th>Docker 3-Tier</th></tr>
  <tr><td>구성</td><td>All-in-One</td><td>계층 분리</td></tr>
  <tr><td>배포</td><td>SSH 수동</td><td>Jenkins 자동화</td></tr>
  <tr><td>오류 대응</td><td>전체 재시작</td><td>컨테이너 단위 재시작</td></tr>
  <tr><td>확장성</td><td>EC2 증설</td><td>WAS 수평 확장</td></tr>
</table>

<h3>5.2 정량 비교</h3>
<ul>
  <li>배포 시간: 15분 → 3~5분</li>
  <li>장애 대응: 전체 다운 → 계층별 격리</li>
</ul>

<hr/>

<h2>6. 배포 구성 Template</h2>

<h3>6.1. docker-compose.prod.yml</h3>
<pre><code>version: '3.8'

services:
  web:
    image: myrepo/frontend:latest
    container_name: frontend-blue # green 시 frontend-green
    ports:
      - "80:80"
    networks:
      - app-network
    depends_on:
      - was

  was:
    image: myrepo/backend:latest
    container_name: backend-blue # green 시 backend-green
    environment:
      - DB_HOST=db
    ports:
      - "8080:8080"
    networks:
      - app-network
    depends_on:
      - db

  db:
    image: mysql:8
    container_name: mysql-blue # green 시 mysql-green
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: example
    volumes:
      - db-data-blue:/var/lib/mysql # green 시 db-data-green
    ports:
      - "3306:3306"
    networks:
      - app-network

volumes:
  db-data-blue:

networks:
  app-network:
    driver: bridge</code></pre>

<h3>6.2. deploy.sh</h3>
<pre><code>#!/bin/bash

// === 설정 ===
BLUE_DIR="/home/ubuntu/deploy-blue"
GREEN_DIR="/home/ubuntu/deploy-green"
NGINX_PATH="/etc/nginx/sites-enabled/default"
CURRENT_LINK="/var/www/html" # Nginx root

// === Blue or Green 선택 ===
if [ "$(readlink $CURRENT_LINK)" == "$BLUE_DIR" ]; then
    TARGET_DIR=$GREEN_DIR
    TARGET="green"
    CURRENT="blue"
else
    TARGET_DIR=$BLUE_DIR
    TARGET="blue"
    CURRENT="green"
fi

echo "[INFO] 배포 대상: $TARGET (${TARGET_DIR})"

// === 컨테이너 실행 ===
cd $TARGET_DIR
docker-compose -f docker-compose.prod.yml pull
docker-compose -f docker-compose.prod.yml down
docker-compose -f docker-compose.prod.yml up -d

sleep 5

// === Health Check ===
echo "[INFO] 헬스체크 중..."
if curl -f http://localhost:8080/health; then
    echo "[SUCCESS] 헬스체크 통과. Blue/Green 전환 진행"

    // === 심볼릭 링크 변경 (프론트엔드 경로 전환) ===
    ln -sfn $TARGET_DIR /var/www/html
    nginx -s reload
    echo "[DONE] 트래픽 전환 완료 → $TARGET 환경 사용 중"

    // === 이전 환경 종료 ===
    docker-compose -f $([ $CURRENT == "blue" ] && echo "$BLUE_DIR/docker-compose.prod.yml" || echo "$GREEN_DIR/docker-compose.prod.yml") down
else
    echo "[ERROR] 헬스체크 실패. 롤백 진행 필요"
    exit 1
fi</code></pre>

<h3>6.3. Jenkinsfile (Blue/Green)</h3>
<pre><code>#!/bin/bash

// === 설정 ===
BLUE_DIR="/home/ubuntu/deploy-blue"
GREEN_DIR="/home/ubuntu/deploy-green"
NGINX_PATH="/etc/nginx/sites-enabled/default"
CURRENT_LINK="/var/www/html" # Nginx root

// === Blue or Green 선택 ===
if [ "$(readlink $CURRENT_LINK)" == "$BLUE_DIR" ]; then
    TARGET_DIR=$GREEN_DIR
    TARGET="green"
    CURRENT="blue"
else
    TARGET_DIR=$BLUE_DIR
    TARGET="blue"
    CURRENT="green"
fi

echo "[INFO] 배포 대상: $TARGET (${TARGET_DIR})"

// === 컨테이너 실행 ===
cd $TARGET_DIR
docker-compose -f docker-compose.prod.yml pull
docker-compose -f docker-compose.prod.yml down
docker-compose -f docker-compose.prod.yml up -d

sleep 5

// === Health Check ===
echo "[INFO] 헬스체크 중..."
if curl -f http://localhost:8080/health; then
    echo "[SUCCESS] 헬스체크 통과. Blue/Green 전환 진행"

    // === 심볼릭 링크 변경 (프론트엔드 경로 전환) ===
    ln -sfn $TARGET_DIR /var/www/html
    nginx -s reload
    echo "[DONE] 트래픽 전환 완료 → $TARGET 환경 사용 중"

    // === 이전 환경 종료 ===
    docker-compose -f $([ $CURRENT == "blue" ] && echo "$BLUE_DIR/docker-compose.prod.yml" || echo "$GREEN_DIR/docker-compose.prod.yml") down
else
    echo "[ERROR] 헬스체크 실패. 롤백 진행 필요"
    exit 1
fi</code></pre>

<h3>6.4. rollback.sh</h3>
<pre><code>#!/bin/bash

BLUE_DIR="/home/ubuntu/deploy-blue"
GREEN_DIR="/home/ubuntu/deploy-green"
CURRENT_LINK="/var/www/html"

if [ "$(readlink $CURRENT_LINK)" == "$BLUE_DIR" ]; then
    echo "[INFO] 현재 Blue 운영 중. Green 으로 롤백"
    ln -sfn $GREEN_DIR /var/www/html
else
    echo "[INFO] 현재 Green 운영 중. Blue 으로 롤백"
    ln -sfn $BLUE_DIR /var/www/html
fi

nginx -s reload

echo "[ROLLBACK] 트래픽 전환 완료"</code></pre>

<h3>6.5. 주요 구성 요약</h3>
<table>
  <tr><th>구성 요소</th><th>설명</th></tr>
  <tr><td>Jenkinsfile</td><td>젠킨스 설정 파일</td></tr>
  <tr><td>docker-compose.prod.yml</td><td>3-Tier 컨테이너 환경 정의</td></tr>
  <tr><td>deploy.sh</td><td>Blue/Green 전환 및 배포 자동화</td></tr>
  <tr><td>rollback.sh</td><td>롤백 자동 스크립트</td></tr>
</table>
