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
  ErrorMessage: ""
}
```

#### 실패시(아이디 없음)
```javascript
{
  isSuccess: false,
  AuthKey: null,
  ErrorCode: 1,
  ErrorMessage: "사용자가 존재하지 않습니다."
}
```

#### 실패시(비밀번호 매칭 실패)
```javascript
{
  isSuccess: false,
  AuthKey: null,
  ErrorCode: 2,
  ErrorMessage: "로그인에 실패하였습니다."
}
```

## 제품 마스터 가져오기

## Location 마스터 가져오기

## 입고등록(&입고취소)

## 제품이동

## 출고지시서 가져오기

## Picking List 가져오기

## 반품지시서 가져오기

## 반품지시 제품목록 가져오기
