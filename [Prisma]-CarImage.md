# CarImage 모델
## 개요
- 차량(Car)과 파일(File)을 연결하는 다대다(1:N, N:1) 브리지 엔티티입니다.
- 한 차량에 여러 이미지를 붙일 수 있고, 같은 파일을 여러 차량에 재사용할 수도 있습니다.
- @@unique([carId, fileId])로 **중복 연결(같은 파일을 같은 차량에 두 번 연결)**을 막습니다. 
- 차량이 삭제되면 연결도 Cascade로 함께 정리됩니다.
```prisma
model CarImage {
  id      BigInt @id @default(autoincrement())
  fileId  BigInt
  carId   BigInt

  file    File   @relation(fields: [fileId], references: [id])
  car     Car    @relation(fields: [carId], references: [id], onDelete: Cascade)

  @@unique([carId, fileId])
  @@index([carId])
}
```