<h1>1. User Domain</h1>
<h1><strong>배경 (Background)</strong></h1>
<ul>
<li><strong>프로젝트 목표 (Objective):</strong> 사용자의 인증/가입 과정을 간소화하고, 개인정보 조회 및 수정을 편리하게 제공하여 사용자 경험(UX)을 향상시킨다.
<ul>
<li><strong>핵심 결과 (Key Result) 1:</strong> 소셜 로그인(카카오 등) 기반 회원가입 완료율 10% 증가</li>
<li><strong>핵심 결과 (Key Result) 2:</strong> 신규 가입자 중 50% 이상이 가입 후 24시간 이내 프로필 정보 수정 완료</li>
<li><strong>핵심 결과 (Key Result) 3:</strong> 회원 정보 조회/수정 API의 평균 응답 시간 150ms 이내 달성</li>
</ul>
</li>
<li><strong>문제 정의 (Problem):</strong>
<ul>
<li>기존 수기 회원가입(아이디/비밀번호 입력) 방식은 이탈률이 높고, 모바일 환경에서 불편함이 있음.</li>
<li>프로필 정보 수정 기능이 부재하거나 불편하여 사용자 정보 최신화가 잘 이루어지지 않음.</li>
<li>인증, 회원정보 관리 API가 표준화되어 있지 않아 유지보수가 어렵고, 향후 확장(예: 추가 OAuth Provider 연동) 시 비용이 높을 것으로 예상됨.</li>
</ul>
</li>
<li><strong>가설 (Hypothesis):</strong> 소셜 로그인 기반 인증 및 회원 가입을 간소화하고, 개인정보 조회/수정 기능을 제공하면, 신규 가입자 증가와 사용자 활성화율이 모두 개선될 것이다.</li>
<li><strong>관련 자료:</strong>
<ul>
<li>화면 기획/디자인: <a href="https://www.figma.com/design/vqjyKpTXTVBKxg6FxrqH8l/-10%EC%A1%B0---KTB---2%EA%B8%B0-%ED%8C%90%EA%B5%90-%EB%AA%A8%EC%9D%98%EB%A9%B4%EC%A0%91-%EB%A7%A4%EC%B9%AD-%EB%B0%8F-%ED%80%B4%EC%A6%88-%EC%84%9C%EB%B9%84%EC%8A%A4-AI-Service-Figma?node-id=7223-21707&amp;p=f&amp;t=rHRZvmFeGFaro6P2-0">[회원가입/로그인/프로필 수정 화면 기획 링크]</a></li>
</ul>
</li>
</ul>
<hr>
<h1><strong>목표가 아닌 것 (Non-goals)</strong></h1>
<ul>
<li>비밀번호 기반 자체 회원가입(Email/Password 직접 입력)은 이번 프로젝트 범위에 포함되지 않음.</li>
<li>휴대폰 본인인증(통신사 인증) 기능은 지원하지 않으며, OAuth 기반 소셜(카카오) 로그인만 제공.</li>
<li>관리자(Back Office)용 사용자 관리 화면 및 기능은 별도 프로젝트로 진행.</li>
</ul>
<hr>
<h1><strong>설계 및 기술 자료 (Architecture and Technical Documentation)</strong></h1>
<h2><strong>데이터베이스 스키마 (ERD)</strong></h2>
<ul>
<li>회원 관련 주요 테이블 및 관계를 정의합니다.</li>
<li><strong>주요 테이블 예시:</strong></li>
</ul>

테이블명 | 설명
-- | --
user | 사용자 기본 정보 (id, provider, provider_id, nickname, email, profile_image_url 등)
refresh_token | OAuth 인증 후 발급한 Refresh Token 저장 테이블
user_job_interest | 유저가 고른 희망직무 테이블
user_tech_stack | 유저가 고른 기술스택 테이블
user_main_question | 유저가 받았던 메인 질문 목록
quiz_statistics | 퀴즈 통계
today_quiz_statistics | 오늘에 해당하는 퀴즈 통계
interview_statistics | 면접 통계
  |  

- DDL
    
    ```sql
    CREATE TABLE `user` (
    	`id`	BINARY(16)	NOT NULL	COMMENT 'Auto Increment',
    	`provider`	VARCHAR(20)	NOT NULL	COMMENT 'Enum으로 관리(KAKAO, GOOGLE 등)
    Unique',
    	`provider_id`	BIGINT	NOT NULL	COMMENT 'Unique',
    	`name`	VARCHAR(50)	NOT NULL	COMMENT '2~10자, 한글만 허용',
    	`nickname`	VARCHAR(50)	NOT NULL	COMMENT '{영어 닉네임}.{영어 성}의 형식
    최소 5자 최대 50자
    영어만 허용',
    	`email`	VARCHAR(320)	NOT NULL	COMMENT 'local : 64
    @ : 1
    domain : 255',
    	`profile_image_url`	VARCHAR(255)	NULL	COMMENT 's3 url를 저장
    BE에서
    String fullUrl = "https://your-bucket.s3.amazonaws.com/" + profileImageKey;
    으로 처리',
    	`curriculum`	VARCHAR(5)	NOT NULL	COMMENT '풀스택, 인공지능, 클라우드 중 하나',
    	`seat`	INT	NOT NULL	COMMENT '9 * 18 위치정보를
    1~162로 매칭함
    
    이걸 BE에서 분단, LMR, 몇행으로 파싱해주는 함수 필요',
    	`created_at`	TIMESTAMP	NOT NULL,
    	`modified_at`	TIMESTAMP	NOT NULL,
    	`is_deleted`	BOOLEAN	NOT NULL,
    	`deleted_at`	TIMESTAMP	NULL	COMMENT 'null : 삭제하지않음
    재 회원가입시 다시 null'
    );
    
    CREATE TABLE `question_history` (
    	`id`	BINARY(16)	NOT NULL,
    	`interview_id`	BINARY(16)	NOT NULL,
    	`selected_question`	VARCHAR(100)	NOT NULL,
    	`selected_question_idx`	INT	NOT NULL,
    	`created_at`	TIMESTAMP	NOT NULL
    );
    
    CREATE TABLE `quiz_statistics` (
    	`id`	BINARY(16)	NOT NULL,
    	`user_id`	BINARY(16)	NOT NULL	COMMENT 'Auto Increment',
    	`solved_cnt`	INT	NOT NULL	DEFAULT 0,
    	`correct_cnt`	INT	NOT NULL	DEFAULT 0
    );
    
    CREATE TABLE `user_tech_stack` (
    	`id`	BINARY(16)	NOT NULL,
    	`teck_stack_id`	BINARY(16)	NOT NULL,
    	`user_id`	BINARY(16)	NOT NULL	COMMENT 'Auto Increment'
    );
    
    CREATE TABLE `quiz_history` (
    	`id`	BINARY(16)	NOT NULL,
    	`user_id`	BINARY(16)	NOT NULL,
    	`quiz_number`	INT	NOT NULL	DEFAULT 1	COMMENT 'auto increment',
    	`question`	VARCHAR(100)	NOT NULL	COMMENT '퀴즈 질문 제한 최대 100자',
    	`answer`	VARCHAR(50)	NOT NULL,
    	`correct_answer`	VARCHAR(50)	NOT NULL,
    	`is_correct`	BOOLEAN	NOT NULL	COMMENT '정답 여부를 채점하여 db에 저장',
    	`commentary`	LONGTEXT	NOT NULL,
    	`solved_at`	TIMESTAMP	NOT NULL
    );
    
    CREATE TABLE `user_job_interest` (
    	`id`	BINARY(16)	NOT NULL,
    	`job_interest_id`	BINARY(16)	NOT NULL,
    	`user_id`	BINARY(16)	NOT NULL	COMMENT 'Auto Increment'
    );
    
    CREATE TABLE `today_quiz_statistics` (
    	`id`	BINARY(16)	NOT NULL,
    	`user_id`	BINARY(16)	NOT NULL	COMMENT 'Auto Increment',
    	`solved_cnt`	INT	NOT NULL	DEFAULT 10,
    	`correct_cnt`	INT	NOT NULL	DEFAULT 0
    );
    
    CREATE TABLE `refresh_token` (
    	`id`	BINARY(16)	NOT NULL,
    	`user_id`	BINARY(16)	NOT NULL	COMMENT 'Auto Increment',
    	`refresh_token`	VARCHAR(500)	NOT NULL
    );
    
    CREATE TABLE `interview_statistics` (
    	`id`	BINARY(16)	NOT NULL,
    	`user_id`	BINARY(16)	NOT NULL	COMMENT 'Auto Increment',
    	`interview_cnt`	INT	NOT NULL	DEFAULT 0
    );
    
    CREATE TABLE `user_main_question` (
    	`id`	BINARY(16)	NOT NULL,
    	`main_question_id`	BINARY(16)	NOT NULL,
    	`user_id`	BINARY(16)	NOT NULL	COMMENT 'Auto Increment',
    	`created_at`	TIMESTAMP	NOT NULL	COMMENT '메인질문 문제은행에서 걸러진 친구들을 N일 이후 다시 문제은행 pool에 포함시키기 위함'
    );
    
    ```
    

---

## **API 명세 (API Specifications)**

### 회원가입 (OAuth 로그인 기반)

- **API 명세:**
    - `POST /oauth/{provider}`
- **권한:** 비로그인 상태 접근 가능
- **구현 상세:**
    1. 프론트엔드가 Authorization Code를 서버로 전달
    2. 서버가 해당 코드를 이용해 소셜 로그인 서버(Kakao 등)와 통신하여 사용자 정보 획득
    3. 기존 가입자인 경우 → Access/Refresh Token 재발급
    4. 신규 가입자인 경우 → `user` 생성 후 토큰 발급
- **주의사항:**
    - 신규 가입자에게는 추가정보 입력 화면으로 리다이렉트 요구 가능 (e.g., 희망 직무, 관심 기술 스택 입력)

---

### 사용자 기본 정보 조회

- **API 명세:**
    - `GET /user/{userId}`
- **권한:** accessToken 필요
- **구현 상세:**
    - Access Token을 통해 인증된 사용자의 기본 정보(`user`)를 조회
- **응답 데이터 예시:**

```json

{
  "id": "uuid stuff",
  "nickname": "홍길동",
  "email": "hong@test.com",
  "profileImageUrl": "https://s3.amazonaws.com/xxx.jpg",
  "jobInterest": ["백엔드"],
  "techStack": ["Java", "Spring Boot"],
}

```

---

### 사용자 기본 정보 수정

- **API 명세:**
    - `PATCH /user/{userId}`
- **권한:** accessToken 필요
- **구현 상세:**
    - 닉네임, 프로필 이미지 URL, 희망 직무, 기술 스택, 자기소개 등 수정 가능
    - 입력값 유효성 검사: 닉네임 3자 이상, 기술 스택 3개 이하 등
- **요청 데이터 예시:**

```json
{
  "nickname": "길동이",
  "profileImageUrl": "https://s3.amazonaws.com/yyy.jpg",
  "jobInterest": ["프론트엔드"],
  "techStack": ["React", "TypeScript"],
}

```

---

### 토큰 재발급 (Refresh)

- **API 명세:**
    - `POST /auth/token/refresh`
- **권한:** 비로그인 상태 접근 가능
- **구현 상세:**
    - 클라이언트가 Refresh Token을 보내면, 서버가 검증하여 새로운 Access Token/Refresh Token을 발급
    - Refresh Token 만료 시에는 재로그인 요구

---

## **기술 스택 및 주요 라이브러리**

| 구분 | 선택 기술 | 이유 |
| --- | --- | --- |
| OAuth 연동 | Spring Security OAuth2 Client | Spring Boot 3.x 표준 방식, 확장성 용이 |
| 인증/인가 | Spring Security + JJWT | JWT 기반 세션리스 인증, 가벼운 토큰 처리 |
| DB | MySQL 8.3.0 | JSON 타입 필드 사용 가능 (tech_stack 등 유연한 구조) |
| 캐시 | Redis | 세션 관리 및 인증 토큰 캐시 가능성 고려 (확장 대비) |
| 파일 업로드 | AWS S3 Presigned URL | 프로필 이미지 업로드 효율화 |
| 동적 쿼리 | QueryDSL | 유저 필터링 조회 API 확장 고려 |
| 입력 검증 | Hibernate Validator | 닉네임, 기술 스택 등 입력값 유효성 체크 |

---

# **이외 고려사항 (Other Considerations)**

- **닉네임 중복 처리:** 닉네임 변경 시, 중복 여부를 서버에서 실시간으로 검증
- **소셜 계정 연결/해제 기능:** 향후 다른 소셜 계정(OAuth Provider) 연결 지원 가능성 대비
- **보안:** Refresh Token 별도 저장 및 암호화, Refresh Token Rotation 정책 적용
- **확장성:** 추후 Google, Apple 등 추가 소셜 로그인 Provider를 쉽게 연결할 수 있도록 구조 설계

---

# **함께 논의하고 싶은 내용 (Open Questions)**

- **기본 회원가입(Email/Password) 지원 여부:** 차후 자체 로그인 기능을 추가할 계획이 있는지?
- **프로필 추가정보 수집 시점:** 최초 가입 직후 강제할지, 사용자가 나중에 입력할 수 있도록 할지 UX 결정 필요
- Redis에 저장할 데이터 : 어떤 데이터들을 캐싱하는 것이 효과적일 것인가?

---

# **용어 정의 (Glossary)**

| 용어 | 정의 |
| --- | --- |
| OAuth Provider | 카카오, 구글 등 소셜 로그인 제공 서비스 |
| Refresh Token | Access Token이 만료될 때 새 토큰을 발급받기 위한 장기 유효 토큰 |
| Presigned URL | AWS S3 파일 업로드를 위해 임시로 생성하는 보안 URL |