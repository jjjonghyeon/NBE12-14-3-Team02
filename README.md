# MOIM (Kotlin 고도화) · 모임 일정 · 투표 · 정산 관리 서비스

> 프로그래머스 데브코스 백엔드 3차 프로젝트 · 2026.10.20 ~ 10.27 (1주) · 백엔드 5인
> 원본 저장소: [prgrms-be-devcourse/NBE12-14-3-Team02](https://github.com/prgrms-be-devcourse/NBE12-14-3-Team02)
> 2차 프로젝트(Java, 약 4주)에서 만든 MOIM을 Kotlin으로 옮긴 프로젝트입니다. 2차 저장소: [NBE12-14-2-Team02](https://github.com/jjjonghyeon/NBE12-14-2-Team02)
> 제가 맡은 부분을 정리하려고 포크한 저장소입니다. 코드는 원본과 같습니다.

모임장이 모임을 만들고 초대 코드로 멤버를 모으면, 멤버들은 일정 투표로 날짜를 정하고 콘텐츠 투표(3 · 2 · 1점 집계)로 후보 중 하나를 고릅니다. 지출을 등록하면 멤버별 분담 금액을 계산해 정산합니다. 투표는 마감 시각이 지나면 스케줄러가 자동으로 닫고, 마감과 정산 확정은 알림으로 알려 줍니다.

| 구분 | 사용 기술 |
|---|---|
| Backend | Kotlin, Spring Boot, Spring Data JPA, MySQL |
| Frontend | Next.js |
| 배포 | Railway (Backend), Vercel (Frontend) |
| 측정 | k6, Prometheus, Grafana |

<br>

## 1. 맡은 역할과 구현 범위

| 시기 | 맡은 일 |
|---|---|
| 2차 (Java) | 콘텐츠 투표 API(후보 등록, 생성 · 응답 · 마감, 3 · 2 · 1점 집계), 30초 주기 마감 스케줄러, 알림 조회 · 읽음 API, 콘텐츠 투표 화면 |
| 3차 (Kotlin) | content · notification 도메인과 `BackendApplication`의 Kotlin 전환, 콘텐츠 · 알림 단위 · 통합 테스트 |
| 3차 (검증) | 요청당 쿼리 수 지표, Grafana 대시보드, k6 시나리오를 만들어 Java와 Kotlin 비교 |
| 3차 (수정) | 2차 회고에서 정리한 콘텐츠 투표 마감 문제 수정 |

전환 규칙 문서는 팀원이 썼고, 다른 도메인은 담당자별로 전환했습니다.

<br>

## 2. 가장 중요했던 의사결정: "같다"의 기준을 요청당 쿼리 수로 정하기

5명이 1주 동안 나눠 전환하는 동안 Java와 Kotlin이 섞인 코드가 계속 합쳐졌습니다. Kotlin 엔티티는 기본 생성자에서 필드 초기화 식을 실행하지 않는 등 Java와 다르게 동작할 수 있는데, 기존 테스트는 응답 값과 상태 코드만 확인해서 조회 쿼리가 늘어나도 통과한 채 지나갈 수 있었습니다. 응답 시간도 데이터가 적으면 차이가 드러나지 않습니다.

그래서 **응답 시간 · 처리량과 함께 API별 요청당 SQL 수가 Java와 같을 것**을 판단 기준으로 정하고, 이를 셀 지표를 만들었습니다.

```mermaid
flowchart LR
    R[API 요청] --> F[ApiQueryMetricsFilter<br/>요청 시작 시 카운터 생성]
    F --> I[StatementInspector<br/>SQL마다 +1]
    I --> M[api.db.queries<br/>method · uri 패턴 태그]
    M --> G[Grafana<br/>API별 평균 · 최대]
```

- JPA가 실행하는 SQL은 모두 `StatementInspector`를 거치므로 코드 수정 없이 한 곳에서 셀 수 있습니다.
- 실제 경로 대신 `/api/meetings/{id}` 같은 패턴을 태그로 써서 ID마다 시계열이 생기지 않게 했습니다.
- 웹 슬라이스 테스트에는 `MeterRegistry`가 없어서 `ObjectProvider`로 받고, 없으면 기록을 건너뜁니다.

또 하나의 결정은 **전환 작업에 동작 변경을 섞지 않는 것**이었습니다(팀 규칙). 아래의 N+1을 찾았을 때도 바로 고치지 않고 원인과 개선안만 정리해 따로 남겼습니다. 섞으면 "전환 후에도 같다"는 비교가 의미를 잃기 때문입니다.

관련 코드: [`ApiQueryMetricsFilter`](backend/src/main/kotlin/com/prgms/backend/global/metrics/ApiQueryMetricsFilter.kt) · [`QueryCountStatementInspector`](backend/src/main/kotlin/com/prgms/backend/global/metrics/QueryCountStatementInspector.kt) · [Grafana 대시보드](backend/monitoring/grafana/dashboards/api-queries.json) · [k6 시나리오](backend/load/read-heavy.js)

<br>

## 3. 가장 어려웠던 문제: 다른 실패에 휩쓸려 취소되던 투표 마감

2차에서 만든 마감 스케줄러는 메서드 전체가 트랜잭션 하나였습니다. 알림 저장에서 예외가 나거나 투표 하나가 실패하면 그 주기에 마감한 투표가 모두 롤백됐고, 다음 주기에 같은 실패가 반복될 수 있었습니다. 2차 회고에 적어 둔 이 문제를 3차에서 고쳤습니다.

1. **투표별 트랜잭션**: 스케줄러는 트랜잭션 없이 만료된 투표 ID만 조회하고, 투표 1건마다 따로 마감합니다. 예외는 로그로 남기고 다음 건으로 넘어갑니다.
2. **알림은 커밋 후**: `@TransactionalEventListener(AFTER_COMMIT)`로 마감이 확정된 뒤에만 알림을 만들고, 별도 빈의 `REQUIRES_NEW` 메서드로 저장합니다. 마감이 롤백되면 알림도 없고, 알림이 실패해도 마감은 유지됩니다.
3. **마감 연장과 겹칠 때**: 스케줄러가 ID를 조회한 뒤 잠그기 전에 모임장이 마감을 연장하면, 연장된 투표를 닫아 버릴 수 있었습니다. 마감 연장 API와 같은 순서(모임 → 투표판)로 잠그고, 잠근 뒤 상태와 마감 시각을 다시 확인하고 마감합니다. 같은 잠금 순서라 서로 기다리다 교착되지 않습니다.

알림을 `@Async`로 비동기 처리하는 방안은, 알림 지연이나 유실을 어디까지 허용할지 정한 기준과 측정 근거가 없어 보류했습니다.

관련 코드: [`ContentPollCloseScheduler`](backend/src/main/kotlin/com/prgms/backend/domain/content/service/ContentPollCloseScheduler.kt) · [`ContentPollCloseService`](backend/src/main/kotlin/com/prgms/backend/domain/content/service/ContentPollCloseService.kt) · [비동기 검토 문서(팀원 작성)](backend/docs/async-decision.md)

<br>

## 4. 다시 개발한다면

- **찾은 N+1 고치기**: 지출 50건 기준으로 지출 목록이 요청마다 55회, 정산 미리보기가 108회 쿼리를 실행합니다. Java 버전도 같은 값이라 전환 전부터 있던 문제였고, p95 84ms라 응답 시간만으로는 보이지 않았습니다. 원인은 지출 엔티티의 `@ElementCollection` 두 개가 지연 로딩이라 지출마다 따로 조회하는 것입니다(1 + 50 + 약 4 = 55회). `default_batch_fetch_size`를 전역 안전망으로 두고, 컬렉션 하나만 쓰는 곳에 `@EntityGraph`를 붙인 뒤 다시 재고 싶습니다.
- **측정 범위 넓히기**: 로컬 PC 한 대, 읽기 시나리오 하나, 지출 50건으로만 비교했습니다. 데이터를 수천 건으로 늘리고 쓰기 시나리오도 추가하겠습니다.
- **알림 재처리**: 커밋 후 알림 저장이 실패하면 지금은 로그만 남습니다. 알림 유실을 허용할 수 없다면 outbox 같은 영속 작업 기록과 재처리를 검토하겠습니다.

<br>

## 5. 동작을 검증한 방법

- **전환 전후 비교**: 같은 데이터(사용자 15명, 모임 1개, 지출 50건)와 같은 부하(k6 VU 10명, 읽기 API 7개 반복)로 Java와 Kotlin을 3회씩 측정했습니다. Java 쪽에도 같은 지표 필터를 붙여 같은 기준으로 비교했습니다.

  | 3회 측정 | p95 | 처리량 |
  |---|---:|---:|
  | Kotlin | 84.3 ~ 85.0ms | 50.5 ~ 51.3 req/s |
  | Java | 84.0 ~ 84.2ms | 50.9 ~ 51.3 req/s |

  p95 차이는 1ms 이내로, 같은 버전을 반복 측정할 때의 흔들림(0.5 ~ 0.7ms)과 비슷했습니다. 13개 API의 요청당 쿼리 수도 모두 같았습니다. 로컬 PC 한 대에서 잰 값이라 상대 비교로만 썼습니다.
- **마감 구조 테스트**: 3건 중 2번째가 실패해도 1 · 3번은 마감되는지, 알림 저장 · 커밋이 실패해도 마감이 유지되는지, 마감이 롤백되면 알림이 없는지 확인했습니다. 트랜잭션 테스트는 모의 커넥션으로 커밋 · 롤백 호출 순서를 검증했습니다.
- **동시성 통합 테스트**: 실제 MySQL에서 두 스레드를 래치로 맞춰, 같은 투표를 동시에 마감해도 한 번만 닫히고 알림도 1건인지, 연장이 잠금을 먼저 잡으면 기다리던 마감이 재확인 후 건너뛰는지 확인했습니다.
- **AI 도구로 작성한 코드**: Claude Code와 Cursor를 썼고, AI가 함께 작성한 커밋에는 공동 작성자를 표시했습니다. Kotlin 전환처럼 AI가 많이 도운 작업일수록 테스트 통과만으로 끝내지 않고, 위의 쿼리 수 비교로 Java와 실제로 같은지 확인했습니다.

관련 테스트: [`ContentPollCloseSchedulerTest`](backend/src/test/kotlin/com/prgms/backend/domain/content/ContentPollCloseSchedulerTest.kt) · [`ContentPollCloseServiceTest`](backend/src/test/kotlin/com/prgms/backend/domain/content/ContentPollCloseServiceTest.kt) · [`ContentPollCloseConcurrencyIntegrationTest`](backend/src/test/kotlin/com/prgms/backend/domain/content/ContentPollCloseConcurrencyIntegrationTest.kt)

<br>

## 실행

원본 저장소의 실행 방법은 [ORIGINAL_README.md](ORIGINAL_README.md)에 그대로 두었습니다.
