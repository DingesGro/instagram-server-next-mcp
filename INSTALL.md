# Installation Guide

## Prerequisites

- **Node.js** ≥ 18.0.0
- **npm** ≥ 9
- **Google Chrome** installed and signed in to Instagram

## 1. Install Dependencies

```bash
npm install
```

## 2. Locate Your Chrome User Data Directory

| OS | Default path |
|---|---|
| Windows | `C:\Users\<you>\AppData\Local\Google\Chrome\User Data` |
| macOS | `~/Library/Application Support/Google/Chrome` |
| Linux | `~/.config/google-chrome` |

Make sure you are **logged in to Instagram** in that Chrome profile before running the server.

## 3. Configure Environment

Set the `CHROME_USER_DATA_DIR` environment variable to your Chrome profile path.

**Linux / macOS (shell)**
```bash
export CHROME_USER_DATA_DIR="/home/<you>/.config/google-chrome"
```

**Windows (PowerShell)**
```powershell
$env:CHROME_USER_DATA_DIR = "C:\Users\<you>\AppData\Local\Google\Chrome\User Data"
```

Or create a `.env` file in the project root (not committed):
```
CHROME_USER_DATA_DIR=/path/to/chrome/profile
```

## 4. Build

```bash
npm run build
```

## 5. Run

```bash
npm start
```

Or for development (no build step):
```bash
npm run dev
```

## Verify the Installation

Run the browser service smoke test to confirm Chrome launches correctly:

```bash
npx tsx test_browserService.ts
```

Expected output: Chrome launches on debug port 9222, Puppeteer connects successfully.

## Troubleshooting

**Chrome fails to launch**
- Ensure Chrome is not already running with the same user data directory.
- On Linux, you may need to pass `--no-sandbox` — see `src/services/browser/browser.service.ts`.

**Instagram redirects to login**
- The Chrome profile at `CHROME_USER_DATA_DIR` does not have a valid Instagram session. Log in manually first.

**TypeScript errors**
- Run `npm run build` to see full diagnostics.
- Ensure you are on Node.js ≥ 18: `node --version`.
