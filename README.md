# Topcit on the HOSEO 🎓

**Topcit on the HOSEO**는 호서대학교 학생들을 위한 IT 실무역량평가(TOPCIT) 학습 및 준비 플랫폼입니다. 실제 평가 영역을 반영한 문제 풀이와 티어 기반의 랭킹 시스템을 통해 실전 감각을 키울 수 있도록 돕습니다.

---

## 🚀 주요 기능 (Key Features)

- **평가 (Assessment)**: 소프트웨어 개발, 데이터, 시스템 아키텍처 등 TOPCIT 6대 영역별 문제 풀이 제공.
- **랭킹 시스템 (Ranking)**: 총점 기준의 티어(Bronze ~ Diamond) 시스템 및 시즌별 랭킹 대시보드.
- **마이페이지 (My Page)**: 개인별 영역별 점수 통계 및 티어 정보 확인, 닉네임 변경 관리.
- **인증 (Authentication)**: 학교 구글 계정(@vision.hoseo.edu) 연동 로그인 및 일반 로그인 지원.

---

## 🛠 기술 스택 (Tech Stack)

### Frontend
- **Framework**: React 19
- **Styling**: Vanilla CSS
- **State & Routing**: React Router 7
- **API Communication**: Axios
- **Auth**: Google OAuth 2.0 (Google Identity Services)

### Backend
- **Framework**: Spring Boot 3.5.0 (Java 21)
- **Security**: Spring Security, JWT (Json Web Token)
- **Data**: Spring Data JPA, Hibernate
- **Database**: MySQL, Redis (for Quiz caching)
- **Build Tool**: Gradle

---

## 📂 폴더 구조 (Project Structure)

```text
.
├── frontend/        # React 기반 프론트엔드 어플리케이션
├── Topcit-BE/       # Spring Boot 기반 백엔드 API 서버
└── README.md        # 프로젝트 통합 가이드
```

---

## ⚙️ 시작하기 (Getting Started)

### Prerequisites
- Node.js & npm
- Java 21 & JDK
- MySQL & Redis

### Installation & Run

#### Backend (Topcit-BE)
1. `.env` 파일을 생성하고 DB 설정을 입력합니다.
2. `./gradlew bootRun` 명령어로 서버를 실행합니다.

#### Frontend
1. `npm install` 명령어로 의존성을 설치합니다.
2. `npm start` 명령어로 개발 서버를 실행합니다.

---

## 📝 License
This project is for educational purposes for Hoseo University students.
