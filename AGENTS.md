# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal/skeleton Node.js project (forecaststanor). The `app.json` describes it as an Express 4 app, but no dependencies are actually declared in `package.json` and the only source file (`app.js`) contains only a comment header with no executable code. There is no `index.js` file despite `package.json` listing it as `"main"`.

### Running the project

- **Install dependencies:** `npm install` (currently installs nothing since no dependencies are listed)
- **Run the app:** `node app.js` (exits immediately with code 0 — no functional code)
- **Tests:** `npm test` exits with code 1 by design (placeholder script: `"echo \"Error: no test specified\" && exit 1"`)

### Notable caveats

- No linting configuration exists (no ESLint, no Prettier, etc.).
- No build step is needed — this is plain JavaScript.
- No test framework is configured.
- The project has no web server, API endpoints, or any runtime behavior.
- Node.js v22+ and npm v10+ work fine with this project.
