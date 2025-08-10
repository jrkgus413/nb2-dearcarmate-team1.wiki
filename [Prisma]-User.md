# User API 문서
- 개요
/users 엔드포인트를 통해 기업 소속 직원 회원가입을 처리합니다.
회사 인증 코드를 통해 소속 기업을 확인하며, 이메일·사원번호 중복 검증, 비밀번호 해싱 등 보안 처리도 포함되어 있습니다.

## 1. 유저 모델 (User)

```prisma
model User {
  id                   BigInt          @id @default(autoincrement())
  name                 String          @db.VarChar(50)
  email                String          @unique @db.VarChar(50)
  phoneNumber          String          @db.VarChar(13)
  password             String          @db.VarChar(150)
  image_url            String?
  company              String
  createdAt            DateTime        @default(now()) @db.Timestamp()
  updatedAt            DateTime        @updatedAt @db.Timestamp()
  deletedAt            DateTime?       @db.Timestamp()
  isDeleted            Boolean         @default(false)
  isAdmin              Boolean         @default(false)
  companyId           BigInt
  companyCode         String           @db.VarChar(50)
  employeeNumber      String           @unique @db.VarChar(50)
  affiliatedCompany   Company          @relation(fields: [companyId], references: [id])
  userImage           UserImage?
  contracts           Contract[]
}
```

## 2. API Endpoints
### POST [회원가입]
- URL: http://localhost:3001/users
- 설명: 유저 회원가입 처리
- 요청 예시:
```json
{
  "name": "홍길동",
  "email": "hong@example.com",
  "employeeNumber": "EMP001",
  "phoneNumber": "010-1234-5678",
  "password": "password1234",
  "passwordConfirmation": "password1234",
  "companyName": "햇살카",
  "companyCode": "sunshine"
}
```

- 응답예시:
```json
{
  "id": 1,
  "name": "홍길동",
  "email": "hong@example.com",
  "employeeNumber": "EMP001",
  "phoneNumber": "010-1234-5678",
  "imageUrl": null,
  "isAdmin": false,
  "company": {
    "companyCode": "sunshine"
  }
}
```
### GET [내 정보 조회]
- URL: http://localhost:3001/users/me
- 설명: 로그인한 사용자의 정보를 조회하여 출력

- 응답예시:
```json
{
  "id": 1,
  "name": "string",
	"email": "string",
	"employeeNumber": "string",
	"phoneNumber": "string",
	"imageUrl": "string",
	"isAdmin": true,
	"company": {
		"companyCode": "string"
	}
}
```
### PATCH [내 정보 수정]
- URL: http://localhost:3001/users/me
- 설명: 로그인한 사용자의 정보 수정. 정보 수정 시 현재 비밀번호를 입력하여 2차 검증 진행.
- 요청 예시:
```json
{
	"employeeNumber": "string",
	"phoneNumber": "string",
	"currentPassword": "string",
	"password": "string",
	"passwordConfirmation": "string",
	"imageUrl": "string"
}
```
- 응답예시:
```json
{
  "id": 1,
  "name": "string",
	"email": "string",
	"employeeNumber": "string",
	"phoneNumber": "string",
	"imageUrl": "string",
	"isAdmin": true,
	"company": {
		"companyCode": "string"
	}
}
```
### DELETE [회원 탈퇴]
- URL: http://localhost:3001/users/me
- 설명
  - 로그인한 사용자가 본인 계정을 소프트 삭제한다.
  - 토큰은 별도 무효화하지 않고, 인증 미들웨어에서 isDeleted 검증으로 차단한다.
  - 연관 데이터(계약/이미지/로그 등)는 그대로 유지하고, 조회 시 “탈퇴한 사용자” 라벨 처리 
    권장 한다.
- 응답예시:
```json
{
  "message": "유저 삭제 성공"
}
```
### DELETE [유저 삭제]
- URL: http://localhost:3001/users/{userId}
- 설명
  - 관리자가 특정 사용자를 소프트 삭제한다.
  - 토큰은 별도 무효화하지 않고, 인증 미들웨어에서 isDeleted 가드로 차단한다.
  - 연관 데이터는 유지하며. 조회 시 삭제된 유저는 “탈퇴한 사용자”로 표시 권장한다.
  - 이미 삭제된 사용자나 존재하지 않는 사용자는 404로 응답한다.
- 응답예시:
```json
{
  "message": "유저 삭제 성공"
}
```
## 3. 실패 응답 예시
```json
400 Bad Request
{
	"message": "비밀번호와 비밀번호 확인이 일치하지 않습니다"
}
```

```json
409 Conflict
{
	"message": "이미 존재하는 이메일입니다"
}
```
## 4. 처리 로직 요약

- password는 bcrypt로 해싱하여 저장
- companyCode를 통해 회사 조회 후 companyId 저장
- 이메일, 사원번호는 고유 제약 조건으로 중복 방지
- soft delete 구조를 고려해 isDeleted, deletedAt 필드 포함
- 사용자 정보 수정 시 비밀번호 2차 검증 필요

## 5. 테스트 방법
- Postman 또는 프론트에서 요청 테스트
- DB에 회원 정보가 정상 저장되고, 회사와 관계가 연결되는지 확인