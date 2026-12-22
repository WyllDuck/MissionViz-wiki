# MissionViz User Guide

Welcome to the **MissionViz** User Guide. MissionViz is an open-source post-processing and analysis workbench for Earth-vehicle recordings (launch vehicles, spacecraft, drones, and rovers). It bridges raw telemetry data files with an interactive web-based visualization console featuring a 3D Cesium globe, linked 2D/3D multi-curve plots, a part/topic hierarchical timeline, and comprehensive event telemetry.

---

## 1. Introduction to MissionViz

MissionViz is designed strictly for **post-processing analysis** — it does not perform simulations, live streaming, or spacecraft control. Instead, it follows a clean architecture:
$$\text{One Data File (.bag)} \longrightarrow \text{FastAPI Server} \longrightarrow \text{Webapp Console}$$

Key design highlights:
- **Zero Configuration & Self-Contained**: The Docker image vendors CesiumJS and Chart.js, enabling fully offline-capable operation without external CDN calls or Cesium Ion tokens.
- **Synchronized Master Clock**: Scrubbing, playing, or selecting a time window instantly synchronizes the 3D globe, plots, timeline cursor, and active vehicle orientations.
- **Professional Engineering UI**: Light theme by default (with a persistent dark mode toggle), clean flat panels, 1 px borders, blue primary action accents, a slim topbar, and a minimizable sidebar.

---

## 2. Getting Started & Running MissionViz

### Running via Container (Docker / Podman)
The easiest way to run MissionViz is via container. It is self-contained and requires no API tokens or external internet access at runtime.

```bash
# Using Docker Compose
docker compose up --build

# Or using plain Docker / rootless Podman
podman build -t missionviz-mvp .
podman run -d --name missionviz -p 8000:8000 localhost/missionviz-mvp
```
Once running, open your browser at `http://127.0.0.1:8000`.

### Running Locally (Python Development)
If you prefer running the development server locally:

```bash
# 1. Create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Regenerate demo recording bag data
python scripts/make_bag.py

# 4. Start the FastAPI development server
uvicorn app.main:app --port 8000 --reload
```
Open `http://127.0.0.1:8000` in your browser. *(Note: Without vendored assets, `index.html` falls back to CDN CDNs on first load).*

---

## 3. The Earth / 3D Globe View (`MapViewTool`)

The 3D globe pane renders the planet and vehicle missions using **CesiumJS** (backed by an offline-capable ellipsoid and open imagery providers).

### Base Maps & Imagery
- **OpenStreetMap (OSM)**: Token-free default tile provider (`OpenStreetMapImageryProvider`) when online.
- **Satellite Imagery**: Esri World Imagery tiles (`UrlTemplateImageryProvider`) for high-resolution aerial context.
- **Bare Ellipsoid**: Clean plain globe fallback for offline or stripped operational environments.
- **Toggles**: Easily switch between base styles using segmented pills in the right-side Display settings or View menu.
- **Terrain Elevation**: Optional ArcGIS World Elevation terrain layer with depth testing and water mask.
- **Graticule**: Toggle latitude/longitude grid lines over the globe.

### KSP-Style Camera Modes (`applyCamera`)
MissionViz provides advanced camera tracking modes inspired by aerospace flight simulators:
1. **Follow (`follow`)**: Orbit tracking (`viewer.trackedEntity = followEnt`). Camera follows the selected part's position while allowing orbital rotation.
2. **Frame (`frame` / `FRM`)**: Rigidly locked to the target part's local ENU (East-North-Up) reference frame.
3. **Attach (`attach` / `ATC`)**: Rigidly locked to the target part's **body frame** (`ENU ∘ TF quaternion`), meaning the camera rotates dynamically with the vehicle's attitude (pitch-over, roll, tumble).
4. **Frozen (`frozen` / `FRZ`)**: Freezes camera motion relative to the world or reference frame.
5. **Look-At & Rotation Helpers**: Independent `camLookAt` (position stays on anchor, orientation points at a second object) and `camRot` (fixed heading/pitch/roll relative to view direction).
6. **Lifetime Clamping**: Camera tracking automatically clamps time values to the topic's active `[t_start, t_end]`, allowing you to follow a spent booster or separated stage even after it has stopped emitting telemetry.

### Visual Elements on Globe
- **Models**: Cylinder-and-cone parameterized 3D vehicle models (scaled $\times 100$, oriented precisely via TF quaternions). Supports specialized geometries: rocket booster stages, fairings, kick stages, satellites with solar panels, and control center buildings.
- **Trajectories & Traces**: Color-coded polyline tracks with data point markers. Selecting a time period on the timeline filters globe track positions to exact time bounds (`[t0, t1]`).
- **Orientation TF Axes**: Red ($X$), Green ($Y$), and Blue ($Z$) vector arrows illustrating body axes derived from ROS QuaternionStamped orientation topics.
- **NED Widget**: A bottom-left widget displaying North-East-Down orientation relative to the camera view matrix. Clicking the widget cycles coordinate frames (`NED`, `ENU`, `ECEF`).
- **Info Layers**: Optional tinted atmospheric shell overlays driven by global meteorological/environmental topics (sun terminator, humidity, wind, pressure, temperature).

---

## 4. 2D Multi-Curve Plots (`Plot2DTool`)

Plot 2D panes powered by **Chart.js** allow deep inspection of scalar telemetry over time.

- **Multi-Curve Support**: Drop multiple numeric topics onto the same plot pane to overlay curves on a shared time axis.
- **Dual Y-Axis (`y1`)**: When curves have conflicting units (e.g., Altitude in meters vs. Velocity in m/s), automatic scaling places the second unit on a dedicated right-hand $Y$-axis (`y1`). Right-clicking a curve lets you remove it or move it between axes.
- **Rubber-Band Time Selection & Cursor**: Dragging across the plot or timeline selects a precise time window (`state.timeSel`). A red vertical cursor line and data-point rings (`pointRadius: 2.5`) highlight the exact value at the current playhead time. Clicking anywhere on the plot seeks the master clock.
- **ParaView-Style Colormaps**: Color data points and curves using scientific lookup tables (Rainbow, Grayscale, Heat, Coolwarm, Viridis, Magma) with auto or fixed data ranges.
- **Events & Segment Overlays**: Toggle vertical event marker lines and segmented background shading directly inside the plot area.

---

## 5. 3D Plots (`Plot3DTool`)

MissionViz features a custom canvas-rendered 3D scatter and line plotting tool (`Plot3DTool`) modeled after matplotlib.

- **Drop-Order Axes**: Dropping **3 numeric topics** onto a pane in specific order automatically converts it into a 3D plot where:
  - Axis 1 (X/Green) = First dropped topic
  - Axis 2 (Y/Blue) = Second dropped topic
  - Axis 3 (Z/Red) = Third dropped topic
- **Controls & Interaction**: Drag to rotate the 3D perspective, scroll to zoom in/out, and right-click to remove an axis.
- **Validation**: Non-numeric topics (text, binary $0/1$ flags) are automatically rejected with a helpful toast hint.
- **Current-Time Marker & Event Labels**: A glowing red ring highlights the vehicle's 3D coordinate at the current master clock time, accompanied by colored event name labels.

---

## 6. Timeline & Timebar (`timebar.js`)

The bottom timeline is the central hub for mission time management, parts navigation, and topic selection.

- **Sticky Rows & Compact Mode**: Time, segment, and event rows remain sticky at the top while scrolling through the parts/topics tree. Clicking the minimize arrow (`▾/▴` or View menu) collapses the tree into a clean compact mode, freeing vertical space for viewports.
- **Segments & Event Sublevels**:
  - **Segments**: Stacked interval lanes representing mission phases (booster burn, MECO, staging, separation, cruise). Clicking a segment selects its time period; double-clicking focuses the view window on it.
  - **Events**: Organized into sublevels by event `kind`. Features **8 distinct SVG shapes** and customizable color pickers. Collapsed modes show the top 4 sublevels. Overlapping event names automatically fade on collision and expand on hover.
- **Excel-Style Multi-Topic Selection**:
  - Each topic row features a circle indicator (`.tsel`) on the far left.
  - **Circle click**: Toggles topic in/out of selection.
  - **Row click**: Selects exclusively.
  - **Ctrl/Cmd + Click**: Adds/removes individual topics.
  - **Shift + Click**: Selects a range from the anchor topic.
  - **X/Y Counter**: The TIME row displays an active selection counter (`#tl-selcount`).
- **Drag-and-Drop Drop Actions**: Dragging a multi-topic selection onto an empty view pane automatically triggers smart layout rules:
  - 1 topic $\rightarrow$ Plotted against time.
  - 2 topics $\rightarrow$ X-vs-Y phase plot (`pane.mode = "xy"`).
  - 3 topics $\rightarrow$ Converted to a 3D plot (`Plot3DTool`).
- **Topic Filter Search Bar**: The TIME row label acts as a live search filter (`#tl-search`, `mviz-search`) matching part IDs, labels, and topic paths instantly.
- **Playhead & Skip Controls**:
  - The red playhead carries a time pill (`#ph-time`, `T+…s`) clamped inside the lane.
  - **Skip buttons** (`⏮`/`⏭`) in the top bar adjacent to Play jump instantly to the previous/next event or segment boundary.
  - **Auto-centering**: The time window automatically tracks the playhead during playback.

---

## 7. Inspector & Side Panel

The right-side panel (`#sidebar`) houses metadata, search tools, pinned live variables, and context-sensitive editable properties.

- **Pinned Live Values (`mviz-pins`)**: Pin critical telemetry topics to keep them visible at a glance with real-time updating values during scrubbing or playback.
- **Editable Part & Topic Properties (`mviz-props`)**: Click any part or topic in the timeline to open its editable properties in the inspector (custom display colors, unit strings, visibility flags, trace toggles, and data decimation limits).
- **View Tab Management (`mviz-tabs`)**:
  - Create, rename, and color-code multiple independent view tabs in the bottom tab bar.
  - Switch between layouts instantly.
  - Export view configurations to YAML format.

---

## 8. Export & Watch Mode

- **Multi-Format Export**:
  - **View Panes**: Export any 3D globe or plot view to PNG or JPG (with automatic white canvas compositing).
  - **2D/3D Plots**: Export underlying data series to CSV or vector SVG graphics.
  - **View Config**: Export full workspace layouts to YAML (`tabs:` schema).
- **Automated Disk Reloading (`/api/watch` & `POST /api/reload`)**:
  - MissionViz monitors the active `.bag` file on disk via an asynchronous background watcher (`app/watcher.py`).
  - When a notebook or simulation script updates the `.bag` file (written atomically via `os.replace`), the server broadcasts an SSE notification (`GET /api/watch`).
  - With the **Auto** refresh toggle enabled, the webapp updates **in place** instantly (displaying a diff toast showing added/removed topics and time range changes) — preserving your zoom windows, pane layouts, themes, and selections without requiring a manual browser reload.

---

## 9. System Images & UI Screenshots

Below are reference descriptions and markdown placeholders for the primary MissionViz interface views:

* **Figure 1: Main Application Console Overview**
  ```markdown
  ![MissionViz Main Console](images/ui-overview.png)
  ```
  *Description*: The main workstation interface showing the slim topbar (File, Edit, View, Settings, Help menus alongside transport controls, rate selector, and time readout), the 3D Cesium globe viewport with OpenStreetMap tiles and vehicle trajectory tracks, the bottom timeline with segments and event sublevels, and the minimizable right-side inspector panel.

* **Figure 2: Multi-Curve 2D Plot & Dual Axis**
  ```markdown
  ![2D Plot Pane](images/ui-plot2d.png)
  ```
  *Description*: A Chart.js 2D plot pane displaying multiple vehicle telemetry curves with dual $Y$-axes (`y1` right axis for distinct units), current-time point markers, and rubber-band time selection shading.

* **Figure 3: Timeline & Event Sublevels**
  ```markdown
  ![Timeline and Events](images/ui-timeline.png)
  ```
  *Description*: The bottom timeline showing sticky time rows, segment lanes, event markers rendered with custom SVG shapes and color pickers, and part/topic trees with data-point dot density indicators.

* **Figure 4: 3D Plot & Globe Follow Mode**
  ```markdown
  ![3D Plot and Globe View](images/ui-plot3d-globe.png)
  ```
  *Description*: A custom canvas 3D scatter plot alongside a 3D globe view in body-frame attach mode (`ATC`), demonstrating vehicle orientation TF axes and NED navigation widgets.

---
