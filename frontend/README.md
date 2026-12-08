# Topcit on the HOSEO : Frontend

Topcit on the HOSEO의 React 프론트엔드입니다. 프로젝트 전체 소개는 [루트 README](../README.md)를 참고하세요.

## 기술 스택

JavaScript, React 19, React Router 7, Axios, `@react-oauth/google`, CSS

## 실행

`.env` 파일을 만들고 아래 값을 채웁니다.

```properties
REACT_APP_BACKEND_URL=http://localhost:8080
REACT_APP_GOOGLE_CLIENT_ID=
```

```bash
npm install
npm start        # 개발 서버 (http://localhost:3000)
npm run build    # 배포용 빌드
```

## 구조

```text
src/
├── App.js                  # 라우팅과 로그인 상태에 따른 접근 제어
├── index.js                # GoogleOAuthProvider 설정
├── components/
│   ├── CommonNav.jsx       # 공통 상단 내비게이션
│   ├── LoginForm.jsx       # 학번 로그인, 구글 로그인 버튼
│   ├── SignupForm.jsx      # 회원가입, 닉네임 중복 확인
│   ├── PasswordResetForm.jsx
│   └── SelectionModal.jsx  # 문제 영역 선택 모달
└── pages/
    ├── MainPage/           # 메인 화면
    ├── LoginPage/          # 로그인
    ├── SignupPage/         # 회원가입
    ├── PasswordResetPage/  # 비밀번호 재설정
    ├── TopcitTestPage/     # 문제 풀이, 제출, 리뷰, 오류 신고
    ├── RankingPage/        # 시즌별 랭킹
    └── MyPage/             # 영역별 점수, 티어, 닉네임 변경
```

## 화면 경로

| 경로 | 화면 | 로그인 필요 |
|:---|:---|:---:|
| `/` | 메인 | |
| `/login` | 로그인 | |
| `/signup` | 회원가입 | |
| `/find-password` | 비밀번호 재설정 | |
| `/topcit-test?area={영역}` | 문제 풀이 | ✓ |
| `/ranking` | 랭킹 | ✓ |
| `/mypage` | 마이페이지 | ✓ |
