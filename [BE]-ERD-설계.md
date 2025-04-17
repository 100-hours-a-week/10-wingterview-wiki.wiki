[ERD 설계 링크](https://www.erdcloud.com/d/NfNDvTk89GY5fZv4x)
<br/>
<img width="963" alt="스크린샷 2025-04-17 오후 1 34 18" src="https://github.com/user-attachments/assets/0a044c95-436c-45bf-80c6-7922f7758d8f" />
<br/>
[노션 링크](https://www.notion.so/KTB-2-1c66165de84080258a80f6b36bcc84d8?p=1d86165de8408015bc69ebe8e18d6332&pm=s)

# Table 구조
## user (회원)
| 컬럼명              | 타입           | 제약조건     | 설명                     | 비고 |
|-------------------|----------------|--------------|--------------------------|--------------------------------|
| id                | BIGINT         | NOT NULL     | 유저 식별번호 (PK)         | UUID |
| provider          | VARCHAR(20)    | NOT NULL     | Oauth 주체 (ex. kakao, google 등) |Enum으로 관리(KAKAO, GOOGLE 등)|
| provider_id       | BIGINT         | NOT NULL     | Oauth 제공자 식별번호 (유저별 고유) |Unique|
| name              | VARCHAR(10)    | NOT NULL     | 유저 이름                  |2~10자, 한글만 허용|
| nickname          | VARCHAR(50)    | NOT NULL     | 닉네임                    |최소 5자 최대 50자|
| seat              | INT            | NOT NULL     | 자리 위치 좌표              |9 * 18 위치정보를 1~162로 매칭함|
| profile_image_key | VARCHAR(255)   | NULL         | 프로필 사진 S3 Key        |s3 key를 저장|
| curriculum        | VARCHAR(5)     | NOT NULL     | 교육 과정 코드 (예: FE, BE 등) |풀스택, 인공지능, 클라우드 중 하나|
| created_at        | TIMESTAMP      | NOT NULL     | 유저 생성일시              ||
| modified_at       | TIMESTAMP      | NOT NULL     | 유저 정보 마지막 수정일시     ||
## job_interest (희망 직무)
| 컬럼명              | 타입           | 제약조건     | 설명                     | 비고 |
|-------------------|----------------|--------------|--------------------------|--------------------------------|
| id                | BIGINT         | NOT NULL     | 유저 식별번호 (PK)         | UUID |
| provider          | VARCHAR(20)    | NOT NULL     | Oauth 주체 (ex. kakao, google 등) |Enum으로 관리(KAKAO, GOOGLE 등)|
| provider_id       | BIGINT         | NOT NULL     | Oauth 제공자 식별번호 (유저별 고유) |Unique|
| name              | VARCHAR(10)    | NOT NULL     | 유저 이름                  |2~10자, 한글만 허용|
| nickname          | VARCHAR(50)    | NOT NULL     | 닉네임                    |최소 5자 최대 50자|
| seat              | INT            | NOT NULL     | 자리 위치 좌표              |9 * 18 위치정보를 1~162로 매칭함|
| profile_image_key | VARCHAR(255)   | NULL         | 프로필 사진 S3 Key        |s3 key를 저장|
| curriculum        | VARCHAR(5)     | NOT NULL     | 교육 과정 코드 (예: FE, BE 등) |풀스택, 인공지능, 클라우드 중 하나|
| created_at        | TIMESTAMP      | NOT NULL     | 유저 생성일시              ||
| modified_at       | TIMESTAMP      | NOT NULL     | 유저 정보 마지막 수정일시     ||
## user_job_interest (회원 희망 직무)
## tech_stack (기술 스택)
## user_tech_stack (회원 기술 스택)
## main_question (메인 질문)
## user_main_question (회원 메인 질문)
## quiz_statistics (퀴즈 통계)
## today_quiz_statistics (오늘의 퀴즈 통계)
## interview_statistics (면접 통계)
## received_question (받은 질문 목록)
## chatroom (채팅방)
## chat (채팅)
## user_chatroom (회원 채팅방)
## solved_quiz (푼 퀴즈)
## today_quiz (오늘의 퀴즈)
## matching_participant (매칭 대기자)
## interview (면접)