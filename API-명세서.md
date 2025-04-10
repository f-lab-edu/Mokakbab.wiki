# 📚 REST API 명세서

## [로그인 (Auth) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8-(Auth)-API)

| Method | Endpoint         | Description                                |
|--------|------------------|--------------------------------------------|
| POST   | /sign-in         | 사용자 로그인                              |
| POST   | /sign-up         | 사용자 회원가입                            |
| POST   | /sign-out        | 사용자 로그아웃                             |
| PATCH    | /verify-email    | 이메일 인증 토큰 검증 및 사용자 활성화       |
| POST    | /access-token    | accessToken 재발급       |

## [사용자(Members) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90(Members)-API)

| Method | Endpoint         | Description                                |
|--------|------------------|--------------------------------------------|
| GET    | members/:memberId       | 특정 사용자 정보 가져오기                        |
| PATCH    | members/:memberId       | 특정 사용자 정보 수정                           |
| DELETE    | members/:memberId       | 특정 사용자 삭제                           |
| PATCH    | members/:memberId/profile-image       | 특정 사용자 프로필 이미지 수정      |
| GET    | members/blacks       | 차단된 사용자 리스트 조회      |
| POST    | members/blacks       | 특정 사용자를 차단      |
| DELETE    | members/blacks/:blackedId       | 특정 사용자를 차단 해제      |

## [모집글(Articles) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EB%AA%A8%EC%A7%91%EA%B8%80(Articles)-API)

| Method | Endpoint         | Description                                |
|--------|------------------|--------------------------------------------|
| GET    | /articles                  | 모든 모각밥 모집글 리스트 조회                        |
| GET    | /articles/:articleId        | 모각밥 특정 모집글 조회                        |
| DELETE | /articles/:articleId        | 모각밥 특정 모집글 삭제                        |
| POST   | /articles                  | 모각밥 특정 모집글 생성                           |
| PATCH  | /articles/:articleId        | 모각밥 특정 모집글 수정      |
| PUT    | /articles/:articleId/likes  | 모각밥 특정 모집글 좋아요      |
| PATCH  | /articles/upload-image  | 모각밥 모집글 이미지 업로드      |

## [모각밥 참여 (Participations) API](https://github.com/f-lab-edu/Mokakbab/wiki/%EB%AA%A8%EA%B0%81%EB%B0%A5-%EC%B0%B8%EC%97%AC-(Participations)-API)

| Method | Endpoint         | Description                                |
|--------|------------------|--------------------------------------------|
| GET    | /participations/articles/:articleId     | 모각밥 특정 모집글에 참여 했던 모각밥 리스트 가져오기                        |
| GET    | /participations     | 참여 했던 모각밥 리스트 가져오기                        |
| GET    | /participations/:participationId       | 참여 했던 특정 모각밥 정보 조회                           |
| POST    | /participations      | 모각밥 참여 신청      |
| DELETE    | /participations/:participationId      | 모각밥 참여 취소      |

