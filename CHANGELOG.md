# Changelog

All notable changes to this project will be documented in this file.

## [3.1.0] - 2026-12-24

### Added
- Network Visualiser (`ctch3ng/digitalisation-visualiser`): a standalone web page for learning computer networking concepts, at http://localhost:18080. Written in JavaScript with the help of Grok (xAI).

## [3.0.0] - 2026-12-21

### ⚠️ BREAKING CHANGES
- Host ports changed (standard port + 10000), PostgreSQL 16 → 18, Node-RED 4 → 5. Version 2.x stays available on the `v2` branch.

### Changed
- Host ports are now the standard port + 10000 (Node-RED 11880, Grafana 13000, PostgreSQL 15432, MQTT 11883); OpenPLC stays on 8443. Ports between containers are unchanged.
- Documented `docker compose up -d --pull always` as the one command to update every image to its newest version.
- Grafana image changed from `grafana/grafana-oss` (no longer updated) to `grafana/grafana`.
- Mosquitto pinned to `eclipse-mosquitto:2` (newest 2.x).
- PostgreSQL upgraded from 16 to 18 (`timescale/timescaledb-ha:pg18`). Existing PostgreSQL 16 data is not carried over.
- Node-RED upgraded from 4.x on Node.js 22 to 5.x on Node.js 24 (`nodered/node-red:5`). Palette modules with native code installed under the old version need `npm rebuild` (see README).
- Removed the unused `postgres-16-data/` and `openplc-runtime-data/` folders.
- Compose project name fixed to `digitalisation-aio-package`, so container names no longer depend on the folder name.

### Fixed
- PostgreSQL data was not being saved to `postgres-16-data/` (wrong path for the timescaledb-ha image). It now uses the Docker volume `postgres-18-data`, which survives image updates.
- OpenPLC Runtime on macOS: runtime folder is now in-memory (tmpfs) instead of a bind mount.

### Removed
- Unused Mosquitto port 9001 mapping (no WebSockets listener was configured).

## [2.0.0] - 2026-01-15

### ⚠️ BREAKING CHANGES
- **OpenPLC Runtime upgraded from v3 to v4**
  - Runtime is now headless (no web interface)
  - Requires OpenPLC Editor v4 desktop application for control
  - Port changed from 8080 to 8443 (HTTPS)
  - Programs must be uploaded via Editor, not web browser

### Added
- OpenPLC Runtime v4 with REST API interface
- JWT-based authentication for enhanced security
- WebSocket debug interface for real-time monitoring
- Support for OpenPLC Editor v4 integration
- TLS/HTTPS on port 8443

### Changed
- OpenPLC Runtime port: 8080 → 8443
- Control method: Web UI → OpenPLC Editor desktop app
- Authentication: Web form → JWT tokens

### Removed
- OpenPLC Runtime web interface at :8080
- Direct browser-based program upload

---

## [1.0.0] - 2026-01-15

### Initial Release
- Node-RED for workflow automation
- PostgreSQL for time-series data
- Mosquitto MQTT broker
- Grafana for visualization
- OpenPLC Runtime v3 with web interface
- Pre-configured demo flows and dashboards
