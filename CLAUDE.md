# CLAUDE.md

AI Projects Platform — full-stack TypeScript monorepo (**bun** workspaces + Nx).
Users create projects, manage AI agents (OpenAI/Anthropic/OpenRouter), upload files, and converse with AI.

## Rules

Domain-specific guidance lives in `.claude/rules/` (SOLID — one file per concern).
Glob-scoped rules activate automatically when editing matching files.
See `AGENTS.md` for full rule index.
