# ZNode

Real-time industrial machine telemetry monitoring, anomaly detection, incident lifecycle management, energy loss estimation, and Scope 2 carbon emissions tracking with a 2D/3D React dashboard and Python telemetry simulator.

## Overview

ZNode ingests machine telemetry over HTTP, validates payloads against machine-specific operating rules, detects power/thermal anomalies against rolling baselines, tracks incidents through acknowledgment and fix verification, computes financial loss and carbon emissions, persists state in SQLite, and streams batched updates to the frontend over Socket.IO.

### Monitored Machines (`config/machines.js`)

| ID | Type | Energy Source | Allowed Operating States |
|----|------|---------------|--------------------------|
| `M1` | `CNC` | `ELECTRIC` | `IDLE`, `ACTIVE_CUTTING`, `SETUP`, `MAINTENANCE`, `COOLDOWN` |
| `M2` | `FURNACE` | `DIESEL` | `IDLE`, `ACTIVE_BURN`, `SETUP`, `MAINTENANCE`, `COOLDOWN` |
| `M3` | `KILN` | `COAL` | `IDLE`, `ACTIVE_BURN`, `SETUP`, `MAINTENANCE`, `COOLDOWN` |

## Project Structure

```text
├── config/             # Machine registry and productive state definitions
├── controllers/        # Express handlers for telemetry and incidents
├── db/                 # SQLite persistence and startup bootstrap (better-sqlite3)
├── engine/             # Baseline store, anomaly, incident, metrics, and carbon engines
├── frontend/           # Vite + React + Three.js (@react-three/fiber) dashboard
├── middleware/         # Joi request validation middleware
├── schema/             # Telemetry Phase 1 Joi and JSON schemas
├── services/           # Pipeline orchestrator, Socket.IO broadcaster, runtime context
├── simulator/          # Python telemetry simulator with degradation/failure schedules
├── tests/              # Jest unit and integration test suites
└── server.js           # Express + Socket.IO entry point
```

## Prerequisites

- **Node.js** and **npm**
- **Python 3** and `pip` (optional, for running the telemetry simulator)

## Getting Started

### 1. Backend Server

```bash
npm install
cp .env.example .env
npm start
```

The backend runs on `http://localhost:3000` by default (configurable via `PORT` in `.env`, with `DB_PATH` defaulting to `znode.db` and `DEMO_MODE=true` available for shorter settling/verification windows).

### 2. Frontend Dashboard

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

The Vite dev server runs on `http://localhost:5173` and connects to `VITE_BACKEND_URL` (`http://localhost:3000` by default).

The dashboard includes:
- **Today**: 2D/3D interactive factory floor view, KPI tiles, live activity feed, and machine details panel
- **Analytics**: Energy consumption and baseline analytics
- **Savings**: Carbon emissions tracking and "What-If" energy-mix scenario explorer (`grid_mix`, `solar_heavy`, `full_renewable`, `diesel_backup`)

### 3. Telemetry Simulator

```bash
cd simulator
pip install -r requirements.txt
python simulator.py
```

The simulator posts readings every 2 seconds to `http://localhost:3000/api/telemetry` and transitions `M2` through a degrading scenario (`t=60s` to `180s`) and `M3` through a failing scenario (`t=120s` to `240s`).

## API & Real-Time Events

### HTTP Endpoints

- `GET /health` — Service health and uptime
- `POST /api/telemetry` — Ingest a machine telemetry reading (`machine_id`, `type`, `operating_state`, `kw`, `temp`, `production_rate`, `units_produced`, `defects`, `timestamp`)
- `GET /api/machines/snapshot` — Current snapshot of baselines, active incidents, and metrics for all machines
- `POST /api/incidents/:machine_id/acknowledge` — Acknowledge an active incident
- `POST /api/incidents/:machine_id/claim-fixed` — Mark an active incident as fixed to enter verification

### Socket.IO Events

- `snapshot` — Emitted to newly connected clients with the current state of all machines
- `machine-update` — Batched updates emitted every 500ms containing anomaly status, incident state, financial loss metrics, carbon rate, and lifecycle events

## Testing

Run the Jest unit and integration test suite from the repository root:

```bash
npm test
```
