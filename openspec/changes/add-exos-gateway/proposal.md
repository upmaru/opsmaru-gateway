## Why

Macus, Omacus and Opsmaru each need to send the same authenticated read to ExOS through different transports. Duplicating signing, selection and receipt logic risks sending the right operation to the wrong target or executing twice after a lost response.

## What Changes

- Propose `:opsmaru_gateway`, a passive Elixir dependency with an explicit context for each call.
- Give product MCP servers a common way to implement `search` and `execute`, with source and contract identity preserved across discovery and execution.
- Support a signed catalog query, one registered read and receipt lookup through a caller-supplied transport. Keep authorization and execution in ExOS.
- Compare with the Macus path offline before switching any consumer. Leave approvals, writes, batches, streams and managed enrollment for later changes.

## Capabilities

### New Capabilities

- `gateway-routing` — embed the library, discover operations and select a permitted route.
- `exos-requests` — sign and deliver one read and recover its receipt safely.

### Modified Capabilities

None.

## Impact

This proposes a new library API. Each product will pin its own compatible version and retain its existing service boundary. No product migration, ExOS protocol change or package release is included.
