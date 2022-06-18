### dhyeon's lagacy


login
```
parameter
{
	"code": string
}
```
return
```
{
  "data": {
		"token": string,
		"isSigned": bool,
		"secondAuth": bool,
	},
	"success": bool,
  "messgae": string
}
```
/nickname/{nickname}

parameter
```
{
}
```
return
```
{
  "data": {
		"isExist": bool
	},
	"success": bool,
  "messgae": string
}
```
/user

/user

본인 데이터의 경우

POST

body

```
{
	"nickname": string,
	"imageData": {}
}
```
return
```
{
	"success": bool,
  "messgae": string
}
```
PUT
body
```
{
	"nickname": string,
	"imageData": {}
}
```
nickname or imageData
return
```
{
	"success": bool,
  "messgae": string
}
```
/user/{id}

다른 유저의 경우

GET

parameter
```
{
}
```
return
```
{
  "data": {
		"nickname": string,
		"level": number,
		"score": [1, 1], // 승, 패
		"radder": [number, number],
		"profileImage": string,
	},
	"success": bool,
  "messgae": string
}
```
/user/detail

/user/detail/{id}

parameter
```
{
	"chattingRoomId": string | number
}
```
return
```
{
  "data": {
		"isFriend": bool,
		"isBlocked": bool,
		"role": number,
	},
	"success": bool,
  "messgae": string
}
```
/record

/record

parameter
```
{
}
```
return
```
{
  "data": [
		{
			"isRadder": bool,
			"score": bool,
			"opponent": string
		}, 
		{...}
	],
	"success": bool,
  "messgae": string
}
```
최신순, 최대 10개까지




***
### secondAuth

GET

users/email

parameter
```
{
"email" : string
}
```
return
```
bool
```

POST

users/emailVerify

parameter
```
"code" : number
```
return
```
"success" : bool
```

POST

users/emailAuthSetup

parameter
```
```
return
```
```

***

socket으로 관리해야하는 데이터

- 전체 유저 리스트
    - (온라인, 오프라인, 게임중)
- 전체 게임방 리스트
    - 게임중, 대기중
    - 인원수
    - 방 제목
    - 비공개, 공개
- 전체 채팅방 리스트
    - 인원수
    - 방 제목
    - 비공개, 공개
- 참여중인 채팅방 리스트
    - 인원수
    - 방 제목
    - 비공개, 공개
- 채팅방
    - 참여 유저 리스트
    - 방 소유자/ 관리자
- 게임방
---
---



#  Auth
###  POST /auth/signup
- request body
```
{
// user informations //
"token": string
}
```
- query parameters
```
```
- response body
```
{
"success": bool,
"message": string
}
```
---
#  Users
...






---
##  api spec form example
###  method uri
- request body
```
{
  "key": "value",
}
```
- query parameters
```
  - parameter1
    - type: string
    - required: true
    - default: "test"
    - description: "use for get access token"
  - parameter2
    - type: number
    - required: false
    - default: 42
    - description: memo
```
- response body
```
{
  "key": "value",
}
```