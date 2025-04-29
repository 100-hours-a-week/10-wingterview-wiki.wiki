# 1. 배경

사용자는 카카오 로그인을 통해 윙터뷰 서비스를 이용할 수 있습니다. 
최초 사용자는 카카오 계정으로 회원가입한 후 프로필 설정을 추가로 진행합니다.

# **2. 설계 및 기술 자료**

## **a. 아키텍처 개요**

| 기술 영역 | 선택한 기술 | 선택 이유 및 장점 |
| --- | --- | --- |
| **FE 프레임워크** | React (v19) + Vite (v6) | • 동적 상호작용이 많은 CSR 위주 서비스에 최적화<br>• React 동시성 기능 + Vite의 빠른 빌드 속도 = 사용자 경험 향상 |
| **상태 관리** | Zustand (v5.0.3) | • Context API 대비 불필요한 리렌더링 감소로 성능 향상<br>• Redux보다 낮은 학습 곡선 + 간결한 API |
| **스타일링** | CSS Modules + Sass | • 스타일링 커스텀의 자유도가 높음. 스타일 컴포넌트화<br>• Sass의 변수, 믹스인, 중첩 규칙 등 활용 가능 |
| **폼 관리** | React Hook Form (v.7.50.0) | • 불필요한 리렌더링 최소화로 성능 최적화<br>• 폼 유효성 검증 & 상태 관리 편리함 |
| Data Fetching | Tanstack Query (v.5.36.0) | • 서버 상태 관리 및 자동 캐싱 기능<br>• 데이터 상태(로딩, 에러, 성공) 관리 간소화 |

## **b. 주요 페이지 구조**

| 항목 | 내용 |
| --- | --- |
| 페이지 | `/login` |
| 설명 | 로그인 페이지 |
| 주요 기능 | 로그인 |
| 사용 컴포넌트 | `KakaoLoginButton` |
| 라우팅 | - 기존 사용자가 로그인 성공 시 `/login` → `/` <br>- 최초 사용자가 로그인 성공 시 `/login` → `/init-profile` <br>- 로그인하지 않고 다른 도메인에 접속하는 경우 `/login` 으로 redirect |

## c. 주요 컴포넌트

### `KakaoLoginButton`

- **디자인 Preview**
    
    ![카카오 로그인 버튼](https://k.kakaocdn.net/14/dn/btroDszwNrM/I6efHub1SN5KCJqLm1Ovx1/o.jpg)
    

| 항목 | 내용 |
| --- | --- |
| 역할 | 카카오 소셜 로그인 기능을 제공하는 버튼 컴포넌트 |
| 내부 상태 / 이벤트 | - `isLoading`: 로그인 요청 중 상태 관리<br>- `handleKakaoLogin()`: 버튼 클릭 시, 카카오 로그인 API 호출<br>- `handleSuccess()`: 로그인 성공 시 토큰 처리 및 콜백 실행<br>- `handleError()`: 로그인 실패 시 에러 처리 |
| 에러 처리 / 엣지 케이스 | - 네트워크 오류 시 재시도 <br>- 카카오 SDK 로드 실패 시 폴백 UI 표시<br>- 이미 로그인된 사용자 처리 |
| **스타일링** | - 카카오 공식 이미지 버튼 사용 <br>(`https://k.kakaocdn.net/14/dn/btroDszwNrM/I6efHub1SN5KCJqLm1Ovx1/o.jpg`) |

- **Props & Interface**

```tsx
interface KakaoLoginButtonProps {
  onSuccess?: (authResponse: KakaoAuthResponse) => void;
  onFailure?: (error: Error) => void;
}
```

- 사용 예시
```ts
import { KakaoLoginButton } from '@components/auth';

const LoginPage = () => {
  const handleSuccess = (token: string) => {
    console.log('로그인 성공:', token);
    // 토큰 저장 및 리다이렉트 처리
  };

  const handleError = (error: Error) => {
    console.error('로그인 실패:', error);
  };

  return (
    <div className="login-container">
      <KakaoLoginButton
        onSuccess={handleSuccess}
        onFailure={handleError}
        size="large"
        fullWidth
      />
    </div>
  );
};
```

[Kakao Developers](https://developers.kakao.com/tool/demo/login/login)

## **d. API 연동**

- 카카오 로그인 관련 API 엔드포인트

```tsx
const KAKAO_API = {
  // 인가 코드를 받기 위한 카카오 로그인 페이지 URL
  // 사용자가 카카오 계정으로 로그인하고 동의 화면을 통해 접근 권한을 허용하는 단계
  AUTHORIZE: 'https://kauth.kakao.com/oauth/authorize',
  
  // 인가 코드를 통해 액세스 토큰과 리프레시 토큰을 발급받는 엔드포인트
  // 인가 코드는 일회성이며, 이를 통해 사용자 인증에 필요한 토큰을 얻음
  TOKEN: 'https://kauth.kakao.com/oauth/token',
  
  // 액세스 토큰의 유효성 검증 및 정보 확인을 위한 엔드포인트
  // 토큰의 만료 여부나 유효 기간을 확인하여 토큰 갱신 여부 결정에 활용
  TOKEN_INFO: 'https://kapi.kakao.com/v1/user/access_token_info'

  // 현재 로그인한 사용자의 정보를 가져오는 엔드포인트
  // 사용자의 프로필, 카카오계정 정보 등 앱에 설정된 동의항목에 따른 정보 제공
  USER_INFO: 'https://kapi.kakao.com/v2/user/me',
  
  // 앱과 사용자 카카오계정의 연결을 끊는 엔드포인트
  // 회원 탈퇴나 서비스 연동 해제 시 사용되며, 연결 끊기 시 토큰도 만료됨
  UNLINK: 'https://kapi.kakao.com/v1/user/unlink',
};
```

## **e. 라우팅**

`react-router-dom` 로 라우팅 처리

- 기존 사용자가 로그인 성공 시 `/login` → `/`
- 최초 사용자가 로그인 성공 시 `/login` → `/init-profile`
- 로그인하지 않고 다른 도메인에 접속하는 경우 `/login` 으로 redirect

```tsx
if (!isLoggedIn) {
  // 로그인되지 않은 경우 /login으로 redirect
  // 현재 시도한 경로를 state로 전달하여 로그인 후 돌아올 수 있게 함
  // replace : 사용자가 접근할 수 없는 페이지를 히스토리에 남기지 않음
  return <Navigate to="/login" state={{ from: location.pathname }} replace />;
}
```

---

# **3. 이외 고려사항들**

# **4. 함께 논의하고 싶은 내용**

# **5. 용어 정의**