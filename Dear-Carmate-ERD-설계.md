# Dear Carmate ERD 설계 (Mermaid 기반)

- 본 문서는 Dear Carmate 프로젝트의 데이터베이스 구조를 Mermaid ERD 형식으로 정의한 것입니다.  
- 아래 다이어그램은 주요 테이블 간의 관계, 각 테이블의 컬럼, 키(PK, FK), 제약조건 등을 포함합니다.

## ERD 다이어그램
[dear_carmate ERD Cloud](https://www.erdcloud.com/d/HnkJtmgSmAPDPdz8n)
```mermaid
erDiagram
	direction TB
	users {
		int id PK ""  
		int company_id FK ""  
		string name UK ""  
		string email UK ""  
		string phone_number  ""  
		string password  ""  
		string image_url  ""  
		timestamp created_at  ""  
		timestamp updated_at  ""  
		timestamp deleted_at  ""  
		boolean is_deleted  ""  
		boolean is_admin  ""  
		string company_code UK ""  
		string employee_number UK ""  
	}

	contracts {
		int id PK ""  
		int user_id FK ""  
		int customer_id FK ""  
		int car_id FK ""  
		string status  ""  
		timestamp created_at  ""  
		timestamp updated_at  ""  
		timestamp deleted_at  ""  
		boolean is_deleted  ""  
	}

	customers {
		int id PK ""  
		string name  ""  
		string gender  ""  
		string phone_number UK ""  
		int age_group  ""  
		string region  ""  
		string email UK ""  
		string memo  ""  
		int company_id FK ""  
		timestamp created_at  ""  
		timestamp updated_at  ""  
		timestamp deleted_at  ""  
		boolean is_deleted  ""  
	}

	cars {
		int id PK ""  
		int company_id FK ""  
		bigint upload_file_id FK ""  
		string car_number UK ""  
		string manufacturer  ""  
		string model  ""  
		int manufacturing_year  ""  
		bigint mileage  ""  
		bigint price  ""  
		int accident_count  ""  
		string explanation  ""  
		string accident_details  ""  
		string status  ""  
		string image_url  ""  
		timestamp created_at  ""  
		timestamp updated_at  ""  
		timestamp deleted_at  ""  
		boolean is_deleted  ""  
	}

	contract_documents {
		int id PK ""  
		int contract_id FK ""  
		string name  ""  
		string image_url  ""  
		timestamp created_at  ""  
		timestamp updated_at  ""  
		timestamp deleted_at  ""  
		boolean is_deleted  ""  
	}

	refresh_tokens {
		int id PK ""  
		int user_id FK ""  
		string token  ""  
		timestamp created_at  ""  
		timestamp expired_at  ""  
	}

	companies {
		int id PK ""  
		string company_code UK ""  
		string name  ""  
		timestamp created_at  ""  
		timestamp updated_at  ""  
		timestamp deleted_at  ""  
		boolean is_deleted  ""  
	}

	files {
		int id PK ""  
		string url  ""  
		string ext  ""  
		string reference_id  ""  
		string reference_type  ""  
		string name  ""  
		timestamp created_at  ""  
		timestamp deleted_at  ""  
		boolean is_deleted  ""  
	}

	images {
		int id PK ""  
		int contract_id FK ""  
		string url  ""  
		string ext  ""  
		string reference_id  ""  
		string reference_type  ""  
		string name  ""  
		timestamp created_at  ""  
		timestamp deleted_at  ""  
		boolean is_deleted  ""  
	}

	meetings {
		int id PK ""  
		timestamp date  ""  
		timestamp alarm_today  ""  
		timestamp alarm_previous_day  ""
		timestamp created_at  ""
		timestamp updated_at  ""
		timestamp deleted_at  ""   
	}

	users||--o{contracts:"담당자"
	customers||--o{contracts:"고객"
	cars||--o{contracts:"계약차량"
	contracts||--o{contract_documents:"계약서"
	users||--o{refresh_tokens:"토큰보유"
	companies||--o{users:"직원소속"
	companies||--o{cars:"차량보유"
	companies||--o{customers:"고객소속"
	files||--o{cars:"대량업로드"
	files||--o{customers:"대량업로드"
	contract_documents||--o{images:"스캔이미지"
	contracts||--||meetings:"상담일정"
        cars||--o{images:"차량사진"
        users||--||images:"프로필사진"

```

---

## 📌 참고 사항

- 모든 FK는 Non-Identifying 관계로 설계되어 있으며, 단일 PK를 따릅니다.
- `meetings`는 계약 1건에 대한 상담 일정을 나타내며, 알람 기능(당일/전날)을 지원합니다.

> 작성자: 권나현  
> 최초 작성일: 2025년 7월 24일  
> 최종 수정일: 2025년 7월 25일  
> - 2025 7월 25일 : File, Image '*_name' -> 'name' 으로 수정 | 박규남