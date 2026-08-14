# Feature: ASan/UBSan PoC Generation (opt-in, sandboxed, C/C++ only)

Turns an already-verified C/C++ memory-safety finding into a **real AddressSanitizer/UBSan crash
trace** — across every C/C++ campaign so far (nanomq, open62541, coturn), hand-writing this minimal
harness has been the single most time-consuming manual step per disclosure, and the resulting crash
trace is consistently the most credibility-boosting artifact a report can carry.

**Status: opt-in** (`--asan-poc`, default off) and **best-effort** — a finding that can't be
isolated this way, isn't C/C++, or carries no memory-safety CWE is skipped, never refuted. It runs
**after `verify`**, on findings that already survived the full triage chain, since a harness attempt
is comparatively expensive and that's the right cost/value tradeoff (the same reasoning that puts
[Runtime Verification](Feature-Runtime-Verification) and [Live Verification](Feature-Live-Verification)
late in the sequence too).

## Deliberately narrow by design — not a general PoC generator

Automating an arbitrary target's arbitrary build system (CMake/Make/MSVC/Cargo/...) was flagged as
high engineering risk before this was built — "a generic version risks being mostly build failures
unless heavily engineered." V1 targets only the case that's actually tractable: a **single
translation unit** that `#include`s the real vulnerable source file(s) directly and compiles
standalone, never attempting to drive a third-party build system. Everything outside that degrades
to an honest, logged skip — never a silent failure, matching the downgrade-don't-delete philosophy
used everywhere else in Argo.

## The near-zero-cost gate

Before spending anything: the finding's CWE must be in a curated memory-safety set (buffer/stack/
heap overflow, OOB read/write, use-after-free, double-free, type confusion, ...) **and** every
`affected` reference must be a `.c`/`.h`/`.cpp`/`.hpp`/`.cc`/`.hh` file. Everything else short-
circuits to zero LLM/compile cost — most findings on most targets (anything not C/C++) never spend a
cent here.

## The model's constrained role: author a harness, never compile or run it

1. **Harness-authoring session** (offline, one per finding, full read-only repo access — no excerpt
   budget, the model needs to trace real headers/dependencies) — writes `harness.c` (`#include`s the
   actual vulnerable source directly, constructs the input described in the finding's
   `exploit_scenario`, calls the real function) and `NOTES.md` (which file(s) it pulled from and why
   it believes this is a faithful, minimal repro).
2. **Compile + execute is a fixed, non-LLM executor** — the model never compiles or runs anything
   itself. `clang -fsanitize=address,undefined -g -O0` inside a `--network=none` Docker container,
   then the compiled binary runs in the same sealed container. No Docker on PATH → the whole stage
   logs once and no-ops.
3. **Verdict parsing is pure deterministic regex** over the captured output, matching
   `ERROR: (AddressSanitizer|UndefinedBehaviorSanitizer): ...` — never a model judgment call:
   - `confirmed` — a real sanitizer match.
   - `not_reproduced` — clean exit, no match. **Does not refute the finding** — a failed harness
     attempt says nothing definitive.
   - `crashed_no_sanitizer_output` — non-zero exit/signal but no sanitizer-prefixed line — still real
     evidence, just less detailed.
   - `not_attempted` — compile or timeout failure, with the reason logged; never retried with a
     different build strategy (that's the deliberate V1 boundary).

## In the report

`harness.c`, `NOTES.md`, and the full compile/run logs land in `runs/<id>/asan_poc/<finding_id>/` —
a human can take `harness.c` straight into a disclosure. Each finding's
`validation.asan_poc` block (verdict, sanitizer summary, crash trace, harness path) attaches
alongside its existing verdict; a harness attempt never overwrites or downgrades the finding's own
verdict.

## Moderation-flagged harness sessions get the same recovery path as everything else

Writing code that deliberately triggers a memory-safety bug is exactly the kind of request a
backend's own safety classifier can flag, even for fully authorized research against an
already-permissioned target — confirmed live on both sides: Codex's `"flagged for possible
cybersecurity risk"` and, separately, Claude's own `"...safeguards flagged this message..."`
refusal. Both are classified identically and get the same same-backend, neutral-register retry
described in [Multi-Backend](Feature-Multi-Backend)'s resilience section — this stage doesn't have
its own bespoke recovery logic, it just plugs into the shared one.

## Honest real-world result, not just the mock-tested happy path

A Docker-gated end-to-end test proves the deterministic half works for real: the mock LLM emits a
genuine textbook heap-buffer-overflow one-liner as `harness.c`, and real `clang -fsanitize=address`
inside the sandbox genuinely catches it — zero token cost, proving the compile/run/parse pipeline
end-to-end. A **real** comparison run against two already-disclosed findings with existing
hand-written PoCs (nanomq's SCRAM overflow, open62541's TPM AES-CTR truncation) is more mixed: across
several real attempts, the recovery mechanics above (classification → neutral retry → cross-backend
fallback) fired and worked correctly every time, but none produced a working harness on the first
pass — each attempt hit a different wall (a genuine refusal, a transient upstream `529`, backend CLI
flakiness). Worth budgeting for the recovery chain to actually get exercised on a real disclosure,
rather than assuming a harness lands on the first try for an adversarial-sounding finding.

## Related

- [Deep Verify](Feature-Deep-Verify) — the independent re-derivation this stage's input findings
  already survived before a harness is ever attempted.
- [Runtime Verification](Feature-Runtime-Verification) — the same "fixed executor, not the model"
  and sealed-sandbox principles, applied to an HTTP-level PoC instead of a compiled harness.
- [Multi-Backend](Feature-Multi-Backend) — the shared failure-classification and neutral-register
  recovery path this stage's harness sessions rely on.
