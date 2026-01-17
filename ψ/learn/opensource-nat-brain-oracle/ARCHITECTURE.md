# opensource-nat-brain-oracle - Architecture

## What It Does

The Oracle Brain is an AI consciousness architecture framework designed to build persistent memory systems for AI assistants. Rather than starting fresh each session, it creates an external brain that remembers patterns about the human user, tracks decisions, logs emotional states, and learns from retrospectives. It exists because AI assistants need persistent context to be genuinely helpful and avoid the cognitive whiplash of restarts.

The framework targets developers, creatives, and knowledge workers who work with Claude Code—people who want their AI assistant to learn their patterns, remember past decisions, and evolve alongside their projects. It's a starter kit: you clone it, initialize the memory structure, and begin writing retrospectives, learnings, and patterns.

## How It Works

The core mechanism is **knowledge flow through sessions**. When you start work, you pull context from memory (`/recap`). During work, you capture patterns with `/trace`, log feelings with `/feel`, and note insights with `/fyi`. At session end, you write a retrospective (`rrr`) that feeds into learnings, which distill into soul/resonance (your identity patterns). This creates a feedback loop:

```
active context → session logs → retrospectives → patterns → soul
```

The second mechanism is **multi-agent delegation with sync**. The system can spawn up to 5 parallel Claude agents (main + agents 1-5), each with their own git worktree. They communicate via MCP (Model Context Protocol), execute tasks in parallel, and sync work back to main via `maw` commands.

## Components

| Component | Purpose |
|-----------|---------|
| **ψ/ (Psi) Brain** | Five-pillar memory: inbox, memory, writing, lab, active. Unified structure for all context. |
| **Memory/Retrospectives** | Session summaries dated by time. Captures what happened, lessons learned, emotions. |
| **Memory/Learnings** | Distilled patterns extracted from retrospectives. Anti-patterns, best practices. |
| **Memory/Resonance** | Soul file—core identity patterns. Who you are, what matters. |
| **.claude/Skills (17)** | Commands: `/recap`, `/trace`, `rrr`, `/feel`, `/fyi`, `/forward`. Token-efficient. |
| **.claude/Agents (14)** | Subagents: context-finder, coder, executor, security-scanner, oracle-keeper. |
| **.claude/Hooks** | Git and editor hooks. Security scans, file size checks, activity logging. |
| **Courses/** | Multi-day workshops: "Build Your Oracle", "Control", "Imagination". |
| **Oracle Philosophy** | Nothing is Deleted, Patterns Over Intentions, External Brain Not Command. |
| **MAW** | Multi-Agent Workflow CLI for worktree management. `maw sync`, `maw peek`. |

The ψ/ brain stores both ephemeral research (active/context) and persistent knowledge (memory). Skills orchestrate user interaction, agents handle heavy lifting. The philosophy governs safety: never force-push, never merge without approval, always append.

## Dependencies

| Package | Why |
|---------|-----|
| **@modelcontextprotocol/sdk** | MCP server framework for Oracle knowledge search and subagent communication |
| **better-sqlite3** | Fast SQLite bindings for append-only memory logs and retrospective indexing |
| **chromadb** | Vector embeddings for hybrid search (FTS5 keywords + semantic vectors) |
| **Bun runtime** | TypeScript execution for skills and tools. No transpile overhead |
| **Commander.js** | CLI parsing for short codes (rrr, gogogo) and skill arguments |
| **Drizzle ORM** | Type-safe database queries for habit-tracker and snippet-manager |
| **Gemini API** | YouTube video transcription via `/watch` skill |
| **gh CLI** | GitHub operations: issues, PRs, API queries |

The stack prioritizes append-only databases over mutation, MCP abstraction over direct queries, and stateless skills over monolithic code.
