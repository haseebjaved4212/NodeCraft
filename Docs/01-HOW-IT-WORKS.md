# How NodeCraft Actually Works

This guide explains the end-to-end architecture and runtime lifecycle of **[NodeCraft](https://github.com/haseebjaved4212/NodeCraft)**—from signing in with GitHub and designing a node graph on the canvas to compiling that graph into a live LangGraph workflow and streaming responses back to the playground.

## 1. Tech Stack Overview

| Layer | Technologies |
| :--- | :--- |
| **Framework & Language** | Next.js 16 (`16.3.7`, App Router), React 19 (`19.2.8`), TypeScript 5 |
| **AI & Workflow Orchestration** | `@langchain/langgraph`, `@langchain/openai`, `@langchain/core` |
| **Visual Canvas & Client State** | `@xyflow/react` (React Flow), `zustand`, `@tanstack/react-query`, `zod` |
| **Database & ORM** | PostgreSQL, Prisma 7 (`@prisma/client`, `@prisma/adapter-pg`, `pg`) |
| **Authentication** | `better-auth` (GitHub OAuth) |
| **External Tool Integrations** | `@tavily/core` (web search & webpage extraction), Open-Meteo (weather), GitHub REST API, `cheerio` |
| **UI & Styling** | Tailwind CSS v4 (`@tailwindcss/postcss`, `tw-animate-css`), `@base-ui/react`, `shadcn` (`@shadcn/react`), `@hugeicons/react`, `next-themes`, `class-variance-authority` |

## 2. End-to-End Application Flow

```text
[User Browser]
   │
   ├── 1. Auth ──────────────► /login ──► /api/auth/[...all] (Better Auth + GitHub OAuth)
   │                                         │
   │                                         ▼
   │                                   PostgreSQL (User, Session, Account)
   │
   ├── 2. Create / Load ─────► /agents & /agents/new (Templates or Blank)
   │                                         │
   │                                         ▼
   │                                   Server Actions (modules/agents/actions/)
   │                                         │
   │                                         ▼
   │                                   PostgreSQL (Agent: draftDefinition + canvas)
   │
   ├── 3. Visual Builder ────► /agents/[agentId]/builder
   │                             ├── React Flow Canvas (Start / Agent / End nodes)
   │                             ├── Zustand Store (modules/builder/store/canvas-store.ts)
   │                             └── NodeSettingsPanel (Model, Instructions, Memory, Tools)
   │
   └── 4. Live Playground ───► ChatPanel ──► streamAgentRun()
                                               │
                                               ▼ POST /api/agents/[agentId]/runs
                                       runAgentStream()
                                               │
                                               ├── validateGraph()
                                               ├── compileWorkflow() ──► LangGraph StateGraph
                                               ├── runAgentNode() ──► ChatOpenAI + Tool Loop
                                               │                        (Calculator, Weather, Tavily,
                                               │                         GitHub API, Custom HTTP)
                                               ├── Stream SSE Events ──► text_delta / tool_* / run_*
                                               └── Save History ───────► PostgreSQL (Conversation, Message)
```

## 3. Step-by-Step Walkthrough of Core Features

### Step 1: Authentication & Route Protection
1. Users land on the app and sign in via GitHub OAuth at `/login` (`app/(auth)/login/` using `modules/auth/components/sign-in-form.tsx`).
2. Auth requests are handled by Better Auth's catch-all route at `app/api/auth/[...all]/`, configured in `lib/auth.ts` with the Prisma adapter (`lib/db.ts`).
3. `proxy.ts` alongside route-group layouts (`app/(auth)/layout.tsx` and `app/(dashboard)/layout.tsx`) separates public authentication pages from protected dashboard pages (`/agents`, `/agents/new`, `/agents/[agentId]/builder`).
4. Storing the GitHub OAuth account in PostgreSQL (`Account` model) also allows the runtime's GitHub tools (`modules/tools/lib/github/token.ts`) to authenticate against the GitHub REST API on the user's behalf.

### Step 2: Agent Creation & Starter Templates
1. On `/agents`, `modules/agents/components/agents-page-content.tsx` fetches the user's saved agents via TanStack Query hooks (`modules/agents/hooks/use-agents.ts`) backed by server actions (`modules/agents/actions/`).
2. On `/agents/new`, users can start from a blank agent or choose one of **6 pre-configured starter templates** defined in `modules/agents/lib/templates.ts`:
   - **Weather**
   - **Web Research**
   - **Travel**
   - **Writing**
   - **Coding Helper**
   - **PR Review**
3. Each agent is saved in PostgreSQL (`Agent` model in `prisma/schema.prisma`) with two key JSON structures:
   - `draftDefinition`: The V2 executable workflow definition (`BuilderDefinition` validated by Zod in `modules/workflows/lib/schema.ts`).
   - `canvas`: The visual layout data (`SavedCanvas` containing node positions and edges for React Flow).

### Step 3: Designing Workflows on the Visual Canvas
1. Opening `/agents/[agentId]/builder` loads `modules/agents/components/builder-page-content.tsx`, which renders the visual `AgentBuilder` alongside the live playground `ChatPanel`.
2. `loadCanvasFromDraft` (`modules/builder/lib/serialize.ts`) hydrates the Zustand store (`modules/builder/store/canvas-store.ts`) from the saved agent record (running `migrate-v1.ts` if a legacy V1 definition is encountered).
3. The canvas (`modules/builder/components/agent-canvas.tsx`, built on `@xyflow/react`) renders three custom node types from `modules/builder/components/nodes/`:
   - `Start` (`start-node.tsx`)
   - `Agent` (`agent-node.tsx`)
   - `End` (`end-node.tsx`)
4. Clicking a node opens `NodeSettingsPanel` (`modules/builder/components/node-settings-panel.tsx`), where you configure:
   - **Model selection:** `gpt-4o-mini`, `gpt-4o`, `gpt-4.1-mini`, `gpt-4.1`, `o3-mini`, or custom OpenAI-compatible model IDs (`modules/builder/lib/models.ts`).
   - **System instructions & conversation memory** settings.
   - **Attached tools:** Selected via `tool-picker.tsx`, with dedicated settings panes for GitHub repositories (`github-settings.tsx`) and custom HTTP endpoints (`custom-tool-settings.tsx`).
5. The Zustand store tracks unsaved changes (`dirty` state) and warns before closing or refreshing the browser tab. When saving or running a test, `canvasToBuilderDefinition` (`modules/builder/lib/serialize.ts`) converts the live React Flow state back into a `BuilderDefinition`.

### Step 4: Live Testing, LangGraph Compilation & SSE Streaming
1. When you send a message in `ChatPanel` (`modules/playground/components/chat-panel.tsx`), `streamAgentRun` (`modules/playground/lib/stream-client.ts`) sends a `POST` request to `/api/agents/${agentId}/runs` containing:
   - `message`
   - `conversationId` (optional, for continuing a thread)
   - `definition` (the current serialized canvas state—meaning you can test unsaved edits immediately without saving first)
2. The API route (`app/api/agents/[agentId]/runs/`) invokes `runAgentStream` (`modules/runtime/lib/run-agent.ts`).
3. `runAgentStream` calls `compileWorkflow` (`modules/runtime/lib/compile-workflow.ts`), which:
   - Validates graph topology (`Start` → `Agent` → `End`) using `validateGraph` (`modules/runtime/lib/validate-graph.ts`).
   - Constructs a LangGraph `StateGraph` with `WorkflowState` (`userMessage`, `history`, `output`, `stepCount`).
   - Wires `START` → Agent node(s) → `END` and enforces execution limits via `AbortSignal.timeout(definition.limits.timeoutMs)`.
4. Each agent node executes through `runAgentNode` (`modules/runtime/lib/run-agent-node.ts`):
   - Resolves enabled tools via `getToolsForAgent` (`modules/tools/lib/registry.ts`).
   - Calls `ChatOpenAI` with the node's model, instructions, and bound tools.
   - Loops over tool calls up to `maxToolCalls`, streaming incremental events back over Server-Sent Events (SSE):
     - `text_delta` — streamed assistant text chunks
     - `tool_started` — tool invocation start indicator
     - `tool_completed` — tool execution result/completion indicator
     - `run_completed` / `run_failed` — terminal run status
5. `stream-client.ts` parses the SSE stream so `ChatPanel` renders live streaming text and tool-execution status badges in real time.
6. The conversation and its messages (including `toolEvents` JSON) are persisted in PostgreSQL under the `Conversation` and `Message` models.
