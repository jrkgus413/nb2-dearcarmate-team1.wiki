# Alam 모델
## 개요
- 미팅(Meeting)의 알림 시각을 저장하는 엔티티입니다.
- 해당 알림은 특정 미팅에 종속되며, 미팅이 삭제/변경되면 FK 정책에 따라 연쇄(Cascade) 로 정리됩니다.
```prisma
model Alarm {
  id        BigInt   @id @default(autoincrement())
  time      DateTime

  meetingId BigInt
  meeting   Meeting  @relation(fields: [meetingId], references: [id], onDelete: Cascade, onUpdate: Cascade)

  @@index([meetingId])
  @@index([time])
  // 필요 시 중복 방지를 위한 유니크 인덱스 권장:
  // @@unique([meetingId, time])
}
```
