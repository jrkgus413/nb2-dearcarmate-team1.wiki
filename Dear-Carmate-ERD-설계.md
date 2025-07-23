# Dear Carmate ERD 설계 (Mermaid 기반)

- 본 문서는 Dear Carmate 프로젝트의 데이터베이스 구조를 Mermaid ERD 형식으로 정의한 것입니다.  
- 아래 다이어그램은 주요 테이블 간의 관계, 각 테이블의 컬럼, 키(PK, FK), 제약조건 등을 포함합니다.

## 🧭 ERD 다이어그램

```mermaid
erDiagram

  users ||--o{ contracts : "담당자"
  customers ||--o{ contracts : "고객"
  cars ||--o{ contracts : "계약차량"
  contracts ||--o{ contract_documents : "계약서"
  users ||--o{ refresh_tokens : "토큰보유"
  companies ||--o{ users : "직원소속"
  companies ||--o{ cars : "차량보유"
  companies ||--o{ customers : "고객소속"
  files ||--o{ cars : "대량업로드"
  files ||--o{ customers : "대량업로드"
  contract_documents ||--o{ images : "스캔이미지"
  contracts ||--|| meetings : "상담일정"

  users {
    int id PK ""
    int company_id FK ""
    string name ""
    string email UNIQUE ""
    string phone_number ""
    string password ""
    string image_url ""
    timestamp created_at ""
    timestamp updated_at ""
    boolean is_deleted ""
    timestamp deleted_at ""
    boolean is_admin ""
    string employee_number ""
    string company_code ""
  }

  customers {
    int id PK ""
    string name ""
    string gender ""
    string phone_number ""
    int age_group ""
    string region ""
    string email ""
    string memo ""
    int company_id FK ""
    timestamp created_at ""
    timestamp updated_at ""
  }

  contracts {
    int id PK ""
    int user_id FK ""
    int customer_id FK ""
    int car_id FK ""
    string status ""
    timestamp created_at ""
    timestamp updated_at ""
    boolean is_deleted ""
  }

  contract_documents {
    int id PK ""
    int contract_id FK ""
    string name ""
    string file_url ""
    timestamp created_at ""
    timestamp updated_at ""
    timestamp deleted_at ""
    boolean is_deleted ""
  }

  cars {
    int id PK ""
    string car_number ""
    string manufacturer ""
    string model ""
    int manufacturing_year ""
    int mileage ""
    bigint price ""
    int accident_count ""
    string explanation ""
    string accident_details ""
    string status ""
    string image_url ""
    int company_id FK ""
    int upload_file_id FK ""
    timestamp created_at ""
    timestamp updated_at ""
    boolean is_deleted ""
  }

  companies {
    int id PK ""
    string company_code ""
    string name ""
    timestamp created_at ""
    timestamp updated_at ""
  }

  refresh_tokens {
    int id PK ""
    int user_id FK ""
    string token ""
    timestamp created_at ""
    timestamp expired_at ""
  }

  files {
    int id PK ""
    string url ""
    string ext ""
    string reference_id ""
    string reference_type ""
    string file_name ""
    timestamp created_at ""
  }

  images {
    int id PK ""
    string url ""
    string ext ""
    string reference_id ""
    string reference_type ""
    string file_name ""
    timestamp created_at ""
    int contract_id ""
  }

  meetings {
    int id PK ""
    int contract_id FK ""
    timestamp date ""
    timestamp alarm_today ""
    timestamp alarm_previous_day ""
  }
```

---

## 📌 참고 사항

- 모든 FK는 Non-Identifying 관계로 설계되어 있으며, 단일 PK를 따릅니다.
- `meetings`는 계약 1건에 대한 상담 일정을 나타내며, 알람 기능(당일/전날)을 지원합니다.

> 작성자: 권나현  
> 최종 등록일: 2025년 7월 24일
