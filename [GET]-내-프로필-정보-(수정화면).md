| 메소드 | 경로         | 짧은 설명                    |
| ------ | ------------ | ---------------------------- |
| GET    | /user/my-info | 내 프로필 정보를 불러옵니다. |



## 요청 헤더

| key            | 설명                        | 타입   | 비고    |
| -------------- | --------------------------- | ------ | ------- |
| X-access-token | 로그인 시 발급받은 jwt 토큰 | String | NonNull |



## 응답 바디

| key            | 설명            | 타입           | 비고 |
| -------------- | --------------- | -------------- | ---- |
| status         | 상태코드        | Number         |      |
| result         | 성공여부        | Number         |      |
| message        | 응답 메시지     | String         |      |
| data           | payload         | Object         |      |
| ┗ userName     | 이름            | String         |      |
| ┗ imageUrl     | 프로필 사진 url | String         |      |
| ┗ isStudent    | 미대생 여부     | Boolean        |      |
| ┗ department   | 학과            | String         |      |
| ┗ likeField    | 관심 분야       | Array (String) |      |
| ┗ stateMessage | 상태메시지      | String         |      |



### 성공

- 일반회원일 경우

```json
{
    "status": 200,
    "result": 1,
    "message": "내 프로필(일반인) 불러오기 성공",
    "data": {
        "userName": "일반1",
        "imageUrl": "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1615381795440.png",
        "isStudent": false
    }
}
```



- 미대생일 경우

```json
{
    "status": 200,
    "result": 1,
    "message": "내 프로필(미대생) 불러오기 성공",
    "data": {
        "userName": "미대생1",
        "imageUrl": "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1615258048140.png",
        "isStudent": true,
        "department": "디자인학과",
        "likeField": [
            "현대 미술",
            "그래픽 디자인"
        ],
        "stateMessage": "안녕하세요. 팔로우해주세요."
    }
}
```

### 실패

- 토큰 값이 없을 경우

```json
{
    "status": 400,
    "result": 0,
    "message": "필요한 값이 없습니다."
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