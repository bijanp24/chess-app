# Chess.com Data CLI

TypeScript CLI tool to fetch and store player data from the Chess.com Public API. Foundational data acquisition layer only - no analysis, visualization, or GUI.

## Scope

- Fetch player profiles and statistics
- Retrieve monthly game archives
- Bulk download games (JSON/PGN)
- Structured local storage (`data/{username}/games/YYYY-MM.json`)
- Rate limit handling (HTTP 429 retries)

## Tech Stack

- Node.js + TypeScript
- CLI framework: `commander` or `yargs`
- Local filesystem persistence (JSON)

## Architecture

```
src/
├── core/           # ApiClient, RateLimiter, StorageManager
├── models/         # TypeScript interfaces for API responses
├── features/       # PlayerService, GameService
└── index.ts        # CLI entry point
```

## Roadmap

1. **Setup** - Project init, TS config, folder structure
2. **Core** - ApiClient with rate limiting
3. **Player Module** - `get-profile`, `get-stats` commands
4. **Game Module** - `get-archives`, bulk `get-games` commands
5. **Refinement** - Progress bars, error handling

## Agent Primer

> Context for AI agents working on this codebase.

**Response style:** Direct, concise, technical. Lead with code/answer, rationale only if useful.

**Assumptions:** Senior engineer audience. Skip basics, prefer modern idioms and opinionated best practices.

**Do:** Provide solution first, call out tradeoffs and better alternatives.
**Don't:** Tutorial-style explanations, lengthy preambles, define basic concepts.

## References

- [Chess.com API Docs](./chess-dot-com-api.md)
- [Implementation Plan](./gemini-chess-api-plan.md)
