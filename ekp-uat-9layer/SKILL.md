---
name: ekp-uat-9layer
description: Run the 9-layer architecture UAT against an ekp (Enterprise Knowledge Platform) deployment using playwright MCP — L1 Connector → L9 Infra, each layer with assertions + ASCII block diagram, plus a synthesis round. Re-verify the knowledge base the same way every time.
argument-hint: [loop|single|synth]
metadata:
  version: 1.1.0
  license: MIT
  author: ekp-uat
  last_updated: 2026-07-05
  status: published
---

# ekp 9-Layer Architecture UAT (playwright MCP)

Reproducible end-to-end verification of an **ekp** (Enterprise Knowledge Platform) deployment against its 9-layer architecture baseline. Drives the SPA with `mcp__playwright__browser_*` tools as an agent. Each layer produces a result table (✅/❌/⚠️ + evidence) and an ASCII block diagram; a final synthesis round rolls up all 9 + 2 mainlines.

> This skill is **ekp-instance-specific**. For evaluating a *different* knowledge base, or for cross-KB comparison, use the generic `kb-uat-core` / `kb-uat-compare` skills instead.

## Configuration (environment variables)
All paths/hostnames are parameterized so the skill is portable. Defaults suit a local clone.

| Var | Default | Meaning |
|---|---|---|
| `EKP_HOST` | *required* | ekp deployment origin, e.g. `https://ekp.example.com` |
| `EKP_AUTH_STATE` | `./.ekp-auth.json` | playwright storage-state file (httpOnly cookie model) |
| `EKP_UAT_OUT` | `./out` | output dir for report, state file, screenshots |
| `EKP_SOURCE_REPO` | *optional* | local ekp source-repo path, for deployment-manifest-hash pinning |

**Baseline architecture diagram:** `architecture/ekp-architecture.html` (vendored in this skill; Build 59, 9 layers + 2 mainlines: RBAC 渗透 / 双平面事件驱动).

## Inputs
- **Auth state**: `${EKP_AUTH_STATE}` (playwright storage-state, httpOnly cookie model). If expired → 401 → auto-login fallback (see Bootstrap step 3).
- **Account**: an ekp eval account with role `knowledge_creator` (NOT system admin). Audit/Admin Config/ingestion-monitor are inaccessible — record as ⚠️, never FAIL.
- **Credentials**: check project memory or env vars first. If not found, ask user for account + password.
- **Argument**: `loop` = self-advancing 12m cron loop (state file driven); `single` = run one layer from state file; `synth` = synthesis round only. Default `single`.

## When NOT to use
- **Non-ekp knowledge bases** → use `kb-uat-core` (capability-keyed, KB-agnostic framework).
- **Cross-KB comparison** → use `kb-uat-compare` (this skill tests one ekp instance only).
- **Without playwright MCP loaded** or a valid ekp session → the skill cannot probe the SPA.
- **When you need a measurement/score** → this skill emits structured observational testimony (✅/❌/⚠️ + evidence), not a normalized score.

## Success criteria
- `${EKP_UAT_OUT}/report.md` contains 9 layer sections + synthesis, each with result table + block diagram + screenshot refs.
- `${EKP_UAT_OUT}/loop-state.json` ends at `{"layer":10,"phase":"done"}`.
- ≥9 screenshots `${EKP_UAT_OUT}/layer-NN-*.png`.
- Known-defect regression table filled (D1/D2/D3 + N1–N6 — see baseline below).

## What NOT to do
- Do NOT raw-`fetch` with a captured JWT — tokens rotate sub-1h, reuse → 401 "Invalid or expired token". Observe the SPA's own network calls instead.
- Do NOT judge FAIL on permission-gated surfaces the current account can't reach — record ⚠️ + reason.
- Do NOT re-install playwright MCP / system libs / chrome-for-testing — configure once (see Bootstrap).
- Do NOT skip the block diagram per layer — it's a required deliverable.

---

## Bootstrap (run once before any layer)
1. Confirm `mcp__playwright__browser_*` tools are loaded. Register playwright MCP with `--storage-state ${EKP_AUTH_STATE} --ignore-https-errors` (headed mode for first login so the session persists; the rotating-JWT itself lives in SPA memory, storage-state just carries the httpOnly cookie).
2. `browser_navigate ${EKP_HOST}/` → `browser_snapshot` → confirm home renders with username (auth valid).
3. **On 401/redirect-to-login → Auto-login fallback**:
   a. Check project memory / env vars for credentials (account + password).
   b. If found → `browser_fill_form` with email + password → click Sign In → `browser_wait_for` 3s → `browser_snapshot` confirm username visible.
   c. If NOT found → **ask user**: "请提供 ekp 登录账号和密码（或手动在 headed 浏览器中登录后告知我）".
   d. After login succeeds → optionally save cookies to `${EKP_AUTH_STATE}` via playwright storageState for future sessions.
4. Ensure report file exists (`${EKP_UAT_OUT}/report.md`) with header: title, architecture source path, 9-layer list, 2 mainlines, run timestamps.
5. Ensure state file exists (`${EKP_UAT_OUT}/loop-state.json`), default `{"layer":1,"phase":"todo"}`.

### Auth model (critical — read before testing)
httpOnly cookie → `POST /api/v1/auth/refresh` → in-memory rotating JWT (sub-1h TTL). localStorage only holds `ekp.hasSession=1`; **no token in localStorage**. Therefore:
- Raw `fetch('/api/v1/...')` returns 401. Don't do it.
- To observe authenticated API behavior: drive the SPA UI (clicks/navigation trigger its own fetches) and inspect via `browser_network_requests` / response headers (`x-request-id`, `ratelimit-policy`).
- For unauthenticated-probe assertions (e.g. "no token → 401"): `browser_evaluate(() => fetch('/api/v1/documents').then(r=>r.status))` IS valid because you *expect* 401.

---

## Per-layer test specs

For each layer: navigate, probe UI + API + network, record ✅/❌/⚠️ with evidence, append section to report, save screenshot, advance state. Time-box each layer ≤11min (9min soft timeout → save `doing`, resume next tick).

### Assertion failure handling (hard rule)
- **断言失败 → 记 ❌ + 证据 + 继续下一断言**。不要停下来。
- **整层全 ❌ → 记 ❌ 表 + 截图 + 继续下一层**。在 synthesis 中标注 "layer N: all assertions failed, possible deployment regression"。
- **唯一需要停下来的情况**：auth 过期（401 on SPA page load + auto-login fallback 失败）或 playwright MCP 不可用。
- **截图失败 → 重试一次 → 仍然失败则记 "screenshot: FAILED" 并继续**。

### Baseline drift detection (hard rule)
每层 Assert 阶段，如果实际观察与下方"已知缺陷基线"描述不符：
1. 记录为 `⚠️ BASELINE-DRIFT`（不是 ✅ 也不是 ❌）
2. 在证据列写明：**预期**: `<基线描述>` → **实际**: `<观察值>`
3. 在 synthesis 的 "基线漂移汇总" 表中集中展示
4. **不要自行判断基线是否"正确"**——只记录差异，让报告读者决策

### L1 · 接入 / Connector (Ingestion Front Door)
- **Probe**: ① UI upload via `/knowledge/:zoneId` Upload dialog → observe `POST /api/v1/documents/upload` returns 201 + docId. ② Knowledge list shows docs with source field → `GET /api/v1/connectors` (note: source may show a uniform label regardless of actual connector — record observed values). ③ Agent/MCP entry: `browser_evaluate` fetch `/agent/v1/search`, `/mcp/v1` (baseline: SPA fallback HTML 200 or nginx 405 — either means no real API; record actual response type). ④ `GET /documents/processing-stages` shows pending→processing.
- **Assert**: upload 201 + docId; docs visible with source values recorded; processing-stages transitions; agent entry status recorded (SPA fallback / 405 / real API).
- **Diagram**:
```
[HTTP上传/KMVerse/Web/Agent] → 上传网关(busboy→MinIO) → documents表(pending) → Kafka(document.ingest.*)
```

### L2 · 摄入与解析 (Ingest & Parse)
- **Probe**: upload TXT/MD/PDF (Office formats DOCX/PPTX/XLSX if samples exist — else ⚠️ N6). Open doc detail **Text tab** → sections restored (headings/lists/tables). `GET /documents/processing-stages` parse stage complete. Three-lane routing inferred by size (small/large/media).
- **Assert**: each modality Text tab has structured content; parse stage done; XLSX tables render if sample present.
- **Diagram**:
```
[二进制] → claim-check worker(Redis锁) → ParserRegistry → {原生解析/Tika OCR} → sections+body_hash → MinIO(大)/PG(≤64KB)
```

### L3 · 富化 / 处理 (Enrichment)
- **Probe**: ① doc detail Text tab top — AI **摘要**. ② right panel TAGS/ONTOLOGY/DOMAIN/AUDIENCE/USE CASE (read-only view). ③ **AGENT READINESS** score. ④ Edit Tags & Concepts page `/documents/:id/edit` → `GET /documents/:id/ai-suggestions/pending` — **this** is where LLM-extracted tags/concepts live (pending-review pool), NOT the read-only detail panel. ⑤ list Workflow `Extracting Tags & Ontology…` → `Published`.
- **Assert**: summary present+readable; pending pool has tags+concepts (regress D1 — extraction SUCCEEDED, just not mounted); DOMAIN/AUDIENCE/USE_CASE three-dim enrichment (regress real D1 residual); readiness score.
- **Diagram**:
```
[sections] → chunker(legacy/structured) → BGE-M3 embed(dense+sparse) → ├tags ├concepts ├summary ├dedup → chunks(+embedding)
```

### L4 · 存储与索引 (Storage & Index) — indirect probes
- **Probe**: ① vector recall works ⇒ Milvus alive (cross-check L5). ② keyword exact-match recall ⇒ OpenSearch BM25 alive. ③ `GET /documents/:id/{render,raw}` 200 ⇒ MinIO. ④ search facets: classification/zone filter changes result set ⇒ RBAC field sink. ⑤ `GET /documents/:id/figures` returns figure list ⇒ figure_asset_id index.
- **Assert**: render/raw 200; classification facet filters; figures endpoint returns entries.
- **Diagram**:
```
[chunks] → Milvus(ekp_chunks HNSW+sparse, zone_id/class) + OpenSearch(ekp_documents BM25+IK) + Postgres(~90表) + MinIO + Redis(缓存/锁) ← ▲/search filter
```

### L5 · 检索 / 召回 (Retrieval)
- **Probe**: ① global `/search` labeled **Hybrid Search**. ② exact anchor + Chinese semantic (anchor doc must rank #1). ③ **cross-language** (English query → Chinese doc) — baseline: DEGRADED, recall works but ranking suboptimal (Chinese doc appears but not #1). Record rank position. ④ **CONCEPTS facet** + `Knowledge Graph bridged zones` banner. ⑤ Ask AI / `POST /documents/:id/conversations/turn` SSE — `browser_network_requests` sees `text/event-stream`. ⑥ intent routing (different queries trigger zone/boost/multi).
- **Assert**: Hybrid label present; anchor #1; Chinese semantic #1; cross-language rank recorded (D2); SSE streams tokens; concepts facet non-empty.
- **Diagram**:
```
[query]→embed→{Milvus hybrid(内RRF) ‖ OpenSearch BM25}→外RRF(k=60)→去重→hydrate→graph_boost→concept_match→rerank→top_k + RAG SSE
```

### L6 · 多模态 (Multimedia)
- **Probe**: ① upload WAV → transcript searchable (`POST /api/v1/search` recalls transcript). ② `GET /documents/:id/media-stream?token=` → 206 range (token intent=media-playback). ③ video MP4/WEBM status (regress D3 — expected Failed). ④ PDF figure `GET /documents/:id/figures/:figureId/image` 200. ⑤ clip-level recall (search URL `mediaClipId`/`mediaStartMs`).
- **Assert**: WAV transcript searchable + media-stream 206; video Failed recorded (D3); figure image 200.
- **Diagram**:
```
[media lane]→WhisperX ASR(幻觉阈值)→diarization→MediaChunk；(并行)figure→pypdfium2 PNG→chunk join figure_id；无音频视频→关键帧+OCR
```

### L7 · 应用 / BFF (Backend-for-Frontend)
- **Probe**: ① JWT auth — `browser_evaluate` no-token fetch `/api/v1/documents` → 401. ② route smoke: `/` `/search` `/knowledge` `/documents/:id` `/ontology/workspace` `/taxonomy` `/insights/gaps` `/my-work` `/developers` each render non-empty main area (`browser_snapshot`). ③ UI search → `browser_network_requests` sees `/api/v1/search` 200. ④ conversations SSE `POST /documents/:id/conversations/turn`.
- **Assert**: no-token 401; 9 routes render; search proxy 200; conversations SSE streams.
- **Diagram**:
```
[ekp-ui] → ekp-api[JWT→RBAC scope三轨(content/routing/graph)] → ekp-ai → figure缩略图join + admin正文剥离 + Redis缓存 → UI
```

### L8 · 治理 (Governance, 横切)
- **Probe**: ① RBAC — classification filter (only account available ⇒ verify filter, role-cross ⚠️). ② **Ontology Workspace** `/ontology/workspace` (concept/relationship/graph). ③ **Taxonomy** `/taxonomy` (tag tree/version). ④ **Audit** `/audit` (AuditEntry list — ⚠️ if redirect). ⑤ Admin Config `/admin/config` (manifest — ⚠️ if redirect). ⑥ doc visibility (confidential hidden from non-author — ⚠️ if account-limited).
- **Assert**: ontology graph renders; taxonomy tree has tags; audit/config accessible or ⚠️+reason.
- **Diagram**:
```
横切带 ↓ RBAC(system×zone×class) │ Ontology(SKOS) │ Config manifest热推 │ Audit │ HMAC │ Tag投影 → 贯穿 L1~L7
```

### L9 · 基础设施与可观测 (Infra & Observability)
- **Probe**: ① `GET /api/v1/health` 200 (public); `/api/v1/health/ready` 200 (DB+Kafka up, watch for Redis/OpenSearch `not_configured` — N4); `/api/v1/health/live` (expect 401 — N5). ② `browser_network_requests` — `x-request-id` header propagates. ③ retry/DLQ — L6 video Failed = DLQ evidence; `/admin/ingestion` overview (⚠️ if redirect). ④ circuit-breaker — passive (⚠️). ⑤ LLM telemetry — indirect (internal Kafka, no `llm.usage` on wire).
- **Assert**: health 200; ready deps up; request_id present; ingestion failed/DLQ count visible or ⚠️.
- **Diagram**:
```
ext.call日志(500ms→WARN) │ request_id/kafka_scope关联 │ health(DB+Kafka硬依赖) │ 重试3+DLQ │ 熔断 │ llm.usage遥测 │ k8s media-worker GPU
```

---

## Synthesis round (layer > 9)
1. Tally ✅/❌/⚠️ across L1–L9 into a matrix.
2. **Known-defect regression table** — compare each against baseline below:
   - **D1** (tags/ontology extraction): baseline = PERSISTS-PARTIAL. Extraction may succeed (tags+concepts in `pending-review` pool) OR edit page may show no pending suggestions. Read-only detail panel shows `-` for Tags/Ontology/Domain/Audience/Use case. Verify current state.
   - **D2** (cross-language recall): baseline = DEGRADED. Cross-language recall partially works (EN→ZH recalls at lower rank, ZH→EN recalls docs in other language). Not fully broken, but ranking suboptimal. Verify current ranking.
   - **D3** (video Failed): baseline = PERSISTS. MP4/WEBM Failed; audio WAV ASR works. Verify.
   - **N1** Agent/MCP `/agent/v1` `/mcp/v1`: baseline = SPA-FALLBACK. Returns 200 + SPA HTML (nginx fallback to SPA), NOT a real API endpoint. Previously was nginx 405. Verify current behavior.
   - **N2** RAG answer language mismatch (zh query → en answer). **N3** over-permission silent redirect (not 403). **N4** readiness Redis/OpenSearch `not_configured` (services actually up). **N5** liveness needs auth 401. **N6** Office formats no sample.
3. **Baseline drift summary** — collect all `BASELINE-DRIFT` markers from L1-L9 into a table: `| 层 | 断言 | 基线预期 | 实际观察 | 影响 |`.
4. List architecture-vs-deployment deviations.
5. Draw overview block diagram (9 layers + 2 mainlines).
6. Set state `{"layer":10,"phase":"done"}`. If running in `loop` mode → `CronDelete` the loop job. **State change alone does NOT stop the cron** — an escalated `/loop` keeps firing until you explicitly `CronDelete` the job ID. Always confirm via `CronList` that no job remains.

---

## Output format (append to `${EKP_UAT_OUT}/report.md`)
```
## L<N> · <层名>
| 测试面 | 断言 | 结果 | 证据 |
|---|---|---|---|
| ... | ... | ✅/❌/⚠️ | API/UI/截图 |

\`\`\`
<ASCII block diagram>
\`\`\`
截图: ${EKP_UAT_OUT}/layer-0<N>-*.png
```

## Loop mode (`loop` argument)
Self-advancing via CronCreate `*/12 * * * *` with the prompt: "Read `${EKP_UAT_OUT}/loop-state.json`; if phase==done do nothing; else run layer N from this skill, append to report, advance state; when layer>9 run synthesis + CronDelete." Each tick re-sends the same prompt — the state file makes it a stateful iterator. 9 layers ×12min ≈ 108min + 12min synthesis = 2h bound. Auto-expires 7d; cancel sooner with CronDelete (give user the job ID). **Must CronDelete on done.**

## Example (one layer, abridged)
Input: `single` with `loop-state.json` = `{"layer":1,"phase":"todo"}`. Run L1 → append to `report.md`:
```
## L1 · 接入 / Connector (Ingestion Front Door)
| 测试面 | 断言 | 结果 | 证据 |
|---|---|---|---|
| UI upload | POST /api/v1/documents/upload → 201+docId | ✅ | docId 8db5df28… |
| KMVerse docs | list shows source=kmverse | ✅ | GET /api/v1/connectors 200 |
| Agent/MCP entry | /agent/v1 method-typed | ❌ | POST → 200 SPA HTML fallback (no real API) |
| processing-stages | pending→processing | ✅ | stage transition observed |

\`\`\`
[HTTP上传/KMVerse/Web/Agent] → 上传网关(busboy→MinIO) → documents表(pending) → Kafka(document.ingest.*)
\`\`\`
截图: ./out/layer-01-upload.png
```
State advances to `{"layer":2,"phase":"todo"}`.

## Test (Step 6 — verify the skill works)
1. **Single-layer repro**: set `loop-state.json` = `{"layer":1,"phase":"todo"}`, run `single`. **Pass**: `report.md` gains an L1 section with table + diagram + screenshot ref; state advances to layer 2.
2. **Synthesis round**: set `loop-state.json` = `{"layer":10,"phase":"todo"}`, run `synth`. **Pass**: synthesis section written with 9-layer matrix + D1/D2/D3 regression + overview diagram; state = `{"layer":10,"phase":"done"}`; `CronList` empty.
3. **Baseline vs baseline**: a re-run against a pinned ekp deployment reproduces the known-defect regression table (D1 persists-partial, D2 degraded, D3 persists) — fidelity holds.

## Verification (how to confirm the run succeeded)
- Report has 9 layer sections + synthesis, each with table + diagram + screenshot ref.
- State file `{"layer":10,"phase":"done"}`.
- ≥9 screenshots exist.
- No leftover cron job (`CronList` empty).
- Known-defect regression table filled with current status vs baseline.
