<p><a href="https://www.erdcloud.com/d/NfNDvTk89GY5fZv4x">ERD 설계 링크</a>
&lt;br/&gt;
&lt;img width=&quot;963&quot; alt=&quot;스크린샷 2025-04-17 오후 1 34 18&quot; src=&quot;<a href="https://github.com/user-attachments/assets/0a044c95-436c-45bf-80c6-7922f7758d8f">https://github.com/user-attachments/assets/0a044c95-436c-45bf-80c6-7922f7758d8f</a>&quot; /&gt;
&lt;br/&gt;
<a href="https://www.notion.so/1d86165de8408015bc69ebe8e18d6332?pvs=21">노션 링크</a></p>
<h1>Table 구조</h1>
<h2>user (회원)</h2>

컬럼명 | 타입 | 제약조건 | 설명 | 비고
-- | -- | -- | -- | --
id | BIGINT | NOT NULL | 유저 식별번호 | UUID, PK
provider | VARCHAR(20) | NOT NULL | Oauth 제공자 | Enum으로 관리 (KAKAO, GOOGLE 등)
provider_id | BIGINT | NOT NULL | Oauth 식별번호 | Unique
name | VARCHAR(10) | NOT NULL | 유저 이름 | 2~10자, 한글만 허용
nickname | VARCHAR(50) | NOT NULL | 닉네임 | 최소 5자, 최대 50자
seat | INT | NOT NULL | 자리 위치 좌표 | 9 * 18 위치 정보를 1~162 숫자로 매핑
profile_image_key | VARCHAR(255) | NULL | 프로필 사진 키 | AWS S3 key 값 저장
curriculum | VARCHAR(5) | NOT NULL | 교육 과정 | 풀스택, 인공지능, 클라우드 중 하나 (enum)
created_at | TIMESTAMP | NOT NULL | 유저 생성 일시 |  
modified_at | TIMESTAMP | NOT NULL | 유저 수정 일시 |  


<h3>설명</h3>
<p>1:1 채팅 기능을 위한 채팅방 정보를 저장하는 테이블입니다.
모든 채팅(chat)은 특정 채팅방에 귀속됩니다.</p>
<h3>설계 근거</h3>
<ul>
<li>고유한 채팅방 식별자(id) 기반으로 관리</li>
</ul>
<!-- notionvc: a5f31d74-2d11-41fc-98ae-59593c520f5f -->[[ERD 설계 링크](https://www.erdcloud.com/d/NfNDvTk89GY5fZv4x)](https://www.erdcloud.com/d/NfNDvTk89GY5fZv4x)
<br/>
<img width="963" alt="스크린샷 2025-04-17 오후 1 34 18" src="https://github.com/user-attachments/assets/0a044c95-436c-45bf-80c6-7922f7758d8f" />
<br/>
[[노션 링크](https://www.notion.so/1d86165de8408015bc69ebe8e18d6332?pvs=21)](https://www.notion.so/1d86165de8408015bc69ebe8e18d6332?pvs=21)

# Table 구조

## user (회원)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 유저 식별번호 | UUID, PK |
| provider | VARCHAR(20) | NOT NULL | Oauth 제공자 | Enum으로 관리 (KAKAO, GOOGLE 등) |
| provider_id | BIGINT | NOT NULL | Oauth 식별번호 | Unique |
| name | VARCHAR(10) | NOT NULL | 유저 이름 | 2~10자, 한글만 허용 |
| nickname | VARCHAR(50) | NOT NULL | 닉네임 | 최소 5자, 최대 50자 |
| seat | INT | NOT NULL | 자리 위치 좌표 | 9 * 18 위치 정보를 1~162 숫자로 매핑 |
| profile_image_key | VARCHAR(255) | NULL | 프로필 사진 키 | AWS S3 key 값 저장 |
| curriculum | VARCHAR(5) | NOT NULL | 교육 과정 | 풀스택, 인공지능, 클라우드 중 하나 (enum) |
| created_at | TIMESTAMP | NOT NULL | 유저 생성 일시 |  |
| modified_at | TIMESTAMP | NOT NULL | 유저 수정 일시 |  |

### 설명

Kakao OAuth2 Authorization code flow를 통해 생성되는 회원 정보를 담은 테이블입니다.
다른 테이블에서 외래키로 참조되는 핵심 엔터티입니다.

### 설계 근거

- `id`는 보안성을 위해 UUID 기반으로 설정 (규칙 예측 방지)
- `provider`는 추후 Google, Naver 등의 확장을 고려한 enum 값
- `provider_id`는 외부 플랫폼 식별용
- `profile_image_key`는 S3 객체의 key만 저장하여 정적 리소스와 분리
- `created_at`, `modified_at`은 MySQL에서 자동 관리

---

## job_interest (희망 직무)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 직무 식별번호 | PK |
| name | VARCHAR(20) | NOT NULL | 직무 이름 |  |

### 설명

회원이 선택할 수 있는 희망 직무 목록을 관리하는 정적 테이블입니다. 현재는 9개의 직무를 등록할 예정입니다.

### 설계 근거

- 다대다(N:M) 관계 매핑을 위해 중간 테이블(`user_job_interest`)을 별도로 구성함

---

## user_job_interest (회원 희망 직무)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | PK, FK |
| job_interest_id | BIGINT | NOT NULL | 직무 식별번호 | PK, FK |

### 설명

회원이 선택한 희망 직무 정보를 저장하는 매핑 테이블입니다. 한 유저가 최대 3개의 희망 직무를 선택할 수 있습니다.

### 설계 근거

- N:M 구조 매핑용 중간 테이블
- 복합 키(PK)로 유저와 직무 조합을 고유하게 관리

---

## tech_stack (기술 스택)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 기술 스택 식별번호 | PK |
| name | VARCHAR(20) | NOT NULL | 기술 스택 이름 |  |

### 설명

회원이 선택할 수 있는 기술 스택을 관리하는 정적 테이블입니다. 현재는 9개의 기술 스택이 등록될 예정입니다.

### 설계 근거

- N:M 구조 매핑을 위해 중간 테이블(`user_tech_stack`)을 별도로 구성함

---

## user_tech_stack (회원 기술 스택)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | PK, FK |
| tech_stack_id | BIGINT | NOT NULL | 기술 스택 식별번호 | PK, FK |

### 설명

회원이 선택한 기술 스택 정보를 저장하는 매핑 테이블입니다. 유저 1명이 최대 3개까지 기술 스택을 선택할 수 있습니다.

### 설계 근거

- N:M 구조 매핑용 중간 테이블
- 복합 키(PK)로 유저와 기술 스택 조합을 고유하게 관리

---

## main_question (메인 질문)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 메인 질문 식별번호 | PK |
| name | VARCHAR(100) | NOT NULL | 메인 질문 내용 | 프로젝트 빌드 시 선삽입 예정 |

### 설명

면접의 시작을 유도하기 위한 질문 목록을 저장하는 테이블입니다. 생성형 AI로 사전 생성된 질문이 프로젝트 초기 빌드시 저장됩니다.

### 설계 근거

- 사용자의 희망 직무, 기술 스택 등과 매핑되어 활용됨
- N:M 매핑을 위한 중간 테이블 `user_main_question`과 연결됨

---

## user_main_question (회원 메인 질문)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | PK, FK |
| main_question_id | BIGINT | NOT NULL | 메인 질문 식별번호 | PK, FK |
| created_at | TIMESTAMP | NOT NULL | 질문 받은 일시 |  |

### 설명

유저가 받은 메인 질문의 히스토리를 저장하는 테이블입니다. 중복 질문 방지를 위한 로그용 테이블로, 일정 기간 경과 시 질문 재사용 가능성 고려됨.

### 설계 근거

- N:M 구조 매핑용 중간 테이블
- 생성 일시를 저장해 일정 시간 이후 질문 재사용이 가능하도록 설계

---

## quiz_statistics (퀴즈 통계)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 유저 식별번호 | PK, FK |
| solved_cnt | INT | NOT NULL | 푼 퀴즈 수 | 기본값 0 |
| correct_cnt | INT | NOT NULL | 맞은 퀴즈 수 | 기본값 0 |

### 설명

마이페이지에서 유저의 퀴즈 풀이 통계를 제공하기 위한 테이블입니다.

### 설계 근거

- solved_quiz에 직접 Join하는 비용을 줄이기 위해 별도 통계 테이블로 분리
- 퀴즈 정답 제출 시 정답 여부에 따라 값이 증가하는 방식으로 운영됨

---

## today_quiz_statistics (오늘의 퀴즈 통계)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 유저 식별번호 | PK, FK |
| solved_cnt | INT | NOT NULL | 푼 퀴즈 수 | 기본값 10 |
| correct_cnt | INT | NOT NULL | 맞은 퀴즈 수 | 기본값 0 |

### 설명

'오늘의 퀴즈' 탭에서 퀴즈 정답 수와 정답률을 제공하기 위한 통계 테이블입니다. 초기에는 하루 10문제 기준으로 설계되었습니다.

### 설계 근거

- today_quiz 테이블에 대한 join을 줄이기 위해 별도 통계로 분리
- 추후 퀴즈 수를 설정 가능하도록 확장 예정

---

## interview_statistics (면접 통계)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 유저 식별번호 | PK, FK |
| cnt | INT | NOT NULL | 면접 참여 횟수 |  |

### 설명

유저가 참여한 면접 횟수를 기록하기 위한 통계 테이블입니다. 마이페이지에 사용됩니다.

### 설계 근거

- 면접 정상 종료 시에만 count 증가하도록 설계

---

## received_question (받은 질문 목록)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 질문 식별번호 | PK |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | FK |
| contents | VARCHAR(100) | NOT NULL | 질문 내용 | 최대 100자 제한 |
| received_at | TIMESTAMP | NOT NULL | 질문 수신 시각 |  |

### 설명

면접 중 유저가 받은 질문을 저장하는 테이블입니다. 메인 질문 및 꼬리 질문 모두 포함됩니다.

### 설계 근거

- 질문 재사용 방지를 위해 기록 저장
- received_at은 복습 퀴즈 생성시 old data를 배제하기 위한 기준으로 활용

## chatroom (채팅방)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 채팅방 식별번호 | PK |
| created_at | TIMESTAMP | NOT NULL | 채팅방 생성일시 |  |

### 설명

1:1 채팅 기능을 위한 채팅방 정보를 저장하는 테이블입니다.
모든 채팅(chat)은 특정 채팅방에 귀속됩니다.

### 설계 근거

- 고유한 채팅방 식별자(id) 기반으로 관리
- 채팅 목록 정렬 및 조회를 위한 생성일시 포함

---

## chat (채팅)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 채팅 식별번호 | PK |
| chatroom_id | BIGINT | NOT NULL | 채팅방 식별번호 | FK ([chatroom.id](http://chatroom.id/)) |
| sender_id | BIGINT | NOT NULL | 송신자 식별번호 | FK ([user.id](http://user.id/)) |
| contents | LONGTEXT | NOT NULL | 채팅 내용 |  |
| created_at | TIMESTAMP | NOT NULL | 채팅 생성일시 |  |
| modified_at | TIMESTAMP | NOT NULL | 채팅 수정일시 |  |

### 설명

1:1 채팅방 내에서 주고받은 메시지를 저장하는 테이블입니다.
피드백, 일반 대화 등 다양한 상황의 메시지를 포함합니다.

### 설계 근거

- 채팅방(chatroom_id)과 송신자(sender_id) 정보로 메시지 소속과 주체 식별 가능
- 메시지 정렬을 위한 created_at, 수정 기능 확장을 위한 modified_at 포함

---

## user_chatroom (회원 채팅방)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | PK, FK ([user.id](http://user.id/)) |
| chatroom_id | BIGINT | NOT NULL | 채팅방 식별번호 | PK, FK ([chatroom.id](http://chatroom.id/)) |
| other_user_id | BIGINT | NOT NULL | 상대방 식별번호 | FK ([user.id](http://user.id/)) |
| is_pinned | BOOLEAN | NOT NULL | 상단 고정 여부 | 기본값 FALSE |
| title | VARCHAR(100) | NOT NULL | 채팅방 제목 | AI가 생성한 주제를 저장할 수 있음 |

### 설명

회원이 소유한 채팅방 정보를 저장하는 테이블입니다. 각 회원은 동일한 채팅방에 대해 별도의 제목, 고정 여부 등을 관리할 수 있습니다.

### 설계 근거

- user_id + chatroom_id를 복합 PK로 설정하여 사용자별 채팅방 고유 관리
- 상대방 식별을 위한 other_user_id 저장
- 사용자 경험 향상을 위한 상단 고정 여부, 맞춤 제목 저장

## solved_quiz (푼 퀴즈)

| 컴러명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 퀴즈 식별번호 | PK |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | FK ([user.id](http://user.id/)) |
| question | VARCHAR(100) | NOT NULL | 퀴즈 질문 |  |
| answer | VARCHAR(50) | NOT NULL | 유저 답변 |  |
| correct_answer | VARCHAR(50) | NOT NULL | 정답 |  |
| is_correct | BOOLEAN | NOT NULL | 정답 여부 | 맞았으면 true, 틀렸으면 false |
| commentary | LONGTEXT | NOT NULL | 해설 |  |
| solved_at | TIMESTAMP | NOT NULL | 퀴즈 푼 일시 |  |

### 설명

회원이 푼 퀴즈에 대한 정보를 저장하는 테이블입니다.

한 퀴즈에 대해 질문, 정답, 유저 답변, 정오 여부, 해설 등을 포함하며, 마이페이지의 푼 퀴즈 목록이나 통계 계산 등에 활용됩니다.

### 설계 근거

- 정답과 유저 답변을 모두 저장하여 추후 복습 또는 피드백 가능
- 정답 여부를 boolean으로 저장하여 빠른 필터링 가능
- 유저가 푼 순서대로 정렬 가능하도록 solved_at 필드 포함

---

## today_quiz (오늘의 퀴즈)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 퀴즈 식별번호 | PK |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | FK ([user.id](http://user.id/)) |
| user_selection | INT | NULL | 유저의 선택 (1~4) | 풀지 않았을 시 NULL |
| question | VARCHAR(100) | NOT NULL | 퀴즈 질문 |  |
| first_selection | VARCHAR(50) | NOT NULL | 보기 1 |  |
| second_selection | VARCHAR(50) | NOT NULL | 보기 2 |  |
| third_selection | VARCHAR(50) | NOT NULL | 보기 3 |  |
| fourth_selection | VARCHAR(50) | NOT NULL | 보기 4 |  |
| commentary | LONGTEXT | NOT NULL | 해설 |  |

### 설명

매일 유저별로 제공되는 10개의 퀴즈를 저장하는 테이블입니다.

유저는 각 퀴즈에 대해 선택지를 보고 답을 제출하고, 해당 선택과 해설을 함께 저장합니다.

### 설계 근거

- user_id를 통해 유저별 오늘의 퀴즈를 분리 관리
- user_selection은 선택 전 NULL로 유지되며, 선택 후 정답 여부를 FE에서 판단

---

## matching_participant (매칭 대기자)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 유저 식별번호 | PK, FK ([user.id](http://user.id/)) |
| registration_time | TIMESTAMP | NOT NULL | 매칭 참가신청 시점 |  |

### 설명

면접을 위한 매칭 대기열에 등록된 유저를 저장하는 테이블입니다.

대기자 목록은 매칭 알고리즘에 사용됩니다.

매칭이 완료된 후 매칭 대기자 entity들을 clear합니다.

### 설계 근거

- user_id는 PK이자 FK로 사용되어 유저 1명이 1번만 대기할 수 있도록 보장
- 대기열 방식의 큐 처리를 위해 등록 시간 필드 포함

---

## interview (면접)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 면접 식별번호 | PK |
| first_interviewer_id | BIGINT | NOT NULL | 첫 번째 면접자 식별번호 | FK ([user.id](http://user.id/)) |
| second_interviewer_id | BIGINT | NOT NULL | 두 번째 면접자 식별번호 | FK ([user.id](http://user.id/)) |
| status | VARCHAR(20) | NOT NULL | 진행 상태 | 진행 전, 진행 중, 종료 등 enum |
| status_at | TIMESTAMP | NOT NULL | 상태 시작 시점 | 예: 진행 시작 시간 |

### 설명

면접 세션에 대한 정보를 저장하는 테이블입니다.

면접자는 두 명이며, 상태 값은 enum 형태로 관리됩니다.

상태값은(FIRST_PENDING, FIRST_ROUND, FIRST_FEEDBACK, SECOND_PENDING, SECOND_ROUND, SECOND_FEEDBACK, COMPLETED)으로 설계하였습니다.

### 설계 근거

- 첫 면접자와 두 번째 면접자를 구분하여 저장
- 진행 상태에 따라 화면이나 로직을 다르게 처리하기 위한 status
- 상태 변경 시간(status_at)을 저장하여 타임라인 추적 가능

## chatroom (채팅방)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 채팅방 식별번호 | PK |
| created_at | TIMESTAMP | NOT NULL | 채팅방 생성일시 |  |

### 설명

1:1 채팅 기능을 위한 채팅방 정보를 저장하는 테이블입니다.
모든 채팅(chat)은 특정 채팅방에 귀속됩니다.

### 설계 근거

- 고유한 채팅방 식별자(id) 기반으로 관리