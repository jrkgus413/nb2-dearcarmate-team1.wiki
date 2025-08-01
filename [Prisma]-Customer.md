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
# 문제 해결
## 25년 7월 30일
- enum을 추가해서 DB에 잘못된 값이 들어오는 것을 막으려고 하였습니다. 
```prisma
gender      Gender
ageGroup    Age
region      Region
```

---
## 25년 7월 31일
- enum에 숫자를 추가할 수 없고 정상적인 실행을 위해서는 중간 매핑 계층을 만들어야 했습니다.
  - 하지만, 복잡도가 증가하여서 이 부분을 다시 문자열로 바꾸고 용량도 넉넉하게 주었습니다.
```
gender      String   @db.Char(6)
ageGroup    String   @db.Char(7)
region      String   @db.Char(7)
```

---
## 25년 8월 1일
- API 리턴할 때, 공백이 함께 리턴되고 고객 등록의 요구사항에 맞지 않는 제약조건이 있어서 수정해야 합니다.
- psql로 작업할 때, 대문자가 문제가 되서 `@map`을 통해서 문제를 해결해야 합니다.
- 관련 이슈: [#93](https://github.com/jrkgus413/nb2-dearcarmate-team1/issues/93)