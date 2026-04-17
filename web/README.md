# QGC Web Frontend (Bootstrap)

This directory is reserved for the self-developed web frontend.

## Frontend goals

- Consume REST + WebSocket APIs from `server/openapi/qgc-server.v1.yaml`
- Provide a stable operator console for multi-vehicle workflows
- Preserve QGC terminology to reduce retraining cost

## Initial pages (M1)

1. Login / session selector (auth placeholder)
2. Vehicle list
3. Vehicle detail (state cards + telemetry timeline)
4. Live stream status (WebSocket connection health)

## Engineering rules

- Contract-first: generated client from OpenAPI
- Strong typing end-to-end
- UI state model mirrors backend event schema
- Feature flags for progressive rollout

## Deferred capabilities

- Mission map editor
- Video wall
- Fine-grained permission matrix
