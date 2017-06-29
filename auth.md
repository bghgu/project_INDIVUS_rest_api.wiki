# 회원가입, 카테고리 선택, 로그인(`/`)
---
## 로그인,토큰발급

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /auth | 로그인,토큰발급

### 요청 헤더
~~~
Content-Type: application/json
~~~
### 요청 바디
```json
{
  "username" : "핸드폰번호",
  "password" : "비밀번호"
}
```
### 요청 바디(예시)
```json
{
  "username" : "010-5151-1537",
  "password" : "admin"
}
 ```
### 응답 바디
#### 로그인 성공시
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
#### 로그인 실패시
~~~
LOGIN FAILED
~~~
---