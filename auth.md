# 회원가입, 카테고리 선택, 로그인(`/`)
---
## 회원가입

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /signup | 회원가입

### 요청 헤더
~~~
Content-Type: application/json
~~~
### 요청 바디
```json
{
	"email" : "bghgu@naver.com",
	"password" : "1234",
	"username" : "ds"
}
```
### 응답 바디
#### 회원가입 성공 시
##### token : api 접근을 위해 필요 
##### count : 최초 로그인 여부 -> 최초 로그인 false 라면 비밀번호 변경창 보여줄 것
```json
{
   "token":"eyJhbGciOiJIUzUxMiJ9.eyJhdWRpZW5jZSI6IndlYiIsImxvZ2luSWQiOiIwMTAtNTE1MS0xNTM3Ii
   wiY3JlYXRlZCI6MTQ4NzQ4NzgxNDM5MiwibmFtZSI6Iuq5gOuPhO2YlSIsImV4cCI6MTQ4ODA5MjYxNCwic3RhdH
   VzIjoi7J2867CY7ZqM7JuQIn0.lAMnL9VB5xDPxpFCGtFNArZETjkaLOv5wf0mkFjkOIan2kIDh8mQH4ef67-UhwpVtwm0ywzt0r82Fca07toehw",
   "count": false
}
 ```
#### 중복된 이메일
```json
{
    "message": "email already exists"
}
```
#### 중복된 username
```json
{
    "message": "username already exists"
}
```
---