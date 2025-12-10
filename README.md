# Workflow Engine (Level 1)

A lightweight, embeddable workflow engine built with FastAPI and SQLModel. The project provides a simple graph-based execution model where nodes call registered tools (sync or async), state is passed and merged between nodes, and runs/logs are persisted to a database (SQLite by default).

**Key Features**
- Graph creation and validation with reachability checks.
- Asynchronous run execution with a simple scheduler (background tasks via asyncio).
- Tools registry for registering node functions (sync or async).
- Persistent storage of graphs and runs via `sqlmodel` (default: SQLite).
- WebSocket endpoint to stream run logs in realtime.
- Demo endpoints to create/run a sample data-quality graph (note: the demo graph builder file is currently a placeholder).

**Status**: Prototype / Level 1

**Table of Contents**
- Project overview
- Requirements
- Installation
- Running the app
- API endpoints
- Project structure
- Example: demo data-quality flow
- Next steps / Improvements

## Requirements
- Python 3.9+ (project uses `pydantic` / `sqlmodel` features — Python 3.9+ recommended)
- See `requirements.txt` for exact package versions. Typical dependencies:
  - `fastapi`
  - `uvicorn`
  - `sqlmodel`
  - `pydantic`

## Installation
1. Create and activate a virtual environment (recommended):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. (Optional) Set a custom database via `DATABASE_URL` env var, e.g. for Postgres:

```powershell
$env:DATABASE_URL = "postgresql://user:pass@localhost:5432/mydb"
```

## Running the app
Start the FastAPI server with `uvicorn`:

```powershell
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Open the interactive API docs at `http://localhost:8000/docs`.

## API Endpoints (summary)
- `POST /graph/create` — create a graph from a JSON definition (returns `graph_id`).
- `POST /graph/run` — start a run of a saved graph (returns `run_id`).
- `GET /graph/state/{run_id}` — fetch current run state, logs, and metrics.
- `GET /graphs` — list saved graphs.
- `POST /demo/create_data_quality` — create a demo data-quality graph (helper in `app.workflows`).
- `POST /demo/run_data_quality` — create and start a demo run with sample rows.
- `GET /ws/logs/{run_id}` (WebSocket) — stream logs for a run in realtime.

Refer to `app/main.py` for request/response data shapes.

## Project Structure
- `app/` — main Python package with application code
  - `main.py` — FastAPI app, endpoints and startup logic
  - `db.py` — ORM models and persistence helpers (uses `sqlmodel`)
  - `engine/` — core execution engine
    - `graph.py` — graph validation, run orchestration, caching and persistence
    - `node.py` — `NodeDef` model (node name, function, meta)
    - `state.py` — `RunModel`, `StateModel`, and `RunStatus` enum
  - `registry/` — tools registry where node functions are registered
    - `tools.py` — example tools used for data-quality demo (e.g. `profile_data`, `identify_anomalies`, `apply_rules`)
  - `utils/` — utility modules
    - `broadcaster.py` — tiny pub/sub used to stream logs to websocket subscribers
  - `workflows/` — workflow graph builders (demo graph builders)
    - `data_quality.py` — (currently empty) expected to contain `build_data_quality_graph`
- `requirements.txt` — Python dependencies

## How the engine works (high level)
- Graphs are plain dicts describing `nodes`, `edges`, `start_node`, and optional `max_visits`.
- Each node references a tool by name (string). Tools are registered in `app/registry/tools.py` using the `@register(name)` decorator.
- When a run starts, the engine executes nodes in order, merging returned dicts into the run state, emitting logs, and persisting progress to the DB.
- Conditional edges support simple operators (`==`, `!=`, `>`, `<`, `>=`, `<=`) on dotted state keys.

## Example (demo flow)
- Tools used in the demo are defined in `app/registry/tools.py`:
  - `profile_data`, `identify_anomalies`, `generate_rules`, `apply_rules`, `mutate_for_demo`.
- `main.py` exposes helper demo endpoints: `demo_create_data_quality` and `demo_run_data_quality`.
- Note: `app/workflows/data_quality.py` is currently empty; to enable the full demo create a `build_data_quality_graph(threshold, required_fields)` function that returns a graph definition using the tool names above.

## Running a demo (manual)
1. Start the server.
2. Use the demo endpoints in the API docs or call them directly with `curl` / `httpie` to create and run the sample graph. Example using Python requests:

```python
import requests

# create demo graph
r = requests.post('http://localhost:8000/demo/create_data_quality')
gid = r.json()['graph_id']

# run demo graph
r = requests.post('http://localhost:8000/demo/run_data_quality')
run_id = r.json()['run_id']

print('Run ID:', run_id)
```

Use the websocket endpoint to stream logs: `ws://localhost:8000/ws/logs/{run_id}`.





