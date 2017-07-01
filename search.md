# 검색(`/`)
---
## 제목 검색

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /title-search | 제목 검색

### 요청 헤더
~~~
Content-Type : application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~
### 요청 바디
```json
{
	"keyword" : "어벤저스"
}
```
### 응답 바디
#### 작업중
```json
{
    "result": [
        {
            "ID_creator": 78,
            "post_id": 96,
            "title": "어벤저스ㄴ",
            "sub_title": "2",
            "explain": "2",
            "content": "2",
            "comment": "2",
            "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498918050987.jpg",
            "content_type": 2,
            "posting_date": "2017-07-01T05:07:31.000Z",
            "like_counts": 0,
            "category_id": 2,
            "collection_count": 0
        },
        {
            "ID_creator": 78,
            "post_id": 97,
            "title": "어벤저스ㄴ",
            "sub_title": "2",
            "explain": "2",
            "content": "2",
            "comment": "2",
            "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498918183834.jpg",
            "content_type": 2,
            "posting_date": "2017-07-01T05:09:45.000Z",
            "like_counts": 0,
            "category_id": 2,
            "collection_count": 0
        },
        {
            "ID_creator": 78,
            "post_id": 98,
            "title": "어벤저스ㄴ",
            "sub_title": "2",
            "explain": "2",
            "content": "2",
            "comment": "2",
            "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498918293071.jpg",
            "content_type": 2,
            "posting_date": "2017-07-01T05:11:33.000Z",
            "like_counts": 0,
            "category_id": 2,
            "collection_count": 0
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
## 작업중

메소드 | 경로 | 짧은 설명
--- | --- | ---
작업중 | /작업중 | 작업중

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
#### 작업중
```json
{
    작업중
}
```
#### 토큰 검증 실패
```json
{
    "message": "access denied"
}
```
---
## 작업중

메소드 | 경로 | 짧은 설명
--- | --- | ---
작업중 | /작업중 | 작업중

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
##### 작업중
```json
{
    작업중
}
 ```
#### 토큰 검증 실패
```json
{
    "message": "access denied"
}
```
---
## 작업중

메소드 | 경로 | 짧은 설명
--- | --- | ---
작업중 | /작업중 | 작업중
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
##### 작업중
```json
{
    작업중
}
 ```
#### 토큰 검증 실패
```json
{
    "message": "access denied"
}
```
---
