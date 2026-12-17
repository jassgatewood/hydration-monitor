# Hydration Monitor

A weight-based water intake monitor for pets, built to catch changes in hydration before clinical signs appear.

## Status

Version 1 complete (school project). Revamp in development.

## Why it matters

Changes in water intake are an early sign of heart disease, diabetes mellitus, Cushing's disease, and Addison's disease. Owners often notice these changes days late.

## How it works

```
load cell under the bowl → ESP32 detects drink and refill events → HTTPS API → MongoDB → live dashboard
```

The dashboard shows intake in ml/kg/hr, the unit used in veterinary clinics.

## What's new in the revamp

- Fewer false drinks, from an enclosed fixture and firmware filtering
- A spill tray
- Per-dog tracking with battery-free RFID collar tags
- A live, pump-style dashboard
- Alerts for no intake in 12+ hours and for an empty bowl
- A secure backend: a token for writes and a read-only dashboard

## Project map

- **This repo:** firmware, hardware, docs, and version 1
- **Backend API:** private repo, hosted on Render
- **Dashboard and project page:** [jassgatewood.com](https://jassgatewood.com)

## Repo layout

```
hydration-monitor/
├── README.md
├── .gitignore
├── docs/                 data contract
├── firmware/             revamp ESP32 firmware
├── hardware/             revamp hardware designs
└── v1/                   version 1 (school project)
    ├── backend/          Flask API
    ├── frontend/         version 1 dashboard
    ├── firmware/
    │   └── hydration_monitor/   Arduino sketch
    ├── hardware/         version 1 diagrams (PDF)
    ├── specs/
    ├── Dockerfile
    ├── docker-compose.yml
    └── start.py
```

## Roadmap

1. **Phase 1:** dashboard (done, sample data)
2. **Phase 2:** live single bowl
3. **Phase 3:** hardware revamp
4. **Phase 4:** per-dog tracking
5. **Phase 5:** later work (screen, adjustable settings, trends, stand)

## Author

Jass Gatewood, B.S.E.C.E., CVT · [jassgatewood.com](https://jassgatewood.com)
