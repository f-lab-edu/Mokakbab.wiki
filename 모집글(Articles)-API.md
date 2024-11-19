## Articles
| Method | Endpoint         | Description                                |
|--------|------------------|--------------------------------------------|
| GET    | /                  | 모든 모각밥 모집글 리스트 조회                        |
| GET    | /:articleId        | 모각밥 특정 모집글 조회                        |
| POST   | /                  | 모각밥 특정 모집글 생성                           |
| PATCH  | /:articleId        | 모각밥 특정 모집글 수정      |
| PUT    | /:articleId/likes  | 모각밥 특정 모집글 좋아요      |
| POST    | /:articleId/comments  | 모집글에 댓글 생성      |
| PATCH    | /:articleId/comments/:commentId  | 모집글에 댓글 수정      |
| DELETE    | /:articleId/comments/:commentId  | 모집글에 댓글 삭제      |
| DELETE    | /:articleId/comments/:commentId/likes  | 모집글에 댓글 좋아요      |