# Databricks AI Agent 워크샵: 장기 메모리를 갖춘 소매 식료품 어시스턴트

실시간 데이터 쿼리, 문서 검색, 영구 사용자 메모리를 결합한 AI 기반 대화형 Agent를 Databricks에서 구축하고, 풀스택 Databricks App으로 배포합니다.

---

## 아키텍처 개요

![Databricks Advanced Workshop Architecture](docs/architecture.png)

워크샵은 이틀에 걸쳐 진행됩니다:

- **Day 1 — Agent 구축**: LangGraph Agent에 MCP 도구(Genie, Vector Search, UC Functions), Lakebase 메모리, MLflow experiment 트래킹을 구성하고 테스트합니다. 모두 Databricks Apps Compute에서 실행됩니다.
- **Day 2 — 거버넌스 & 평가**: MLflow Traces, LLM Judges, Custom Judges, Review App을 통한 Human-in-the-Loop 피드백으로 Agent를 평가합니다.

---

## 구축할 내용

다음 기능을 갖춘 **FreshMart 식료품 쇼핑 어시스턴트**:

| 기능 | 사용 기술 | 설명 |
|---|---|---|
| **구조화된 데이터 쿼리** | Genie Space (MCP) | 자연어를 SQL로 변환하여 고객, 상품, 거래, 매장 정보를 조회 |
| **정책 문서 조회** | Vector Search (MCP) | 매장 정책(반품, 멤버십, 배송, 리콜, 프라이버시)에 대한 RAG |
| **장기 사용자 메모리** | Lakebase + Embeddings | 세션 간 사용자 선호도, 식이 제한, 과거 상호작용을 기억 |
| **태스크 & 대화 이력** | Lakebase + Embeddings | Agent가 도운 내역을 추적하고 과거 대화를 요약 |
| **코드 실행** | system.ai Code Interpreter | 계산, 데이터 분석, 차트 생성을 위한 Python 실행 |
| **스트리밍 채팅 UI** | React + Vercel AI SDK | Databricks OAuth 인증을 갖춘 실시간 스트리밍 응답 |

---

## 프로젝트 구조

```
workshop-qsic/
├── agent_server/                    # Python Agent 백엔드
│   ├── agent.py                     # 핵심 Agent 로직 (LangGraph + MCP 도구)
│   ├── utils_memory.py              # 7개 메모리 도구 (get/save/delete + task/conversation)
│   ├── utils.py                     # 인증, 스레드 관리, 스트리밍 헬퍼
│   ├── start_server.py              # MLflow AgentServer 부트스트랩
│   └── evaluate_agent.py            # 9개 MLflow 스코어러로 Agent 평가
│
├── e2e-chatbot-app-next/            # 풀스택 채팅 UI
│   ├── client/                      # React + Vite 프론트엔드
│   ├── server/                      # Express.js 백엔드
│   ├── packages/                    # 공유 라이브러리 (auth, db, core, ai-sdk)
│   └── scripts/                     # DB 마이그레이션 스크립트
│
├── scripts/                         # 설정 및 유틸리티 스크립트
│   ├── quickstart.py                # 인터랙티브 설정 마법사
│   ├── start_app.py                 # 프론트엔드 + 백엔드 동시 시작
│   ├── discover_tools.py            # 사용 가능한 Databricks 도구 탐색
│   └── grant_lakebase_permissions.py
│
├── .claude/skills/                  # AI 지원 개발을 위한 Claude Code 스킬
├── databricks.yml                   # Databricks Asset Bundle 설정
├── app.yaml                         # Databricks App 매니페스트
├── pyproject.toml                   # Python 의존성 (uv)
├── .env.example                     # 환경 변수 템플릿
└── requirements.txt                 # uv를 통한 의존성 관리 안내
```

---

## 기술 스택

| 레이어 | 기술 |
|---|---|
| **LLM** | Claude Sonnet 4.5 (Databricks Foundation Model API 경유) |
| **Agent 프레임워크** | LangGraph (상태 관리형 멀티 도구 오케스트레이션) |
| **도구 프로토콜** | MCP (Model Context Protocol) — Genie, Vector Search, Code Interpreter |
| **메모리 저장소** | Lakebase (관리형 PostgreSQL) + 시맨틱 임베딩 |
| **트레이싱 & 평가** | MLflow 3 (오토로깅, 9개 사전 정의 스코어러, 대화 시뮬레이터) |
| **프론트엔드** | React + TypeScript + Vite + Vercel AI SDK |
| **백엔드 API** | FastAPI (MLflow AgentServer 경유, OpenAI Responses API 호환) |
| **인증** | Databricks OAuth (U2M) + On-Behalf-Of (OBO) 사용자 패스스루 |
| **배포** | Databricks Apps (Asset Bundles 경유) |
| **패키지 매니저** | uv (Python), npm workspaces (Node.js) |

---

## 사전 요구사항

- 다음에 접근 가능한 **Databricks 워크스페이스**:
  - Foundation Model API endpoints
  - Genie Spaces
  - Vector Search
  - Lakebase
  - Databricks Apps
- **로컬 도구**:
  - [uv](https://docs.astral.sh/uv/getting-started/installation/) (Python 패키지 매니저)
  - [nvm](https://github.com/nvm-sh/nvm) + Node.js 20 LTS
  - [Databricks CLI](https://docs.databricks.com/aws/en/dev-tools/cli/install)
- **선택사항**: AI 지원 개발을 위한 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)

---

## 시작하기

### 옵션 1: 빠른 시작 (권장)

```bash
# 리포지토리 복제
git clone https://github.com/AnanyaDBJ/databricks-ai-workshops.git
cd databricks-ai-workshops

# 인터랙티브 설정 마법사 실행
uv run quickstart
```

quickstart 스크립트가 수행하는 작업:
1. `uv`, `nvm`, Databricks CLI 설치 확인
2. Databricks OAuth 인증 구성
3. MLflow experiment 생성 및 연결
4. 메모리 저장소를 위한 Lakebase 구성
5. `.env` 파일 생성
6. Agent 서버 및 채팅 앱 시작

설정 후 언제든 다음 명령으로 앱을 시작할 수 있습니다:

```bash
uv run start-app
```

채팅 UI는 **http://localhost:3000**, API는 **http://localhost:8000**에서 접근 가능합니다.

### 옵션 2: Claude Code 사용

[Claude Code](https://docs.anthropic.com/en/docs/claude-code)가 설치되어 있다면, 리포지토리에 `.claude/skills/`에 AI 지원 개발용 내장 스킬이 포함되어 있습니다.

#### 사전 준비

Claude Code를 사용하기 전에 Databricks 워크스페이스에서 다음 리소스를 수동으로 생성하세요:

1. **Databricks CLI 프로필** — `databricks auth login` 실행하여 구성
2. **MLflow Experiment** — UI 또는 CLI로 생성
3. **Genie Space** — 생성 후 Space ID를 기록
4. **Vector Search Index** — 생성 후 전체 이름을 기록 (`catalog.schema.index_name`)
5. **Prompt Registry** — 시스템 프롬프트 등록 (`catalog.schema.prompt_name`)
6. **Lakebase Autoscaling Instance** — 프로젝트와 브랜치 생성

#### 로컬 개발

```bash
# 프로젝트 디렉터리에서 Claude Code 시작
cd databricks-ai-workshops/advanced
claude
```

다음 프롬프트를 사용하세요 (플레이스홀더를 실제 값으로 교체):

```
Set up and run the agent app locally. I have already created the following
resources manually:

- Databricks CLI profile: <PROFILE_NAME>
- MLflow Experiment ID: <EXPERIMENT_ID>
- Genie Space ID: <GENIE_SPACE_ID>
- Vector Search Index: <CATALOG>.<SCHEMA>.<INDEX_NAME>
- Prompt Registry: <CATALOG>.<SCHEMA>.<PROMPT_NAME>
- Lakebase Autoscaling Project: <PROJECT_NAME>
- Lakebase Autoscaling Branch: <BRANCH_NAME>

Steps:
1. Update .env with all the above values (resolve PGHOST from the autoscaling
   branch endpoint)
2. Run `uv run start-app` and verify both frontend (port 3000) and backend
   (port 8000) are healthy
3. Smoke test the agent with a curl POST to /invocations
```

채팅 UI는 **http://localhost:3000**, API는 **http://localhost:8000**에서 접근 가능합니다.

#### Databricks Apps로 배포

로컬에서 앱이 정상 작동하는 것을 확인한 후, 다음 프롬프트를 사용하여 배포하세요:

```
Deploy the agent app to Databricks Apps. I have the following resources:

- Databricks CLI profile: <PROFILE_NAME>
- MLflow Experiment ID: <EXPERIMENT_ID>
- Genie Space ID: <GENIE_SPACE_ID>
- Vector Search Index: <CATALOG>.<SCHEMA>.<INDEX_NAME>
- Prompt Registry: <CATALOG>.<SCHEMA>.<PROMPT_NAME>
- Lakebase Autoscaling Project: <PROJECT_NAME>
- Lakebase Autoscaling Branch: <BRANCH_NAME>

Steps:
1. Update databricks.yml with all the above resource IDs (replace all
   <placeholder> values)
2. Run `databricks bundle deploy -p <PROFILE_NAME>` to deploy the bundle
3. Run `databricks apps start retail-grocery-ltm-memory -p <PROFILE_NAME>`
   to start the app
4. Verify the app is running and share the app URL
```

### 옵션 3: 수동 설정

1. **의존성 설치**

   ```bash
   # Python
   uv sync

   # Node.js (채팅 UI용)
   nvm use 20
   cd e2e-chatbot-app-next && npm install && cd ..
   ```

2. **Databricks 인증**

   ```bash
   databricks auth login
   ```

   `.env`에 프로필 설정:
   ```
   DATABRICKS_CONFIG_PROFILE=DEFAULT
   ```

3. **MLflow experiment 생성**

   ```bash
   DATABRICKS_USERNAME=$(databricks current-user me | jq -r .userName)
   databricks experiments create-experiment /Users/$DATABRICKS_USERNAME/agents-on-apps
   ```

4. **환경 변수 구성**

   ```bash
   cp .env.example .env
   # .env를 편집하여 experiment ID, Lakebase 인스턴스, Genie space ID, Vector Search index 입력
   ```

5. **애플리케이션 시작**

   ```bash
   uv run start-app
   ```

---

## 워크샵 모듈

### 모듈 1: Agent 아키텍처 이해하기

Agent가 어떻게 구축되었는지 살펴봅니다:
- **`agent_server/agent.py`** — 시스템 프롬프트, MCP 도구 초기화, LangGraph 오케스트레이션이 포함된 핵심 Agent
- **`agent_server/utils_memory.py`** — 영구 사용자 선호도 및 대화 이력을 위한 7개 메모리 도구
- **`agent_server/utils.py`** — 인증 헬퍼, 스레드 관리, 스트리밍 유틸리티

### 모듈 2: MCP 도구 활용하기

Agent는 3개의 MCP (Model Context Protocol) 서버에 연결됩니다:

| MCP 서버 | 용도 | Endpoint |
|---|---|---|
| `system-ai` | Code Interpreter (Python 실행) | `/api/2.0/mcp/functions/system/ai` |
| `retail-grocery-genie` | 자연어를 SQL 쿼리로 변환 | `/api/2.0/mcp/genie/{GENIE_SPACE_ID}` |
| `retail-policy-docs` | 정책 문서에 대한 RAG | `/api/2.0/mcp/vector-search/{INDEX}` |

### 모듈 3: Lakebase를 활용한 장기 메모리

메모리 시스템은 시맨틱 임베딩과 함께 Lakebase (PostgreSQL)를 사용합니다:

| 도구 | 함수 | 사용 사례 |
|---|---|---|
| `get_user_memory` | 사용자 메모리에 대한 시맨틱 검색 | "내 식이 선호도가 뭐였지?" |
| `save_user_memory` | 사용자 정보 저장 | 사용자가 "나는 채식주의자야"라고 말할 때 |
| `delete_user_memory` | 특정 메모리 삭제 | "내 주소 지워줘" |
| `save_task_summary` | 완료된 태스크 기록 (자동) | 상품 질문에 답변한 후 |
| `search_task_history` | 과거 태스크 조회 | "지난번에 뭘 도와줬었지?" |
| `save_conversation_summary` | 대화 종료 상태 기록 (자동) | 사용자가 인사할 때 |
| `search_past_conversations` | 이전 상호작용 검색 | "우리가 어떤 얘기를 했었지?" |

### 모듈 4: Agent 평가하기

9개 MLflow 스코어러로 평가 스위트를 실행합니다:

```bash
uv run agent-evaluate
```

**스코어러**: Completeness, ConversationalSafety, ConversationCompleteness, Fluency, KnowledgeRetention, RelevanceToQuery, Safety, ToolCallCorrectness, UserFrustration

### 모듈 5: Databricks Apps로 배포하기

```bash
# 앱 생성
databricks apps create retail-grocery-ltm-memory

# 워크스페이스에 코드 동기화
DATABRICKS_USERNAME=$(databricks current-user me | jq -r .userName)
databricks sync . "/Users/$DATABRICKS_USERNAME/retail-grocery-ltm-memory"

# 배포
databricks apps deploy retail-grocery-ltm-memory \
  --source-code-path /Workspace/Users/$DATABRICKS_USERNAME/retail-grocery-ltm-memory
```

전체 안내(Lakebase 권한 포함)는 [Databricks Apps로 배포하기](#databricks-apps로-배포하기-1)를 참조하세요.

---

## API 참조

Agent는 MLflow의 ResponsesAgent를 통해 [OpenAI Responses API](https://platform.openai.com/docs/api-reference/responses) 인터페이스를 구현합니다.

### 스트리밍 요청

```bash
curl -X POST http://localhost:8000/invocations \
  -H "Content-Type: application/json" \
  -d '{"input": [{"role": "user", "content": "What organic produce do you have?"}], "stream": true}'
```

### 비스트리밍 요청

```bash
curl -X POST http://localhost:8000/invocations \
  -H "Content-Type: application/json" \
  -d '{"input": [{"role": "user", "content": "What are your return policies?"}]}'
```

### 사용자 컨텍스트 포함 요청 (메모리 활성화)

```bash
curl -X POST http://localhost:8000/invocations \
  -H "Content-Type: application/json" \
  -d '{
    "input": [{"role": "user", "content": "Remember that I prefer organic produce"}],
    "context": {"user_id": "workshop-user@example.com"}
  }'
```

---

## Agent 수정하기

### LLM 변경

`agent_server/agent.py`에서 `LLM_ENDPOINT_NAME`을 수정합니다:

```python
LLM_ENDPOINT_NAME = "databricks-claude-sonnet-4-5"  # 또는 다른 Foundation Model API endpoint
```

### 새로운 MCP 도구 추가

`agent_server/agent.py`의 `init_mcp_client()` 함수에 항목을 추가합니다:

```python
DatabricksMCPServer(
    name="my-new-tool",
    url=f"{host_name}/api/2.0/mcp/...",
    workspace_client=workspace_client,
)
```

### 시스템 프롬프트 커스터마이즈

`agent_server/agent.py`의 `SYSTEM_PROMPT` 변수를 편집하여 Agent의 성격, 기능, 가이드라인을 변경합니다.

### Python 의존성 추가

```bash
uv add <package_name>
```

---

## Databricks Apps로 배포하기

1. **앱 생성**:
   ```bash
   databricks apps create retail-grocery-ltm-memory
   ```

2. Databricks UI를 통해 **리소스 추가** (App > Edit > App Resources):
   - MLflow Experiment (CAN_MANAGE)
   - Genie Space (CAN_RUN)
   - Lakebase Instance (CAN_CONNECT_AND_CREATE)
   - Vector Search Index (SELECT)

3. 앱의 서비스 프린시팔에 **Lakebase 권한 부여**:
   ```bash
   uv run python scripts/grant_lakebase_permissions.py
   ```

4. **동기화 및 배포**:
   ```bash
   DATABRICKS_USERNAME=$(databricks current-user me | jq -r .userName)
   databricks sync . "/Users/$DATABRICKS_USERNAME/retail-grocery-ltm-memory"
   databricks apps deploy retail-grocery-ltm-memory \
     --source-code-path /Workspace/Users/$DATABRICKS_USERNAME/retail-grocery-ltm-memory
   ```

5. **배포된 Agent 쿼리** (OAuth 토큰 필요):
   ```bash
   databricks auth token  # 토큰 복사
   curl -X POST <app-url>.databricksapps.com/invocations \
     -H "Authorization: Bearer <oauth-token>" \
     -H "Content-Type: application/json" \
     -d '{"input": [{"role": "user", "content": "hi"}], "stream": true}'
   ```

---

## 문제 해결

| 문제 | 해결 방법 |
|---|---|
| `Lakebase configuration is required` | `.env`에 `LAKEBASE_AUTOSCALING_PROJECT` + `LAKEBASE_AUTOSCALING_BRANCH` (또는 프로비저닝 방식의 경우 `LAKEBASE_INSTANCE_NAME`) 설정 |
| 배포된 Agent 쿼리 시 `302 redirect` | PAT가 아닌 OAuth 토큰을 사용하세요. `databricks auth token` 실행 |
| `Permission denied on Lakebase` | `uv run python scripts/grant_lakebase_permissions.py` 실행 |
| `Streaming 200 OK but error in stream` | 정상 — 200은 스트림 설정 확인이며 오류 내용을 확인하세요 |
| `GENIE_SPACE_ID not set` | `.env`에 설정하거나 `uv run quickstart`를 통해 전달 |
| `nvm: command not found` | nvm 설치: `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh \| bash` |

---

## FAQ

**Q: 다른 LLM을 사용할 수 있나요?**
네. `agent_server/agent.py`에서 `LLM_ENDPOINT_NAME`을 원하는 Foundation Model API endpoint로 변경하세요 (예: `databricks-meta-llama-3-3-70b-instruct`).

**Q: 나만의 도구를 추가할 수 있나요?**
네. UC Functions, Genie Spaces, Vector Search Indexes, 또는 커스텀 MCP 서버를 추가할 수 있습니다. [Agent Framework Tools 문서](https://docs.databricks.com/aws/en/generative-ai/agent-framework/agent-tool)를 참조하세요.

**Q: On-Behalf-Of (OBO) 인증은 어떻게 작동하나요?**
`agent_server.utils`의 `get_user_workspace_client()`를 사용하여 앱 서비스 프린시팔 대신 요청 사용자로 인증합니다. [OBO 문서](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/auth)를 참조하세요.

**Q: 커스텀 트레이싱을 어떻게 추가하나요?**
MLflow 오토로깅이 LLM 호출을 자동으로 캡처합니다. `@mlflow.trace` 또는 MLflow tracing API로 커스텀 span을 추가하세요. [MLflow tracing 문서](https://docs.databricks.com/aws/en/mlflow3/genai/tracing/app-instrumentation/)를 참조하세요.

---

## 참고 자료

- [Databricks Agent Framework](https://docs.databricks.com/aws/en/generative-ai/agent-framework/)
- [MLflow ResponsesAgent](https://mlflow.org/docs/latest/genai/flavors/responses-agent-intro/)
- [Databricks Apps](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/)
- [Lakebase Documentation](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/lakebase)
- [MCP on Databricks](https://docs.databricks.com/aws/en/generative-ai/agent-framework/agent-tool)
- [LangGraph Documentation](https://docs.langchain.com/oss/python/langgraph/quickstart)
