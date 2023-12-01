# F1 Live Broadcaster

A real-time Formula 1 live timing broadcaster that streams lap data, gap times, tyre information, and race positions over WebSockets to any connected client. Built with Python, FastF1, and a rich terminal UI.

## Features

- Live WebSocket server broadcasting real-time F1 session data
- Streams: lap times, gap to leader, tyre compound, position changes
- Multi-client support — connect from browser, CLI, or any WebSocket client
- Rich terminal dashboard showing current race state
- Session selector: choose race, qualifying, or practice
- Graceful reconnection handling for dropped clients

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Data | FastF1, Pandas |
| Transport | WebSockets (asyncio) |
| Terminal UI | Rich, Questionary |
| Runtime | Python 3.11+ |

## Setup

```bash
git clone https://github.com/ramsidhartha/f1-live-broadcaster
cd f1-live-broadcaster
pip install -r requirements.txt
python main.py
```

Connect any WebSocket client to `ws://localhost:8765`.

## Architecture

```mermaid
flowchart LR
    A[FastF1 API] --> B[Session Loader]
    B --> C[Data Processor]
    C --> D[WebSocket Server]
    D --> E[Client 1]
    D --> F[Client 2]
    D --> G[Client N]
    C --> H[Rich Terminal UI]
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `WS_HOST` | `0.0.0.0` | WebSocket bind address |
| `WS_PORT` | `8765` | WebSocket port |
| `FASTF1_CACHE_DIR` | `./fastf1_cache` | FastF1 cache location |

## Screenshots

> 📸 Screenshots coming soon

## Author

Ram Sidhartha
