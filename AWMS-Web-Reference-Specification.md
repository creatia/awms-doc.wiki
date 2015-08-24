#AWMS Web Reference Specification
## 로그인
### Input
```javascript
{
  userId: "admin",  // 로그인 아이디
  Password: "1234"  // 패스워드
}
```

## Output
```javascript
{
  isSuccess: true, // bool, 성공여부
  AuthKey: "3F2504E0-4F89-11D3-9A0C0305E82C3301", // string, 인증키, 웹API사용시 항상 이 키를 넣어주어야합니다.
  ErrorCode: 0,
  ErrorMessage
}
```