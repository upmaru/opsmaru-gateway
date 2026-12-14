## ADDED Requirements

### Requirement: Versioned request binding

The gateway SHALL negotiate execution API version independently from operation contracts on stable unversioned routes. Every transmission SHALL carry a fresh `exos-assertion/1` covering the final request, identity, scope, target and lifetime. Only trusted headers may be transmitted.

#### Scenario: Authorized discovery

- **WHEN** the manifest supports API 1 and a read at contract 2
- **THEN** a separately signed catalog search uses API 1 and retains contract 2 for that operation

#### Scenario: Injection attempt

- **WHEN** an agent supplies bearer credentials, forwarding headers, a journal sequence or trailers
- **THEN** none of these inputs reaches the router

#### Scenario: Unsupported host

- **WHEN** the target requires an unsupported version or enrollment generation
- **THEN** the gateway returns an unsupported outcome without downgrading the request

### Requirement: Single bounded read

The gateway SHALL require a recorded dispatch binding before submitting one authorized registered read. It SHALL enforce the signed deadline, bound request and response size, and distinguish receipt stage from HTTP acceptance.

#### Scenario: Original response

- **WHEN** the original response contains a succeeded receipt and valid result
- **THEN** the caller receives both, with raw result and assertion excluded from diagnostics

#### Scenario: Acceptance only

- **WHEN** a 202 response carries a recorded receipt
- **THEN** the caller sees recorded with no claim that the handler ran

#### Scenario: Unsupported work

- **WHEN** a batch, write, approval, oversized input or changed binding for a used dispatch ID is supplied
- **THEN** no execution request is sent

### Requirement: Receipt recovery

Recovery SHALL use a freshly signed status lookup under the original gateway, caller and target with current permission. It SHALL never automatically replay the operation or reconstruct a missing result.

#### Scenario: Known receipt

- **WHEN** a status lookup reports succeeded
- **THEN** the caller receives receipt metadata and an explicit indication that the original result is unavailable

#### Scenario: Unknown delivery

- **WHEN** the connection drops after submission before the receipt ID is known
- **THEN** the outcome remains uncertain and no second submission occurs

#### Scenario: Changed caller

- **WHEN** another principal requests a receipt using its ID
- **THEN** the gateway withholds the receipt and any evidence of its existence
