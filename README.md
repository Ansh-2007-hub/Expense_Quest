<div align="center">
  <img src=".github/assets/banner.png" alt="Expense Quest banner" width="100%" />
</div>

<h1 align="center">Expense Quest</h1>

<p align="center"><b>Turn expense cleanup into a quest you actually finish.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=20232A" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" alt="Vite 6" />
  <img src="https://img.shields.io/badge/Node.js-22%2B-339933?logo=nodedotjs&logoColor=white" alt="Node.js 22+" />
  <img src="https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white" alt="MongoDB Atlas" />
</p>

<p align="center">
  <a href="https://expense-quest-qxabon.v2.appdeploy.ai/"><b>Live app</b></a> ·
  <a href="https://expense-quest-api.onrender.com/api/health">API health</a> ·
  <a href="./API_CONTRACT.md">API contract</a> ·
  <a href="./public/sample-expenses.csv">Sample CSV</a>
</p>

---

Expense Quest is a CSV-first expense organizer with a short RPG review loop. Import an export from your bank, check the columns and duplicate warnings, review the suggested categories, and leave with a clean report.

The game reflects real work. Reviewing a transaction awards XP once. Skipped transactions stay skipped. Achievements come from saved progress. The point is to make a useful financial task easier to finish, not to bury it under game systems.

## At a glance

| | |
|---|---|
| **Type** | Full-stack expense organizer |
| **Frontend** | React 19, Vite 6, Lucide icons, CSS |
| **API** | Node.js, Express 5, Multer, `csv-parse` |
| **Data** | MongoDB Atlas, official Node.js driver |
| **Live** | AppDeploy (frontend) + Render (API) |

## How it works

1. **Import a CSV.** Preview the file, map unfamiliar columns, and review validation or duplicate warnings before creating a quest.
2. **Review transactions.** Check the suggested category and its explanation, correct it if needed, then review, skip or undo.
3. **Track real progress.** Saved reviews move the quest forward, cut boss health and award XP once. Skips and category edits grant no review XP.
4. **Use the results.** Search and filter, set a monthly budget, read spending insights, and download the categorized CSV or a print-friendly report.

A sample expense file is included. Use synthetic data on the public deployment.

## Features

- CSV preview, column mapping, common bank-header recognition and input validation.
- Duplicate transaction-set detection before import.
- Automatic category suggestions with explanations, and editable categories.
- Dungeon review flow with persistent skip state, undo, quest progress, boss health and server-awarded XP.
- Transaction manager with search, filters, sorting, inline edits, bulk updates and pagination.
- Reports with category spending, merchant summaries, largest transactions and monthly spending.
- Monthly budgets stored in MongoDB and calculated from saved debit transactions.
- Categorized CSV export and a print-friendly report.
- Responsive layout with keyboard-accessible controls and reduced-motion support.

## Architecture

```mermaid
flowchart LR
    B[Browser<br/>React + Vite] -->|HTTPS · JSON · CSV| A[Express API<br/>Render]
    A --> D[(MongoDB Atlas)]
    A --- CSV[CSV preview + quest]
    A --- REV[Review · skip · undo · edits]
    A --- PROG[Progress · achievements · budgets]
    A --- REP[Reports + CSV export]
```

The browser does not invent XP, spending totals or achievements. Reports and progress are calculated from saved records.

## Quick start

Requirements: Node.js 22.5+ and a MongoDB connection for development.

```bash
npm ci
cp .env.example .env      # set MONGODB_URI
npm run dev
```

Vite serves the frontend at `http://localhost:5173` and proxies `/api` to Express on `http://localhost:4000`. The API needs a working `MONGODB_URI` to start.

| Script | Job |
|---|---|
| `npm run dev` | Frontend + API |
| `npm run dev:api` | API only |
| `npm start` | API without file watching |
| `npm run build` | Production frontend in `dist/` |
| `npm test` | Unit, API and interaction tests |

## Configuration

| Variable | Local default | Production |
|---|---|---|
| `PORT` | `4000` | Set by Render. The server binds `0.0.0.0` |
| `MONGODB_URI` | Required | Private Render environment variable |
| `MONGODB_DATABASE` | `expense_quest` | Database name |
| `FRONTEND_ORIGIN` | Local Vite origins | Comma-separated exact origins for CORS |
| `MAX_UPLOAD_MB` | `5` | Maximum upload size |
| `MAX_CSV_ROWS` | `5000` | Rows per quest (hard cap 10,000) |
| `VITE_API_URL` | API default | Optional public API base URL |

See [`.env.example`](./.env.example). `.env` files are ignored by Git.

## API overview

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/api/health` | API and MongoDB status |
| `POST` | `/api/auth/register` | Create an account, return a bearer session |
| `POST` | `/api/auth/login` | Start a session |
| `GET` | `/api/auth/me` | Validate the session |
| `POST` | `/api/auth/logout` | Revoke the session |
| `POST` | `/api/quests/preview` | Validate and categorize a CSV without saving |
| `POST` | `/api/quests/upload` | Create a quest and store its transactions |
| `GET` | `/api/quests/:id/report` | Spending summaries and insights |
| `GET` | `/api/quests/:id/export` | Categorized CSV download |
| `GET` / `PUT` | `/api/budgets/:currency` | Read or update a monthly budget |

The full route list, validation rules and response shapes are in [`API_CONTRACT.md`](./API_CONTRACT.md). Keep it in sync when API behaviour changes.

## Project structure

```text
.
├── backend/
│   ├── src/                 # Express routes, MongoDB, CSV and report logic
│   └── test/                # API and domain tests
├── frontend/
│   └── src/                 # React app, transaction manager, CSV tools
├── public/
│   └── sample-expenses.csv
├── API_CONTRACT.md
├── render.yaml              # Render Blueprint for the API
└── vite.config.js
```

## Deploy

**API — Render + MongoDB Atlas.** The [Render Blueprint](./render.yaml) builds the service from `backend/`.

1. Create an Atlas cluster and a database user.
2. Allow the Render service in Atlas network access.
3. Connect the repo to Render as a Blueprint and apply `render.yaml`.
4. Set `MONGODB_URI` privately on the service.
5. Set `FRONTEND_ORIGIN` to the deployed frontend origin.
6. Check `https://<service>.onrender.com/api/health` returns `{"success":true,"status":"ok"}`.

**Frontend — AppDeploy.** Build with `npm run build` and publish through the existing app. Never put database credentials in frontend variables.

## Security and privacy

Accounts use salted scrypt password hashes and opaque, revocable bearer sessions. Quest, transaction, player, report, export and budget operations are scoped to the authenticated account. The API sets clickjacking, MIME-sniffing and referrer-policy headers, and rate-limits login and register by source IP and a one-way hash of the email.

The sample CSV has synthetic merchant names. Use it for the public walkthrough. The app has no email verification, no password reset and gives no financial advice.

## Contributing

Preserve the documented API contract, and keep game rewards tied to real saved actions. Run `npm test` and `npm run build` before a pull request. Update `API_CONTRACT.md` when routes or response shapes change. Do not put real transaction data in fixtures or screenshots.
