# GafferGrid REST API Reference

**Version:** 2.1 (probably — check CHANGELOG, I keep forgetting to update this)
Last meaningful update: sometime in April. Ask Renata if something looks wrong.

---

## Base URL

```
https://api.gaffergrid.io/v2
```

Staging is `https://staging-api.gaffergrid.io/v2` but it's been flaky since we migrated the furnace webhooks. Don't trust it on Tuesdays for some reason. JIRA-4481.

Auth header on every request:
```
Authorization: Bearer <your_token>
```

---

## Authentication

### POST /auth/token

Get a bearer token. Tokens expire in 8 hours. Yes, 8 hours. No, I won't change it to 24. Annealer schedules reset at midnight and I don't want stale sessions floating around when shifts change.

**Request body:**
```json
{
  "shop_id": "string",
  "api_key": "string"
}
```

**Response:**
```json
{
  "token": "string",
  "expires_at": "ISO8601 timestamp",
  "shop_name": "string",
  "furnace_count": 2
}
```

**Errors:**
- `401` — bad key, shop not found, or your shop is suspended (contact billing)
- `429` — calm down, max 5 token requests per minute per shop_id

---

## Scheduling Surface

This is the big one. The whole point of GafferGrid.

### GET /schedule

Returns the full production schedule for the current shift window (now → 72h ahead).

**Query params:**
| param | type | default | notes |
|---|---|---|---|
| `furnace_id` | string | all | filter to one furnace |
| `from` | ISO8601 | now | start of window |
| `to` | ISO8601 | now+72h | end of window, max 168h |
| `include_conflicts` | bool | false | embed conflict data inline |
| `tz` | string | shop default | IANA timezone string |

**Example:**
```
GET /schedule?furnace_id=glory-1&from=2026-06-15T06:00:00Z&include_conflicts=true
```

**Response:**
```json
{
  "schedule_id": "sched_8kxPq2",
  "generated_at": "2026-06-15T02:14:33Z",
  "furnace_id": "glory-1",
  "slots": [
    {
      "slot_id": "slot_vT9mw",
      "piece_id": "piece_A44",
      "piece_name": "Large Amber Vessel #12",
      "artist_id": "usr_rj8",
      "gather_window_start": "2026-06-15T08:00:00Z",
      "gather_window_end": "2026-06-15T08:45:00Z",
      "annealer_in": "2026-06-15T10:30:00Z",
      "estimated_anneal_hours": 14.5,
      "annealer_out": "2026-06-15T01:00:00Z",
      "priority": 2,
      "flags": [],
      "conflict": null
    }
  ],
  "total_slots": 18,
  "warnings": []
}
```

`annealer_out` is estimated. Do NOT tell customers this is guaranteed. Mirek learned this the hard way in February with the Hendriksen commission.

---

### POST /schedule/slot

Add a new slot to the schedule. This will run conflict detection automatically before inserting.

**Request body:**
```json
{
  "furnace_id": "string (required)",
  "piece_id": "string (required)",
  "gather_window_start": "ISO8601 (required)",
  "duration_minutes": 45,
  "annealer_target_in": "ISO8601 (optional — system will calculate if omitted)",
  "priority": 1,
  "notes": "string"
}
```

**Response `201`:**
```json
{
  "slot_id": "slot_xxxxx",
  "status": "confirmed",
  "conflicts_detected": false,
  "schedule_position": 4,
  "annealer_estimated_in": "...",
  "annealer_estimated_out": "..."
}
```

If `conflicts_detected: true` the slot is still created but in `pending_review` status. This was a big debate internally — Tomáš wanted hard rejection, I overruled him. See CR-2291 for the thread, it got heated.

**Errors:**
- `409` — furnace is at capacity for that window, no negotiation
- `422` — gather window overlaps existing confirmed slot (use `/conflict/resolve` to handle this)
- `400` — missing required fields, malformed dates, or you passed a negative duration again

---

### PATCH /schedule/slot/:slot_id

Update an existing slot. Partial updates fine, just send what changed.

Modifiable fields: `gather_window_start`, `duration_minutes`, `annealer_target_in`, `priority`, `notes`, `status`

Cannot modify: `piece_id`, `furnace_id` on a confirmed slot. Cancel and recreate. I know it's annoying.

**Response `200`:** updated slot object, same shape as POST response

**Response `423`:** slot is locked because piece is already in the annealer. You cannot reschedule glass mid-anneal cycle. This should be obvious but here we are.

---

### DELETE /schedule/slot/:slot_id

Cancels a slot. Does not delete from history — everything is soft-deleted for audit trail. The `deleted_at` field gets set, slot becomes invisible to GET /schedule unless you pass `include_cancelled=true`.

If the piece has already been gathered you get a `409` with `"reason": "gather_started"` — at that point call `/schedule/slot/:id/force-cancel` which requires a `justification` string and logs to the audit trail. I added this after the Dobrescu incident.

---

## Conflict Surface

### GET /conflict

List all active conflicts across the shop or for a specific furnace.

**Query params:**
| param | type | notes |
|---|---|---|
| `furnace_id` | string | optional filter |
| `severity` | `low\|medium\|high\|critical` | optional filter |
| `resolved` | bool | default false, include resolved ones if true |
| `since` | ISO8601 | only conflicts created after this time |

**Response:**
```json
{
  "conflicts": [
    {
      "conflict_id": "conf_7tNp1",
      "type": "annealer_overlap",
      "severity": "high",
      "slots_affected": ["slot_vT9mw", "slot_bK3xQ"],
      "description": "Two pieces scheduled into Annealer B within 8 minutes of each other during cool-down phase",
      "detected_at": "2026-06-15T01:55:10Z",
      "auto_resolvable": false,
      "suggested_action": "Delay slot_bK3xQ gather by 35 minutes"
    }
  ],
  "total": 1,
  "critical_count": 0
}
```

Conflict types currently tracked:
- `annealer_overlap` — pieces can't share annealer entry window (min 12 min gap, critical pieces 20 min)
- `furnace_temp_conflict` — two pieces requiring different working temps scheduled back-to-back with insufficient transition time
- `artist_double_book` — same artist on two overlapping gather windows (yes this keeps happening)
- `kiln_capacity` — annealer is physically full, we need a count of pieces not just time slots
- `color_contamination_risk` — deep color after clear, insufficient purge time. This algo is half-finished, don't trust severity scores yet. TODO: finish before CR-2847 ships

**Note:** `auto_resolvable` doesn't mean we'll auto-resolve it. It means the system CAN if you call `/conflict/resolve` with `{"method": "auto"}`. We don't do anything without being asked. Burned by that in v1.

---

### POST /conflict/resolve

Attempt to resolve a specific conflict.

**Request body:**
```json
{
  "conflict_id": "string (required)",
  "method": "auto | manual",
  "resolution": {
    "action": "delay | cancel | swap | override",
    "target_slot_id": "string",
    "new_start": "ISO8601 (for delay action)",
    "notes": "string"
  }
}
```

For `method: "auto"`, the `resolution` block is optional — system picks the least-disruptive fix. For `method: "manual"` the `resolution` block is required.

`override` action requires `admin` role and logs to audit. Use it for situations where you've physically confirmed the schedule is safe and the algorithm is just being paranoid. Happens with the color_contamination detection more than I'd like.

**Response `200`:**
```json
{
  "conflict_id": "conf_7tNp1",
  "resolved": true,
  "resolution_applied": {
    "action": "delay",
    "slot_modified": "slot_bK3xQ",
    "original_start": "2026-06-15T09:22:00Z",
    "new_start": "2026-06-15T09:57:00Z",
    "cascading_changes": []
  }
}
```

`cascading_changes` can get long if you have a dense schedule. Each change is a mini slot-update summary. If this array is longer than like 8 entries you probably want to present the user a confirmation dialog before applying — that's a lot of pieces moving around.

---

## Furnace Status Surface

Realtime status and telemetry. These endpoints hit the telemetry cache (refreshed every 30s from the hardware adapters). Don't poll faster than that, you're just wasting requests.

Supported hardware: Skutt, Paragon, AIM, custom RS485. If your furnace controller isn't in that list email support, we're adding them slowly. Glass Eye 24 integration is half done — blocked since March 14 waiting on their API docs. #441.

### GET /furnace

List all furnaces registered to the shop.

**Response:**
```json
{
  "furnaces": [
    {
      "furnace_id": "glory-1",
      "name": "Glory Hole 1",
      "type": "glory_hole",
      "status": "active",
      "current_temp_c": 1149,
      "target_temp_c": 1150,
      "temp_stable": true,
      "last_telemetry": "2026-06-15T02:13:58Z",
      "adapter": "aim_v3",
      "alert": null
    },
    {
      "furnace_id": "annealer-b",
      "name": "Annealer B",
      "type": "annealer",
      "status": "cooling",
      "current_temp_c": 427,
      "target_temp_c": 25,
      "temp_stable": false,
      "cycle_end_estimated": "2026-06-15T14:00:00Z",
      "pieces_inside": 3,
      "capacity_max": 6,
      "last_telemetry": "2026-06-15T02:14:01Z",
      "adapter": "skutt_v2",
      "alert": null
    }
  ]
}
```

### GET /furnace/:furnace_id

Single furnace detail. Same shape as above but for one furnace, plus `recent_events` array (last 20 state changes).

---

### GET /furnace/:furnace_id/telemetry

Historical telemetry. Defaults to last 1 hour, max 7 days.

**Query params:**
| param | type | default |
|---|---|---|
| `from` | ISO8601 | now-1h |
| `to` | ISO8601 | now |
| `resolution` | `1m\|5m\|15m\|1h` | `5m` |

Returns array of `{ ts, temp_c, target_temp_c, door_open, controller_mode }` data points.

Door open events are tracked. If you see the temp drop 40°C and door_open=true simultaneously at 2am, someone's working late. Hola.

---

### POST /furnace/:furnace_id/alert-subscribe

Subscribe a webhook to receive push alerts for temperature anomalies, door events, controller faults. Much better than polling.

```json
{
  "webhook_url": "https://your-endpoint.example.com/furnace-alerts",
  "events": ["temp_deviation", "door_open", "controller_fault", "cycle_complete"],
  "threshold_c": 25
}
```

`threshold_c` is how far from target before we fire a `temp_deviation`. Default 25°C, minimum 10°C. We had someone set it to 2°C and their phone did not stop buzzing. Not our problem legally but still.

Webhook payload will be signed with your shop's webhook secret. Verify it. I mean it. Don't skip this.

---

## Webhook Signature Verification

Every outbound webhook POST includes:
```
X-GafferGrid-Signature: sha256=<hmac>
X-GafferGrid-Timestamp: <unix timestamp>
```

Compute `HMAC-SHA256(secret, timestamp + "." + raw_body)` and compare. Reject if timestamp is >300s old. Standard stuff.

Your webhook secret is shown once on setup. If you lost it, rotate it in Shop Settings → Integrations. Yes I know it's annoying. No I won't email it to you.

---

## Rate Limits

| Endpoint group | Limit |
|---|---|
| Auth | 5 req/min per shop |
| Schedule reads | 120 req/min |
| Schedule writes | 30 req/min |
| Conflict | 60 req/min |
| Furnace telemetry | 20 req/min (it's cache anyway, calm down) |
| Webhooks management | 10 req/min |

429 responses include `Retry-After` header. Respect it.

---

## Error Response Shape

All errors look like this:

```json
{
  "error": {
    "code": "ANNEALER_CAPACITY_EXCEEDED",
    "message": "Annealer B cannot accept additional pieces during active cooling cycle",
    "details": {},
    "request_id": "req_Xk8pM2"
  }
}
```

Include `request_id` when you email support. Please. Renata can actually look things up with it.

---

## Changelog (partial — see CHANGELOG.md for real history)

**v2.1** — Added `color_contamination_risk` conflict type (beta), Glass Eye adapter stub (incomplete)
**v2.0** — Breaking: all temperatures now in Celsius. Sorry not sorry, the Fahrenheit API was a mistake
**v1.8** — Webhook signing, audit trail on force-cancel
**v1.6** — `artist_double_book` conflict detection (long overdue)

---

*If something in here is wrong or missing, open a ticket or yell at me on Slack. I wrote most of this at 2am after a 12-hour studio day and my eyes were crossing by the /telemetry section.*