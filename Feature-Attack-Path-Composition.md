# Evidence-gated attack-path composition

`argo compose --run RUN_ID` writes a deterministic, review-only `attack_paths.json` from the
run's normalized findings. It does not ask a model to invent a narrative between unrelated bugs.

An edge is eligible only when both findings are active and source-supported; the first finding's
declared capability exactly matches the second one's precondition after punctuation/case
normalization; and attacker start, principal, tenant, deployment, and configuration context match
and are not unknown. Paths are bounded, carry supporting evidence IDs, and include an input
fingerprint so stale compositions are omitted from a later report.

No edge means no path. Composition never changes individual findings, severity, proof level, or
submission status. Review a generated path manually; the artifact is not proof of end-to-end
exploitability.

## Related

- [[Evidence Contract|Feature-Evidence-Contract]]
- [[Architecture]]
- [[CLI Reference|CLI-Reference]]
