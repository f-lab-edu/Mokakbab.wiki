
## [GET] /participations/articles/:articleId

## 문제점

### jwt 토큰 

- `auth.service.ts`의 `verifyToken` 부분의 문제
- nestjs에서 제공하는 `@nestjs/jwt` 패키지를 사용 하는데 
- 해당키에서 public 키를 가져오는 작업, 토큰을 검증하는 작업 2번의 I/O작업이 발생.
- **제거전 RPS : 160**
- **제거후 RPS >= 700**

## JWT 제거전
### 🔗 **Bubbleprof HTML** 

- **Bubbleprof는 비동기 작업의 흐름과 병목을 시각화하여, 이벤트 루프 대기 시간을 분석하는 도구입니다.**  

[🔥 Bubbleprof 보기](https://f-lab-edu.github.io/Mokakbab/clinic-report/v2/participation-auth-bubble.html)


### 🔗 Flame Graph HTML  

- **Flame Graph는 CPU 사용량을 분석하고, 코드에서 가장 시간이 많이 소요되는 작업(핫스팟)을 시각적으로 보여주는 도구입니다.**

- [🔥 Flame Graph 보기](https://f-lab-edu.github.io/Mokakbab/clinic-report/v2/participation-auth-clinic-flame.html)



## JWT 제거후
### 🔗 **제거후 Bubbleprof HTML**  
[🔥 Bubbleprof 보기](https://f-lab-edu.github.io/Mokakbab/clinic-report/v2/after/bubble.html)


### 🔗 제거후 Flame Graph HTML  
[🔥 Flame Graph 보기](https://f-lab-edu.github.io/Mokakbab/clinic-report/v2/after/flame.html)

### JWT 제거 전후 비교

| **Metric**                  | **제거 전**        | **제거 후**        | **개선 비율**      |
|-----------------------------|--------------------|--------------------|--------------------|
| **HTTP Req Duration (avg)** | 16.71ms           | 5.57ms            | **66.7% 감소**      |
| **HTTP Req Duration (min)** | 8.42ms            | 1.07ms            | **87.3% 감소**      |
| **HTTP Req Duration (med)** | 12.89ms           | 4.7ms             | **63.5% 감소**      |
| **HTTP Req Duration (max)** | 412.43ms          | 133.46ms          | **67.6% 감소**      |
| **P(90) Duration**          | 20.31ms           | 8.86ms            | **56.4% 감소**      |
| **P(95) Duration**          | 28.34ms           | 11.54ms           | **59.3% 감소**      |
| **HTTP Req Receiving (avg)**| 180.35µs          | 138.54µs          | **23.2% 감소**      |
| **HTTP Req Sending (avg)**  | 86.53µs           | 53.63µs           | **38.0% 감소**      |
| **Iterations**              | 28,801            | 21,601            | **25% 감소**        |
| **Iteration Duration (avg)**| 1.01s             | 1.0s              | **1% 개선**         |

## Berer Token Guard 제거 후 RPS 1000 부하 테스트 결과
#### **요약**

| 항목                  | 값              | 설명                             |
|-----------------------|-----------------|----------------------------------|
| **Duration**          | 3m             | 전체 테스트 실행 시간             |
| **Latency (P90)**     | 1.68ms         | 90% 요청 응답 시간                |
| **RPS**               | 994.43/s       | 초당 처리된 요청 수               |
| **PreAllocatedVUs**   | 118            | 미리 할당된 가상 사용자 수         |
| **MaxVUs**            | 1500           | 최대 가상 사용자 수              |

#### **세부 지표**

- **HTTP Req Duration**: 평균 2.04ms (최소: 753.91µs, 최대: 249.32ms)
- **Data Received**: 총 275 MB (평균 데이터 수신 시간: 1.21s)
- **Data Sent**: 총 72 MB
- **Dropped Iterations**: 0 (모든 요청 성공)
- **HTTP Req Waiting**: 평균 1.99ms (최소: 716.62µs, 최대: 246.01ms)




### guard 에서 쿼리

```sql
SELECT    `member`.`id`          AS `member_id`,
          `member`.`email`       AS `member_email`,
          `refreshtoken`.`token` AS `refreshtoken_token`,
          `refreshtoken`.`id`    AS `refreshtoken_id`
FROM      `member` `member`
LEFT JOIN `refresh_token` `refreshtoken`
ON        `refreshtoken`.`id`=`member`.`refreshtokenid`
WHERE     `member`.`email` = 'user_1734104474333_i7ppqw@unwilling-attic.name'
```

### 게시물 아이디에 해당하는 게시물 가져오기

```sql
SELECT `ArticleEntity`.`id`           AS `ArticleEntity_id`,
       `ArticleEntity`.`title`        AS `ArticleEntity_title`,
       `ArticleEntity`.`content`      AS `ArticleEntity_content`,
       `ArticleEntity`.`starttime`    AS `ArticleEntity_startTime`,
       `ArticleEntity`.`endtime`      AS `ArticleEntity_endTime`,
       `ArticleEntity`.`articleimage` AS `ArticleEntity_articleImage`,
       `ArticleEntity`.`memberid`     AS `ArticleEntity_memberId`,
       `ArticleEntity`.`categoryid`   AS `ArticleEntity_categoryId`,
       `ArticleEntity`.`regionid`     AS `ArticleEntity_regionId`,
       `ArticleEntity`.`districtid`   AS `ArticleEntity_districtId`,
       `ArticleEntity`.`createdat`    AS `ArticleEntity_createdAt`,
       `ArticleEntity`.`updatedat`    AS `ArticleEntity_updatedAt`
FROM   `articles` `ArticleEntity`
WHERE  (( `ArticleEntity`.`id` = 23640 ))
LIMIT  1 
```

### 참여 모각밥 리스트 가져오기
```sql
SELECT `participation`.`id`        AS `participation_id`,
       `participation`.`memberid`  AS `participation_memberId`,
       `participation`.`articleid` AS `participation_articleId`,
       `participation`.`status`    AS `participation_status`,
       `participation`.`createdat` AS `participation_createdAt`
FROM   `participation` `participation`
WHERE  `participation`.`id` > 3
       AND `participation`.`articleid` = 23640
       AND `participation`.`status` = "ACTIVE"
ORDER  BY `participation`.`id` ASC
LIMIT  11 
```

## 해결전
<img width="1490" alt="image" src="https://github.com/user-attachments/assets/f8891ea3-6a64-4ede-99dd-a51e34b65fa4" />


## 해결 완료
- jwt verify 호출시에 `createPublicKey`함수를 호출 하지 않게 해결
<img width="1495" alt="image" src="https://github.com/user-attachments/assets/507ab294-6107-44cf-8214-0179b28b1dce" />





