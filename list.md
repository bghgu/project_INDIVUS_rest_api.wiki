# 리스트(`/list`)
---
## 카테고리 리스트 조회

메소드 | 경로 | 짧은 설명
--- | --- | ---
GET | /category-list | 카테고리 리스트 조회(좋아요 내림차순)

### 요청 헤더
~~~
Content-Type : application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~

### 응답 바디
#### 카테고리 리스트 조회 성공
```json
{
	"result": [
	    {
	      	"category_id": 5,
	      	"category_name": "사진",
	      	"category_like": 123123,
	      	"category_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1499174662491.png"
	    },
	    {
	      	"category_id": 2,
	      	"category_name": "에세이",
	      	"category_like": 1000,
	      	"category_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1499174662476.png"
	    },
	    {
	      	"category_id": 4,
	      	"category_name": "일러스트",
	      	"category_like": 300,
	      	"category_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1499174662488.png"
	    },
	    {
	      	"category_id": 3,
	      	"category_name": "매거진",
	      	"category_like": 200,
	      	"category_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1499174662481.png"
	    },
	    {
	      	"category_id": 6,
	      	"category_name": "디자인",
	      	"category_like": 123,
	      	"category_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1499174662491.png"
	    },
	    {
	      	"category_id": 1,
	      	"category_name": "소설",
	      	"category_like": 100,
	      	"category_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1499174662472.png"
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

## 카테고리 리스트 조회

메소드 | 경로 | 짧은 설명
--- | --- | ---
GET | /keycard-list | 키카드 리스트 조회(좋아요 내림차순)

### 요청 헤더
~~~
Content-Type : application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~

### 응답 바디
#### 키카드 리스트 조회 성공
```json
{
	"result": [
		{
      		"keycard_id": 1,
      		"keycard_name": "판타지",
      		"like_counts": 0,
      		"keycard_image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1499174662491.png"
    	},
    	{
      		"keycard_id": 2,
      		"keycard_name": "SF",
      		"like_counts": 0,
      		"keycard_image": "https://s3.ap-northeast-2.amazonaws.com/ektmf1993/SF.png"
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
## 키카드 추가(작업중)

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /add | 키카드 추가


### 요청 헤더
~~~
Content-Type : application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~
### 요청 바디
```json
{
	"keycard_name" : "만들고싶은 키카드 이름"
}
```
### 응답 바디
#### 클로젯에 선택한 카테고리, 키카드 추가 성공
```json
{
    "message": "작업중"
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
