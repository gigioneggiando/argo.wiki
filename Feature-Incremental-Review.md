# Context-preserving incremental review

`--incremental-base <Git ref>` asks Argo to prioritize a change without turning the diff into a
security boundary. Before recon, Argo records the base-to-HEAD file changes, candidate symbols in
changed files, and a bounded textual neighborhood of related files. It also classifies prior
target-memory facts as retained at the exact revision, directly invalidated, or stale/unproven.

The plan is a prioritization aid: recon and audit retain read-only access to the full repository.
Unchanged files and facts are not presumed safe, and the textual neighborhood is not a call graph
or proof of reachability. The base must resolve to an ancestor of the acquired repository HEAD.

The feature is opt-in and available through `argo pipeline --incremental-base BASE`.

## Related

- [[Revision-bound Target Memory|Feature-Target-Memory]]
- [[Architecture]]
- [[CLI Reference|CLI-Reference]]
