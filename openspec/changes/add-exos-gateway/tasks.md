## 1. Establish the compatibility baseline

- [ ] 1.1 Pin Macus and ExOS revisions and publish a sanitized fixture matrix covering signed discovery, read, denial and receipt stages. Verify the baseline claims against the ExOS verifier.
- [ ] 1.2 Create the passive Mix library and document the embedding contract. Test loading with empty configuration and assert no workers, file creation or connections.
- [ ] 1.3 Define explicit context, clock, signer and transport callbacks. Test missing identity, expired deadline and unsupported enrollment before any adapter call.

## 2. Bind requests and discovery

- [ ] 2.1 Encode assertions over final requests. Check valid signatures against ExOS vectors and reject tampered bytes, header injection and assertion reuse in verifier tests.
- [ ] 2.2 Add bounded transport outcomes with deadlines. Test body and reply limits, unavailable routes, redirects and refusal of transparent retries.
- [ ] 2.3 Implement version negotiation and fresh catalog search. Test independent operation versions, incompatible hosts and a grant change between calls.
- [ ] 2.4 Project search and execute for the product. Test duplicate IDs across indexes, full limits, host-first order, truncation, stale selections and absence of fallback.

## 3. Deliver and recover one read

- [ ] 3.1 Require a recorded dispatch binding and encode a single read. Test body fingerprint conflicts, target substitution, writes and batches before delivery.
- [ ] 3.2 Decode receipt stages and the original result. Test recorded, succeeded, denied and indeterminate outcomes and inspect captured logs for sensitive values.
- [ ] 3.3 Implement authorized receipt lookup. Simulate a lost reply with and without a known ID and verify fresh signatures, no cross-caller visibility and one submission.

## 4. Qualify the consumer boundary

- [ ] 4.1 Compare the library and Macus façade offline on the same inputs. Record serialized request and verified claim differences without sending duplicate live operations.
- [ ] 4.2 Exercise a test consumer against an isolated ExOS router. Record versions, one successful read, key revocation and metadata-only recovery separately from fixture results.
- [ ] 4.3 Document version pinning, rollback and evidence required for each consumer. Check that the matrix distinguishes Macus Stage 1, native Linux and future enrollment from library acceptance.
