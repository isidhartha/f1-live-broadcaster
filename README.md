# F1 Live Broadcaster

[![Discussions](https://img.shields.io/github/discussions/isidhartha/f1-live-broadcaster)](https://github.com/isidhartha/f1-live-broadcaster/discussions)

This tool takes cached F1 telemetry data and replays it over a WebSocket server so any connected client can consume it in real time. The idea came from building the telemetry visualizer — I wanted to separate the data layer from the rendering layer so multiple clients could connect to the same race feed simultaneously without each one having to re-process the FastF1 data.

The broadcaster reads a pre-downloaded session JSON file and walks through it frame by frame, broadcasting to all subscribed clients at the correct pace. You can slow it down, speed it up, fast-forward, rewind, or loop indefinitely. It uses a channel subscription model so clients only receive the streams they care about — just the leaderboard, just weather, or the full per-driver telemetry at 25 FPS.

The interactive CLI menu handles the full setup flow: browse the F1 calendar, pick a year and race weekend, download the session data, then launch the broadcaster. Or skip straight to the broadcaster with `python main.py replay --data-file session.json` if you already have the data.

## Features

- **WebSocket telemetry server** on `ws://127.0.0.1:8765` (configurable host and port) using `websockets.asyncio.server`
- **Channel subscription model** — clients subscribe only to streams they need:
  - `telemetry.drivers` — full per-driver position, speed, gear, throttle, brake, DRS, tyre, and pit state per frame
  - `telemetry.drivers.<CODE>` — single driver feed (e.g. `telemetry.drivers.VER`)
  - `leaderboard` — ordered standings with gap to leader in metres
  - `race_control` — time-synchronized FIA race control messages (flags, SC, DRS, penalties)
  - `telemetry.weather` — track temp, air temp, humidity, wind speed, wind direction, and rain state
  - `telemetry.lap` — current leader lap number and elapsed replay seconds
- **Interactive CLI menu** built with `questionary` and `rich` for browsing years, race weekends, and session types with live download status
- **Live replay controls** via the `replay>` terminal prompt: `play`, `pause`, `ff`, `rw`, `faster`, `slower`, `speed <value>`, `restart`, `status`, `quit`
- **Configurable replay speed** — set a multiplier at launch or adjust live; `speed 2.0` plays at double pace
- **Loop mode** (`--loop`) — restarts from frame zero when the final frame is reached
- **Autoplay mode** (`--autoplay`) — starts playback automatically when the first subscriber connects
- **Welcome message on connect** — new clients receive total frames, duration, driver codes, and available channels immediately on connection
- **JSON schema versioning** — replay files are validated against schema version 2; incompatible files are rejected with a clear error
- **Sprint weekend support** — CLI correctly identifies Sprint and Sprint Qualifying sessions in addition to Race and Qualifying

## Tech Stack

| Library | Purpose |
|---|---|
| `fastf1` | Session download and telemetry data source |
| `pandas` | Data manipulation and schedule parsing |
| `numpy` | Numeric frame payload operations |
| `websockets` | Async WebSocket server |
| `questionary` | Interactive CLI prompts |
| `rich` | Terminal formatting, panels, and spinners |

## Setup

```bash
git clone https://github.com/isidhartha/f1-live-broadcaster.git
cd f1-live-broadcaster
pip install -r requirements.txt
python main.py
```

Follow the interactive menu to pick a session and download data. Then choose "Play saved data" to start the WebSocket broadcaster.

**Direct replay (skip the menu):**

```bash
# Basic replay
python main.py replay --data-file session.json

# Double speed
python main.py replay --data-file session.json --speed 2.0

# Loop indefinitely
python main.py replay --data-file session.json --loop

# Start immediately when a client connects
python main.py replay --data-file session.json --autoplay

# Custom host and port
python main.py replay --data-file session.json --host 0.0.0.0 --port 9000

# Seek jumps of 30 seconds
python main.py replay --data-file session.json --seek-seconds 30
```

**Connecting a client:**

Connect any WebSocket client to `ws://127.0.0.1:8765`. On connect you get a `welcome` message with all available channels, then subscribe:

```json
{"action": "subscribe", "channels": ["telemetry.drivers", "leaderboard"]}
```

Other actions: `unsubscribe`, `list_channels`, `status`.

## Architecture

```mermaid
flowchart TD
    A([python main.py]) --> B{Mode}
    B -- interactive --> C[CLI Menu\nquestionary + rich]
    B -- replay ... --> D[TelemetryBroadcaster]

    C --> E[Browse calendar\nselect session]
    E --> F{Downloaded?}
    F -- No --> G[Download session\nFastF1 + cache]
    G --> H[session.json]
    F -- Yes --> I[Play saved data]
    I --> D

    D --> J[load_replay_session\nvalidate JSON schema v2]
    J --> K[asyncio WebSocket server\nws://127.0.0.1:8765]
    K --> L[_run_replay_loop\nframe by frame]
    L --> M{Active subscribers?}
    M -- Yes --> N[Broadcast frame\nper subscribed channel]
    N --> O[telemetry.drivers]
    N --> P[leaderboard]
    N --> Q[telemetry.weather]
    N --> R[telemetry.lap]
    N --> S[race_control]
    L --> T[replay> terminal prompt\nplay / pause / ff / rw / speed]
```

## Demo

![Desktop view](docs/images/screenshot_desktop.png)

![Feature highlight](docs/images/screenshot_feature.png)

<details>
<summary>Mobile / compact view</summary>

![Mobile view](docs/images/screenshot_mobile.png)

</details>

![Demo walkthrough](docs/images/demo.gif)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT

## Author

[isidhartha](https://github.com/isidhartha)
