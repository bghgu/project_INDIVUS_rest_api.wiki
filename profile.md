# 프로필(`/profile`)
---
## 프로필 조회

메소드 | 경로 | 짧은 설명
--- | --- | ---
GET | /profile/view | 프로필 조회

### 요청 헤더
~~~
Content-Type : application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~
### 응답 바디
#### 프로필 조회 성공
```json
{
    "result": [
        {
            "ID": 67,
            "profile_photo": null,
            "name": null,
            "jobs": null,
            "birth": null,
            "tel": null,
            "active_Area": null,
            "like_counts": 0,
            "condition_message": null,
            "awards": null,
            "gender": null,
            "page": null,
            "background_Image": null
        }
    ]
}
```
#### 토큰 검증 실패
```json
{
    "message": "access denied"
}
```
---
## 프로필 수정

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /modify | 프로필 수정

### 요청 헤더
~~~
Content-Type: application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~
### 요청 바디
```json
{
	작업중
}
```
### 응답 바디
#### 프로필 수정 성공
```json
{
    "message": "modified success"
}
 ```
#### 토큰 검증 실패
```json
{
    "message": "access denied"
}
```
---
## 회원가입 탈퇴

메소드 | 경로 | 짧은 설명
--- | --- | ---
GET | /drop | 회원가입 탈퇴
### 요청 헤더
~~~
Content-Type: application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~
### 응답 바디
##### category_like가 높은 순서대로 출력
```json
{
    "result": [
        {
            "category_id": 0,
            "category_name": "default",
            "category_like": 0,
            "category_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg"
        },
        {
            "category_id": 1,
            "category_name": "수필",
            "category_like": 0,
            "category_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg"
        },
        {
            "category_id": 2,
            "category_name": "일러스트",
            "category_like": 0,
            "category_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg"
        },
        {
            "category_id": 3,
            "category_name": "소설",
            "category_like": 0,
            "category_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg"
        },
        {
            "category_id": 4,
            "category_name": "사진",
            "category_like": 0,
            "category_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg"
        },
        {
            "category_id": 5,
            "category_name": "디자인",
            "category_like": 0,
            "category_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg"
        },
        {
            "category_id": 6,
            "category_name": "비디오",
            "category_like": 0,
            "category_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg"
        }
    ]
}
 ```
## 카테고리 선택

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /selectCategory | 카테고리 선택

### 요청 헤더
~~~
Content-Type: application/json
~~~
### 요청 바디
```json
{
	"id" : 28,
	"categories" : [1, 2, 3, 4, 5] 
}
```
### 요청 바디
```json
{
	"id" : 28,
	"categories" : [0] 
}
```
### 응답 바디
#### 카테고리 선택 성공
```json
{
    "message": "Signup success"
}
 ```
#### 중복된 카테고리 선택 
```json
{
    "message": "Signup fail"
}
```
---
## 로그인

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /login | 로그인

### 요청 헤더
~~~
Content-Type: application/json
~~~
### 요청 바디
```json
{
	"email" : "bghgu@naver.com",
	"password" : "1234"
}
```
### 응답 바디
#### 카테고리 선택 성공
##### token을 header의 Authorization에 넣어서 통신해야 한다
```json
{
    "message": "login success",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjozLCJpYXQiOjE0OTg3MTMxMjIsImV4cCI6MTUwMTMwNTEyMn0.bahoerjlnT8dJXVaqlsGhIgx6hDalLqkuBJee4a2Pto"
}
 ```
#### 잘못된 비밀번호
```json
{
    "message": "wrong password"
}
```
#### 잘못된 이메일
```json
{
    "message": "wrong email"
}
```
---