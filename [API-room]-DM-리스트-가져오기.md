# DM 리스트 가져오기

## GET /room
### HTTP Request
`GET https://{HOST_URL}/room-service/room`

### Query Parameters
|Header|Type|Description|mandatory|
|---|---|---|---|
||||

### Header Parameters
|Header|Type|Description|mandatory|
|---|---|---|---|
|Authorization|string|Bearer {token}|required|
|Content-Type|string|application/json|required|

## Response
### HTTP 200
|Property|Type|Description|mandatory|
|---|---|---|---|
|isSuccess|boolean|요청 성공 여부|required|
|code|int|응답에 대한 코드|required|
|message|string|응답에 대한 메세지|required|
|result|object|결과값|required|
|result.rooms|array|DM 리스트|required|
|result.rooms[i].userId|integer|유저 ID|required|
|result.rooms[i].profileImage|string|프로필 이미지|없을 경우 null|
|result.rooms[i].nickname|string|닉네임|required|
|result.rooms[i].state|string|접속 정보|required|

#### Response Example
```json
{
    "isSuccess": true,
    "code": 1000,
    "message": "성공",
    "result": {
        "rooms": [
            {
                "userId": "23",
                "profileImage": "www.discord.cloudfront.com/images/users/profile/23/jf8ew3-u18w8-ue8128e.png",
                "nickname": "김희동",
                "state": "online"
            },
            {
                "userId": "3219",
                "profileImage": "www.discord.cloudfront.com/images/users/profile/3219/u18w8-ue8128-43wdq2.png",
                "nickname": "동희김",
                "state": "offline"
            }
        ]
    }
}
```

### HTTP 400