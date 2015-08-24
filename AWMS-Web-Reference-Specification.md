#AWMS Web Reference Specification
## 로그인
### Input
```javascript
{
  userId: "admin",  // 로그인 아이디
  password: "1234"  // 패스워드
}
```

### Output
#### 성공시
```javascript
{
  isSuccess: true, // bool, 성공여부
  AuthKey: "3F2504E0-4F89-11D3-9A0C0305E82C3301", // string, 인증키
  ErrorCode: 0,
  ErrorMessage
}
```