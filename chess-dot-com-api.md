# Chess.com API Documentation
This document provides an overview of the Chess.com API, which allows developers to access various features and data related to chess games, players, and tournaments on the Chess.com platform.

## Base URL
The base URL for all API requests is:
`https://api.chess.com/pub/`

## Quick Start

### Fetch JSON (PowerShell)

```powershell
Invoke-RestMethod "https://api.chess.com/pub/player/bjguru24" | ConvertTo-Json -Depth 100 > player.json
Invoke-RestMethod "https://api.chess.com/pub/player/bjguru24/stats" | ConvertTo-Json -Depth 100 > stats.json
Invoke-RestMethod "https://api.chess.com/pub/player/bjguru24/games/archives" | ConvertTo-Json -Depth 100 > archives.json
Invoke-RestMethod "https://api.chess.com/pub/player/bjguru24/games/2025/12" | ConvertTo-Json -Depth 100 > games.json
```

### Fetch JSON (curl)

```bash
curl "https://api.chess.com/pub/player/bjguru24" > player.json
curl "https://api.chess.com/pub/player/bjguru24/stats" > stats.json
curl "https://api.chess.com/pub/player/bjguru24/games/archives" > archives.json
curl "https://api.chess.com/pub/player/bjguru24/games/2025/12" > games.json
```

## Endpoints
### 1. Player Profile
- **Request:** `GET /player/{username}`
- **Full URL:** `GET https://api.chess.com/pub/player/{username}`
- **Description:** Retrieves the profile information of a player by their username.
- **Response Example:**
```json
{
  "username": "chessplayer",
  "title": "GM",
  "country": "US",
  "joined": 1609459200,
  "last_online": 1612137600,
  "status": "active"
}
```

### 2. Player Stats
- **Request:** `GET /player/{username}/stats`
- **Full URL:** `GET https://api.chess.com/pub/player/{username}/stats`
- **Description:** Retrieves the statistics of a player, including ratings and game counts.
- **Response Example:**
```json
{
  "chess_blitz": {
    "last": {
      "rating": 1500,
      "date": 1612137600
    },
    "best": {
      "rating": 1550,
      "date": 1614556800
    },
    "record": {
      "win": 100,
      "loss": 50,
      "draw": 25
    }
  }
}
```

### 3. Player Games
- **Request:** `GET /player/{username}/games/{year}/{month}`
- **Full URL:** `GET https://api.chess.com/pub/player/{username}/games/{year}/{month}`
- **Description:** Retrieves the games played by a player in a specific month and year.

### 4. Archives
- **Request:** `GET /player/{username}/games/archives`
- **Full URL:** `GET https://api.chess.com/pub/player/{username}/games/archives`
- **Description:** Retrieves a list of URLs for the monthly game archives of a player.
- **Response Example:**
```json
{
  "archives": [
    "https://api.chess.com/pub/player/chessplayer/games/2021/01",
    "https://api.chess.com/pub/player/chessplayer/games/2021/02"
  ]
}
```

## Example Request

The following examples use the Chess.com username `bjguru24` and map each request to the local JSON file it was saved to.

| Request | Saved As |
|---|---|
| `GET https://api.chess.com/pub/player/bjguru24` | `./player.json` |
| `GET https://api.chess.com/pub/player/bjguru24/stats` | `./stats.json` |
| `GET https://api.chess.com/pub/player/bjguru24/games/archives` | `./archives.json` |
| `GET https://api.chess.com/pub/player/bjguru24/games/2025/12` | `./games.json` |

For copy/paste commands to fetch and save these files, see **Quick Start**.


