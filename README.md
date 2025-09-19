# Olmsted Observatory Remote

Remote control, automation, and monitoring for the Olmsted Observatory. This repository is the home for code and configuration that safely operates the observatory hardware (mount, camera, focuser, filter wheel, roof/dome, weather, power) both locally and over the network.

> Note: The repository is currently empty aside from this README. As code and configs are added, update the sections below to reflect actual structure, commands, and interfaces.

## Features (Planned)

- Remote operations: web/API control for sessions from anywhere
- Safety interlocks: weather, roof/dome, and mount state coordination
- Target scheduling: plan, slew, autofocus, filter changes, sequence
- Imaging pipeline: capture, metadata, calibration queue hooks
- Health monitoring: logs, metrics, and alerting integrations
- Extensible drivers: INDI/ASCOM and vendor SDK support

## Architecture

```
Clients (Browser / CLI / Scripts)
        |  HTTPS/WebSocket/API
Control Service (Server/App)
        |  Drivers/SDKs
Hardware: Mount, Dome/Roof, Camera, Focuser, Filter, Weather, Power
```

- Control Service: orchestrates devices, enforces safety, exposes API/UI
- Device Drivers: thin adapters over INDI/ASCOM or vendor SDKs
- Scheduler: optional daemon for unattended nights
- Storage: local disk or NAS for images/logs; cloud optional

## Repository Layout (TBD)

- `server/` — control server (API/UI)
- `devices/` — device drivers and hardware adapters
- `scheduler/` — autonomous scheduler and scripts
- `config/` — environment, site, and device configuration
- `ops/` — deployment (systemd, Docker, backup), runbooks
- `docs/` — additional documentation, wiring, and diagrams

Update this section when folders are added.

## Requirements (Typical)

- OS: Linux (preferred) or Windows (for ASCOM)
- Runtime: Python 3.11+ or Node.js 20+ (choose per implementation)
- Drivers: INDI (Linux) or ASCOM (Windows) as needed
- Hardware access: USB/serial for devices, network for power/roof

Adjust versions/tools to match the implementation you commit.

## Quick Start (Placeholder)

1) Clone

```bash
git clone https://github.com/BubNugs-Coding/OlmstedObservatoryRemote.git
cd OlmstedObservatoryRemote
```

2) Environment

```bash
# Python example
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt  # when available

# OR Node example
npm install
```

3) Configure

Create a `.env` or config file in `config/` matching your hardware. Example `.env` keys:

```
SITE_LAT=00.0000
SITE_LON=00.0000
SITE_ALT_M=0

MOUNT_PORT=/dev/ttyUSB0
ROOF_CONTROLLER_HOST=192.168.1.50
CAMERA_ID=ZWO-ASI-1234
FOCUSER_ID=EAF-5678
FILTER_WHEEL_ID=EFW-9POS
WEATHER_URL=http://wx.local/api/current

# Server
APP_HOST=0.0.0.0
APP_PORT=8080
```

4) Run

```bash
# Python example
python -m server.app

# Node example
npm run start
```

Replace commands with the actual entry points when added.

## Safety & Operations

- Never open the roof unless weather is safe and mount is parked/clear
- Enforce weather thresholds and fail-safe closures on sensor loss
- Require homing/parking sequences and emergency stop access
- Log all state transitions with timestamps for audit

## Deployment (Example)

- Host: Raspberry Pi 4 or small Linux PC at the observatory
- Network: wired Ethernet preferred; VPN or secure reverse proxy for remote access
- Service: systemd unit or Docker Compose with health checks

Example systemd unit (adjust for your app):

```ini
[Unit]
Description=Olmsted Observatory Remote
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/opt/olmsted
EnvironmentFile=/opt/olmsted/.env
ExecStart=/opt/olmsted/.venv/bin/python -m server.app
Restart=on-failure
RestartSec=5
User=observatory
Group=observatory

[Install]
WantedBy=multi-user.target
```

## Development

- Code style: add lint/format configuration when language is chosen
- Tests: include unit tests for hardware adapters (mocked)
- CI: build, lint, and test on PRs; deploy on tagged releases

## Roadmap / TODO

- Choose implementation language and baseline framework
- Define device abstraction interfaces and safety state machine
- Implement mount + weather + roof minimal loop
- Add imaging control and sequence runner
- Provide web dashboard and API docs

## License

Add a `LICENSE` file to clarify usage. Popular choices: MIT, Apache-2.0.

