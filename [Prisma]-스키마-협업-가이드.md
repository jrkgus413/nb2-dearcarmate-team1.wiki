**최초작성일** : 2025-07-24 박규남  
**최종수정일** : 2025-07-24 조가현

## 협업 방향 및 설계 원칙

1. 각자 자신이 담당한 모델만 유지보수

2. 관계성이 성립할 때엔 해당 모델 담당자와 논의 후 수정

## Prisma 디렉토리 구조

```bash
prisma
┣ models
┃ ┗ car.prisma
┃ ┗ company.prisma
┃ ┗ contract_document.prisma
┃ ┗ contract.prisma
┃ ┗ customer.prisma
┃ ┗ file.prisma
┃ ┗ image.prisma
┃ ┗ meeting.prisma
┃ ┗ refresh_token.prisma
┃ ┗ user.prisma
┃ merege-schema.js
┃ schema.prisma
```

## node 명령어
```json
"scripts": {
  "prisma:build": "node prisma/merge-schema.js",
  "prisma:migrate": "npm run prisma:build && npx prisma migrate dev",
  "prisma:studio": "npx prisma studio"
}
```

## 스키마 규칙

### 1. 관계 정의 규칙
Prisma 권고에 따르면 외래 키를 가진 쪽에서 관계를 정의합니다.

아래 예시는 우리 프로젝트가 아니라 일반적인 예시입니다.

```prisma
// 홍길동은 작업 시 특정 모델이 N 개 참조한다는 것만 표기
model User {
  id    Int     @id @default(autoincrement())
  name  String
  posts Post[]
}
```

```prisma
// 고길동은 작업 시 관계를 명확하게 작성
model Post {
  id      Int   @id @default(autoincrement())
  title   String
  userId  Int
  user    User  @relation(fields: [userId], references: [id])
}
```

### 2. 모델 네이밍 규칙 및 병합 시 처리
모델 충돌 방지를 위해, 개별 .prisma 파일 내에서는 다음과 같이 기능명 + Model 형태로 모델명을 지정합니다.
- 개별 파일 내 모델명: `기능명 + Model` 형식 사용 (예: `UserModel`, `ContractModel`)
- 병합 시 `merge-schema.js`가 모델명을 실제 모델명으로 자동 변경 (예: `UserModel → User`)

### 3.개별 스키마에서 관계 선언 방법

Prisma의 병합 구조를 사용하는 프로젝트에서는 다음과 같은 규칙에 따라 관계(Relation)를 선언합니다.

1. 관계는 외래 키를 가진 쪽에서만 선언
   - Prisma 공식 권장 방식이며, 충돌을 방지합니다.
   - 예: ContractModel이 userId를 가지므로 contract.prisma에서 관계 선언

2. 참조 모델명은 병합 후 최종 모델명을 기준으로 사용
   - 예: 실제 user.prisma에서는 UserModel이지만, 관계에서는 User로 참조
   - 병합 스크립트가 UserModel → User로 자동 변환하므로 혼란이 없도록 주의

3. 관계 모델의 반대편에서는 배열로만 정의
   - 외래 키가 없는 쪽에서는 관계만 표현합니다.
```prisma
model UserModel {
  contracts ContractModel[]
}
```
