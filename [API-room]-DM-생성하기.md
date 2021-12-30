# DM 생성하기
## POST /room
### HTTP Request
`POST https://{HOST_URL}/room-service/room`

### Header Parameters
|Header|Type|Description|mandatory|
|---|---|---|---|
|Authorization|string|Bearer {token}|required|
|Content-Type|string|application/json|required|

### Request Body
|Property|Type|Description|mandatory|
|---|---|---|---|
|users|array|유저 ID 리스트|required|

#### Rquest Body Example
```json
{
    "users": [45, 231312, 54389432]
}
```

## Response
### HTTP 200
|Property|Type|Description|mandatory|
|---|---|---|---|
|isSuccess|boolean|요청 성공 여부|required|
|code|integer|응답에 대한 코드|required|
|message|string|응답에 대한 메세지|required|
|result|object|결과값|required|
|result.roomId|integer|채팅방 ID|required|

#### Response Example
```json
{
    "isSuccess": true,
    "code": 1000,
    "message": "성공",
    "result": {
        "roomId": 21321321
    }
}
```

### HTTP 400