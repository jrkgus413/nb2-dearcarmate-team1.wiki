# UserImage 모델
## 개요
- 사용자 프로필 이미지를 나타내는 1:1 매핑 엔티티입니다.
- 각 User는 이미지 1장만, 각 File도 단 한 UserImage에만 연결되도록 userId와 fileId를 각각 @unique로 보장합니다.
- 사용자가 삭제되면 연결된 UserImage는 연쇄 삭제(Cascade) 됩니다. 
- 반대로 File 쪽은 Cascade가 없으므로 File을 지우기 전에 UserImage를 먼저 정리해야 합니다.

```prisma
model UserImage {
  id      BigInt @id @default(autoincrement())
  fileId  BigInt @unique
  userId  BigInt @unique

  file    File   @relation(fields: [fileId], references: [id])
  user    User   @relation(fields: [userId], references: [id], onDelete: Cascade)
}
```
