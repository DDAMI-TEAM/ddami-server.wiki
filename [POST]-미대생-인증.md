
| 메소드 | 경로               | 짧은 설명              |
| ------ | ------------------ | ---------------------- |
| POST   | /user/auth/student | 미대생임을 인증합니다. |



## 요청 헤더

| key            | 설명                        | 타입   | 비고    |
| -------------- | --------------------------- | ------ | ------- |
| X-access-token | 로그인 시 발급받은 jwt 토큰 | String | NonNull |



## 요청 바디 (form-data)

| key        | 설명        | 타입   | 예시                           | 비고    |
| ---------- | ----------- | ------ | ------------------------------ | ------- |
| university | 학교명      | Text | 이화여자대학교                    | NonNull |
| department | 학과        | Text | 시각디자인학과                    | NonNull |
| number     | 학번        | Text | 2018111111                       | NonNull |
| likeField  | 관심분야    | Text  | 그래픽 디자인                    |     여러 개일 경우 같은 key로 다른 데이터 생성    |
| img        | 학생증 사진 | File   |                                | NonNull |



## 응답 바디

### 성공

- 인증 성공

```json
{
    "status": 200,
    "result": 1,
    "message": "미대생 인증 되었습니다."
}
```

### 실패

- 이미 인증된 경우

```json
{
    "status": 200,
    "result": 0,
    "message": "이미 인증된 사용자입니다."
}
```

- 필요한 값이 없을 경우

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

