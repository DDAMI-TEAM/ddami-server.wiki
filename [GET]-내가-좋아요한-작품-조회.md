| 메소드 | 경로              | 짧은 설명                 |
| ------ | ----------------- | ------------------------- |
| GET    | /user/like/pieces | 내가 좋아하는 작품을 조회 |



## 요청 헤더

| key            | 설명                        | 타입   | 비고    |
| -------------- | --------------------------- | ------ | ------- |
| X-access-token | 로그인 시 발급받은 jwt 토큰 | String | NonNull |



## 응답 바디

### 성공

```json
{
    "result": 1,
    "likes": [
        {
            "fileUrl": [
                "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1614786723790.jpg",
                "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1614786723811.jpg",
                "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1614786723847.jpg"
            ],
            "_id": "603fb0a674c0d76b5061c5a2",
            "title": "작가가 지정한 제목입니다",
            "author": {
                "_id": "603fae7474c0d76b5061c59f",
                "userId": "stu1",
                "userName": "미대생1"
            }
        }
    ]
}
```



### 실패

- 토큰 없음

```json
{
    "status": 400,
    "result": 0,
    "message": "토큰 값이 없습니다."
}
```

- 없는 회원

```json
{
    "status": 404,
    "result": 0,
    "message": "없어진 계정이거나 없는 계정입니다."
}
```



- 서버 내부 오류

```json
{
    "status": 500,
    "result": 0,
    "message": "서버 내부 오류"
}
```