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
<!-- notionvc: a1af2c42-cda3-4367-a0c8-8c95222ee2be -->