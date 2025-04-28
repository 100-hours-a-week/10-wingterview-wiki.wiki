# AI 기능

우리 서비스는 다음의 세 가지 AI 모델 기능을 기반으로 구성됩니다:

1. **면접 질문 생성**
2. **면접 복습용 퀴즈 생성**
3. **STT 기반 면접 피드백 요약**

# 1. 면접 질문 생성

## 1-1. 엔드포인트
| 기능                             | Method | Endpoint                               | 설명                                                 |
|----------------------------------|--------|----------------------------------------|------------------------------------------------------|
| 꼬리 질문 생성                    | POST   | `/interview/followup-questions`        | interview_id에 해당하는 면접에서 선택한 질문(selected_question과 해당하는 키워드(keyword)를 기반으로 꼬리 질문 4개를 생성하여, 새로운 질문 세트로 question_options 테이블에 저장합니다.(해당 면접자의 user_id를 기준으로 user 테이블을 조회해AI 면접자인 경우에는 질문 1개만 생성하고, 일반 사용자일 경우 4개 질문을 생성)      |
| 꼬리 질문 새로고침                | POST   | ` /interview/followup-questions/refresh`| interview_id에 해당하는 면접에서 선택한 질문(selected_question과 해당하는 키워드(keyword)를 기반으로,면접 내에서 이전에 사용된 질문 세트와 중복되지 않는 새로운 꼬리 질문 4개를 생성하여 question_options 테이블에 저장합니다.(해당 면접자의 user_id를 기준으로 user 테이블을 조회해AI 면접자인 경우에는 질문 1개만 생성하고, 일반 사용자일 경우 4개 질문을 생성) |

## 1-2. 꼬리 질문 생성

### 요청 (Request)
- **Method**: `POST`
- **Content-Type**: `application/json`

### Body 예시
```json
{
  "interview_id": 7,
  "selected_question": "멀티스레딩이란 무엇인가요?", 
  "keyword" : "동기화에 대해 더 자세히 질문해주세요."
}
```

### Query Parameters
| 필드명       | 타입   | 필수 여부 | 설명                     |
|--------------|--------|-----------|--------------------------|
| interview_id      | Integer | ✅        | 면접 고유 ID            |
| selected_question      | String | ✅        | 선택한 질문
| keyword      | String | ✅        | 클라이언트가 입력한 keyword(빈 문자열 또는 null 허용)            |

### 응답 (Response)
- ✅ 200 OK(일반 면접대상자 일때)
```json
{
  "message": "followup_questions_generated",
  "followup_questions": [
    "멀티스레딩 환경에서 발생할 수 있는 데드락(Deadlock)을 방지하기 위한 전략은 무엇인가요?",
    "멀티스레드 프로그래밍에서 메모리 일관성(Memory Consistency Model)은 어떻게 보장되나요?",
    "자바나 C++11에서 volatile 키워드가 멀티스레딩에 미치는 영향에 대해 설명해주세요.",
    "멀티스레딩과 멀티프로세싱을 선택할 때 고려해야 하는 캐시 계층 구조의 차이는 무엇인가요?"
  ]
}
```
- ✅ 200 OK(AI 면접 대상자때)
```json
{
  "message": "ai_interviewer_followup_question_generated",
  "followup_questions": [
    "LLM이 선택한 대표 꼬리 질문 1개"
  ]
}
```

- ❌ 400 Bad Request
```json
{
  "message": "invalid_request",
  "error": "Missing required field: interview_id",
  "followup_questions": null
}
```

- ❌ 500 Internal Server Error
```json
{
  "message": "internal_server_error",
  "error": "An unexpected error occurred while generating questions. Please try again later.",
  "followup_questions": null
}
```

---

## 1-3. 꼬리 질문 새로고침

### 요청 (Request)
- **Method**: `POST`
- **Content-Type**: `application/json`

### Body 예시
```json
{
  "interview_id": 7,
  "selected_question": "멀티스레딩이란 무엇인가요?", 
  "keyword" : "동기화에 대해 더 자세히 질문해주세요."
}
```

### Query Parameters
| 필드명       | 타입   | 필수 여부 | 설명                     |
|--------------|--------|-----------|--------------------------|
| interview_id      | Integer | ✅        | 면접 고유 ID            |
| selected_question      | String | ✅        | 선택한 질문
| keyword      | String | ✅        | 클라이언트가 입력한 keyword(빈 문자열 또는 null 허용)            |

### 응답 (Response)
- ✅ 200 OK(일반 면접대상자 일때)
```json
{
  "message": "followup_questions_refreshed",
  "followup_questions": [
    "멀티스레딩에서 동기화를 과도하게 사용할 경우 어떤 부작용이 발생할 수 있나요?",
    "Critical Section을 안전하게 다루기 위해 고려해야 할 요소는 무엇인가요?",
    "멀티스레딩 환경에서의 세마포어(semaphore)와 뮤텍스(mutex)의 차이점은 무엇인가요?",
    "동기화가 멀티코어 시스템에서의 캐시 일관성 유지에 어떤 영향을 주나요?"
  ]
}
```

```
- ✅ 200 OK(AI 면접 대상자때)
```json
{
  "message": "ai_interviewer_followup_question_generated",
  "followup_questions": [
    "LLM이 선택한 대표 꼬리 질문 1개"
  ]
}
```

- ❌ 400 Bad Request
```json
{
  "message": "invalid_request",
  "error": "Missing required field: user_id",
  "followup_questions": null
}
```

- ❌ 500 Internal Server Error
```json
{
  "message": "internal_server_error",
  "error": "An unexpected error occurred while generating questions. Please try again later.",
  "followup_questions": null
}
```

--- 
## 1-4. API 요청 구조도

```mermaid
sequenceDiagram
    participant 사용자 as 사용자 (브라우저)
    participant 프론트 as 프론트엔드
    participant 백엔드 as 백엔드 서버
    participant AI서버 as AI 서버 (FastAPI)
    participant LLM as vLLM 엔진 (LLM 모델)
    사용자->>프론트: 선택 질문 클릭 + 키워드 입력
    프론트->>백엔드: HTTP 요청 (interview_id + selected_question + keyword)
    백엔드->>백엔드: OAuthKey로 면접자 user 정보 조회
    백엔드->>백엔드: user 테이블에서 is_ai_interviewee 확인
    백엔드->>백엔드: 기존 question_options 조회 (is_passed = true)
    백엔드->>백엔드: 이전 질문 목록 추출
    백엔드->>백엔드: selected_question, keyword 저장
    alt AI 면접자인 경우
        백엔드->>AI서버: interview_id + selected_question + keyword 전송
        AI서버->>AI서버: 프롬프트 구성
        AI서버->>LLM: 프롬프트 기반 LLM 호출
    else 일반 면접자인 경우
        백엔드->>AI서버: 이전 질문 목록 + interview_id + selected_question + keyword 전송
        AI서버->>AI서버: 프롬프트 구성
        AI서버->>LLM: 프롬프트 기반 LLM 호출
    end
    LLM-->>AI서버: 꼬리질문 생성 응답 (1개 또는 4개)
    AI서버-->>백엔드: 생성된 질문 응답 (1개 또는 4개)
    백엔드->>백엔드: question_options 저장 (is_passed=false)
    백엔드->>백엔드: 이전 질문 세트 is_passed=true 처리
    백엔드-->>프론트: 질문 1개 또는 4개 응답
    프론트-->>사용자: UI에 질문 1개 또는 4개 표시

```

---
<br>

# 2. 면접 복습 퀴즈 생성

## 2-1. 엔드포인트

| 기능                   | Method | Endpoint                        | 설명                                       |
|------------------------|--------|----------------------------------|--------------------------------------------|
| 퀴즈 생성              | POST   | `/quiz/generate`                 | 현재 시점까지의 모든 면접 내용을 기반으로 퀴즈 10문항 생성 |


## 2-2. 퀴즈 생성

### 요청 (Request)
- **Method**: `POST`
- **Content-Type**: `application/json`

### Body 예시
```json
{
  "user_id": "user001",
  "question_history_list": [
    "FastAPI는 어떤 프레임워크인가요?",
    "비동기 처리는 언제 사용하는 것이 효과적인가요?",
    "REST API와 GraphQL의 차이점을 설명해주세요."
    ...
  ]
}
```

### Request Body Parameters
| 필드명   | 타입   | 필수 여부 | 설명             |
|----------|--------|-----------|------------------|
| user_id  | String | ✅        | 사용자 고유 식별자 |
| question_history_list  | String list(List[str]) | ✅        | 현재 시점까지의 모든 면접 질문 내용 |

### 응답 (Response)
- ✅ 200 OK
```json
{
  "message": "quiz_generated",
  "data": {
    "user_id" : "user001",
    "questions": [
      {
        "question": "FastAPI의 주요 특징은 무엇인가요?",
        "options": [
          "느린 속도",
          "자동 문서화",
          "복잡한 구조",
          "낮은 성능"
        ],
        "answer_index": 2,
        "explanation": "FastAPI는 자동 문서화 기능을 지원합니다."
      },
      // ... 총 10문항
    ]
  }
}
```

- ❌ 400 Bad Request
```json
{
  "message": "invalid_request",
  "data": null
}
```

- ❌ 500 Internal Server Error
```json
{ 
  "message": "generation_failed", 
  "data": null 
}
```

## 2-3 시스템 내 역할 및 연동 구조

### 시스템 내 모듈 역할 및 설계 이유

| 모듈 이름 (Class/Service) | 책임 (기능 범위) | 독립 이유 (설계상 분리 목적) |
|---------------------------|------------------|-------------------------------|
| `RecentQuestionFetcher` | `user_id` 기반으로 `received_question` 테이블에서 최신 질문을 조회 | 질문 선택/자동 조회의 유연성 확보. 사용자별 맞춤 질문 전략 대응 가능 |
| `PromptBuilder` | 최신 질문(`contents`) + `keyword`(사용자 입력 or 캐시) 기반으로 프롬프트 템플릿 구성 | 프롬프트 정책 변경 시 유연한 대응 가능. 새로고침, 조건부 포맷 적용에 최적화됨 |
| `EmbeddingService` *(옵션)* | 질문을 벡터로 변환 (예: KULLM 기반 임베딩 모델 활용) | 임베딩 방식 변경 시 다른 모듈 영향 최소화. 서빙 환경 독립성 유지 가능 |
| `VectorRetriever` *(옵션)* | `ChromaDB` 등에서 유사 질문 검색 | 질문 다양성 확보. 향후 RAG 확장 또는 사용자 맞춤화 기능 개발에 대비 가능 |
| `LLMInferenceAPI` | 완성된 프롬프트를 기반으로 GPT 모델에 요청, 꼬리 질문 또는 퀴즈 항목 생성 | 모델 교체(OpenAI, KoAlpaca 등)나 서빙 방식 변경 시에도 재사용성 높음 |
| `ModelOrchestrator` *(선택)* | 전체 모듈 실행 흐름 제어 및 예외 처리 | 모듈 간 흐름 제어 및 실패 복구 전략 수립에 효과적. 유지보수 및 통합 테스트 유리 |

이 API는 사용자의 면접 내용을 기반으로, AI 퀴즈 생성 모델과 백엔드 서버 간의 연동을 통해  
개인화된 복습 퀴즈를 자동으로 생성하고 제공하는 핵심 역할을 수행합니다.

- 사용자가 선택한 면접 내용은 먼저 프론트엔드를 통해 백엔드 서버로 전달됩니다.  
- 백엔드는 이 데이터를 AI 서버에 전달하여, 현재 시점까지의 모든 면접 내용 기반의 4지선다 객관식 퀴즈 목록(quiz_id, 문제, 보기 등)을 생성합니다.  
- 받은 퀴즈는 정답, 해설 등과 함께 필요한 구조로 가공됩니다.  
- 최종적으로 프론트엔드를 통해 사용자에게 제공됩니다.

이처럼 본 API는 AI 모델과 서비스 로직을 연결하는 중간 허브 역할을 하며,  
채점, 피드백, 로그 저장, 결과 분석 등 다양한 후속 기능의 진입점으로도 활용됩니다.
또한 사용자가 퀴즈를 제출하면 백엔드가 채점을 수행하고,  
정답/오답 피드백 및 점수를 계산하여 프론트엔드로 반환합니다.


---

# 3. STT 및 피드백 생성

## 3-1. 엔드포인트

| 기능 | Method | Endpoint | 설명 |
|------|--------|----------|------|
| STT 처리 요청 (BE) | POST | /stt/submit | AWS S3 URI 기반 음성 데이터 처리 요청, callback_url 포함 |
| Webhook 응답 (AI)| POST | /stt/feedback | 처리 완료 시 BE로 피드백 결과 전송 (BE 제공 URL 사용) |

- BE에서 전달한 callback_url로 Webhook 응답을 POST로 전송

> 💡 참고: callback_url은 필수 필드이며, AI 서버는 이 URL을 기준으로 Webhook을 전송합니다.  <br> 
>  &emsp; 전송 실패 시, WebhookNotifier가 재시도를 수행합니다.
> - 최대 3회 재시도
> - 5초 → 15초 → 30초 (exponential backoff)



## 3-2. STT 처리 요청 (BE -> AI)

상황 | 응답 코드 | 메시지
-- | -- | --
요청 필드 누락 | 400 | Invalid request payload
GCS 접근 오류 | 500 | Failed to access AWS bucket audio file
STT 실패 | 500 | STT engine error
피드백 생성 실패 | 500 | LLM generation error
Webhook 응답 실패 | 502 | Callback server error


### 요청(Request)
- **Method: POST**  
- **Content-Type: application/json**

### Body 예시:
```json
{
  "task_id": "task-xyz-001",
  "audio_gcs_uri": "gs://your-bucket/interviews/user_abc123_iv5678_round1.wav",
  "callback_url": "https://your-backend.com/api/stt/feedback"
}
```
### 응답 (Response)
- ✅ 202 ACCEPTED

- ❌ 400 Bad Request
```json
{
  "message": "invalid_request",
  "error": "Missing required field: user_id",
}
```

- ❌ 500 Internal Server Error
```json
{
  "task_id": "task-xyz-001",
  "message": "internal_server_error",
  "error": "Failed to access GCS audio file or STT processing failed.",
}
```

## 3-3. Webhook 응답 (AI -> BE)
### 요청 (Request)
- **Method: POST**
- **URL: BE가 제공한 callback_url**

### Body 예시:
```json
{
  "task_id": "task-xyz-001",
  "audio_uri": "gs://your-bucket/interviews/user_abc123_iv5678_round1.wav",
  "feedback": {
    "transcription": "안녕하세요. 저는 ~ ... (300자)",
  },
  "status": "completed"
}

```
### 응답 (Response)
- ✅ 204 NO CONTENT

- ❌ 400 Bad Request
```json
{
  "message": "invalid_callback_request",
  "error": "Invalid feedback format or missing field"
}
```

- ❌ 500 Internal Server Error
```json
{
  "message": "internal_server_error"
}
```

## 3-4 시스템 내 역할 및 연동구조
### API 요청 구조도


### 모듈화 방안
모듈 이름 (Class/Service) | 책임 (기능 범위) | 독립 이유 (설계상 분리 목적)
-- | -- | --
TaskManager | task_id 발급 및 상태 관리 | 비동기 요청 추적 및 로깅을 위한 독립 필요
GCSHandler | GCS로부터 음성 다운로드 및 삭제 | GCP SDK 독립 사용, 추후 스토리지 교체 대응
STTModel (e.g. Whisper) | 음성 → 텍스트 변환 | 모델 교체 가능성 대비 독립화
FeedbackGenerator | 텍스트 기반 피드백 생성 (LLM 기반) | LLM Prompt 정책, 결과 다양성 확보를 위한 모듈화
WebhookNotifier | 결과 전달 및 재시도 처리 | 장애 복구 및 BE와의 decoupling 용이

### 향후 WebhookNotifier 구현 방안
- BE와 추가적인 논의 필요 (개발 중 갱신 예정)

전략 | 설명
-- | --
지수 백오프 (Exponential Backoff) | 실패 시마다 일정 시간 후 재시도, 점진적으로 간격을 늘려 서버 부하 방지
Job Queue 사용 (ex: Celery, RQ) | Webhook 전송 실패를 Queue에 등록 후 retry 처리. 재시도 실패 시 DLQ(Dead Letter Queue)로 이동 가능
모니터링 + 알림 연동 | 일정 횟수 이상 실패 시 Slack, Email 등 알림 시스템 연동 (예: Sentry, Prometheus Alertmanager 등과 연결)
