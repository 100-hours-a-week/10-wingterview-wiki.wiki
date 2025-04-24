# API 설계

[API Google docs](https://docs.google.com/spreadsheets/d/15d3MQWMXBzjTjxSfPXU-oMp3TVfeIHx_HCXoFPW2WUQ/edit?gid=1878554884#gid=1878554884)

---

# OAuth 기반 전체 API 설계 개요 (MVP 기준)

본 문서는 MVP 1차 및 2차 범위에서 제공되는 주요 API들의 기능적 목적과 설계 근거를 정리한 것입니다.

## 1. 회원 도메인

### POST /auth/oauth/kakao - OAuth Authorization Code 전송

목적: Kakao로부터 받은 인증 코드(code)를 백엔드로 전달해 access token과 사용자 정보를 가져오기 위한 인증 시작점

설계 근거: OAuth 2.0 Authorization Code Flow 기반의 안전한 인증 설계

### POST /users - 회원 기본 정보 전송

목적: OAuth 인증을 마친 사용자에 대한 서비스용 추가 정보 등록

설계 근거: 인증과 가입 정보 분리를 통한 유연한 사용자 관리

### GET /users/seats - 자리배치도 조회

목적: 좌석 전체 상태와 본인 선택 좌석을 한 번에 조회

설계 근거: 2D 배열로 간단하게 클라이언트에서 렌더링 가능하게 설계

### GET /users/seats/{seatId} - 개별 자리 점유 여부 확인

목적: 사용자가 선택하려는 좌석의 점유 상태 실시간 확인

설계 근거: pathvariable로 직관적 식별, 그룹/라인/포지션 표현 포함

### GET /users/me - 내 정보 조회

목적: 사용자 본인의 마이페이지 정보 확인

설계 근거: 인증 기반 정보 보호 + 프론트 개인화 지원

### PUT /users/me - 내 정보 수정

목적: 회원의 자기소개/기술 스택/자리 등 수정

설계 근거: 부분 수정 허용, 토큰 기반 인증 필수, validation 강력 적용

## 2. 퀴즈 도메인

### GET /users/me/quiz-stats - 내 퀴즈 통계 조회

목적: 사용자의 누적 정답률 정보 제공

설계 근거: 유저 별 피드백 기능 제공 기반

### GET /users/me/quizzes - 퀴즈 목록 조회

목적: 전체 또는 오답 필터 기반 퀴즈 무한 스크롤 리스트 조회

설계 근거: 페이징 처리(cursor 기반) 및 응답 일관성 확보

### GET /today-quiz - 오늘의 퀴즈 조회

목적: 매일 제공되는 10개 퀴즈 또는 그 결과 조회

설계 근거: 상태에 따라 다르게 응답 제공 (quiz_ready, quiz_not_ready)

### POST /today-quiz - 오늘의 퀴즈 결과 전송

목적: 유저의 선택과 정오답 결과 서버에 저장

설계 근거: 재제출 방지 처리 포함 (already_submit)

## 3. 매칭/면접 도메인

### POST /matching/enqueue - 매칭 큐 진입

목적: 매칭 대기열 등록

설계 근거: 중복 진입(already_in_queue) 및 시간 초과(matching_queue_closed) 처리

### GET /matching/result - 매칭 결과 조회

목적: polling을 통한 실시간 결과 확인

설계 근거: 캐시 기반 렌더링을 위한 전체 데이터 전송

### GET /matching/count - 면접 대기자 수 조회

목적: 현재 매칭 대기자 수 UI 노출용

설계 근거: polling 방식으로 실시간 처리

### PUT /interview/{interviewId}/status/next - 면접 단계 진행

목적: 라운드 및 단계 전환

설계 근거: FE 동적 UI 흐름에 맞게 상태 전환 정보 제공

### GET /interview/status - 면접 상태 재조회

목적: 캐시 유실 시 FE 상태 복원

설계 근거: 재접속 시 동일한 진행 상태 복원 가능하도록 구성

### POST /interview/{interviewId}/question/create - 질문 생성

목적: 질문 선택지 요청 또는 꼬리질문 생성

설계 근거: keywords 유무에 따른 분기 처리

### POST /interview/{interviewId}/question/select - 질문 선택 전송

목적: 선택된 질문 index 서버로 전달

설계 근거: FE 사용자 선택 반영

### POST /interview/{interviewId}/feedback - 면접 피드백 전송

목적: 상대에 대한 피드백 및 점수 기록

설계 근거: 선택적 점수 및 피드백 제한 문자 수 설정

## 4. 채팅 도메인

### GET /chat/chatrooms - 채팅방 리스트 조회

목적: 전체 채팅방(기본 정보) 리스트 조회

설계 근거: infinite scroll 미적용 / chatroomId 캐싱 요청

### GET /chat/{chatroomId} - 채팅방 기본 정보 조회

목적: 채팅방 타이틀 및 참여자 정보 조회

설계 근거: 채팅 UI 헤더용 정보 제공

### GET /chat/{chatroomId}?cursor=&limit= - 채팅 리스트 조회

목적: 채팅 내역 무한 스크롤 조회

설계 근거: UUID 기반 cursor로 최신순 조회 안정성 확보

### POST /chat/{chatroomId}/send - 채팅 전송

목적: 메시지 전송 요청

설계 근거: 채팅방 종료 여부 포함

## 5. AI 도메인

### POST /voice/feedback - STT 분석 결과 전송

목적: 음성 분석 결과 서버 저장

설계 근거: 음성 파일 URI 기반 분석 결과 저장, taskId로 중복 전송 방지

# 보안 및 상태 코드 전략

204 No Content: 정상 처리지만 반환할 콘텐츠 없음

401 Unauthorized: 토큰 만료 (token_expired) 시 FE에서 로그인 유도

409 Conflict: 상태 충돌 (duplicate_account, seat_duplicate, already_submit)

410 Gone: 매칭 종료/큐 닫힘 등의 불가 상황 처리 (matching_queue_closed)

429 Too Many Requests: 버튼 더블 클릭으로 인한 중복 요청 상황 처리

500 Internal Server Error: 예외적인 서버 오류