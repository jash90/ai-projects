# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

See also: [Root CLAUDE.md](../CLAUDE.md) for full-stack context and backend details.

Streaming chat uses native `fetch()` with SSE parsing, not axios.
## Key Patterns

### Types (`src/types/index.ts`)
All shared types exported from single file. Note: `TextFile` used instead of `File` to avoid collision with browser's native File API.
