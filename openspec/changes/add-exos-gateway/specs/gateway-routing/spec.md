## ADDED Requirements

### Requirement: Explicit embedding

Loading the package SHALL start no services, open no connections, read no ambient configuration and create no persistent state. Each call SHALL require an explicit verified gateway, principal, scopes, target, audience, deadline and adapters.

#### Scenario: Idle product

- **WHEN** a product loads the library without configuration
- **THEN** no endpoint, repository, worker, key or target is created

#### Scenario: Untrusted context

- **WHEN** the agent supplies identity headers but the product has no verified principal
- **THEN** the call fails before signing or connecting

### Requirement: Source-aware discovery

The gateway SHALL project search and execute for a single product MCP session. Search SHALL query each enabled authorized source afresh with the full validated limit and preserve source, operation ID, version, target and truncation.

#### Scenario: Two indexes

- **WHEN** both sources return matches for a limit of three
- **THEN** each receives three as its limit and host results precede ExOS results with each ranking intact

#### Scenario: Visibility changes

- **WHEN** a grant is removed between searches
- **THEN** the second search omits the hidden operation and exposes no previous match

### Requirement: Bound execution

Execution SHALL recheck the source, target, caller permissions and version. Only product operations may route to the host adapter. ExOS operations SHALL never fall back to a host executor.

#### Scenario: Matching names

- **WHEN** an authorized host and ExOS operation share an ID and the selected source is host
- **THEN** only the host adapter receives the request

#### Scenario: Stale selection

- **WHEN** a client substitutes another target or chooses a withdrawn contract
- **THEN** the gateway refuses the call without submitting work

#### Scenario: Lost route

- **WHEN** the selected router is unavailable before delivery
- **THEN** the caller receives `exos_unavailable` and no alternate executor runs
