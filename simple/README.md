# Databricks에서 첫 번째 AI Agent 구축하기

가상의 식료품 체인 **FreshMart**를 위한 대화형 AI 어시스턴트를 만들어 봅니다 — Databricks 관리형 서비스만 사용하며, 초기 설정 후에는 코딩이 필요 없습니다.

---

## 구축할 내용

| 기능 | 사용 기술 | 예시 |
|---|---|---|
| **데이터에 대한 질문** | Genie Space | "매출 기준 상위 5개 상품은?" |
| **매장 정책 조회** | Vector Search | "신선식품의 반품 정책은?" |
| **대화형 AI Agent** | Playground / Agent Builder | 두 도구를 하나의 채팅 환경으로 통합 |
| **Agent 품질 평가** | MLflow Experiment | 트레이스, 지연 시간, 품질 점수 검토 |

설정 노트북은 FreshMart의 합성 데이터(고객, 상품, 매장, 거래, 정책 문서)를 생성하므로, 데이터 준비가 아닌 구축과 탐색에 집중할 수 있습니다.

---

## 사전 요구사항

다음이 활성화된 **Databricks 워크스페이스**가 필요합니다:

- Serverless SQL compute
- Foundation Model API (Claude 또는 Llama)
- Unity Catalog
- Vector Search
- 스키마를 생성할 수 있는 카탈로그

로컬 도구는 필요 없습니다. 모든 작업은 브라우저에서 Databricks 워크스페이스를 통해 실행됩니다.

---

## 빠른 시작

### 1. 워크스페이스에 리포지토리 복제하기

Databricks 워크스페이스에서:

1. 왼쪽 사이드바에서 **Workspace** 클릭
2. 사용자 폴더로 이동
3. **...** > **Import** 클릭
4. **URL**을 선택하고 다음을 붙여넣기: `https://github.com/AnanyaDBJ/databricks-ai-workshops.git`
5. **Import** 클릭

### 2. 설정 노트북 열기

Import된 리포지토리에서 `simple/00_quickstart_setup.py`로 이동합니다.

### 3. 구성 및 실행

1. 노트북을 **serverless** compute 또는 기존 클러스터에 연결
2. 노트북 상단의 위젯에 **Catalog Name**을 입력 (스키마 기본값은 `retail_grocery`)
3. **Run All** 클릭

노트북 실행에 약 10~15분이 소요됩니다. 완료 시 생성된 모든 리소스의 요약이 출력됩니다.

---

## 설정이 생성하는 리소스

### 데이터 테이블

| 테이블 | 행 수 | 설명 |
|---|---|---|
| `customers` | 200 | 멤버십 등급과 식이 선호도가 포함된 고객 프로필 |
| `products` | ~500 | 10개 카테고리(농산물, 유제품, 베이커리 등)의 식료품 |
| `stores` | 10 | FreshMart 매장 위치 정보 |
| `transactions` | 2,000 | 고객 및 매장과 연결된 구매 기록 |
| `transaction_items` | ~8,000 | 각 거래의 상세 항목(수량, 가격 포함) |
| `payment_history` | 400 | 고객별 결제 수단 기록 |
| `policy_docs_chunked` | ~50 | 7개 매장 정책 문서를 검색 가능한 청크로 분할 |

### Databricks 리소스

| 리소스 | 이름 | 용도 |
|---|---|---|
| Vector Search Endpoint | `freshmart-vs-<schema>` | 유사도 검색을 구동하는 컴퓨트 |
| Vector Search Index | `<catalog>.<schema>.policy_docs_index` | 정책 문서 청크에 대한 검색 가능 인덱스 |
| Genie Space | `FreshMart Retail Data (<schema>)` | 6개 데이터 테이블에 대한 자연어 인터페이스 |
| MLflow Experiment | `/Users/<you>/freshmart-agent-workshop` | Agent 트레이스와 평가 메트릭을 추적 |

---

## 워크샵 모듈 1: Genie로 데이터 탐색하기

Genie는 자연어 질문을 SQL 쿼리로 변환하여 데이터 테이블에서 결과를 반환합니다.

### Genie Space 열기

1. 왼쪽 사이드바에서 **Genie** 클릭
2. **FreshMart Retail Data** 열기 (설정 노트북에서 생성된 Space)

### 다음 질문을 시도해 보세요

| 질문 | 동작 설명 |
|---|---|
| "고객이 몇 명인가요?" | customers 테이블의 행 수를 카운트 |
| "가격 기준 상위 10개 상품은?" | products 테이블을 조회하고 정렬 |
| "최근 6개월간 매장별 매출을 보여주세요" | transactions, items, stores를 조인 |
| "멤버십 등급별 평균 지출액은?" | 고객을 등급별로 그룹화하고 거래 합계 계산 |
| "가장 인기 있는 결제 방법은?" | payment_history 데이터를 집계 |
| "농산물 카테고리의 유기농 상품 목록을 보여주세요" | 이름과 카테고리로 상품 필터링 |

### 주목할 점

- Genie는 생성한 **SQL 쿼리**를 보여줍니다 — 클릭하면 질문이 어떻게 변환되었는지 정확히 확인 가능
- 결과는 **테이블** 형태로, 때로는 **차트**로 표시됩니다
- 후속 질문으로 결과를 더 세분화할 수 있습니다 ("이번엔 월별 추세로 보여주세요")
- Genie는 Unity Catalog의 테이블 스키마를 사용하여 컬럼명과 관계를 이해합니다

---

## 워크샵 모듈 2: Vector Search로 정책 문서 검색하기

Vector Search는 정확한 키워드가 아닌 의미를 기반으로 관련 문서를 찾습니다. 질문을 임베딩(수치 표현)으로 변환한 후 가장 유사한 문서 청크를 찾아줍니다.

### Vector Search 인덱스 탐색

1. 왼쪽 사이드바에서 **Catalog** 열기
2. 카탈로그 > 스키마 > **policy_docs_index**로 이동
3. 소스 테이블과 임베딩 모델을 포함한 인덱스 메타데이터를 확인할 수 있습니다

### 유사도 검색 실행

1. **Catalog Explorer**에서 `policy_docs_index` 클릭
2. **Query** 클릭 (또는 Vector Search 쿼리 UI 사용)
3. 다음과 같은 질문을 입력: `"What is the return policy for frozen food?"`
4. 반환된 청크를 확인 — 가장 관련성 높은 정책 문서에서 가져옵니다

### 시도해 볼 쿼리 예시

| 쿼리 | 예상 소스 문서 |
|---|---|
| "Can I return perishable items?" | return_refund_policy |
| "How do I earn loyalty points?" | membership_loyalty_program |
| "What are your delivery hours?" | delivery_pickup_procedures |
| "Do you accept EBT payments?" | store_operating_procedures |
| "How do you handle product recalls?" | product_safety_recalls |
| "What data do you collect about me?" | privacy_policy |

### 주목할 점

- 결과에는 **유사도 점수**가 포함됩니다 — 1.0에 가까울수록 더 좋은 매칭
- 질문에서 문서와 다른 단어를 사용해도 답을 찾을 수 있습니다 (시맨틱 검색)
- 각 결과는 매칭된 텍스트 **청크**와 소스 문서명을 함께 보여줍니다

---

## 워크샵 모듈 3: 첫 번째 AI Agent 구축하기

이제 Genie(데이터 쿼리)와 Vector Search(정책 조회)를 하나의 대화형 Agent로 결합합니다.

### 옵션 A: Databricks Playground (가장 빠른 방법)

1. 왼쪽 사이드바에서 **Playground** 이동 (Machine Learning 아래)
2. Foundation Model 선택 — 예: **Claude Sonnet 4** 또는 **Llama 3.3 70B**
3. **Add Tool**을 클릭하고 추가:
   - **Genie Space** (FreshMart Retail Data)
   - **Vector Search Index** (policy_docs_index)
4. Agent와 대화 시작

### 대화 예시

두 도구가 모두 작동하는지 확인해 보세요:

> **사용자:** 공휴일 영업시간이 어떻게 되나요?
>
> *Agent가 Vector Search를 사용하여 store_operating_procedures 정책 문서에서 답을 찾습니다.*

> **사용자:** 매출 상위 5개 상품은?
>
> *Agent가 Genie를 사용하여 transactions와 products 테이블을 쿼리합니다.*

> **사용자:** 어제 냉동 생선을 샀는데 상태가 안 좋았어요. 반품 가능한가요? 환불 절차가 어떻게 되나요?
>
> *Agent가 Vector Search를 사용하여 신선/냉동 식품의 반품 정책을 조회합니다.*

> **사용자:** 평균 거래 금액이 가장 높은 매장은?
>
> *Agent가 Genie를 사용하여 transactions와 stores를 조인하고 평균을 계산합니다.*

### 옵션 B: AI Agent Builder (전체 기능)

보다 체계적인 Agent 설정을 원한다면:

1. 왼쪽 사이드바에서 **Machine Learning** > **Agents** 이동
2. **Create Agent** 클릭
3. Foundation Model 선택
4. 도구 추가 (Genie Space, Vector Search Index)
5. 시스템 프롬프트를 커스터마이즈하여 Agent의 성격 정의 (예: "당신은 FreshMart 식료품점의 친절한 도우미입니다...")
6. Builder UI에서 테스트 및 반복 개선
7. 필요 시 Agent를 저장하고 등록

### 주목할 점

- Agent가 질문에 따라 어떤 도구를 사용할지 **자동으로 결정**합니다
- 데이터 관련 질문은 Genie로, 정책 관련 질문은 Vector Search로 전달
- 대화 트레이스에서 Agent가 수행한 **도구 호출**을 확인할 수 있습니다
- Agent는 두 도구의 정보를 결합하여 단일 응답으로 제공할 수 있습니다

---

## 워크샵 모듈 4: Agent 평가하기

MLflow를 통해 Agent의 성능을 파악할 수 있습니다.

### 트레이스 확인

1. 왼쪽 사이드바에서 **Experiments** 이동
2. 실험 열기: **freshmart-agent-workshop**
3. Playground에서 트레이싱을 활성화한 상태로 Agent를 테스트했다면 여기에서 트레이스를 확인 가능
4. 트레이스를 클릭하면 전체 실행 내역 확인: 입력, 도구 호출, LLM 추론, 출력

### 트레이스에서 확인할 내용

| 항목 | 확인할 수 있는 내용 |
|---|---|
| **Latency** | 각 단계의 소요 시간 (LLM 호출, 도구 호출, 전체) |
| **Tool calls** | Agent가 선택한 도구와 전달한 파라미터 |
| **LLM input/output** | 모델에 전송된 전체 프롬프트와 응답 |
| **Token usage** | 소비된 토큰 수 (비용에 영향) |

### 평가 실행 (선택사항)

Agent를 체계적으로 평가하려면, Advanced 단계에 완전성, 안전성, 유창성 등 9개 MLflow 스코어러를 포함한 평가 스위트가 포함되어 있습니다. 자세한 내용은 `advanced/` 디렉터리를 참조하세요.

---

## 다음 단계

이 워크샵에서는 Databricks 관리형 서비스를 사용한 기본 사항을 다뤘습니다. 더 깊이 들어가려면:

| 단계 | 학습 내용 | 디렉터리 |
|---|---|---|
| **Advanced** | LangGraph Agent에 MCP 도구, Lakebase 메모리를 추가하고 Databricks Apps로 배포 | `advanced/` |

Advanced 단계에서 추가되는 내용:
- **장기 메모리** — Lakebase(관리형 PostgreSQL)를 사용하여 세션 간 사용자 선호도를 기억
- **커스텀 도구 오케스트레이션** — MCP(Model Context Protocol)를 활용한 LangGraph 멀티스텝 Agent 워크플로우
- **프로덕션 배포** — OAuth 인증과 스트리밍 채팅 UI를 갖춘 Databricks App으로 배포
- **Agent 평가** — MLflow를 사용한 9개 자동화 스코어러 + Human-in-the-Loop 리뷰

---

## 문제 해결

| 문제 | 해결 방법 |
|---|---|
| "Please enter a catalog name" 오류 | 노트북 실행 전 상단의 **Catalog Name** 위젯에 값을 입력하세요 |
| 노트북에서 policy docs를 찾지 못함 | 전체 리포지토리를 Import했는지 확인 (`simple/` 폴더만이 아닌) |
| Vector Search endpoint가 프로비저닝 중 멈춤 | 최대 15분까지 대기. 그래도 ONLINE이 아니면 **Compute**에서 Vector Search UI 확인 |
| "No SQL warehouse found" | Genie Space 셀 실행 전에 Serverless SQL warehouse를 생성하거나 기존 것을 시작하세요 |
| Genie Space가 질문에 응답하지 않음 | Genie Space에 연결된 SQL warehouse가 실행 중인지 확인 |
| Vector Search 결과가 없음 | 인덱스 동기화가 아직 진행 중일 수 있습니다 — 몇 분 후 다시 시도 |
| 카탈로그 권한 거부 | 워크스페이스 관리자에게 `CREATE SCHEMA` 및 `USE CATALOG` 권한을 요청하세요 |
| Playground에 도구가 표시되지 않음 | Playground에서 Genie Space와 Vector Search Index를 도구로 추가했는지 확인 |
| MLflow experiment에 트레이스가 표시되지 않음 | Playground 세션에서 트레이싱이 활성화되어 있는지 확인 |
