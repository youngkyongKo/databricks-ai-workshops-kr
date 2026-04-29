# 워크샵: Databricks에서 소매 식료품 AI Agent 구축하기

Genie, Vector Search, 장기 메모리를 갖춘 대화형 AI Agent를 구축하고 배포합니다.

## 사전 요구사항

| 도구 | 설치 방법 |
|------|---------|
| Databricks CLI | `brew tap databricks/tap && brew install databricks` |
| uv | [설치 가이드](https://docs.astral.sh/uv/getting-started/installation/) |
| Node.js 20+ | [nodejs.org](https://nodejs.org) |
| jq | `brew install jq` |

워크스페이스에 필요한 기능: Serverless compute, Foundation Model API (Claude), Unity Catalog, Vector Search, Lakebase.

**시작 전 CLI 인증을 완료하세요:**
```bash
databricks auth login --host https://<your-workspace>.cloud.databricks.com --profile DEFAULT
databricks current-user me  # 정상 작동 확인
```

## 플레이스홀더

워크샵 전반에서 다음을 실제 값으로 교체하세요:

| 플레이스홀더 | 예시 |
|-------------|---------|
| `<CATALOG>` | `my_catalog` |
| `<SCHEMA>` | `retail_agent` |
| `<WAREHOUSE-ID>` | `databricks warehouses list`로 확인 |
| `<PROJECT-NAME>` | `retail-grocery-agent` (Lakebase autoscaling 프로젝트) |
| `<BRANCH-NAME>` | `production` (Lakebase autoscaling 브랜치) |
| `<GENIE-SPACE-ID>` | `01ef...abcd` (Genie URL에서 확인) |
| `<EXPERIMENT-ID>` | `1159599289265540` |

---

## Step 1: 리포지토리 복제

```bash
git clone https://github.com/AnanyaDBJ/databricks-ai-workshops.git
cd databricks-ai-workshops
```

---

## Step 2: 카탈로그 및 스키마 생성

Databricks SQL Editor에서 실행:

```sql
CREATE CATALOG IF NOT EXISTS <CATALOG>;
CREATE SCHEMA IF NOT EXISTS <CATALOG>.<SCHEMA>;
```

---

## Step 3: 구조화된 데이터 생성

```bash
cd data
```

`execute_sql.py`를 편집 — 19~20번째 줄의 `CATALOG`과 `SCHEMA`를 설정한 후 실행:

```bash
python execute_sql.py --profile DEFAULT --warehouse-id <WAREHOUSE-ID>
```

6개 테이블이 생성됩니다: customers, products, stores, transactions, transaction_items, payment_history.

---

## Step 4: 정책 문서 청크 생성

`execute_chunking.py`를 편집 — 18~19번째 줄의 `CATALOG`과 `SCHEMA`를 설정한 후 실행:

```bash
python execute_chunking.py --profile DEFAULT --warehouse-id <WAREHOUSE-ID>
```

7개 정책 문서를 청크 분할하여 `policy_docs_chunked` 테이블에 저장합니다.

---

## Step 5: Vector Search Endpoint 생성

Databricks UI에서: **Compute > Vector Search > Create Endpoint**

- Name: `freshmart-policies`
- 상태가 **READY**가 될 때까지 대기 (~5~10분)

---

## Step 6: Vector Search Index 생성

**Catalog Explorer**에서 `<CATALOG>.<SCHEMA>.policy_docs_chunked`로 이동:

1. **Create > Vector Search Index** 클릭
2. 설정: name=`policy_docs_index`, primary key=`chunk_id`, endpoint=Step 5에서 생성한 것, source column=`content`, model=`databricks-gte-large-en`, sync=Triggered
3. **Create** 클릭

전체 경로를 기록: `<CATALOG>.<SCHEMA>.policy_docs_index`

---

## Step 7: Genie Space 생성

Databricks UI에서: **Genie > New Genie Space**

1. Name: `Retail Grocery Data`
2. 스키마의 6개 테이블 모두 추가
3. SQL warehouse를 선택하고 **Create** 클릭
4. URL에서 **Space ID**를 복사

---

## Step 8: Lakebase Autoscaling 인스턴스 생성

```bash
# 프로젝트 생성
databricks api post /api/2.0/postgres/projects --json '{
  "name": "<PROJECT-NAME>"
}'

# 브랜치 생성
databricks api post /api/2.0/postgres/projects/<PROJECT-NAME>/branches --json '{
  "name": "<BRANCH-NAME>"
}'

# endpoint가 ACTIVE 상태인지 확인
databricks api get /api/2.0/postgres/projects/<PROJECT-NAME>/branches/<BRANCH-NAME>/endpoints \
  | jq '.endpoints[0].status.current_state'
# "ACTIVE"가 될 때까지 대기
```

나중에 사용할 PGHOST를 확인:
```bash
databricks api get /api/2.0/postgres/projects/<PROJECT-NAME>/branches/<BRANCH-NAME>/endpoints \
  | jq -r '.endpoints[0].status.hosts.host'
```

---

## Step 9: MLflow Experiment 생성

```bash
cd ../advanced
DATABRICKS_USERNAME=$(databricks current-user me | jq -r .userName)
databricks experiments create --name "/Users/$DATABRICKS_USERNAME/retail-grocery-ltm-memory"
```

반환된 `experiment_id`를 복사합니다.

---

## Step 10: 시스템 프롬프트 등록

```bash
uv run register-prompt --name <CATALOG>.<SCHEMA>.freshmart_system_prompt
```

---

## Step 11: 권한 부여

### Lakebase

Autoscaling Lakebase의 경우 Databricks identity를 통해 권한이 관리됩니다 — 수동 `psql` 역할 생성이 필요 없습니다. OAuth 연결 시 Databricks 사용자가 자동으로 인증됩니다.

### Genie Space

**Genie > 해당 Space > Share** > 사용자를 **Can Run** 권한으로 추가.

### Vector Search Index

**Catalog Explorer > 해당 index > Permissions** > 사용자를 **SELECT** 권한으로 추가.

### MLflow Experiment

**Experiments > 해당 experiment > Permissions** > 사용자를 **Can Manage** 권한으로 추가.

### Unity Catalog

```sql
GRANT USE CATALOG ON CATALOG <CATALOG> TO `your.email@company.com`;
GRANT USE SCHEMA ON SCHEMA <CATALOG>.<SCHEMA> TO `your.email@company.com`;
GRANT SELECT ON SCHEMA <CATALOG>.<SCHEMA> TO `your.email@company.com`;
```

---

## Step 12: 환경 변수 구성

```bash
cd advanced
cp .env.example .env
```

`.env` 편집:

```bash
DATABRICKS_CONFIG_PROFILE=DEFAULT
MLFLOW_EXPERIMENT_ID=<EXPERIMENT-ID>
LAKEBASE_AUTOSCALING_PROJECT=<PROJECT-NAME>
LAKEBASE_AUTOSCALING_BRANCH=<BRANCH-NAME>
GENIE_SPACE_ID=<GENIE-SPACE-ID>
VECTOR_SEARCH_INDEX=<CATALOG>.<SCHEMA>.policy_docs_index
PROMPT_REGISTRY_NAME=<CATALOG>.<SCHEMA>.freshmart_system_prompt
PGHOST=<your-lakebase-hostname>
PGUSER=your.email@company.com
PGDATABASE=databricks_postgres
```

Lakebase 호스트네임 확인 (Step 8에서):
```bash
databricks api get /api/2.0/postgres/projects/<PROJECT-NAME>/branches/<BRANCH-NAME>/endpoints \
  | jq -r '.endpoints[0].status.hosts.host'
```

---

## Step 13: 로컬 실행

```bash
uv run start-app
```

백엔드가 `http://localhost:8000`, 채팅 UI가 `http://localhost:3000`에서 시작됩니다.

`http://localhost:3000`을 열고 다음 프롬프트를 시도해 보세요:

- "매출 기준 상위 5개 상품은?" (Genie)
- "신선식품의 반품 정책은?" (Vector Search)
- "유기농 제품을 선호한다고 기억해줘" 후 새 채팅에서: "내 선호도가 뭐였지?" (Memory)

Databricks UI의 **Experiments > 해당 experiment**에서 트레이스를 확인하세요.

---

## Step 14: 배포 파일 구성

### `databricks.yml` — 리소스 정의 업데이트

`resources` 섹션에 실제 리소스 ID를 설정합니다:

```yaml
        - name: "experiment"
          experiment:
            experiment_id: "<EXPERIMENT-ID>"
            permission: "CAN_MANAGE"
        - name: "retail_grocery_genie"
          genie_space:
            name: "Retail Grocery Data"
            space_id: "<GENIE-SPACE-ID>"
            permission: "CAN_RUN"
        - name: "lakebase_memory"
          database:
            autoscaling_project: "<PROJECT-NAME>"
            autoscaling_branch: "<BRANCH-NAME>"
            database_name: "databricks_postgres"
            permission: "CAN_CONNECT_AND_CREATE"
        - name: "policy_docs_index"
          uc_securable:
            securable_full_name: "<CATALOG>.<SCHEMA>.policy_docs_index"
            securable_type: "TABLE"
            permission: "SELECT"
```

Prompt registry 값을 설정:
```yaml
          - name: PROMPT_REGISTRY_NAME
            value: "<CATALOG>.<SCHEMA>.freshmart_system_prompt"
```

---

## Step 15: Databricks Apps로 배포

```bash
# 유효성 검사
databricks bundle validate -t dev

# 배포
databricks bundle deploy -t dev

# 앱에 소스 코드 배포
DATABRICKS_USERNAME=$(databricks current-user me | jq -r .userName)
databricks apps deploy retail-grocery-ltm-memory \
  --source-code-path /Workspace/Users/$DATABRICKS_USERNAME/.bundle/retail_grocery_ltm_memory/dev/files
```

---

## Step 16: App 서비스 프린시팔 권한 부여

```bash
# 앱의 서비스 프린시팔 확인
SP_CLIENT_ID=$(databricks apps get retail-grocery-ltm-memory --output json | jq -r '.service_principal_client_id')

# Lakebase 권한 부여
uv run python scripts/grant_lakebase_permissions.py "$SP_CLIENT_ID" \
  --memory-type langgraph-short-term --project <PROJECT-NAME> --branch <BRANCH-NAME>
uv run python scripts/grant_lakebase_permissions.py "$SP_CLIENT_ID" \
  --memory-type langgraph-long-term --project <PROJECT-NAME> --branch <BRANCH-NAME>
```

서비스 프린시팔에 Genie Space 접근 권한도 부여하세요: **Genie > 해당 Space > Share** > 서비스 프린시팔을 **Can Run**으로 추가.

---

## Step 17: 앱 시작 및 확인

```bash
databricks apps start retail-grocery-ltm-memory

# URL 확인
APP_URL=$(databricks apps get retail-grocery-ltm-memory --output json | jq -r '.url')
echo "App URL: $APP_URL"

# API 테스트
TOKEN=$(databricks auth token | jq -r .access_token)
curl -X POST "${APP_URL}/invocations" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"input": [{"role": "user", "content": "What stores do you have?"}]}'
```

브라우저에서 앱 URL을 열고 Step 13과 동일한 프롬프트를 시도해 보세요.

---

## 문제 해결

| 문제 | 해결 방법 |
|-------|-----|
| `relation "store" does not exist` | 메모리 테이블이 아직 생성되지 않음 — 앱을 재시작하면 첫 번째 요청 시 자동 생성됩니다 |
| 앱이 `STOPPED` 상태에 머물러 있음 | `databricks apps start retail-grocery-ltm-memory` |
| API 호출 시 `302` 오류 | PAT가 아닌 OAuth 토큰을 사용하세요 (`databricks auth token`) |
| Lakebase 권한 거부 | Step 16을 다시 실행 (배포된 경우). 로컬: CLI 인증이 유효한지 확인 (`databricks auth token`) |
| `bundle validate` 실패 | `value_from` 이름이 resource `name` 필드와 정확히 일치하는지 확인 |
| Vector Search 결과 없음 | Catalog Explorer에서 인덱스에 데이터가 있는지 확인 |
| 로컬 앱 Lakebase 오류 | `.env`의 PGHOST/PGUSER 확인. 토큰 만료 시 `databricks auth login` 후 앱 재시작 |
| Genie 권한 오류 | 사용자에게 Can Run 부여 (Step 11) 또는 앱 서비스 프린시팔에 부여 (Step 16) |
| 앱 로그 확인 | **Apps > retail-grocery-ltm-memory > Logs** 또는 `databricks apps get-logs retail-grocery-ltm-memory` |
