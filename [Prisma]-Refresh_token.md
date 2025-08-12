# 인증 API 문서

## 1. Refresh_token 모델 (Refresh_token)
```prisma
model RefreshToken {
  id BigInt @id @default(autoincrement())
}
```
- **개요**

  ㄴ 세션 갱신에 사용될 리프레시 토큰 엔티티의 기본 키를 정의합니다.
