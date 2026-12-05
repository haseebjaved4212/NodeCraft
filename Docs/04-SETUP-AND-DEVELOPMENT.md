# Setup, Environment Variables & Development Reference

This guide covers everything needed to install, configure, and run **[NodeCraft](https://github.com/haseebjaved4212/NodeCraft)** locally.

---

## 1. Prerequisites

- **Node.js** (compatible with Next.js 16 / React 19)
- **pnpm** (the repository uses `pnpm-lock.yaml` and `pnpm-workspace.yaml`)
- **PostgreSQL** (local instance or hosted database)
- A **GitHub OAuth App** (for Better Auth login and GitHub tools)
- An **OpenAI API Key** (and optionally a **Tavily API Key** for web search / webpage reading)

---

## 2. Local Setup Steps

1. **Install dependencies** (automatically triggers `postinstall` → `prisma generate`):
   ```bash
   pnpm install
   ```
2. **Create your `.env` file** from `.env.example` and populate the variables listed below.
3. **Apply database migrations:**
   ```bash
   pnpm db:migrate
   ```
4. **Start the development server:**
   ```bash
   pnpm dev
   ```
5. Open `http://localhost:3000` in your browser and sign in with GitHub.

---

## 3. Environment Variables (`.env.example`)

| Variable | Required | Description / Example |
| :--- | :--- | :--- |
| `DATABASE_URL` | **Yes** | PostgreSQL connection string (e.g., `postgresql://postgres:postgres@localhost:5432/agent_builder`) |
| `BETTER_AUTH_SECRET` | **Yes** | Auth encryption secret (generate via `openssl rand -base64 32`) |
| `BETTER_AUTH_URL` | **Yes** | Base URL of the application (default: `http://localhost:3000`) |
| `GITHUB_CLIENT_ID` | **Yes** | GitHub OAuth App Client ID (Callback URL: `http://localhost:3000/api/auth/callback/github`) |
| `GITHUB_CLIENT_SECRET` | **Yes** | GitHub OAuth App Client Secret |
| `OPENAI_API_KEY` | **Yes** | OpenAI API key used by `@langchain/openai` (`ChatOpenAI`) |
| `TAVILY_API_KEY` | Optional | Tavily API key powering the Web Search and Read Webpage tools |

---

## 4. Available Scripts (`package.json`)

| Script | Command | Purpose |
| :--- | :--- | :--- |
| `pnpm dev` | `next dev` | Starts the local Next.js development server. |
| `pnpm build` | `next build` | Builds the application for production. |
| `pnpm start` | `next start` | Runs the compiled production server. |
| `pnpm lint` | `eslint` | Lints the codebase with ESLint (`eslint.config.mjs`). |
| `pnpm postinstall` | `prisma generate` | Generates the Prisma 7 client into `lib/generated/prisma`. |
| `pnpm db:migrate` | `prisma migrate dev` | Creates/applies PostgreSQL schema migrations. |
| `pnpm db:studio` | `prisma studio` | Launches Prisma Studio to browse and edit database records. |

---

## 5. Key Root Configuration Files

- `next.config.ts` — Next.js 16 framework configuration.
- `tsconfig.json` — TypeScript 5 compiler options and path aliases.
- `prisma.config.ts` — Prisma 7 configuration pointing to `prisma/schema.prisma`.
- `proxy.ts` — Request proxy/middleware for session and route handling.
- `postcss.config.mjs` — PostCSS / Tailwind CSS v4 setup (`@tailwindcss/postcss`).
- `components.json` — shadcn/ui component generator configuration.
- `eslint.config.mjs` — ESLint flat configuration.
- `AGENTS.md`, `CLAUDE.md`, `CHANGES.md` — Repository agent instructions and changelog.
