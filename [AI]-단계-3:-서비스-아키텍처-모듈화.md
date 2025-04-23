# 1. 면접 질문 생성

## 1-1. 모델 학습

![train drawio (1)](https://github.com/user-attachments/assets/7f18ea0b-f110-4e9f-9ea4-60c6599ddb05)

| 단계 | 처리 내용 |
| :--- | :--- |
| 1 | 데이터 준비 및 전처리: 도메인 질문/옹답 데이터 수집, 정제, 필드 정리 등 |
| 2 | 질문 벡터화 (KULLM 임베딩): 질문 문장을 벡터로 변환하여 의미 기반 검색 가능하도록 준비 |
| 3 | Chroma에 백터 저장: 유사 질문 검색을 위한 Vector DB 구축 및 인덱싱 완료 |
| 4 | gemma3:1b + LoRA 파인튜닝 진행: 도메인 특화 된 꼬리질문 생성을 위해 PEFT 방식으로 파인튜닝 수행 |
| 5 | Prompt 구성 밎 모델 테스트: 평가용 질문 + 유사 질문으로 Prompt 구성 후 fine-tuned 모델에 입력 |
| 6 | 응답 품질 평가 (FastAPI): 생성된 응답을 JSON으로 출력하고 유용성/적절성 등 평가 수집하고 추후 모델 업데이트 |

## 1-2. 모델 서빙

<p align="center">
  <img src="https://github.com/user-attachments/assets/4a94f068-1ab3-4fb5-aea1-da6917e1e809" alt="module drawio" />
</p>

```python
def build_prompt(contents: str, keyword: str, similar_questions: List[str]) -> str:
    joined_similars = "\n".join(f"- {q}" for q in similar_questions)
    return f"""당신은 면접관입니다. 아래 정보를 바탕으로 문맥에 맞는 꼬리질문 4개를 생성해 주세요.

[메인 질문]
{contents}  # 선택 질문, 사용자가 입력한 키워드, 이전 질문 목록

[사용자 키워드]
{keyword}  # 사용자가 입력한 키워(nullable)

[이전 질문 목록]
{passed_question}  # 사용자가 입력한 키워드(nullable)

[유사 질문 목록]
{joined_similars}  # Chroma 벡터 DB에서 검색된 유사 질문들

[요청 사항]
위 정보를 참고하여 실제 면접 상황에서 활용할 수 있는 꼬리 질문 4개를 생성하고, JSON 배열 형식으로 출력해주세요.
"""

```python
def build_prompt(contents: str, keyword: str, similar_questions: List[str]) -> str:
    joined_similars = "\n".join(f"- {q}" for q in similar_questions)
    return f"""당신은 AI 면접관입니다. 아래 정보를 바탕으로 문맥에 맞는 대표적인 꼬리 질문 1개를 생성해 주세요.

[메인 질문]
{contents}  # 사용작가 선택한 질문 

[사용자 키워드]
{keyword}  # 사용자가 입력한 키워드(nullable)

[유사 질문 목록]
{joined_similars}  # Chroma 벡터 DB에서 검색된 유사 질문들

[요청 사항]
위 정보를 참고하여 실제 면접 상황에서 활용할 수 있는 대표적인 꼬리 질문 1개를 생성하고, JSON 배열 형식으로 출력해주세요.
"""

""" 
```

| 단계 | 처리 내웅 |
| :--- | :--- |
| 1 | 사용자 입력간 유효성 검사 (길이 제한 등) |
| 2 | FastAPI가 질문을 임베링 모델(KULLM)에 전달하고 벡터를 반환받음 |
| 3 | 벡터 DB(Chroma)에서 유사 질문 Top-N 검색 (cosine similarity 등) |
| 4 | PromptBuilder가 사용자 이전 질문 + 키워드 + 유사 질문으로 프롬프트 구성|
| 5 | 구성된 Prompt를 vLLM에 전송 -> 꼬리질문 생성 응답 수신 |
| 6 | 생성된 응답을 정제하고, 예외/에러 핸들링 |
| 7 | 결과를 JSON 형태로 클라이언트애게 전송 |

### 1-3. 사용 모듈 및 구조도

<p align="center">
  <img src="https://github.com/user-attachments/assets/f046f41c-6a11-4dba-9f28-7d5abe1c8101" alt="module drawio" />
</p>

| 모듈 이름              | 책임                                                                 | 독립 이유                                                             |
|------------------------|----------------------------------------------------------------------|----------------------------------------------------------------------|
| **RecentQuestionFetcher** | `user_id` 기반으로 `received_question` 테이블에서 최신 질문 조회                 | 질문 선택/자동 조회 로직과 UI 연동 로직 분리, 재사용성 확보                          |
| **PromptBuilder**         | 최신 질문 (`contents`) + 입력 키워드 (`keyword`) + 유사 질문을 조합하여 Prompt 구성 | 다양한 프롬프트 포맷 적용 가능, 키워드 유무/새로고침 여부 등 정책 대응 유연성 확보       |
| **EmbeddingService**      | 입력 질문을 벡터로 변환 (예: KULLM 임베딩)                                  | 벡터 임베딩 모델 교체/추가 시 다른 모듈에 영향 없이 변경 가능                         |
| **VectorSearchService**   | Chroma DB 등에서 유사 질문 검색                                          | 검색 파라미터 튜닝, 벡터 DB 교체 및 구조 변경 시 모듈 단위 대응 가능                  |
| **LLMInferenceService**   | 완성된 프롬프트를 LLM에 전달하고 꼬리 질문 4개 생성                             | LLM 종류 변경(예: Gemma → LLaMA), 서빙 방식 전환(vLLM, Ollama 등)에 유연 대응 가능    |
| **FeedbackCollector**     | 생성된 질문의 평가 결과 저장 및 사용자 피드백 수집                             | 성능 개선 루프 분리, 품질 모니터링 및 사용자 기반 학습 재활용 목적                    |
| **ModelOrchestrator** *(선택)* | 전체 모듈 실행 흐름 제어 및 예외 처리                                     | 에러 복구 전략 및 전체 모듈 관리 용이. 추후 다중 요청 분기 처리 등 확장성 고려 가능     |

# 2. 퀴즈 생성

## 모델 학습(퀴즈 생성)

### 1. 면접 복습 퀴즈 생성 서비스

- 모델 학습

| 단계 | 처리 내용 |
|------|-----------|
| 1 | 데이터 준비 및 전처리: 면접 질문-답변 데이터 수집, 정제, 역할 태깅(면접관/지원자 구분) 등 |
| 2 | 질문 응답 구조 파악 및 문제 포맷 변환: 주관식 → 객관식 전환 룰 정의 및 정답 설정 |
| 3 | 예시 기반 Prompt 설계: 기존 퀴즈 스타일을 참고한 few-shot prompt 구성 |
| 4 | `google/gemma-2-2b-it + LoRA` 파인튜닝: 퀴즈 스타일 및 해설 생성에 특화되도록 PEFT 방식으로 조정 |
| 5 | Prompt 입력 및 생성 테스트: 다양한 면접 유형으로 자동 퀴즈 생성 성능 검증 |
| 6 | 정답/해설 적절성 평가 수집 (FastAPI): 사용자 정답률 및 피드백 기반 평가 데이터 저장 |

## 모델 서빙(퀴즈 생성)

```python
def build_quiz_prompt(interview_content: str) -> str:
    return f"""당신은 면접 내용을 바탕으로 객관식 퀴즈를 만드는 AI입니다.  
면접 문장을 읽고, 이 내용을 기반으로 4지선다 객관식 퀴즈 1문제를 생성하세요.  
형식: 문제 → 보기 (A~D) → 정답 → 해설

[면접 내용]
{interview_content}
```

- 퀴즈 생성 처리 단계

| 단계 | 처리 내용 |
|------|-----------|
| 1 | 프론트에서 `interview_id`를 받아 유효성 검사 수행 |
| 2 | 해당 면접 내용을 DB 또는 API에서 조회 |
| 3 | Prompt 템플릿에 면접 내용을 삽입 |
| 4 | Prompt를 LLM (google/gemma-2-2b-it)으로 전달 |
| 5 | 모델이 퀴즈(문제, 보기, 정답, 해설 포함)를 생성 |
| 6 | 출력 결과를 JSON 포맷으로 정제 |
| 7 | 오류 발생 시 fallback 처리 또는 재시도 |
| 8 | 퀴즈 데이터 DB 저장 및 사용자에게 응답 전송 |

- 사용 모듈 및 구조도

| 모듈 이름 | 책임 | 독립 이유 |
|-----------|------|-----------|
| `InterviewFetcher` | 면접 내용을 `interview_id`로 조회 | DB/API 변경 시 영향 최소화 |
| `PromptBuilder` | 면접 내용을 Prompt로 구성 | 다양한 포맷 실험 및 템플릿 관리 |
| `QuizLLMService` | LLM 호출 및 퀴즈 생성 | 모델 교체(Gemma → Mistral 등)에 유연 |
| `QuizFormatter` | 모델 출력을 구조화된 JSON으로 정제 | 보기/정답/해설 파싱 |
| `FeedbackLogger` | 사용자 응답 및 성능 피드백 저장 | 평가 기반 성능 개선 루프 구성 가능 |

- 기술 스택 요약

**LLM**: google/gemma-2-2b-it + LoRA (PEFT)
**Prompt 방식**: Few-shot 기반 문제 생성 템플릿
**벡터 저장소**: 없음 (RAG 미사용)
**평가 구조**: FastAPI 기반 JSON 피드백 수집
**활용 목적**: 사용자 면접 질문 맞춤 퀴즈 제공 및 피드백 기반 향상

> ☑️ 이 서비스는 사용자 면접 내용을 기반으로, 학습에 필요한 복습 퀴즈를 자동으로 생성하고,  
> 선택지/정답/해설을 포함한 구조화된 결과를 통해 실시간 피드백을 제공하는 AI 기반 서비스입니다.

# 3. STT 피드백 요약

## 모델 학습(STT기반 피드백 생성)


## 모델 서빙(STT기반 피드백 생성)

