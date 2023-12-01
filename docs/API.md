# WebSocket API — F1 Live Broadcaster

Connect to `ws://{WS_HOST}:{WS_PORT}` to receive a stream of JSON messages.

---

## Message Types

### `session_info`
Sent once on connection.

```json
{
  "type": "session_info",
  "year": 2024,
  "round": 5,
  "session": "Race",
  "circuit": "Monaco"
}
```

### `lap_update`
Sent after each lap completion.

```json
{
  "type": "lap_update",
  "driver": "VER",
  "lap_number": 42,
  "lap_time_ms": 76341,
  "compound": "SOFT",
  "position": 1
}
```

### `position_update`
Sent when race positions change.

```json
{
  "type": "position_update",
  "positions": [
    { "driver": "VER", "position": 1, "gap_ms": 0 },
    { "driver": "NOR", "position": 2, "gap_ms": 3421 }
  ]
}
```

### `tyre_update`
Sent on pit stop detection.

```json
{
  "type": "tyre_update",
  "driver": "HAM",
  "new_compound": "MEDIUM",
  "lap": 28
}
```
