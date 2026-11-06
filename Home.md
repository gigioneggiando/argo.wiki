# 👁️ Argo — LLM-native static vulnerability detection

> *Argus Panoptes, the all-seeing watchman — a hundred eyes on your code.*

Argo finds security vulnerabilities in **source code** by driving an LLM as the analyst — it reads
the code the way a human auditor would, rather than matching rules against a graph. Point it at any
codebase — a **local folder**, a private repo, or a public one — and it produces a reviewable
vulnerability report.

The core idea: start from reusable general prompts and **automatically enrich** them with
target-specific context (stack, endpoints, docs, advisory history), so every audit runs with
tailored prompts instead of generic ones. It runs on whatever you have: **Claude Code**, the
**Codex CLI** (OpenAI), the **Gemini CLI** (Google), **Mistral** (API or Vibe CLI), or a **local
open-source model** (Ollama, LM Studio, vLLM).

![End-to-end pipeline flow](https://raw.githubusercontent.com/gigioneggiando/argo/main/docs/diagrams/pipeline_flow.svg)

## Where Argo sits

Argo is an **LLM-native SAST** — a complement and alternative to rule-based static analyzers
(CodeQL, Semgrep): nothing to write (no queries, no rule packs), and it catches logic/authorization
bugs that fixed patterns miss, at the cost of being *probabilistic* rather than exhaustive (see
[[Design Decisions|Design-Decisions]]). It is **source-static by default**. Optional ASan/runtime
work executes only an isolated, egress-blocked copy; live verification is a separate authorized,
scope-locked mode. It is not a fuzzer or symbolic executor.

**Bug-bounty triage is one specialized mode** (scope/RoE ingest, submission drafts, cross-run
resubmission tracking), not the whole tool — see [[Two Modes|Two-Modes]].

## Start here

New to Argo? Read in this order:

1. [[Getting Started|Getting-Started]] — install, first run, the zero-cost modes.
2. [[Two Modes|Two-Modes]] — general code audit vs. bug-bounty triage.
3. [[Architecture]] — the module map and the 5+ pipeline stages.
4. [[Guardrails & Safety|Guardrails-and-Safety]] — the non-negotiable rules, and exactly where
   they're enforced in code.

## What Argo does, one page per feature

| Feature | What it buys you |
|---|---|
| [Threat-Informed Audit](Feature-Threat-Informed-Audit) | Opt-out web OSINT (CVEs, advisories, project history) feeds the audit before it starts. |
| [Archetype-Driven Prompts](Feature-Archetype-Driven-Prompts) | Classifies the software first, then writes custom, ground-truth-baked audit prompts for it. |
| [Adversarial Validation](Feature-Adversarial-Validation) | A second model tries to *refute* every finding before it survives. |
| [Evidence Contract](Feature-Evidence-Contract) | Deterministically separates technical proof, claim status, and maintainer disposition before reporting. |
| [Revision-bound Target Memory](Feature-Target-Memory) | Reuses private, provenance-carrying target facts only at the exact source revision. |
| [Incremental Review](Feature-Incremental-Review) | Uses a diff to prioritize a full-context review and explicitly track stale or invalidated facts. |
| [Attack-path Composition](Feature-Attack-Path-Composition) | Composes only exact, evidence-backed capability links with matching security context. |
| [Private Context Packs and Questions](Feature-Context-Packs-and-Review-Questions) | Imports bounded, provenance-bearing architecture context and queues unresolved assumptions privately. |
| [Docs & History Corroboration](Feature-Docs-and-History-Corroboration) | Cross-checks survivors against the project's own docs and VCS history. |
| [Second Opinion](Feature-Second-Opinion) | Opt-in: N independent blind recon+audit passes, merged in before validate — recovers misses, corroborates hits. |
| [Deep Verify](Feature-Deep-Verify) | Opt-in: one full session per finding independently re-derives it from source and reasons across the whole survivor set — split/merge/correct. |
| [Design-Aware Impact Discipline](Feature-Design-Aware-Impact-Discipline) | Injects the vendor's accepted-by-design behaviors; blocks reflexive over-claiming. |
| [Multi-Backend](Feature-Multi-Backend) | Same pipeline on Claude Code, Codex, Gemini, Mistral, or a local/OSS model — plus multi-account fallback. |
| [Remediation & Fixes](Feature-Remediation-and-Fixes) | Opt-in: proposes a patch per finding and verifies it compiles on an isolated copy. |
| [Interrogation Chat](Feature-Interrogation-Chat) | Ask "why didn't you find X?" — with a real re-validation path, not just a chatty answer. |
| [Runtime Verification](Feature-Runtime-Verification) | Opt-in: boots the OSS target in a sealed sandbox and confirms findings with a real HTTP PoC. |
| [Live Verification](Feature-Live-Verification) | Opt-in, authorized-only: bounded, in-scope, read-only requests against the program's real hosts. |
| [ASan PoC Generation](Feature-ASan-PoC) | Opt-in, C/C++ only: the model writes a minimal harness, a fixed non-LLM executor compiles and runs it under AddressSanitizer in a network-isolated container — a real crash trace instead of a hand-written PoC. |
| [Benchmarks & Costs](Feature-Benchmarks-and-Costs) | Precision/recall/F1 against labeled suites, paired with real triager accept-rate and observed cost. |
| [Web UI](Feature-Web-UI) | Paste a program, point at a repo, watch the run live, read the results — no CLI needed. |

## Reference

- [Guardrails & Safety](Guardrails-and-Safety) — the constraints enforced in code, with a capability map.
- [CLI Reference](CLI-Reference) — every command and flag.
- [Vulnerability Class Index](Vulnerability-Class-Index) — the archetype-keyed vuln-class reference injected into recon.
- [Glossary & FAQ](Glossary-and-FAQ) — terms and common questions.
- [Design Decisions](Design-Decisions) — why Argo is LLM-direct with no CPG/taint engine.
- [Roadmap](Roadmap) — what's shipped and what's deferred.
- [Releases](https://github.com/gigioneggiando/argo/releases) / [Changelog](https://github.com/gigioneggiando/argo/blob/main/CHANGELOG.md) — Argo follows [Semantic Versioning](https://semver.org/), currently pre-1.0 (the CLI/config/API surface isn't stable yet).

## Principles (read this before pointing Argo at anything)

Argo is for **authorized** security review only — your own code, bug-bounty programs with safe
harbor, CTFs, or research. Three constraints are enforced in the orchestrator, not left to the
prompts: it never auto-submits, it never contacts a live host by default, and the repo is always
mounted read-only. Full detail: [[Guardrails & Safety|Guardrails-and-Safety]].

## License

Apache License 2.0. Argo is **detection-only**; you are responsible for staying within the scope
and rules of engagement of any program you point it at.
