---
description: "Test structure, commands, and conventions"
paths: ["**/__tests__/**/*", "**/*.test.*", "**/*.spec.*"]
---

# Testing

## Commands

```bash
cd backend && bun test                   # All backend tests
bun run test:token-limits                # Token limit enforcement
bun run check:user <email>               # Debug specific user
cd frontend && bun test                  # All frontend tests
```

## Conventions

- Write tests before implementation (TDD).
- Place test files next to the code they test, or in the `__tests__/` directory.
- Never save test files to the repository root.
- Backend: Jest. Frontend: Vitest.
