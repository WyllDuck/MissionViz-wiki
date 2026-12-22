# MissionViz Developer Guide

Welcome to the **MissionViz** Developer Guide. This document provides a comprehensive technical overview of the codebase architecture, data models, server APIs, frontend ES modules, and testing/CI pipelines.

---

## 1. Repository Layout & Architecture

MissionViz is structured as a Python FastAPI backend paired with a vanilla ES module frontend (requiring no build step or bundler).

```
├── Dockerfile / docker-compose.yml   # python:3.14-slim + vendored Cesium 1.148.1 / Chart.js 4.6.3
├── requirements.txt                  # pinned: fastapi, uvicorn, numpy, rosbags, lz4, httpx, pytest
├── AGENTS.md                         # agent workflow & compressed context
├── .github/workflows/ci.yml         # pytest matrix + node unit tests + JS syntax check + image build
├── missionviz_msgs/                 # ROS1 message package: msg/*.msg, types.py, rosbag.py, bagio.py
├── data/recordings/*.bag             # Reference ROS1 .bag recordings (single source of truth)
├── app/
│   ├── main.py                       # FastAPI application (routes, static mounting, SSE watcher)
│   ├── bagstore.py                   # rosbags Reader wrapper: catalog + windowed columnar reads
│   ├── encode.py                     # binary wire envelope (uint32 header len + JSON header + raw f8 columns)
│   ├── cache.py                      # LRU cache for parsed windowed series
│   ├── watcher.py                    # background polling watcher (.bag reload + diff + SSE broadcast)
│   └── static/                       # frontend static assets
│       ├── index.html                # application shell
│       ├── style.css                 # CSS variables theme engine (light/night)
│       └── js/                       # ES modules (no build step; package.json {type:module})
│           ├── main.js               # entry/orchestrator (boot + state inspector targets)
│           ├── api.js                # single backend import path (fetchCatalog, loadSeries, etc.)
│           ├── state.js              # shared mutable state + helpers
│           ├── panes.js              # pane grid, split/close, float/dock, drop handling
│           ├── clock.js              # master clock, tick, seek, HUD overlay
│           ├── timebar.js            # bottom timeline, parts/topics rows, search filter
│           ├── settings.js           # inspector property dispatcher
│           ├── tabs.js               # view tabs persistence & YAML export
│           ├── exportpane.js         # per-pane PNG/JPG/CSV/SVG export
│           ├── watch.js              # SSE reload listener & toast notifications
│           └── plotting_tools/       # view tool classes
│               ├── plotting_tool.js  # base PlottingTool class
│               ├── plot2d/plot2d.js  # Chart.js 2D multi-curve tool
│               ├── plot3d/plot3d.js  # 3D canvas scatter/line tool
│               └── mapview/view3d.js # Cesium globe 3D view tool
├── tests/
│   ├── test_api.py                   # pytest API tests (TestClient)
│   ├── test_ui_contract.py           # pytest requirements contract (DOM/CSS hooks, exports)
│   ├── colormap.test.mjs             # node unit tests for colormaps
│   ├── buildings.test.mjs            # node unit tests for Overpass OSM parser
│   └── frontend_units.test.mjs       # node unit tests for timeutil.js, cammath.js, yaml.js
└── docs/                             # full specifications, schema, and wiki
```

---

## 2. Data Model (`schema-v1-bag.md`)

Recordings are stored as **ROS1 v2.0 `.bag` files** using lz4 compression chunks, read and written via the pure-Python `rosbags` library (no ROS installation required).

### Topics Structure
```
/mviz/meta                 missionviz_msgs/RecordingMeta   (latched catalog)
/mviz/events               missionviz_msgs/Event           (one message per mission event)
/mviz/<part>/<topic>        typed series messages
```

### ROS1 Message Mapping (`missionviz_msgs`)
- **Position**: `sensor_msgs/NavSatFix` (latitude, longitude, altitude in degrees/meters).
- **Attitude / TF**: `geometry_msgs/QuaternionStamped` (ROS $(x,y,z,w)$ quaternion order; frontend interprets as $[w,x,y,z]$).
- **Scalars**: `std_msgs/Float64` (supports units, decimation, step interpolation).
- **Text / Constants**: `std_msgs/String` (text logs, constant attributes).

### Append-Style Builder (`missionviz_msgs/rosbag.py`)
Producers and notebooks construct bags using the `Rosbag` context manager, which appends messages incrementally and materializes the file atomically (`tmp` file + `os.replace`):
```python
from missionviz_msgs import Rosbag

with Rosbag("data/recordings/mission.bag", epoch="2026-01-01T00:00:00Z") as bag:
    bag.append("/mviz/meta", t=0.0, latching=True, msg_type="missionviz_msgs/RecordingMeta", fields={...})
    bag.append_series("/mviz/vehicle/speed", "std_msgs/Float64", t=timestamps, v=values)
```

---

## 3. Server API Reference (`app/main.py`)

| Endpoint | Method | Description |
|---|---|---|
| `GET /api/recording` | GET | Returns the typed topic catalog (JSON, parts/topics/segments/events without series). |
| `GET /api/meta` | GET | Returns summary metadata (name, epoch, duration_s, bag file name, counts). |
| `GET /api/topics/<path>?t0&t1&max_points` | GET | Windowed series reader (`rostopic echo` equivalent). Returns a **binary envelope**: `uint32 LE header length + JSON header + raw LE f8 column buffers`. Cached via LRU with ETag and immutable Cache-Control. |
| `POST /api/recording?filename=x.bag` | POST | Uploads a raw `.bag` file in the request body, swapping the active recording in memory. |
| `POST /api/reload` | GET/POST | Forces a re-read of the active `.bag` from disk, returning a diff (added/removed topics, time range changes). |
| `GET /api/watch` | GET | Server-Sent Events (SSE) stream (`event: bag`); pushes diffs when the underlying `.bag` file changes on disk (polled by `app/watcher.py`). |
| `GET /api/recording/bag` | GET | Downloads the current active `.bag` file. |

---

## 4. Frontend Architecture

The frontend is built using native **ES Modules** (`type="module"`), organized into modular operational domains.

- **`state.js`**: Holds the central reactive `state` object (recording catalog, active panes, selection sets, time windows, pinned items, theme, and user preferences stored in `localStorage`).
- **`api.js`**: The **sole backend import path**. All HTTP requests (`fetchCatalog`, `loadSeries`, `reloadBag`, `uploadBag`, `watchBag`) are encapsulated here. Contract-tested by `test_ui_contract.py`.
- **`panes.js`**: Manages the multi-viewport grid layout, split/close actions, floating/docking (`#float-layer`), and drag-and-drop topic drops (`application/x-mviz-topics`).
- **`plotting_tools/`**: Base class `PlottingTool` (`plotting_tool.js`) defines common view options (export, selection modes, event overlays). Subclasses implement specific tools:
  - `Plot2DTool` (`plot2d/plot2d.js`): Chart.js multi-curve plots with dual axis support and cursor plugins.
  - `Plot3DTool` (`plot3d/plot3d.js`): Custom canvas 3D scatter/line plotter.
  - `MapViewTool` (`mapview/view3d.js`): Cesium globe manager handling entity models, tracks, camera modes, and OSM/Overpass buildings.

---

## 5. Testing & CI Pipeline

Quality assurance is enforced automatically on every push via `.github/workflows/ci.yml`.

### Test Suites
1. **Pytest Suite (`tests/`)**:
   - `tests/test_api.py`: FastAPI TestClient validation for catalog loading, windowed binary series decimation, ETag caching, bag uploads, and reloads.
   - `tests/test_ui_contract.py`: Requirements verification testing DOM hooks, CSS classes, module exports, and packaging contracts.
2. **Node Unit Tests (`tests/*.test.mjs`)**:
   - `tests/colormap.test.mjs`: Validates ParaView lookup tables and value mapping.
   - `tests/buildings.test.mjs`: Tests Overpass OSM building query formatting, XML error detection, and polygon parsing.
   - `tests/frontend_units.test.mjs`: Tests pure ES modules (`timeutil.js`, `cammath.js`, `yaml.js`) without DOM dependencies.
3. **ES Module Syntax Check**:
   - Runs `node --check` recursively across all `app/static/js/**/*.js` files to catch syntax or import errors instantly.

### Running Tests Locally
```bash
# Run Python pytest suite
pytest -q

# Run Node unit tests
node tests/colormap.test.mjs
node tests/buildings.test.mjs
node tests/frontend_units.test.mjs

# Run ES module syntax check
find app/static/js -name '*.js' | while read f; do node --check "$f"; done
```

---
