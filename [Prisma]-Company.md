# Company API 기능 명세

## 1. 회사 모델 (Company)
```
model Company {
  id          BigInt    @id @default(autoincrement()) @map("company_id")
  name        String    @map("company_name")
  companyCode String    @unique @map("company_code")
  createdAt   DateTime  @default(now()) @map("created_at")
  updatedAt   DateTime  @updatedAt @map("updated_at")
  deletedAt   DateTime? @map("deleted_at")
  isDeleted   Boolean   @default(false) @map("is_deleted")
  customers Customer[]
  users     User[]
  cars      Car[]
  contract  Contract[]

  @@map("companies")
}
```

## 2. API Endpoints
### POST [회사등록]
- URL: http://localhost:3001/companies
- 설명: 회사 등록
- 요청 예시:
```json
{
	"companyName": "string",
	"companyCode": "string"
}
```

- 응답예시:
```json
{
	"id": 1,
	"companyName": "string",
	"companyCode": "string",
	"userCount": 3
}
```
### GET[회사목록조회]
- URL: http://localhost:3001/companies
- 설명: 회사 목록 조회
- 응답예시:
```json
{
	"currentPage": 1,
	"totalPages": 2,
	"totalItemCount": 6,
	"data": [
		{
			"id": 1,
			"companyName": "string",
			"companyCode": "string",
			"userCount": 3
		},
		...
	]
}
```
### GET[회사별 유저 목록]
- URL: http://localhost:3001/companies
- 설명: 회사별 소속된 유저의 목록 조회
- 응답예시:
```json
{
	"currentPage": 1,
	"totalPages": 2,
	"totalItemCount": 6,
	"data": [
		{
			"id": 1,
			"name": "string",
			"email": "string",
			"employeeNumber": "string",
			"phoneNumber": "string",
			"company": {
				"companyName": "string"
			}
		},
		...
	]
}
```
### PATCH[회사수정]
- URL: http://localhost:3001/companies/{companyId}
- 설명: 회사 정보 수정
- 요청예시:
```json
{
	"companyName": "string",
	"companyCode": "string"
}
```
- 응답예시:
```json
{
	"id": 1,
	"companyName": "string",
	"companyCode": "string",
	"userCount": 3
}
```

### DELETE[회사삭제]
- URL: http://localhost:3001/companies/{companyId}
- 설명: 회사 정보 삭제
- 응답예시:
```json
{
	"message": "회사 삭제 성공"
}
```
## 3. 실패 응답 예시
```json
400 Bad Request
{
	"message": "잘못된 요청입니다"
}
```

```json
401 Conflict
{
	"message": "관리자 권한이 필요합니다"
}
```
```json
{
  "message": "존재하지 않는 회사입니다"
}
```
## 4. 기능 요구사항
**어드민 전용 페이지**
- 어드민만 접근할 수 있는 페이지입니다.
- 회사 목록 / 기업별 유저 목록을 볼 수 있습니다.

**기업 등록 및 관리** 

- 기업명과 기업인증코드를 입력하여 기업을 등록할 수 있습니다.
- 유저의 회원가입 시, 올바른 기업명, 기업 인증코드가 필요합니다.
- 프로토타입엔 [기업등록]이 없지만, 디자인을 참고해서 진행해주세요.

## 5. 테스트 방법
- Postman 또는 프론트에서 요청 테스트
- DB에 회사 정보 생성/조회/수정/삭제됨

## 주의사항
- 모든 회사 API는 관리자 권한이 있는 사용자만 접근이 가능합니다.
- 삭제는 soft delete 방식이며, isDeleted 필드 값으로 처리됩니다.
- 회사 삭제 시 해당 회사에 소속된 유저 역시 삭제 처리 됩니다.