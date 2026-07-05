# ekp-uat — ekp 9-Layer Architecture UAT

A Claude Code **skill** that reproduces a 9-layer architecture UAT against an **ekp** (Enterprise Knowledge Platform) deployment, driving the SPA with the playwright MCP as an agent. Each layer produces a result table (✅/❌/⚠️ + evidence) + an ASCII block diagram; a synthesis round rolls up all 9 layers + 2 mainlines with a known-defect regression table.

This is the **ekp-instance-specific** runner. For evaluating a *different* knowledge base, or for cross-KB comparison, use the generic framework in the sibling repo **`kb-uat`** instead.

## What's inside
```
ekp-uat/
├── README.md
├── LICENSE                          # MIT
└── ekp-uat-9layer/
    ├── SKILL.md                     # the skill (install this folder)
    └── architecture/
        └── ekp-architecture.html    # vendored baseline diagram (Build 59, 9 layers + 2 mainlines)
```

## Install as a Claude Code skill
```bash
cp -r ekp-uat-9layer ~/.claude/skills/
```
Then restart Claude Code. The skill appears as `ekp-uat-9layer` (invoke via `/ekp-uat-9layer [loop|single|synth]`).

## Prerequisites
- **playwright MCP** registered (`@playwright/mcp`) with `--storage-state ${EKP_AUTH_STATE} --ignore-https-errors`. First login is headed so the httpOnly-cookie session persists.
- **A valid ekp session** — the eval account holds role `knowledge_creator` (non-admin). Audit/Admin surfaces are recorded as ⚠️, never FAIL.
- **Environment variables** (defaults suit a local clone):

  | Var | Default | Meaning |
  |---|---|---|
  | `EKP_HOST` | *required* | ekp deployment origin |
  | `EKP_AUTH_STATE` | `./.ekp-auth.json` | playwright storage-state file |
  | `EKP_UAT_OUT` | `./out` | output dir (report, state, screenshots) |
  | `EKP_SOURCE_REPO` | *optional* | ekp source repo, for manifest-hash pinning |

## Modes
- `single` (default) — run one layer from `loop-state.json`, advance state. Resumable.
- `loop` — self-advancing 12-min cron iterator (state file driven); runs all 9 + synthesis in ~2h, then `CronDelete`.
- `synth` — synthesis round only (tally + defect regression + baseline drift summary + overview diagram).

## v1.1.0 changes (2026-07-05)
- **Auto-login fallback**: Bootstrap now checks project memory for credentials → auto-fills login form → asks user only if no credentials found.
- **Assertion failure handling (hard rule)**: failed assertions record ❌ and continue; only auth expiry or MCP unavailability stops execution.
- **Baseline drift detection (hard rule)**: observations that differ from baselines are recorded as `⚠️ BASELINE-DRIFT` with expected-vs-actual evidence, summarized in synthesis.
- **Updated baselines**: D1 (PERSISTS-PARTIAL), D2 (DEGRADED — cross-language recall works but ranking suboptimal), N1 (SPA-FALLBACK instead of nginx 405).

## Verification
A successful run leaves: `out/report.md` with 9 layer sections + synthesis (each table + diagram + screenshot ref); `out/loop-state.json` = `{"layer":10,"phase":"done"}`; ≥9 screenshots; `CronList` empty. See the `## Verification` and `## Test` sections in the SKILL.md.

## Bias / scope note
This skill tests **one** ekp instance by **ekp's own** 9-layer architecture. The output is **structured observational testimony, not measurement** — no normalized score. ekp's auth model (httpOnly cookie → rotating JWT), endpoints, and defect baselines (D1–D3 / N1–N6) are ekp-instance data, not a universal contract.

## License
MIT — see [LICENSE](LICENSE).
