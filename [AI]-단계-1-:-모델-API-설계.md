# AI 기능

우리 서비스는 다음의 세 가지 AI 모델 기능을 기반으로 구성됩니다:

1. **면접 질문 생성**
2. **면접 복습용 퀴즈 생성**
3. **STT 기반 면접 피드백 요약**

# 1. 면접 질문 생성

## 1-1. 엔드포인트
| 기능                             | Method | Endpoint                               | 설명                                                 |
|----------------------------------|--------|----------------------------------------|------------------------------------------------------|
| 꼬리 질문 생성                    | POST   | `/interview/followup-questions`        | 서버는 user_id를 기준으로 received_question 테이블에서 가장 최근에 받은 질문 (recieved_at 기준 최신)을 자동 조회하고 클라이언트에서 전달된 keyword(선택 사항)를 함께 사용하여 꼬리 질문 4개를 생성         |
| 꼬리 질문 새로고침                | POST   | ` /interview/followup-questions/refresh`| 서버는 user_id를 기준으로 received_question 테이블에서 가장 최근에 받은 질문 (recieved_at 기준 최신)을 자동 조회하고 클라이언트에서 전달된 keyword(선택 사항)를 사용하여 기존에 생성된 꼬리 질문을 재사용하지 않고, 새롭게 4개의 질문을 생성|

## 1-2. 꼬리 질문 생성

### 요청 (Request)
- **Method**: `POST`
- **Content-Type**: `application/json`

### Body 예시
```json
{
  "user_id": 7,
  "keyword": "멀티스레딩에 대해서 더 깊고 전문적인 질문을 해줘." 
}
```

### Query Parameters
| 필드명       | 타입   | 필수 여부 | 설명                     |
|--------------|--------|-----------|--------------------------|
| user_id      | String | ✅        | 면접관 고유 ID            |
| keyword | String | ❌ |꼬리 질문 생성에 참고되는 키워드 |

### 응답 (Response)
- ✅ 200 OK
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

- ❌ 404 Not Found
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

## 1-3. 꼬리 질문 새로고침

### 요청 (Request)
- **Method**: `POST`
- **Content-Type**: `application/json`

### Body 예시
```json
{
  "user_id": 7,
  "keyword": "멀티스레딩" 
}
```

### Request Body Parameters
| 필드명         | 타입    | 필수 여부 | 설명                           |
|----------------|---------|-----------|--------------------------------|
| user_id        | Integer | ✅        | 면접관 고유 ID                |
| keyword       | String    | ❌       | 꼬리 질문 생성에 참고되는 키워드 |

### 응답 (Response)
- ✅ 200 OK
```json
{
  "message": "followup_questions_refreshed",
  "followup_questions": [
    "스레드 풀(Thread Pool)의 크기를 설계할 때 고려해야 할 요소는 무엇인가요?",
    "병렬 처리와 동시성 처리를 구분하고, 각각 멀티스레딩과 어떤 관계가 있는지 설명해주세요.",
    "락-프리(Lock-Free) 또는 워크-스틸링(Work-Stealing) 방식이 멀티스레딩 성능에 주는 영향은 무엇인가요?",
    "운영체제에서 컨텍스트 스위칭(Context Switching)이 멀티스레딩 성능에 끼치는 영향을 실제 사례와 함께 설명해보세요."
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

## 1-4. 시스템 내 역할 및 연동 구조

<p align="center">
  <img src="https://github.com/user-attachments/assets/f046f41c-6a11-4dba-9f28-7d5abe1c8101" alt="module drawio" />
</p>

| 모듈 이름 (Class/Service) | 책임 (기능 범위)                            | 독립 이유 (설계상 분리 목적)                         |
|---------------------------|--------------------------------------------|------------------------------------------------------|
| RecentQuestionFetcher | user_id 기반으로 received_question테이블에서 최신 질문을 조회 | 질문 선택/ 자동 조회 유연성 확보 |
| PromptBuilder | 최신 질문(contents) + keyword(사용자 입력, 캐쉬) 기반으로 프롬프트 템플릿 구성 | 새로고침 여부, 프롬프트 정책에 따른 유연한 템플릿 적용 가능 |
| EmbeddingService(옵션)          | 질문을 벡터로 변환 (KULLM)               | 임베딩 모델 교체 시 영향 최소화                             |
| VectorRetriever(옵션)           | Chroma DB에서 유사 질문 검색               | 검색 기반 다양성 강화. 향후 RAG 확장 시 대비        |
| LLMInferenceAPI           | 완성된 프롬프트로 꼬리 질문 4개 생성            | LLM 종류 또는 서빙 방식 변경 시 모듈 재사용 가능      |
| ModelOrchestrator (선택)  | 전체 모듈 실행 흐름 관리 및 에러 처리             | 통합 관리 및 에러 복구 전략 수립 용이                |
<br>
---
<br>

# 2. 면접 복습 퀴즈 서비스 API 명세서

## 엔드포인트

| 기능                   | Method | Endpoint                        | 설명                                       |
|------------------------|--------|----------------------------------|--------------------------------------------|
| 면접 내용 조회         | GET    | `/interview/history?user_id=123` | 특정 유저의 금일 면접 내용 리스트 조회     |
| 퀴즈 생성              | POST   | `/quiz/generate`                 | 해당 면접 내용을 기반으로 퀴즈 10문항 생성 |
| 퀴즈 정답 제출 및 확인 | POST   | `/quiz/submit`                   | 사용자 응답 채점 및 결과 반환              |

## 1. 면접 내용 조회

### 요청 (Request)
- **Method**: `GET`
- **Content-Type**: 없음 (Query 방식)

### Query Parameters
| 필드명   | 타입   | 필수 여부 | 설명             |
|----------|--------|-----------|------------------|
| user_id  | String | ✅        | 사용자 고유 식별자 |

### 응답 (Response)
- ✅ 200 OK
```json
{
  "message": "interview_history_fetched",
  "data": [
    {
      "interview_id": "iv001",
      "content": "자기소개 부탁드립니다."
    }
  ]
}
```

- ❌ 404 Not Found
```json
{
  "message": "not_found",
  "data": null
}
```

- ❌ 500 Internal Server Error
```json
{
  "message": "internal_server_error",
  "data": null
}
```

## 2. 퀴즈 생성

### 요청 (Request)
- **Method**: `POST`
- **Content-Type**: `application/json`

### Body 예시
```json
{
  "interview_id": "iv001"
}
```

### Request Body Parameters
| 필드명   | 타입   | 필수 여부 | 설명             |
|----------|--------|-----------|------------------|
| interview_id  | String | ✅        | 사용자 고유 식별자 |

### 응답 (Response)
- ✅ 200 OK
```json
{
  "message": "quiz_generated",
  "data": {
    "quiz_id": "quiz001",
    "questions": [
      {
        "question": "FastAPI의 주요 특징은 무엇인가요?",
        "options": [
          "느린 속도",
          "자동 문서화",
          "복잡한 구조",
          "낮은 성능"
        ]
      },
      ...
    ]
  }
}
```

- ❌ 400 Bad Request
```json
{
  "message": "invalid_interview_id",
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

## 3. 퀴즈 정답 제출 및 확인

### 요청 (Request)
- **Method**: `POST`  
- **Content-Type**: `application/json`

### Body 예시
```json
{
  "quiz_id": "abc123",
  "user_id": "user001",
  "answers": {
    "1": "A",
    "2": "C",
    "3": "B"
  },
  "questions": [
    {
      "question": "다음 중 FastAPI의 특징이 아닌 것은?",
      "options": [
        "빠른 속도",
        "자동 문서화",
        "Django 기반",
        "비동기 지원"
      ],
      "answer": "C",
      "explanation": "FastAPI는 Django 기반이 아닌 Starlette 기반입니다."
    }
  ]
}
```

### Request Body Parameters
| 필드명       | 타입       | 필수 여부 | 설명                                                              |
|--------------|------------|-----------|-------------------------------------------------------------------|
| quiz_id      | String     | ✅        | 퀴즈 고유 ID                                                      |
| user_id      | String     | ✅        | 사용자 고유 ID                                                    |
| answers      | Dictionary | ✅        | 사용자의 응답 (예: `"1": "A", "2": "C"`)                          |
| questions    | List       | ✅        | 각 문항의 전체 정보 (문제, 보기, 정답, 해설 포함)                |
| submitted_at | Datetime   | ❌        | 제출 시각 (입력하지 않으면 서버에서 자동 생성됨)                 |

### 응답 (Response)
- ✅ 200 OK
```json
{
  "message": "quiz_result",
  "data": {
    "score": 7,
    "total": 10,
    "feedback": [
      {
        "question": "다음 중 FastAPI의 특징이 아닌 것은?",
        "your_answer": "B",
        "correct_answer": "C",
        "explanation": "FastAPI는 Django 기반이 아닌 Starlette 기반입니다."
      },
      {
        "question": "...",
        "your_answer": "A",
        "correct_answer": "A",
        "explanation": "..."
      }
    ]
  }
}
```

- ❌ 400 Bad Request
```json
{
  "message": "invalid_format",
  "data": null
}
```

- ❌ 500 Internal Server Error
```json
{
  "message": "scoring_failed",
  "data": null
}
```

# 시스템 내 역할 및 연동 구조

이 API는 사용자의 면접 내용을 기반으로, AI 퀴즈 생성 모델과 백엔드 서버 간의 연동을 통해  
개인화된 복습 퀴즈를 자동으로 생성하고 제공하는 핵심 역할을 수행합니다.

- 사용자가 선택한 면접 내용은 먼저 프론트엔드를 통해 백엔드 서버로 전달됩니다.  
- 백엔드는 이 데이터를 AI 서버에 전달하여, 해당 내용 기반의 4지선다 객관식 퀴즈 목록(quiz_id, 문제, 보기 등)을 생성합니다.  
- 받은 퀴즈는 정답, 해설 등과 함께 필요한 구조로 가공되며,  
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
| STT 처리 요청 (BE) | POST | /stt/submit | GCS URI 기반 음성 데이터 처리 요청, callback_url 포함 |
| Webhook 응답 (AI)| POST | /stt/feedback | 처리 완료 시 BE로 피드백 결과 전송 (BE 제공 URL 사용) |
- BE에서 전달한 callback_url로 Webhook 응답을 POST로 전송

> 💡 참고: callback_url은 필수 필드이며, AI 서버는 이 URL을 기준으로 Webhook을 전송합니다. 전송 실패 시, WebhookNotifier가 재시도를 수행하며, 기본 정책은 아래와 같습니다:
- 최대 3회 재시도
- 5초 → 15초 → 30초 (exponential backoff)



## 3-2. STT 처리 요청 (BE -> AI)

상황 | 응답 코드 | 메시지
-- | -- | --
요청 필드 누락 | 400 | Invalid request payload
GCS 접근 오류 | 500 | Failed to access GCS audio file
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
  "audio_gcs_uri": "gs://your-bucket/interviews/user_abc123_iv5678_round1.wav",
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
모듈 이름 (Class/Service) | 책임 (기능 범위) | 독립 이유 (설계상 분리 목적)
-- | -- | --
TaskManager | task_id 발급 및 상태 관리 | 비동기 요청 추적 및 로깅을 위한 독립 필요
GCSHandler | GCS로부터 음성 다운로드 및 삭제 | GCP SDK 독립 사용, 추후 스토리지 교체 대응
STTModel (e.g. Whisper) | 음성 → 텍스트 변환 | 모델 교체 가능성 대비 독립화
FeedbackGenerator | 텍스트 기반 피드백 생성 (LLM 기반) | LLM Prompt 정책, 결과 다양성 확보를 위한 모듈화
WebhookNotifier | 결과 전달 및 재시도 처리 | 장애 복구 및 BE와의 decoupling 용이

### 향후 WebhookNotifier 구현 방안
- BE와 추가적인 논의 필요 

전략 | 설명
-- | --
지수 백오프 (Exponential Backoff) | 실패 시마다 일정 시간 후 재시도, 점진적으로 간격을 늘려 서버 부하 방지
Job Queue 사용 (ex: Celery, RQ) | Webhook 전송 실패를 Queue에 등록 후 retry 처리. 재시도 실패 시 DLQ(Dead Letter Queue)로 이동 가능
모니터링 + 알림 연동 | 일정 횟수 이상 실패 시 Slack, Email 등 알림 시스템 연동 (예: Sentry, Prometheus Alertmanager 등과 연결)
