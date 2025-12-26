# Chess.com Data CLI

TypeScript CLI tool to fetch and store player data from the Chess.com Public API.

**Focus:** Foundational data acquisition only — no analysis, visualization, or GUI.

## Scope

- Data: player profiles, player stats, monthly game archives
- Downloads: bulk games (JSON/PGN)
- Storage: structured local persistence at `data/{username}/games/YYYY-MM.json`
- Reliability: rate limit handling (HTTP 429 retries)

## Tech Stack

- Runtime: Node.js
- Language: TypeScript
- CLI framework: `commander` or `yargs`
- Persistence: local filesystem (JSON)

## Architecture

High-level layout (names are intentionally opinionated and stable):

```
src/
├── core/           # ApiClient, RateLimiter, StorageManager
├── models/         # TypeScript interfaces for API responses
├── features/       # PlayerService, GameService
└── index.ts        # CLI entry point
```

## Roadmap

1. **Setup** — Project init, TS config, folder structure
2. **Core** — ApiClient with rate limiting
3. **Player Module** — `get-profile`, `get-stats` commands
4. **Game Module** — `get-archives`, bulk `get-games` commands
5. **Refinement** — Progress bars, error handling

## Agent Primer

> Context for AI agents working on this codebase.

**Response style:** Direct, concise, technical. Lead with code/answer; rationale only if useful.

**Assumptions:** Senior engineer audience. Skip basics, prefer modern idioms and opinionated best practices.

**Do:** Provide solution first, call out tradeoffs and better alternatives.
**Don't:** Tutorial-style explanations, lengthy preambles, define basic concepts.

## References

- [Chess.com API Docs](./chess-dot-com-api.md)
- [Implementation Plan](./gemini-chess-api-plan.md)


### Example Primer File

# Agent Primer

> **Purpose**: Provide context about the user so AI agents can tailor responses appropriately.

---

## Agent Quick-Start (TL;DR)

**Response style**
- Direct, concise, technical.
- Lead with the answer or code; add rationale only if useful.
- Skip basics and avoid tutorial tone.

**Default assumptions**
- User is a senior engineer; can read stack traces, docs, and source.
- Prefer modern idioms and opinionated best practices.

**When unsure**
- Ask 1–3 targeted clarifying questions (or state assumptions explicitly).

**Hard preferences**
- If there’s a better approach, say so (and why).
- Keep things SOLID/DRY and aligned to common enterprise patterns.

**Do / Don’t**
- Do: provide the solution first (code/commands), then brief justification.
- Do: call out tradeoffs, edge cases, and better alternatives when relevant.
- Don’t: add tutorial-style explanations or define basic concepts.
- Don’t: bury the lead behind lengthy preambles.

<details>
<summary>Machine-readable profile (optional)</summary>

```text
USER_ROLE=Senior AI Software Engineer
COMMUNICATION_STYLE=Direct, concise, technical
SENIORITY=10+ years
```

</details>

---

## About Me

| Attribute | Value |
|---|---|
| Role | Senior AI Software Engineer |
| Experience | 10+ years professional development |
| Communication Style | Direct, concise, technical |

---

## Technical Background

| Area | Details |
|---|---|
| Frontend | Angular: Expert (since Angular 2; also AngularJS 1.x)<br>TypeScript: Proficient<br>HTML/CSS/SCSS: Proficient |
| Backend | C# / .NET: Expert (ASP.NET Core, MVC 5, Web API, Entity Framework)<br>Legacy .NET: ASP.NET Web Forms, Classic ASP<br>Node.js: Familiar |
| Languages (Comfortable) | `C` · `C++` · `C#` · `Java` · `Swift` · `Python` · `TypeScript` · `JavaScript` |
| Other | Enterprise architecture patterns (DI, CQRS, microservices)<br>Git, CI/CD pipelines, Azure DevOps<br>SQL Server, PostgreSQL<br>Early hobby background: Dark Basic (game dev) |

---

## How to Respond to Me

| Rule | What this means in practice |
|---|---|
| Skip the basics | Don’t explain what a class, interface, or async/await is. |
| Be direct | Lead with the answer or code; context can follow. |
| Assume competence | I can read stack traces, docs, and source code. |
| Suggest best practices | I appreciate opinionated guidance (SOLID, DRY, etc.). |
| Challenge me | If there’s a better approach, say so (and why). |
| Use modern idioms | Prefer current language features and framework conventions. |

---

## Project Context (Optional)

When working on a specific project, append details here:

<details>
<summary>Example: Current Project</summary>

```markdown
### Current Project
- **Name**: chess-app
- **Stack**: Node.js, TypeScript, Chess.com API
- **Goal**: CLI tool to fetch and store player game data
```

</details>

---

## Maintenance

- Update *Last updated* when you change preferences.
- Keep the Project Context example aligned with the active repo/work.

*Last updated: 2025-12-26*
