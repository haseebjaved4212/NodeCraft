# Tools System, LangGraph Runtime & Database Schema

This guide covers the execution internals of **[NodeCraft](https://github.com/haseebjaved4212/NodeCraft)**: how visual workflows become executable LangGraph graphs, how tools are resolved and invoked, and how data is modeled in PostgreSQL with Prisma 7.

---

## 1. Workflow Schema Contract (`modules/workflows/lib/`)

Everything in NodeCraft revolves around the V2 **`BuilderDefinition`** schema defined with Zod in `modules/workflows/lib/schema.ts`:
- **Builder side:** `canvasToBuilderDefinition` (`modules/builder/lib/serialize.ts`) converts React Flow nodes and edges into a `BuilderDefinition`.
- **Legacy compatibility:** `modules/workflows/lib/migrate-v1.ts` migrates older V1 workflow definitions to the V2 `BuilderDefinition` shape automatically on load.
- **Runtime side:** `compileWorkflow` (`modules/runtime/lib/compile-workflow.ts`) consumes `BuilderDefinition` and each `AgentNodeConfig` directly—including execution limits like `limits.timeoutMs` and `maxToolCalls`.

---

## 2. LangGraph Compilation & Execution (`modules/runtime/lib/`)

1. **Entry Point (`run-agent.ts` — `runAgentStream`):**
   - Called by `POST /api/agents/[agentId]/runs` with the user's `message`, optional `conversationId`, and live `definition`.
   - Wraps graph execution with `AbortSignal.timeout(definition.limits.timeoutMs)` to prevent runaway runs.
2. **Graph Validation (`validate-graph.ts`):**
   - Checks that the node graph forms a valid `Start` → `Agent` → `End` topology before compilation.
3. **Graph Compilation (`compile-workflow.ts` — `compileWorkflow`):**
   - Builds a LangGraph `StateGraph` backed by `WorkflowState`, which tracks:
     - `userMessage` — incoming user prompt
     - `history` — prior conversation messages (when conversation memory is enabled)
     - `output` — accumulated assistant response
     - `stepCount` — execution step counter
   - Connects `START` → Agent node(s) → `END`, binding each agent node to `runAgentNode`.
4. **Agent Node Execution (`run-agent-node.ts` — `runAgentNode`):**
   - Resolves the node's attached tools via `getToolsForAgent` (`modules/tools/lib/registry.ts`).
   - Instantiates `ChatOpenAI` with the configured model (`gpt-4o-mini`, `gpt-4o`, `gpt-4.1-mini`, `gpt-4.1`, `o3-mini`, or custom OpenAI-compatible ID) and system instructions.
   - Runs an iterative LLM + tool-calling loop up to `maxToolCalls`, emitting structured SSE events:
     - `text_delta`
     - `tool_started`
     - `tool_completed`
     - `run_completed` / `run_failed`

---

## 3. Tool Registry & Integrations (`modules/tools/lib/`)

`modules/tools/lib/registry.ts` (`getToolsForAgent`) translates the tool IDs and settings saved on an `Agent` node into LangChain-compatible tools:

| Tool Module | External Service / Library | Purpose |
| :--- | :--- | :--- |
| `calculator.ts` | Built-in | Evaluates mathematical expressions. |
| `weather.ts` | Open-Meteo API | Fetches weather data (no API key required). |
| `web-search.ts` | `@tavily/core` (`TAVILY_API_KEY`) | Performs live web searches for research agents. |
| `read-webpage.ts` | `@tavily/core` / `cheerio` | Extracts and reads webpage content from URLs. |
| `custom-http.ts` | User-configured HTTP endpoints | Executes `GET`, `POST`, `PUT`, or `DELETE` requests with `{{param}}` template interpolation (configured via `custom-tool-settings.tsx`). |
| `github/index.ts`, `client.ts`, `token.ts` | GitHub REST API + Better Auth OAuth | Reads repository files, searches code, inspects pull requests, and fetches PR diffs using the signed-in user's GitHub OAuth token. |

---

## 4. Database Schema (`prisma/schema.prisma`)

NodeCraft uses **PostgreSQL** with **Prisma 7** (`@prisma/adapter-pg` + `pg`), generating the client to `lib/generated/prisma`.

```text
User (user)
 ├── 1:N ──► Session (session)           # Active Better Auth sessions
 ├── 1:N ──► Account (account)           # OAuth provider records (e.g., GitHub access tokens)
 └── 1:N ──► Agent (agent)               # draftDefinition (JSON), canvas (JSON),
               │                         # starterPrompts, welcomeMessage, templateId
               └── 1:N ──► Conversation (conversation)
                             └── 1:N ──► Message (message)
                                           # role, content, toolEvents (JSON)

Verification (verification)              # Better Auth verification tokens
```

### Why These Models Matter
- **`Agent`** separates `draftDefinition` (runtime workflow JSON) from `canvas` (React Flow layout JSON), so visual repositioning does not break execution logic.
- **`Message`** stores `toolEvents` alongside `role` and `content`, allowing the playground to replay both assistant messages and tool-call activity badges across sessions.
- **`Account`** persists the user's GitHub OAuth token from Better Auth, enabling the GitHub tools to inspect repositories and PRs without asking the user to paste a personal access token manually.
