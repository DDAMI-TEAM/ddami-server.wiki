| 메소드 | 경로                    | 짧은 설명                               |
| ------ | ----------------------- | --------------------------------------- |
| GET    | /user/:userId/following | 해당 사용자의 팔로잉 목록을 조회합니다. |



## 응답 바디

### 성공

```json
{
    "status": 200,
    "result": 1,
    "message": "팔로잉 목록 조회 성공",
    "data": {
        "follow": [
            {
                "state": true,
                "imageUrl": "https://ddami.s3.ap-northeast-2.amazonaws.com/default.jpg",
                "_id": "6046f6bc990fc721a4077fac",
                "userId": "stu2",
                "userName": "미대생2"
            }
        ],
        "_id": "6046e3e17128c770ccd98009"
    }
}
```



### 실패

- userId 를 아이디로 가진 사용자가 없을 경우

```json
{
    "status": 404,
    "result": 0,
    "message": "해당 아이디의 사용자가 없습니다."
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