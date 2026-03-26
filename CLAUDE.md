# CLAUDE.md - Instagram Server Next MCP

This file documents the codebase structure, conventions, and workflows for AI assistants working on this project.

## Project Overview

An Instagram web scraping **Model Context Protocol (MCP) server** that uses Playwright and Puppeteer for browser automation. It extracts Instagram profile and post data from a target account (@pinkinkcosmetictattoo - a cosmetic tattoo business), simulating human-like behavior to avoid detection. The server communicates via stdio transport using JSON-RPC 2.0.

**Version:** 0.2.0
**Stack:** TypeScript (strict), Playwright, Puppeteer, MCP SDK (@modelcontextprotocol/sdk), Zod, Axios
**Node:** >=18.0.0, ES2020 modules

---

## Directory Structure

```
src/
├── core/                        # MCP infrastructure & shared types
│   ├── mcp/
│   │   ├── index.ts            # Barrel exports
│   │   ├── server.ts           # Custom Server stub
│   │   └── stdio.ts            # StdioServerTransport stub
│   ├── types/
│   │   ├── config.ts           # IBrowserConfig, IInstagramConfig, IEnvironmentVariables
│   │   ├── instagram.ts        # IInstagramPost, IInstagramProfile, IProfileScrapeOptions
│   │   ├── mcp.ts              # ErrorCode enum, McpError, Request/Response schemas
│   │   └── mcp.d.ts            # MCP type declarations
│   └── utils/
│       ├── config.ts           # ConfigManager singleton
│       └── errors.ts           # Custom errors + @handleClassAsyncErrors decorator
│
├── features/
│   └── instagram/
│       ├── instagram.mcp.ts    # Zod schemas + MCP tool definitions
│       ├── instagram.service.ts# Main scraping logic (Playwright, CDP)
│       ├── profile.service.ts  # Profile scraping (Puppeteer)
│       ├── types.ts            # Service interfaces
│       └── utils/
│           ├── post.ts         # PostProcessor, PostSaver
│           ├── media.ts        # MediaDownloader (axios)
│           └── seo.ts          # SEOGenerator (descriptions, hashtags)
│
├── services/
│   └── browser/
│       ├── browser.service.ts  # Chrome/CDP management, anti-detection
│       └── types.ts            # IBrowserService, IBrowserConfig
│
├── index.ts                    # Production entry point
├── index.debug.ts              # Debug entry point
├── server.ts                   # Production MCP server (stdio)
└── server.debug.ts             # Debug MCP server

scripts/
└── launch-chrome.sh            # macOS Chrome launcher (CDP port 9222)

test_browserService.ts          # Browser service tests
test_instagramMCP.ts            # MCP schema validation tests
test_profileScraper.ts          # Full integration test
```

---

## Key Commands

```bash
# Build
npm run build                   # tsc → build/

# Run
node build/index.js             # Production (requires CHROME_USER_DATA_DIR env var)
npm run dev                     # Dev with ts-node-esm

# Lint
npm run lint

# Tests (use tsx directly, NOT jest)
npx tsx test_browserService.ts
npx tsx test_instagramMCP.ts
npx tsx test_profileScraper.ts
```

> **Important:** Tests use `npx tsx` for direct execution. Do NOT use `npm test` (points to jest which is not configured). Tests must actually execute — no mocks that bypass real logic.

---

## Required Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `CHROME_USER_DATA_DIR` | Yes | Path to Chrome profile with active Instagram session |
| `DEBUG` | No | Set to `instagram:*` for verbose logging |

**Example (Windows):** `CHROME_USER_DATA_DIR=C:/Users/ryanr/ChromeUserData`

Chrome must be running with remote debugging: `--remote-debugging-port=9222`

---

## MCP Tools Exposed

### `get_instagram_posts`
Defined in `src/server.ts`. Fetches posts from an Instagram profile.

**Parameters:**
- `username` (string, required)
- `limit` (number | "all", optional, default: 3)
- `startFrom` (number, optional) — pagination offset

**Returns:** `{ posts: IInstagramPost[], pagination: { currentBatch, nextStartFrom, hasMore } }`

### `get_profile_data`
Defined in `src/features/instagram/instagram.mcp.ts`.

**Parameters:**
- `username` (string, required)
- `dataTypes` (array: `'posts' | 'stories' | 'highlights' | 'reels' | 'tagged'`)
- `limit`, `includeMetadata`, `includeEngagement` (optional)

### `get_post_data`
Defined in `src/features/instagram/instagram.mcp.ts`.

**Parameters:**
- `url` (string, required) — Instagram post URL
- `includeComments`, `includeLikers`, `includeMetadata` (optional booleans)

---

## Code Conventions

### Naming
- **Interfaces:** `I` prefix — `IInstagramPost`, `IBrowserConfig`
- **Classes:** PascalCase — `ConfigManager`, `PostProcessor`
- **Functions/Methods:** camelCase — `humanNavigate`, `extractPostData`
- **Private Members:** underscore prefix — `_browser`, `_config`
- **Constants:** UPPER_SNAKE_CASE — `BATCH_SIZE`, `PROGRESS_INTERVAL`

### TypeScript
- **Strict mode enabled** — all strict checks enforced
- **ES2020 modules** (`"type": "module"` in package.json)
- **Decorators enabled** — `experimentalDecorators: true`
- **Base URL:** `src/` — use relative imports from module root
- Runtime validation via **Zod** schemas at all external boundaries

### Error Handling
- Errors inherit from custom base classes: `InstagramError`, `BrowserError`, `FileSystemError`, `ConfigError`
- Use `McpError` wrapper for MCP protocol-compliant errors
- Class-level error wrapping via `@handleClassAsyncErrors` decorator (from `src/core/utils/errors.ts`)
- Individual methods: `@handleAsyncErrors` decorator
- Error codes defined in `ErrorCode` enum (not magic strings)

### Async
- Always `async/await`, never raw `.then()` chains
- Use `randomDelay(min, max)` helpers for human-like timing
- No `setTimeout` without the delay helper utility

### Patterns
- **Singleton:** `ConfigManager` — access via `ConfigManager.getInstance()`
- **Dependency Injection:** Services receive configs/deps in constructors
- **Interfaces before implementation:** Define contracts in `types.ts`, implement separately

---

## Architecture Notes

### Browser Automation (Dual Library)
- **Playwright** (`instagram.service.ts`): Used for main post scraping via CDP connection
- **Puppeteer** (`profile.service.ts`, `browser.service.ts`): Used for profile scraping and Chrome management
- Both connect to the **same Chrome instance** via CDP on port 9222 using an existing user session

### Human-like Behavior
These are critical for avoiding Instagram bot detection:
- `humanNavigate(page, url)`: Adds random 1–3s delays before/after navigation
- `humanScroll(page, distance)`: Splits scrolls into 5–7 steps with ±30% variance
- `humanClick(page, selector)`: Mouse movement before clicking
- Random delays between all actions (`randomDelay(min, max)`)
- Mobile user agent (iPhone iOS 17.1.1)
- Disables webdriver detection, spoofs navigator properties

### Data Storage
Default paths (see `ConfigManager`):
- **Save directory:** `C:/pink_ink/instagram_data`
- **Posts log:** `{saveDir}/fetched_posts.json`
- Media organized as: `{saveDir}/{date}/{postId}/{filename}`
- JSON metadata saved alongside each downloaded media file

> **Note:** Save paths are currently hardcoded for Windows. Parameterization is a pending task.

### Rate Limiting
- 3000–5000ms delay between individual posts
- Batches of 25 posts with 60-second breaks between batches
- Detects rate limit via string matching in page content
- Retry logic: 3 attempts with exponential backoff

### Progress Reporting
Long operations send progress notifications:
- Called via `onProgress` callback passed to `fetchPosts()`
- Heartbeat every 60 seconds during idle periods
- Includes `keepAlive: boolean` to signal ongoing work

---

## Known Technical Debt

1. **Hardcoded Windows paths** (`C:/pink_ink/...`, `C:/Program Files/Google/Chrome/...`) — need parameterization
2. **Mixed browser libraries** — Playwright + Puppeteer used inconsistently; goal is to consolidate
3. **Fragile DOM selectors** — Instagram's class names change frequently; selectors may break
4. **Rate limit detection** — uses string matching on page text (brittle)
5. **TODO items** in `profile.service.ts` — some data extraction methods incomplete

---

## Development Branch

Active development branch: `claude/add-claude-documentation-jMfIQ`

Always run `npx tsx` (not `ts-node`) for test execution. TypeScript errors and ESLint warnings must be resolved before committing — the project must compile cleanly with `npm run build`.
