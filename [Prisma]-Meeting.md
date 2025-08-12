# Meeting 모델
## 개요
- 계약(Contract)과 연결된 미팅 일정을 저장하는 엔티티입니다.
- 계약이 삭제/변경될 때 미팅의 FK가 Cascade로 함께 정리되도록 설계되어 있습니다.

```prisma
model Meeting {
  id         BigInt   @id @default(autoincrement())

  contractId BigInt
  contract   Contract @relation(fields: [contractId], references: [id], onDelete: Cascade, onUpdate: Cascade)

  date       DateTime
  alarms     Alarm[]
}
```