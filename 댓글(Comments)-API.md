## Comments
| Method | Endpoint         | Description                                |
|--------|------------------|--------------------------------------------|
| POST    | /articles/:articleId/comments  | 모집글에 댓글 생성      |
| PATCH    | /comments/:commentId  | 모집글에 댓글 수정      |
| DELETE    | /comments/:commentId  | 모집글에 댓글 삭제      |
| PUT    | /comments/:commentId/likes  | 모집글에 댓글 좋아요      |

***

### [POST] 모집글에 댓글 생성 (/articles/:articleId/comments)

#### **Headers**

Key | Value | Description
-- | -- | --
Authorization | Bearer jwt-access-token | JWT 인증을 위한 액세스 토큰
Content-Type | application/json | 요청 본문이 JSON 형식임을 지정

---

#### **Request**
```json
{
   "content": "이 글 정말 흥미롭네요!"
}
```

#### **Response**
**Success (201 Created):**

```json
{
   "success": true,
   "data": {
       "commentId": "98765",
       "articleId": "54321",
       "memberId": "12345",
       "content": "이 글 정말 흥미롭네요!",
       "createdAt": "2024-11-19T12:00:00Z"
   }
}
```

**Exception**
- 400 Bad Request: 필수 필드 누락

```json
{
    "success": false,
    "timestamp": "2023-02-22T06:25:08.663Z",
    "status": 400,
    "message": "댓글 내용(content)은 필수입니다",
    "path": "/articles/54321/comments"
}
```

- 401 Unauthorized: 인증 토큰이 없거나 유효하지 않은 경우

```json
{
    "success": false,
    "timestamp": "2023-02-22T06:25:08.663Z",
    "status": 401,
    "message": "인증 토큰이 없거나 유효하지 않습니다",
    "path": "/articles/54321/comments"
}
```

- 404 Not Found: 요청한 모집글을 찾을 수 없는 경우

```json
{
    "success": false,
    "timestamp": "2023-02-22T06:25:08.663Z",
    "status": 404,
    "message": "모집글을 찾을 수 없습니다",
    "path": "/articles/54321/comments"
}
```

### [PATCH] 댓글 수정 (/comments/:commentId)

#### **Headers**

Key | Value | Description
-- | -- | --
Authorization | Bearer jwt-access-token | JWT 인증을 위한 액세스 토큰
Content-Type | application/json | 요청 본문이 JSON 형식임을 지정

---

#### **Request**
```json
{
   "content": "댓글 내용을 수정합니다."
}
```

#### **Response**
**Success (200 OK):**

```json
{
   "success": true,
   "data": {
       "commentId": "98765",
       "content": "댓글 내용을 수정합니다.",
       "updatedAt": "2024-11-19T13:00:00Z"
   }
}
```

**Exception**
- 400 Bad Request: 필수 필드 누락

```json
{
    "success": false,
    "timestamp": "2023-02-22T06:25:08.663Z",
    "status": 400,
    "message": "댓글 내용(content)은 필수입니다",
    "path": "/comments/98765"
}
```

- 401 Unauthorized: 인증되지 않은 사용자가 요청한 경우

```json
{
    "success": false,
    "timestamp": "2023-02-22T06:25:08.663Z",
    "status": 401,
    "message": "인증 토큰이 없거나 유효하지 않습니다",
    "path": "/comments/98765"
}
```

- 403 Forbidden: 수정 권한이 없는 경우

```json
{
    "success": false,
    "timestamp": "2023-02-22T06:25:08.663Z",
    "status": 403,
    "message": "이 댓글을 수정할 권한이 없습니다",
    "path": "/comments/98765"
}
```

- 404 Not Found: 요청한 댓글을 찾을 수 없는 경우

```json
{
    "success": false,
    "timestamp": "2023-02-22T06:25:08.663Z",
    "status": 404,
    "message": "댓글을 찾을 수 없습니다",
    "path": "/comments/98765"
}
```

### [DELETE] 댓글 삭제 (/comments/:commentId)

#### **Headers**

Key | Value | Description
-- | -- | --
Authorization | Bearer jwt-access-token | JWT 인증을 위한 액세스 토큰

---

#### **Request**
No request body required.

#### **Response**
**Success (200 OK):**

```json
{
   "success": true,
   "data": true
}
```

**Exception**
- 401 Unauthorized: 인증되지 않은 사용자가 요청한 경우

```json
{
    "success": false,
    "timestamp": "2023-02-22T06:25:08.663Z",
    "status": 401,
    "message": "인증 토큰이 없거나 유효하지 않습니다",
    "path": "/comments/98765"
}
```

- 403 Forbidden: 삭제 권한이 없는 경우

```json
{
    "success": false,
    "timestamp": "2023-02-22T06:25:08.663Z",
    "status": 403,
    "message": "이 댓글을 삭제할 권한이 없습니다",
    "path": "/comments/98765"
}
```

- 404 Not Found: 요청한 댓글을 찾을 수 없는 경우

```json
{
    "success": false,
    "timestamp": "2023-02-22T06:25:08.663Z",
    "status": 404,
    "message": "댓글을 찾을 수 없습니다",
    "path": "/comments/98765"
}
```

### [PUT] 댓글 좋아요 (/comments/:commentId/likes)

#### **Headers**

Key | Value | Description
-- | -- | --
Authorization | Bearer jwt-access-token | JWT 인증을 위한 액세스 토큰

---

#### **Request**
No request body required.

#### **Response**
**Success (200 OK):**

```json
{
   "success": true,
   "data": {
       "commentId": "98765",
       "likes": 15
   }
}
```

**Exception**
- 401 Unauthorized: 인증되지 않은 사용자가 요청한 경우

```json
{
    "success": false,
    "timestamp": "2023-02-22T06:25:08.663Z",
    "status": 401,
    "message": "인증 토큰이 없거나 유효하지 않습니다",
    "path": "/comments/98765"
}
```

- 404 Not Found: 요청한 댓글을 찾을 수 없는 경우

```json
{
    "success": false,
    "timestamp": "2023-02-22T06:25:08.663Z",
    "status": 404,
    "message": "댓글을 찾을 수 없습니다",
    "path": "/comments/98765/likes"
}

```