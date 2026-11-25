# Machine Safety Lockout Simulation — Live Remote Monitoring

A VR lockout-tagout (LOTO) safety trainer for Meta Quest, with a real-time web dashboard that lets supervisors watch a trainee's session live from anywhere, and that keeps every event even when the headset's Wi-Fi drops.

**▶ Demo (video):** [NxtTech Studio VR Telemetry Dashboard Demo](https://drive.google.com/file/d/1JUsQKWww5LtYI2zNXKpq4USbaTs633Le/view?usp=sharing)

Built by **Md Tanvir Siddiqui** at [NxtTech Studio](https://nxttechstudio.com), covering architecture, Unity client, relay server and dashboard.

---

## Stack

| Layer | Tech |
|---|---|
| VR client | Unity 6 (6000.0.60f1), C#, URP, Meta Quest |
| Transport | WebSocket (`wss://`) + JSON via NativeWebSocket; outbound-only through Cloudflare Tunnel |
| Relay / backend | Node.js, `ws` 8.x, single process (relay + dashboard host) |
| Storage | Append-only JSON Lines file (`data/events.jsonl`), no database |
| Dashboard | One HTML page, vanilla JS/CSS, browser WebSocket API, no build step |

## Architecture

```mermaid
flowchart LR
    subgraph Quest["Meta Quest — Unity client"]
        SIM["LOTO simulation<br/>(E1 / P1 isolators, stop button, clipboard)"]
        Q["Event queue<br/>(unacked events, max 500)"]
        SIM --> Q
    end

    CF(("Cloudflare Tunnel<br/>outbound only,<br/>no inbound ports"))

    subgraph Server["Node.js relay (ws 8.x, :8080)"]
        R["Relay<br/>dedupe by session + seq"]
        MEM["In-memory log<br/>(latest 2,000)"]
        API["GET /api/events<br/>(read-only)"]
        R --> MEM --> API
    end

    FILE[("events.jsonl<br/>append-only, sequential writes")]

    subgraph Viewers["Browser dashboards (N viewers)"]
        D1["Dashboard"]
        D2["Dashboard"]
    end

    Q -- "state (1s) / event / hello + replay" --> CF --> R
    R -- "ack per event, ping every 2s" --> CF --> Q
    R --> FILE
    FILE -. "reload on restart" .-> R
    R -- "live stream + last 500 events" --> CF --> D1 & D2
```

## Telemetry protocol

Telemetry is **one-way**: the server never sends commands to the headset.

| Message | Direction | Purpose |
|---|---|---|
| `state` | Headset → server, every 1s | Full snapshot (headset worn, mode, stop button, clipboard, E1/P1 isolators). Also works as the heartbeat. |
| `event` | Headset → server, on change | Discrete action with session ID, sequence number and headset timestamp |
| `hello` | Headset → server, on connect | Reports backlog size, then replays all unacknowledged events |
| `ack` | Server → headset | Confirms each event; the headset deletes it from its queue |
| `ping` | Server → headset, every 2s | Liveness. The headset treats 6s of silence as dead and reconnects; it retries 2s after a drop |

## Key design decisions

- **Outbound-only through Cloudflare Tunnel.** The headset sits on whatever Wi-Fi the training site has. Dialling out means no port forwarding, no public IP and no firewall changes on the client's network.
- **The headset creates the events; the dashboard doesn't infer them.** The source of truth is where the action happens, not where it's displayed (see the postmortem).
- **At-least-once delivery + idempotent server.** The headset retries until it gets an ack; the server dedupes on `session + seq`. That's simpler than exactly-once and correct for an audit log.
- **App-level heartbeat instead of trusting the socket.** After a Wi-Fi drop a WebSocket can look open for several seconds. The 2s ping and 6s timeout detect a dead link quickly.
- **JSONL instead of a database.** It's one process with append-only writes and a small volume. It's easy to inspect and replay, and it has no moving parts for a demo deployment. Postgres or similar is the next step for multi-tenant use.
- **No-framework dashboard.** One static page that any browser can open, with nothing to build or deploy.

## Postmortem: events lost during connection drops

**Problem.** The first version had the dashboard infer events by diffing `state` snapshots. If a trainee switched an isolator off and back on while the headset was offline, the two snapshots matched and the action left no trace. For a safety trainer that's a serious gap, because the actions you most need to audit are the ones that went missing. Each browser also kept its own log, so two supervisors could see different histories.

**Why "just send events" wasn't enough.** A socket can report open for seconds after Wi-Fi is gone, so events sent in that window are silently lost.

**Fix.**
1. The headset generates explicit events with session ID, sequence number and timestamp.
2. Each event stays in an on-device queue (max 500) until the server acks it.
3. On reconnect, `hello` reports the backlog and replays it. The server dedupes and appends to one shared log.
4. All viewers read from that server log, so every dashboard shows the same history.

**Result.** In a simulated 12s outage, all 3 offline events were recovered and 3 simultaneous viewers showed identical logs. Across 10 stored Unity sessions (72 events), the sequence numbers have no gaps.

**Follow-up bug.** Auditing the stored data showed wrong "recovered event" counts after a server restart. Concurrent file appends were landing out of order. Writes are now serialised, and the counters are rebuilt from the events on load instead of being trusted from state.

**Known limit.** The backlog lives in memory, so if the app is closed during an outage, those events are lost. The dashboard shows app restarts separately from network outages so the gap is visible, never silent.

## What I'd do next

- Persist the headset queue to device storage so it survives app restarts.
- Per-device auth (tokens per headset) instead of one shared key; support multiple concurrent headsets.
- Move storage to a real database, and add session reports and exports for trainers and compliance.

---

*Demo-level security: single shared access key, one headset at a time. Credentials and client details are deliberately omitted from this repository.*
