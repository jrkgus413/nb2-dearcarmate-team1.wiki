**최초작성일** : 2025-07-24 박규남  
**최종수정일** : 2025-07-24 박규남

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