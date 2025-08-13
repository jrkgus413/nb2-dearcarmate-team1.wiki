# Contracts API 문서
## 1. Contracts 모델
```prisma
model Contract {
  id              BigInt        @id @default(autoincrement())

  userName        String
  contractName    String  
  carNumber       String
  status          String
  contractPrice   Decimal       @default(0)

  resolutionDate  DateTime?
  createdAt       DateTime      @default(now())
  updatedAt       DateTime      @updatedAt
  deletedAt       DateTime?

  isDeleted       Boolean       @default(false)

  carId           BigInt
  customerId      BigInt    
  userId          BigInt    
  companyId       BigInt

  car        Car            @relation(fields: [carId], references: [id], onDelete: Cascade, onUpdate: Cascade)
  customer   Customer       @relation(fields: [customerId], references: [id], onDelete: Cascade, onUpdate: Cascade)
  user       User           @relation(fields: [userId], references: [id], onDelete: Cascade, onUpdate: Cascade)
  company    Company        @relation(fields: [companyId], references: [id], onDelete: Cascade, onUpdate: Cascade)
  meetings   Meeting[] 
  documents  ContractDocument[]
}
```

## 2. API Endpoints
- [GET] 계약 목록 조회
- URL: http://localhost:3000/contracts
- 설명: 로그인한 사용자의 회사에 소속된 모든 계약 목록을 계약 상태별로 조회
- 응답 예시:
```
{
  "carInspection": {
    "totalItemCount": 2,
    "data": [
      {
        "id": 2,
        "car": {
          "id": 2,
          "model": "K5"
        },
        "customer": {
          "id": 2,
          "name": "김선지"
        },
        "user": {
          "id": 5,
          "name": "홍길동"
        },
        "meetings": [
          {
            "date": "2025-08-10T10:00:00.000Z",
            "alarms": [
              "2025-08-09T18:00:00.000Z",
              "2025-08-10T09:00:00.000Z"
            ]
          }
        ],
        "contractPrice": 0,
        "resolutionDate": null,
        "status": "carInspection"
      }
    ]
  }
}
```
## 3. 차량 목록 조회
[GET] 차량 목록 조회
- URL: http://localhost:3000/contracts
- 설명: 로그인한 사용자의 회사에 소속된 모든 차량의 목록을 조회

## 4. 고객 목록 조회
[GET] 고객 목록 조회
- URL: http://localhost:3000/contracts
- 설명: 로그인한 사용자의 회사에 소속된 모든 고객의 목록을 조회

## 5. 유저 목록 조회
[GET] 유저 목록 조회
- URL: http://localhost:3000/contracts
- 설명: 로그인한 사용자의 회사에 소속된 모든 유저의 목록을 조회

오류가 나 요청 예시와 응답 예시를 들고 올 수 없는 상황이라 들고오지 못했습니다ㅠㅜ 

## 주의사항
- 로그인한 유저의 companyId를 기준으로 계약을 필터링해야 함.
- 검색 조건이 없으면 전체 목록이 조회되고, 조건이 있으면 customer.name, user.name 등 필드로 검색해야 함.
- API 명세서와 응답 포맷이 100% 일치해야 함.