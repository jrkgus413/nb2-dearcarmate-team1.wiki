**최초작성일** : 2025-07-30 박규남  
**최종수정일** : 2025-08-13 박규남  

## 설계원칙
1. 지원하지 않는 API 호출이 들어왔을 때, `404` 로 에러를 던지는 미들웨어

## 코드
```typescript
export const notFoundHandler: RequestHandler = (_req: Request, _res: Response, next: NextFunction) => {
  const message = `요청된 페이지를 찾을 수 없습니다.`;
  next(new NotFoundError(message));
};
```