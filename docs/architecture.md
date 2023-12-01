# Architecture — F1 Live Broadcaster

## Overview

The broadcaster is an async Python server that polls FastF1 for session data and fans it out to all connected WebSocket clients in real time.

## Components

### Session Loader
Uses FastF1's event API to select a race weekend and session. Data is loaded into a Pandas DataFrame and held in memory.

### Data Processor
A background asyncio task iterates through laps and telemetry frames, emitting structured JSON messages at configurable intervals. In live mode, it syncs with the actual session clock; in replay mode it can be accelerated.

### WebSocket Server
Built on Python's `websockets` library. Each client connection registers a queue; the broadcaster pushes messages to all queues simultaneously, allowing independent client processing rates.

### Rich Terminal UI
A `rich.Live` panel renders the current leaderboard, gap times, tyre compounds, and last-lap highlights in the terminal alongside the server.

## Message Flow

```
FastF1 → Session DataFrame → Data Processor → Broadcast Queue
                                                    ↓
                                           WebSocket Handler
                                                    ↓
                                    Client 1 / Client 2 / Client N
```

## Concurrency Model

Uses `asyncio` throughout. The WebSocket server, data broadcast loop, and terminal UI all run as coroutines on a single event loop.
