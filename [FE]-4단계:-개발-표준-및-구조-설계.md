# 1. 프로젝트 기술 스택


기술 영역 | 선택한 기술 | 선택 이유 및 장점
-- | -- | --
FE 프레임워크 | `React`(v19) + `Typescript`(v.5) + `Vite`(v6) | - 동적 상호작용이 많은 CSR 위주 서비스에 최적화 <br/> - React 동시성기능 + Vite의 빠른 빌드 = 사용자경험 향상
상태 관리 | `Zustand` (v5.0.3) | - Context API 대비 불필요한 리렌더링 감소로 성능 향상 <br/>  - Redux보다 낮은 학습 곡선 + 간결한 API
스타일링 | `CSS Modules` + `SCSS` | - 스타일링 커스텀의 자유도가 높음. 스타일 컴포넌트화 <br/>  - Sass의 변수, 믹스인, 중첩 규칙 등 활용 가능
폼 관리 | `React Hook Form` (v.7.50.0) | - 불필요한 리렌더링 최소화로 성능 최적화 <br/>  - 폼 유효성 검증 & 상태 관리 편리함
Data Fetching | `Tanstack Query` (v.5.36.0) | - 서버 상태 관리 및 자동 캐싱 기능 <br/>  - 데이터 상태(로딩, 에러, 성공) 관리 간소화 

# 2. 폴더 구조

```bash
src/
├── api/               # 서버 통신 모듈
│    └── endpoints/     # API 엔드포인트 함수
│
├── components/        # 모든 컴포넌트
│    ├── ui/           # 버튼, 카드, 모달 등 기본 UI 컴포넌트
│    │    ├── Button/
│    │    │    ├── Button.tsx
│    │    │    ├── Button.module.scss
│    │    │    └── index.ts
│    │    ├── Card/
│    │    └── Modal/
│    ├── common/       # 재사용 가능한 공통 컴포넌트
│    ├── match/        # 매칭 관련 컴포넌트
│    │    ├── MatchCard/
│    │    │    ├── MatchCard.tsx
│    │    │    ├── MatchCard.module.scss
│    │    │    └── index.ts
│    │    ├── MatchFilter/
│    │    ├── AwaitingStatus/
│    │    └── ResultView/
│    ├── interview/    # 인터뷰 관련 컴포넌트
│    │    ├── InterviewSchedule/
│    │    ├── QuestionList/
│    │    ├── ProgressTimer/
│    │    └── FeedbackForm/
│    ├── quiz/         # 데일리 퀴즈 관련 컴포넌트
│    │    ├── QuizCard/
│    │    ├── QuizTimer/
│    │    └── ResultsChart/
│    ├── chatroom/     # 채팅룸 관련 컴포넌트
│    │    ├── ChatList/
│    │    ├── MessageBubble/
│    │    └── ChatInput/
│    └── mypage/       # 마이페이지 관련 컴포넌트
│         ├── ProfileCard/
│         ├── EditForm/
│         └── QuizHistory/
│
├── hooks/             # 커스텀 훅 
│    ├── useInterviewSchedule.ts
│    ├── useMatchStatus.ts
│    └── ...
│
├── pages/             # 페이지 컴포넌트 (각 라우트에 해당하는 페이지)
│    ├── HomePage/
│    │    ├── HomePage.tsx
│    │    ├── HomePage.module.scss
│    │    └── index.ts
│    ├── match/
│    │    ├── MatchAwaitingPage/
│    │    └── MatchResultPage/
│    ├── interview/
│    │    ├── InterviewAwaitingPage/
│    │    ├── InterviewProgressPage/
│    │    └── FeedbackPage/
│    ├── daily-quiz/
│    │    ├── DailyQuizPage/
│    │    └── DailyQuizResultsPage/
│    ├── chatroom/
│    │    ├── ChatroomsListPage/
│    │    └── ChatroomPage/
│    └── mypage/
│         ├── MyPage/
│         ├── MyPageEditPage/
│         └── MyQuizListPage/
│
├── stores/            # Zustand 전역 상태 관리
│    ├── userStore.ts
│    ├── matchStore.ts
│    ├── interviewStore.ts
│    └── ...
│
├── styles/            # 공통 스타일
│    ├── _variables.scss   # 색상, 폰트 등 변수 정의
│    ├── _mixins.scss      # 믹스인 정의
│    ├── _reset.scss       # 리셋 스타일
│    └── global.scss       # 전역 스타일
│
├── utils/             # 유틸리티 함수 모음
│    ├── formatDate.ts
│    ├── validateEmail.ts
│    └── ...
│
├── assets/            # 이미지, 폰트 등 정적 파일
│    ├── images/
│    └── fonts/
│
├── routes/            # 라우팅 설정
│    └── RootRoutes.tsx  # 루트 라우터 설정
│
├── types/             # 타입 정의
│    ├── api.ts        # API 응답 타입
│    ├── models.ts     # 도메인 모델 타입
│    ├── props.ts      # 컴포넌트 Props 타입
│    └── scss.d.ts     # SCSS 모듈 타입 정의
│
├── App.tsx            # 루트 컴포넌트
└── main.tsx           # 엔트리 파일
```

# 3. 라우팅 구조

```tsx
const routes: RouteObject[] = [
  {
    path: '/',
    element: <RootLayout />,
    children: [
      { index: true, element: <HomePage /> },
      
      // Match 관련 라우트
      { path: 'match/awaiting', element: <MatchAwaitingPage /> },
      { path: 'match/result', element: <MatchResultPage /> },
      
      // Interview 관련 라우트
      { path: 'interview/awaiting', element: <InterviewAwaitingPage /> },
      { path: 'interview/progress', element: <InterviewProgressPage /> },
      { path: 'interview/feedback', element: <FeedbackPage /> },
      
      // Quiz 관련 라우트
      { path: 'daily-quiz', element: <DailyQuizPage /> },
      { path: 'daily-quiz/results', element: <DailyQuizResultsPage /> },
      
      // Chatroom 관련 라우트
      { path: 'chatrooms', element: <ChatroomsListPage /> },
      { path: 'chatrooms/:id', element: <ChatroomPage /> },
      
      // MyPage 관련 라우트
      { path: 'mypage', element: <MyPage /> },
      { path: 'mypage/edit', element: <MyPageEditPage /> },
      { path: 'mypage/quiz', element: <MyQuizListPage /> },
    ]
  },
  { path: '*', element: <NotFoundPage /> }
];

export default routes;
```

# 4. 코드 컨벤션
항목 | 규칙 | 예시
-- | -- | --
컴포넌트명 | 파스칼케이스 | ProblemCard
함수, 변수명 | 카멜케이스 | getUserData
타입, 인터페이스명 | 파스칼케이스 + 접미어 | UserProps, ProblemCardType
인터페이스 | 파스칼케이스 + I 접두어 | IUserData
상수 | 대문자 + 스네이크케이스 | MAX_RETRY_COUNT
이벤트 핸들러 | handle + 이벤트명 | handleClick, handleSubmit


<h1>5. Git 브랜치 전략</h1>

브랜치 | 역할 | 예시
-- | -- | --
main | 배포용 브랜치 (stable) | -
develop | 개발 통합 브랜치 (default base) | -
feature/[domain]-[task] | 기능 개발 브랜치 | feature/interview-feedback
bugfix/[domain]-[task] | 버그 수정 브랜치 | bugfix/match-timer
hotfix/[urgent] | 긴급 수정 브랜치 | hotfix/login-error


<h1>7. PR 템플릿</h1>
<pre><code class="language-markdown">## 작업 내용
- 어떤 작업을 했는지 간단히 요약

## 작업 방식
- 주요 로직, 선택한 방법, 고려한 점 설명

## 참고사항
- 이슈 번호
- 추가로 논의할 내용 
</code></pre>
<h1>8. 프로젝트 개발 환경 설정</h1>
<h3>프로젝트 초기화</h3>
<pre><code class="language-bash"># Vite로 프로젝트 생성
npm create vite@latest my-app -- --template react-ts
cd my-app

# 필요한 패키지 설치
npm install react-router-dom zustand @tanstack/react-query axios react-hook-form sass

# 개발 의존성 설치
npm install -D eslint eslint-plugin-react @typescript-eslint/eslint-plugin @typescript-eslint/parser prettier eslint-plugin-prettier eslint-config-prettier vite-tsconfig-paths
</code></pre>
<h3>Vite 설정 (vite.config.ts)</h3>
<pre><code class="language-tsx">import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [react(), tsconfigPaths()],
  server: {
    port: 5173,
    open: true
  },
  css: {
    modules: {
      localsConvention: 'camelCase',
      generateScopedName: '[name]__[local]___[hash:base64:5]'
    }
  }
});
</code></pre>
<h3>TypeScript 설정 (tsconfig.json)</h3>
<pre><code class="language-json">{
  &quot;compilerOptions&quot;: {
    &quot;target&quot;: &quot;ES2020&quot;,
    &quot;useDefineForClassFields&quot;: true,
    &quot;lib&quot;: [&quot;ES2020&quot;, &quot;DOM&quot;, &quot;DOM.Iterable&quot;],
    &quot;module&quot;: &quot;ESNext&quot;,
    &quot;skipLibCheck&quot;: true,
    &quot;moduleResolution&quot;: &quot;bundler&quot;,
    &quot;allowImportingTsExtensions&quot;: true,
    &quot;resolveJsonModule&quot;: true,
    &quot;isolatedModules&quot;: true,
    &quot;noEmit&quot;: true,
    &quot;jsx&quot;: &quot;react-jsx&quot;,
    &quot;strict&quot;: true,
    &quot;noUnusedLocals&quot;: true,
    &quot;noUnusedParameters&quot;: true,
    &quot;noFallthroughCasesInSwitch&quot;: true,
    &quot;baseUrl&quot;: &quot;.&quot;,
    &quot;paths&quot;: {
      &quot;@/*&quot;: [&quot;src/*&quot;]
    }
  },
  &quot;include&quot;: [&quot;src&quot;],
  &quot;references&quot;: [{ &quot;path&quot;: &quot;./tsconfig.node.json&quot; }]
}
</code></pre>
<h3>CSS Modules 타입 정의 (src/types/scss.d.ts)</h3>
<pre><code class="language-tsx">declare module '*.module.scss' {
  const classes: { [key: string]: string };
  export default classes;
}
</code></pre>
<h3>환경 변수 설정 (.env.development)</h3>
<pre><code class="language-bash">VITE_API_URL=http://localhost:3000/api
</code></pre>
<h3>Tanstack Query 설정 (src/main.tsx)</h3>
<pre><code class="language-tsx">import React from 'react';
import ReactDOM from 'react-dom/client';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import App from './App';
import './styles/global.scss';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5, // 5분
      retry: 1,
      refetchOnWindowFocus: false
    }
  }
});

ReactDOM.createRoot(document.getElementById('root')!).render(
  &lt;React.StrictMode&gt;
    &lt;QueryClientProvider client={queryClient}&gt;
      &lt;App /&gt;
    &lt;/QueryClientProvider&gt;
  &lt;/React.StrictMode&gt;
);
</code></pre>
<!-- notionvc: 48a4dc35-ac78-4669-a04d-e7d8c7bf1b3c -->