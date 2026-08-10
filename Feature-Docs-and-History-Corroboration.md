# Feature: Docs & History Corroboration

**What it is.** After validation, this stage cross-checks each **surviving** finding against the
project's own **documentation** and the source repo's **VCS history** (commits, releases,
advisories) over public web OSINT — using `--docs-url`/scope links + the repo URL if given, else
searching for them.

This automates the two false-positive modes vendors push back on most in real disclosures:
**"already fixed"** and **"documented by design"**.

## What it does with a finding

- A finding the docs describe as **intended behavior** is downgraded to `design_accepted` (kept,
  flagged) — not silently dropped, so a human reviewer can still see and override the call.
- A finding already **patched in a newer commit** than the one Argo analyzed is moved to a
  `fixed_upstream` appendix in the report, rather than being reported as if it were still live.
- Everything else stays `corroborated`.

## How it's gated

- **Opt-out, on by default** — `--corroborate/--no-corroborate`. Forced off for `--smoke` and
  brief-less local reviews (those stay 100% offline).
- **One of exactly two networked stages** — the other is [[Threat-Informed Audit|Feature-Threat-Informed-Audit]],
  which runs *before* recon instead of after validation.
- **No repo access** — the networked session receives the relevant code as read-only *excerpts in
  the prompt*, never a live mount. It also mines the project's issue tracker for prior "by
  design"/"wontfix" verdicts, since real vendor replies showed those calls often live in closed
  issues, not docs.
- **Never touches the program's live in-scope hosts.**
- **Best-effort** — a failure here leaves a finding `unknown` rather than aborting the run.

## Batching

Survivors are batched (default 8 per session, same rationale as validation's batching) into shared
corroboration sessions.

## Self-consistency backstop

The model corroborating a finding occasionally writes a rationale that itself asserts
vendor-confirmed/documented intent while the structured verdict it returns alongside that same
rationale still says `corroborated` — a real self-contradiction, not a hypothetical (this happened
on real findings and nearly shipped them as new vulnerabilities before a human caught it by hand).
A deterministic, high-precision check now catches this and corrects the verdict to
`design_accepted` — but never silently: the model's original call is preserved and surfaced in the
report with an explicit "auto-corrected" note, so a human reviewing before disclosure can double-check it.

## Why this exists (the calibration behind it)

This stage was directly motivated by real vendor disclosure replies: reporting a bug that was
already patched upstream, or a behavior the vendor's own docs (or an old GitHub issue) call
intentional, is the fastest way to lose credibility with a maintainer. Corroborate closes that gap
automatically, before a human ever drafts a report.

## Related

- [[Adversarial Validation|Feature-Adversarial-Validation]] — the stage immediately before this one.
- [[Design-Aware Impact Discipline|Feature-Design-Aware-Impact-Discipline]] — the audit-time
  counterpart (accepted-risks + by-design priors), catching the same false-positive classes earlier,
  before a finding is even written.
