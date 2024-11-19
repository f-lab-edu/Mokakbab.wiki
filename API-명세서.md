# 📚 REST API 명세서

## [로그인 (Auth) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8-(Auth)-API)

| Method | Endpoint         | Description                                |
|--------|------------------|--------------------------------------------|
| POST   | /sign-in         | 사용자 로그인                              |
| POST   | /sign-up         | 사용자 회원가입                            |
| POST   | /sign-out        | 사용자 로그아웃                             |
| PATCH    | /verify-email    | 이메일 인증 토큰 검증 및 사용자 활성화       |

## [사용자(Members) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90(Members)-API)

| Method | Endpoint         | Description                                |
|--------|------------------|--------------------------------------------|
| GET    | members/:memberId       | 특정 사용자 정보 가져오기                        |
| PATCH    | members/:memberId       | 특정 사용자 정보 수정                           |
| PATCH    | members/:memberId/profile-image       | 특정 사용자 프로필 이미지 수정      |
| GET    | members/blocks       | 차단된 사용자 리스트 조회      |
| POST    | members/blocks       | 특정 사용자를 차단      |
| DELETE    | members/blocks/:blockId       | 특정 사용자를 차단 해제      |

## [모집글(Articles) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EB%AA%A8%EC%A7%91%EA%B8%80(Articles)-API)

| Method | Endpoint         | Description                                |
|--------|------------------|--------------------------------------------|
| GET    | /articles                  | 모든 모각밥 모집글 리스트 조회                        |
| GET    | /articles/:articleId        | 모각밥 특정 모집글 조회                        |
| POST   | /articles                  | 모각밥 특정 모집글 생성                           |
| PATCH  | /articles/:articleId        | 모각밥 특정 모집글 수정      |
| PUT    | /articles/:articleId/likes  | 모각밥 특정 모집글 좋아요      |

## [모각밥 참여 (Participations) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EB%AA%A8%EA%B0%81%EB%B0%A5-%EC%B0%B8%EC%97%AC-(Participations)-API)

| Method | Endpoint         | Description                                |
|--------|------------------|--------------------------------------------|
| GET    | /participations     | 참여 했던 모각밥 리스트 가져오기                        |
| GET    | /participations/:participationId       | 참여 했던 특정 모각밥 정보 조회                           |
| POST    | /participations      | 모각밥 참여 신청      |
| DELETE    | /participations/:participationId      | 모각밥 참여 취소      |

## [결제 (Payments) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EA%B2%B0%EC%A0%9C-(Payments)-API)

| Method | Endpoint         | Description                                |
|--------|------------------|--------------------------------------------|
| GET   | /payment-methods         | 사용자의 결제 수단 목록 조회               |
| GET   | /payments        | 사용자의 결제 내역 조회                             |
| POST   | /payment-methods         | 새로운 결제 수단 등록                     |
| POST    | /payments    | 결제 요청       |

## [댓글(Comments) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EB%8C%93%EA%B8%80(Comments)-API)

| Method | Endpoint         | Description                                |
|--------|------------------|--------------------------------------------|
| POST    | /articles/:articleId/comments  | 모집글에 댓글 생성      |
| PATCH    | /comments/:commentId  | 모집글에 댓글 수정      |
| DELETE    | /comments/:commentId  | 모집글에 댓글 삭제      |
| PUT    | /comments/:commentId/likes  | 모집글에 댓글 좋아요      |