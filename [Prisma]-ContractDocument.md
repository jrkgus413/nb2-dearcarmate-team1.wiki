# ContractDocument API 문서

## 1. 계약서 모델 (ContractDocument)
```prisma
model ContractDocument {
  
  id          BigInt   @id @default(autoincrement())
  contractId  BigInt   
  fileId      BigInt   @unique()

  fileName    String

  contract    Contract @relation(fields: [contractId], references: [id], onDelete: Cascade)
  file        File @relation(fields: [fileId], references: [id], onDelete: Cascade)

  @@index([contractId, fileId])
}
```
