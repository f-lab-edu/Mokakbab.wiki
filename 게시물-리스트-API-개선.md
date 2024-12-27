## 게시물 리스트 API 성능 개선

- 이전의 문제들을 고려하여 변경점
1. 쿼리 성능 개선을 위한 `Raw Query` 작성 -> `1s` 쿼리를 `500ms`로 개선
2. `BearerTokenGaurd`에서의 문제점을 개선 -> `findOneByEmail` 필요 필드만 select, verify를 `verifyAsync`로 변경


bubbleprof를 통한 분석

- clinic.js의 bubbleprof을 통해서 
mysql2 > typeorm에서 11,155ms 동안 대기 상태로 표시됩니다.
이는 전체 실행 시간의 89%를 차지하고 있으므로, 데이터베이스 작업이 애플리케이션 성능의 주요 병목임을 나타냅니다.

쿼리 관련 병목
** ArticlesService.findAll2에서의 비동기 지연(59,295ms, 70%)**은 데이터베이스 쿼리 문제로 인해 발생하며, 이 역시 성능 병목의 주요 원인입니다.

JWT 검증 문제 (Token Guard)

canActivate에서 **59,030ms (79%)**의 비동기 지연이 발생, 이는 JWT 검증이나 Guard 로직에서 문제가 발생
