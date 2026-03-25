# TMDB MCP Server

> A Model Context Protocol (MCP) server that gives AI assistants like Claude direct access to The Movie Database (TMDB) — search movies, discover trending content, and fetch reviews, all from a natural language conversation.

---

## What is this?

This project bridges **Claude (or any MCP-compatible AI)** with the **TMDB API**, exposing movie and TV data as callable tools the AI can use mid-conversation.

Instead of copy-pasting movie titles into a search bar, you can just ask Claude:
- *"What are the trending movies this week?"*
- *"Find reviews for The Godfather"*
- *"Search for sci-fi movies from 2023"*

Claude will call the right tool, hit the TMDB API, and return results — all inline in your chat.

---

## Architecture

```
Claude Desktop / MCP Client
        │
        │  (stdio transport)
        ▼
   main.py  ──►  server.py (FastMCP tools)  ──►  services.py (TMDB API calls)
                                                         │
                                                         ▼
                                                   TMDB REST API
```

| File | Role |
|------|------|
| `main.py` | Entry point — starts the MCP server over stdio |
| `server.py` | Defines all MCP tools using FastMCP decorators |
| `services.py` | Pure functions that call the TMDB REST API |

---

## Available Tools

Once connected, Claude has access to these tools:

| Tool | Description |
|------|-------------|
| `tmdb_search_movies` | Search for movies by title, year, region, language |
| `tmdb_multi_search` | Search across movies, TV shows, and people in one query |
| `tmdb_trending_search` | Get what's trending today or this week |
| `tmdb_movie_reviews` | Fetch user reviews for a specific movie |
| `tmdb_tv_reviews` | Fetch user reviews for a TV series |
| `tmdb_review_details` | Get full details for a specific review by ID |

---

## Tech Stack

- **Python 3.12+**
- **[FastMCP](https://github.com/modelcontextprotocol/python-sdk)** — MCP server framework
- **[TMDB API](https://developer.themoviedb.org/docs)** — Movie and TV data
- **[uv](https://github.com/astral-sh/uv)** — Fast Python package manager
- **python-dotenv** — Environment variable management

---

## Getting Started

### 1. Prerequisites

- Python 3.12+
- [uv](https://github.com/astral-sh/uv) installed
- A TMDB API key (free — see below)

### 2. Get a TMDB API Key

1. Go to [themoviedb.org](https://www.themoviedb.org/) and create an account
2. Navigate to **Settings → API** and request an API key
3. Copy the **Bearer token** (the long one labeled "API Read Access Token")

![TMDB subscription screenshot](public/subscribe_screenshot.png)

### 3. Clone and install

```bash
git clone https://github.com/YOUR_USERNAME/movies-mcp-server.git
cd movies-mcp-server
uv sync
```

### 4. Configure your API key

Create a `.env` file in the project root:

```env
TMDB_API_KEY="your_bearer_token_here"
```

![.env file setup](public/env_key.png)

### 5. Run the server

```bash
uv run main.py
```

You should see:
```
Starting MCP server...
```

---

## Connect to Claude Desktop

To use this with Claude for Desktop, edit your `claude_desktop_config.json`:

**macOS** (`~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "tmdb-server": {
      "command": "/opt/homebrew/bin/uv",
      "args": [
        "--directory",
        "/ABSOLUTE/PATH/TO/movies-mcp-server",
        "run",
        "main.py"
      ]
    }
  }
}
```

**Windows** (`%APPDATA%\Claude\claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "tmdb-server": {
      "command": "uv",
      "args": [
        "--directory",
        "C:\\ABSOLUTE\\PATH\\TO\\movies-mcp-server",
        "run",
        "main.py"
      ]
    }
  }
}
```

Restart Claude Desktop after saving. You should see the tools appear in the tool picker.

---

## Example Conversations

Once connected to Claude, you can have conversations like:

> **You:** What movies are trending today?
>
> **Claude:** *(calls `tmdb_trending_search`)* Here are today's trending movies: ...

> **You:** Find reviews for "Oppenheimer"
>
> **Claude:** *(calls `tmdb_search_movies` then `tmdb_movie_reviews`)* Here are the top reviews for Oppenheimer: ...

> **You:** Search for Korean thriller series
>
> **Claude:** *(calls `tmdb_multi_search`)* Found several Korean thrillers: ...

---

## Project Structure

```
movies-mcp-server/
├── main.py          # Starts the MCP server
├── server.py        # MCP tool definitions (FastMCP)
├── services.py      # TMDB API service functions
├── pyproject.toml   # Project dependencies
├── .env             # Your API key (not committed)
├── public/
│   ├── subscribe_screenshot.png
│   └── env_key.png
└── README.md
```

---

## Notes

- This project is **not affiliated with TMDB**. You need your own API key.
- The server uses **stdio transport**, which is the standard for local MCP servers.
- API keys are loaded from `.env` and never hardcoded — never commit your `.env` file.
- For more on MCP, see the [Model Context Protocol docs](https://modelcontextprotocol.io) and the [MCP servers repo](https://github.com/modelcontextprotocol/servers).
