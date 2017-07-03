# 컨텐츠(`/post`)
---
## 컨텐츠 작성

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /post/write | 컨텐츠 작성

### 요청 헤더
~~~
Content-Type : application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~
### 요청 바디
```json
{
	"title" : "제목",
	"sub_title" : "부제",
	"explain" : "시놉시스",
	"category_id" : "카테고리 번호",
	"detail_categories" : [12, 15, 20],
	"content_type" : "0은 단편, 1은 시리즈 물",
	"content" : "내용, 아직 작업중",
	"comment" : "크리에이터의 말",
	"card_cover" : "커버 이미지 파일, form-data형식"
}
```
### 요청 바디
```json
{
	"title" : "디지몬 어드벤처",
	"sub_title" : "안녕 디지몬",
	"explain" : "선택받은 아이들",
	"category_id" : "1",
	"detail_categories" : [30, 23, 11],
	"content_type" : "1",
	"content" : "안녕 디지몬 내꿈을 꾸면서 잠이들래",
	"comment" : "디지몬 친구들",
	"card_cover" : "아구몬.jpg(이미지 파일)"
}
```
### 응답 바디
#### 컨텐츠 작성 성공
```json
{
    "message": "create success"
}
```
#### 토큰 검증 실패
```json
{
    "message": "access denied"
}
```
---
## 컨텐츠 수정

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /modify | 컨텐츠 수정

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
#### 컨텐츠 수정 성공
```json
{
    "message": "write success"
}
```
#### 토큰 검증 실패
```json
{
    "message": "access denied"
}
```
---
## 컨텐츠 삭제

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /drop | 회원가입 탈퇴
### 요청 헤더
~~~
Content-Type: application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~
### 요청 바디
```json
{
	"post_id" : 15
}
```
### 응답 바디
##### 컨텐츠 삭제 성공, 해당 컨텐츠의 댓글 및 컬렉션에 담긴 포스트 까지 삭제
```json
{
    "message": "delete success"
}
 ```
#### 토큰 검증 실패
```json
{
    "message": "access denied"
}
```
---
## 컨텐츠 상세 조회

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /view | 컨텐츠 상세 조회
### 요청 헤더
~~~
Content-Type: application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~
### 요청 바디
```json
{
	"post_id" : 76
}
```
### 응답 바디
##### 상세 글 내용
```json
{
    "result": [
        {
            "ID_creator": 78,
            "post_id": 76,
            "title": "디지몬 어드벤처",
            "sub_title": "아구몬 진화",
            "explain": "선택받은 아이들",
            "content": "안녕 디지몬",
            "comment": "안녕 디지몬 내꿈을 꾸면서 잠이들래",
            "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1499002297177.jpg",
            "content_type": 0,
            "posting_date": "2017-06-30T23:40:02.000Z",
            "like_counts": 1000,
            "category_id": 1,
            "collection_counts": 123,
            "username": "ds",
            "jobs": "개발자",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "comment_counts": 15,
            "recommends": [
                {
                    "post_id": 76,
                    "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1499002297177.jpg",
                    "title": "디지몬 어드벤처",
                    "sub_title": "아구몬 진화"
                },
                {
                    "post_id": 82,
                    "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498915387386.jpg",
                    "title": "1",
                    "sub_title": "1"
                },
                {
                    "post_id": 116,
                    "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1499002297177.jpg",
                    "title": "디지몬 어드벤처",
                    "sub_title": "안녕 디지몬"
                },
                {
                    "post_id": 77,
                    "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498898403353.jpg",
                    "title": "1",
                    "sub_title": "1"
                },
                {
                    "post_id": 83,
                    "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498915388032.jpg",
                    "title": "1",
                    "sub_title": "1"
                },
                {
                    "post_id": 117,
                    "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498974467624.jpg",
                    "title": "제목",
                    "sub_title": "부제"
                },
                {
                    "post_id": 78,
                    "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498898403726.jpg",
                    "title": "1",
                    "sub_title": "1"
                },
                {
                    "post_id": 84,
                    "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498915388709.jpg",
                    "title": "1",
                    "sub_title": "1"
                },
                {
                    "post_id": 118,
                    "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498974503957.jpg",
                    "title": "제목",
                    "sub_title": "부제"
                }
            ]
        }
    ]
}
 ```
##### 존재하지 않는 포스트
```json
{
    "message": "no post"
}
 ```
#### 토큰 검증 실패
```json
{
    "message": "access denied"
}
```
---
## 컨텐츠 시리즈 보기

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /view-series | 현재 컨텐츠 시리즈
### 요청 헤더
~~~
Content-Type: application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~
### 요청 바디
```json
{
	"post_id" : 76,
	"title" : "디지몬 어드벤처"
}
```
### 응답 바디
##### 상세 글 내용
```json
{
    "result": [
        {
            "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1499002297177.jpg",
            "title": "디지몬 어드벤처",
            "sub_title": "아구몬 진화",
            "view_counts": 0,
            "posting_date": "2017-06-30T23:40:02.000Z"
        },
        {
            "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1499002297177.jpg",
            "title": "디지몬 어드벤처",
            "sub_title": "안녕 디지몬",
            "view_counts": 0,
            "posting_date": "2017-07-01T06:27:05.000Z"
        }
    ]
}
 ```
##### 존재하지 않는 포스트
```json
{
    "message": "no series"
}
 ```
#### 토큰 검증 실패
```json
{
    "message": "access denied"
}
```
---
