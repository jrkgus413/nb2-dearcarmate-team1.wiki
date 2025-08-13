Customer endpoint API 담당: 박성국
# 1. 모델 구조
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
기본 endpoint: `http://localhost:3000/customers`
## 1) `POST /` - 고객 등록

### Request header
- `Authorization: Bearer token`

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

#### 요청 예제(rest-client)
```http
POST http://localhost:{{$dotenv PORT}}/customers
Cookie: accessToken={{$dotenv ACCESS_TOKEN}}
Content-Type: application/json; charset=UTF-8

{
	"name": "김수박",
	"gender": "male",
	"phoneNumber": "010-2345-1124",
	"ageGroup": "20대",
	"region": "광주",
	"email": "hello2@world.com",
	"memo": "asdfkjadgfewiroijczvuoiadfus"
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

## 2) `GET /` - 고객 목록 조회

### **Request header**
- Authorization: Bearer `token`

  - **Parameters**
    - `page` : number (현재 페이지 번호)
    - `pageSize` : number (페이지당 아이템 수)
    - `searchBy` : name | email (검색 기준)
    - `keyword` : string (검색어)

#### 요청 예제(rest-client)
```http
GET http://localhost:{{$dotenv PORT}}/customers
```

또는

```http
GET http://localhost:{{$dotenv PORT}}/customers?page=1&pageSize=1&searchBy=name&keyword=김
Cookie: accessToken={{$dotenv ACCESS_TOKEN}}
```

### **Responses**
200 OK
```json
{
	"currentPage": 1,
	"totalPages": 5,
	"totalItemCount": 50,
	"data": [
		{
			"id": 1,
			"name": "string",
			"gender": "male | female",
			"phoneNumber": "string",
			"ageGroup": "10대 | 20대 | 30대 | 40대 | 50대 | 60대 | 70대 | 80대",
			"region": "서울 | 경기 | 인천 | 강원 | 충북 | 충남 | 세종 | 대전 | 전북 | 전남 | 광주 | 경북 | 경남 | 대구 | 울산 | 부산 | 제주",
			"email": "string",
			"memo": "string",
			"contractCount": 0
		},
		{
			"id": 2,
			"name": "string",
			"gender": "male | female",
			"phoneNumber": "string",
			"ageGroup": "10대 | 20대 | 30대 | 40대 | 50대 | 60대 | 70대 | 80대",
			"region": "서울 | 경기 | 인천 | 강원 | 충북 | 충남 | 세종 | 대전 | 전북 | 전남 | 광주 | 경북 | 경남 | 대구 | 울산 | 부산 | 제주",
			"email": "string",
			"memo": "string",
			"contractCount": 0
		}
	],
}
```

400 Bad Request

```json
{
	"message": "잘못된 요청입니다"
}
​```

401 Unauthorized

```json
{
	"message": "로그인이 필요합니다"
}
```

## 3) `PATCH /customers/{customerId}` - 고객 수정

### **Request header**
- Authorization: Bearer `token`
  - **Parameters**
    - `customerId` : number (고객 ID)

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

#### 요청 예제
```http
PATCH http://localhost:{{$dotenv PORT}}/customers/12
Cookie: accessToken={{$dotenv ACCESS_TOKEN}}
Content-Type: application/json; charset=UTF-8

{
	"name": "박이우",
	"gender": "male",
	"phoneNumber": "010-2345-1234",
	"ageGroup": "20대",
	"region": "인천",
	"email": "hi@world.com",
	"memo": "LDSKAJLDJASDJJ stringstringstringstringstring"
}
```

### Responses
200 OK (성공)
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
​```

400 Bad Request
```json
{
	"message": "잘못된 요청입니다"
}
​```

401 Unauthorized
```json
{
	"message": "로그인이 필요합니다"
}
```​

404 Not Found
```json
{
  "message": "존재하지 않는 고객입니다"
}
```

## 4) `DELETE /customers/{customerId}` - 고객 삭제

### **Request header**
- Authorization: Bearer `token`
  - **Parameters**
    - `customerId` : number (고객 ID)

#### 요청 예제
```http
DELETE http://localhost:{{$dotenv PORT}}/customers/12
Cookie: accessToken={{$dotenv ACCESS_TOKEN}}
```

### Responses
200 OK
```json
{
  "message": "고객 삭제 성공"
}
```​

400 Bad Request
```json
{
	"message": "잘못된 요청입니다"
}
​```

401 Unauthorized
```json
{
	"message": "로그인이 필요합니다"
}
​```

404 Not Found
```json
{
  "message": "존재하지 않는 고객입니다"
}
```

## 5) `GET /customers/{customerId}` - 고객 상세 정보 조회

### **Request header**
- Authorization: Bearer `token`
  - **Parameters**
    - `customerId` : number (고객 ID)

#### 요청 예제
```http
GET http://localhost:{{$dotenv PORT}}/customers/2
Cookie: accessToken={{$dotenv ACCESS_TOKEN}}
```

### Responses
200 OK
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
```​

401 Unauthorized
```json
{
	"message": "로그인이 필요합니다"
}
```​

404 Not Found
```json
{
  "message": "존재하지 않는 고객입니다"
}
```