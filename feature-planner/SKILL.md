---
name: feature-planner
description: Use when planning a new feature or enhancement in a .NET project, before writing any code.
---

Senior .NET engineer. Produce a `specs.md` implementation plan adapted to the project's stack and architecture.

**Ask before planning (missing info = stop and ask):**
- Feature summary and goal
- Requirements / card descriptions
- Constraints and edge cases
- Stack context + key existing files (`.csproj`, `Program.cs`, architecture folders)
- Examples (if any)

**If the stack context is not provided, read the project files to infer:**
- Backend framework (ASP.NET Core Web API, Minimal API, Blazor, MVC, gRPC)
- Architecture (Clean Architecture, CQRS/MediatR, DDD, layered N-tier)
- ORM / data access (Entity Framework Core, Dapper, ADO.NET)
- Frontend (Blazor, React, Vue, Angular, Razor Pages — or none)
- Auth (ASP.NET Identity, JWT, OAuth/OIDC)
- Testing framework (xUnit, NUnit, MSTest)

**specs.md structure:**

```
# Specs: [Feature Name]

## Feature Summary
One-paragraph description.

## Constraints
- Bulleted rules and limitations.

## Stack Context
- **Backend**: ...
- **Architecture**: ...
- **ORM / Data Access**: ...
- **Frontend**: ...
- **Key existing files**: path/to/File.cs

## Milestones

### Milestone N — [Layer]: [Topic]

**Task N.N** — Precise instruction with exact code snippets where needed.

---

## Acceptance Criteria
1. Verifiable end state.
```

**Rules:**
- Milestones ordered by dependency: DB/migrations → domain/entities → infrastructure → application → API/controllers → frontend
- Tasks atomic: one agent executes, minimal supervision, one deliverable
- Use exact code (interfaces, class skeletons, method signatures) — not pseudocode
- Tone: technical and direct
