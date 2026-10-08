# Revision-bound target memory

Argo can retain short, structured target facts between runs: entry points, identities, trust
boundaries, invariants, baselines, false leads, prior findings, fixes, and unresolved questions.
Each fact records provenance, visibility, confidence, the observed commit, and freshness.

Memory is a private local JSON store, not a source cache or code graph. A fact seeds recon only
when the new run is pinned to the same commit. A changed or unknown revision makes it stale until
the source is checked again. The run snapshot distinguishes facts available before recon from
facts captured during it. Mock runs bypass persistent target memory so fixture output cannot
contaminate a real target's store.

Target memory is context, never proof. Validation and evidence gates still have to establish each
finding from the current source. The store can be disabled or placed elsewhere through
`PipelineConfig.target_memory_enabled` and `target_memory_dir`.

## Related

- [[Context-preserving Incremental Review|Feature-Incremental-Review]]
- [[Private Context Packs and Review Questions|Feature-Context-Packs-and-Review-Questions]]
- [[Architecture]]
