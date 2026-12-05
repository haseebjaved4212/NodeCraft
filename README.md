![NodeCraft — Visual AI Agent Builder](./Docs/banner.jpg)

# NodeCraft - Visual AI Agent Builder

A full-stack visual AI agent builder built with **Next.js 16**, **LangGraph**, **OpenAI**, **React Flow**, **Prisma 7**, and **Better Auth**. Design node-based agent workflows, equip agents with built-in, GitHub, or custom HTTP tools, toggle conversation memory, and test everything live in a streaming chat playground.

---

## Table of Contents

- [NodeCraft - Visual AI Agent Builder](#nodecraft---visual-ai-agent-builder)
  - [Table of Contents](#table-of-contents)
  - [Documentation (`Docs/`)](#documentation-docs)
  - [Features](#features)
  - [Tech Stack](#tech-stack)
  - [Project Structure](#project-structure)
  - [How Execution Works](#how-execution-works)
  - [Built-in Tools \& Templates](#built-in-tools--templates)
    - [Tools Catalog](#tools-catalog)
    - [Starter Templates](#starter-templates)
  - [Prerequisites](#prerequisites)
  - [Getting Started](#getting-started)
  - [Environment Variables](#environment-variables)
  - [Available Scripts](#available-scripts)
  - [Database Schema](#database-schema)
  - [Routes \& API Endpoints](#routes--api-endpoints)

---

## Documentation (`Docs/`)

Detailed, topic-based documentation lives inside the [`Docs/`](./Docs/README.md) folder:

| Document | Topic | Description |
| :--- | :--- | :--- |
| [Docs/README.md](./Docs/README.md) | **Documentation Hub** | Overview and index of the NodeCraft topic-based documentation pack. |
| [01-HOW-IT-WORKS.md](./Docs/01-HOW-IT-WORKS.md) | **How NodeCraft Actually Works** | End-to-end architecture, auth flow, visual canvas editing, LangGraph compilation, and live SSE streaming execution. |
| [02-FILE-CONNECTIONS-AND-DEPENDENCIES.md](./Docs/02-FILE-CONNECTIONS-AND-DEPENDENCIES.md) | **File Connection Map** | File-by-file dependency chains across `app/`, `modules/`, `components/`, `lib/`, and `prisma/` and why each connection exists. |
| [03-TOOLS-AND-RUNTIME-ENGINE.md](./Docs/03-TOOLS-AND-RUNTIME-ENGINE.md) | **Tools, LangGraph Runtime & Database** | Built-in, GitHub, and custom HTTP tools, `WorkflowState` graph execution, V1-to-V2 schema migration, and Prisma models. |
| [04-SETUP-AND-DEVELOPMENT.md](./Docs/04-SETUP-AND-DEVELOPMENT.md) | **Setup, Env Vars & Scripts** | Local prerequisites, installation steps, `.env.example` variables, `package.json` scripts, and root config files. |

---

## Features

- **Visual Workflow Canvas**: Interactive `@xyflow/react` editor with `Start`, `Agent`, and `End` nodes, click-to-edit node settings, unsaved-change indicators, and browser tab close/refresh warnings.
- **Starter Templates & Blank Agents**: Start from scratch or pick from 6 pre-configured templates (Weather, Web Research, Travel, Writing, Coding Helper, and PR Review).
- **LangGraph Runtime**: Compiles the saved or in-progress V2 workflow definition into a LangGraph `StateGraph` with graph validation (`validateGraph`), step limits, tool-call limits, and timeout enforcement.
- **Real-Time Streaming Playground**: Test agents directly inside the builder using Server-Sent Events (SSE) for token-by-token text streaming (`text_delta`) and live tool status badges (`tool_started` / `tool_completed`). Tests always run against your latest canvas state, including unsaved edits.
- **Configurable Conversation Memory**: Toggle memory per agent—when enabled, prior conversation messages are passed to the model; when disabled, every message starts fresh.
- **Extensible Tooling**:
  - **Built-in tools**: Calculator, Weather (Open-Meteo), Web Search (Tavily), and Webpage Reader (Tavily).
  - **GitHub tools**: Read files, search code, inspect PRs, and fetch PR diffs using your signed-in GitHub OAuth token.
  - **Custom HTTP tools**: Configure `GET`, `POST`, `PUT`, or `DELETE` endpoints with custom headers, body templates (`{{param}}` interpolation), typed parameters (`string`, `number`, `boolean`), and per-tool timeouts.
- **Model Selection**: Choose from OpenAI tool-calling models (`gpt-4o-mini`, `gpt-4o`, `gpt-4.1-mini`, `gpt-4.1`, `o3-mini`) or enter any compatible OpenAI model ID.
- **Authentication & Persistence**: GitHub OAuth authentication via Better Auth, PostgreSQL persistence via Prisma 7, and light/dark theme support.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | [Next.js 16](https://nextjs.org) (App Router), [React 19](https://react.dev), TypeScript 5 |
| AI & Orchestration | `@langchain/langgraph`, `@langchain/openai`, `@langchain/core` |
| Visual Builder & State | `@xyflow/react`, `zustand`, `@tanstack/react-query`, `zod` |
| Database & ORM | PostgreSQL, Prisma 7 (`@prisma/adapter-pg`, `pg`) |
| Authentication | `better-auth` (GitHub OAuth) |
| External Tool APIs | `@tavily/core` (search & extract), Open-Meteo (weather), GitHub REST API |
| UI & Styling | Tailwind CSS v4, `@base-ui/react`, `shadcn`, `@hugeicons/react`, `next-themes` |

---

## Project Structure

```text
agent-builder-yt/
├── Docs/                                   # Topic-based documentation guides & banner
├── app/
│   ├── (auth)/
│   │   ├── layout.tsx                      # Auth layout
│   │   └── login/page.tsx                  # GitHub OAuth sign-in page
│   ├── (dashboard)/
│   │   ├── layout.tsx                      # Authenticated dashboard shell & sidebar
│   │   └── agents/
│   │       ├── page.tsx                    # Agents list dashboard
│   │       ├── new/page.tsx                # Create blank agent or choose template
│   │       └── [agentId]/builder/page.tsx  # Visual builder & test chat page
│   ├── api/
│   │   ├── agents/[agentId]/runs/route.ts  # SSE streaming agent execution endpoint
│   │   └── auth/[...all]/route.ts          # Better Auth route handler
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx                            # Redirects to /agents
├── components/                             # Shared UI & theme/query providers
├── hooks/                                  # Shared React hooks (e.g. use-mobile)
├── lib/
│   ├── auth.ts                             # Better Auth configuration (GitHub OAuth)
│   ├── db.ts                               # Prisma client instance
│   ├── icon-map.ts
│   └── utils.ts
├── modules/
│   ├── agents/                             # Agent CRUD actions, React Query hooks, templates
│   ├── auth/                               # Auth server actions & sign-in/user UI
│   ├── builder/                            # React Flow canvas, nodes, Zustand store, settings
│   ├── playground/                         # Streaming chat UI & SSE client
│   ├── runtime/                            # Graph validation, LangGraph compiler & runner
│   ├── tools/                              # Built-in, GitHub, and custom HTTP tool executors
│   └── workflows/                          # V2 workflow Zod schemas & V1→V2 migration
├── prisma/
│   ├── schema.prisma                       # Database models
│   └── migrations/                         # Prisma SQL migrations
├── prisma.config.ts                        # Prisma 7 configuration
├── proxy.ts                                # Cookie-based route redirect for / and /agents/*
└── .env.example                            # Environment variable template
```

---

## How Execution Works

When you send a message in the **Test Chat** drawer:

1. `ChatPanel` sends `POST /api/agents/[agentId]/runs` with the user message, optional `conversationId`, and the current canvas `definition` (falling back to the saved `draftDefinition` if omitted).
2. The route authenticates the session, loads or creates a `Conversation`, saves the user `Message`, and invokes `runAgentStream()`.
3. `compileWorkflow()` validates the graph via `validateGraph()` (ensuring exactly one `start` node, one `end` node, at least one `agent` node, no cycles, and a valid path from `start` to `end`) and builds a LangGraph `StateGraph`.
4. `runAgentNode()` initializes `ChatOpenAI` with the selected model, binds the configured tools, and streams the response via `model.stream()`.
5. Whenever the model calls tools, they are executed (up to `maxToolCalls`, default `5`) and results are fed back into the loop while streaming `tool_started` and `tool_completed` events over SSE.
6. The entire run is bounded by `maxGraphSteps` (default `10`) and `timeoutMs` (default `60000` ms).
7. On completion, the assistant response and tool events are saved to PostgreSQL and `run_completed` is emitted; errors emit `run_failed` without saving fake responses.

---

## Built-in Tools & Templates

### Tools Catalog

| Tool ID | Label | Description / Requirements |
| --- | --- | --- |
| `calculator` | Calculator | Evaluates basic arithmetic expressions (`+`, `-`, `*`, `/`, `()`). |
| `weather` | Weather | Fetches current conditions and 3-day forecasts via Open-Meteo (no API key required). |
| `web_search` | Web Search | Searches the web using Tavily (`TAVILY_API_KEY` required). |
| `read_webpage` | Read Webpage | Extracts text content from a URL using Tavily (`TAVILY_API_KEY` required). |
| `github_read_file` | GitHub Read File | Reads a file or directory from a GitHub repo (uses your GitHub OAuth token). |
| `github_search_code` | GitHub Search Code | Searches code inside a GitHub repo. |
| `github_get_pr` | GitHub Get PR | Retrieves pull request details by PR number or URL. |
| `github_get_diff` | GitHub Get Diff | Retrieves the diff for a pull request. |
| Custom HTTP Tool | User-defined | Configurable `GET`/`POST`/`PUT`/`DELETE` API call with `{{param}}` templating. Tool names are normalized to lowercase `a-z0-9_-`. |

### Starter Templates

| Template | Icon | Included Tools |
| --- | --- | --- |
| **Weather Assistant** | 🌤️ | `weather` |
| **Web Research Assistant** | 🔍 | `web_search`, `read_webpage` |
| **Travel Assistant** | ✈️ | `weather`, `web_search`, `calculator` |
| **Writing Assistant** | ✍️ | `web_search` |
| **Coding Helper** | 💻 | `github_read_file`, `github_search_code`, `read_webpage` |
| **PR Review Assistant** | 🔎 | `github_get_pr`, `github_get_diff`, `read_webpage` |

---

## Prerequisites

- **Node.js** 20+
- **pnpm** (`packageManager: pnpm@11.24.0` — install via `corepack enable` or `npm i -g pnpm`)
- **PostgreSQL** database (local PostgreSQL, Neon, Prisma Postgres, Supabase, etc.)
- **OpenAI API Key** (for running agent models)
- **GitHub OAuth App** (for user authentication and GitHub tools)
- **Tavily API Key** *(optional — needed for `web_search` and `read_webpage`)*

---

## Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/Aestheticsuraj234/agent-builder-yt.git
   cd agent-builder-yt
   ```

2. **Install dependencies**

   ```bash
   pnpm install
   ```

   > `pnpm install` automatically runs `prisma generate` via the `postinstall` script.

3. **Configure environment variables**

   Copy `.env.example` to `.env`:

   ```bash
   cp .env.example .env
   ```

   Fill in your database URL, Better Auth secret, GitHub OAuth credentials, OpenAI API key, and optional Tavily API key (see [Environment Variables](#environment-variables)).

4. **Set up GitHub OAuth**

   In [GitHub Developer Settings](https://github.com/settings/developers), create an OAuth App with:
   - **Homepage URL**: `http://localhost:3000`
   - **Authorization callback URL**: `http://localhost:3000/api/auth/callback/github`

   > Better Auth requests the `user:email` and `repo` scopes so GitHub tools can access repositories on your behalf.

5. **Run database migrations**

   Ensure your PostgreSQL server is running and the target database exists, then run:

   ```bash
   pnpm db:migrate
   ```

6. **Start the development server**

   ```bash
   pnpm dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser. You will be redirected to `/login` to sign in with GitHub.

---

## Environment Variables

| Variable | Required | Description | Example |
| --- | --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string | `postgresql://postgres:postgres@localhost:5432/agent_builder` |
| `BETTER_AUTH_SECRET` | Yes | Secret used to sign sessions (`openssl rand -base64 32`) | — |
| `BETTER_AUTH_URL` | Yes | Base URL of the app | `http://localhost:3000` |
| `GITHUB_CLIENT_ID` | Yes | GitHub OAuth App Client ID | — |
| `GITHUB_CLIENT_SECRET` | Yes | GitHub OAuth App Client Secret | — |
| `OPENAI_API_KEY` | Yes | OpenAI API key used by `ChatOpenAI` at runtime | — |
| `TAVILY_API_KEY` | Optional | Tavily API key for `web_search` and `read_webpage` tools | — |

---

## Available Scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Starts the Next.js development server |
| `pnpm build` | Builds the application for production |
| `pnpm start` | Starts the production server |
| `pnpm lint` | Runs ESLint across the project |
| `pnpm db:migrate` | Runs `prisma migrate dev` to apply database migrations |
| `pnpm db:studio` | Opens Prisma Studio to inspect and edit database records |

---

## Database Schema

Defined in `prisma/schema.prisma`:

- **Auth models** (`User`, `Session`, `Account`, `Verification`): Managed by Better Auth; `Account` also stores the GitHub OAuth `accessToken` used by GitHub tools.
- **`Agent`**: Stores each user's agent metadata (`name`, `description`, `icon`, `templateId`, `welcomeMessage`, `starterPrompts`), the V2 workflow graph (`draftDefinition`), and the React Flow UI layout (`canvas`).
- **`Conversation`**: Groups test chat sessions per `userId` and `agentId`.
- **`Message`**: Stores conversation history (`role`, `content`, and `toolEvents` JSON).

---

## Routes & API Endpoints

| Route | Purpose |
| --- | --- |
| `/` | Redirects to `/agents` (or `/login` when unauthenticated) |
| `/login` | Sign-in page (GitHub OAuth) |
| `/agents` | Dashboard listing the user's agents |
| `/agents/new` | Create a blank agent or choose a starter template |
| `/agents/[agentId]/builder` | Visual React Flow workflow builder and streaming test chat |
| `GET/POST /api/auth/[...all]` | Better Auth endpoints (session & GitHub OAuth callbacks) |
| `POST /api/agents/[agentId]/runs` | Executes the agent workflow and streams SSE run events |
