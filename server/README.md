# QGC Core Service (Bootstrap)

This directory contains the first implementation artifacts for a service-oriented backend.

## Contract-first development

- OpenAPI contract: `openapi/qgc-server.v1.yaml`
- Event schema: `events/vehicle-state.schema.json`

## Backend responsibilities (v1)

1. Expose health/session/vehicle snapshot APIs
2. Expose WebSocket stream for vehicle telemetry state
3. Keep command APIs explicitly versioned and allow-listed

## Versioning

- API namespace: `/api/v1`
- Breaking changes require a new major version (`/api/v2`)

## Security baseline

- All mutating endpoints will require authentication in M2
- High-risk commands (arm/disarm/mode switch) need server-side policy checks
- Every command should be traceable via request id and audit log

## Suggested implementation sequence

1. Implement mock backend against this contract
2. Build Web UI against mock backend
3. Replace mock adapters with real QGC core adapters incrementally
