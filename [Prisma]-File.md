**최초작성일** : 2025-07-24 박규남  
**최종수정일** : 2025-08-12 박규남

## 모델 구조
```prisma
model File {
  id        BigInt    @id @default(autoincrement())
  url       String    @unique
  name      String
  ext       String
  size      BigInt
  createdAt DateTime  @default(now())
  deletedAt DateTime?
  isDeleted Boolean   @default(false)

  userImage         UserImage?
  carImages         CarImage[]
  contractDocuments ContractDocument[]
}
```

## 설계 방향
`대용량 업로드`도 같은 File 모델을 사용할 수 있도록 고려해서 설계했습니다.

다만, `대용량 업로드`의 경우엔, 업로드 하면 내부 내용을 읽어서 차량 정보와 고객 정보를 업데이트하는 것이기 때문에 파일을 스토리지에 저장할 필요가 없을 수도 있습니다.

또한, 해당 File 의 논리 삭제(soft delete)가 필요하지 않을 경우 수정 될 수 있습니다.