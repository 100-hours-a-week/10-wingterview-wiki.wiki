<h2>1. 개요 (Overview)</h2>

<h3>1.1 단계 목표</h3>
<ul>
  <li>기존 All-in-One EC2 배포 구조를 Web, WAS, DB로 분리하여 3-Tier 아키텍처로 전환</li>
  <li>각 계층을 Docker 컨테이너로 구성하고 Jenkins 기반 자동화 배포 체계 구축</li>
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
<img width="1330" alt="Image" src="https://github.com/user-attachments/assets/b87412e5-3e14-407a-8899-65433b39a2d3" />

<h3>1.5. 3티어 각 계층 설명</h3>
<ol>
  <li>
    Public Subnet: ALB
    <ul>
      <li>외부에서 접근 가능한 유일한 진입점</li>
      <li>HTTPS 처리 및 인증서(ACM) 연동</li>
      <li>Path 기반 라우팅: /api/* 등으로 WAS 계층에 요청 분기</li>
    </ul>
  </li>
  <li>
    Private Subnet A: Web 계층
    <ul>
      <li>ALB로부터 요청을 수신</li>
      <li>React 등 FE 정적 파일 제공</li>
      <li>WAS 서버로 리버스 프록시 (/api -> WAS)</li>
      <li>포트 분리 또는 SPA 라우팅 처리 가능</li>
    </ul>
  </li>
  <li>
    Private Subnet B: WAS 계층
    <ul>
      <li>실제 API 로직 처리</li>
      <li>DB에 접근 가능</li>
      <li>외부 요청은 Web(Nginx) 또는 ALB에서만 수신</li>
    </ul>
  </li>
  <li>
    Private Subnet C: DB 계층
    <ul>
      <li>외부 접근 완전 차단</li>
      <li>WAS에서만 접근 가능</li>
      <li>RDS를 사용할 경우 자동 백업, 복구 및 모니터링 혜택</li>
    </ul>
  </li>
</ol>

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

<hr/>

