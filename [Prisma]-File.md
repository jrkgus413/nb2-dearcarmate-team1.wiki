**최초작성일** : 2025-07-24 박규남  
**최종수정일** : 2025-08-13 박규남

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
`대용량 업로드`도 같은 `File` 모델을 사용할 수 있도록 고려해서 설계했습니다.

다만, `대용량 업로드`의 경우엔, 업로드 하면 내부 내용을 읽어서 차량 정보와 고객 정보를 업데이트하는 것이기 때문에 파일을 스토리지에 저장하지 않습니다.

`File` 의 논리 삭제(soft delete)가 구현되어 있지만, 특별한 경우가 아니면 사용되지 않고 그대로 스토리지에 남겨져 있도록 설계되어 있습니다.