# Evidence contract

Argo's evidence gate runs deterministically immediately before reporting. It does not call a model,
execute code, send a request, or change the native validation/runtime/live artifacts.

It turns each survivor into an additive, reviewable contract:

- the exact claim, attacker start, preconditions, and capabilities gained;
- open or satisfied proof obligations and remaining uncertainty;
- short evidence records pointing back to their native artifact;
- three separate judgments: technical `proof_level`, `claim_status`, and
  `external_status`.

Those judgments are intentionally not one score. A maintainer acceptance is useful external
feedback, but is not source or runtime proof. Conversely, a technical contradiction can make a
claim `refuted` or `conflicted` without deleting the record.

## Conservative promotion

Static support needs a current surviving source flow. Independent support needs a claim-specific
deep re-derivation. Runtime or live support needs an explicit interpretation and a captured,
in-scope observation. A probe merely matching an expected status does not promote proof, and raw
HTTP bodies are not copied into the normalized record.

The currently reserved `end_to_end_proven` level has no automatic path. It will only be enabled
with deterministic criteria and measured examples.

## Freshness and drafts

The gate records a claim/revision/native-artifact snapshot. If the claim or revision changes while
the artifact does not, it marks that evidence stale for review. Findings are retained in
`REPORT.md`; unresolved consistency errors, conflicts, or a rejected current-run disposition
suppress submission and PR drafts.

Legacy runs remain readable: the contract is rebuilt additively whenever `argo report` runs.
Resuming a pre-contract run regenerates both the evidence and report stages.

## Related

- [[Architecture]]
- [[Determinism & Anti-Hallucination|Determinism-and-Anti-Hallucination]]
- [[CLI Reference|CLI-Reference]]
