# 검색(`/search`)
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
	"keyword" : "디지몬 어드벤처"
}
```
### 응답 바디
#### 해당 제목 게시글 출력
```json
{
    "result": [
        {
            "ID_creator": 78,
            "post_id": 76,
            "title": "디지몬 어드벤처",
            "sub_title": "아구몬 진화",
            "explain": "선택받은 아이들",
            "comment": "안녕 디지몬 내꿈을 꾸면서 잠이들래",
            "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1499002297177.jpg",
            "content_type": 1,
            "posting_date": "2017-06-30T23:40:02.000Z",
            "like_counts": 1000,
            "category_id": 1,
            "collection_counts": 123,
            "view_counts": 123,
            "jobs": "개발자",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "username": "배다슬",
            "comment_counts": 15
        },
        {
            "ID_creator": 78,
            "post_id": 116,
            "title": "디지몬 어드벤처",
            "sub_title": "안녕 디지몬",
            "explain": "선택받은 아이들",
            "comment": "디지몬 친구들",
            "card_cover": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1499002297177.jpg",
            "content_type": 1,
            "posting_date": "2017-07-01T06:27:05.000Z",
            "like_counts": 4,
            "category_id": 1,
            "collection_counts": 0,
            "view_counts": 0,
            "jobs": "개발자",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "username": "배다슬",
            "comment_counts": 3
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
## 크리에이터 검색

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | /creator-search | 크리에어터 검색

### 요청 헤더
~~~
Content-Type: application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~
### 요청 바디
```json
{
	"keyword" : "ds"
}
```
### 응답 바디
#### 크리어이터 결과 출력
```json
{
    "result": [
        {
            "ID": 79,
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "name": "이태우",
            "jobs": "개발자",
            "birth": null,
            "tel": null,
            "active_Area": "서울",
            "like_counts": 101,
            "condition_message": "나는 개발자다",
            "awards": null,
            "gender": 0,
            "page": null,
            "background_Image": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "username": "이태우",
            "follower_counts": 3
        },
        {
            "ID": 87,
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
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
            "background_Image": null,
            "username": "태우",
            "follower_counts": 0
        },
        {
            "ID": 88,
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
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
            "background_Image": null,
            "username": "김태우",
            "follower_counts": 0
        },
        {
            "ID": 89,
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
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
            "background_Image": null,
            "username": "송태우",
            "follower_counts": 0
        },
        {
            "ID": 91,
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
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
            "background_Image": null,
            "username": "박태우",
            "follower_counts": 0
        },
        {
            "ID": 92,
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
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
            "background_Image": null,
            "username": "엿태우",
            "follower_counts": 0
        },
        {
            "ID": 112,
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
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
            "background_Image": null,
            "username": "여태우",
            "follower_counts": 0
        },
        {
            "ID": 140,
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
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
            "background_Image": null,
            "username": "임태우",
            "follower_counts": 0
        },
        {
            "ID": 141,
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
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
            "background_Image": null,
            "username": "배태우",
            "follower_counts": 0
        },
        {
            "ID": 151,
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
            "name": "이태우",
            "jobs": "개발자",
            "birth": null,
            "tel": null,
            "active_Area": "서울",
            "like_counts": 0,
            "condition_message": "나는 이태우다",
            "awards": null,
            "gender": 0,
            "page": null,
            "background_Image": null,
            "username": "이태우sad",
            "follower_counts": 0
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