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
|isSuccess|boolean||required|
|code|int||required|
|message|string||required|
|result|object||required|
|result.rooms|list||required|

#### Response Example
```json

```

### HTTP 400