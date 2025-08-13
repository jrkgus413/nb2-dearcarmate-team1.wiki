# 모델 구조
```prisma
model Customer {
  id          BigInt   @id @default(autoincrement())
  name        String   @db.VarChar(50)
  gender      String   @db.Char(6)
  phoneNumber String   @unique @db.VarChar(13)
  ageGroup    String?  @db.Char(2)
  region      String?  @db.Char(7)
  email       String   @unique @db.VarChar(50)
  memo        String?
  createdAt   DateTime @default(now()) @db.Timestamp()
  updatedAt   DateTime @updatedAt @db.Timestamp()
  companyId   BigInt
  companies   Company  @relation(fields: [companyId], references: [id])
}
```
# 2. API Endpoints
## `POST /customers` - 고객 등록
- 예제 endpoint: http://localhost:3001/customers
### Request header
`Authorization: Bearer token`

### Request body
```json
{
	"name": "string",
	"gender": "male | female",
	"phoneNumber": "string",
	"ageGroup": "10대 | 20대 | 30대 | 40대 | 50대 | 60대 | 70대 | 80대",
	"region": "서울 | 경기 | 인천 | 강원 | 충북 | 충남 | 세종 | 대전 | 전북 | 전남 | 광주 | 경북 | 경남 | 대구 | 울산 | 부산 | 제주",
	"email": "string",
	"memo": "string"
}
```

### **Responses**
201 Created
```json
{
	"id": 123,
	"name": "string",
	"gender": "male | female",
	"phoneNumber": "string",
	"ageGroup": "10대 | 20대 | 30대 | 40대 | 50대 | 60대 | 70대 | 80대",
	"region": "서울 | 경기 | 인천 | 강원 | 충북 | 충남 | 세종 | 대전 | 전북 | 전남 | 광주 | 경북 | 경남 | 대구 | 울산 | 부산 | 제주",
	"email": "string",
	"memo": "string",
	"contractCount": 0
}
```

400 Bad Request
```json
{
	"message": "잘못된 요청입니다"
}
```

401 Unauthorized
```json
{
	"message": "로그인이 필요합니다"
}
```

## `GET /customers` - 고객 목록 조회
## `PATCH /customers/{customerId}` - 고객 수정
## `DELETE /customers/{customerId}` - 고객 삭제
## `GET /customers/{customerId}` - 고객 상세 정보 조회