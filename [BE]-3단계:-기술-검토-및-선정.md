# 기술 검토 및 선정


<h1>1. Java 및 Spring Boot 버전 선택</h1>
<h2>1.1 Java 버전</h2>
<p>본 프로젝트는 장기 지원(LTS: Long-Term Support) 버전 중에서 Java 버전을 선택합니다.</p>
<p>LTS 버전을 사용하는 이유는 다음과 같습니다:</p>
<ul>
<li><strong>보안 업데이트 및 버그 수정</strong>이 오랜 기간 제공되어 안정적인 운영이 가능함</li>
<li><strong>라이브러리 및 프레임워크</strong>와의 <strong>생태계 호환성</strong>이 보장되어 개발 및 유지보수가 용이함</li>
<li><strong>기업 표준</strong>으로 널리 채택되며 장기 프로젝트에 적합함</li>
</ul>
<h3>Java 17 vs Java 21 비교</h3>

항목 | Java 17 | Java 21
-- | -- | --
지원 상태 | LTS (2021년 출시, 2029년까지 지원) | 최신 LTS (2023년 출시, 2031년까지 지원)
주요 특징 | 높은 안정성과 성숙도 | 최신 기능 대거 추가 (특히 Virtual Threads)
Virtual Thread 지원 | ❌ (Project Loom 미포함) | ✅ (정식 지원)
Pattern Matching | 일부 지원 (Switch 제한적) | 완성형 지원 (Switch, Record Pattern Matching 등)
Record 기능 | 초기 지원 | 개선 (Deconstruction Pattern 지원)
Garbage Collection (GC) | G1GC, ZGC 지원 | G1GC 개선, ZGC 최적화
API 변화 | 거의 없음 (안정성 지향) | 일부 API 확장 및 실험적 기능 도입
서버 측 관점 | 전통적인 MVC(Spring Boot 2.x)에 적합 | 최신 MVC(Spring Boot 3.x) + Virtual Thread 최적화 가능

<h2>1.2 Virtual Thread를 사용해야 하는 이유</h2>
<p>본 프로젝트는 <strong>매칭 대기열 관리</strong>, <strong>면접 채팅</strong>, <strong>퀴즈 결과 저장</strong> 등</p>
<p><strong>I/O 중심 작업이 주를 이루는 구조</strong>를 가지고 있습니다.</p>
<p>전통적인 Platform Thread 기반 서버에서는 다음과 같은 한계가 존재합니다:</p>
<ul>
<li>요청 수 증가 시 OS 스레드 수가 증가하여 <strong>메모리 및 컨텍스트 스위칭 비용</strong> 증가</li>
<li>Blocking I/O(DB 호출, MQ 접근 등) 중 스레드 낭비 발생</li>
<li><strong>Throughput(처리량) 한계</strong>로 인해 고성능 서버를 구성하려면 복잡한 비동기 프로그래밍(WebFlux 등) 필요</li>
</ul>
<p>이에 비해 <strong>Virtual Thread</strong>는 다음과 같은 강점을 가집니다:</p>

항목 | Platform Thread | Virtual Thread
-- | -- | --
생성 비용 | 높음 (OS 스레드) | 매우 낮음 (JVM 관리)
블로킹 처리 | 스레드 전체 대기 | 블로킹 시 Unmount, Carrier Thread 반환
처리량 | 스레드 수 제한 | 수십만 동시 요청 경량 처리 가능
코드 복잡도 | 복잡한 비동기 패턴 필요 | 기존 MVC 스타일 그대로 유지 가능


<hr>
<h2>1.3 Virtual Thread 사용 시 주의사항 및 대응 전략</h2>

위험 요소 | 예상 문제 | 대응 전략
-- | -- | --
DB 커넥션 풀 병목 | Connection Pool 고갈 | 커넥션 풀 크기 조정, Semaphore로 동시성 제한
ThreadLocal 과다 사용 | 메모리 누수 위험 | 최소 사용, 종료 시 수동 clear
Synchronized 블로킹 | Carrier Thread Pinning 발생 | ReentrantLock 사용, Lock-Free 자료구조 고려
모니터링 복잡성 | Thread Dump 가독성 저하 | Virtual Thread 친화적 툴 사용(JFR 등), 필터링 스크립트 사용
메모리 관리 | Stack 메모리 최적화 필요 | Heap 사용량 모니터링, 누수 감지 도구 활용


<p>다만, 본 프로젝트는 서버 자원 효율성과 시스템 안정성을 모두 고려하여,</p>
<p><strong>I/O 대기가 발생하는 작업(DB 접근, 매칭 완료 통지 등)에 한해 Virtual Thread를 적용하고,</strong></p>
<p><strong>그 외 CPU 연산 중심 작업 및 시스템 Critical Section은 Platform Thread를 유지하는 하이브리드 스레드 전략을 채택합니다.</strong></p>
<p>이를 통해 Virtual Thread의 경량성과 Platform Thread의 안정성을 모두 확보하고, 서비스 품질을 극대화합니다.</p>
<hr>

<h2>1.4 Spring Boot 버전</h2>
<p>Java 21과의 호환성과 최신 기능 활용을 고려하여 <strong>Spring Boot 3.4.4</strong> 버전을 선택합니다.</p>
<h3>Spring Boot 2.x vs 3.x 비교</h3>

항목 | Spring Boot 3 | Spring Boot 2
-- | -- | --
출시일 | 2023년 11월 | 2018년 3월
OSS 지원 기간 | 2025년 12월 (3.4.x 기준) | 종료 (2023년 6월)
지원 Java 버전 | Java 17 이상 | Java 8 ~ 11
기반 Spring 프레임워크 | Spring 6 | Spring 5
EE 스펙 변경 | jakarta.* 적용 | javax.* 유지
보안 프레임워크 | Spring Security 6 (OAuth2.1) | Spring Security 5 (OAuth2.0)
Native Image 지원 | GraalVM 지원 | 지원되지 않음
Virtual Thread 최적화 | 지원 (Tomcat/Undertow 대응) | 미지원


<hr>

<h2> 1.5 GC(Garbage Collection) 전략 </h2>

본 프로젝트의 서버 구조는 다음과 같은 특성을 가집니다:

- Spring Boot 기반의 매칭/채팅/퀴즈 처리 서버
- Virtual Thread 대량 운용
- CPU 집약보다는 I/O 중심
- 장시간 지속 운영형 서비스

이에 따라 적합한 GC를 선정합니다.

---

<h2>1.6 GC 종류 및 비교</h2>

GC 종류 | 특징 | 장점 | 단점 | 추천 상황
-- | -- | -- | -- | --
Serial GC | 단일 스레드 GC | 메모리 적을 때 빠름 | STW 길어짐 | 소규모 배치 작업
Parallel GC | 멀티 스레드 GC | Throughput 높음 | STW 길어질 수 있음 | 대규모 계산 서버
G1GC | 영역별 관리, 예측 가능 | 짧은 STW, 안정적 | 튜닝 복잡 | 대규모 웹 서버 (SpringBoot 기본)
ZGC | 저지연 GC | Pause 1~2ms 수준 | CPU 소모, 메모리 사용량 많음 | 초대규모 트래픽 서비스
Shenandoah GC | 저지연 GC (Red Hat) | 낮은 Pause | HotSpot 전체 안정성은 ZGC 대비 낮음 | Red Hat 계열 서버


<hr>
<h2>1.7 우리 프로젝트에 적합한 GC 전략</h2>

전략 | 이유
-- | --
초기 G1GC 사용 | Spring Boot 기본 설정, 짧은 STW, 안정적
ZGC 고려 | 트래픽 폭증 시 극저지연 필요할 경우 고려
Parallel/Serial/ShenandoahGC | 부적합 (Throughput 최적화 또는 레거시 환경에 적합)


 본 프로젝트는 초기에는 G1GC를 기본으로 사용하여 안정성과 성능을 모두 확보합니다.
 
 
 추후 서비스 확장 및 트래픽 증가로 인해 GC Pause time이 성능에 영향을 주는 경우,
 
 **ZGC로 전환**을 고려합니다.
 

---

<h1>전체 최종 요약</h1>

항목 | 선택 | 이유
-- | -- | --
Java 버전 | Java 21 | Virtual Thread 지원, 최신 LTS
Spring Boot 버전 | 3.4.4 | Java 21 호환, 최신 기능, 안정성
Virtual Thread 사용 | 사용 | 서버 자원 효율 + MVC 스타일 유지
GC 전략 | 초기 G1GC, 이후 필요시 ZGC 고려 | 짧은 Pause time + 향후 확장성 대비


<h1>2. 메시지 브로커 및 실시간 통신 방식 선정</h1>
<h2>2.1 메시지 브로커 도입 필요성</h2>
<p>본 프로젝트는 <strong>매칭 대기열 관리</strong>, <strong>매칭 결과 통지</strong>, <strong>면접 채팅</strong> 등 여러 기능을 제공하며,</p>
<p>이러한 구조에서는 단순 요청-응답 기반 통신만으로 다음과 같은 한계가 발생할 수 있습니다:</p>
<ul>
<li>서버에 대한 반복적인 polling 요청으로 인한 부하 증가</li>
<li>매칭 완료 시점에 대한 사용자 반응 지연</li>
<li>확장성 있는 비동기 처리 아키텍처 부재</li>
</ul>
<p>이에 따라 <strong>메시지 브로커</strong>를 도입하여 다음과 같은 목표를 달성하고자 합니다.</p>
<h3>메시지 브로커 도입 기대 효과</h3>
<ol>
<li><strong>실시간성 확보</strong>
<ul>
<li>매칭 완료 이벤트를 즉시 전달하여 사용자 경험(UX) 향상.</li>
<li>서버 polling 부하 감소 및 응답 지연 최소화.</li>
</ul>
</li>
<li><strong>비동기 처리 구조 강화</strong>
<ul>
<li>매칭, 면접 생성, 질문 생성 등 I/O 작업을 비동기 분리하여 서버 처리 효율 향상.</li>
</ul>
</li>
<li><strong>시스템 유연성 및 확장성 확보</strong>
<ul>
<li>이벤트 기반(Event-driven Architecture) 흐름을 구축하여 서비스 기능 추가 및 확장에 용이.</li>
</ul>
</li>
<li><strong>트래픽 분산 및 장애 대응성 향상</strong>
<ul>
<li>순간적인 트래픽 폭주 시에도 브로커를 통한 메시지 버퍼링으로 시스템 안정성 확보.</li>
<li>서버 장애 발생 시에도 메시지 유실 없이 복구 가능.</li>
</ul>
</li>
</ol>
<hr>
<h2>2.2 메시지 브로커 선택: RabbitMQ vs Kafka</h2>
<h3>RabbitMQ</h3>

항목 | 내용
-- | --
기본 개념 | 전통적인 메시지 큐 시스템 (AMQP 프로토콜 기반)
주요 특성 | 실시간성 강점, 메시지 유실 방지(ACK)
지연 시간(Latency) | 매우 낮음 (ms 단위)
설치/운영 난이도 | 상대적으로 단순
적합한 용도 | 매칭 완료 알림, 주문 처리 등 빠른 전달이 중요한 경우

<h3>Kafka</h3>

항목 | 내용
-- | --
기본 개념 | 대규모 스트리밍 데이터 플랫폼
주요 특성 | 초고처리량(Throughput), 데이터 내구성(Durability)
지연 시간(Latency) | 낮지만 RabbitMQ보다 약간 큼
설치/운영 난이도 | 높은 편 (분산 클러스터 + Zookeeper 운영 필요)
적합한 용도 | 대규모 로그 수집, 대용량 이벤트 스트리밍 분석 등


<h3>메시지 브로커 선택 결론</h3>

항목 | 선택 | 사유
-- | -- | --
실시간 매칭 완료 통지 | RabbitMQ | 빠른 실시간 알림 및 이벤트 전달에 최적화
운영 복잡도 최소화 | RabbitMQ | Kafka 대비 인프라 구성 간단
초대규모 스트리밍 여부 | RabbitMQ | 초대규모 트래픽 요구사항 없음


<p>따라서 본 프로젝트에서는 <strong>RabbitMQ</strong>를 메시지 브로커로 채택합니다.</p>
<hr>

<h2>2.3 실시간 통신 방식 선택: WebSocket vs Server-Sent Events (SSE)</h2>
<h3>WebSocket</h3>

항목 | 내용
-- | --
통신 방식 | 양방향 (Full Duplex)
특징 | 클라이언트와 서버가 상호 실시간 통신 가능
적합한 용도 | 채팅, 게임 서버 등 양방향 데이터 교환이 필요한 경우
단점 | HTTP 기반 인프라 설정 복잡, 클라이언트 관리 부담 존재


<hr>
<h3>Server-Sent Events (SSE)</h3>

항목 | 내용
-- | --
통신 방식 | 단방향 (Server → Client Push)
특징 | 서버에서 클라이언트로 지속적으로 실시간 데이터 전송
적합한 용도 | 실시간 알림, 상태 업데이트, 로그 스트리밍 등
장점 | HTTP 기반이므로 인프라 복잡도 낮고 연결 안정성 우수


<hr>
### 실시간 통신 방식 선택 근거

본 프로젝트에서는 다음과 같은 특성을 고려하였습니다:

- **매칭 완료 알림**을 실시간으로 전달하는 것이 핵심이며,
- **채팅 기능**은 제한적인 부가기능으로, 12시 이후 자동 종료되고 지속적인 대화가 필요하지 않음,
- 클라이언트→서버 실시간 통신은 필수사항이 아님.

따라서 WebSocket과 같은 무거운 양방향 통신 구조 대신,

**SSE 기반의 단방향 Push 통신**을 도입하는 것이 더욱 합리적입니다.

---

결론적으로, 본 프로젝트에서는 **Server-Sent Events (SSE)** 를 이용하여 실시간 매칭 완료 알림을 제공합니다.

---

<h2>2.4 최종 선택 요약</h2>

항목 | 선택 | 이유
-- | -- | --
메시지 브로커 | RabbitMQ | 실시간 이벤트 처리 최적화, 인프라 복잡도 최소화
실시간 통신 방식 | Server-Sent Events (SSE) | 매칭 완료 알림 중심, 서버→클라이언트 단방향 통신 적합


<p>본 프로젝트는 실시간 매칭 완료 알림 및 효율적인 비동기 처리를 위해</p>
<p><strong>RabbitMQ</strong></p>
<p>를 메시지 브로커로 도입하고,</p>
<p>서버 부하를 최소화하면서도 사용자에게 빠른 알림을 제공하기 위해</p>
<p><strong>Server-Sent Events(SSE)</strong></p>
<p>방식을 채택합니다.</p>
<h1>3. Database 및 Persistence 계층</h1>
<h3>MySQL</h3>
<ul>
<li><strong>우리 프로젝트에 필요한 이유</strong>
<ul>
<li>매칭, 채팅, 퀴즈 등 관계형 구조가 명확한 데이터(회원-면접-퀴즈-채팅) 관리에 적합</li>
<li>동시접속 트래픽이 일정 수준 예상되나 초대규모는 아니기 때문에, MySQL로 충분히 안정적인 트랜잭션 처리가 가능</li>
<li>AWS RDS 등을 통한 클라우드 운영이 용이해 운영/백업/모니터링 부담을 줄일 수 있음</li>
</ul>
</li>
<li><strong>비교</strong>
<ul>
<li>PostgreSQL은 기능은 더 풍부하지만, 우리 프로젝트는 기본 CRUD/조회 중심이므로 MySQL이 더 심플하고 관리가 용이</li>
<li>상용 DB 대비 비용 부담이 적어 학습 및 운영 비용 절감</li>
</ul>
</li>
</ul>
<hr>
<h3>Redis</h3>
<ul>
<li><strong>우리 프로젝트에 필요한 이유</strong>
<ul>
<li>매칭 대기열 관리는 대량의 사용자 상태를 초고속으로 조회하고 갱신해야 하므로 In-Memory DB가 필수</li>
<li>로그인 세션, 매칭 상태, 면접 중 실시간 상태를 Redis를 통해 빠르게 관리하여 실시간성 확보</li>
<li>매칭 큐에 Timeout 설정(Expire)을 통해 자동 삭제 로직을 자연스럽게 처리 가능</li>
</ul>
</li>
<li><strong>비교</strong>
<ul>
<li>Memcached보다 다양한 데이터 구조(Hash, List 등) 지원이 필수적이므로 Redis가 적합</li>
<li>RDB/파일 기반이 아닌 인메모리 기반이라 즉시성이 필요한 매칭 대기열에 최적</li>
</ul>
</li>
</ul>
<hr>
<h3>JPA (Java Persistence API)</h3>
<ul>
<li><strong>우리 프로젝트에 필요한 이유</strong>
<ul>
<li>매칭 기록, 퀴즈 통계 등 DB 모델이 명확한 관계형 구조를 가지므로 객체-관계 매핑(O/R Mapping)이 매우 효과적</li>
<li>Spring Data JPA를 통해 CRUD, 페이징, 정렬 기능을 빠르게 구현할 수 있어 생산성이 향상됨</li>
</ul>
</li>
<li><strong>비교</strong>
<ul>
<li>복잡한 동적 쿼리 작성이 필요한 경우가 많지 않으므로 MyBatis 대신 JPA 사용이 더 효율적</li>
<li>직접 JDBC 접근보다 오류 가능성이 적고 유지보수 비용이 절감</li>
</ul>
</li>
</ul>
<hr>
<h1>4. 인증 및 인가</h1>
<h3>JJWT (Java JWT)</h3>
<ul>
<li><strong>우리 프로젝트에 필요한 이유</strong>
<ul>
<li>OAuth 2.0 로그인 완료 후, <strong>프론트엔드와의 통신</strong>을 위해 토큰 기반 인증 방식을 채택</li>
<li>JWT를 이용하여 Access Token, Refresh Token을 관리하고 세션리스(Stateless) 서버 구성을 할 수 있음</li>
</ul>
</li>
<li><strong>비교</strong>
<ul>
<li>Jose4j, Nimbus-JWT 등보다 가볍고 단순하여 학습/적용 속도가 빠름</li>
<li>소셜 로그인 이후 자체 인증 체계를 확립할 수 있음</li>
</ul>
</li>
</ul>
<hr>
<h3>OAuth 2.0</h3>
<ul>
<li><strong>우리 프로젝트에 필요한 이유</strong>
<ul>
<li>카카오 OAuth 로그인 기반 회원 가입을 구현하는 것이 프로젝트 요구사항</li>
<li>Authorization Code Flow 방식을 사용해 보안성과 개인정보 보호를 강화할 수 있음</li>
</ul>
</li>
<li><strong>비교</strong>
<ul>
<li>OAuth 1.0은 너무 구식이고, 직접 로그인(ID/PW) 시스템을 만들 필요 없이 소셜 인증 통합 가능</li>
</ul>
</li>
</ul>
<hr>
<h3>Spring Security</h3>
<ul>
<li><strong>우리 프로젝트에 필요한 이유</strong>
<ul>
<li>OAuth2, JWT 기반 인증 및 인가를 통합적으로 관리할 수 있으며, 향후 추가되는 보안 요구사항 대응에 유리</li>
<li>세션 관리, 인가(Role 기반 접근제어) 등 인증 이후의 세부 기능 구현을 표준화할 수 있음</li>
</ul>
</li>
<li><strong>비교</strong>
<ul>
<li>Apache Shiro에 비해 Spring Boot와의 통합성이 월등히 뛰어나며, 설정이 간편</li>
</ul>
</li>
</ul>
<hr>
<h1>5. 테스트 및 품질 관리</h1>
<h3>JUnit 5</h3>
<ul>
<li><strong>우리 프로젝트에 필요한 이유</strong>
<ul>
<li>Spring Boot 3.4.4 기본 테스트 프레임워크로, 서버 기능별 단위 테스트를 표준화할 수 있음</li>
<li>매칭 알고리즘, 퀴즈 로직, 인증 플로우 등 핵심 로직의 테스트 코드 작성에 필수</li>
</ul>
</li>
<li><strong>비교</strong>
<ul>
<li>JUnit 4 대비 모듈화/확장성이 좋아 비즈니스 로직 테스트 분리가 쉬움</li>
</ul>
</li>
</ul>
<hr>
<h3>Mockito</h3>
<ul>
<li><strong>우리 프로젝트에 필요한 이유</strong>
<ul>
<li>서비스 레이어 단위 테스트 시 DB, MQ, 외부 API 의존성을 제거하고 순수 로직만 검증할 수 있음</li>
<li>매칭 서비스, 채팅 서비스 등 외부 연동이 많은 서비스 레이어를 빠르게 검증 가능</li>
</ul>
</li>
<li><strong>비교</strong>
<ul>
<li>EasyMock에 비해 사용법이 간결하고, 다양한 Stubbing 기능 제공</li>
</ul>
</li>
</ul>
<hr>
<h3>Testcontainers</h3>
<ul>
<li><strong>우리 프로젝트에 필요한 이유</strong>
<ul>
<li>실제 MySQL, Redis 환경을 Docker 컨테이너로 띄워 통합 테스트를 수행할 수 있어, 운영 환경과 테스트 환경 간 차이를 최소화</li>
<li>DB 구조 변경(DDL)이나 매칭 큐 테스트를 운영 DB를 건드리지 않고 검증 가능</li>
</ul>
</li>
<li><strong>비교</strong>
<ul>
<li>H2 같은 In-memory DB 테스트 대비 신뢰성 있는 테스트 가능</li>
</ul>
</li>
</ul>
<hr>
<h1>6. 기타 개발 편의성 라이브러리</h1>
<h3>QueryDSL</h3>
<ul>
<li>
<p><strong>사용 이유</strong></p>
<ul>
<li>매칭 조건(희망 직무, 기술 스택, 자리 위치 등)에 따라 유동적으로 쿼리 조건이 변하는 로직이 다수 존재</li>
<li>단순한 JPA 메소드 이름 기반 쿼리만으로는 매칭 로직을 세밀하게 제어하기 어려움</li>
<li>QueryDSL을 이용하면 **타입 안전성(Type Safety)**을 유지하면서 복잡한 동적 조건 쿼리를 편리하게 작성할 수 있음</li>
</ul>
</li>
<li>
<p><strong>비교</strong></p>
<ul>
<li>JPQL 직접 작성 대비 런타임 오류 방지 (컴파일 타임 검증 가능)</li>
<li>MyBatis보다 설정이 단순하고, ORM 환경(Spring Data JPA)과 자연스럽게 연동됨</li>
</ul>
</li>
<li>
<p><strong>적용 예시</strong></p>
<pre><code class="language-java">java
복사편집
QUser user = QUser.user;
queryFactory.selectFrom(user)
            .where(user.curriculum.eq(&quot;풀스택&quot;)
                   .and(user.jobInterest.contains(&quot;프론트엔드&quot;)))
            .fetch();

</code></pre>
</li>
</ul>
<h3>Lombok</h3>
<ul>
<li><strong>사용 이유</strong>
<ul>
<li>Entity, DTO, Request/Response 모델링 시 필수적인 Getter, Builder 등을 자동 생성하여 코드량 절감</li>
<li>빠른 개발, 빠른 모델링이 요구되는 프로젝트 특성에 부합</li>
</ul>
</li>
<li><strong>비교</strong>
<ul>
<li>직접 코드 작성 대비 개발 생산성 극대화</li>
</ul>
</li>
</ul>
<hr>
<h3>RestClient (Spring WebClient 대체)</h3>
<ul>
<li><strong>사용 이유</strong>
<ul>
<li>AI 서버에 퀴즈 생성 요청 등 외부 시스템 연동 시 가벼운 HTTP 호출이 필요할 수 있음</li>
<li>RestTemplate 대체로 적합하며, WebClient 대비 간단한 API 호출에 최적</li>
</ul>
</li>
<li><strong>비교</strong>
<ul>
<li>WebClient는 Reactive 기반이라 복잡한 반면, RestClient는 단순 동기/비동기 요청에 유리</li>
</ul>
</li>
</ul>
<hr>
<h3>AWS S3 Presigned URL</h3>
<ul>
<li>
<p><strong>사용 이유</strong></p>
<ul>
<li>
<p>사용자 프로필 이미지 업로드, 음성 녹음파일 업로드 기능이 있는데, 서버가 직접 파일을 받으면 트래픽과 부하가 급격히 증가할 수 있음</p>
</li>
<li>
<p>Presigned URL을 사용하면 서버는 <strong>파일을 직접 전달하지 않고</strong>,</p>
<p>사용자가 <strong>S3 버킷에 직접 파일을 업로드</strong>하게 만들어 서버 부하를 최소화할 수 있음</p>
</li>
<li>
<p>업로드 URL에 유효기간(예: 5분)을 설정하여 보안성도 확보 가능</p>
</li>
</ul>
</li>
<li>
<p><strong>비교</strong></p>
<ul>
<li>서버가 직접 Multipart Upload를 받는 구조에 비해 트래픽 비용과 서버 부하가 대폭 감소</li>
<li>S3 내 권한 통제를 따로 구축할 필요 없이, Presigned URL 하나로 인증·승인을 처리 가능</li>
</ul>
</li>
<li>
<p><strong>적용 흐름 예시</strong></p>
<pre><code>markdown
복사편집
1. FE가 &quot;업로드용 URL 발급&quot; 요청 → BE가 Presigned URL 생성 반환
2. FE가 S3 Presigned URL로 직접 파일 업로드
3. 업로드 완료 후 BE에 파일 경로 전달 및 등록 처리

</code></pre>
</li>
</ul>
<hr>
<h3>Hibernate Validator</h3>
<ul>
<li>
<p><strong>사용 이유</strong></p>
<ul>
<li>회원가입, 프로필 수정, 퀴즈 제출 등 사용자 입력 데이터가 많음</li>
<li>이름, 닉네임, 희망 직무, 기술 스택 등 필수값 검증이 일관되게 적용되어야 함</li>
<li>Controller, DTO 레벨에서 <code>@NotNull</code>, <code>@Size</code>, <code>@Pattern</code> 등을 이용하여 서버에서 조기에 입력 오류를 검증할 수 있음</li>
</ul>
</li>
<li>
<p><strong>비교</strong></p>
<ul>
<li>별도의 수동 Validation 코드를 작성하는 것보다 유지보수가 훨씬 쉬우며, 일관성 높은 입력 검증 로직을 구축할 수 있음</li>
</ul>
</li>
<li>
<p><strong>적용 예시</strong></p>
<pre><code class="language-java">
@NotBlank
private String nickname;

@Size(max = 3)
private List&lt;String&gt; techStack;

</code></pre>
</li>
</ul>
<hr>
<h3>MapStruct</h3>
<ul>
<li>
<p><strong>사용 이유</strong></p>
<ul>
<li>
<p>회원가입 요청(Request DTO) → User Entity 변환,</p>
<p>매칭 결과 → Response DTO 변환 등 다양한 매핑 작업이 존재</p>
</li>
<li>
<p>수작업 매핑을 최소화하여 오류 가능성을 줄이고, 유지보수를 쉽게 만들 수 있음</p>
</li>
<li>
<p>컴파일 타임에 안전한 매핑 코드를 생성하므로 런타임 오류를 예방할 수 있음</p>
</li>
</ul>
</li>
<li>
<p><strong>비교</strong></p>
<ul>
<li>ModelMapper 대비 성능이 뛰어나고, 런타임 Reflection이 없어 가벼움</li>
</ul>
</li>
<li>
<p><strong>적용 예시</strong></p>
<pre><code class="language-java">
@Mapper
public interface UserMapper {
    User toEntity(UserRequestDto dto);
    UserResponseDto toDto(User user);
}

</code></pre>
</li>
</ul>
<hr>
<h3>SpringDoc OpenAPI 3</h3>
<ul>
<li><strong>사용 이유</strong>
<ul>
<li>OAuth 로그인, 회원가입, 매칭, 채팅, 퀴즈 제출 등 다양한 API 엔드포인트가 존재</li>
<li>개발자 간 API 규격 공유, 백엔드-프론트엔드 협업을 위해 API 문서 자동 생성이 필수</li>
<li>기존 Swagger 2.0 기반보다 OpenAPI 3.x 지원이 향상되어, Spring Boot 3.x와 호환성이 뛰어남</li>
</ul>
</li>
<li><strong>비교</strong>
<ul>
<li>Swagger Core 직접 설정 대비 훨씬 빠르고, UI 문서화까지 자동화 가능</li>
</ul>
</li>
<li><strong>적용 예시</strong>
<ul>
<li><code>/swagger-ui.html</code> 접속 시 API 문서 자동 생성 화면 제공</li>
</ul>
</li>
</ul>
<hr>
<h3>Spring Boot Actuator</h3>
<ul>
<li>
<p><strong>사용 이유</strong></p>
<ul>
<li>서버 헬스 체크(Health Endpoint)를 통한 매칭/채팅 서버의 가용성 모니터링 가능</li>
<li>서버 CPU 사용률, 메모리 사용량, DB Connection Pool 상태 등 모니터링 가능</li>
<li>운영 중 장애 조기 감지 및 알림 시스템 연계 가능 (ex: AWS CloudWatch, Grafana 연동)</li>
</ul>
</li>
<li>
<p><strong>비교</strong></p>
<ul>
<li>별도 모니터링 시스템 구축 없이 간편하게 주요 지표(Health, Metrics, Info 등)를 확인할 수 있음</li>
</ul>
</li>
<li>
<p><strong>적용 예시</strong></p>
<pre><code class="language-bash">GET /actuator/health
GET /actuator/metrics

</code></pre>
</li>
</ul>
<h1>의존성 리스트</h1>
<pre><code class="language-docker">// Spring Boot Starters for core functionalities
implementation 'org.springframework.boot:spring-boot-starter-web'               // Spring MVC + Tomcat (SSE 포함)
implementation 'org.springframework.boot:spring-boot-starter-websocket'         // WebSocket + STOMP 지원 (채팅 실시간 통신)
implementation 'org.springframework.boot:spring-boot-starter-security'          // Spring Security (기본 보안)
implementation 'org.springframework.boot:spring-boot-starter-oauth2-client'     // OAuth2 클라이언트 (소셜 로그인 등)
implementation 'org.springframework.boot:spring-boot-starter-oauth2-resource-server' // (필요 시) OAuth2 리소스 서버(JWT 인증)
implementation 'org.springframework.boot:spring-boot-starter-data-jpa'          // JPA + Hibernate (RDS 연동)
implementation 'org.springframework.boot:spring-boot-starter-amqp'             // Spring AMQP (RabbitMQ 연동)

// Database driver (RDS용 - 예: MySQL 사용 시)
implementation 'mysql:mysql-connector-java:8.3.0'    // MySQL Connector/J (최신 버전 예시)
// QueryDSL
implementation 'com.querydsl:querydsl-jpa:5.0.0:jakarta'
annotationProcessor 'com.querydsl:querydsl-apt:5.0.0:jakarta'
annotationProcessor 'jakarta.annotation:jakarta.annotation-api'     // (추가 필요 시)
annotationProcessor 'jakarta.persistence:jakarta.persistence-api'    // (추가 필요 시)

// Caching and in-memory data
implementation 'org.springframework.boot:spring-boot-starter-data-redis'        // Redis 연동 (캐시/세션/실시간 처리)

// AWS SDK for S3 (and other AWS services if needed)
implementation 'software.amazon.awssdk:s3:2.31.16'   // AWS SDK v2 for Amazon S3 (최신 버전)

// Resilience4j for fault tolerance
implementation 'io.github.resilience4j:resilience4j-spring-boot3:2.3.0'         // Resilience4j (레이트리미터, 서킷브레이커 등)

// Database migration tool
implementation 'org.flywaydb:flyway-core:10.20.0'    // Flyway (DB 마이그레이션 관리)

// Monitoring and observability
implementation 'org.springframework.boot:spring-boot-starter-actuator'          // Spring Boot Actuator (모니터링/메트릭)
implementation 'io.micrometer:micrometer-registry-prometheus'                  // (선택) Prometheus 연동용 Micrometer Registry

// API documentation
implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.7.0'        // SpringDoc OpenAPI + Swagger UI (API 문서)

// 개발 편의성
implementation 'org.projectlombok:lombok:1.18.30'
annotationProcessor 'org.projectlombok:lombok:1.18.30'

// 통합 테스트
testImplementation 'org.testcontainers:junit-jupiter:1.19.3'
testImplementation 'org.testcontainers:mysql:1.19.3'

// 서버 입력 검증
implementation 'org.springframework.boot:spring-boot-starter-validation'

// 개발환경 리로드 (선택)
developmentOnly 'org.springframework.boot:spring-boot-devtools'
</code></pre>
<!-- notionvc: 70b00f54-83f8-4edd-a3e8-3bd8133a7d54 -->