---
description: "Security patterns — auth, JWT, CORS, rate limiting, input validation"
paths: ["backend/src/auth/**/*", "backend/src/middleware/**/*", "backend/src/**/*guard*", "backend/src/**/*intercept*"]
---

# Security

## API Protection

- Use NestJS guards for route protection (`@UseGuards(AuthGuard)`).
- Rate limiting via `@nestjs/throttler` — configure limits per route when needed.
- Helmet middleware for HTTP security headers.

## Input Validation

- Validate all input at the API boundary using `class-validator` decorators.
- Use DTOs for request bodies — never accept raw `any` types.
- Sanitize file uploads — check `ALLOWED_FILE_TYPES` and `MAX_FILE_SIZE`.

## CORS

- Configure via `CORS_ORIGIN` env var.
- Never use `*` in production.
