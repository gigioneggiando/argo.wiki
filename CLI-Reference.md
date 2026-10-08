# CLI Reference

`argo` ≡ `python -m argo.cli`, on any OS.

## Commands

| Command | Stage(s) | Purpose |
|---|---|---|
| `ingest` | 1 | brief + repo → `scope.json` (+ read-only repo copy) |
| `recon` | 2 | `scope.json` + repo → `repo_profile.json` + custom prompts |
| `run` | 3 | per-focus findings JSON |
| `sca` | SCA | dependency manifests → known-vuln pins (opt-out; no-op without manifests) |
| `second-opinion` | — | opt-in: N independent blind recon+audit passes, merged into `findings/` |
| `validate` | 4 | dedup + adversarial validation → `validated_findings.json` |
| `compose` | opt-in | exact-context attack-path review → `attack_paths.json`; never changes findings or severity |
| `questions` | opt-in | rebuild the private, non-blocking architecture question queue |
| `answer-question` | — | record a provenance-bearing answer; affected findings require re-validation |
| `corroborate` | — | opt-out, networked: cross-check vs. docs + VCS history |
| `verify` | — | opt-in, offline: independently re-derive each survivor from source, cross-finding aware → split/merge/correct |
| `asan-poc` | — | opt-in, C/C++ only: model writes a harness, a fixed executor compiles+runs it under ASan/UBSan in a network-isolated container |
| `runtime` | — | opt-in sandboxed runtime verification → `runtime_results.json` |
| `live` | — | ⚠️ opt-in, AUTHORIZED USE ONLY: bounded read-only requests to in-scope hosts |
| `report` | evidence + 5 | refreshes the contract, then writes `REPORT.md` + DRAFT submissions |
| `pipeline` | 1–5 | the whole chain; **stops before any submission** |
| `fix` | 6 (opt-in) | propose + verify a patch per confirmed finding |
| `bench` | 7 | score a labeled suite — precision/recall/F1 by archetype + CWE |
| `serve` | — | run the HTTP API + web UI |

There is intentionally **no `submit` command** — submission is a manual human action.

## Per-command inputs

```bash
argo ingest   --repo PATH_OR_URL [--brief BRIEF.txt] [--links LINKS.txt] [--run RUN_ID]
argo recon    --run RUN_ID
argo run      --run RUN_ID
argo sca      --run RUN_ID
argo second-opinion --run RUN_ID --passes N [--backend BACKEND]
argo validate --run RUN_ID
argo verify   --run RUN_ID [--max-findings N]
argo asan-poc --run RUN_ID [--max-findings N] [--asan-poc-image IMAGE]
argo compose --run RUN_ID [--max-hops 3] [--max-paths 20]
argo questions --run RUN_ID
argo answer-question --run RUN_ID --question rq:ID --answer TEXT --provenance SOURCE
argo report   --run RUN_ID
argo pipeline --repo PATH_OR_URL [--brief BRIEF.txt] [--links LINKS.txt] [--commit SHA] [--dry-run] [--smoke]
argo fix      --run RUN_ID [--no-verify] [--re-audit] [--docker IMAGE] [--build-cmd "CMD"] [--only ID,ID]
argo bench    --suite DIR [--fixes] [--re-audit] [--parallel-cases N] [--ab-audit-model MODEL]
argo feedback [--program P --dedup K --accepted/--rejected [--run R] [--note ...]] | [--import FILE]
argo quality  [--program P] [--runs-dir DIR]
```

- `--brief` — **optional**: omit to audit a local/personal codebase as a source-only review.
- `--repo` — a **local folder path** (need not be a git repo; never pushed anywhere) or a git URL.
- `--commit` — pin `--repo` at a **specific git revision** (reproducible / known-CVE checkout): a URL
  is fetched at that SHA, a local git path is checked out at it. Omit for the default head.
- `--links` — a curated reference-links file, one URL per line, additive to what the model extracts
  from the brief.
- `--run` — reuse an existing run id (auto-generated if omitted).

## Shared options (all commands)

| Flag | Default | Meaning |
|---|---|---|
| `--runner {headless\|codex\|mock}` | `headless` | see [Multi-Backend](Feature-Multi-Backend) |
| `--codex-model MODEL` | — | (runner=codex) omit to use the Codex CLI's own default |
| `--codex-oss` | off | use the open-source provider |
| `--codex-local-provider {ollama\|lmstudio}` | — | which local provider |
| `--audit-model MODEL` | — | override only the Stage-3 audit model |
| `--calibration` | off | force audit → Opus |
| `--budget USD` | none | HARD per-run ceiling |
| `--parallel N` | 3 | max concurrent audit/validate sessions |
| `--runs-dir DIR` | `runs` | root dir for run artifacts |
| `--timeout SECONDS` | 1800 | per-session wall-clock cap |
| `--session-budget USD` | none | per-session cost cap |

## `pipeline`-only options

| Flag | Meaning |
|---|---|
| `--research / --no-research` | Stage-0 web OSINT before recon. **On by default.** See [Threat-Informed Audit](Feature-Threat-Informed-Audit) |
| `--sca / --no-sca` | software-composition analysis between audit and validate. **On by default.** |
| `--second-opinion N` | run N independent blind recon+audit passes, merged in before validate. **Off by default (0).** See [Second Opinion](Feature-Second-Opinion) |
| `--second-opinion-backend BACKEND` | (`--second-opinion`) run the extra passes on a different backend than the primary, for genuine cross-engine diversity. Default: reuse the primary's backend |
| `--corroborate / --no-corroborate` | docs + VCS cross-check after validate. **On by default.** See [Docs & History Corroboration](Feature-Docs-and-History-Corroboration) |
| `--docs-url URL` | pin a docs URL for corroboration (repeatable) |
| `--verify / --no-verify` | opt-in deep-verify after corroborate: one full session per survivor, cross-finding aware. **Off by default** (most expensive stage). See [Deep Verify](Feature-Deep-Verify) |
| `--verify-max-findings N` | (`--verify`) cap how many survivors get a deep-verify session |
| `--accepted-risks FILE` | the vendor's intended/accepted-by-design behaviors — see [Design-Aware Impact Discipline](Feature-Design-Aware-Impact-Discipline) |
| `--incremental-base REF` | opt-in diff-based prioritization before recon; full-repository review remains mandatory. See [Incremental Review](Feature-Incremental-Review) |
| `--context-pack FILE` | bounded private architecture/role/business context with per-claim provenance. See [Private Context Packs and Review Questions](Feature-Context-Packs-and-Review-Questions) |
| `--questions` | opt-in deterministic private question queue after evidence; unanswered questions never pause the run |
| `--asan-poc` (+ `--asan-poc-max-findings`/`--asan-poc-image`) | opt-in, C/C++ only: sandboxed ASan/UBSan PoC generation after verify. **Off by default.** See [ASan PoC Generation](Feature-ASan-PoC) |
| `--runtime` (+ `--runtime-image`/`--runtime-run-cmd`) | opt-in sandboxed runtime verification. See [Runtime Verification](Feature-Runtime-Verification) |
| `--critic-passes N` | completeness-critic re-passes per audit focus. Default 1; `0` disables. |
| `--dry-run` | ingest + recon, then STOP before any audit |
| `--smoke` | de-risked real end-to-end check: cheapest models, one focus, low budget/timeout/caps |

Target memory is enabled by default and is stored privately beside the configured runs directory.
It may be disabled with `PipelineConfig.target_memory_enabled`; only same-commit facts can seed a
run. Attack-path composition is a separate opt-in command (`argo compose`) after the run and
requires exact capability/precondition and context matches.

## `fix`-only options

| Flag | Meaning |
|---|---|
| `--no-verify` | skip the build/compile + no-new-errors check |
| `--docker IMAGE` | run the verify build inside this Docker image |
| `--build-cmd "CMD"` | explicit build/compile command |
| `--only ID,ID` | only fix these confirmed finding ids |

## `bench`-only options

| Flag | Meaning |
|---|---|
| `--suite DIR` | suite directory (`<case>/case.json` + `expected_findings.json`) |
| `--fixes` | also generate + verify patches per case |
| `--ab-audit-model MODEL` | run the suite a second time with this audit model; report the delta |

## Examples

```bash
# Zero-token full-glue test:
python -m argo.cli pipeline --runner mock --brief tests/fixtures/brief.txt --repo tests/fixtures/repo

# Inspect generated prompts before spending:
python -m argo.cli pipeline --dry-run --brief brief.md --repo https://github.com/acme/cms

# Real, cheap end-to-end check (~$1, one focus):
python -m argo.cli pipeline --smoke

# Real run on a high-value target: audit on Opus, hard $20 ceiling, 2 sessions at a time:
python -m argo.cli pipeline --brief brief.md --links links.txt \
  --repo https://github.com/acme/cms --calibration --budget 20 --parallel 2
```

## Related

- [[Getting Started|Getting-Started]] — the quickstart version of this page.
- [[Architecture]] — what each command actually does under the hood.
