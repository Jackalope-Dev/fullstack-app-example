# Backend server.js — Express API and health endpoint

A minimal Express HTTP server that exposes a single JSON API consumed by the React frontend plus a liveness probe. It centralizes CORS and JSON body parsing, binds to a configurable port, and returns static project metadata used by the UI.

## Architecture

- Entry point: `backend/server.js` creates and configures the Express app, then starts listening.
- Dependencies: `express` for routing/middleware; `cors` to allow cross-origin requests (declared in `backend/package.json`).
- Middleware order:
  - `cors()` — permissive, all-origins by default
  - `express.json()` — JSON body parsing (current routes are GET-only)
- Routes:
  - `GET /api/project` — returns static project metadata as JSON
  - `GET /healthz` — returns plain text OK for health checks
- Process config: `PORT` environment variable with default `5000`.

## backend/server.js

Responsibility
- Bootstraps the Express app, applies CORS and JSON body parsing, defines two GET routes, and starts the HTTP listener.

Control and data flow
- Initialization:
  - `const app = express();`
  - `const PORT = process.env.PORT || 5000;`
- Middleware:
  - `app.use(cors());` enables cross-origin calls from any origin. A commented snippet in the file (not active) demonstrates tightening origin/methods.
  - `app.use(express.json());` attaches JSON parsing for future POST/PUT routes.
- Routes:
  - GET /api/project
    - Path: `/api/project`
    - Methods: GET
    - Auth: None. No authentication or authorization is performed.
    - Inputs: No path params, query params, or request body are read.
    - Response: HTTP 200 with JSON body via `res.json(...)`:
      {
        studentName: "Smith, John",
        projectName: "Weather App",
        projectUrl: "http://10.0.0.1:3000/",
        projectDescription: "This application provides real-time weather updates for any location worldwide."
      }
    - Errors: None explicitly handled; default Express error handling would apply for unexpected exceptions (not expected here due to static response).
    - Side effects: None.
  - GET /healthz
    - Path: `/healthz`
    - Methods: GET
    - Auth: None.
    - Inputs: None.
    - Response: HTTP 200 with plain text body `OK` via `res.send('OK')`. Express will set `Content-Type: text/html; charset=utf-8` for string bodies.
    - Errors: None explicitly handled.
- Server start:
  - `app.listen(PORT, () => { console.log(`Server running on port ${PORT}`); });`

Client interactions
- Frontend and other clients can call `GET {server-origin}/api/project` to retrieve metadata for rendering.
- Monitoring can call `GET {server-origin}/healthz` for liveness.

## backend/package.json

Responsibility
- Declares runtime dependencies used by `server.js` and npm scripts.

Key contents
- Dependencies:
  - `express@^4.21.1`
  - `cors@^2.8.5`
- Scripts:
  - `test`: placeholder that prints an error about no tests specified. There is no `start` script; run the server via `node backend/server.js` or add a start script.
- `main`: `index.js` (unused; `server.js` is the entrypoint actually used by the repository).

## API: GET /api/project

- Method: GET
- Full path: `/api/project`
- Auth: None
- Inputs: No path params, query params, or body
- Success response:
  - Status: 200
  - Body (JSON):
    {
      studentName: "Smith, John",
      projectName: "Weather App",
      projectUrl: "http://10.0.0.1:3000/",
      projectDescription: "This application provides real-time weather updates for any location worldwide."
    }
- Error responses: None explicitly implemented

## API: GET /healthz

- Method: GET
- Full path: `/healthz`
- Auth: None
- Inputs: None
- Success response:
  - Status: 200
  - Body (text): `OK`
- Error responses: None explicitly implemented

## Integration with the frontend

- The frontend component documented in `moxie-docs/get-started/backend-readme.md` fetches `GET ${config.backendUrl}/api/project` on mount and renders the returned fields: `projectName`, `studentName`, `projectDescription`, `projectUrl`.
- CORS is permissive (`app.use(cors())`), allowing the CRA dev server on port 3000 to access this backend on port 5000 during local development.

## Gotchas

- CORS openness: `cors()` without options allows all origins and methods. If you later introduce authentication cookies or want to restrict origins, you must configure `cors` accordingly (e.g., `origin`, `methods`, `credentials`) or the browser will block requests.
- Port selection: The server listens on `process.env.PORT || 5000`. In shared dev environments or CI, ensure `PORT` isn’t already taken; otherwise, startup fails.
- Content types: `/api/project` uses `res.json(...)` (sets `application/json`). `/healthz` uses `res.send('OK')` (text). If uptime tooling expects JSON, switch to `res.type('application/json').send(JSON.stringify({ status: 'ok' }))` or similar.
- No auth or validation: Both routes are public. Do not return sensitive data until you add authn/z and adjust CORS.
- Missing start script: Some tooling expects `npm start`. Either add `"start": "node server.js"` under `backend/package.json` or run `node backend/server.js` directly.