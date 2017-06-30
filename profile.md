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
##### 회원탈퇴 성공, 회원과 관련된 모든 데이터가 삭제
```json
{
    "message": "drop success"
}
 ```
#### 토큰 검증 실패
```json
{
    "message": "access denied"
}
```
---