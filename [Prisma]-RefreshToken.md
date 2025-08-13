# 인증 API 문서

## 1. RefreshToken 모델
```prisma
model RefreshToken {
  id BigInt @id @default(autoincrement())
}
```

### 개요

로그아웃 시 리프레시 토큰 을 저장하여 `refresh` 가 동작하지 않도록 블랙리스트 처리하기 위한 모델 입니다.

### 구현

일정 상의 구현 시간 부족과 필수 구현 부분이 아니라서 모델만 생성되고 사용되지 않음.