<h1>1단계: Big Bang 방식 수작업 배포 설계</h1>

<h2> 목차 (Table of Contents)</h2>
<ol>
  <li><a href="#architecture">시스템 아키텍처 구성도</a></li>
  <li><a href="#background">배포 개요 및 도입 배경</a></li>
  <li><a href="#tech-stack">기술 스택</a></li>
  <li><a href="#compare">배포 구조 비교</a></li>
  <li><a href="#process">수작업 배포 프로세스 설계</a></li>
  <li><a href="#risks">수작업 배포의 한계 및 리스크</a></li>
  <li><a href="#improvement">향후 개선 방향</a></li>
</ol>

<h2 id="architecture">1. 시스템 아키텍처 구성도</h2>
<img width="890" alt="Image" src="https://github.com/user-attachments/assets/45585c98-d6f8-45a2-8a1d-003e39dea237" />


<h2 id="bigbang">2. 빅뱅 배포 계획 수립 및 분석</h2>

<h3>2.1. 빅뱅 배포 정의</h3>
<p>
  빅뱅 배포는 시스템의 모든 구성 요소를 한 번에 통합하여 배포하는 방식<br />
  초기 서비스 구축 시, 복잡한 배포 자동화나 환경 분리를 생략하고, 전체 애플리케이션을 단일 서버 또는 환경에 수작업으로 배포함으로써 빠르게 런칭할 수 있는 전략
</p>

<h3>2.2. 도입 배경 및 목적</h3>

<h4>2.2.1. 서비스 개요 및 환경</h4>
<p>
본 프로젝트는 카카오테크 부트캠프 참가자들의 모의 면접 준비를 돕기 위한 1:1 면접 매칭 서비스이다.
</p>

<ul>
  <li><strong>회원가입 및 로그인:</strong> 사용자는 카카오계정 연동(OAuth2)를 통해 회원가입하고 로그인할 수 있음</li>
  <li><strong>면접 매칭 기능:</strong> 유사한 직무/기술 스택을 선택한 사용자 간 1:1 면접 매칭 수행</li>
  <li><strong>AI 꼬리질문 생성 기능:</strong> 면접 중 사용자가 선택한 질문에 대해, AI가 관련된 꼬리질문을 생성해 제공</li>
</ul>

<p>
[전체 작업은 수작업으로 배포] 
</p>
<ul>
  <li>백엔드(Spring Boot), 프론트엔드(React), 데이터베이스(MySQL)를 모두 하나의 EC2 인스턴스에 통합 배포</li>
  <li>꼬리질문 생성용 AI 서버는 별도로 GCP Compute Engine에 배포하여 통신하도록 구성한다.</li>
</ul>

<h4>2.2.2. 서비스 운영 환경 (MVP 기준)</h4>

<table>
  <head>
    <tr>
      <th>항목</th>
      <th>내용</th>
    </tr>
  </head>
  <body>
    <tr><td>초기 사용자 수</td><td>약 50~100명 예상 (카카오테크 부트캠프 참가자 한정)</td></tr>
    <tr><td>사용 패턴</td><td>초반에는 실제 사용자보다는 개발팀의 QA 및 내부 테스트 위주로 활용</td></tr>
    <tr><td>동시 접속</td><td>매우 적을 것으로 예상됨</td></tr>
    <tr><td>배포 빈도</td><td>기능 변경 사항이 확정된 후 수동 반영 → 초기에는 낮지만, QA 피드백에 따라 1~2주 단위 수정 가능성 있음</td></tr>
  </body>
</table>

<h3>2.3. 빅뱅 배포 선택 이유</h3>

<ol>
  <li>
    <strong>기능 간 결합도와 통합성 중심의 구조</strong>
    <ul>
      <li>회원가입 → 로그인 → 면접 매칭 → 꼬리질문 생성이 하나의 흐름으로 유기적으로 연결</li>
      <li>각 기능이 강하게 연동되므로 전체 흐름을 동시에 배포하고 테스트하는 것이 효율적</li>
    </ul>
  </li>

  <li>
    <strong>내부 QA 및 기능 검증 중심</strong>
    <ul>
      <li>실제 사용자보다 팀원 중심의 테스트 목적이 크기 때문에 전체 기능 일괄 배포가 더 적합</li>
      <li>무중단 배포보다는 전체 흐름 검증이 우선</li>
    </ul>
  </li>

  <li>
    <strong>초기 리소스 제약</strong>
    <ul>
      <li>인프라, 인력, 시간 모두 제한적이므로 수작업 배포가 현실적 선택</li>
      <li>CI/CD는 추후 도입 예정</li>
    </ul>
  </li>

  <li>
    <strong>빠른 피드백 루프 형성</strong>
    <ul>
      <li>MVP는 빠른 피드백 수집과 반복 개선이 중요</li>
      <li>수작업 배포라도 반복 주기를 짧게 가져가는 전략이 효과적</li>
    </ul>
  </li>

  <li>
    <strong>낮은 기술적 복잡도 및 위험</strong>
    <ul>
      <li>동시접속자 수, 트래픽, 보안 요구 수준이 낮음</li>
      <li>간단한 환경에서도 안정적인 운영 가능</li>
    </ul>
  </li>
</ol>

<h3>2.4. 빅뱅 배포 방식의 장점</h3>

<table>
  <head>
    <tr>
      <th>장점</th>
      <th>설명</th>
    </tr>
  </head>
  <body>
    <tr>
      <td><strong>단순한 배포 절차</strong></td>
      <td>프론트, 백엔드, DB를 하나의 서버에서 통합 실행 <br> → 설정과 배포 간편</td>
    </tr>
    <tr>
      <td><strong>빠른 MVP 출시</strong></td>
      <td>CI/CD 없이도 빠르게 MVP를 런칭 가능</td>
    </tr>
    <tr>
      <td><strong>적은 리소스로 운영 가능</strong></td>
      <td>EC2 하나로 전체 구성 가능, 초기 비용 절감</td>
    </tr>
    <tr>
      <td><strong>빠른 피드백 사이클</strong></td>
      <td>수작업 배포지만 즉시 전체 적용 가능 <br> → 테스트-수정 루프가 빠름</td>
    </tr>
    <tr>
      <td><strong>낮은 초기 위험 부담</strong></td>
      <td>외부 사용자 적고, 트래픽 부담 낮아 시스템 리스크도 작음</td>
    </tr>
  </body>
</table>


<h3>2.5. GCP 도입 배경 및 멀티 클라우드 사용 이유</h3>

<h4>2.5.1. GCP 도입 이유</h4>
<ul>
  <li>
    <strong>무료 크레딧 활용:</strong> GCP 신규 사용자에게 제공되는 40만 원 상당의 무료 크레딧을 적극 활용하여, 
    초기 학습 및 테스트 목적의 인프라를 운영할 수 있습니다. 해당 크레딧은 90일 동안 다양한 GCP 리소스(GPU 인스턴스 포함)를 사용할 수 있어 
    비용 부담 없이 AI 기능 실험이 가능
  </li>
</ul>

<h4>2.5.2. AWS 단독 vs 멀티 클라우드(AWS + GCP) 비용 비교</h4>

<table border="1" cellpadding="8" cellspacing="0">
  <head>
    <tr>
      <th>항목</th>
      <th>AWS 단독 사용</th>
      <th>멀티 클라우드 사용 (AWS + GCP)</th>
    </tr>
  </head>
  <body>
    <tr>
      <td><strong>AI 연산 인스턴스 (예: GPU)</strong></td>
      <td>
        AWS EC2 g4dn.xlarge<br />
        약 <strong>1.2~1.4 USD/시간</strong><br />
        월 50시간 사용 시 약 <strong>7~8만 원</strong>
      </td>
      <td>
        GCP GPU 인스턴스<br />
        <strong>GCP 무료 크레딧 40만 원 사용</strong><br />
        3개월 동안 <strong>비용 0원</strong>
      </td>
    </tr>
    <tr>
      <td><strong>AI 스토리지 및 데이터 처리</strong></td>
      <td>
        S3, SageMaker 연계 시<br />
        스토리지 + I/O 요청별 과금<br />
        <strong>약 1~2만 원/월</strong>
      </td>
      <td>
        GCP Cloud Storage 및 BigQuery 사용<br />
        <strong>크레딧 내 무료 사용</strong>
      </td>
    </tr>
    <tr>
      <td><strong>총 AI 관련 인프라 비용</strong></td>
      <td><strong>월 약 9~10만 원</strong></td>
      <td><strong>0원 (무료 크레딧 내 전액 커버)</strong></td>
    </tr>
  </body>
</table>

<p>
  따라서, 단기적으로는 GCP의 크레딧을 활용하여 비용을 최소화하고, 장기적으로는 각 클라우드의 장점을 살리는 구조를 통해 
  운영비 절감과 서비스 유연성 확보
</p>

<h2 id="tech-stack">3. 기술 스택</h2>
<table>
  <head>
    <tr><th>구분</th><th>기술</th></tr>
  </head>
  <body>
    <tr><td>프론트엔드</td><td>React</td></tr>
    <tr><td>백엔드</td><td>Spring Boot</td></tr>
    <tr><td>데이터베이스</td><td>MySQL (EC2 설치)</td></tr>
    <tr><td>서버</td><td>AWS EC2 </td></tr>
    <tr><td>도메인</td><td>Route 53</td></tr>
    <tr><td>스토리지</td><td>Amazon S3</td></tr>
    <tr><td>외부 연동</td><td>GCP AI Instance (API 연동)</td></tr>
  </body>
</table>

<h2 id="compare">4. 배포 구조 비교</h2>
<table>
  <head>
    <tr>
      <th>항목</th>
      <th>수작업(Big Bang) 배포</th>
      <th>CI/CD 자동화 배포</th>
    </tr>
  </head>
  <body>
    <tr><td>자동화 여부</td><td>없음</td><td>있음</td></tr>
    <tr><td>배포 대상</td><td>전체 서비스 일괄</td><td>선택적/점진적</td></tr>
    <tr><td>인적 개입</td><td>높음</td><td>낮음</td></tr>
    <tr><td>배포 속도</td><td>느림</td><td>빠름</td></tr>
    <tr><td>다운타임 발생 가능성</td><td>높음 (서비스 중단 O)</td><td>낮음 (무중단 가능)</td></tr>
    <tr><td>롤백</td><td>수동</td><td>자동 가능</td></tr>
  </body>
</table>

<h2 id="process">5. 수작업 배포 프로세스 설계</h2>

<h3>5.1. 배포 시나리오</h3>
<table>
  <head>
    <tr>
      <th>단계</th>
      <th>작업 내용</th>
      <th>도구/명령어</th>
      <th>다운타임</th>
    </tr>
  </head>
  <body>
    <tr><td>1</td><td>EC2 SSH 접속</td><td><code>ssh ec2-user@&lt;IP&gt;</code></td><td>없음</td></tr>
    <tr><td>2</td><td>Git pull</td><td><code>git pull origin main</code></td><td>O</td></tr>
    <tr><td>3</td><td>백엔드 빌드/실행</td><td><code>./gradlew build && java -jar build/*.jar</code></td><td>O</td></tr>
    <tr><td>4</td><td>서버 프로세스 중단</td><td><code>pkill -f java</code></td><td>시작</td></tr>
    <tr><td>5</td><td>프론트엔드 배포</td><td><code>npm run build && cp -r build/* /var/www/html/</code></td><td>O</td></tr>
    <tr><td>6</td><td>서버 상태 확인</td><td><code>curl localhost:8080/health</code></td><td>종료</td></tr>
  </body>
</table>

<ul>
  <li><strong>총 예상 소요 시간:</strong> 약 10~15분</li>
  <li><strong>다운타임 예상:</strong> 새벽시간 서비스 중단 후 점검<br>→점검시 점검 공지 페이지 팝업</li>
</ul>

<h3>5.2. 배포 전 점검 체크리스트</h3>

<table border="1">
  <tr><th>항목</th><th>확인 여부</th><th>비고</th></tr>
  <tr><td>서버 접근 권한 확인</td><td>☐</td><td>EC2 SSH</td></tr>
  <tr><td>Git 브랜치 상태</td><td>☐</td><td>main 최신 여부</td></tr>
  <tr><td>빌드 성공 여부</td><td>☐</td><td>에러 로그 확인</td></tr>
  <tr><td>환경 변수 설정</td><td>☐</td><td>.env 파일 확인</td></tr>
  <tr><td>DB 연결 상태</td><td>☐</td><td>MySQL 정상 연결</td></tr>
  <tr><td>프론트 빌드 확인</td><td>☐</td><td>npm run build 성공</td></tr>
  <tr><td>백업 여부</td><td>☐</td><td>이전 버전 zip 보관</td></tr>
</table>

<h3>5.3. 담당자 역할 분담표</h3>

<table border="1">
  <tr><th>이름</th><th>역할</th><th>비고</th></tr>
  <tr><td>ken(클라우드)</td><td>백엔드 배포 / 로그 모니터링</td><td>Spring Boot, EC2</td></tr>
  <tr><td>jihoo(클라우드)</td><td>프론트 배포 / UI 테스트</td><td>React, Nginx</td></tr>
  <tr><td>ken,jihoo(클라우드)</td><td>배포 로그 정리 및 보고</td><td>배포 보고서 작성</td></tr>
  <tr><td>ken,jihoo(클라우드)</td><td>기능 테스트 / 장애 감지</td><td>Test Case 수행</td></tr>
</table>

<h3>5.4. 수작업 배포 스크립트 (FE / BE / AI)</h3>

<h4>5.4.1 백엔드(Spring Boot) 배포 스크립트</h4>

<pre><code class="language-bash">#!/bin/bash

echo "[BE] 백엔드 배포 시작..."

# 1. EC2 접속 생략 (로컬 실행 가정)
echo "[1] 기존 백엔드 프로세스 중지 중..."
pkill -f 'java -jar'

# 2. Git 업데이트
echo "[2] 최신 코드 pull 중..."
cd /home/ec2-user/backend
git pull origin main

# 3. 빌드 및 실행
echo "[3] Gradle 빌드 중..."
./gradlew build

echo "[4] JAR 실행 중..."
nohup java -jar build/libs/*.jar > /home/ec2-user/logs/backend.log 2>&1 &

echo "[5] 서버 상태 확인 중..."
sleep 5
curl -f http://localhost:8080/health || echo "⚠️ 서버 상태 확인 실패"

echo "[BE] 백엔드 배포 완료"
</code></pre>

<h4>5.4.2. 프론트엔드(React) 배포 스크립트</h4>

<pre><code class="language-bash">#!/bin/bash

echo "[FE] 프론트엔드 배포 시작..."

# 1. 코드 위치로 이동 및 업데이트
cd /home/ec2-user/frontend
echo "[1] Git pull..."
git pull origin main

# 2. 빌드 및 배포
echo "[2] React 앱 빌드 중..."
npm install
npm run build

echo "[3] 빌드 결과 복사 중..."
rm -rf /var/www/html/*
cp -r build/* /var/www/html/

echo "[FE] 프론트엔드 배포 완료"
</code></pre>

<h4>5.4.3. AI 서버 배포 스크립트 (GCP)</h4>

<pre><code class="language-bash">#!/bin/bash

echo "[AI] 꼬리질문 AI 서버 배포 시작..."

# 1. SSH 접속 후 작업 (GCP에서 직접 실행 가정)
cd /home/gcp-user/ai-server
echo "[1] Git pull..."
git pull origin main

# 2. Python 환경 실행
echo "[2] 가상환경 활성화 및 라이브러리 설치"
source venv/bin/activate
pip install -r requirements.txt

# 3. 서버 재시작
echo "[3] 기존 서버 종료..."
pkill -f 'python main.py'

echo "[4] AI 서버 실행..."
nohup python main.py > ai.log 2>&1 &

echo "[AI] 배포 완료"
</code></pre>


<h2 id="risks">6. 수작업 배포의 한계 및 리스크</h2>
<table>
  <head>
    <tr><th>항목</th><th>설명</th></tr>
  </head>
  <body>
    <tr><td>인적 오류 가능성</td><td>명령어 오타, git 브랜치 실수 등</td></tr>
    <tr><td>배포 시간 증가</td><td>프로세스 중단~기동까지 평균 10분 소요</td></tr>
    <tr><td>사용자 서비스 중단</td><td>실시간 사용자에게 오류 노출 위험</td></tr>
    <tr><td>확장성 한계</td><td>사용자 증가 시 EC2 수동 관리 어려움</td></tr>
    <tr><td>협업 비효율</td><td>특정 인원에게만 배포 작업 집중됨</td></tr>
  </body>
</table>

<h2 id="improvement">7. 향후 개선 방향</h2>
<ul>
  <li>CI 도구(Jenkins, GitHub Actions) 도입으로 자동화</li>
  <li>Blue/Green 배포 전략을 통해 무중단 배포 설계</li>
  <li>EC2 분리 또는 ECS/EKS 등 컨테이너 기반 전환</li>
  <li>배포 로그 저장 및 롤백 전략 수립</li>
  <li>IaC (Terraform 등) 및 Ansible 도입 검토</li>
</ul>

<h2 id="rollback">8. 롤백 전략 (Big Bang 수작업 배포용)</h2>

<h3>8.1. 롤백 개요</h3>
<p>
  Big Bang 배포에서는 전체 서비스를 한 번에 배포하기 때문에 하나의 구성 요소라도 오류가 발생하면 전체 서비스 중단으로 이어질 수 있습니다.
  이를 대비해 이전 버전으로 빠르게 복구할 수 있는 수동 롤백 시나리오를 마련해야 합니다.
</p>

<h3>8.2. 롤백 전략 구조</h3>
<ul>
  <li><strong>백업 구조:</strong> 배포 전에 기존 JAR, React 빌드 파일을 <code>/home/ec2-user/backup</code> 디렉토리에 보관</li>
  <li><strong>파일 네이밍:</strong> 백업 파일명에 타임스탬프 또는 Git 커밋 해시 포함</li>
  <li><strong>실행 방식:</strong> 오류 발생 시 백업 파일 복구 → 서버 재시작 → 헬스체크</li>
</ul>

<h3>8.3. 롤백 스크립트 예시</h3>
<pre><code class="language-bash">#!/bin/bash

echo "[🔁 ROLLBACK] 롤백 작업 시작"

# 롤백 대상 버전 명시 (예: 20250421_2100)
VERSION="20250421_2100"

# 백엔드 롤백
echo "[1] 백엔드 롤백 중..."
pkill -f 'java -jar'
cp /home/ec2-user/backup/backend_$VERSION.jar /home/ec2-user/backend/build/libs/app.jar
nohup java -jar /home/ec2-user/backend/build/libs/app.jar > /home/ec2-user/logs/backend.log 2>&1 &

# 프론트엔드 롤백
echo "[2] 프론트엔드 롤백 중..."
rm -rf /var/www/html/*
cp -r /home/ec2-user/backup/frontend_$VERSION/* /var/www/html/

# 헬스체크
echo "[3] 서버 상태 확인..."
sleep 5
curl -f http://localhost:8080/health || echo "⚠️ 백엔드 헬스체크 실패"

echo "[✅ ROLLBACK] 롤백 완료 (버전: $VERSION)"
</code></pre>

<h3>8.4. 롤백 체크리스트</h3>
<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr><th>항목</th><th>체크 여부</th><th>비고</th></tr>
  </thead>
  <tbody>
    <tr><td>이전 버전 백업 파일 존재 여부</td><td>☑</td><td><code>/backup/</code> 디렉토리 확인</td></tr>
    <tr><td>롤백 대상 버전 확인</td><td>☑</td><td>커밋 해시 또는 타임스탬프 기준</td></tr>
    <tr><td>롤백 실행 전 서비스 중단</td><td>☑</td><td><code>pkill -f</code> 로 프로세스 종료</td></tr>
    <tr><td>로그 및 헬스체크 확인</td><td>☑</td><td><code>/logs/backend.log</code>, <code>/health</code> API</td></tr>
  </tbody>
</table>

<h3>8.5. 향후 개선 제안</h3>
<ul>
  <li>배포 스크립트 내 자동 백업 기능 포함:
    <pre><code class="language-bash">
cp build/libs/*.jar /home/ec2-user/backup/backend_$(date +%Y%m%d_%H%M).jar
cp -r build/* /home/ec2-user/backup/frontend_$(date +%Y%m%d_%H%M)
    </code></pre>
  </li>
  <li><strong>자동 버전 탐지 기능 추가:</strong> 가장 최신 백업을 기준으로 자동 롤백</li>
  <li><strong>
