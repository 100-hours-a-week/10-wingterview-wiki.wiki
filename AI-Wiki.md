# 프로젝트 이름 AI Wiki
### [서비스 바로가기](여기에_서비스_URL_삽입)  
[AI Repository](https://github.com/100-hours-a-week/10-team-matching-quiz-ai)

<br />

## 목차
> - [개발 일정](#개발-일정)  
> - [컨벤션 룰](#컨벤션-룰)  
> - [트러블 슈팅](#트러블-슈팅)  
> - [데이터 설계 및 전처리](#데이터-설계-및-전처리)  
> - [모델 구조 및 학습 방식](#모델-구조-및-학습-방식)  
> - [API 연동 및 서비스 배포](#API-연동-및-서비스-배포)  
> - [실험 관리 및 성능 평가](#실험-관리-및-성능-평가)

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

| 설정 항목 | 값 | 설명 |
|--|--|--|
| charset | utf-8 |  |
| end_of_line | lf |  |
| indent_style | space |  |
| insert_final_newline | true |  |
| trim_trailing_whitespace | true |  |
| max_line_length | 120 |  |

### 2. Python 코드 규칙

| 항목 | 규칙 |
|--|--|
| 함수명 | snake_case |
| 클래스명 | PascalCase |
| 변수명 | snake_case |
| 상수명 | UPPER_CASE |
| 들여쓰기 | 4 spaces |
| 줄 바꿈 | PEP8 기준 |
| 최대 라인 길이 | 120자 이하 |
| 임포트 순서 | 표준 라이브러리 → 서드파티 → 로컬 모듈 |
| 주석 스타일 | 한 줄은 `#`, 여러 줄은 docstring 사용 |

### 3. 커밋 메시지 컨벤션

** 커밋 메시지는 `type: message` 형식을 따릅니다. **  

**제목 규칙**
- 다음 중 하나의 스타일 사용: sentence-case, start-case, pascal-case, upper-case, lower-case  
- 제목 끝에 마침표는 사용하지 않음  
- 제목은 5자 이상, 72자 이하

| 타입 | 설명 |
|--|--|
| build | 패키지 빌드 관련 설정 |
| chore | 유지보수 작업 |
| data | 데이터 관련 변경사항 |
| docs | 문서 수정 |
| feat | 새로운 기능 추가 |
| fix | 버그 수정 |
| refactor | 리팩토링 |
| style | 포맷팅, 세미콜론 누락 등 |
| test | 테스트 코드 추가/수정 |
| train | 학습 관련 코드 변경 |
| eval | 모델 평가 관련 코드 변경 |

#### 커밋 메시지 형식