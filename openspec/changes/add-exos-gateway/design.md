## Context

Use the [Macus signer](https://github.com/upmaru/macus/blob/0322cfe29e3c126d57aab071f6a9954ba6a400a6/server/lib/macus/exos/signer.ex) and [routing decision 11](https://github.com/upmaru/macus/blob/0322cfe29e3c126d57aab071f6a9954ba6a400a6/openspec/changes/route-workloads-through-exos/design.md) as compatibility references. A working signer alone cannot establish that the complete Macus route is ready.

## Goals / Non-Goals

Share request construction and outcome interpretation. Keep the MCP server, key custody, durable storage, product operations and network lifecycle in each host application. The package has no Incus client, policy store or dependency on product internals.

## Decisions

### 1. Embed functions behind the product interface

A common daemon would introduce another identity, availability boundary and connection. Each product instead supplies a verified `Opsmaru.Gateway.Context` and adapters explicitly. Product authentication derives principal, scopes, gateway, key handle, audience, selected target and deadline. The package rejects incomplete context. ExOS independently checks every request.

| Embedding service | Product integration to prove |
| --- | --- |
| Macus | Preserve the existing façade and private appliance relay. |
| Omacus | Authenticate a local agent and use a protected Unix socket. |
| Opsmaru | Later verify organization, enrollment generation and connector identity over a mutually authenticated encrypted route. Refuse unsupported enrollment today. |

### 2. Keep discovery and authorization separate

`Catalog` returns projections to the product's two MCP tools. Ask both enabled indexes for the full caller limit. Preserve their individual order, host first, with separate truncation signals. A combined score would be meaningless across indexes. Keep a source tag outside the operation ID. Never reuse a previous ExOS search as proof of authority. Resolve current target, caller, source and contract again on execute. Local operations return to the product adapter.

### 3. Sign once the request is final

`Assertion` implements [gateway access](https://github.com/upmaru/exos/blob/6ae1ecec23dfaa3bd497558985df45a92f0bf33b/docs/gateway-access.md). Build an allowlisted request from typed input, discard incoming identity headers and trailers, and sign `exos-assertion/1` using a product callback. `Transport` receives final bytes, deadline and limits. It cannot rewrite, redirect or transparently retry. The trusted router handles admission and one-use delivery.

Follow the [catalog protocol](https://github.com/upmaru/exos/blob/6ae1ecec23dfaa3bd497558985df45a92f0bf33b/docs/catalog.md). Bootstrap with signed `GET /catalog` without an API version. Select execution API `"1"` independently of the operation version. Send `POST /catalog/search` and one inline step to `POST /executions`. Bound inline bodies to 4 MiB and catalog replies to 64 KiB, respecting smaller negotiated limits.

### 4. Recover evidence without repeating work

`Execution` requires the product to persist a gateway-unique dispatch ID bound to principal, target and exact body fingerprint before sending. Follow [execution intake](https://github.com/upmaru/exos/blob/6ae1ecec23dfaa3bd497558985df45a92f0bf33b/docs/execution-intake.md).

```mermaid
sequenceDiagram
    participant P as Product
    participant G as Gateway library
    participant X as ExOS via router
    P->>G: Verified context and recorded dispatch
    G->>X: Signed POST /executions
    X-->>G: Receipt and original result if successful
    G-->>P: Stage, receipt and available result
    opt Result lost but receipt ID known
        P->>G: Reauthorize original binding
        G->>X: Freshly signed GET /executions/{id}
        X-->>G: Receipt metadata
        G-->>P: Stage and result unavailable
    end
```

Validate the receipt ID and build a same-target status path locally. If a reply is lost before the ID is known, preserve uncertainty. Automatic resubmission could start work on an undelivered request. A user seeking a new reading explicitly starts a new dispatch.

## Risks / Trade-offs

A signature protects integrity while private data remains visible on the connection. Require a protected adapter and redact payloads, credentials and assertions from diagnostics. A lost result can leave a successful receipt without usable output. Surface both facts separately.

## Migration Plan

1. Establish verifier fixtures and compare the serialized requests and claims of the existing Macus path and the library offline. Avoid dual live sends.
2. Pin one compatible release in a test consumer. Keep the Macus Stage 1 acceptance checks and legacy removal decision separate. Roll back the pin for new calls while retaining receipt bindings for in-flight work.
3. Qualify Omacus independently on Linux. Require a separate enrolled-host contract and organization isolation tests before claiming Opsmaru support.
