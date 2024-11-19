## Members
| Method | Endpoint         | Description                                |
|--------|------------------|--------------------------------------------|
| GET    | members/:memberId       | 특정 사용자 정보 가져오기                        |
| PATCH    | members/:memberId       | 특정 사용자 정보 수정                           |
| PATCH    | members/:memberId/profile-image       | 특정 사용자 프로필 이미지 수정      |
| GET    | members/blocks       | 차단된 사용자 리스트 조회      |
| POST    | members/blocks       | 특정 사용자를 차단      |
| DELETE    | members/blocks/:blockId       | 특정 사용자를 차단 해제      |



***

### [GET] 사용저 정보 조회 /members/:memberId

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
   "data": {
       "memberId": "12345",
       "name": "John Doe",
       "email": "john.doe@example.com",
       "profileImage": "https://example.com/profile-image.jpg",
       "createdAt": "2024-01-01T12:00:00Z",
       "updatedAt": "2024-11-19T12:00:00Z"
   }
}

```