# VERITAS CONTINUUM Ω — 2026-11-30
Concept proposal, not verified novelty or performance.

## Current evidence
- IETF RFC 9943 (June 2026): https://www.rfc-editor.org/info/rfc9943/ — signed statement transparency, not truth verification.
- SLSA 1.2: https://slsa.dev/spec/v1.2/ — source/build provenance.
- Wasmshield (September 2026): https://doi.org/10.1016/j.sysarc.2026.103831 — recursive component integrity, reported compilation overhead ~42%; not physical safety.
- MBOM-PQC (May 2026): https://doi.org/10.3390/systems14050593 — proposed quantum-resistant model lineage.

## Research hypotheses and falsification
1. Revocable assurance graph: invalidate dependent claims upon evidence withdrawal; test transitive and cyclic dependencies.
2. Composition obligation compiler: detect incompatible interface bounds; test individually valid but jointly invalid components.
3. Epistemic separation: distinguish signatures, proofs, measurements and approval; reject signature-only truth claims.
4. Privacy-preserving provenance: disclose minimal authorization metadata; test leakage and withdrawal.
5. Counterfactual public benefit: compare against nondeployment and cheaper alternatives; reject unmeasured regeneration claims.
6. Recovery certificates: test bounded rollback and recovery costs; reject unsupported reversibility.
7. Cryptographic agility: verify algorithm migration and key compromise handling; no claim of quantum-proof security.
8. Offline assurance: verify supported certificates without network; measure cost on low-resource devices.
9. Independent dissent: preserve conflicting evidence and prevent silent overwrite.
10. Evidence expiry: enforce scope and time bounds; test stale evidence rejection.

## 60-day pilot
Synthetic clean-water monitoring assurance, no operational safety decisions. Compare static manifests against dependency-aware invalidation on a seeded fault suite. Measure false acceptance, false rejection, runtime, memory, update latency and reproducibility. Kill criterion: any seeded critical invalidation silently accepted, or no measurable advantage over baseline after tuning. Budget estimate $0–500 plus labor. No simulations executed in this research entry. Publish failures and unresolved issues. No claimed SLSA or SCITT compliance until audited.
