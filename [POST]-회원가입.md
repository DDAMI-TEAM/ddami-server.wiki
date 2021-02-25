
| 메소드 | 경로       | 짧은 설명          |
| ------ | ---------- | ------------------ |
| POST   | /user/join | 회원가입을 합니다. |

---

## 요청 바디

| key          | 설명               | 타입   | 예시             | 비고    |
| ------------ | ------------------ | ------ | ---------------- | ------- |
| userId       | 가입 아이디        | String | "myId"           | Nonnull |
| userPassword | 가입 비밀번호      | String | "myPW"           | Nonnull |
| userName     | 사용자 이름        | String | "윤가영"         | Nonnull |
| userSex      | 사용자 성별        | String | "female"         | Nonnull |
| userBirth    | 사용자 생일        | String | "2000-01-01"     | Nonnull |
| userPhone    | 사용자 핸드폰 번호 | String | "01012345678"    | Nonnull |
| likeFiled    | 관심분야           | Array  | ["공예", "예술"] | -       |


---

## 응답 바디

### 성공

```json
{
    "status": 200,
    "result": 1,
    "message": "회원 생성 성공"
}
```

### 실패

- 이미 존재하는 ID일 경우

```json
{
    "status": 200,
    "result": 0,
    "message": "이미 존재하는 ID가 있습니다."
}
```

- 필요한 값이 없을 경우

```json
{
    "status": 400,
    "retult": 0,
    "message": "필요한 값이 없습니다."
}
```