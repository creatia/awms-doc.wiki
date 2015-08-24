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
  Code: "WH01-B-1B",
  WarehouseCode: "WH01",
  WarehouseName: "1창고",
  Name: "B동 1층 2구역"
},{
  Code: "WH02-A-1A",
  WarehouseCode: "WH02",
  WarehouseName: "2창고",
  Name: "A동 1층 1구역"
},...]
```

## 입고등록(&입고취소)
**Url**: InsertReceiptItem
### INPUT
```javascript
{
  ItemCode: "820011200",
  Expiration Date: 2015-08..., //DateTime, 유통기한
  Quantity: 3, //int, 입고수량
  LocationCode: "WH01-B-1A", //string, Location코드
  DeviceQueryNumber: "", //string, 업로드시 중복체크 키로 사용될 디바이스쿼리번호
  IsForReturn: false, //bool, 입고취소인지 여부
}
```
(디바이스 쿼리번호는 디바이스ID, 업로드시간(millisec까지)로 구성하여 각 Row별로 절대 중복되지 않게 구성하는것이 중요합니다.)
디바이스 쿼리번호가 중복된 경우, 새로업로드한 데이터로 대체한 후, 업로드 성공으로 반환합니다.

### OUTPUT
#### 성공시
```javsacript
{
  IsSuccess: true, //bool, 성공여부
  ErrorMessage: null, //string, 에러메시지
  ErrorCode: -1, //int, 에러코드
}
```

#### 실패시(재고 부족)
해당 Location에 설정한 제품이 없거나, 삭제된 경우 아래 객체를 반환합니다.
```javsacript
{
  IsSuccess: false, //bool, 성공여부
  ErrorMessage: "해당 Location의 재고가 부족합니다.", //string, 에러메시지
  ErrorCode: 1, //int, 에러코드
}
```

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
