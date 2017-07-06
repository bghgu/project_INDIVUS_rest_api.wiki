# 알림(`/notice`)
---
## 알림 메세지 조회

메소드 | 경로 | 짧은 설명
--- | --- | ---
GET | / | 알림 목록

### 요청 헤더
~~~
Content-Type : application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~
### 응답 바디
#### 알림 목록
```json
{
    "result": [
        {
            "notice_id": 1,
            "opponent_ID": 79,
            "date": "2017-07-05T04:23:37.000Z",
            "username": "이태우",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "Posts",
            "to_id": 161,
            "from_type": "Comments",
            "from_id": 3,
            "text": "이태우님이 배다슬님의 컨텐츠에 댓글을 달았습니다."
        },
        {
            "notice_id": 2,
            "opponent_ID": 80,
            "date": "2017-07-05T04:23:37.000Z",
            "username": "여윤임",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "Posts",
            "to_id": 161,
            "from_type": "CommentDetails",
            "from_id": 3,
            "text": "여윤임님이 배다슬님의 컨텐츠의 댓글에 답글을 달았습니다."
        },
        {
            "notice_id": 3,
            "opponent_ID": 81,
            "date": "2017-07-05T04:23:37.000Z",
            "username": "이승연",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "Posts",
            "to_id": 161,
            "from_type": "Collections",
            "from_id": 1,
            "text": "이승연님이 배다슬님의 컨텐츠를 컬렉션에 수집했습니다."
        },
        {
            "notice_id": 4,
            "opponent_ID": 82,
            "date": "2017-07-05T05:16:58.000Z",
            "username": "황유선",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "Posts",
            "to_id": 161,
            "from_type": "PostLikes",
            "from_id": 3,
            "text": "황유선님이 배다슬님의 컨텐츠에 놀라움을 표현했습니다!"
        },
        {
            "notice_id": 5,
            "opponent_ID": 83,
            "date": "0000-00-00 00:00:00",
            "username": "이충엽",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg"
        },
        {
            "notice_id": 6,
            "opponent_ID": 84,
            "date": "0000-00-00 00:00:00",
            "username": "서동욱",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "Following",
            "to_id": 84,
            "from_type": null,
            "from_id": null,
            "text": "서동욱님이 배다슬님을 팔로우하기 시작했습니다."
        },
        {
            "notice_id": 7,
            "opponent_ID": 85,
            "date": "0000-00-00 00:00:00",
            "username": "이지용",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg"
        },
        {
            "notice_id": 8,
            "opponent_ID": 86,
            "date": "0000-00-00 00:00:00",
            "username": "이채은",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg"
        },
        {
            "notice_id": 11,
            "opponent_ID": 82,
            "date": "2017-07-05T06:27:40.000Z",
            "username": "황유선",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "Comments",
            "to_id": 3,
            "from_type": "CommentDetails",
            "from_id": 2,
            "text": "황유선님이 배다슬님의 컨텐츠의 댓글에 답글을 달았습니다."
        },
        {
            "notice_id": 12,
            "opponent_ID": 83,
            "date": "2017-07-05T06:27:40.000Z",
            "username": "이충엽",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "Comments",
            "to_id": 3,
            "from_type": "CommentLikes",
            "from_id": null,
            "text": "이충엽님이 배다슬님의 댓글에 놀라움을 표현했습니다."
        },
        {
            "notice_id": 13,
            "opponent_ID": 84,
            "date": "2017-07-05T06:27:40.000Z",
            "username": "서동욱",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "CommentDetails",
            "to_id": 2,
            "from_type": "CommentDetailLikes",
            "from_id": null,
            "text": "서동욱님이 배다슬님의 컨텐츠의 댓글에 답글을 달았습니다."
        },
        {
            "notice_id": 14,
            "opponent_ID": 85,
            "date": "2017-07-05T06:27:40.000Z",
            "username": "이지용",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "Following",
            "to_id": 85,
            "from_type": "",
            "from_id": null,
            "text": "이지용님이 배다슬님을 팔로우하기 시작했습니다."
        },
        {
            "notice_id": 15,
            "opponent_ID": 86,
            "date": "2017-07-05T06:27:40.000Z",
            "username": "이채은",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
            "to_type": "Following",
            "to_id": 86,
            "from_type": null,
            "from_id": null,
            "text": "이채은님이 배다슬님을 팔로우하기 시작했습니다."
        },
        {
            "notice_id": 30,
            "opponent_ID": 78,
            "date": "2017-07-05T19:34:13.000Z",
            "username": "배다슬",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "Posts",
            "to_id": 176,
            "from_type": "Comments",
            "from_id": 34,
            "text": "배다슬님이 배다슬님의 컨텐츠에 댓글을 달았습니다."
        },
        {
            "notice_id": 31,
            "opponent_ID": 78,
            "date": "2017-07-05T19:37:35.000Z",
            "username": "배다슬",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "Posts",
            "to_id": 176,
            "from_type": "Comments",
            "from_id": 35,
            "text": "배다슬님이 배다슬님의 컨텐츠에 댓글을 달았습니다."
        },
        {
            "notice_id": 32,
            "opponent_ID": 151,
            "date": "2017-07-05T20:25:21.000Z",
            "username": "이태우sad",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
            "to_type": "Posts",
            "to_id": 124,
            "from_type": "PostLikes",
            "from_id": null,
            "text": "이태우sad님이 배다슬님의 컨텐츠에 놀라움을 표현했습니다!"
        },
        {
            "notice_id": 33,
            "opponent_ID": 151,
            "date": "2017-07-05T20:27:04.000Z",
            "username": "이태우sad",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
            "to_type": "Posts",
            "to_id": 124,
            "from_type": "PostLikes",
            "from_id": null,
            "text": "이태우sad님이 배다슬님의 컨텐츠에 놀라움을 표현했습니다!"
        },
        {
            "notice_id": 34,
            "opponent_ID": 151,
            "date": "2017-07-05T20:27:08.000Z",
            "username": "이태우sad",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
            "to_type": "Posts",
            "to_id": 125,
            "from_type": "PostLikes",
            "from_id": null,
            "text": "이태우sad님이 배다슬님의 컨텐츠에 놀라움을 표현했습니다!"
        },
        {
            "notice_id": 35,
            "opponent_ID": 151,
            "date": "2017-07-05T20:39:39.000Z",
            "username": "이태우sad",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
            "to_type": "Posts",
            "to_id": 125,
            "from_type": "PostLikes",
            "from_id": null,
            "text": "이태우sad님이 배다슬님의 컨텐츠에 놀라움을 표현했습니다!"
        },
        {
            "notice_id": 36,
            "opponent_ID": 151,
            "date": "2017-07-05T20:39:50.000Z",
            "username": "이태우sad",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
            "to_type": "Posts",
            "to_id": 125,
            "from_type": "PostLikes",
            "from_id": null,
            "text": "이태우sad님이 배다슬님의 컨텐츠에 놀라움을 표현했습니다!"
        },
        {
            "notice_id": 37,
            "opponent_ID": 151,
            "date": "2017-07-05T20:39:54.000Z",
            "username": "이태우sad",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
            "to_type": "Posts",
            "to_id": 126,
            "from_type": "PostLikes",
            "from_id": null,
            "text": "이태우sad님이 배다슬님의 컨텐츠에 놀라움을 표현했습니다!"
        },
        {
            "notice_id": 38,
            "opponent_ID": 151,
            "date": "2017-07-05T20:39:59.000Z",
            "username": "이태우sad",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1498998990983.jpg",
            "to_type": "Posts",
            "to_id": 126,
            "from_type": "PostLikes",
            "from_id": null,
            "text": "이태우sad님이 배다슬님의 컨텐츠에 놀라움을 표현했습니다!"
        },
        {
            "notice_id": 39,
            "opponent_ID": 78,
            "date": "2017-07-05T20:42:41.000Z",
            "username": "배다슬",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "Comments",
            "to_id": 10,
            "from_type": "CommentLikes",
            "from_id": null,
            "text": "배다슬님이 배다슬님의 댓글에 놀라움을 표현했습니다."
        },
        {
            "notice_id": 40,
            "opponent_ID": 78,
            "date": "2017-07-05T20:42:58.000Z",
            "username": "배다슬",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "CommentDetails",
            "to_id": 13,
            "from_type": "CommentDetailLikes",
            "from_id": null,
            "text": "배다슬님이 배다슬님의 컨텐츠의 댓글에 답글을 달았습니다."
        },
        {
            "notice_id": 41,
            "opponent_ID": 78,
            "date": "2017-07-05T20:49:33.000Z",
            "username": "배다슬",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "CommentDetails",
            "to_id": 13,
            "from_type": "CommentDetailLikes",
            "from_id": null,
            "text": "배다슬님이 배다슬님의 컨텐츠의 댓글에 답글을 달았습니다."
        },
        {
            "notice_id": 43,
            "opponent_ID": 78,
            "date": "2017-07-06T07:10:29.000Z",
            "username": "배다슬",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "Posts",
            "to_id": 116,
            "from_type": "Collections",
            "from_id": 1,
            "text": "배다슬님이 배다슬님의 컨텐츠를 컬렉션에 수집했습니다."
        },
        {
            "notice_id": 44,
            "opponent_ID": 78,
            "date": "2017-07-06T07:42:20.000Z",
            "username": "배다슬",
            "profile_photo": "https://ektmf1993.s3.ap-northeast-2.amazonaws.com/1495374643112.jpg",
            "to_type": "Comments",
            "to_id": 9,
            "from_type": "CommentDetails",
            "from_id": 32,
            "text": "배다슬님이 배다슬님의 컨텐츠의 댓글에 답글을 달았습니다."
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
## 알림 삭제

메소드 | 경로 | 짧은 설명
--- | --- | ---
POST | / | 알림 삭제

### 요청 헤더
~~~
Content-Type: application/json
Authorization : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo2NywiaWF0IjoxNDk4Nzg1NTA3LCJleHAiOjE1MDEzNzc1MDd9.UPaZF1eLlc_6CN6VkJpPMsIT6ktbg30CpuYhTQSG80M
~~~
### 요청 바디
```json
{
	"notice_id" : 5
}
```
### 응답 바디
#### 컨텐츠 수정 성공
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
