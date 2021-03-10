| 메소드 | 경로         | 짧은 설명              |
| ------ | ------------ | ---------------------- |
| GET    | /user/atelier/:userId | 해당하는 미대생 아이디(userId)의 작업실을 불러옵니다 |



## 요청 헤더

| key            | 설명                        | 타입   | 비고    |
| -------------- | --------------------------- | ------ | ------- |
| X-access-token | 로그인 시 발급받은 jwt 토큰 | String | NonNull |



## 응답 바디

| key             | 설명                     |
| --------------- | ------------------------ |
| status          | 상태코드                 |
| result          | 성공여부                 |
| message         | 응답 메시지              |
| data            | 응답 데이터              |
| ┗ follow        | 팔로잉수                 |
| ┗ followerCount | 팔로워수                 |
| ┗ state         | 미대생 여부              |
| ┗ myPieces      | 내 작품                  |
| ---┗ fileUrl       | 작품 썸네일 이미지 url   |
| ---┗ \_id          | 작품 객체 id             |
| ┗ imageUrl      | 사용자 프로필 이미지 url |
| ┗ userId        | 사용자 아이디            |
| ┗ userName      | 사용자 이름              |
| ┗ university    | 학교                     |
| ┗ department    | 학과                     |
|  ┗ isSelf | 본인 여부 |



### 성공

- 본인의 작업실일 경우
```json
{
    "status": 200,
    "result": 1,
    "message": "stu1의 작업실 조회 성공",
    "data": {
        "follow": 0,
        "followerCount": 1,
        "myPieces": [
            {
                "fileUrl": "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1614786723790.jpg",
                "_id": "603fb0a674c0d76b5061c5a2"
            },
            {
                "fileUrl": "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1614916774302.jpg",
                "_id": "6041aca6ee11e36e8c8ea7ce"
            },
            {
                "fileUrl": "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1615355549048.jpg",
                "_id": "60485e9e105d8183201d38b0"
            }
        ],
        "imageUrl": "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1615258048140.png",
        "userId": "stu1",
        "userName": "미대생1",
        "university": "건국대학교",
        "department": "디자인학과",
        "isSelf": true
    }
}
```

- 본인이 아닐 경우

```json
{
    "status": 200,
    "result": 1,
    "message": "stu1의 작업실 조회 성공",
    "data": {
        "follow": 0,
        "followerCount": 1,
        "myPieces": [
            {
                "fileUrl": "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1614786723790.jpg",
                "_id": "603fb0a674c0d76b5061c5a2"
            },
            {
                "fileUrl": "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1614916774302.jpg",
                "_id": "6041aca6ee11e36e8c8ea7ce"
            },
            {
                "fileUrl": "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1615355549048.jpg",
                "_id": "60485e9e105d8183201d38b0"
            }
        ],
        "imageUrl": "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1615258048140.png",
        "userId": "stu1",
        "userName": "미대생1",
        "university": "건국대학교",
        "department": "디자인학과",
        "isSelf": false
    }
}
```

### 실패

- x-access-token 이 없는 경우

```json
{
    "status": 401,
    "result": 0,
    "message": "token이 없습니다."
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