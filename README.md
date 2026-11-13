# PUABO:TRIO 5-Stack Ecosystem

PUABO:TRIO is a modular platform ecosystem organized around five product and operational domains. This repository is a foundation for documenting and evolving the ecosystem. Implementation and operational claims must be supported by repository artifacts, execution receipts, tests, or clearly identified owner attestations.

## Platform domains

The owner-defined five-stack structure is:

1. **PUABO:v-COS** — Ecosystem and platform coordination
2. **CIV** — Platform domain
3. **MYTH:OS** — Platform domain
4. **TRIO** — Product and service domain
5. **TRIO:SOCIAL** — Social product and service domain

Use the existing owner-verified Five-Stack Destination Reconciliation package and its crosswalks as the authority for detailed destinations and relationships. Extend those records additively; do not replace or recreate them in this README.

## Repository contents and status

The repository currently includes an MIT license, this README, and `puabo-ingress-certmanager.yaml`. The YAML file describes a staging-oriented ClusterIssuer and example ingress configuration. Its presence is not evidence that the configuration was applied, that DNS or certificates are active, or that the endpoint is live. Validate its values and operational suitability with the responsible engineer before any use. This README does not authorize applying it or changing infrastructure.

The platform owner has stated `PLATFORM_LAUNCH_HISTORY: BUILT_AND_LAUNCHED`. Retain that historical status with its original evidence and provenance. Do not treat this statement or this README as independent verification of a current deployment.

## Engineering principles

- **Preserve lineage:** Keep owner-designated F: original May 1 lineage and C: continuation/recovery lineage as source authority. Preserve originals, hashes, and historical outcomes.
- **Add evidence; do not rewrite history:** Record corrections, successor versions, and discrepancies as additive evidence. Do not delete, reset, rename, overwrite, or discard source records.
- **Use evidence-based status:** Distinguish proposals, sent handoffs, acknowledgements, implementation, testing, injection, deployment, live verification, and sealing. Never infer one status from another.
- **Avoid duplicate execution:** Recover existing campaign and execution receipts before repeating work. Missing evidence in a new session alone is not proof that work is outstanding.
- **Keep boundaries explicit:** Document ownership and interfaces for cross-stack dependencies and preserve independent tenant lineage.

## Evidence and status vocabulary

Use separate, evidence-linked statuses where applicable:

`EMAIL_SENT`, `EMAIL_DELIVERED`, `EMAIL_ACKNOWLEDGED`, `HANDOFF_RECEIVED`, `IMPLEMENTATION_COMPLETE`, `TESTED`, `INJECTED`, `DEPLOYED`, `LIVE_VERIFIED`, `SEALED`, `BLOCKED_WITH_EVIDENCE`, `NOT_VERIFIED`, and `NOT_STARTED`.

Label owner attestations, locally inspected artifacts, and independent verification distinctly. A test result does not establish deployment; deployment does not establish live verification. Counts of messages, campaign directories, or published packages are inventory figures, not proof of distinct completed deployments.

## Protected platform boundaries

The following controls are mandatory for work in this ecosystem:

- This README does not authorize production infrastructure changes.
- No blind `kubectl apply`, K3s restart, or DNS, SSL, certificate, or routing mutation.
- Do not introduce Docker or PM2 where the platform’s zero-Docker/PM2 requirement applies.
- Do not replace Q-AXIS, image, WASM, or cryptographic components.
- **Card 7 is protected.** Guard evidence and passing tests do not authorize bridge execution, dispatcher or guard modification, arming, or dispatch. These require separate explicit owner authorization.
- **DSWF-RWA is complete and sealed per owner confirmation.** Its live ledger snapshot is a separate evidence task. Do not mutate the ledger.
- **v:M3D identities** `CAR3:COMMAND`, `R-WELL`, `PARA:SPH3RR3`, and `VHMSS` are owner-attested active. Per-slot runtime artifacts are an additional evidence task; their absence does not negate the attestation.
- Preserve N3X:IMAG3 registration and inventory evidence, the corrected **9D** designation, QUANTAL’s intentional zero-Docker/PM2 posture, R3X acceptance evidence, and accepted A3GIS/Q-AXIS results. Record discrepancies without discarding accepted evidence or rebuilding completed components.
- Preserve Club Saditty as an independent tenant lineage and retain Boom Boom Room Live predecessor artifacts.
- Do not introduce localhost as a live endpoint in inventories.
- Do not add generic external AI or coding agents as platform dependencies.

## Owner-host evidence gates

Track these as separate evidence or authorization gates. They do not invalidate unrelated completed work:

1. DSWF-RWA live ledger snapshot.
2. Card 7 arming or dispatch, requiring separate owner authorization.
3. v:M3D per-slot runtime artifacts.
4. Full four-drive coverage.

Use `BLOCKED_WITH_EVIDENCE` only when a specific blocker and supporting evidence are recorded. Otherwise use `NOT_VERIFIED` or the appropriate status. Distinguish inaccessible owner-host paths from owner-attested results.

## Development and contribution workflow

Before adding executable components, document the actual language and runtime, dependency manager, verified setup and test commands, configuration requirements, and supported deployment target. Do not invent commands or claim that suggested directories or workflows exist.

For each change, identify the affected stack, purpose, authorization, implementation evidence, tests, and operational impact. For cross-stack or architecture changes, update the applicable owner-approved crosswalks and record the decision and alternatives in an architecture decision record. Preserve raw verification outputs, timestamps, exit codes, and checksums when producing evidence.

## License

This project is licensed under the MIT License. See [`LICENSE`](LICENSE) for details.
