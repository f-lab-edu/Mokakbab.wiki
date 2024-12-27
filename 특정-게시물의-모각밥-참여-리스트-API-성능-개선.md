
## [GET] /participations/articles/:articleId

### 🔗 **Bubbleprof HTML**  
[🔥 Bubbleprof 보기](https://f-lab-edu.github.io/Mokakbab/clinic-report/v2/v2-article-bubble.html)


### 🔗 Flame Graph HTML  
[🔥 Flame Graph 보기](https://f-lab-edu.github.io/Mokakbab/clinic-report/v1/v1-articles-flame.clinic-flame.html)

## 문제점

### jwt 토큰 

- `auth.service.ts`의 `verifyToken` 부분의 문제
- nestjs에서 제공하는 `@nestjs/jwt` 패키지를 사용 하는데 
- 해당키에서 public 키를 가져오는 작업, 토큰을 검증하는 작업 2번의 I/O작업이 발생.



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




