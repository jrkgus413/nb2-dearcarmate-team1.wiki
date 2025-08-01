# Dear Carmate ERD 설계 (Mermaid 기반)

- 본 문서는 Dear Carmate 프로젝트의 데이터베이스 구조를 Mermaid ERD 형식으로 정의한 것입니다.  
- 아래 다이어그램은 주요 테이블 간의 관계, 각 테이블의 컬럼, 키(PK, FK), 제약조건 등을 포함합니다.

## ERD 다이어그램
- [dear_carmate ERD Cloud](https://www.erdcloud.com/d/HnkJtmgSmAPDPdz8n)
- [prisma editor ERD](https://prisma-editor.vercel.app/schema/16593?token=cmdpc5vkl01m5geqnbps87v74)
```mermaid
erDiagram
    companies {
        BigInt company_id PK
        String company_name
        String company_code
        DateTime created_at
        DateTime updated_at
        DateTime deleted_at
        Boolean is_deleted
    }
	
	companies ||--o{ customers : "회사고객"
    companies ||--o{ users:"직원소속"
	companies ||--o{ cars:"차량보유"
    companies ||--o{ contracts : "회사계약"

    users {
        BigInt id PK
        String name
        String email UK
        String phoneNumber
        String password
        String image_url
        DateTime createdAt
        DateTime updatedAt
        DateTime deletedAt
        Boolean isDeleted
        Boolean isAdmin
        BigInt companyId FK
        String companyCode
        String employeeNumber UK
    }
	
	users |o--|| user_images: "프로필 이미지"
	users |o--|{ contracts : "계약 건수"

    customers {
        BigInt id PK
        String name
        String gender
        String phoneNumber UK
        String email UK
        String ageGroup
        String region
        String memo
        DateTime createdAt
        DateTime updatedAt
        DateTime deletedAt
        Boolean isDeleted
        BigInt companyId FK
    }
	
	customers |o--|{ contracts : "계약 고객"

    cars {
        BigInt id PK
        String car_number UK
        String manufacturer
        String model
        String type
        Int manufacturing_year
        BigInt mileage
        BigInt price
        BigInt totalPrice
        Int accident_count
        String explanation
        String accident_details
        String status
        String image_url
        DateTime createdAt
        DateTime updatedAt
        DateTime deletedAt
        Boolean isDeleted
        BigInt companyId FK
    }
	
	cars |o--|{ contracts : "자동차 계약"
	cars |o--|{ car_images : "자동차 이미지"

    files {
        BigInt id PK
        String url UK
        String name
        String ext
        BigInt size
        DateTime createdAt
        DateTime deletedAt
        Boolean isDeleted
    }
	
	files |o--|| user_images : "사용자 프로필"
	files |o--|{ car_images : "자동차 이미지"
	files |o--|{ contract_documents : "계약 문서"

    contracts {
        BigInt id PK
        String contractName
        String status
        DateTime resolutionDate
        DateTime createdAt
        DateTime updatedAt
        DateTime deletedAt
        Boolean isDeleted
        BigInt carId FK
        BigInt customerId FK
        BigInt userId FK
        BigInt companyId FK
    }
	
	contracts |o--|{ contract_documents : "계약 문서"
	contracts |o--|{ meetings: "계약 일정"

    car_images {
        BigInt id PK
        BigInt fileId FK
        BigInt carId FK
    }
	

    contract_documents {
        BigInt id PK
        BigInt contractId FK
        BigInt fileId FK
        String fileName
    }

    user_images {
        BigInt id PK
        BigInt fileId FK, UK
        BigInt userId FK, UK
    }
	
    meetings {
        BigInt id PK
        BigInt contractId FK
    }
```

---

## 📌 참고 사항

- 모든 FK는 Non-Identifying 관계로 설계되어 있으며, 단일 PK를 따릅니다.
- `meetings`는 계약 1건에 대한 상담 일정을 나타내며, 알람 기능(당일/전날)을 지원합니다.

> 작성자: 권나현  
> 최초 작성일: 2025년 7월 24일  
> 최종 수정일: 2025년 7월 25일  
> - 2025 7월 25일 : File, Image '*_name' -> 'name' 으로 수정 | 박규남
> - 2025 7월 29일 : ERD Cloud 링크 내용 추가 | 박성국
> - 2025 8월 1일  : 수정된 ERD 코드로 변경 및 prisma editor 페이지 링크 업로드 | 박성국