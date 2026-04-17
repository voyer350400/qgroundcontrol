# QGroundControl Web Serviceization Bootstrap (Phase 0)

This document starts the implementation for the migration path:

- **Backend**: serviceized QGC core capabilities
- **Frontend**: self-developed Web UI

## Scope in this bootstrap

1. Define initial backend API contract (`server/openapi/qgc-server.v1.yaml`)
2. Define real-time event schema (`server/events/vehicle-state.schema.json`)
3. Define backend/frontend development boundaries (`server/README.md`, `web/README.md`)

## Target architecture (incremental)

```text
Browser Web App
  ├─ REST (command/query)
  └─ WebSocket (state stream)

QGC Core Service
  ├─ Session Manager
  ├─ Vehicle State Aggregator
  ├─ Command Dispatcher
  └─ MAVLink Link Adapters (TCP/UDP/Serial/Bluetooth)
```

## Milestones

### M1 (read-only)

- Health API
- Session list/create/get
- Vehicle state snapshot
- Vehicle state WebSocket stream

### M2 (safe command set)

- Arming status command (guarded)
- Flight mode command (allow-list)
- Mission upload/start/pause (server-side validation)

### M3 (production hardening)

- AuthN/AuthZ (JWT + roles)
- Audit log
- Rate limiting
- Multi-tenant isolation

## Non-goals in this bootstrap

- Replacing Qt/QML UI immediately
- Full command surface in v1
- Video transport implementation
