# Car API 문서
담당자 : 권나현

## 1. 차량 모델 (Car)
```prisma
model Car {

  id                  BigInt    @id @default(autoincrement())
  
  carNumber           String    @unique @map("car_number")
  manufacturer        String
  model               String
  type                String
  
  manufacturingYear   Int       @map("manufacturing_year")
  mileage             BigInt
  price               BigInt
  totalPrice          BigInt?
  accidentCount       Int       @map("accident_count")

  explanation         String?
  accidentDetails     String?   @map("accident_details")
  status              String
  imageUrl            String?   @map("image_url")
  
  createdAt           DateTime  @default(now())
  updatedAt           DateTime  @updatedAt
  deletedAt           DateTime?
  isDeleted           Boolean   @default(false)

  companyId           BigInt

  // Relations
  company             Company   @relation(fields: [companyId], references: [id])
  contracts           Contract[]
  carImages           CarImage[]

  @@map("cars")
}
```
## 2. API Endpoints
### [POST] 차량 등록
- URL: http://localhost:3000/cars
- 설명: 신규 차량 등록
- 요청 예시:
```json
{
  "carNumber": "12가1234",
  "manufacturer": "기아",
  "model": "K5",
  "manufacturingYear": 2020,
  "mileage": 25000,
  "price": 15000000,
  "accidentCount": 0,
  "explanation": "무사고 차량입니다.",
  "accidentDetails": "",
  "type": "세단"
}
```
- 응답예시
```json
{
  "id": 12,
  "carNumber": "12가1234",
  "manufacturer": "기아",
  "model": "K5",
  "type": "세단",
  "manufacturingYear": 2020,
  "mileage": 25000,
  "price": 15000000,
  "totalPrice": null,
  "accidentCount": 0,
  "explanation": "무사고 차량입니다.",
  "accidentDetails": "",
  "status": "possession",
  "imageUrl": null,
  "createdAt": "2025-07-31T13:28:00.000Z",
  "updatedAt": "2025-07-31T13:28:00.000Z",
  "deletedAt": null,
  "isDeleted": false,
  "companyId": 1
}
```
### [GET] 차량 목록 조회
- URL: http://localhost:3000/cars
- 설명: 로그인한 유저가 속한 회사에 등록된 차량 전체 목록을 조회합니다.
- 응답예시:
```json
{
    "id": 12,
    "carNumber": "12가1234",
    "manufacturer": "기아",
    "model": "K5",
    "type": "test",
    "manufacturingYear": 2020,
    "mileage": 25000,
    "price": 15000000,
    "totalPrice": null,
    "accidentCount": 0,
    "explanation": "무사고 차량입니다.",
    "accidentDetails": "",
    "status": "possession",
    "imageUrl": null,
    "createdAt": "2025-07-31T13:28:00.000Z",
    "updatedAt": "2025-07-31T13:28:00.000Z",
    "deletedAt": null,
    "isDeleted": false,
    "companyId": 1
  },
  {
    "id": 10,
  }
```
### [PATCH] 차량 수정
- URL: http://localhost:3000/cars/carId
- 설명: 특정 차량 정보를 수정합니다. 차량은 반드시 자신의 회사에 등록된 차량이어야 수정이 가능합니다.
- 요청예시:
```json
{
  "carNumber": "12거7777",
  "manufacturer": "기아",
  "model": "K5",
  "manufacturingYear": 2020,
  "mileage": 25000,
  "price": 15000000,
  "accidentCount": 0,
  "explanation": "무사고 차량입니다.",
  "accidentDetails": "",
  "type": "세단"
}
```
- 응답예시:
```json
{
  "id": 10,
  "carNumber": "12거7777",
  "manufacturer": "기아",
  "model": "K5",
  "type": "test",
  "manufacturingYear": 2020,
  "mileage": 25000,
  "price": 15000000,
  "totalPrice": null,
  "accidentCount": 0,
  "explanation": "무사고 차량입니다.",
  "accidentDetails": "",
  "status": "possession",
  "imageUrl": null,
  "createdAt": "2025-07-31T13:30:00.000Z",
  "updatedAt": "2025-07-31T13:30:00.000Z",
  "deletedAt": null,
  "isDeleted": true,
  "companyId": 1
}
```
### [DELETE] 차량 삭제
- URL: http://localhost:3000/cars/carId
- 설명: soft delete 방식으로 차량 삭제
응답 예시:
```json
{
  "message": "삭제되었습니다"
}
```

## 주의사항

- 모든 API는 로그인된 사용자만 접근 가능하며, 사용자의 회사 ID 기준으로 권한이 제한됩니다.

- 삭제는 soft delete 방식이며, isDeleted = true로 처리됩니다.

- 차량 등록 시 companyId는 필수입니다.

- carNumber는 DB에서 고유한 값이어야 합니다.

