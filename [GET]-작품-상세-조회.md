| 메소드 | 경로              | 짧은 설명                                     |
| ------ | ----------------- | --------------------------------------------- |
| GET    | /piece/detail/:id | 해당 아이디의 작품의 상세페이지를 조회합니다. |



## 요청 헤더

| key            | 설명                        | 타입   | 비고    |
| -------------- | --------------------------- | ------ | ------- |
| X-access-token | 로그인 시 발급받은 jwt 토큰 | String | NonNull |



## 응답 바디

- data 객체 프로퍼티 설명:

| **key**        | **설명**                                       | **타입**      | **비고**                                                     |
| -------------- | ---------------------------------------------- | ------------- | ------------------------------------------------------------ |
| **login**      | 글을 보고있는 사용자의 로그인 여부             | Boolean       |                                                              |
| **likeByUser** | 글을 보고있는 사용자의 해당 게시글 좋아요 여부 | Boolean       |                                                              |
| **isMyPiece**  | 내 글 여부                                     | Boolean       |                                                              |
| fileUrl        | 게시물 사진 파일 url                           | String        |                                                              |
| comments       | 댓글 객체                                      | Object        |                                                              |
| hasField       | 작품 분야                                      | Array(String) |                                                              |
| views          | 조회수                                         | Number        |                                                              |
| like           | 좋아요 객체 id                                 | String        |                                                              |
| likeCount      | 좋아요 개수                                    | Number        |                                                              |
| state          | 작품샵 등록 여부(0, 1)                         | Number        | 0은 등록되지 않음, 1은 등록됨                                |
| _id            | 작품 객체 id                                   | String        |                                                              |
| title          | 작품 제목                                      | String        |                                                              |
| description    | 상세설명                                       | String        |                                                              |
| author         | 사용자 객체 정보                               | Object        | imageUrl: 프로필사진Url, _id: 사용자 객체 id, userId: 유저 아이디 |
| created        | 글 생성 시간                                   | String        |                                                              |

### 성공

```json
{
    "status": 200,
    "result": 1,
    "message": "작품 조회 성공",
    "data": {
        "fileUrl": [
            "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1614786723790.jpg",
            "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1614786723811.jpg",
            "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1614786723847.jpg"
        ],
        "comments": [],
        "hasField": [
            "회화",
            "일러스트"
        ],
        "views": 5,
        "like": [
            "6046e3e17128c770ccd98009"
        ],
        "likeCount": 1,
        "state": 0,
        "_id": "603fb0a674c0d76b5061c5a2",
        "title": "작가가 지정한 제목입니다",
        "description": "본문은 작가가 작품에 대해 설명하는 글입니다.\n본문은 최대 1500자까지 작성이 가능합니다.\nDB에 텍스트가 잘 저장됩니다. ",
        "author": {
            "imageUrl": "https://ddami.s3.ap-northeast-2.amazonaws.com/uploads/stuAuth/1615381360381.png",
            "_id": "603fae7474c0d76b5061c59f",
            "userId": "stu1"
        },
        "created": "2021-03-03T15:52:06.814Z",
        "__v": 1,
        "isMyPiece": true,
        "login": true,
        "likeByUser": false
    }
}
```



### 실패

- 유효하지 않은 ID

```json
{
    "status": 400,
    "result": 0,
    "message": "유효한 작품 아이디가 아닙니다."
}
```

- DB에 없는 작품 ID

```json
{
    "status": 404,
    "result": 0,
    "message": "존재하지 않는 작품 아이디입니다."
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