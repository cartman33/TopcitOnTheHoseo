# Topcit on the HOSEO

> 호서대학교 학생을 위한 TOPCIT CBT 문제 풀이 · 랭킹 플랫폼
>
> 🏆 **정보통신기획평가원장상 수상 (2025.12.19)**

<p align="center">
  <img src="docs/images/main.png" width="49%" alt="메인 화면">
  <img src="docs/images/login.png" width="49%" alt="로그인 화면">
</p>
<p align="center">
  <img src="docs/images/quiz-choice.png" width="49%" alt="객관식 문제 풀이 화면">
  <img src="docs/images/mypage.png" width="49%" alt="마이페이지">
</p>

## 소개

TOPCIT은 졸업 요건인데도 공부할 방법이 PDF 자료를 내려받아 읽는 것뿐이었고, 기출문제도 확인할 수 없었습니다. 실제 시험처럼 풀어 볼 수 있는 CBT 사이트가 없어서 직접 만들었습니다.

실제 평가 영역 6개를 기준으로 연습 문제를 풀고, 제출하면 문항별 정답과 정답률을 확인할 수 있으며, 영역별 점수를 합산한 티어와 시즌 랭킹을 제공합니다.

| 항목 | 내용 |
|:---|:---|
| 기간 | 2025.03 ~ 2025.06 |
| 형태 | 42 SEOUL · 코디세이 · 대학 협업 프로젝트 기반 SW 교육 팀 프로젝트 |
| 인원 | 4명 (프론트엔드 2, 백엔드 2) |
| 수상 | 정보통신기획평가원장상 (2025.12.19) |

## 주요 기능

| 기능 | 설명 |
|:---|:---|
| 연습 문제 | AI로 생성한 문제를 영역별 20문제씩 풀이. 객관식과 단답형 지원 |
| 영역 선택 | 소프트웨어 개발, 데이터 이해와 활용, 시스템 아키텍처 이해와 활용, 정보보안 이해와 활용, IT 비즈니스와 윤리, 프로젝트 관리 및 테크니컬 커뮤니케이션 |
| 채점과 리뷰 | 제출 후 문항별 정답, 내 답안, 정답률 확인 |
| 정답률 | 문제를 푼 사람 수와 맞힌 사람 수를 기록해 문항별 정답률 표시 |
| 문제 오류 신고 | 풀이 중 문제나 채점에 오류가 있으면 신고 |
| 시즌 랭킹 | 영역별 점수 합계로 티어(Unrank, Bronze, Silver, Gold, Platinum, Diamond) 산정, 시즌별 랭킹 조회 |
| 마이페이지 | 영역별 점수와 티어 확인, 닉네임 변경 |
| 인증 | 학교 구글 계정(`@vision.hoseo.edu`) 로그인, 학번 · 비밀번호 로그인, 비밀번호 재설정 |

## 기술 스택

| 영역 | 기술 |
|:---|:---|
| Frontend | JavaScript, React 19, React Router 7, Axios, Google Identity Services(`@react-oauth/google`), CSS, Figma |
| Backend | Java 21, Spring Boot 3.5, Spring Security, JWT, Spring Data JPA, MySQL, Redis, Gradle |
| AI (문제 생성) | Tesseract OCR, DocLayout-YOLO, LLM 기반 전처리 · 문제 생성 |
| 협업 | Notion(API 명세서), GitHub, Postman, ngrok |

## 동작 방식

```mermaid
flowchart LR
    A[영역 선택] --> B[문제 세트 생성]
    B --> C[Redis에 세트 저장]
    C --> D[문항 이동 시 답안 저장]
    D --> E[제출]
    E --> F[채점 · 정답률 갱신]
    F --> G[영역 점수 · 티어 갱신]
    G --> H[리뷰 화면 · 랭킹]
```

- 영역을 고르면 서버가 토픽별로 문제를 섞어 세트를 만들고 Redis List에 `quiz:{userId}:{lectureId}` 키로 보관합니다.
- 문항을 넘길 때마다 현재 답안을 서버에 저장하고 다음 문항을 받아 옵니다.
- 제출하면 서버가 답안을 채점하고, 문항별 응시 수와 정답 수를 갱신해 정답률을 다시 계산합니다.
- 영역별 점수를 합산해 시즌의 티어를 정합니다.
- 연습 문제는 학습 자료 PDF를 OCR과 레이아웃 분석으로 읽어 Markdown으로 정리한 뒤 LLM으로 생성했고, 서버가 Markdown 파일을 파싱해 DB에 적재합니다.

## 프론트엔드 구현 메모

- **라우트 가드**: 로그인 상태에 따라 문제 풀이 · 랭킹 · 마이페이지 접근을 `<Navigate>`로 로그인 화면에 돌려보냅니다.
- **응시 중 이탈 방지**: `beforeunload` 이벤트와 History API(`pushState`, `replaceState`) 래핑으로 새로고침, 탭 닫기, 화면 이동 시 확인창을 띄웁니다. 리뷰 모드에서는 차단하지 않습니다.
- **구글 로그인 자동 프롬프트 차단**: 앱 진입 시 `google.accounts.id.cancel()`과 `disableAutoSelect()`를 호출해 사용자가 버튼을 눌렀을 때만 구글 로그인이 시작되게 했습니다.
- **신규 사용자 분기**: 구글 로그인 응답이 신규 사용자이면 이메일을 가진 채 회원가입 화면으로 이동합니다.

## API

| 구분 | 메서드 | 경로 | 설명 |
|:---|:---:|:---|:---|
| 회원 | POST | `/member/auth/register` | 회원가입 |
| 회원 | POST | `/member/auth/login` | 학번 · 비밀번호 로그인 |
| 회원 | POST | `/member/auth/google-login` | 구글 계정 로그인 |
| 회원 | POST | `/member/auth/refresh-token` | 토큰 재발급 |
| 회원 | POST | `/member/auth/reset-password` | 비밀번호 재설정 |
| 회원 | GET | `/member/auth/check-nickname` | 닉네임 중복 검사 |
| 회원 | POST | `/member/auth/change-nickname` | 닉네임 변경 |
| 문제 | POST | `/quiz/lecture/{lectureId}` | 영역 선택 후 문제 세트 생성 |
| 문제 | POST | `/quiz/{questionNumber}` | 답안 저장 후 해당 번호 문제 조회 |
| 문제 | POST | `/quiz/submit` | 답안 제출과 채점 |
| 문제 | POST | `/quiz/result/{questionNumber}` | 채점 결과 조회 |
| 문제 오류 | POST | `/error/{questionId}` | 문제 오류 신고 |
| 랭킹 | POST | `/rank/list/{seasonId}` | 시즌 랭킹 조회 |
| 랭킹 | POST | `/rank/my` | 내 점수 · 티어 조회 |

## 시작하기

### 준비물

- Node.js, npm
- JDK 21
- MySQL, Redis
- Google OAuth 클라이언트 ID

### Backend

`Topcit-BE/.env` 파일을 만들고 아래 값을 채웁니다.

```properties
DB_HOST=localhost
DB_PORT=3306
DB_NAME=topcit
DB_USERNAME=
DB_PASSWORD=
REDIS_HOST=localhost
REDIS_PORT=6379
JWT_SECRET=
```

`JWT_SECRET`은 JWT 서명 키입니다. 32자 이상의 임의 문자열을 넣습니다.

```bash
cd Topcit-BE
./gradlew bootRun
```

### Frontend

`frontend/.env` 파일을 만들고 아래 값을 채웁니다.

```properties
REACT_APP_BACKEND_URL=http://localhost:8080
REACT_APP_GOOGLE_CLIENT_ID=
```

```bash
cd frontend
npm install
npm start
```

## 폴더 구조

```text
.
├── frontend/          # React 프론트엔드
│   └── src/
│       ├── components/    # 공통 내비게이션, 로그인 · 회원가입 폼, 모달
│       └── pages/         # Main, Login, Signup, PasswordReset, TopcitTest, Ranking, MyPage
├── Topcit-BE/         # Spring Boot API 서버
│   └── src/main/java/.../
│       ├── controller/    # Auth, Question, Rank, Error, User, Prepare
│       ├── service/       # 문제 세트 · 채점, 랭킹 · 티어, 인증
│       ├── entity/        # User, Lecture, Topic, Question, Options, Score, Season, Ranking, UserRank
│       └── util/          # JWT, Google ID 토큰 검증
└── docs/images/       # README 화면 이미지
```

## 팀과 역할

| 역할 | 담당 |
|:---|:---|
| 프론트엔드 총괄 (이종엽) | 기획, 화면 구조와 라우팅, 메인 · 회원 UI |
| 프론트엔드 | 문제 풀이 · 랭킹 UI |
| 백엔드 총괄 | 문제 · 랭킹 API |
| 백엔드 · AI | AI 문제 생성, 회원 API |

## 추후 계획

- 관리자 페이지: 문제 오류 신고 처리, 시즌 시작 · 종료 관리
- 풀이 진행 표시: 답을 입력한 문항과 넘어간 문항을 한눈에 구분

## 라이선스

호서대학교 학생을 위한 교육 목적의 프로젝트입니다.
