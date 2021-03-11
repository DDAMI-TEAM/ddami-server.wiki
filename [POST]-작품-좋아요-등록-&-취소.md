| 메소드 | 경로                 | 짧은 설명                               |
| ------ | -------------------- | --------------------------------------- |
| POST   | /user/like/piece/:pieceId | 해당 아이디의 작품에 좋아요를 추가/삭제 |

- pieceId: 작품 객체 id

## 요청 헤더

| key            | 설명                        | 타입   | 비고    |
| -------------- | --------------------------- | ------ | ------- |
| X-access-token | 로그인 시 발급받은 jwt 토큰 | String | NonNull |



## 응답 바디

### 성공

- 좋아요 등록

```json
{
    "status": 200,
    "result": 1,
    "message": "좋아요 등록 성공"
}
```

- 좋아요 취소

```json
{
    "status": 200,
    "result": 1,
    "message": "좋아요 취소 성공"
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

- 유효하지 않은 ID

```json
{
    "status": 400,
    "result": 0,
    "message": "올바르지 않은 작품 아이디입니다."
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