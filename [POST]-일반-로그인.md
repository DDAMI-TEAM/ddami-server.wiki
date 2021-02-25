
| 메소드 | 경로       | 짧은 설명          |
| ------ | ---------- | ------------------ |
| POST   | /user/join | 회원가입을 합니다. |



## 요청 쿼리

| Key   | 설명                   | 타입 | 예시                                                         | 비고        |
| ----- | ---------------------- | ---- | ------------------------------------------------------------ | ----------- |
| token | jwt 인증 토큰 (로그인) | *    | Header.Payload.Signature | 자동 로그인 |



## 요청 바디 (일반 로그인)

| key          | 설명          | 타입   | 예시   | 비고    |
| ------------ | ------------- | ------ | ------ | ------- |
| userId       | 가입 아이디   | String | "myId" | NonNull |
| userPassword | 가입 비밀번호 | String | "myPW" | NonNull |




## 응답 바디

### 성공

- 자동로그인

```json
{
    "status": 200,
    "result": 1,
    "message": "myId로 자동로그인 성공"
}
```

- 일반 로그인

```json
{
    "status": 200,
    "result": 1,
    "message": "myId로 로그인 성공",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI2MDM3NGQ5ZmRiOWViYjE5YmMyYmZjNDciLCJ1c2VySWQiOiJ0ZXN0MyIsImlhdCI6MTYxNDI0Mjc1MSwiZXhwIjoxNjE0ODQ3NTUxLCJpc3MiOiJkZGFtaS5jb20iLCJzdWIiOiJ1c2VySW5mbyJ9.cszAFbXiQ8qqqFPJqoWDCefbtGVZgdzykENhkgumW8I"
    }
}
```

### 실패

- 아이디가 존재하지 않는 경우

```json
{
    "status": 200,
    "retult": 0,
    "message": "존재하지 않는 ID입니다."
}
```

- 비밀번호가 일치하지 않는 경우	

```json
{
    "status": 200,
    "result": 0,
    "message": "비밀번호가 일치하지 않습니다"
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

