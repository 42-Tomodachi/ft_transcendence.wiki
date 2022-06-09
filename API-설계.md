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