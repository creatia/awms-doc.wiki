# AWMS Web Reference Specification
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
  Header: {
    IsSuccess: true, //bool, 성공여부
    ErrorCode: -1, //int, 에러코드
    ErrorMessage: ""
  },
  AuthKey: "3F2504E0-4F89-11D3-9A0C0305E82C3301", //string, 인증키
}
```

#### 실패시(아이디 없음)
```javascript
{
  Header: {
    IsSuccess: false,
    ErrorCode: 1,
    ErrorMessage: "사용자가 존재하지 않습니다."
  },
  AuthKey: null,
}
```

#### 실패시(비밀번호 매칭 실패)
```javascript
{
  Header: {
    IsSuccess: false,
    ErrorCode: 2,
    ErrorMessage: "로그인에 실패하였습니다."
  },
  AuthKey: null,
}
```

## 제품 마스터 가져오기
**Url**: GetItemMaster
### Input
```javascript
{
  authKey: "3F2504E0-4F89-11D3-9A0C0305E82C3301"
}
```

### Output
```javascript
{
  Header: {
    IsSuccess: true, //bool, 성공여부
    ErrorCode: -1, //int, 에러코드
    ErrorMessage: ""
  },
  Items: [{
    SKU: "820011200",
    LegacyCode: "FAD12004DO3",
    Description: "푸레이크 콘 4x1200g D FS"
  },{
    SKU: "820011200",
    LegacyCode: "FAD12004DO3",
    Description: "푸레이크 콘 4x1200g D FS"
  },...]
}
```

## Location 마스터 가져오기
**Url**: GetLocationMaster
### Input
```javascript
{
  authKey: "3F2504E0-4F89-11D3-9A0C0305E82C3301"
}
```

### Output
```javascript
{
  Header: {
    IsSuccess: true, //bool, 성공여부
    ErrorCode: -1, //int, 에러코드
    ErrorMessage: ""
  },
  Locations: [{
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
}
```

## 입고등록(&입고취소)
**Url**: InsertGoodsReceiptItem
### Input
```javascript
{
  authKey: "3F2504E0-4F89-11D3-9A0C0305E82C3301",
  sku: "820011200", //string, 제품코드
  expiration Date: 2015-08..., //Date, 유통기한
  quantity: 3, //int, 입고수량
  locationCode: "WH01-B-1A", //string, Location코드
  isForReturn: false, //bool, 입고취소인지 여부
  deviceQueryNumber: "" //string, 업로드시 중복체크 키로 사용될 디바이스 쿼리 정보
}
```
* [디바이스쿼리번호](기타 정보)

### Output
#### 성공시
```javascript
{
  Header: {
    IsSuccess: true, //bool, 성공여부
    ErrorCode: -1, //int, 에러코드
    ErrorMessage: ""
  }
}
```

#### 실패시(처리되지 않은 서버 오류)
```javascript
{
  Header: {
    IsSuccess: false,
    ErrorCode: 99,
    ErrorMessage: "서버 오류가 발생하였습니다. 관리자에게 문의하세요."
  }
}
```

## 제품이동
**Url**: InsertGoodsMovementItem
### Input
```javascript
{
  authKey: "3F2504E0-4F89-11D3-9A0C0305E82C3301",
  sku: "820011200", //string, 제품코드
  expirationDate: 2015-08-25, //Date, 유통기한
  fromLocationCode: "WH01-B-1B", //string, 출발Location코드
  toLocationCode: "WH02-A-1A", //string, 도착Location코드
  quantity: 12, //int, 입고수량
  deviceQueryNumber: "" //string, 업로드시 중복체크 키로 사용될 [디바이스쿼리번호](기타 정보)
}
```
* [디바이스쿼리번호](기타 정보)

### Output
#### 성공시
```javascript
{
  Header: {
    IsSuccess: true, //bool, 성공여부
    ErrorMessage: null, //string, 에러메시지
    ErrorCode: -1, //int, 에러코드
  }
}
```

#### 실패시(재고없음)
```javascript
{
  Header: {
    IsSuccess: false,
    ErrorCode: 1,
    ErrorMessage: "출고 Location에 해당 유통기한제품이 없습니다."
  }
}
```

## 출고지시서 가져오기
**Url**: GetDeliveryOrder
### Input
```javascript
{
  authKey: "3F2504E0-4F89-11D3-9A0C0305E82C3301"
}
```

### Output
```javascript
{
  Header: {
    IsSuccess: true, //bool, 성공여부
    ErrorCode: -1, //int, 에러코드
    ErrorMessage: ""
  },
  Orders: [{
    Number: "8104951192",  //string, 지시서번호
    CustomerGroupCode: "NS-MY", //string, 거래처그룹코드
    CustomerGroupName: "농심-밀양", //string, 거래처그룹명
    CustomerCode: "NS", //string, 거래처코드
    CustomerName: "농심" //string, 거래처명
  },{
    Number: "8104951192",  //string, 지시서번호
    CustomerGroupCode: "NS-MY", //string, 거래처그룹코드
    CustomerGroupName: "농심-밀양", //string, 거래처그룹명
    CustomerCode: "NS", //string, 거래처코드
    CustomerName: "농심" //string, 거래처명
  },...]
}
```

## Picking List 가져오기
**Url**: GetPickingList
### Input
```javascript
{
  authKey: "3F2504E0-4F89-11D3-9A0C0305E82C3301",
  deliveryNumbers: ["8104951192", "8104951192", "8104951192", "8104951192",...] //List<string>, 배송번호목록
}
```
### Output
#### 성공시
```javascript
{
  Header: {
    IsSuccess: true, //bool, 성공여부
    ErrorCode: -1, //int, 에러코드
    ErrorMessage: ""
  },
  PickingList: [{
    LocationCode: "WH01-B-1A",
    LocationName: "B창고 1층 A구역",
    SKU: "820011200",
    LegacyCode: "FAD12004DO3",
    Expiration Date: 2015-08-23, //Date, 유통기한
    DeliveryNumber: "8104951192",  //string, 해당 DeliveryNumber
  },{
    LocationCode: "WH01-B-1A",
    LocationName: "B창고 1층 A구역",
    SKU: "820011200",
    LegacyCode: "FAD12004DO3",
    Expiration Date: 2015-08-23, //Date, 유통기한
    DeliveryNumber: "8104951192",  //string, 해당 DeliveryNumber
  },...]
}
```

#### 실패시(존재하지 않는 배송번호 선택됨)
```javascript
{
  Header: {
    IsSuccess: false,
   ErrorCode: 1,
    ErrorMessage: "존재하지 않는 배송번호가 선택되었습니다.",
  },
  PickingList: null
}
```

## 반품지시서 가져오기
**Url**: GetDeliveryReturnOrder
### Input
```javascript
{
  authKey: "3F2504E0-4F89-11D3-9A0C0305E82C3301"
}
```

### Output
```javascript
{
  Header: {
    IsSuccess: true, //bool, 성공여부
    ErrorCode: -1, //int, 에러코드
    ErrorMessage: ""
  },
  Orders: [{
    Number: "8104951192",  //string, 지시서번호
    CustomerGroupCode: "NS-MY", //string, 거래처그룹코드
    CustomerGroupName: "농심-밀양", //string, 거래처그룹명
    CustomerCode: "NS", //string, 거래처코드
    CustomerName: "농심" //string, 거래처명
  },{
    Number: "8104951192",  //string, 지시서번호
    CustomerGroupCode: "NS-MY", //string, 거래처그룹코드
    CustomerGroupName: "농심-밀양", //string, 거래처그룹명
    CustomerCode: "NS", //string, 거래처코드
    CustomerName: "농심" //string, 거래처명
  },...]
}
```

## 반품지시 제품목록 가져오기
**Url**: GetDeliveryReturnItems
### Input
```javascript
{
  authKey: "3F2504E0-4F89-11D3-9A0C0305E82C3301",
  deliveryNumbers: ["8104951192", "8104951192", "8104951192", "8104951192",...] //List<string>, 배송번호목록
}
```
### Output
#### 성공시
```javascript
{
  Header: {
    IsSuccess: true, //bool, 성공여부
    ErrorCode: -1, //int, 에러코드
    ErrorMessage: ""
  },
  Items: [{
    SKU: "820011200",
    LegacyCode: "FAD12004DO3",
    DeliveryNumber: "8104951192",  //string, 해당 DeliveryNumber
  },{
    SKU: "820011200",
    LegacyCode: "FAD12004DO3",
    DeliveryNumber: "8104951192",  //string, 해당 DeliveryNumber
  },...]
}
```

#### 실패시(존재하지 않는 배송번호 선택됨)
```javascript
{
  Header: {
    IsSuccess: false,
    ErrorCode: 1,
    ErrorMessage: "존재하지 않는 배송번호가 선택되었습니다.",
  },
  Items: null
}
```

# 기타 정보
## 각 입력값의 "deviceQueryNumber"
디바이스 쿼리번호는 각 Row별로 절대 중복되지 않게 구성하는것이 중요합니다.
예를들어, 한장비에서 동시에 UPLOAD할 수는 없으므로, 디바이스ID, 업로드시간(millisec까지)로 구성하는 방법이 있습니다.
디바이스 쿼리번호가 중복된 경우, 새로업로드한 데이터로 대체한 후, 업로드 성공으로 반환합니다.

## 인증실패의 경우 헤더
```javascript
{
  Header: {
    IsSuccess: false,
    ErrorCode: 98,
    ErrorMessage: "사용자 인증에 실패하였습니다."
  },
  ...
}
```
## 처리되지 않은 서버 오류로 실패된 경우 헤더
```javascript
{
  Header: {
    IsSuccess: false,
    ErrorCode: 99,
    ErrorMessage: "서버 오류가 발생하였습니다. 관리자에게 문의하세요."
  },
  ...
}
```