# batch-factory 작업 규칙

배치 장애 감지 → AI 진단 → 자동 검증 → 사람 승인까지 처리하는 개인 포트폴리오 프로젝트.
목적은 이력서와 면접이다. 작성자가 모든 코드를 직접 설명할 수 있어야 한다.

## 구성
- backend/: Java 21, Spring Boot 4, Spring Data JDBC, Flyway, PostgreSQL 17
- frontend/: React 승인 화면 1개 (6주차)
- docs/: 장애 정리, 측정 결과
- DB는 `docker compose up -d`로 실행. 접속 정보는 .env (Git에 올리지 않음)

## 꼭 지킬 것
- 회사 코드, 데이터, 실제 테이블 구조를 쓰지 않는다. 모든 스키마와 데이터는 새로 설계한 가상 데이터다.
- 핵심 SQL(배치 쿼리, 장애 재현, 실행계획 분석)은 작성자가 직접 쓴다. AI는 검토와 힌트만 준다. 요청이 없으면 이 SQL을 대신 완성하지 않는다.
- 코드를 쓰면 왜 그렇게 짰는지 짧게 설명한다. 설명 못 하는 코드는 남기지 않는다.
- 한 번에 하나의 기능만. 작게 만들고 테스트하고 커밋한다.
- AI 연결부는 인터페이스 뒤에 둬서 외부 API(Claude)와 로컬 LLM(Ollama)을 바꿔 끼울 수 있게 한다 (폐쇄망 고려).
- 비밀 키와 비밀번호는 코드나 커밋에 넣지 않는다. 환경 변수로만 읽는다.
- DB 스키마 변경은 Flyway 마이그레이션(backend/src/main/resources/db/migration/V{n}__설명.sql)으로만 한다.

## 명령
- 빌드/테스트: `cd backend && ./gradlew test`
- 실행: `cd backend && ./gradlew bootRun`
