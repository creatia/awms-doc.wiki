#AWMS Web Reference Specification
## 로그인
**Url**: Login
### Input
```javascript
{
  userId: "admin",  //string, 로그인 아이디
  password: "1234"  //string, 패스워드
}
```

### Output
#### 성공시
```javascript
{
  IsSuccess: true, //bool, 성공여부
  AuthKey: "3F2504E0-4F89-11D3-9A0C0305E82C3301", //string, 인증키
  ErrorCode: 0, //int, 에러코드
  ErrorMessage: ""
}
```

#### 실패시(아이디 없음)
```javascript
{
  IsSuccess: false,
  AuthKey: null,
  ErrorCode: 1,
  ErrorMessage: "사용자가 존재하지 않습니다."
}
```

#### 실패시(비밀번호 매칭 실패)
```javascript
{
  IsSuccess: false,
  AuthKey: null,
  ErrorCode: 2,
  ErrorMessage: "로그인에 실패하였습니다."
}
```

## 제품 마스터 가져오기
**Url**: GetItemMaster
### OUTPUT
```javascript
[{
  SKU: "820011200",
  LegacyCode: "FAD12004DO3",
  Description: "푸레이크 콘 4x1200g D FS"
},{
  SKU: "820011200",
  LegacyCode: "FAD12004DO3",
  Description: "푸레이크 콘 4x1200g D FS"
},...]
```
## Location 마스터 가져오기
**Url**: GetLocationMaster
### OUTPUT
```javascript
[{
  Code: "B-1B",
  WarehouseCode: "WH01",
  WarehouseName: "1창고",
  LocationName: "B동 1층 2구역"
},{
  Code: "A-1A",
  WarehouseCode: "WH02",
  WarehouseName: "2창고",
  LocationName: "A동 1층 1구역"
}, ...]
```

## 입고등록(&입고취소)
### INPUT
### OUTPUT

## 제품이동
### INPUT
### OUTPUT

## 출고지시서 가져오기
### INPUT
### OUTPUT

## Picking List 가져오기
### INPUT
### OUTPUT

## 반품지시서 가져오기
### INPUT
### OUTPUT

## 반품지시 제품목록 가져오기
### INPUT
### OUTPUT
