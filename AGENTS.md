# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

This is **wechat-public-account-push**, a Node.js (ES Modules) application that sends scheduled personalized messages via WeChat Official Account template messages. It is a single stateless Node.js app with no databases, Docker, or microservices.

### Runtime

- **Node.js 16.x** is required (CI runs on `node 16.x`). Use `nvm use 16` to activate.
- Package manager: **npm** (lockfile: `package-lock.json`).

### Key Commands

See `package.json` scripts for full list. The most important:

| Command | Description |
|---|---|
| `npm run lint` | ESLint with airbnb-base (auto-fix) |
| `npm run test` | Jest unit tests (uses `--experimental-vm-modules`) |
| `npm run params-log` | Run app in parameter-logging mode (no WeChat credentials needed) |
| `npm run dev` | Run app in production push mode (requires `APP_ID` / `APP_SECRET`) |
| `npm run server` | Run as scheduled cron service (8:00 AM daily) |
| `npm run build-cloud` | Vite build for cloud function deployment |

### Testing Notes

- 2 of 30 tests (`getBirthdayMessage`, `getCourseSchedule`) have **pre-existing failures** due to code returning objects where tests expect strings. These are not regressions from environment setup.
- Tests mock all external HTTP calls via `axios`, so no network or credentials are needed for `npm run test`.

### Running the App Without WeChat Credentials

Use `npm run params-log` to run the app without WeChat API credentials. This mode fetches data from public APIs (weather, poetry, horoscope, etc.) and logs the template parameters that would be sent, without actually pushing messages.

### External API Notes

- The holiday API (`wangxinleo.cn`) has an expired SSL certificate, causing a `CERT_HAS_EXPIRED` error at runtime. This is an upstream issue, not a local config problem. The app handles it gracefully.
