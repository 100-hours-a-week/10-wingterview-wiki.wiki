# WingTerView Backend Wiki

### [서비스 바로가기](https://github.com/100-hours-a-week/10-team-matching-quiz-wiki/)  
[Backend Repository](https://github.com/100-hours-a-week/10-team-matching-quiz-be/)

<br />

## 설계 
- [1단계 : ERD 설계](https://github.com/100-hours-a-week/10-team-matching-quiz-wiki/wiki/%5BBE%5D-1%EB%8B%A8%EA%B3%84:-ERD-%EC%84%A4%EA%B3%84)
- [2단계 : API 설계](https://github.com/100-hours-a-week/10-team-matching-quiz-wiki/wiki/%5BBE%5D-2%EB%8B%A8%EA%B3%84:-API-%EC%84%A4%EA%B3%84)
- [3단계: 기술 검토 및 선정](https://github.com/100-hours-a-week/10-team-matching-quiz-wiki/wiki/%5BBE%5D-3%EB%8B%A8%EA%B3%84:-%EA%B8%B0%EC%88%A0-%EA%B2%80%ED%86%A0-%EB%B0%8F-%EC%84%A0%EC%A0%95)
- [4단계: 프로젝트 도메인 테크스펙 작성](https://github.com/100-hours-a-week/10-team-matching-quiz-wiki/wiki/%5BBE%5D-4%EB%8B%A8%EA%B3%84:-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99-%EC%9E%91%EC%84%B1)

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드
> 예시 <br>
1. EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 
end_of_line | lf | 
indent_style | space | 
insert_final_newline | true | 
trim_trailing_whitespace | true | 
max_line_length | 120 | 

### 2. CheckStyle 설정
> 예시 <br>

항목 | 규칙
-- | --
클래스명 | 
변수명 및 메서드명 | 
상수명 | 
패키지명 | 
탭 사용 | 
줄 바꿈 | 
최대 라인 길이 | 
제어문 블록 {} | 
연산자 배치 | 
import 순서 | 
주석 스타일 | 

### 3. 커밋 메시지 컨벤션
> 예시 
<br>

** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
build | 
chore | 
content | 
docs | 
feat | 
fix | 
refactor | 
style | 
test | 
deploy | 

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: 기능 요약 (#이슈번호)

기능에 대한 간단한 설명 추가

</code></pre>

### 4. 추가 규칙
> 예시 <br>
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>
<!-- notionvc: template-id-placeholder -->

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
> ERD 이미지 또는 링크 삽입

<br />

## API
1. [API 인증 흐름](API 인증 흐름 링크)
2. [API 응답 규격](응답 규격 링크)
3. [에러 메세지 목록](에러 목록 링크)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig |  |  |
| Checkstyle |  |  |
| JaCoCo |  |  |
| Java Test Fixtures |  |  |
| SonarQube |  |  |

## 파일 디렉토리 구조
 ```
src
└── main
    ├── java
    │   └── com
    │       └── easyterview
    │           └── wingterview
    │               ├── WingterviewApplication.java // Spring Boot main 클래스
    │               ├── config                      // 보안, CORS, Redis, WebClient 설정
    │               │   ├── SecurityConfig.java
    │               │   ├── CorsConfig.java
    │               │   ├── RedisConfig.java
    │               │   └── RestClientConfig.java
    │               ├── global                      // 전역 예외, 응답 처리
    │               │   ├── exception
    │               │   │   ├── GlobalExceptionHandler.java
    │               │   │   ├── ErrorCode.java
    │               │   │   └── CustomException.java
    │               │   └── response
    │               │       └── ApiResponse.java
    │               ├── auth                        // 인증/인가 (OAuth2 + JWT)
    │               │   ├── controller
    │               │   │   └── AuthController.java
    │               │   ├── dto
    │               │   ├── entity
    │               │   ├── jwt
    │               │   │   ├── JwtProvider.java
    │               │   │   └── JwtFilter.java
    │               │   ├── oauth
    │               │   │   ├── KakaoOAuthService.java
    │               │   │   └── OAuthAttributes.java
    │               │   └── service
    │               ├── matching                    // 매칭 로직 (Redis 기반)
    │               │   ├── controller
    │               │   ├── dto
    │               │   ├── entity
    │               │   ├── repository
    │               │   └── service
    │               ├── chat                    // 채팅 관련
    │               │   ├── controller
    │               │   ├── dto
    │               │   ├── entity
    │               │   ├── repository
    │               │   └── service
    │               ├── user                   // 유저 관련
    │               │   ├── controller
    │               │   ├── dto
    │               │   ├── entity
    │               │   ├── repository
    │               │   └── service
    │               ├── interview                   // 면접 관련 기능
    │               │   ├── controller
    │               │   ├── dto
    │               │   ├── entity
    │               │   ├── repository
    │               │   └── service
    │               ├── quiz                        // 퀴즈 생성/제출
    │               │   ├── controller
    │               │   ├── dto
    │               │   ├── entity
    │               │   ├── repository
    │               │   └── service
    │               ├── s3                          // S3 Presigned URL 업로드
    │               │   ├── controller
    │               │   └── service
    │               ├── notification                // SSE 알림
    │               │   └── controller
    │               └── common                      // 유틸, 공통 Enum, 상수
    │                   ├── emitter
    │                   ├── util
    │                   ├── constants
    │                   └── enums
    └── resources
        ├── application.yml
        └── static / templates (선택)
```

📁 common 디렉토리 설명
=======================

| 디렉토리 | 뜻 | 역할 및 들어갈 파일 예시 |
| --- | --- | --- |
| **emitter** | SSE(Server-Sent Events) 통신용 Emitter 저장소 | `EmitterRepository.java`: 연결된 클라이언트의 SSE emitter를 관리 (구독/해제)<br>`EmitterService.java`: Emitter 생성, 삭제 로직 처리 |
| **util** | 공통 유틸리티 (헬퍼 클래스) | `TimeUtil.java`: 시간 변환, 포맷<br>`UUIDUtil.java`: UUID 생성<br>`FileUtil.java`: 파일 업로드/다운로드 관련 헬퍼 |
| **constants** | 상수(Constant) 모음 | `AuthConstants.java`: "Bearer ", "Authorization" 같은 인증 관련 상수<br>`RedisConstants.java`: Redis key prefix들 (ex: `matching:queue:`)<br>`S3Constants.java`: S3 버킷 이름, 폴더 경로 |
| **enums** | 공통 Enum 정의 | `UserRole.java`: GUEST, USER, ADMIN<br>`MatchingStatus.java`: WAITING, MATCHED, CANCELLED<br>`QuizType.java`: CODING, CHOICE, SHORT_ANSWER 등 |
