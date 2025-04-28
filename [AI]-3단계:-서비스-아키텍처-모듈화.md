# 1. 면접 질문 생성


## 1-1. 모델 학습

![train drawio (2)](https://github.com/user-attachments/assets/899a9415-f83b-47d3-b05c-3d71e724a31c)


| 단계 | 처리 내용 |
| :--- | :--- |
| 1 | 데이터 준비 및 전처리: 도메인 질문/옹답 데이터 수집, 정제, 필드 정리 등 |
| 2 | 질문 벡터화 (KULLM 임베딩 등): 질문 문장을 벡터로 변환하여 의미 기반 검색 가능하도록 준비 |
| 3 | 벡터 DB에 백터 저장: 유사 질문 검색을 위한 Vector DB 구축 및 인덱싱 완료 |
| 4 | 모델 파인튜닝 진행: 도메인 특화 된 꼬리질문 생성을 위해 PEFT 방식으로 파인튜닝 수행 |
| 5 | Prompt 구성 밎 모델 테스트: 평가용 질문 + 유사 질문으로 Prompt 구성 후 fine-tuned 모델에 입력 |
| 6 | 응답 품질 평가 (FastAPI): 생성된 응답을 JSON으로 출력하고 유용성/적절성 등 평가 수집하고 추후 모델 업데이트 |

## 1-2. 모델 서빙

![ai 아키택처의 복사본 drawio (2)](https://github.com/user-attachments/assets/f8b6f4f3-8210-4b59-9e89-255de26d6dd6)

| 모듈 이름              | 책임                                                                 | 독립 이유                                                             |
|------------------------|----------------------------------------------------------------------|----------------------------------------------------------------------|
| **EmbeddingService**      | 입력 질문을 벡터 임베딩 모델로 변환 (KULLM 임베딩 등)                                  | 벡터 임베딩 모델 교체/추가 시 다른 모듈에 영향 없이 변경 가능                         |
| **VectorSearchService**   | 벡터DB 등에서 유사 질문 검색                                          | 검색 파라미터 튜닝, 벡터 DB 교체 및 구조 변경 시 모듈 단위 대응 가능                  |
| **PromptBuilder**         | 이전 질문 목록(`passed_question`)# AI 면접관일 경우 이전 질문은 생략 + 선택 질문 (`contents`) + 입력 키워드 (`keyword`) + 유사 질문을 조합하여 호출용 프롬프트 | 다양한 프롬프트 포맷 적용 가능, 키워드 유무/새로고침 여부 등 유연성 확보       |
| **LLMInferenceService**   | 전달 받은 프롬포트를 처리하여 꼬리 질문 1개 혹은 4개을 LLM 모델에서 생성                             | LLM 종류 변경(예: Gemma → LLaMA), 서빙 방식(vLLM, LLMStudio, HuggingFace Text Generation Inference 등) 교체시 유연하게 대응 가능 |

| 단계 | 처리 내웅 |
| :--- | :--- |
| 1 | FastAPI가 질문을 임베링 모델(KULLM 등)에 전달하고 벡터를 반환받음 |
| 2 | 벡터 DB(Chroma 등)에서 유사 질문 Top-N 검색 (cosine similarity 등) |
| 3 | PromptBuilder가 사용자 이전 질문 목록(AI 면접관일때는 제거) + 선택한 질문 + 키워드 + 유사 질문으로 프롬프트 구성|
| 4 | 구성된 Prompt를 vLLM에 전송 -> 꼬리질문 생성 응답 수신 |
| 5 | 생성된 응답을 정제하고, 예외/에러 핸들링 |
| 6 | 결과를 JSON 형태로 클라이언트애게 전송 |

**PromptBuilder**

AI 면접 대상자 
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
```

일반 면접 대상자 

```python
def build_prompt(contents: str, keyword: str, similar_questions: List[str],passed_question:List[str]) -> str:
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
```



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

![image](https://github.com/user-attachments/assets/71f508f9-114f-4835-923f-1c5713c5b21b)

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

# 3. STT 기반 면접 피드백 생성

## 3-1. 모델 학습
| 단계 | 처리 내용 |
| :--- | :--- |
| 1 | **음성 데이터 준비**: 사용자 면접 음성 파일을 수집하고, 일정 포맷(WAV, MP3 등)으로 정규화 |
| 2 | **STT 모델 전처리**: Whisper 등의 STT 모델을 사전 학습시키기 위해 데이터셋 정리 및 텍스트 전처리 수행 |
| 3 | **STT 모델 추론 테스트**: 수집된 음성 데이터에 대해 STT 모델의 초기 성능(WER, 처리 속도) 평가 |
| 4 | **LLM 피드백 데이터 생성**: STT 결과로 얻은 텍스트를 기반으로, 수작업/자동화를 통해 샘플 피드백 데이터셋 구축 |
| 5 | **LLM 파인튜닝 또는 프롬프팅 개선**: 샘플 피드백 데이터를 바탕으로 LLM에 맞춘 Prompt 최적화 또는 필요시 미세 조정(fine-tuning) 수행 |
| 6 | **통합 테스트 및 품질 평가**: 전체 파이프라인(STT → 전처리 → LLM 피드백 생성)을 연결하여 통합 테스트 및 품질(적절성, 자연스러움) 평가 |


## 3-2. 모델 서빙

![stt_llm_str](https://github.com/user-attachments/assets/de50ebb8-acec-4256-bfb6-ab3d29917b1e)

| 단계 | 처리 내용 |
| :--- | :--- |
| 1 | 음성 데이터 수신: 백엔드(BE) 서버가 사용자 면접 음성 데이터를 AWS S3에 저장 |
| 2 | FastAPI 기반 AI 서버가 S3에 저장된 음성 파일 경로를 받아 STT 모델에 전달 |
| 3 | STT 모델이 음성 파일을 전체 텍스트(txt)로 변환하여 반환 |
| 4 | 변환된 텍스트를 LLM 모델에 입력하여 면접 피드백 텍스트 생성 |
| 5 | 생성된 AI 피드백을 API Gateway를 통해 백엔드(BE) 서버로 전송 |
| 6 | 최종적으로 백엔드가 MySQL에 피드백 결과를 저장 |

## 3-3. 주요 모듈 구조 

| 모듈 이름              | 책임                                                                 | 독립 이유                                                             |
|------------------------|----------------------------------------------------------------------|----------------------------------------------------------------------|
| **STTService**            | 면접 음성 데이터를 텍스트로 변환하는 STT 추론 처리                                   | STT 엔진(Whisper → 다른 모델) 교체 시 독립 대응 가능 |
| **TextBufferService**    | STT 결과 텍스트를 일시 저장 및 가공 (필터링/클렌징 등)                               | STT 오류 보정, 전처리 규칙 변경에 대한 독립 적용 가능                     |
| **FeedbackLLMService**   | 변환된 텍스트를 기반으로 LLM을 호출하여 면접 피드백 생성                              | LLM (Gemma, Llama, 등) 튜닝 가능                     |

| 단계 | 처리 내용 |
| :--- | :--- |
| 3-0 | FastAPI 서버가 AWS S3에 저장된 음성 파일 요청 및 수신 |
| 3-1 | 수신한 음성 파일을 STT 모델(Whisper 등)에 입력하여 전체 텍스트 추출 |
| 3-2 | TextBufferService에서 텍스트 전처리 및 클렌징 (ex. 불필요한 공백 제거) |
| 3-3 | 처리된 텍스트를 FeedbackLLMService로 전달하여 피드백 생성 |
| 3-4 | 생성된 AI 피드백 텍스트를 API Gateway를 통해 BE 서버로 전송 |
| 3-5 | BE 서버가 MySQL에 피드백 결과 저장 |

**STTService**
```python
class STTService:
    def transcribe(self, audio_uri: str) -> str:
        # S3에서 오디오 파일을 받아 STT 모델로 텍스트 변환
        audio = download_from_s3(audio_uri)
        transcript = whisper_model.transcribe(audio)
        return transcript
```

**TextBufferService**

``` python
class TextBufferService:
    def clean_text(self, text: str) -> str:
        # 기본적인 클렌징: 불필요한 공백 제거, 특수문자 처리 등
        cleaned = text.replace('\n', ' ').strip()
        return cleaned
```
**FeedbackLLMService**

``` python
class FeedbackLLMService:
    def generate_feedback(self, text: str) -> str:
        prompt = f"다음 텍스트를 바탕으로 면접 피드백을 작성하세요:\n\n{text}"
        response = llm_model.generate(prompt)
        return response
```

## 3-4. 면접 피드백 프롬프팅 전략

### 프롬프트 구조 예시

```python
def build_feedback_prompt(transcribed_text: str) -> str:
    prompt = (
        "당신은 전문 AI 면접 코치입니다."
        "사용자가 제공한 면접 응답 내용을 읽고, 다음 기준에 따라 구체적인 피드백을 작성해 주세요:"
        "[면접 응답 텍스트]"
        f"{transcribed_text}"
        "[피드백 작성 기준]"
        "- **논리성**: 답변이 논리적으로 흐르는지 평가하고 개선 방향 제시"
        "- **구체성**: 추상적인 답변이 아닌 구체적 사례나 근거를 제시했는지 분석"
        "- **표현력**: 문장 구성, 어휘 선택, 발화의 명료성을 평가"
        "- **전달력**: 답변의 자신감, 설득력, 호소력을 평가"
        "- **개선점**: 위 항목별로 가장 개선이 필요한 부분에 대해 구체적인 조언 추가"
        "[요청 사항]"
        "- 각 항목마다 세부 코멘트를 2~3줄 이내로 작성해 주세요."
        "- 마지막에 '종합 피드백'을 5줄 이내로 요약해 주세요."
        "- 결과는 JSON 포맷으로 출력해 주세요."
    )
    return prompt
```
### 주요 설계 포인트

| 항목            | 설명 |
|:----------------|:--------------------------------|
| 역할 부여        | "전문 AI 면접 코치" 역할 명시 |
| 입력 데이터        | 전체 면접 텍스트(STT 변환 결과) |
| 평가 기준 명시    | 논리성, 구체성, 표현력, 전달력 항목별 피드백 요청 |
| 출력 포맷 통일   | JSON 형식으로 결과 수집 (후처리 자동화 목적) |
| 길이 제한        | 각 항목 2~3줄, 종합 요약 5줄 이내로 제한 |

<br>
1. 사용자가 응답한 음성 데이터를 백엔드가 S3에 저장 <br>
2. FastAPI 기반 AI 서버가 S3에서 음성 파일 다운로드 <br>
3. STT 모델로 전체 텍스트 변환 <br>
4. 텍스트를 전처리한 후, 면접 피드백 생성을 위한 Prompt 생성 <br>
5. LLM 모델이 피드백을 생성하여 JSON 포맷으로 반환 <br>
6. 결과를 백엔드 서버로 전달 후 DB에 저장 <br>

