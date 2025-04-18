<h1>2단계: CI(지속적 통합) 파이프라인 구축 설계</h1>
<h2>1. CI배포 파이프라인 아키텍처</h2>
<img width="924" alt="Image" src="https://github.com/user-attachments/assets/3fcba30c-9816-4763-ae25-df67d5e48a51" />

<h2>2. CI(지속적 통합)의 필요성 및 도구 선택</h2>

<p>CI는 개발자가 코드를 자주 메인 브랜치에 병합할 수 있도록 지원하는 개발 방식이다.</p>
<p>이를 위해 CI 도구는 코드가 커밋되거나 푸시될 때 자동으로 빌드, 테스트, 정적 분석 등을 수행해 문제를 빠르게 감지하고 코드 품질을 유지하게 도와준다.</p>


<h3>2.1 도입 배경</h3>
<p>우리는 1단계에서 모든 컴포넌트를 EC2에 통합 배포하는 <strong>빅뱅 수작업 배포 방식</strong>을 사용했다.</p>
<p>이 방식은 빠른 MVP 구축에는 효과적이었지만, 서비스가 실제 운영 또는 반복 테스트 단계에 진입하면서 다음과 같은 문제가 예상되었다:</p>
<ul>
  <li>레포지토리가 백엔드, 프론트엔드, AI로 나뉘어 있음 → 각각 수동으로 빌드/배포/테스트를 해야 함</li>
  <li>피드백 반영 주기가 짧아졌고, 수동 배포 시 반복 작업이 많아짐</li>
  <li>빌드 실패/테스트 누락을 사람이 직접 확인해야 하므로 실수가 발생하기 쉬움</li>
  <li>앞으로 서비스 구조가 커질수록 수작업 배포는 한계에 부딪힐 수밖에 없음</li>
</ul>
<p>이러한 문제를 해결하기 위해, 각 레포지토리에 대해 커밋 단위로 자동으로 빌드와 테스트가 수행되는 CI 체계가 필요하게 되었고, CI 체계를 이용하여 서비스의 일관성과 안정성을 확보하고자 한다.</p>

<h3>2.2 Jenkins를 선택한 이유 (GitHub Actions와의 비교)</h3>
<table border="1">
  <tr>
    <th>비교 항목</th>
    <th>현재 서비스 상황</th>
    <th>GitHub Actions</th>
    <th>Jenkins (선택 이유)</th>
  </tr>
  <tr>
    <td><strong>레포지토리 구성</strong></td>
    <td>백엔드, 프론트, AI 총 3개 레포 각각 빌드 방식 다름</td>
    <td>단일 레포에는 유리하나 여러 레포 통합 운영은 복잡</td>
    <td>여러 레포를 개별 혹은 통합 파이프라인으로 쉽게 구성 가능</td>
  </tr>
  <tr>
    <td><strong>파이프라인 제어</strong></td>
    <td>백엔드는 Gradle, 프론트는 NPM 등 빌드 구조 상이</td>
    <td>단순 빌드에 적합하나 커스텀에 제약</td>
    <td>멀티 스테이지, 병렬 처리, 스크립트 커스터마이징 자유로움</td>
  </tr>
  <tr>
    <td><strong>사용 목적 및 확장성</strong></td>
    <td>커밋마다 빌드/테스트/분석 필요 + 향후 CD 연계 고려</td>
    <td>간단한 테스트는 편리하지만 복잡한 통합 관리 어려움</td>
    <td>CI에서 CD까지 유연하게 확장 가능, 플러그인 기반 자동화 지원</td>
  </tr>
</table>

<h2>3. CI 도입 시 기대 효과</h2>
<table border="1">
  <tr>
    <th>항목</th>
    <th>기대 효과</th>
  </tr>
  <tr>
    <td>수작업 반복 제거</td>
    <td>빌드, 테스트, 정적 분석을 자동화하여 반복 작업 시간 절약</td>
  </tr>
  <tr>
    <td>피드백 반영 속도 증가</td>
    <td>테스트 실패 및 코드 품질 문제를 즉시 감지하여 빠르게 개선</td>
  </tr>
  <tr>
    <td>협업 효율성 강화</td>
    <td>병합 전 자동 검증을 통해 팀원 간 충돌 및 오류 최소화</td>
  </tr>
  <tr>
    <td>품질 관리 체계화</td>
    <td>테스트 커버리지, 코드 스타일, 정적 분석 기준을 자동 적용</td>
  </tr>
  <tr>
    <td>확장성 기반 마련</td>
    <td>추후 CD(지속적 배포) 확장 시 CI 기반을 그대로 활용 가능</td>
  </tr>
</table>

<h2>4. CI 파이프라인 단계 설명</h2>

<h3>4.1 브랜치 전략</h3>
<table border="1">
  <thead>
    <tr>
      <th>브랜치</th>
      <th>목적</th>
      <th>CI 실행 단계</th>
      <th>병합 대상</th>
      <th>병합 조건</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>feature/*</code></td>
      <td>기능 단위 개발</td>
      <td> CI 없음 (정적 분석 및 테스트 생략)</td>
      <td><code>dev</code></td>
      <td>기능 개발 완료 후 PR 생성, 코드 리뷰 승인 시 병합</td>
    </tr>
    <tr>
      <td><code>dev</code></td>
      <td>통합 개발 및 QA</td>
      <td> 전체 파이프라인 실행(빌드, 정적 분석, 테스트, 커버리지)</td>
      <td><code>main</code></td>
      <td>QA 완료 및 팀 승인 또는 일정 기반 배포 시점에 병합</td>
    </tr>
    <tr>
      <td><code>main</code></td>
      <td>릴리즈/운영 브랜치</td>
      <td> 전체 재검증 실행 + 태그 생성 가능</td>
      <td>(없음)</td>
      <td>병합 후 배포 수행, 안정화 완료 후 hotfix 병합 가능</td>
    </tr>
    <tr>
      <td><code>hotfix/*</code></td>
      <td>운영 중 긴급 수정</td>
      <td> 전체 파이프라인 실행</td>
      <td><code>main</code>, <code>dev</code></td>
      <td>빠른 수정 적용 후 main에 병합, dev와 코드 동기화 필요</td>
    </tr>
  </tbody>
</table>


<h3>4.2 파이프라인 구성 요약</h3>
<table border="1">
  <thead>
    <tr>
      <th>항목</th>
      <th>내용</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>대상 레포지토리</strong></td>
      <td>백엔드(Spring Boot), 프론트엔드(React), AI 서버(Python)</td>
    </tr>
    <tr>
      <td><strong>트리거 조건</strong></td>
      <td><code>feature/*</code>, <code>dev</code>, <code>main</code> 브랜치에 Push 또는 PR 생성 시</td>
    </tr>
    <tr>
      <td><strong>브랜치별 실행 단계</strong></td>
      <td>- <code>dev</code>, <code>main</code>, <code>hotfix/*</code>: Checkout → Build → 정적 분석 → 테스트 → 산출물 저장 → 알림</td>
    </tr>
    <tr>
      <td><strong>성공 기준</strong></td>
      <td>빌드/테스트 에러 0건, 정적 분석 오류 없음, 테스트 커버리지 기준 통과</td>
    </tr>
    <tr>
      <td><strong>실패 기준</strong></td>
      <td>빌드 실패, 테스트 실패, SonarQube/Coverage 기준 미달</td>
    </tr>
    <tr>
      <td><strong>산출물 위치</strong></td>
      <td>Jenkins Workspace (레포별 빌드 파일 보관, <code>dev</code>/<code>main</code> 브랜치만 저장)</td>
    </tr>
  </tbody>
</table>

<h3>4.3 CI 파이프라인 다이어그램 </h3>
<img width="1041" alt="Image" src="https://github.com/user-attachments/assets/3ba03007-0b13-420a-a876-32f37f38b739" />


<h3>4.4 파이프라인 단계별 역할</h3>
<table border="1">
  <tr>
    <th>단계</th>
    <th>설명</th>
    <th>사용 도구</th>
    <th>산출물 예시</th>
    <th>실행 대상 브랜치</th>
    <th>성공/실패 기준</th>
  </tr>
  <tr>
    <td><strong>1. 트리거 감지</strong></td>
    <td>브랜치 Push 또는 PR 이벤트 감지</td>
    <td>GitHub Webhook</td>
    <td>-</td>
    <td>모든 브랜치</td>
    <td>Git 이벤트 정상 수신</td>
  </tr>
  <tr>
    <td><strong>2. Checkout</strong></td>
    <td>레포지토리 코드 clone</td>
    <td>Git</td>
    <td>전체 코드베이스</td>
    <td>모든 브랜치</td>
    <td>Clone 성공 여부</td>
  </tr>
  <tr>
    <td><strong>3. Build</strong></td>
    <td>코드 컴파일 및 패키징 (Spring Boot: Gradle, React: npm build, AI: 선택적 빌드 스크립트)</td>
    <td>Gradle, npm</td>
    <td><code>.jar</code>, <code>/build</code> 폴더</td>
    <td><code>dev</code>, <code>main</code>, <code>hotfix/*</code></td>
    <td>Exit code 0</td>
  </tr>
  <tr>
    <td><strong>4. 정적 분석</strong></td>
    <td>코드 스타일 검사 및 품질 분석</td>
    <td>Checkstyle, SonarQube</td>
    <td>분석 리포트</td>
    <td><code>dev</code>, <code>main</code>, <code>hotfix/*</code></td>
    <td>에러/경고 0건 기준</td>
  </tr>
  <tr>
    <td><strong>5. 테스트</strong></td>
    <td>단위 테스트 및 커버리지 리포트 생성</td>
    <td>JUnit, Jest, pytest</td>
    <td>HTML 리포트, 커버리지 수치</td>
    <td><code>dev</code>, <code>main</code>, <code>hotfix/*</code></td>
    <td>테스트 통과, 커버리지 80% 이상</td>
  </tr>
  <tr>
    <td><strong>6. 산출물 저장</strong></td>
    <td>빌드 결과 및 리포트 저장</td>
    <td>Jenkins, S3</td>
    <td><code>.jar</code>, <code>index.html</code>, 리포트 폴더</td>
    <td><code>dev</code>, <code>main</code></td>
    <td>파일 업로드 성공 여부</td>
  </tr>
  <tr>
    <td><strong>7. 알림 전송</strong></td>
    <td>결과를 Email로 전송</td>
    <td>Email Plugin</td>
    <td>성공/실패 메시지</td>
    <td>모든 브랜치</td>
    <td>전송 완료 여부</td>
  </tr>
</table>

<h2>5. 커밋 메시지 양식 (Commit Convention)</h2>

<p>우리 팀은 일관된 커밋 메시지를 통해 협업 시 변경 사항을 명확하게 공유하고,</p>
<p>CI 파이프라인 자동화 및 향후 릴리즈 노트 생성에도 활용하기 위해 <strong>다음과 같은 형식을 적용</strong>한다.</p>

<h3>5.1 커밋 메시지 구조</h3>

<pre><code>&lt;타입&gt;: &lt;변경 요약&gt; (선택적으로 #이슈번호 포함)</code></pre>

<h3>5.2 타입 정의</h3>
<table border="1">
  <tr>
    <th>타입</th>
    <th>설명</th>
    <th>예시</th>
  </tr>
  <tr>
    <td><code>feat</code></td>
    <td>새로운 기능 추가</td>
    <td><code>feat: 사용자 로그인 기능 추가</code></td>
  </tr>
  <tr>
    <td><code>fix</code></td>
    <td>버그 수정</td>
    <td><code>fix: AI 질문 생성 중 null 예외 처리</code></td>
  </tr>
  <tr>
    <td><code>docs</code></td>
    <td>문서 변경</td>
    <td><code>docs: README에 실행 방법 추가</code></td>
  </tr>
  <tr>
    <td><code>style</code></td>
    <td>코드 포맷 변경 (기능 변경 없음)</td>
    <td><code>style: 들여쓰기 및 공백 정리</code></td>
  </tr>
  <tr>
    <td><code>refactor</code></td>
    <td>리팩토링 (동작 변화 없음)</td>
    <td><code>refactor: matchService 로직 분리</code></td>
  </tr>
  <tr>
    <td><code>test</code></td>
    <td>테스트 코드 추가/수정</td>
    <td><code>test: 프론트 질문 선택 테스트 추가</code></td>
  </tr>
  <tr>
    <td><code>chore</code></td>
    <td>빌드 설정, 패키지 관리 등</td>
    <td><code>chore: Jenkinsfile 초기 구성</code></td>
  </tr>
</table>

<hr>

<h2>6. 레포지토리별 테스트 도구 명세</h2>

<p>CI 파이프라인에서 자동화 테스트를 수행하기 위해, 각 레포지토리에 맞는 테스트 프레임워크 및 커버리지 도구를 다음과 같이 설정한다.</p>

<h3>6.1 테스트 도구 요약</h3>
<table border="1">
  <tr>
    <th>레포지토리</th>
    <th>주요 언어/프레임워크</th>
    <th>테스트 도구</th>
    <th>커버리지 도구</th>
    <th>테스트 기준</th>
  </tr>
  <tr>
    <td><strong>백엔드</strong></td>
    <td>Java + Spring Boot</td>
    <td>JUnit 5</td>
    <td>JaCoCo</td>
    <td>커버리지 80% 이상, 전 테스트 통과</td>
  </tr>
  <tr>
    <td><strong>프론트엔드</strong></td>
    <td>JavaScript + React</td>
    <td>Jest + React Testing Library</td>
    <td>Jest 내장 커버리지</td>
    <td>커버리지 70% 이상, 주요 UI 기능 테스트</td>
  </tr>
  <tr>
    <td><strong>AI 서버</strong></td>
    <td>Python (FastAPI or Flask)</td>
    <td>Pytest</td>
    <td>coverage.py</td>
    <td>커버리지 70% 이상, 주요 분석 로직 테스트 포함</td>
  </tr>
</table>

<hr>

<h3>6.2 테스트 실행 기준</h3>

<ul>
  <li>모든 Pull Request에는 최소한 테스트 및 정적 분석이 수행되어야 한다.</li>
  <li>main 브랜치 병합 전에는 전체 테스트 파이프라인을 통과해야 한다.</li>
  <li>테스트 실패 또는 커버리지 기준 미달 시 병합 불가 원칙 적용 예정.</li>
</ul>

<h2>7. 파이프라인 구성 요약</h2>

<table border="1">
  <tr>
    <th>단계</th>
    <th>설명</th>
    <th>사용 도구</th>
    <th>산출물 예시</th>
    <th>성공 기준</th>
  </tr>
  <tr>
    <td><strong>1. 트리거 감지</strong></td>
    <td>GitHub의 <code>feature/*</code>, <code>dev</code>, <code>main</code> 브랜치에 push 또는 PR 발생 시 파이프라인 시작</td>
    <td>GitHub Webhook</td>
    <td>-</td>
    <td>Git 이벤트 정상 수신</td>
  </tr>
  <tr>
    <td><strong>2. Checkout</strong></td>
    <td>코드 clone</td>
    <td>Git</td>
    <td>전체 코드베이스</td>
    <td>성공적으로 clone 수행</td>
  </tr>
  <tr>
    <td><strong>3. Build</strong></td>
    <td>백엔드 코드 빌드 (<code>./gradlew build</code>)</td>
    <td>Gradle</td>
    <td><code>.jar</code> 파일</td>
    <td>Exit code 0</td>
  </tr>
  <tr>
    <td><strong>4. 정적 분석</strong></td>
    <td>코드 스타일 및 품질 분석</td>
    <td>Checkstyle, SonarQube</td>
    <td>분석 리포트</td>
    <td>경고 없음, 오류 없음</td>
  </tr>
  <tr>
    <td><strong>5. 테스트</strong></td>
    <td>단위 테스트 및 커버리지 분석</td>
    <td>JUnit, Jacoco</td>
    <td>HTML 테스트 리포트</td>
    <td>테스트 통과, 커버리지 80% 이상</td>
  </tr>
  <tr>
    <td><strong>6. 산출물 저장</strong></td>
    <td><code>.jar</code>, 테스트 리포트 저장</td>
    <td>Jenkins 내부 Workspace</td>
    <td><code>/build/libs/*.jar</code>, 리포트</td>
    <td>파일 저장 완료</td>
  </tr>
  <tr>
    <td><strong>7. 알림</strong></td>
    <td>결과 Email 알림 발송</td>
    <td>Email Plugin</td>
    <td>성공/실패 메시지</td>
    <td>전송 성공</td>
  </tr>
</table>
<h2>8. Jenkinsfile 작성</h2>

<h3>8.1 백엔드 Jenkinsfile (Java + Gradle + Spring Boot)</h3>

<pre><code>pipeline {
    agent any

    environment {
        SONAR_HOST_URL = "http://localhost:9000"
        SONAR_TOKEN = credentials('sonarqube-token')
    }

    tools {
        gradle 'Gradle-8'
        jdk 'JDK17'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh './gradlew clean build'
            }
        }

        stage('Static Analysis') {
            steps {
                sh './gradlew checkstyleMain'
                withSonarQubeEnv('MySonarQube') {
                    sh "./gradlew sonarqube -Dsonar.host.url=${SONAR_HOST_URL} -Dsonar.login=${SONAR_TOKEN}"
                }
            }
        }

        stage('Test') {
            steps {
                sh './gradlew test jacocoTestReport'
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: '**/build/libs/*.jar', fingerprint: true
                publishHTML(target: [
                    reportDir: 'build/reports/tests/test',
                    reportFiles: 'index.html',
                    reportName: 'JUnit Test Report'
                ])
            }
        }
    }

    post {
        success {
            mail to: 'team@example.com',
                 subject: " 빌드 성공: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Jenkins에서 백엔드 빌드가 성공했습니다.\n\n- 프로젝트: ${env.JOB_NAME}\n- 빌드 번호: ${env.BUILD_NUMBER}\n- 결과: SUCCESS"
        }
        failure {
            mail to: 'team@example.com',
                 subject: " 빌드 실패: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Jenkins에서 백엔드 빌드가 실패했습니다.\n\n- 프로젝트: ${env.JOB_NAME}\n- 빌드 번호: ${env.BUILD_NUMBER}\n- 결과: FAILURE"
        }
    }
}
</code></pre>

<hr>

<h3>8.2 프론트엔드 Jenkinsfile (React + npm + Jest)</h3>

<pre><code>pipeline {
    agent any

    tools {
        nodejs 'Node-18'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Lint') {
            steps {
                sh 'npm run lint'
            }
        }

        stage('Test') {
            steps {
                sh 'npm run test -- --coverage'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Archive Build') {
            steps {
                archiveArtifacts artifacts: 'build/**/*', fingerprint: true
                publishHTML(target: [
                    reportDir: 'coverage',
                    reportFiles: 'lcov-report/index.html',
                    reportName: 'Jest Coverage Report'
                ])
            }
        }
    }

    post {
        success {
            slackSend(channel: '#ci-notify', message: "✅ 프론트 빌드 성공: ${env.JOB_NAME} #${env.BUILD_NUMBER}")
        }
        failure {
            slackSend(channel: '#ci-notify', message: "❌ 프론트 빌드 실패: ${env.JOB_NAME} #${env.BUILD_NUMBER}")
        }
    }
}
</code></pre>

<hr>

<h3>8.3 AI Jenkinsfile (Python + Pytest + coverage)</h3>

<pre><code>pipeline {
    agent any

    tools {
        python 'Python-3.9'
    }

    environment {
        VENV_PATH = 'venv'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Set up VirtualEnv') {
            steps {
                sh 'python3 -m venv venv'
                sh '. venv/bin/activate &amp;&amp; pip install --upgrade pip'
                sh '. venv/bin/activate &amp;&amp; pip install -r requirements.txt'
            }
        }

        stage('Lint') {
            steps {
                sh '. venv/bin/activate &amp;&amp; flake8 app/'
            }
        }

        stage('Test') {
            steps {
                sh '. venv/bin/activate &amp;&amp; pytest --cov=app --cov-report=html'
            }
        }

        stage('Archive Coverage Report') {
            steps {
                publishHTML(target: [
                    reportDir: 'htmlcov',
                    reportFiles: 'index.html',
                    reportName: 'Pytest Coverage Report'
                ])
            }
        }
    }

    post {
        success {
            mail to: 'team@example.com',
                 subject: " AI 빌드 성공: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Jenkins에서 AI 서버 빌드가 성공했습니다.\n\n- 프로젝트: ${env.JOB_NAME}\n- 빌드 번호: ${env.BUILD_NUMBER}\n- 결과: SUCCESS"
        }
        failure {
            mail to: 'team@example.com',
                 subject: " AI 빌드 실패: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Jenkins에서 AI 서버 빌드가 실패했습니다.\n\n- 프로젝트: ${env.JOB_NAME}\n- 빌드 번호: ${env.BUILD_NUMBER}\n- 결과: FAILURE"
        }
    }
}
</code></pre>

<h2>9. CI 도입의 한계 및 리스크</h2>


<table border="1">
  <tr>
    <th>항목</th>
    <th>내용</th>
  </tr>
  <tr>
    <td><strong>CD(지속적 배포) 미도입</strong></td>
    <td>현재는 빌드/테스트까지만 자동화되고, 배포는 여전히 수작업(EC2 접속 후 수동 배포). 배포 누락, 인적 오류, 배포 시간 증가 등의 위험 존재</td>
  </tr>
  <tr>
    <td><strong>다운타임 존재</strong></td>
    <td>배포 중 수동으로 서버를 재시작하거나 덮어쓰기 때문에, 사용자가 이용 중일 경우 일시적 중단 발생 가능성</td>
  </tr>
  <tr>
    <td><strong>롤백 전략 없음</strong></td>
    <td>실패한 배포에 대해 즉시 되돌릴 수 있는 체계(버전별 산출물 관리, 자동 롤백)가 없음</td>
  </tr>
  <tr>
    <td><strong>테스트 수준의 한계</strong></td>
    <td>단위 테스트까지만 수행되며, 통합 테스트/시스템 테스트, 실제 트래픽 기반 부하 테스트는 미비함</td>
  </tr>
  <tr>
    <td><strong>알림 수단 제한</strong></td>
    <td>Slack 미사용 상태에서 알림은 이메일에 의존하고 있어, 실시간 커뮤니케이션에는 한계 존재</td>
  </tr>
  <tr>
    <td><strong>개별 레포 관리 부담</strong></td>
    <td>Jenkinsfile이 레포별로 분리돼 있어 각각의 빌드 전략을 따로 관리해야 하며, 설정 변경 시 반복 작업 필요</td>
  </tr>
</table>

<h2>10. 향후 개선 방향</h2>

<table border="1">
  <tr>
    <th>항목</th>
    <th>개선 방향</th>
  </tr>
  <tr>
    <td><strong>CD 도입 (3단계)</strong></td>
    <td><code>main</code> 브랜치 머지 시 자동으로 EC2에 배포되도록 구성 → 예: Jenkins SSH + SCP 또는 GitHub Actions + CodeDeploy</td>
  </tr>
  <tr>
    <td><strong>무중단 배포 설계</strong></td>
    <td>Blue/Green 또는 Rolling 배포 전략 도입을 통해 배포 중단 없이 새 버전 교체 가능하도록 구성</td>
  </tr>
  <tr>
    <td><strong>롤백 전략 수립</strong></td>
    <td>이전 버전 산출물을 보관하고, 빌드 태그 기반으로 되돌릴 수 있는 구조 구성 → <code>build-2024-04-19.jar</code> 식 네이밍 관리</td>
  </tr>
  <tr>
    <td><strong>통합 테스트 자동화</strong></td>
    <td>CI 후 실제 백엔드-프론트-AI 간 통합 흐름을 테스트하는 스크립트 자동화 추가</td>
  </tr>
  <tr>
    <td><strong>부하 테스트 환경 구성</strong></td>
    <td>JMeter, Locust 등 도구를 통해 동시접속 100명 수준의 가상 요청 시나리오 실행 및 응답 시간 분석</td>
  </tr>
  <tr>
    <td><strong>Slack/Notion 알림 연동</strong></td>
    <td>Jenkins 결과를 Slack Webhook 또는 Notion API로 전송해 팀 전체와 실시간 공유</td>
  </tr>
  <tr>
    <td><strong>공통 Jenkinsfile 템플릿화</strong></td>
    <td>반복되는 Jenkins 설정은 공통 템플릿으로 구성해 파이프라인 생성 시 효율성 향상 (<code>load './shared.groovy'</code> 등으로 공통화 가능)</td>
  </tr>
</table>
