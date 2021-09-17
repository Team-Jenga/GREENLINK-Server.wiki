## 회원가입

| 메소드 | 경로            | 설명     |
| ------ | --------------- | -------- |
| POST   | /api/member/register | 회원가입 |

### 요청 헤더

```json
{
    "Content-Type": "application/json"
}
```

### 요청 바디

```json
{
     "member_id": "chzhakt7",
     "member_pw": "1234",
     "member_name": "김우용",
     "member_nickname": "무따기",
     "member_auth": "admin"
}
```

#### 응답 성공

```json
{
    "status": 201,
    "message": "회원가입 성공",
    "data":{
        "member_index": 1
    }
}
```

#### 응답 실패

```json
{
    "status": 409,
    "message": "Already Exists"
}
```

```json
{
    "status": 400,
    "message": "Null Value"
}
```

```json
{
    "status": 400,
    "message": "Invalid Value"
}
```

```json
{
    "status": 500,
    "message": "Internal server error"
}
```