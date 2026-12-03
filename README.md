# PyroSentinel GIS

**UI Prototype** for thermal monitoring and spatial industrial fire hazard awareness in Hyderabad, created while exploring **Smart India Hackathon (SIH) 2026 — Problem Statement 26162**.

> **Note:** This repository is a standalone single-page frontend UI prototype (`index.html`) demonstrating map visualization and inspector interactions; it is not a production telemetry backend.

---

## Overview

PyroSentinel GIS renders interactive OpenStreetMap layers and Hyderabad industrial zone polygons alongside simulated thermal hotspot inspection controls in the browser.

---

## Implemented Prototype Features

- **Interactive Map (`Leaflet.js`)** — Centered on Hyderabad (`17.3850° N, 78.4867° E`) with OpenStreetMap tiles and industrial zone overlays (Patancheru, Cherlapally, Sanathnagar/Jeedimetla).
- **Heat & Zone Legend** — Categorizes hotspots into critical industrial alerts, routine industrial heat, and non-industrial/agricultural burns.
- **Heat Source Inspector Panel** — Displays coordinates, temperature, confidence, Thermal Anomaly Index (TAI), and spatial zone alignment when clicking map markers.
- **Interactive Controls** — Includes test hotspot injection, NASA FIRMS data fetch trigger, Hyderabad view reset, and simulated alert notification toast.

---

## Technology Stack

- **Markup & Scripting:** HTML5, Vanilla JavaScript
- **Mapping:** Leaflet.js (`1.9.4`) + OpenStreetMap tiles
- **Styling:** Tailwind CSS (CDN)

---

## Usage

Open `index.html` directly in any modern web browser or serve the directory with a local static server.
