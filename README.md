# F1 Live Broadcaster

[![Discussions](https://img.shields.io/github/discussions/isidhartha/f1-live-broadcaster)](https://github.com/isidhartha/f1-live-broadcaster/discussions)

A terminal-driven tool that replays cached Formula 1 telemetry over a WebSocket server, allowing any connected client to consume per-driver position data, leaderboard standings, weather snapshots, race control messages, and lap timing in real time. It ships with an interactive CLI menu for browsing the F1 calendar, downloading sessions, and controlling playback.

**Author:** Ram Sidhartha

---

## Features

- **WebSocket telemetry broadcaster** — serves cached race data to multiple concurrent clients over a configurable host and port (default `ws://127.0.0.1:8765`)
- **Channel-based subscription model** — clients subscribe to specific data streams rather than receiving everything:
  - `telemetry.drivers` — per-driver position, speed, gear, throttle, brake, tyre, DRS, lap number, and pit state for every frame
  - `telemetry.drivers.<DRIVER_CODE>` — single-driver feed (e.g. `telemetry.drivers.VER`)
  - `leaderboard` — ordered standings with gap-to-leader distance in metres
  - `race_control` — time-synchronized FIA race control messages (flags, penalties, safety car, DRS notices)
  - `telemetry.weather` — track temp, air temp, humidity, wind speed, wind direction, and rain state
  - `telemetry.lap` — current leader lap number and elapsed replay seconds
- **Interactive CLI menu** — styled terminal UI built with `questionary` and `rich` for selecting year, race weekend, and session type; shows download status for each session
- **Session downloader** — fetches and caches race data locally; re-download with force-refresh option
- **Replay controls via terminal** — type commands at the `replay>` prompt while the broadcaster runs:
  - `play` / `pause` — start or pause the replay
  - `ff` / `rw` — fast forward or rewind by a configurable number of seconds (default 10 s)
  - `faster` / `slower` — step replay speed up or down by 0.5x
  - `speed <value>` — set an exact replay speed multiplier
  - `restart` — jump back to frame zero
  - `status` — print current frame, lap, timestamp, connections, and speed
  - `quit` — stop the broadcaster
- **Configurable replay speed** — set from the CLI menu before launching; adjustable live from the `replay>` prompt
- **Loop mode** — optionally restart the replay automatically when the last frame is reached (`--loop`)
- **Autoplay mode** — begin playback as soon as a subscriber connects (`--autoplay`)
- **Multi-client support** — each WebSocket connection tracks its own channel subscriptions independently
- **Welcome message on connect** — new clients receive a session summary (total frames, duration, driver codes, available channels) immediately on connection
- **JSON schema validation** — replay files are versioned; incompatible files are rejected with a clear error message
- **Sprint weekend support** — CLI menu correctly identifies and offers Sprint and Sprint Qualifying sessions

---

## Tech Stack

| Library | Purpose |
|---|---|
| `fastf1` | F1 session and telemetry data |
| `pandas` | Data manipulation and schedule parsing |
| `numpy` | Numeric operations on frame payloads |
| `matplotlib` | Available for supplementary plotting |
| `questionary` | Styled interactive CLI prompts |
| `rich` | Terminal formatting, panels, and progress spinners |
| `websockets` | Async WebSocket server (`websockets.asyncio.server`) |

---

## Setup

```bash
pip install -r requirements.txt
python main.py
```

This opens the interactive CLI menu. Navigate to select a year, race weekend, and session. Download the session data, then choose "Play saved data" to start the WebSocket broadcaster.

---

## CLI Usage

```bash
# Interactive menu (default)

[![Discussions](https://img.shields.io/github/discussions/isidhartha/f1-live-broadcaster)](https://github.com/isidhartha/f1-live-broadcaster/discussions)
python main.py

# Run the broadcaster directly against a saved replay file

[![Discussions](https://img.shields.io/github/discussions/isidhartha/f1-live-broadcaster)](https://github.com/isidhartha/f1-live-broadcaster/discussions)
python main.py replay --data-file /path/to/session.json

# Set replay speed to 2x

[![Discussions](https://img.shields.io/github/discussions/isidhartha/f1-live-broadcaster)](https://github.com/isidhartha/f1-live-broadcaster/discussions)
python main.py replay --data-file session.json --speed 2.0

# Loop the replay indefinitely

[![Discussions](https://img.shields.io/github/discussions/isidhartha/f1-live-broadcaster)](https://github.com/isidhartha/f1-live-broadcaster/discussions)
python main.py replay --data-file session.json --loop

# Start playing as soon as a client connects

[![Discussions](https://img.shields.io/github/discussions/isidhartha/f1-live-broadcaster)](https://github.com/isidhartha/f1-live-broadcaster/discussions)
python main.py replay --data-file session.json --autoplay

# Bind to all interfaces on a custom port

[![Discussions](https://img.shields.io/github/discussions/isidhartha/f1-live-broadcaster)](https://github.com/isidhartha/f1-live-broadcaster/discussions)
python main.py replay --data-file session.json --host 0.0.0.0 --port 9000

# Set fast-forward / rewind jump size to 30 seconds

[![Discussions](https://img.shields.io/github/discussions/isidhartha/f1-live-broadcaster)](https://github.com/isidhartha/f1-live-broadcaster/discussions)
python main.py replay --data-file session.json --seek-seconds 30
```

---

## Connecting a WebSocket Client

After the broadcaster starts, connect any WebSocket client to `ws://127.0.0.1:8765`.

On connect you receive a `welcome` message listing all available channels and driver codes. Then subscribe:

```json
{"action": "subscribe", "channels": ["telemetry.drivers", "leaderboard"]}
```

Other supported actions: `unsubscribe`, `list_channels`, `status`.

---

## Code Architecture

```mermaid
flowchart TD
    A([python main.py]) --> B{Command?}
    B -- interactive --> C[run_cli_menu\nopen_pit_wall/cli_menu.py]
    B -- replay ... --> D[TelemetryBroadcaster\nopen_pit_wall/telemetry_broadcaster.py]

    C --> E[Select year / weekend / session]
    E --> F{Session\ndownloaded?}
    F -- no --> G[download_race_session\nopen_pit_wall/data_loader.py]
    G --> H[Cached JSON file\ncomputed_data/]
    F -- yes --> I[Play saved data]
    I --> D

    D --> J[load_replay_session\nValidate JSON schema v2]
    J --> K[asyncio WebSocket server\nws://127.0.0.1:8765]

    K --> L[_run_replay_loop\nframe-by-frame broadcast]
    L --> M{Active\nsubscribers?}
    M -- yes --> N[_broadcast_frame\nper active channel]
    N --> O[telemetry.drivers]
    N --> P[leaderboard]
    N --> Q[telemetry.weather]
    N --> R[telemetry.lap]
    N --> S[race_control]
    N --> T[telemetry.drivers.VER etc.]

    L --> U[Terminal replay> prompt\nplay / pause / ff / rw / speed / restart / quit]
```

---

## Project Structure

```
f1-live-broadcaster/
├── main.py                            # Entry point
├── requirements.txt
└── open_pit_wall/
    ├── __init__.py
    ├── __main__.py
    ├── main.py                        # CLI argument dispatch
    ├── cli_menu.py                    # Interactive terminal menu (questionary + rich)
    ├── telemetry_broadcaster.py       # WebSocket server and replay engine
    ├── data_loader.py                 # Session download and cache management
    └── lib/
        ├── season.py
        ├── time.py
        ├── tyres.py
        └── __init__.py
```

---

## Screenshots

_Screenshots coming soon._

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

## Demo

![Demo](docs/images/demo.gif)

### Desktop View

![Desktop screenshot](docs/images/screenshot_desktop.png)

### Key Feature

![Feature screenshot](docs/images/screenshot_feature.png)

### Mobile View

![Mobile screenshot](docs/images/screenshot_mobile.png)
