## BigInt 전역 직렬화 처리

### 설계 원칙
1. 모든 API 응답에서 `BigInt` 타입 필드가 포함될 수 있음
2. JavaScript의 `JSON.stringify`는 `BigInt`를 지원하지 않으므로, 응답 시 서버에서 전역적으로 변환 처리 필요
3. 안전한 범위(`Number.isSafeInteger`) 내에서는 `number`로 변환하고, 그 외는 `string`으로 변환하여 클라이언트에서 파싱 가능하도록 처리

---

### 글로벌 BigInt 직렬화 미들웨어
`res.json` 메서드를 오버라이드하여 모든 JSON 응답에서 `BigInt` 값을 직렬화할 수 있도록 설정합니다.  
직렬화 로직은 별도 유틸 함수로 분리되어 있으며, Express 앱 초기 설정 시 글로벌 미들웨어로 등록되어야 합니다.

```ts
import { Request, Response, NextFunction } from 'express';
import { safeJsonStringify } from '../utils/bigint.util';

export const bigintSerialization = (_req: Request, res: Response, next: NextFunction) => {
  res.json = (data) => {
    const jsonStr = safeJsonStringify(data);
    res.setHeader('Content-Type', 'application/json');
    return res.send(jsonStr);
  };

  next();
};
```

---

### BigInt 직렬화 유틸리티

- BigInt 타입을 순회하며 다음 기준에 따라 변환합니다:
   - 안전한 범위(`Number.isSafeInteger`)일 경우: `number`로 변환  
   - 그 외 너무 크거나 작은 경우: `string`으로 변환

이를 통해 클라이언트에서 파싱 시 `BigInt`로 인한 JSON 직렬화 오류를 방지할 수 있습니다.
```ts
export const safeJsonStringify = (obj: any) => {
  return JSON.stringify(obj, (_key, value) => {
    if (typeof value === 'bigint') {
      const num = Number(value);
      if (Number.isSafeInteger(num)) {
        return num; // 안전한 정수 범위 내: number로 변환
      } else {
        return value.toString(); // 그 외: string으로 변환
      }
    }
    return value;
  });
};
```


---

### 적용 위치

- Express 앱의 초기 설정 단계에서 `app.use()`를 통해 등록해야 함
- 에러 핸들러(`globalErrorHandler`) 이전에 위치시켜 에러 응답에도 적용 가능

---

### 추가 개선

- Prisma 또는 기타 ORM에서 반환되는 결과에 대해 자동 적용 여부 확인 예정
- 필요 시 클라이언트 측에서 `BigInt` 문자열을 다시 역직렬화할 수 있는 유틸리티 제공 고려
