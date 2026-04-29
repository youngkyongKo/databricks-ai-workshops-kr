# 워크샵용 합성 데이터 생성

이 폴더에는 워크샵에 필요한 모든 데이터를 생성하는 스크립트와 소스 문서가 포함되어 있습니다. Unity Catalog에 두 가지 유형의 데이터를 생성합니다:

1. **구조화된 소매 데이터** — 합성 고객, 상품, 매장, 거래, 결제 정보
2. **청크 분할된 정책 문서** — Vector Search를 위해 오버래핑 텍스트 청크로 분할된 마크다운 정책 문서

## 폴더 구조

```
data/
├── README.md
├── create_structured_data.py     # PySpark 스크립트 — 구조화된 테이블 생성 (클러스터 또는 로컬에서 실행)
├── create_chunked_docs.py        # PySpark 스크립트 — 정책 문서 청크 분할 (UC Volumes 접근 필요)
├── execute_sql.py                # 로컬 스크립트 — SQL REST API로 구조화된 테이블 생성
├── execute_chunking.py           # 로컬 스크립트 — SQL REST API로 정책 문서 청크 분할
├── run_sql_generation.py         # 로컬 스크립트 — Databricks CLI로 구조화된 테이블 생성
└── policy_docs/                  # 소스 마크다운 정책 문서 (7개 파일)
    ├── customer_service_guidelines.md
    ├── delivery_pickup_procedures.md
    ├── membership_loyalty_program.md
    ├── privacy_policy.md
    ├── product_safety_recalls.md
    ├── return_refund_policy.md
    └── store_operating_procedures.md
```

## 스크립트 개요

**두 가지 작업**이 있으며, 각각 여러 실행 방식을 제공합니다:

### 작업 1: 구조화된 소매 데이터 생성

6개 테이블 생성: `customers` (200행), `products` (~500), `stores` (10), `transactions` (2000), `transaction_items` (~8000+), `payment_history` (400).

| 스크립트 | 실행 환경 | 방식 |
|--------|---------|--------|
| `create_structured_data.py` | Databricks 클러스터 또는 PySpark가 설치된 로컬 | PySpark DataFrames |
| `execute_sql.py` | 로컬 머신 | SQL via REST API (`urllib`) |
| `run_sql_generation.py` | 로컬 머신 | SQL via `databricks api` CLI |

### 작업 2: Vector Search를 위한 정책 문서 청크 분할

`policy_docs/`에서 7개 마크다운 파일을 읽어 오버래핑 청크(1000자, 200 오버랩)로 분할한 후 `policy_docs_chunked` 테이블에 저장합니다.

| 스크립트 | 실행 환경 | 방식 |
|--------|---------|--------|
| `create_chunked_docs.py` | Databricks 클러스터 또는 PySpark가 설치된 로컬 | PySpark + UC Volumes |
| `execute_chunking.py` | 로컬 머신 | SQL via REST API (`urllib`) |

## TODO: 새 워크스페이스 적용 시 변경사항

### 필수 변경 (전체 5개 스크립트)

**모든** 스크립트 상단의 두 상수를 업데이트하세요:

| 상수 | 현재 값 | 변경할 값 |
|----------|---------------|-----------|
| `CATALOG` | `"qsic_workshop_prep_catalog"` | 사용할 Unity Catalog 이름 |
| `SCHEMA` | `"retail_agent"` | 대상 스키마 이름 |

업데이트할 파일:
- [ ] `create_structured_data.py` — `CATALOG`과 `SCHEMA`가 있는 줄
- [ ] `create_chunked_docs.py` — `CATALOG`과 `SCHEMA`가 있는 줄
- [ ] `execute_sql.py` — `CATALOG`과 `SCHEMA`가 있는 줄
- [ ] `execute_chunking.py` — `CATALOG`과 `SCHEMA`가 있는 줄
- [ ] `run_sql_generation.py` — `CATALOG`과 `SCHEMA`가 있는 줄

### 새 워크스페이스 사전 요구사항

- [ ] Unity Catalog에서 대상 카탈로그와 스키마 생성
- [ ] PySpark 스크립트용: Databricks 클러스터에서 실행 (예: `databricks jobs submit`) 또는 PySpark + UC 연결이 가능한 로컬 환경
- [ ] `create_chunked_docs.py`용: UC Volume을 생성하고 `policy_docs/*.md` 파일을 업로드:
  ```bash
  databricks fs cp ./policy_docs/ dbfs:/Volumes/<CATALOG>/<SCHEMA>/policy_docs/ --recursive --profile <profile>
  ```
- [ ] 로컬 스크립트용: `databricks` CLI가 설치되고 프로필이 구성되어 있어야 함
- [ ] 로컬 스크립트용: SQL warehouse가 실행 중이어야 하며 warehouse ID를 확인

### 실행 인자 (로컬 스크립트만 해당)

로컬 스크립트는 CLI 인자를 사용합니다 — 하드코딩된 워크스페이스 URL이 없습니다:

```bash
# 구조화된 데이터 생성
python execute_sql.py --profile <PROFILE> --warehouse-id <WAREHOUSE_ID>
python run_sql_generation.py --profile <PROFILE> --warehouse-id <WAREHOUSE_ID>

# 문서 청크 분할
python execute_chunking.py --profile <PROFILE> --warehouse-id <WAREHOUSE_ID>
```

### 데이터 생성 후: Genie Space 설정

구조화된 소매 테이블이 생성된 후, 비즈니스 사용자가 자연어로 데이터를 조회할 수 있도록 Genie Space를 설정합니다.

- [ ] REST API (`POST /api/2.0/genie/spaces`) 또는 Databricks UI를 통해 **Genie Space 생성**
  - Title: 예시 `"QSIC Retail Agent"`
  - Description: Genie 컨텍스트를 위한 소매 데이터셋 설명
  - Table identifiers: 6개 구조화된 테이블 모두 추가 (`customers`, `products`, `stores`, `transactions`, `transaction_items`, `payment_history`)
  - Warehouse ID: Pro 또는 Serverless SQL warehouse
- [ ] 위 작업을 REST API로 자동화하는 **설정 스크립트 작성** (`create_genie_space.py`)
- [ ] Genie가 소매 테이블에 대한 자연어 쿼리에 응답하는지 확인

### 청크 분할 후: Vector Search 설정

`policy_docs_chunked` 테이블이 채워진 후, 시맨틱 검색을 위한 Vector Search endpoint와 index를 생성합니다.

- [ ] Python SDK를 사용하여 **Vector Search endpoint 생성**:
  ```python
  from databricks.vector_search.client import VectorSearchClient
  client = VectorSearchClient()
  client.create_endpoint(name="<ENDPOINT_NAME>", endpoint_type="STANDARD")
  ```
- [ ] Endpoint가 `READY` 상태가 될 때까지 **대기** (수 분 소요 가능)
- [ ] 청크 분할된 정책 테이블에 **Delta Sync index 생성**:
  ```python
  client.create_delta_sync_index(
      endpoint_name="<ENDPOINT_NAME>",
      source_table_name="<CATALOG>.<SCHEMA>.policy_docs_chunked",
      index_name="<CATALOG>.<SCHEMA>.policy_docs_vs_index",
      pipeline_type="TRIGGERED",
      primary_key="chunk_id",
      embedding_source_column="content",
      embedding_model_endpoint_name="databricks-gte-large-en",
  )
  ```
- [ ] Endpoint + index 생성을 자동화하는 **설정 스크립트 작성** (`create_vector_search.py`)
- [ ] **인덱스 동기화** 후 유사도 검색이 관련 정책 청크를 반환하는지 확인

### 기타 고려사항

- [ ] Databricks CLI 프로필이 올바른 워크스페이스 호스트를 가리키는지 확인
- [ ] 서비스 프린시팔 또는 사용자가 대상 스키마에 대해 `CREATE TABLE` 및 `WRITE` 권한을 가지고 있는지 확인
- [ ] 청킹 파라미터(크기/오버랩)를 변경하는 경우, `create_chunked_docs.py`와 `execute_chunking.py`를 동일하게 업데이트
- [ ] 모든 스크립트에서 `random.seed(42)`를 사용하여 재현성 보장 — 매 실행 시 동일한 데이터 생성
- [ ] 워크스페이스에 임베딩 생성을 위한 Foundation Model API endpoint (예: `databricks-gte-large-en`)가 사용 가능한지 확인
