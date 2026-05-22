# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

An MCP (Model Context Protocol) server that scrapes Instagram posts and profiles by connecting to an existing Chrome browser session over CDP (Chrome DevTools Protocol). It was built specifically for the Pink Ink Cosmetic Tattoo business (`pinkinkcosmetictattoo`), so some defaults (save paths, SEO keywords) are hardcoded for that use case.

## Commands

```bash
npm install          # Install dependencies
npm run build        # Compile TypeScript to build/
npm start            # Run production server (requires CHROME_USER_DATA_DIR env var)
npm run dev          # Run with ts-node-esm (no build step)
npm run lint         # ESLint on src/**/*.ts
npm run test:browser # Run browser service test via tsx
```

The `npm test` script invokes jest but there are no `.test.ts` files — the root-level `test_*.ts` files are ad hoc scripts run with `npx tsx`.

To enable debug logging at runtime:
```bash
DEBUG=instagram npm run dev
```

## Required environment variable

`CHROME_USER_DATA_DIR` — path to Chrome user data directory. The server will throw `McpError(InvalidRequest)` on startup without it.

## Architecture

### Dual server files (production vs debug)

There are two parallel entry points. The active server used at runtime is always the one named `index.ts` / `server.ts`. The debug counterparts (`index.debug.ts`, `server.debug.ts`) add `console.error` logging throughout and set `DEBUG=instagram:*` automatically. Switching to debug mode requires manually swapping the filenames and rebuilding.

### Browser connection strategy

`InstagramService` (the live implementation) does **not** launch its own browser. It calls `chromium.connectOverCDP('http://localhost:9222')` via Playwright and reuses the first existing context, so Chrome must already be running with `--remote-debugging-port=9222` before the MCP server starts. The `scripts/launch-chrome.sh` script handles this on macOS. The context is configured to impersonate a mobile iPhone (390×844, iOS user agent) to get the mobile Instagram layout.

`BrowserService` (`src/services/browser/browser.service.ts`) is an older Puppeteer-based service. It is wired into `ProfileService` but is **not** used by `InstagramService` or the active MCP server. It can launch Chrome itself or connect to an existing instance.

### Post fetching flow

`InstagramService.fetchPosts()` in batches of 3 (`BATCH_SIZE`):
1. Connects over CDP, opens a new page
2. Navigates to `instagram.com/{username}` with human-like delays and scrolls
3. Scrolls the page to gather post links (up to `SCROLL_ATTEMPTS = 3`); links are cached for 5 minutes
4. For each link in the current batch: navigates to the post, calls `extractPostData()` (DOM scraping via `page.evaluate`), processes through `PostProcessor`, saves to disk
5. Returns the batch with pagination metadata (`nextStartFrom`, `hasMore`)

Callers paginate by incrementing `startFrom` by the returned batch size.

### Two MCP server implementations

`src/server.ts` — **production server**, uses `@modelcontextprotocol/sdk` directly, exposes one tool: `get_instagram_posts`.

`src/features/instagram/instagram.mcp.ts` — an **alternate server** using the stub `src/core/mcp/server.ts`. It exposes `get_profile_data` and `get_post_data` tools and uses Zod for schema validation. This file is not currently used as the entry point; it can be treated as a work-in-progress for a richer API.

### Core/mcp stubs vs real SDK

`src/core/mcp/server.ts` is a hand-written stub (`Server`, `StdioServerTransport`, `McpError`, `ErrorCode`) that does not implement real MCP communication — `connect()` is empty. The production `src/server.ts` imports from `@modelcontextprotocol/sdk` directly and is the only file that actually runs the server.

### Data persistence

Each post is saved under `C:/pink_ink/instagram_data/{username}/{date}/{postId}/`:
- `media.jpg` or `media.mp4`
- `poster.jpg` (for videos)
- `metadata.json` (full `IInstagramPost` + `fetchDate`)

`PostSaver` also maintains a `fetched_posts.json` log file (keyed by post URL → ISO timestamp) to track what has already been fetched. This log is lazily cached in memory.

### SEO generation

`SEOGenerator` (`src/features/instagram/utils/seo.ts`) is hardcoded for Pink Ink — it detects cosmetic tattoo service keywords (`brows`, `microblading`, `lipblush`, `eyeliner`, `areola`) in captions and hashtags to build a short SEO description. Modify `serviceKeywords` and the location/procedure detection logic when adapting to another business.

### Error handling pattern

`@handleClassAsyncErrors` (class decorator in `errors.ts`) wraps every async method of `InstagramService` to convert any thrown error into a `McpError`. This means errors bubbling out of the service layer are always MCP-typed before reaching `server.ts`.

## Key invariants

- A `ProgressCallback` is **required** by `fetchPosts()`; it throws if not provided, because the server sends keepalive heartbeat notifications every 60 seconds over that channel.
- Post links are cached only if `cachedPostLinks.length >= targetCount` and within the 5-minute TTL. If the profile is updated during a session, the cache must expire before new posts appear.
- The `hasMore` flag in the pagination response is `posts.length === 3`, which is only accurate when all requested posts were successfully scraped. Errors on individual posts cause `continue` (silent skip), so a batch with errors may return fewer than 3 posts even when more exist on the profile.
