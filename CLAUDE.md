# Instagram MCP Server — Claude Code Guide

## Project Overview

This is a TypeScript MCP (Model Context Protocol) server that scrapes Instagram profile data using a real Chrome session with human-like behavior.

## Tech Stack

- **Runtime**: Node.js ≥ 18, TypeScript 5
- **Browser automation**: Puppeteer (CDP) + Playwright
- **MCP**: `@modelcontextprotocol/sdk`
- **Validation**: Zod
- **Module format**: ESM (`"type": "module"`)

## Key Commands

```bash
npm install          # install dependencies
npm run build        # compile TypeScript → build/
npm run dev          # run via ts-node-esm (no compile step)
npm start            # run compiled build (requires CHROME_USER_DATA_DIR)
npm run lint         # ESLint
npm run test:browser # run browser service smoke test
```

Run test files directly with:
```bash
npx tsx test_<name>.ts
```

## Source Layout

```
src/
├── core/
│   ├── mcp/          # MCP server + stdio transport
│   ├── types/        # Core MCP types
│   └── utils/        # config.ts, errors.ts
├── features/
│   └── instagram/
│       ├── instagram.mcp.ts      # MCP tool schema (Zod)
│       ├── instagram.service.ts  # request handler
│       ├── profile.service.ts    # profile page scraping
│       ├── types.ts              # response types
│       └── utils/
│           ├── media.ts          # image/video download
│           ├── post.ts           # DOM post extraction
│           └── seo.ts            # SEO description generation
└── services/
    └── browser/
        ├── browser.service.ts    # Chrome launch + CDP connect
        └── types.ts              # IBrowserConfig
```

## Required Environment Variable

| Variable | Description |
|---|---|
| `CHROME_USER_DATA_DIR` | Path to Chrome profile directory with an active Instagram login |

## Development Notes

- All modules use ESM imports (`.js` extensions in compiled output).
- `tsconfig.json` targets ES2020 with strict mode.
- No mock tests — test files run against real Chrome and the live Instagram site.
- Test files follow the naming convention `test_<feature>.ts`.
