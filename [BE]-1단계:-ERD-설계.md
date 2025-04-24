# ERD 설계

<p><a href="https://www.erdcloud.com/d/NfNDvTk89GY5fZv4x">ERD 설계 링크</a>

## user (회원)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 유저 식별번호 | UUID, PK |
| provider | VARCHAR(20) | NOT NULL | Oauth 제공자 | Enum으로 관리 (KAKAO, GOOGLE 등) |
| provider_id | BIGINT | NOT NULL | Oauth 식별번호 | Unique |
| name | VARCHAR(10) | NOT NULL | 유저 이름 | 2~10자, 한글만 허용 |
| nickname | VARCHAR(50) | NOT NULL | 닉네임 | 최소 5자, 최대 50자 |
| email | VARCHAR(320) | NOT NULL | 이메일 |  |
| profile_image_url | VARCHAR(255) | NULL | 프로필 사진 URL | AWS S3 url |
| curriculum | VARCHAR(5) | NOT NULL | 교육 과정 | 풀스택, 인공지능, 클라우드 중 하나 (type) |
| seat | INT | NOT NULL | 자리 위치 좌표 | 9 * 18 위치 정보를 1~162 숫자로 매핑 |
| created_at | TIMESTAMP | NOT NULL | 유저 생성 일시 |  |
| modified_at | TIMESTAMP | NOT NULL | 유저 수정 일시 |  |
| is_deleted | BOOLEAN | NOT NULL | 삭제 여부 |  |
| deleted_at | TIMESTAMP | NULL | 유저 삭제 일시 | null일 시 삭제 안됨 |

### 설명

Kakao OAuth2 Authorization code flow를 통해 생성되는 회원 정보를 담은 테이블입니다.
다른 테이블에서 외래키로 참조되는 핵심 엔터티입니다.

### 설계 근거

- `id`는 보안성을 위해 UUID 기반으로 설정 (규칙 예측 방지)
- `provider`는 추후 Google, Naver 등의 확장을 고려한 enum 값
- `provider_id`는 외부 플랫폼 식별용
- `profile_image_url`는 S3 객체의 url 저장
- `created_at`, `modified_at`은 MySQL에서 자동 관리
-  is_deleted, deleted_at을 통해 soft delete 구현

---

## refresh_token (리프레시 토큰)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 직무 식별번호 | PK |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | FK |
| refresh_token | VARCHAR(500) | NOT NULL | 리프레시 토큰 | FK |

### 설명

유저의 리프레시 토큰을 관리하는 테이블입니다.

### 설계 근거

- 유저가 로그인을 했을 때, 테이블이 생성됨
- user.id를 FK로 받아와, 어떤 유저의 refresh_token인지 확인 가능
- 기존의 user 테이블에서 정규화 하였습니다 그 이유는 아래와 같습니다.
  1. 여러 기기에서 동시에 로그인 시 각각의 refresh token을 저장해야함
  2. db 유출 시 유츨된 user의 refresh token만 골라서 무효화 가능
  3. 추후 redis를 이용한 상태관리가 용이해짐

---

## job_interest (희망 직무)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 직무 식별번호 | PK |
| name | VARCHAR(20) | NOT NULL | 직무 이름 | type |

### 설명

회원이 선택할 수 있는 희망 직무 목록을 관리하는 정적 테이블입니다. 현재는 9개의 직무를 등록할 예정입니다.

### 설계 근거

- 다대다(N:M) 관계 매핑을 위해 중간 테이블(`user_job_interest`)을 별도로 구성함

---

## user_job_interest (회원 희망 직무)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 회원 희망 직무 식별번호 | PK|
| user_id | BIGINT | NOT NULL | 유저 식별번호 | FK |
| job_interest_id | BIGINT | NOT NULL | 직무 식별번호 | FK |

### 설명

회원이 선택한 희망 직무 정보를 저장하는 매핑 테이블입니다. 한 유저가 최대 3개의 희망 직무를 선택할 수 있습니다.

### 설계 근거

- N:M 구조 매핑용 중간 테이블

---

## tech_stack (기술 스택)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 기술 스택 식별번호 | PK |
| name | VARCHAR(20) | NOT NULL | 기술 스택 이름 | type |

### 설명

회원이 선택할 수 있는 기술 스택을 관리하는 정적 테이블입니다. 현재는 9개의 기술 스택이 등록될 예정입니다.

### 설계 근거

- N:M 구조 매핑을 위해 중간 테이블(`user_tech_stack`)을 별도로 구성함

---

## user_tech_stack (회원 기술 스택)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 회원 기술 스택 식별번호 | PK |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | FK |
| tech_stack_id | BIGINT | NOT NULL | 기술 스택 식별번호 | FK |

### 설명

회원이 선택한 기술 스택 정보를 저장하는 매핑 테이블입니다. 유저 1명이 최대 3개까지 기술 스택을 선택할 수 있습니다.

### 설계 근거

- N:M 구조 매핑용 중간 테이블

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
| id | BIGINT | NOT NULL | 회원 메인 질문 식별번호 | PK |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | FK |
| main_question_id | BIGINT | NOT NULL | 메인 질문 식별번호 | FK |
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
| id | BIGINT | NOT NULL | 퀴즈 통계 식별번호 | PK |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | FK |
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
| id | BIGINT | NOT NULL | 오늘의 퀴즈 통계 식별번호 | PK |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | FK |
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
| id | BIGINT | NOT NULL | 면접 통계 식별번호 | PK |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | PK, FK |
| interview_cnt | INT | NOT NULL | 면접 횟수 |  |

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
| received_at | TIMESTAMP | NOT NULL | 질문 일시 |  |

### 설명

면접 중 유저가 받은 질문을 저장하는 테이블입니다. 메인 질문 및 꼬리 질문 모두 포함됩니다.

### 설계 근거

- 질문 재사용 방지를 위해 기록 저장
- received_at은 복습 퀴즈 생성시 old data를 배제하기 위한 기준으로 활용

---

## chatroom (채팅방)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 채팅방 식별번호 | PK |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | FK |
| other_user_id | BIGINT | NOT NULL | 상대방 식별번호 | FK |
| interview_id | BIGINT | NOT NULL | 인터뷰 식별번호 | FK |
| uuid | BINARY(16) | NOT NULL | 채팅방 외부 식별번호 | |
| title | VARCHAR(100) | NOT NULL | 채팅방 제목 |  |
| created_at | TIMESTAMP | NOT NULL | 채팅방 생성일시 |  |
| is_pinned | BOOLEAN | NULL | 상단 핀 여부 | 추후의 기능 추가 가능성을 위해 컬럼을 남겨둠 |

### 설명

1:1 채팅 기능을 위한 채팅방 정보를 저장하는 테이블입니다.
모든 채팅(chat)은 특정 채팅방에 귀속됩니다.

### 설계 근거

- 고유한 채팅방 식별자(id) 기반으로 관리
- 채팅 목록 정렬 및 조회를 위한 생성일시 포함
- 채팅 전송할 채팅방 쿼리용으로 interview.id를 FK로 설정
- 외부 통신용 uuid를 둠

---

## chat (채팅)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 채팅 식별번호 | PK |
| chatroom_id | BIGINT | NOT NULL | 채팅방 식별번호 | FK |
| uuid | BINARY(16) | NOT NULL | 채팅 외부 식별번호 | FK |
| contents | LONGTEXT | NOT NULL | 채팅 내용 |  |
| created_at | TIMESTAMP | NOT NULL | 채팅 생성일시 |  |
| modified_at | TIMESTAMP | NOT NULL | 채팅 수정일시 |  |
| is_sender | BOOLEAN | NOT NULL | 수신 송신 여부 |  |
| is_read | BOOLEAN | NOT NULL | 읽음 여부 |  |


### 설명

1:1 채팅방 내에서 주고받은 메시지를 저장하는 테이블입니다.
피드백, 일반 대화 등 다양한 상황의 메시지를 포함합니다.

### 설계 근거

- is_sender를 통해 송신, 수신자가 누구인지 식별 가능
- is_read는 채팅방 당 읽지 않은 메시지 수를 렌더링하기위해 사용
- 메시지 정렬을 위한 created_at, 수정 기능 확장을 위한 modified_at 포함
- 외부 통신용 uuid를 둠

---

## quiz_history (퀴즈 기록)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 퀴즈 식별번호 | PK |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | FK |
| quiz_number | INT | NOT NULL | 퀴즈 질문 |  |
| question | VARCHAR(100) | NOT NULL | 퀴즈 질문 |  |
| answer | VARCHAR(50) | NOT NULL | 유저 답변 |  |
| correct_answer | VARCHAR(50) | NOT NULL | 정답 |  |
| is_correct | BOOLEAN | NOT NULL | 정답 여부 | 맞았으면 true, 틀렸으면 false |
| commentary | LONGTEXT | NOT NULL | 해설 |  |
| solved_at | TIMESTAMP | NOT NULL | 퀴즈 푼 일시 |  |

### 설명

회원이 푼 퀴즈에 대한 정보를 저장하는 테이블입니다.

한 퀴즈에 대해 질문, 정답, 유저 답변, 해설 등을 포함하며, 마이페이지의 푼 퀴즈 목록이나 통계 계산 등에 활용됩니다.

### 설계 근거

- 정답과 유저 답변을 모두 저장하여 추후 복습 또는 피드백 가능
- 정답 여부를 boolean으로 저장하여 빠른 필터링 가능
- 유저가 푼 순서대로 정렬 가능하도록 solved_at 필드 포함

---

## today_quiz (오늘의 퀴즈)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 퀴즈 식별번호 | PK |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | FK |
| user_selection | INT | NULL | 유저의 선택 | 1~4, 풀지 않았을 시 NULL |
| question | VARCHAR(100) | NOT NULL | 퀴즈 질문 |  |
| correct_answer_idx | INT | NOT NULL | 정답 번호 | 1~4 |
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
- user_selection은 선택 전 NULL로 유지되며, 선택 후 정답 여부를 FE에서도 판단

---

## matching_participant (매칭 대기자 큐)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 매칭 대기자 식별번호 | PK |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | FK |
| registration_time | TIMESTAMP | NOT NULL | 매칭 참가신청 시점 |  |

### 설명

면접을 위한 매칭 대기열에 등록된 유저를 저장하는 테이블입니다.

대기자 목록은 매칭 알고리즘에 사용됩니다.

매칭이 완료된 후 매칭 대기자 entity들을 clear합니다.

### 설계 근거

- 대기열 방식의 큐 처리를 위해 등록 시간 필드 포함
- 추후 Kafka, RabbitMQ 등의 큐 관리 기술 스택을 통해 관리 예정

---

## interview (면접)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 면접 식별번호 | PK |
| first_interviewer_id | BIGINT | NOT NULL | 첫 번째 면접자 식별번호 | FK  |
| second_interviewer_id | BIGINT | NOT NULL | 두 번째 면접자 식별번호 | FK  |
| uuid | BINARY(16) | NOT NULL | 면접 외부 식별번호 |   |
| question_options_id | BIGINT | NULL | 질문 선택지 식별번호 |   |
| round | INTEGER | NOT NULL | 라운드 | 1,2,3,4 중 하나. default value : 1 |
| phase | VARCHAR(10) | NOT NULL | 상태 | PENDING, PROGRESS, FEEDBACK, COMPLETE 중 하나|
| keywords | VARCHAR(200) | NULL | 꼬리 질문 키워드 | null : 1. 키워드 입력을 하지 않음 2. 꼬리 질문 키워드 입력 후 페이즈가 아님 |
| phase_at | TIMESTAMP | NOT NULL | 상태 시작 시점 | |
| is_ai_interview | BOOLEAN | NOT NULL | AI 면접 여부 | |

### 설명

면접 세션에 대한 정보를 저장하는 테이블입니다.

면접자는 두 명이며, 상태 값은 enum 형태로 관리됩니다.
라운드는 1,2,3,4 중 하나이며
상태값은(PENDING, PROGRESS, FEEDBACK, COMPLETE)으로 설계하였습니다.

### 설계 근거

- 첫 면접자와 두 번째 면접자를 구분하여 저장
- client의 캐시가 휘발했을 경우를 대비한 column(round, phase, selected_question, keywords, phase_at)등이 존재
- round와 phase를 조합하여 시점을 분류
- question_option 테이블과 매핑하여 면접 질문 선택지 4개를 저장(질문을 선택했을 시 Entity 삭제)
- selected_question 테이블과 매핑하여 created_at 내림차순 정렬 시 가장 처음 데이터가 내가 고른 문제
- 분기 처리는 다음과같다.
1. 매핑하고 있는 question_options가 없다. 
질문 선택 후 상황

2. 매핑하고 있는 question_options가 있다.
질문 선택 전 상황(이 중 is_passed == true 인 경우가 현재 질문 선택지들)
---

## question_options (면접 질문 선택지)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 질문 선택지 식별번호 | PK |
| interview_id | BIGINT | NOT NULL | 면접 식별번호 | FK |
| first_option | VARCHAR(100) | NOT NULL | 질문 선택지1 |  |
| second_option | VARCHAR(100) | NOT NULL | 질문 선택지2 |  |
| third_option | VARCHAR(100) | NOT NULL | 질문 선택지3 |  |
| fourth_option | VARCHAR(100) | NOT NULL | 질문 선택지4 |  |
| is_passed | BOOLEAN | NOT NULL | 패스된 질문 여부 |  |

### 설명

면접 질문 선택지를 저장하는 테이블입니다.
꼬리 질문을 생성한 시점에 클라이언트와의 연결이 종료되었을 때 생성됩니다.
interview table에 FK로 연결되나, null 일 수 있어(꼬리질문을 생성한 시점이 아닌 경우) 관계에서는 연결하지 않았습니다.

### 설계 근거

- 질문 선택지 4개를 저장해둡니다.
- 꼬리질문을 생성한 시점을 지나면 entity를 삭제합니다.
- is_passed를 통해 통과한 질문(ai 질문 생성 중복 방지 용) 저장
- 질문을 선택했으면 해당 interview_id의 question_options는 삭제

---

## ai_feedback (면접 AI 피드백)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 피드백 작업 식별번호 | PK |
| user_id | BIGINT | NOT NULL | 유저 식별번호 | FK |
| uuid | BINARY(16) | NOT NULL | AI 피드백 외부 식별번호 |  |
| round | INTEGER | NOT NULL | 라운드 | 1,2,3,4 중 하나 |


### 설명

비동기 ai 피드백이 누구의 몇 라운드 피드백인지를 저장하는 테이블입니다.
비동기로 ai 피드백을 받고 난 후 그 유저의 채팅방을 생성한 후 채팅을 전송합니다.
AI유저를 미리 build하고(user.id = 1), 그 사람에게 채팅을 전송 받은것으로 취급합니다.

### 설계 근거

- 비동기로 피드백을 받고난 후 채팅방 전송까지의 쿼리가 완료되면 해당 entity를 삭제합니다.

## question_history (선택한 질문 기록)

| 컬럼명 | 타입 | 제약조건 | 설명 | 비고 |
| --- | --- | --- | --- | --- |
| id | BIGINT | NOT NULL | 질문 기록 식별번호 | PK |
| interview_id | BIGINT | NOT NULL | 면접 식별번호 | FK |
| selected_question | VARCHAR(100) | NOT NULL | 선택한 질문 | |
| selected_question_idx | INT | NOT NULL | 선택한 질문 번호 |  |
| created_at | TIMESTAMP | NOT NULL | 질문 생성 시점 |  |


### 설명

이번 면접에서 내가 선택했던 질문들을 저장하는 테이블입니다.
면접 피드백 전송 요청이 오면, 해당 entity들을 가공하여 채팅 entity로 저장합니다.

### 설계 근거

- selected_question_idx는 이 질문이 이번 면접에서 몇 번째 질문인지(Q1, Q2)를 저장

