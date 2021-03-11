| 메소드 | 경로               | 짧은 설명            |
| ------ | ------------------ | -------------------- |
| POST   | /user/upload/piece | 작품을 업로드합니다. |



## 요청 헤더

| key            | 설명                        | 타입   | 비고    |
| -------------- | --------------------------- | ------ | ------- |
| X-access-token | 로그인 시 발급받은 jwt 토큰 | String | NonNull |



## 요청 바디 (form-data)

| key         | 설명           | 타입 | 비고         |
| ----------- | -------------- | ---- | ------------ |
| title       | 작품명         | Text | 최대 50자    |
| description | 작품 상세 설명 | Text | 최대 1500자  |
| hasField    | 작품 분야      | Text | 여러 개 가능 |
| img         | 작품 사진      | File | 최대 0장     |



## 응답 바디

### 성공

- 업로드 성공

data - pieceId: 올라간 작품 객체 id

```json
{
    "status": 201,
    "result": 1,
    "message": "업로드 성공",
    "data": {
        "piecdId": "60496a66166ab53e8c0999fb"
    }
}
```

### 실패

- 미대생이 아닐 경우

```json
{
    "status": 400,
    "result": 0,
    "message": "미대생 인증을 해주세요"
}
```

- 토큰 값이 없을 경우

```json
{
    "status": 400,
    "result": 0,
    "message": "토큰 값이 없습니다."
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