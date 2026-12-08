# Topcit on the HOSEO : Backend

Topcit on the HOSEO의 Spring Boot API 서버입니다. 프로젝트 전체 소개와 API 목록은 [루트 README](../README.md)를 참고하세요.

## 기술 스택

Java 21, Spring Boot 3.5, Spring Security, JWT(jjwt), Spring Data JPA, MySQL, Redis, Gradle

## 실행

`.env` 파일을 만들고 아래 값을 채웁니다. `application.properties`가 이 파일을 읽습니다.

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

`JWT_SECRET`은 JWT 서명 키입니다. 32자 이상의 임의 문자열을 넣습니다. 값이 없거나 짧으면 서버가 시작되지 않습니다.

```bash
./gradlew bootRun
```

## 구조

```text
src/main/java/org/example/topcitonthehoseo/
├── controller/   # Auth, Question, Rank, Error, User, Prepare
├── service/      # QuestionService(문제 세트 · 채점), RankService(점수 · 티어), AuthService
├── entity/       # User, Lecture, Topic, Question, Options, QuestionError, Score, Season, Ranking, UserRank
├── repository/   # Spring Data JPA 리포지토리
├── dto/          # 요청 · 응답 DTO
├── config/       # SecurityConfig, MarkdownParser(문제 Markdown 적재)
└── util/         # JwtUtil, GoogleTokenUtil
```

패키지별 파일 목록은 [structure.txt](structure.txt)에 있습니다.

## 데이터 흐름

- 문제 세트와 사용자의 답안은 Redis List에 보관합니다. 키는 `quiz:{userId}:{lectureId}`와 `quiz:{userId}:{lectureId}:{questionNumber}`입니다.
- 제출 시 답안을 채점하고 `Question`의 응시 수 · 정답 수 · 정답률을 갱신합니다.
- 영역별 점수는 `Score`에, 시즌별 티어는 `UserRank`에 저장합니다.
