# Campus Notice Board

A lightweight Node.js API that collects current campus club notices in one place, so students do not miss events scattered across WhatsApp groups.

For full project context and planned features, see:
- [Product Requirements Document (docs/PRD.md)](docs/PRD.md)
- [Problem Statement (docs/PROBLEM_STATEMENT.md)](docs/PROBLEM_STATEMENT.md)

## Tech Stack

- **Runtime:** Node.js 18 or later (uses built-in `http` module)
- **Tests:** Node.js built-in test runner (`node --test`)

## Project Structure

```text
.
├── .github/
│   └── pull_request_template.md   # Required PR description sections
├── docs/
│   ├── PRD.md                     # Product requirements
│   └── PROBLEM_STATEMENT.md       # Problem statement
├── src/
│   └── server.js                  # HTTP server and notice endpoints
├── tests/
│   └── notices.test.js            # Automated tests
├── .env.example                   # Environment variable names (empty values)
├── .gitignore                     # Files excluded from Git
├── package.json                   # Project metadata and npm scripts
└── README.md                      # Setup, run, and test guide
```

## Setup

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd repo-rescue-yepurileelas134-alt
   ```
2. Make sure Node.js 18+ is installed:
   ```bash
   node -v
   ```
3. Copy `.env.example` to `.env` and fill in your local values (never commit `.env`):
   ```bash
   cp .env.example .env
   ```
   *(No external npm packages are required — the app uses Node.js built-in modules.)*

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `PORT` | Port the HTTP server listens on | `3000` |
| `ADMIN_API_KEY` | Placeholder key for future admin actions | *(empty)* |
| `DB_PASSWORD` | Placeholder password for future database setup | *(empty)* |

See [`.env.example`](.env.example) for the full template.

## Run the App

```bash
npm start
```

This runs `node src/server.js` and starts the server at `http://localhost:3000` (or the port set in `PORT`).

### Available Endpoints

- `GET /health` — Returns `{ "status": "ok" }`
- `GET /notices` — Returns the JSON list of current club notices

## Run Tests

```bash
npm test
```

This runs `node --test tests/*.test.js`.
