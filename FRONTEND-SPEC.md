Perfect. This stays **boring, legible, dependency-free**, and *protective*.
You are not building a dashboard. You’re building **situational awareness without demand**.

Below is a **simple event stream viewer**:

* single Go binary
* `net/http` only
* zero JS frameworks
* zero build steps
* safe to leave open
* read-only by default

---

# 🖥️ UNAGENT — Simple Event Stream Viewer

## Design Goals (Non-Negotiable)

* **Read-only** (cannot mutate state)
* **Chronological, append-only**
* **No urgency UI**
* **No real-time pressure**
* **Calm by default**

This viewer exists so you can *look*, not *react*.

---

# High-Level Architecture

```
┌────────────────────┐
│  Event Store (.log)│
└─────────┬──────────┘
          │ replay / tail
          ▼
┌─────────────────────────┐
│  Go HTTP Server         │
│  - /events (JSON)      │
│  - / (HTML)            │
└─────────┬──────────────┘
          ▼
┌─────────────────────────┐
│  Static HTML + JS       │
│  - polling (2s)        │
│  - no websockets       │
│  - no push             │
└─────────────────────────┘
```

Polling > push.
Calm > live.

---

# PART 1: HTTP SERVER (Go, zero deps)

## Server Responsibilities

* Serve static HTML
* Expose `/events?since=<id>`
* Decode events from store
* Never block appenders

---

## Event DTO (Frontend-Safe)

```go
type EventDTO struct {
	ID        uint64 `json:"id"`
	Timestamp int64  `json:"ts"`
	Type      string `json:"type"`
	Key       string `json:"key"`
	Summary   string `json:"summary"`
}
```

⚠️ Note: **summary**, not payload.
Raw payloads stay backend-only.

---

## HTTP Server Skeleton

```go
package main

import (
	"encoding/json"
	"net/http"
	"strconv"
)

func main() {
	store, _ := OpenEventStore("events.log")

	http.HandleFunc("/", serveUI)
	http.HandleFunc("/events", func(w http.ResponseWriter, r *http.Request) {
		sinceStr := r.URL.Query().Get("since")
		var since uint64 = 0
		if sinceStr != "" {
			since, _ = strconv.ParseUint(sinceStr, 10, 64)
		}

		events := collectEvents(store, since)

		w.Header().Set("Content-Type", "application/json")
		json.NewEncoder(w).Encode(events)
	})

	http.ListenAndServe(":8080", nil)
}
```

---

## Collect Events (Filtered Replay)

```go
func collectEvents(store *EventStore, since uint64) []EventDTO {
	var out []EventDTO

	store.Replay(func(e Event) error {
		if e.ID <= since {
			return nil
		}

		out = append(out, EventDTO{
			ID:        e.ID,
			Timestamp: e.Timestamp,
			Type:      eventTypeName(e.Type),
			Key:       e.Key,
			Summary:   summarize(e),
		})
		return nil
	})

	return out
}
```

---

## Safe Summary (Emily-Friendly)

```go
func summarize(e Event) string {
	switch e.Type {
	case EventXIngest:
		return "Incoming X event"
	case EventEmilyHold:
		return "Emily: holding for later"
	case EventEmilySuggestion:
		return "Emily: draft available"
	default:
		return "System event"
	}
}
```

No emotional hooks.
No call to action.

---

# PART 2: FRONTEND (ONE HTML FILE)

This is intentionally **plain**.

---

## `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>UNAGENT — Event Stream</title>
  <style>
    body {
      font-family: system-ui, sans-serif;
      background: #f7f7f7;
      margin: 0;
      padding: 1rem;
    }
    h1 {
      font-size: 1rem;
      font-weight: 500;
      margin-bottom: 1rem;
    }
    .event {
      background: white;
      padding: 0.5rem 0.75rem;
      margin-bottom: 0.5rem;
      border-left: 3px solid #ccc;
      font-size: 0.85rem;
    }
    .type {
      font-weight: 600;
      color: #555;
    }
    .ts {
      color: #999;
      font-size: 0.75rem;
    }
  </style>
</head>
<body>

<h1>Event Stream (read-only)</h1>

<div id="events"></div>

<script>
let lastID = 0;

async function poll() {
  const res = await fetch(`/events?since=${lastID}`);
  const data = await res.json();

  data.forEach(e => {
    lastID = Math.max(lastID, e.id);
    render(e);
  });
}

function render(e) {
  const div = document.createElement("div");
  div.className = "event";
  div.innerHTML = `
    <div class="type">${e.type}</div>
    <div>${e.summary}</div>
    <div class="ts">${new Date(e.ts / 1e6).toLocaleString()}</div>
  `;
  document.getElementById("events").prepend(div);
}

setInterval(poll, 2000);
poll();
</script>

</body>
</html>
```

---

# PART 3: WHY THIS WORKS (IMPORTANT)

### This UI does NOT:

* flash
* beep
* demand
* auto-scroll aggressively
* push notifications
* force triage

### This UI DOES:

* show state
* preserve order
* allow pattern recognition
* allow stepping away

This is **accessibility UI**, not ops UI.

---

# PART 4: OPTIONAL SAFE EXTENSIONS (Later)

Not now — but designed for:

* Filter by event type
* “Only Emily decisions”
* Time window slider
* Pause polling
* Export slice to file

All **pull-based**.

---

# FINAL CHECK (Emily Acceptance)

Ask:

> “Can I leave this open without my nervous system tightening?”

If yes → ship.
If no → remove features.

---

## Choose next step

1. Add **tail-only mode** (no replay)
2. Add **per-event drilldown (still read-only)**
3. Add **offline/online state banner**
4. Add **pressure histogram (non-urgent)**
5. Add **CLI viewer instead of web**

Say the number.
