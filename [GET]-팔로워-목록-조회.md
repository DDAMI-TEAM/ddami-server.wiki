| 메소드 | 경로                   | 짧은 설명                          |
| ------ | ---------------------- | ---------------------------------- |
| GET    | /user/:userId/follower | 아이디가 userId인 미대생의 팔로워를 조회합니다. |



## 응답 바디

### 성공

```json
{
    "status": 200,
    "result": 1,
    "message": "팔로워 목록 조회 성공",
    "data": {
        "follower": [
            {
                "state": false,
                "imageUrl": "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1615381795440.png",
                "_id": "6046e3e17128c770ccd98009",
                "userId": "notstu1",
                "userName": "일반1"
            }
        ],
        "_id": "603fae7474c0d76b5061c59f"
    }
}
```



### 실패

- 해당 아이디의 미대생이 없을 경우

```json
{
    "status": 404,
    "result": 0,
    "message": "해당 아이디의 미대생이 없습니다."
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