# batch-factory

설비 품질 데이터 배치를 하루 4번 모니터링하면서, 6시간까지 밀린 지연을 큐·로그·쿼리를 하나씩 뒤져 원인을 찾고 쿼리를 고쳤다.
이 시스템은 그 추적 과정을 자동화하되, 반영 여부는 사람이 최종 판단한다.

## 어떤 장애를 어떻게 해결하는가

1. 실행시간이 최근 7회 평균의 3배를 넘거나 실패한 배치를 장애로 감지한다. 이력이 부족한 새 배치는 고정 시간으로 판단한다.
2. 느린 쿼리·락 대기·데이터 오류 중 어떤 장애인지 규칙(실행시간, `pg_locks`, 예외 메시지)으로 분류한다.
3. AI가 로그와 실행계획을 읽고 원인과 수정 SQL을 제안한다. 외부 API와 로컬 LLM 중 선택할 수 있다.
4. 수정 SQL은 복제 DB에서 실행해 결과 건수·합계·실행시간이 기준과 맞는지 검증한다. 3번 실패하면 사람에게 넘긴다.
5. 검증을 통과한 수정만 사람이 승인 화면에서 확인하고 운영 DB에 반영한다.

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
