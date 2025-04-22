<h1>3단계: CD(지속적 배포) 파이프라인 구축</h1>

<h2>1. CD 아키텍처 개요</h2>

<p>본 프로젝트는 카카오테크 부트캠프 참가자들을 위한 1:1 모의 면접 매칭 서비스로, 사용자 수가 제한적이고, 기능 간 결합도가 높으며, 초기에는 빠른 반복 테스트와 안정적 배포가 병행되어야 한다는 특성을 가진다.</p>

<p>기존 2단계까지는 Jenkins 기반의 CI 파이프라인만 적용된 상태로, 빌드와 테스트는 자동화되었지만, 운영 환경 반영은 수동으로 진행되며 반복적인 배포 작업과 인적 오류 발생 가능성이 존재하였다.</p>

<p>이러한 상황에서 지속적 배포(CD)를 통해, 아래와 같은 구조를 도입한다:</p>

<ul>
  <li>Jenkins 서버에서 main 브랜치 머지 시 자동으로 산출물을 빌드하고,</li>
  <li>Blue 환경(테스트용 운영 인스턴스)에 배포한 후,</li>
  <li>검증을 마치고 승인되면 Green 환경(실 운영)에 트래픽을 전환하는 구조를 채택한다.</li>
</ul>

<p>이를 통해 반복 작업 제거, 안정성 강화, 운영 통제 유지라는 세 가지 요구를 동시에 충족시킨다.</p>
<img width="901" alt="Image" src="https://github.com/user-attachments/assets/e56c71dd-234f-4196-ab43-4c43fb346ca1" />
<p><strong>구성:</strong> GitHub + Jenkins (EC2) + 서비스 EC2(Blue/Green), GCP AI 서버</p>

<hr data-start="653" data-end="656" class="">
<h2 data-start="658" data-end="681" class=""><strong data-start="661" data-end="681">2. CD 방식 및 도입 배경</strong></h2>
<h3 data-start="683" data-end="718" class="">2.1 선택한 방식: Continuous Delivery</h3>
<p data-start="720" data-end="743" class="">현재 서비스는 다음과 같은 조건을 가진다:</p>
<ul data-start="745" data-end="1158">
<li data-start="745" data-end="832" class="">
<p data-start="747" data-end="832" class="">실제 사용자보다 팀 내부의 QA 주기가 짧고 자주 반복됨<br data-start="778" data-end="781">
→ 코드 변경 후 즉시 전체 흐름을 테스트할 수 있는 반복 가능한 배포 체계가 필요함</p>
</li>
<li data-start="833" data-end="930" class="">
<p data-start="835" data-end="930" class="">기능 간 연결성이 높아 한 번의 배포에서 전체 흐름 검증이 필요함<br data-start="871" data-end="874">
→ 회원가입 → 로그인 → 매칭 → 질문 생성 → AI 꼬리질문 응답까지 단일 흐름으로 연결됨</p>
</li>
<li data-start="931" data-end="1070" class="">
<p data-start="933" data-end="1070" class="">AI 꼬리질문 기능(GCP)의 비동기 연동 구조로 인해 운영 반영 시점의 제어가 중요함<br data-start="981" data-end="984">
→ 백엔드 또는 프론트의 변경이 운영 중 AI 응답 흐름에 영향을 줄 수 있음<br data-start="1029" data-end="1032">
→ 운영 반영은 사전 검증 후 수동 승인을 통해 신중하게 진행</p>
</li>
<li data-start="1071" data-end="1158" class="">
<p data-start="1073" data-end="1158" class="">초기 서비스인 만큼 완전 자동화보다는 사람이 승인하는 형태가 적절함<br data-start="1110" data-end="1113">
→ 자동 운영 반영 시 예기치 못한 오류가 발생하면 사용자가 직접 마주하게 됨</p>
</li>
</ul>
<p data-start="1160" data-end="1326" class="">이러한 상황에서 Continuous Deployment(자동 운영 반영) 는 위험 부담이 크고,수동 배포는 반복 작업이 많아 비효율적이므로,<br data-start="1250" data-end="1253">
→ 운영 반영 직전까지만 자동화하고 반영 자체는 수동 승인을 받는 Continuous Delivery 방식이 가장 적절하다.</p>
<hr data-start="1328" data-end="1331" class="">
<h3 data-start="1333" data-end="1350" class="">2.2 CD 도입 비교표</h3>

<!-- 도입 전/후 비교 표 -->
<table border="1">
  <tr>
    <th>항목</th>
    <th>도입 전 문제점</th>
    <th>CD 도입 기대 효과</th>
  </tr>
  <tr>
    <td><strong>배포 반복</strong></td>
    <td>PR 반영 때마다 수동으로 EC2 접속, JAR 교체, React build 복사 수행</td>
    <td><code>main</code> 브랜치 merge 시 자동 배포 → 반복 작업 제거</td>
  </tr>
  <tr>
    <td><strong>인적 오류</strong></td>
    <td><code>git pull</code> 누락, 빌드 실패 미확인, <code>deploy.sh</code> 누락 등 실수 가능성 높음</td>
    <td>자동화된 스크립트로 인적 실수 최소화</td>
  </tr>
  <tr>
    <td><strong>다운타임</strong></td>
    <td>서버 수동 중단 후 실행 → 사용자 오류 노출 가능성</td>
    <td>Blue 서버에서 사전 테스트 후 트래픽 전환 → 무중단 배포 가능</td>
  </tr>
  <tr>
    <td><strong>협업 병목</strong></td>
    <td>배포 담당자에게 작업 집중</td>
    <td>승인만으로 누구나 배포 가능 → 역할 분산</td>
  </tr>
  <tr>
    <td><strong>운영 통제 미흡</strong></td>
    <td>실시간으로 운영에 반영되어 문제 시 즉시 대응 어려움</td>
    <td>승인 전까지는 Blue 환경에만 반영 → 안정성 확보</td>
  </tr>
</table>

<!-- 배포 전략 설명 -->
<h2>3. 배포 전략: Blue-Green</h2>

<h3>3.1 선택한 전략: Blue-Green 배포</h3>

<p>
Blue-Green 배포는 두 개의 동일한 환경(Blue: 테스트, Green: 운영)을 유지하면서,<br>
새로운 버전을 Blue 환경에 먼저 배포하고 테스트한 뒤,<br>
문제가 없을 경우에만 트래픽을 Green에서 Blue로 전환하는 방식이다.
</p>

<p><strong>서비스의 특성</strong></p>
<ul>
  <li>실제 사용자보다 QA 주기가 짧고 반복되므로, 새 버전을 내부에서 충분히 검증한 후 운영에 반영해야 함</li>
  <li>모든 기능이 유기적으로 연결된 단일 흐름이므로, 전체 테스트 후 한번에 반영하는 구조가 안정적</li>
  <li>AI 꼬리질문 기능(GCP) 과의 연결로 인해 운영 반영 시점 통제가 중요</li>
  <li>운영 트래픽이 많지 않아 서버 2개를 유지하면서도 병렬 테스트가 가능</li>
</ul>

<!-- 전략 비교 표 -->
<h3>3.2 배포 전략 비교 및 선택 이유</h3>

<table border="1">
  <tr>
    <th>전략</th>
    <th>설명</th>
    <th>우리 서비스와의 적합도</th>
  </tr>
  <tr>
    <td><strong>Rolling Update</strong></td>
    <td>기존 서버를 하나씩 새 버전으로 교체</td>
    <td>단계별 전환 중 실패 시 전체 장애 발생 가능 → 기능 간 결합도 높아 부적합</td>
  </tr>
  <tr>
    <td><strong>Canary Release</strong></td>
    <td>일부 사용자에게만 새 버전 배포 후 반응 확인</td>
    <td>우리 서비스는 사용자 수 적고 QA 주도 → 소수 사용자 기반 테스트의 이점이 없음</td>
  </tr>
  <tr>
    <td><strong>Blue-Green</strong></td>
    <td>새 서버에 전체 배포 후 성공 시 트래픽 전환</td>
    <td>전체 흐름을 하나의 환경에서 완전 검증<br>트래픽 전환만으로 롤백 용이<br>AI 연동 구조상 시점 통제 유리</td>
  </tr>
</table>

<p>
<strong>결론:</strong> Blue-Green은 전체 흐름을 운영 전 검증할 수 있고, 트래픽 전환만으로 빠르게 롤백할 수 있어 우리 서비스에 최적화된 전략이다.
</p>
<!-- 3.3 기존 방식과의 비교 -->
<h3>3.3 기존 방식과의 비교</h3>
<table border="1">
  <tr>
    <th>항목</th>
    <th>기존 방식 (단일 EC2)</th>
    <th>Blue-Green 배포</th>
  </tr>
  <tr>
    <td>테스트 환경</td>
    <td>없음, 바로 운영 반영</td>
    <td>Blue에서 사전 검증 가능</td>
  </tr>
  <tr>
    <td>롤백</td>
    <td>어려움 (기존 파일 덮어씀)</td>
    <td>트래픽 전환으로 즉시 복구 가능</td>
  </tr>
  <tr>
    <td>무중단 배포</td>
    <td>불가능 (서버 중단 후 재시작)</td>
    <td>가능 (Green은 계속 운영 중)</td>
  </tr>
</table>

<!-- 3.4 기대 효과 요약 -->
<h3>3.4 기대 효과 요약</h3>
<ul>
  <li>배포 실패 시 서비스 영향 최소화</li>
  <li>운영 반영 시점 통제 가능 → Continuous Delivery에 최적화</li>
  <li>테스트와 운영을 분리하여 QA 효율성 증가</li>
  <li>기능 연동 및 AI 서비스 연결 오류 방지</li>
</ul>

<!-- 4. CD 적용 범위 및 브랜치 전략 -->
<h2>4. CD 적용 범위 및 브랜치 전략</h2>

<h3>4.1 브랜치 기준</h3>
<table border="1">
  <tr>
    <th>브랜치</th>
    <th>역할</th>
    <th>CI 적용</th>
    <th>CD 적용</th>
    <th>흐름 요약</th>
  </tr>
  <tr>
    <td><code>feature/*</code></td>
    <td>기능 개발</td>
    <td>X</td>
    <td>X</td>
    <td>개인 개발/ CI 도입X</td>
  </tr>
  <tr>
    <td><code>dev</code></td>
    <td>통합 테스트</td>
    <td>O</td>
    <td>X</td>
    <td>여러 기능 통합 테스트/QA용</td>
  </tr>
  <tr>
    <td><code>main</code></td>
    <td>운영 릴리즈</td>
    <td>O</td>
    <td>O</td>
    <td>운영용 기능 배포 시작<br>
        Jenkins에서 CI 수행 후 CD로 Blue 서버 자동 배포</td>
  </tr>
  <tr>
    <td><code>hotfix/*</code></td>
    <td>운영 중 긴급 수정</td>
    <td>O</td>
    <td>O</td>
    <td>운영 중 발생한 버그 패치 / 긴급 반영 필요 시 사용</td>
  </tr>
</table>

<p>- <code>main</code> 및 <code>hotfix/*</code> 브랜치에 병합된 커밋은 Jenkins Webhook을 통해 CD 파이프라인이 자동 트리거되며,</p>
<p>- Jenkins EC2에서 빌드된 산출물이 Blue 서버에 먼저 배포됨</p>

<h3>4.2 적용 범위</h3>
<ul>
  <li><strong>프론트엔드 (React)</strong>: <code>npm run build</code> → 정적 파일(<code>build/</code>) 생성
    <ul>
      <li>→ Blue EC2의 Nginx 경로(<code>/var/www/html-blue</code>)에 업로드</li>
    </ul>
  </li>
  <li><strong>백엔드 (Spring Boot)</strong>: <code>./gradlew build</code> → <code>.jar</code> 산출
    <ul>
      <li>→ Blue EC2에 scp로 전송 후 <code>deploy.sh</code> 실행하여 서버 재시작</li>
    </ul>
  </li>
  <li><strong>AI 서버 (GCP, FastAPI)</strong>: Jenkins에서 자동 빌드 및 원격 배포(CD) 수행
    <ul>
      <li>→ GCP Compute Engine에서 Git Pull + 가상환경 실행 or SCP 방식</li>
      <li>→ AI 서버는 독립적으로 동작하므로 Blue-Green 대상은 아니지만, <code>main</code>에 병합되면 같은 시점에 트래픽 전환 없이 최신 버전으로 자동배포 됨</li>
    </ul>
  </li>
</ul>
<h2>5. CD 파이프라인 흐름도</h2>

<h3>5.1 전체 배포 흐름</h3>
<pre><code>[main 브랜치 Merge]
      ↓
[GitHub Webhook → Jenkins Trigger]
      ↓
[Checkout + Build + Test + Static Analysis]
      ↓
┌────────────────────────────┬────────────────────────────┐
│                            │                            │
│ [프론트/백엔드 산출물 생성]    │ [AI 서버 산출물 생성]         │
│ (.jar, build/, deploy.sh)  │ (main.py, 모델 파일 등)       │
│                            │                            │
│       ↓                    │            ↓               │
│ [SCP로 Blue EC2 서버 전송]     │ [SCP 또는 git pull로 GCP 전송] │
│       ↓                    │            ↓               │
│ [SSH 접속 후 deploy.sh 실행] │ [GCP 서버에서 deploy.sh 실행]  │
│       ↓                    │            ↓               │
│ [Blue EC2에 배포 완료]        │ [AI 서버에 덮어쓰기 배포]       │
└──────────┬─────────────────┴────────────────────────────┘
           ↓
  [QA 담당자 검증 후 수동 승인]
           ↓
  [Nginx 트래픽 Blue → Green 전환]
           ↓
    [최종 운영 환경 전환 완료]
</code></pre>

<h3>5.2 트리거 조건</h3>
<ul>
  <li>main 브랜치로 merge 발생 시 자동 실행</li>
  <li>모든 테스트 성공 및 빌드 오류 0건일 때만 배포 수행</li>
</ul>

<h2>6. 단계별 처리 로직</h2>
<table border="1">
  <tr><th>단계</th><th>설명</th><th>도구/스크립트</th></tr>
  <tr><td>Checkout</td><td>GitHub에서 코드 clone</td><td>Jenkinsfile</td></tr>
  <tr><td>Build</td><td>Gradle 빌드 / npm 빌드</td><td>Jenkinsfile</td></tr>
  <tr><td>Test</td><td>JUnit / Jest / Pytest 실행</td><td>Jenkinsfile</td></tr>
  <tr><td>정적 분석</td><td>Checkstyle, ESLint, flake8</td><td>Jenkinsfile</td></tr>
  <tr><td>산출물 전송</td><td><code>.jar</code>, <code>build/</code> → SCP 전송</td><td>Jenkinsfile</td></tr>
  <tr><td>원격 실행</td><td><code>deploy.sh</code> 원격 실행</td><td><code>ssh ec2-user@blue "bash deploy.sh"</code></td></tr>
  <tr><td>서비스 배포</td><td>기존 서비스 중단 후 새 버전 실행</td><td><code>/home/ec2-user/deploy.sh</code></td></tr>
  <tr><td>검증</td><td><code>/health</code>, <code>/ping</code> 등</td><td>Jenkins + 수동 점검</td></tr>
  <tr><td>운영 전환</td><td>Nginx 심볼릭 링크 스위칭</td><td><code>ln -sfn /blue /current &amp;&amp; nginx reload</code></td></tr>
</table>
<p>- 단계별로 모든 작업은 로그로 기록되며, 실패 시 Email로 알림 전송</p>

<h2>7. 롤백 전략</h2>
<h3>7.1 Green 환경 유지 → 문제 발생 시 트래픽 복구</h3>
<ul>
  <li>운영(Green)은 그대로, Blue에만 배포</li>
  <li>문제 발생 시 Nginx 설정만 복구하면 즉시 롤백 가능
    <ul><li>예: <code>ln -sfn /green /current &amp;&amp; nginx reload</code></li></ul>
  </li>
  <li>배포 전에 이전 <code>.jar</code>, <code>build/</code>는 자동 백업됨 (<code>.bak</code> 네이밍)</li>
</ul>

<h3>7.2 롤백 시나리오</h3>
<pre><code># 문제 발생 시 롤백 스크립트
ln -sfn /var/www/html-green /var/www/html
systemctl restart nginx
</code></pre>
<h3>7.3 안전 장치</h3>
<ul>
  <li><code>deploy.sh</code> 내에서 <code>curl -f localhost:8080/health</code> 실패 시 배포 중단</li>
  <li><code>/var/log/deploy.log</code>에 전체 작업 기록</li>
  <li>이전 버전은 <code>/backup</code> 디렉토리에 자동 보관 (버전명 포함)</li>
</ul>
<h2>8. 배포 검증 및 모니터링, 보안 설정</h2>

<h3>8.1 알림 및 모니터링</h3>

<table border="1">
  <tr>
    <th>항목</th>
    <th>내용</th>
  </tr>
  <tr>
    <td>이메일 알림</td>
    <td>Jenkins 파이프라인 성공/실패 시 개발팀 전체 메일 전송 (<code>team@example.com</code>)</td>
  </tr>
  <tr>
    <td>Slack 알림 (계획)</td>
    <td>추후 Slack Webhook 설정 → <code>#deploy-notify</code> 채널로 전송</td>
  </tr>
  <tr>
    <td>로그 기록</td>
    <td><code>/var/log/deploy.log</code>에 배포 및 실행 기록 저장</td>
  </tr>
</table>


  현재는 Email만 사용, Slack은 프로덕트 사용량 증가 후 도입 예정


<hr>

<h3>8.2 보안 및 시크릿 관리</h3>
<ul>
  <li>Jenkins에서는 <code>credentialsId</code>를 통해 아래 정보들을 안전하게 관리:
    <ul>
      <li>GitHub Personal Access Token</li>
      <li>SSH Key (서비스 EC2 및 GCP 접속용)</li>
      <li>SonarQube Token (정적 분석 시 사용)</li>
    </ul>
  </li>
  <li>모든 환경 변수는 <code>.env</code> 파일로 구성하고, EC2에만 직접 존재</li>
  <li><code>.env</code> 파일은 Git에 포함되지 않으며, SCP 배포 제외 대상에 등록되어 있음</li>
</ul>

<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>파이프라인 구성 명세</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            margin: 20px;
        }
        pre {
            background-color: #f4f4f4;
            padding: 10px;
            border-radius: 5px;
            white-space: pre-wrap;
            word-wrap: break-word;
        }
        h1, h2 {
            color: #333;
        }
    </style>
</head>
<body>

    <h1>9. 파이프라인 구성 명세</h1>

    <h2>9.1. Swap 메모리 설정</h2>
    <p>EC2 스펙에 따라 메모리 사양이 다를 수 있으며, Jenkins 실행 중에 메모리 부족으로 작업이 중단될 수 있습니다. 이를 방지하기 위해서 스왑 메모리를 설정해 줍니다.</p>

    <pre>
        // swap 파일을 생성
        $ sudo mkdir /var/spool/swap
        $ sudo touch /var/spool/swap/swapfile
        $ sudo dd if=/dev/zero of=/var/spool/swap/swapfile count=2048000 bs=1024

        // swap 파일을 설정
        $ sudo chmod 600 /var/spool/swap/swapfile
        $ sudo mkswap /var/spool/swap/swapfile
        $ sudo swapon /var/spool/swap/swapfile

        // swap 파일을 등록
        $ sudo vim /etc/fstab
        // /etc/fstab 파일에 다음 내용 추가
        /var/spool/swap/swapfile none swap defaults 0 0

        // 메모리 상태 확인
        $ free -h
    </pre>

    <h2>9.2. BE 파이프라인 구축</h2>
    <p>백엔드 파이프라인을 구축하기 위한 예시입니다.</p>

    <pre>
        pipeline {
            agent any
            tools {
                gradle 'gradle'
            }
            stages {
                stage('Git Clone') {
                    steps {
                        git branch: 'develop-be', url: 'https://github.com/woowacourse-teams/2022-momo.git'
                    }
                }
                stage('BE-Build') {
                    steps {
                        dir("./backend") {
                            sh "./gradlew clean build"
                        }
                    }
                }
                stage('Deploy') {
                    steps {
                        sshagent(credentials: ['aws_key']) {
                            sh '''
                                ssh -o StrictHostKeyChecking=no ubuntu@192.168.xxx.xxx uptime
                                scp /var/jenkins_home/workspace/Momo/backend/build/libs/momo-0.0.1-SNAPSHOT.jar ubuntu@192.168.xxx.xxx:/home/ubuntu/momo
                                ssh -t ubuntu@192.168.xxx.xxx ./deploy.sh
                            '''
                        }
                    }
                }
            }
        }
    </pre>

    <h2>9.3. FE 파이프라인 구축</h2>

    <h3>9.3.1. (프론트) 배포 서버에 Nginx 설치</h3>
    <p>배포 서버에 Nginx를 설치하고 설정하는 과정입니다.</p>

    <pre>
        // NGINX 설치
        sudo apt install nginx

        // 기본 설정파일 제거
        sudo rm /etc/nginx/sites-available/default
        sudo rm /etc/nginx/sites-enabled/default

        // NGINX 설정파일 생성
        sudo vi /etc/nginx/sites-available/project.conf
    </pre>

    <p>NGINX 설정 파일 예시:</p>
    <pre>
        server {
            listen 80;
            location / {
                root /home/ubuntu/dist;
                index index.html index.htm;
                try_files $uri $uri/ /index.html;
            }
        }
    </pre>

    <pre>
        // 심볼릭 링크 생성
        sudo ln -s /etc/nginx/sites-available/project.conf /etc/nginx/sites-enabled/project.conf

        // NGINX 재실행
        sudo systemctl restart nginx
        sudo systemctl status nginx
    </pre>

    <h3>9.3.2. Jenkins에 NodeJS 플러그인 설치</h3>
    <p>Jenkins에서 React 프로젝트를 빌드하기 위해 NodeJS 플러그인을 설치합니다.</p>

    <pre>
        // NodeJS 플러그인 설치
        Jenkins 관리 → 시스템 설정 → 플러그인 관리 → NodeJS 플러그인 선택 및 설치
    </pre>

    <h3>9.3.3. 프론트 CI/CD item 생성</h3>
    <p>Jenkins에서 프론트엔드 빌드를 위한 CI/CD 파이프라인을 설정하는 예시입니다.</p>

    <pre>
        pipeline {
            agent any
            stages {
                stage('Git Clone') {
                    steps {
                        git branch: 'develop-fe', url: 'https://github.com/woowacourse-teams/2022-momo.git'
                    }
                }
                stage('FE-build') {
                    steps {
                        dir("./frontend") {
                            nodejs(nodeJSInstallationName: 'NodeJS 16.14.0') {
                                sh 'npm install && npm run build'
                            }
                        }
                    }
                }
                stage('Compression') {
                    steps {
                        dir("./frontend") {
                            sh '''
                            rm -rf node_modules
                            tar -cvf dist.tar dist
                            '''
                        }
                    }
                }
                stage('Deploy') {
                    steps {
                        sshagent(credentials: ['aws_key']) {
                            sh '''
                                scp /var/jenkins_home/workspace/FE/frontend/dist.tar ubuntu@192.xxx.xxx.xxx:/home/ubuntu
                                ssh -t ubuntu@192.xxx.xxx.xxx ./deploy.sh
                            '''
                        }
                    }
                }
            }
        }
    </pre>

    <h2>9.4. AI 파이프라인 구축</h2>

    <h3>9.4.1. AI 파이프라인 구축을 위한 준비</h3>
    <p>AI 모델을 훈련하고 배포하는 과정입니다.</p>

    <pre>
        // AI 모델 훈련을 위한 코드 저장소와 데이터 준비
        // 필요한 라이브러리와 패키지 설정 (예: TensorFlow, PyTorch 등)
        // 모델 훈련 및 평가 스크립트 작성
    </pre>

    <h3>9.4.2. AI 모델 훈련</h3>
    <pre>
        pipeline {
            agent any
            tools {
                python 'python-3.8'
            }
            stages {
                stage('Git Clone') {
                    steps {
                        git branch: 'develop-ai', url: 'https://github.com/woowacourse-teams/2022-momo-ai.git'
                    }
                }
                stage('Install Dependencies') {
                    steps {
                        dir("./ai") {
                            sh 'pip install -r requirements.txt'
                        }
                    }
                }
                stage('Train Model') {
                    steps {
                        dir("./ai") {
                            sh 'python train_model.py'
                        }
                    }
                }
                stage('Model Evaluation') {
                    steps {
                        dir("./ai") {
                            sh 'python evaluate_model.py'
                        }
                    }
                }
                stage('Deploy Model') {
                    steps {
                        sshagent(credentials: ['aws_key']) {
                            sh '''
                                scp ./ai/model.pkl ubuntu@192.xxx.xxx.xxx:/home/ubuntu/ai_model
                                ssh -t ubuntu@192.xxx.xxx.xxx ./deploy_model.sh
                            '''
                        }
                    }
                }
            }
        }
    </pre>

    <h3>9.4.3. AI 모델 배포 스크립트</h3>
    <pre>
        #!/bin/bash
        pid=$(pgrep -f ai_model)
        if [ -n "${pid}" ]
        then
                kill -15 ${pid}
                echo kill process ${pid}
        else
                echo no process
        fi

        chmod +x ./ai_model/model.pkl
        nohup python3 ./ai_model/model.py >> model.log 2>&1 &
    </pre>

</body>
</html>


<hr>

<h2>10. 향후 개선 방향</h2>

<table border="1">
  <tr>
    <th>항목</th>
    <th>개선 방향</th>
  </tr>
  <tr>
    <td><strong>무중단 배포 고도화</strong></td>
    <td>현재는 Blue-Green 구조지만, Nginx 링크 변경이 수동→ 향후에는 배포 승인 후 자동 스위칭 파이프라인 구축</td>
  </tr>
  <tr>
    <td><strong>롤백 자동화</strong></td>
    <td>오류 발생 시 자동으로 이전 버전으로 링크 전환되는 스크립트 추가 예정</td>
  </tr>
  <tr>
    <td><strong>AI 서버 성능 테스트 자동화</strong></td>
    <td>AI 서버도 부하 테스트 대상 포함 예정 (응답 지연률 분석 포함)</td>
  </tr>
  <tr>
    <td><strong>Slack 알림 통합</strong></td>
    <td>팀 내부 피드백 속도 향상을 위해 Slack Webhook 연동 계획</td>
  </tr>
  <tr>
    <td><strong>GitHub Actions + Jenkins 연계 고려</strong></td>
    <td>PR 리뷰 단계에서는 GitHub Actions로 기본 테스트, main 병합 시에만 Jenkins CD 실행 구조도 고려 가능</td>
  </tr>
</table>
