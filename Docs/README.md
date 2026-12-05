![NodeCraft — Visual AI Agent Builder](./banner.jpg)

# NodeCraft — Topic-Based Documentation Pack

> Back to [Main README](../README.md)

This documentation pack breaks down the **[NodeCraft](https://github.com/haseebjaved4212/NodeCraft)** repository into focused, topic-based READMEs so you can quickly understand how the application works end to end, how every file connects to the rest of the codebase, how the LangGraph runtime and tools work, and how to run the project locally.

## Included Guides

| File | Topic | What You'll Learn |
| :--- | :--- | :--- |
| [01-HOW-IT-WORKS.md](./01-HOW-IT-WORKS.md) | **How NodeCraft Actually Works** | End-to-end architecture, tech stack, auth flow, visual canvas editing, LangGraph compilation, and live SSE streaming execution. |
| [02-FILE-CONNECTIONS-AND-DEPENDENCIES.md](./02-FILE-CONNECTIONS-AND-DEPENDENCIES.md) | **File Connection Map** | Which file connects to which across `app/`, `modules/`, `components/`, `lib/`, and `prisma/`, and *why* each connection exists. |
| [03-TOOLS-AND-RUNTIME-ENGINE.md](./03-TOOLS-AND-RUNTIME-ENGINE.md) | **Tools, LangGraph Runtime & Database** | Deep dive into built-in, GitHub, and custom HTTP tools, `WorkflowState` graph execution, V1-to-V2 schema migration, and Prisma models. |
| [04-SETUP-AND-DEVELOPMENT.md](./04-SETUP-AND-DEVELOPMENT.md) | **Setup, Env Vars & Scripts** | Local prerequisites, installation steps, `.env.example` variables, `package.json` scripts, and root config files. |

## Quick Summary

**NodeCraft** is a full-stack visual AI agent builder built with **Next.js 16 (App Router)**, **React 19**, **TypeScript 5**, **React Flow (`@xyflow/react`)**, **LangGraph (`@langchain/langgraph`)**, **PostgreSQL + Prisma 7**, and **Better Auth (GitHub OAuth)**. Users design node-based workflows on an interactive canvas, attach built-in, GitHub, or custom HTTP tools, and test agents in real time through a streaming SSE chat playground.

---

*Source Repository:* [https://github.com/haseebjaved4212/NodeCraft](https://github.com/haseebjaved4212/NodeCraft)
