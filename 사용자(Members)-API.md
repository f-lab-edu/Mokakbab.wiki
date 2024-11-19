## Members
| Method | Endpoint         | Description                                |
|--------|------------------|--------------------------------------------|
| GET    | /:memberId       | 특정 사용자 정보 가져오기                        |
| PATCH    | /:memberId       | 특정 사용자 정보 수정                           |
| PATCH    | /:memberId/profile-image       | 특정 사용자 프로필 이미지 수정                           |

***

### [GET] 사용저 정보 조회 /members/:memberId

#### **Headers**

Key | Value | Description
-- | -- | --
Authorization | Bearer jwt-access-token | JWT 인증을 위한 액세스 토큰


---

#### **Request**
No request body required

#### **Response**
**Success (200 OK):**

```json
{
   "data": true
}
```