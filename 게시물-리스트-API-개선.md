## 게시물 리스트 API 성능 개선

bubbleprof를 통한 분석

`findAll` 쿼리 개선점
- Raw Query를 사용
- `article_likes` 와 `participation`에서 쿼리 실행 시간이 `~440ms`정도 소요 가장 오래걸림
- 기존 쿼리시간 `1s` -> `632~635ms` 로 개선
- 추가) 테이블에 인덱스 설정을 하면 더욱 개선 될것 같습니다. `(article_likes (articleId)), participation (articleId, status)`

- clinic.js의 bubbleprof을 통해서 
mysql2 > typeorm에서 11,155ms 동안 대기 상태로 표시됩니다.
이는 전체 실행 시간의 89%를 차지하고 있으므로, 데이터베이스 작업이 애플리케이션 성능의 주요 병목임을 나타냅니다.

쿼리 관련 병목

mysql2 > typeorm에서 11,155ms 동안 대기 상태로 표시됩니다.
이는 전체 실행 시간의 89%를 차지하고 있으므로, 데이터베이스 작업이 애플리케이션 성능의 주요 병목임을 나타냅니다.
