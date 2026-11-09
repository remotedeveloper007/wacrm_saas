# Repository Instructions for GitHub Copilot

Before implementing or modifying application code, read:
1. `/AGENTS.md`
2. `docs/COPILOT-QUICK-CONTEXT.md`
3. `docs/PROJECT-CONSTITUTION.md`
4. The relevant module documentation and accepted ADRs.

Rules:
- Work only on the explicitly requested feature/phase.
- Inspect existing code before proposing changes; preserve the starter kit's conventions unless a documented decision says otherwise.
- Follow Laravel 13, PHP 8.3+, Inertia, React, and TypeScript conventions.
- Keep controllers thin and business rules out of React.
- Use SOLID principles pragmatically; do not create speculative abstractions.
- Enforce tenant isolation and server-side authorization for every protected operation.
- Prefer portable Laravel database APIs; keep MySQL/PostgreSQL compatibility in mind.
- Include tests for happy paths, validation, authorization, cross-tenant denial, and relevant failures.
- Never invent test results. State the exact commands run and their outcomes.
- Never place secrets in code, fixtures, logs, or frontend bundles.
- Do not add packages without explaining why they are needed.
- Do not implement future roadmap phases without explicit instruction.
- Before finishing, summarize changed files, tests run, results, risks, and next milestone.
