# batch-factory

배치 작업이 멈추면 원인을 진단해 수정안을 만들고, 검증을 통과한 수정만 사람이 승인해 반영하는 시스템.

## 어떤 장애를 어떻게 해결하는가

1. 배치의 지연·실패를 실행 이력으로 감지한다.
2. 장애 3종(느린 쿼리, 락 대기, 데이터 오류)을 로그와 실행계획으로 구분한다.
3. AI(외부 API 또는 로컬 LLM)가 원인과 수정 SQL을 제안한다.
4. 수정안은 복제 DB에서 결과 건수·합계·실행시간을 비교해 검증하고, 실패하면 최대 3번 다시 시도한 뒤 사람에게 넘긴다.
5. 검증을 통과한 수정만 사람이 승인해 반영한다.

## 구성

Java 21 · Spring Boot · PostgreSQL · Docker · React(승인 화면) · GitHub Actions

## 로컬 실행

```bash
cp .env.example .env          # DB_PASSWORD 값 바꾸기
docker compose up -d          # PostgreSQL 실행
cd backend && ./gradlew bootRun
```

`http://localhost:8080/actuator/health`에서 `UP`이 나오면 DB까지 연결된 것이다.

## 문서

- [장애 시나리오 정리](docs/incidents.md)
- [측정 결과](docs/measurements.md)
