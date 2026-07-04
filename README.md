# INTELLIPARK DSS
### Parking Violation Intelligence & Enforcement Command Platform
**Bengaluru Traffic Police — Hackathon MVP**

---

## Overview

IntelliPark DSS is a full-stack decision support system that detects parking violation hotspots, predicts future hotspots using ML (85.72% accuracy), quantifies risk, and helps supervisors prioritise enforcement.

```
Historical Violations → Hotspot Prediction → Risk Scoring → Enforcement Prioritisation → Patrol Assignment
```

---

## Quick Start

### Prerequisites

- Python 3.9+
- Node.js 18+

### Run (Mac / Linux)

```bash
chmod +x start.sh
./start.sh
```

### Run (Windows)

```
Double-click start.bat
```

### Manual Start

**Backend:**
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

Open: http://localhost:3000
Login: `admin` / `admin123`

---

## Tech Stack

| Layer      | Technology                      |
|------------|---------------------------------|
| Frontend   | Next.js 14, TypeScript, Tailwind CSS |
| Maps       | React Leaflet, OpenStreetMap    |
| Charts     | Recharts                        |
| Backend    | FastAPI (Python) + Azure deployment |
| Auth       | JWT                             |
| Distance   | Haversine formula + bidiectional A* |

---

## Features

| Page                  | Path                       | Purpose                              |
|-----------------------|----------------------------|--------------------------------------|
| Login                 | `/login`                   | Officer authentication               |
| Command Overview      | `/dashboard`               | KPI cards, summary table, risk chart |
| Hotspot Prediction    | `/dashboard/hotspots`      | All predicted hotspots with risk     |
| Heatmap               | `/dashboard/heatmap`       | Spatial map of Bengaluru hotspots    |
| Enforcement Ranking   | `/dashboard/enforcement`   | Priority-ordered enforcement list    |
| Patrol Assignments    | `/dashboard/patrol`        | Nearest-unit recommendations         |

---



## Officer Field App

A companion React Native (Expo) app lives in `officer-app/`. Patrol
officers log in, share live GPS location over WebSocket, and receive
real-time assignment pushes when a supervisor assigns them to a
hotspot from the dashboard.

### How dashboard and officer app coordinate

1. Officer app opens a WebSocket to `/ws/officer/{officer_id}` on login
   and streams GPS updates every ~12 seconds.
2. Dashboard opens a WebSocket to `/ws/dashboard` and receives those
   location updates live, shown in the Officer Roster on the Patrol
   Assignments page.
3. Clicking "Assign Nearest Unit" calls `POST /assignments/create`,
   which runs Bidirectional A* (see `backend/routing.py`) from every
   available officer's last known location to the hotspot, picks the
   shortest road-distance route, and pushes the assignment directly
   to that officer's phone over their WebSocket connection.
4. The officer accepts or declines in the app. Accepting updates their
   status to "On Patrol" everywhere, including the dashboard, in
   real time.
5. All assignment data is stored in SQLite (`backend/data/intellipark.db`)
   with a full audit trail in `assignment_log`.

