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
##### id : 카테고리 선택을 위해 필요
```json
{
    "message": "success",
    "id": 28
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
---
## 카테고리 조회

메소드 | 경로 | 짧은 설명
--- | --- | ---
GET | /selectCategory | 카테고리 조회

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
##### id : 카테고리 선택을 위해 필요
```json
{
    "message": "success",
    "id": 28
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