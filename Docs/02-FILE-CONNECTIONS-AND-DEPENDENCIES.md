# File Connection Map: Which File Connects to Which & Why

This guide maps every major directory and file in **[NodeCraft](https://github.com/haseebjaved4212/NodeCraft)**, showing how files connect to one another (imports, API calls, store bindings, and database access) and *why* each connection exists.

---

## 1. End-to-End Dependency Chains (Quick View)

### Chain A: Opening & Editing an Agent on the Canvas
```text
app/(dashboard)/agents/[agentId]/builder/
  └─► modules/agents/components/builder-page-content.tsx
        ├─► modules/agents/hooks/use-agents.ts ──► modules/agents/actions/ ──► lib/db.ts ──► prisma/schema.prisma
        ├─► modules/builder/components/agent-builder.tsx
        │     ├─► modules/builder/components/agent-canvas.tsx
        │     │     └─► modules/builder/components/nodes/{start,agent,end}-node.tsx
        │     ├─► modules/builder/components/node-settings-panel.tsx
        │     │     ├─► modules/builder/components/tool-picker.tsx ──► modules/builder/lib/tools-catalog.ts
        │     │     ├─► modules/builder/components/github-settings.tsx
        │     │     ├─► modules/builder/components/custom-tool-settings.tsx ──► modules/builder/lib/custom-tool.ts
        │     │     └─► modules/builder/lib/models.ts
        │     └─► modules/builder/store/canvas-store.ts
        │           ├─► modules/builder/lib/serialize.ts ──► modules/workflows/lib/schema.ts (+ migrate-v1.ts)
        │           └─► modules/builder/lib/custom-tool.ts
        └─► modules/playground/components/chat-panel.tsx
```

### Chain B: Running an Agent in the Playground (SSE Stream)
```text
modules/playground/components/chat-panel.tsx
  └─► modules/playground/lib/stream-client.ts  (POST /api/agents/[agentId]/runs)
        └─► app/api/agents/[agentId]/runs/
              └─► modules/runtime/lib/run-agent.ts
                    ├─► modules/runtime/lib/compile-workflow.ts
                    │     ├─► modules/runtime/lib/validate-graph.ts
                    │     └─► modules/runtime/lib/run-agent-node.ts
                    │           └─► modules/tools/lib/registry.ts
                    │                 ├─► calculator.ts
                    │                 ├─► weather.ts (Open-Meteo)
                    │                 ├─► web-search.ts (Tavily)
                    │                 ├─► read-webpage.ts (Tavily)
                    │                 ├─► custom-http.ts
                    │                 └─► github/{index,client,token}.ts ──► lib/db.ts (OAuth token)
                    └─► lib/db.ts (persists Conversation & Message + toolEvents)
```

---

## 2. Layer-by-Layer File Connection Reference

### A. App Router Pages & API Routes (`app/`)

| File / Directory | Connects To | Why They Are Connected |
| :--- | :--- | :--- |
| `app/layout.tsx` | `app/globals.css`, `components/providers/provider.tsx` | Wraps the entire app in global styles, React Query (`QueryProvider`), and light/dark theming (`ThemeProvider`). |
| `app/page.tsx` | Auth / Dashboard routes | Entry point routing users into the app. |
| `app/(auth)/layout.tsx` & `app/(auth)/login/` | `modules/auth/components/sign-in-form.tsx` | Isolates unauthenticated login UI from the protected dashboard shell. |
| `app/(dashboard)/layout.tsx` | `modules/auth/components/user-button.tsx`, `components/logo.tsx` | Renders the authenticated shell (header/user menu/sign-out) shared by all agent pages. |
| `app/(dashboard)/agents/page.tsx` | `modules/agents/components/agents-page-content.tsx` | Thin App Router page delegating the agent dashboard grid to the `agents` domain module. |
| `app/(dashboard)/agents/new/` | `modules/agents/components/new-agent-page-content.tsx` | Thin page delegating blank agent & starter template creation to `modules/agents/`. |
| `app/(dashboard)/agents/[agentId]/builder/` | `modules/agents/components/builder-page-content.tsx` | Loads the visual builder and live playground for a specific `agentId`. |
| `app/api/auth/[...all]/` | `lib/auth.ts` | Exposes Better Auth's OAuth and session endpoints (including GitHub OAuth callbacks). |
| `app/api/agents/[agentId]/runs/` | `modules/runtime/lib/run-agent.ts`, `modules/playground/lib/stream-client.ts` | Server-side streaming `POST` endpoint that compiles/runs the submitted `BuilderDefinition` and streams SSE events back to the playground client. |

### B. Core Infrastructure (`lib/`, `hooks/`, `proxy.ts`, `prisma/`)

| File | Connects To | Why They Are Connected |
| :--- | :--- | :--- |
| `prisma/schema.prisma` | `lib/generated/prisma`, `prisma.config.ts`, `lib/db.ts` | Single source of truth for PostgreSQL tables (`User`, `Session`, `Account`, `Verification`, `Agent`, `Conversation`, `Message`) and generated Prisma client types. |
| `lib/db.ts` | `prisma/schema.prisma`, `lib/auth.ts`, `modules/agents/actions/`, `app/api/agents/[agentId]/runs/` | Provides the singleton Prisma 7 client (`@prisma/adapter-pg` + `pg`) so auth, server actions, and API routes reuse one database connection layer. |
| `lib/auth.ts` | `lib/db.ts`, `app/api/auth/[...all]/`, `modules/auth/actions/index.ts` | Configures Better Auth with GitHub OAuth credentials and the Prisma adapter for session/account storage. |
| `proxy.ts` | Next.js request lifecycle & auth routes | Handles request proxying/middleware for session and route protection between public and authenticated pages. |
| `lib/icon-map.ts` | `components/app-icon.tsx` | Maps string icon keys (used by templates, tools, and UI items) to actual `@hugeicons` components. |
| `lib/utils.ts` | `components/ui/*`, `modules/*/components/*` | Shared utility helpers (such as `cn` for merging Tailwind classes) used across UI components. |
| `hooks/use-mobile.ts` | Layout and responsive UI components | Detects mobile viewports so panels and navigation adapt cleanly. |

### C. Shared UI & Providers (`components/`)

| File / Directory | Connects To | Why They Are Connected |
| :--- | :--- | :--- |
| `components/providers/provider.tsx` | `query-provider.tsx`, `theme-provider.tsx`, `app/layout.tsx` | Composes client-side context providers in one wrapper to keep `app/layout.tsx` clean. |
| `components/providers/query-provider.tsx` | `@tanstack/react-query`, `modules/agents/hooks/use-agents.ts` | Supplies the React Query client powering agent caching, mutations, and cache invalidation. |
| `components/providers/theme-provider.tsx` | `next-themes` | Manages light/dark theme switching across the app. |
| `components/app-icon.tsx` & `components/logo.tsx` | `lib/icon-map.ts`, dashboard & builder components | Consistent branding and dynamic icon rendering without duplicating icon imports. |
| `components/ui/` | `modules/*/components/*`, `lib/utils.ts` | Reusable shadcn/ui primitives (`accordion`, `alert-dialog`, `alert`, `aspect-ratio`, `attachment`, `avatar`, etc.) ensuring uniform design. |

### D. Domain Modules (`modules/`)

#### 1. `modules/auth/`
- `actions/index.ts` ↔ `lib/auth.ts`: Exposes server-side auth helpers to pages and components.
- `components/sign-in-form.tsx` ↔ `app/(auth)/login/`: Triggers GitHub OAuth sign-in via Better Auth.
- `components/user-button.tsx` ↔ `app/(dashboard)/layout.tsx`: Displays the signed-in user menu and sign-out action.

#### 2. `modules/agents/`
- `actions/` ↔ `lib/db.ts`, `modules/agents/lib/definition.ts`, `modules/agents/lib/templates.ts`: Performs CRUD operations on `Agent` and `Conversation` records in PostgreSQL.
- `hooks/use-agents.ts` ↔ `modules/agents/actions/`, `modules/agents/lib/query-keys.ts`: Wraps server actions in TanStack Query hooks with centralized cache keys so creating, updating, or deleting an agent automatically refreshes the UI.
- `lib/definition.ts` & `lib/templates.ts` ↔ `modules/workflows/lib/schema.ts`: Defines default agent structures and the 6 starter templates (Weather, Web Research, Travel, Writing, Coding Helper, PR Review) conforming to `BuilderDefinition`.
- `components/agents-page-content.tsx` & `agent-card.tsx`: Renders the user's saved agents list on `/agents`.
- `components/new-agent-page-content.tsx` & `template-card.tsx`: Renders the template gallery and blank agent creation flow on `/agents/new`.
- `components/builder-page-content.tsx`: Connects `modules/builder/` (`AgentBuilder`) and `modules/playground/` (`ChatPanel`) into one unified workspace on `/agents/[agentId]/builder`.

#### 3. `modules/builder/`
- `store/canvas-store.ts` ↔ `serialize.ts`, `custom-tool.ts`, `agent-canvas.tsx`, `node-settings-panel.tsx`: Central Zustand store holding `nodes`, `edges`, `selectedNodeId`, `selectedToolIndex`, `settingsOpen`, and dirty/unsaved state so the canvas, toolbar, and settings panel stay synchronized without prop drilling.
- `lib/serialize.ts` ↔ `canvas-store.ts`, `modules/workflows/lib/schema.ts`, `modules/workflows/lib/migrate-v1.ts`: Translates bidirectionally between React Flow's visual `SavedCanvas` and the runtime's `BuilderDefinition` (`canvasToBuilderDefinition` and `loadCanvasFromDraft`).
- `lib/models.ts` ↔ `node-settings-panel.tsx`: Supplies the curated OpenAI model choices (`gpt-4o-mini`, `gpt-4o`, `gpt-4.1-mini`, `gpt-4.1`, `o3-mini`, plus custom IDs).
- `lib/tools-catalog.ts` ↔ `tool-picker.tsx`: Provides display metadata for available tools so the UI knows what can be attached to an Agent node.
- `lib/custom-tool.ts` ↔ `canvas-store.ts`, `custom-tool-settings.tsx`: Supplies default configuration and helpers for user-defined HTTP tools.
- `components/agent-builder.tsx` & `agent-canvas.tsx` ↔ `components/nodes/{start,agent,end}-node.tsx`: Renders the interactive `@xyflow/react` graph and custom node cards.
- `components/node-settings-panel.tsx` ↔ `tool-picker.tsx`, `github-settings.tsx`, `custom-tool-settings.tsx`: Edits the currently selected node in `canvas-store.ts`.

#### 4. `modules/workflows/`
- `lib/schema.ts` ↔ `modules/builder/`, `modules/agents/`, `modules/runtime/`: Defines the shared Zod schemas and TypeScript types (`BuilderDefinition`, `AgentNodeConfig`) that act as the contract between the visual editor, database persistence, and LangGraph runtime.
- `lib/migrate-v1.ts` ↔ `modules/builder/lib/serialize.ts`: Upgrades legacy V1 workflow JSON into V2 `BuilderDefinition` format so older saved agents remain compatible.

#### 5. `modules/playground/`
- `components/chat-panel.tsx` ↔ `stream-client.ts`, `modules/builder/store/canvas-store.ts`: Reads the current serialized workflow definition, sends user prompts, and displays starter prompts, streamed responses, and live tool status badges.
- `lib/stream-client.ts` ↔ `app/api/agents/[agentId]/runs/`: Sends the `POST` request and parses SSE `StreamEvent` frames (`text_delta`, `tool_started`, `tool_completed`, `run_completed`, `run_failed`).

#### 6. `modules/runtime/`
- `lib/run-agent.ts` ↔ `app/api/agents/[agentId]/runs/`, `compile-workflow.ts`: Runtime entry point (`runAgentStream`) that compiles the graph, enforces `AbortSignal.timeout(definition.limits.timeoutMs)`, and streams events.
- `lib/compile-workflow.ts` ↔ `validate-graph.ts`, `run-agent-node.ts`: Validates the workflow and builds the LangGraph `StateGraph` (`WorkflowState`).
- `lib/validate-graph.ts` ↔ `compile-workflow.ts`: Ensures the graph has a valid `Start` → `Agent` → `End` topology before LangGraph attempts to compile it.
- `lib/run-agent-node.ts` ↔ `modules/tools/lib/registry.ts`, `@langchain/openai`: Executes an individual `AgentNodeConfig` with `ChatOpenAI`, resolves tools, and runs the tool-calling loop up to `maxToolCalls`.

#### 7. `modules/tools/`
- `lib/registry.ts` ↔ `modules/runtime/lib/run-agent-node.ts` and all individual tool files: Maps enabled tool IDs and node configurations into executable LangChain tools (`getToolsForAgent`).
- `lib/calculator.ts`, `lib/weather.ts`, `lib/web-search.ts`, `lib/read-webpage.ts`, `lib/custom-http.ts`: Standalone tool implementations registered by `registry.ts`.
- `lib/github/index.ts` ↔ `lib/github/client.ts`, `lib/github/token.ts`: Wires GitHub tools (read files, search code, inspect PRs, fetch PR diffs) using the user's Better Auth GitHub OAuth token.
