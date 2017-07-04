# 클로젯(`/closet`)
---
## 클로젯 보기

메소드 | 경로 | 짧은 설명
--- | --- | ---
GET | /view | 클로젯 보기

### 요청 헤더
~~~
Content-Type : application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~

### 응답 바디
#### 해당 ID의 클로젯
```json
{
	"result": [
		{
	      	"ID": 78,
	      	"category_id": 5
	    },
	    {
	      	"ID": 78,
	      	"keycard_id": 1
	    }
  	]
}
```
#### 존재하지 않는 ID일 경우
```json
{
    "message": "ID does not exist"
}
```
#### 토큰 검증 실패
```json
{
    "message": "access denied"
}
```
---

## 클로젯 추가(카테고리, 키카드 전체 보여주는 )

메소드 | 경로 | 짧은 설명
--- | --- | ---
GET | /add | 클로젯에서 +버튼을 누르면 카테고리와 키카드 전체를 보여주는 창

### 요청 헤더
~~~
Content-Type : application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~

### 응답 바디
#### 카테고리, 키카드 전체 보여주기 성공
```json
{
	"result": [
		{
	      	"category_id": 6,
	      	"category_name": "디자인",
	      	"category_like": 123,
	      	"category_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg"
	    },
	    {
	      	"keycard_id": 1,
	      	"keycard_name": "판타지",
	      	"like_counts": 0,
	      	"keycard_image": null
	    }
	]
}
```
#### 카테고리, 키카드 전체 보여주기 실패
```json
{
    "message": "category, list view failed"
}
```
#### 토큰 검증 실패
```json
{
    "message": "access denied"
}
```
---
## 클로젯 추가

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /add | 원하는 카테고리와 키카드 선택해서 추가(중복선택 가능)


### 요청 헤더
~~~
Content-Type : application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~
### 요청 바디
```json
{
	"category_id" : 6,
	"keycard_id" : 10,
	"keycard_id" : 15
}
```
### 응답 바디
#### 클로젯에 선택한 카테고리, 키카드 추가 성공
```json
{
    "message": "closet add success"
}
```
#### 클로젯에 선택한 카테고리, 키카드 추가 실패
```json
{
    "message": "closet add failed"
}
```
#### 토큰 검증 실패
```json
{
    "message": "access denied"
}
```
---
