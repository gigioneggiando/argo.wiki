# Private context packs and review questions

Source code cannot settle every deployment, role, IAM, or business-logic assumption. An optional,
bounded JSON context pack lets an operator provide those claims with provenance. Argo validates
the schema and rejects credential-like content before any model call. Raw context is used only in
offline model prompts and is excluded from saved audit prompts, reports, drafts, public
corroboration, and the artifact API. Treat the run directory and local memory store as private.

Use `--context-pack PATH` with `argo pipeline`. Context is a claimed input, never source evidence;
the validation stage must still re-check any security claim.

With `--questions`, Argo creates a private, deterministic queue for architecture-shaped
uncertainties already present in recon or findings. Questions do not call another model or pause an
unattended run. Reports expose IDs and counts, not the private question or answer text.

`argo answer-question` records an answer only with provenance. The answer becomes a claimed,
same-revision memory fact and marks dependent findings for re-validation. Their stale drafts are
suppressed until validation is rerun; an answer alone cannot promote proof.

## Related

- [[Revision-bound Target Memory|Feature-Target-Memory]]
- [[Evidence Contract|Feature-Evidence-Contract]]
- [[Context-preserving Incremental Review|Feature-Incremental-Review]]
- [[CLI Reference|CLI-Reference]]
