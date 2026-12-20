# TrustedRollup signer rollout plan

Draft plan only. No signer or verifier implementation is included here.

References: [STEG-625](https://linear.app/ens-pq/issue/STEG-625) and [STEG-1110](https://linear.app/ens-pq/issue/STEG-1110). Baseline: [TrustedRollup.ts at 7426ac57509e2023a673956439eed29998d2e371](https://github.com/ensdomains/unruggable-gateways/blob/7426ac57509e2023a673956439eed29998d2e371/src/TrustedRollup.ts).

## Compatibility contract

The constructor signs a hash of `0x1900`, `ZeroAddress`, `signedAt` and `stateRoot` using `signingKey`. `encodeWitness` ABI-encodes `(bytes,uint64,bytes32,bytes[],bytes)` from the signature, timestamp, root, proofs and order. Preserve this legacy hash, signature and witness byte-for-byte for legacy verifiers.

## Proposed work

1. Extend the constructor and `TrustedCommit` with an optional second signer and signature while retaining the existing `signingKey` signature. Agree the second scheme, key identity, signed payload and failure behavior with verifier maintainers before implementation. A configured hybrid signing failure must not silently downgrade.
2. Define a versioned hybrid witness with the verifier: include the legacy signature and the new signature over the agreed bound commitment. Bind version and deployment context in the new signed payload to prevent replay or downgrade. Keep the legacy signed hash unchanged. Select legacy or hybrid output explicitly for the target verifier; do not place an incompatible envelope in the legacy signature field.
3. Add golden byte-for-byte legacy witness tests and a legacy/upgraded verifier acceptance matrix. Test both signatures, altered root or timestamp, wrong keys, invalid or unknown versions, missing signatures and downgrade behavior. Run `bun test` and the verifier's integration tests before moving the PR out of draft.

## App-release rollout

1. Release the app with legacy output as the default. Provision and exercise the second signer in shadow mode; compare signatures and monitor failures without changing the witness sent to legacy verifiers.
2. Deploy a verifier that accepts the agreed legacy and hybrid formats. Verify compatibility and publish the supported version and deployment addresses before enabling hybrid output.
3. Enable dual-signing and hybrid output for an explicit canary of upgraded verifiers. Monitor signing errors, verification failures and latency; expand only after the agreed acceptance criteria are met.
4. If the canary fails, disable hybrid output and return to the legacy witness while legacy verification remains supported. Require hybrid only in a later coordinated release after all relevant verifiers and clients are ready and a legacy retirement policy is agreed.

## Decisions before implementation

Confirm the second signature algorithm and signer interface, exact envelope and domain separation, capability/config routing, verifier deployment and rollback owners, and rollout thresholds. Do not treat this plan as an implemented compatibility guarantee.
