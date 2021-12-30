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
|code|integer|응답에 대한 코드|required|
|message|string|응답에 대한 메세지|required|
|result|object|결과값|required|
|result.rooms|array|DM 리스트|required|
|result.rooms[i].roomId|integer|채팅방 ID|required|
|result.rooms[i].accountId|integer|유저 ID|그룹 메세지의 경우 null|
|result.rooms[i].profileImage|string|프로필 이미지|없을 경우 null|
|result.rooms[i].nickname|string|닉네임|required|
|result.rooms[i].count|integer|그룹 인원 수|required, 1:1의 경우 count는 2|
|result.rooms[i].state|string|접속 정보|그룹 메세지의 경우 null|

#### Response Example
```json
{
    "isSuccess": true,
    "code": 1000,
    "message": "성공",
    "result": {
        "rooms": [
            {
                "roomId": 925273436,
                "accountId": "23",
                "profileImage": "www.discord.cloudfront.com/images/users/profile/23/jf8ew3-u18w8-ue8128e.png",
                "nickname": "김희동",
                "count": 2,
                "state": "online"
            },
            {
                "roomId": 273436321,
                "accountId": null,
                "profileImage": null,
                "nickname": "김희동, 박병찬",
                "count": 3,
                "state": null
            }
        ]
    }
}
```

### HTTP 400