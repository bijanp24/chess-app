# Gemini Chess API Tool Plan

## 1. Project Overview
A TypeScript-based CLI tool designed to cleanly fetch, validate, and store player data from the Chess.com Public API. This tool serves as the foundational data acquisition layer for the chess-app.

## 2. Scope
- **Goal**: Create a robust command-line utility for data retrieval.
- **In-Scope**:
    - Fetching Player Profiles and Statistics.
    - Retrieving monthly Game Archives.
    - Bulk downloading game data (JSON/PGN).
    - Structured local storage (e.g., `data/{username}/games/YYYY-MM.json`).
    - Rate limit handling (HTTP 429 retries).
- **Out-of-Scope**:
    - Data visualization or engine analysis.
    - Real-time game streaming.
    - Graphical User Interface (GUI).

## 3. Requirements
- **Environment**: Node.js with TypeScript.
- **CLI Framework**: `commander` or `yargs`.
- **API Integration**: `https://api.chess.com/pub/`.
- **Data Persistence**: Local filesystem using JSON.
- **User-Agent**: Must follow Chess.com's API rules (identifiable contact info).

## 4. Architecture
### Core (`src/core/`)
- `ApiClient`: Low-level wrapper for HTTP requests.
- `RateLimiter`: Logic to manage request frequency.
- `StorageManager`: Handles directory creation and file writing.

### Models (`src/models/`)
- TypeScript interfaces for all API responses (Profile, Stats, Archive, Game).

### Features (`src/features/`)
- `PlayerService`: Business logic for profiles and stats.
- `GameService`: Logic for traversing archives and batch downloading.

### CLI (`src/index.ts`)
- Command definitions and user input handling.

## 5. Development Roadmap
1. **Phase 1: Setup**: Initialize project, TS config, and basic folder structure.
2. **Phase 2: Core**: Implement `ApiClient` with rate limiting.
3. **Phase 3: Player Module**: Implement `get-profile` and `get-stats`.
4. **Phase 4: Game Module**: Implement `get-archives` and bulk `get-games`.
5. **Phase 5: Refinement**: Add progress bars and comprehensive error handling.
