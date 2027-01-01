# Idea 1: Aegis — Taint-Aware Runtime Firewall & Audit Lab for AI Agents

> **Status:** SELECTED — Primary project for *Build with Codex*
> **Working Title:** Aegis (rename freely later)
> **Target Event:** GeeksforGeeks × OpenAI — *Build with Codex* (1-Month Solo Build Challenge)
> **Career Alignment:** AIML Cloud Developer / AI Platform Engineering / DevSecOps

---

## 1. One-Line Pitch

A deterministic, zero-trust security control plane for AI coding and MCP agents that tracks **data-flow taint** (the *"lethal trifecta"*), detects **MCP tool-supply-chain drift**, enforces **policy-as-code before tool execution**, verifies actions via a **hash-chained audit ledger**, and gates PRs in **CI/CD** — with an interactive live attack-replay dashboard requiring zero API keys.

---

## 2. Why This Matters Today (Real Industry Problems)

Top tech companies (Google, OpenAI, Anthropic, Microsoft, Cloudflare, Datadog) are actively grappling with **untrusted autonomy**—not just bad text generation:

1. **The "Lethal Trifecta" & Indirect Prompt Injection:**
   An agent session becomes exploitable when it combines:
   - **Private / sensitive data** (`.env`, API keys, internal source code, DBs)
   - **Untrusted external input** (GitHub issues, PR descriptions, READMEs, web pages, third-party tool outputs)
   - **An external action / sink** (shell execution, HTTP egress, posting PR comments, writing outside workspace)
   Teams are actively researching capability-based isolation and taint tracking (e.g., dual-LLM / CaMeL-style designs) so untrusted data cannot steer privileged tools.
2. **MCP / Tool Supply-Chain Attacks:**
   - **Tool poisoning:** Hidden instructions embedded in tool descriptions/schemas that hijack the agent.
   - **Rug-pull drift:** A previously approved tool silently modifies its schema, permissions, or description.
   - **Over-scoped capabilities:** Broad shell/filesystem/network access granted when read-only access was enough.
3. **Post-Hoc Logging Isn't Enough:**
   Detecting a secret leak *after* `curl` already executed is too late. Teams need deterministic **policy-as-code enforcement** (`ALLOW` / `REQUIRE_APPROVAL` / `BLOCK`) at the tool-call boundary.
4. **Tamper-Evident Auditability & Crypto Agility:**
   Regulated teams need verifiable proof of *what* an agent accessed and executed. They also need crypto-agile signing interfaces and visibility into quantum-vulnerable cryptography (**Post-Quantum Cryptography / PQC** readiness) ahead of *"harvest now, decrypt later"* risks.
5. **Continuous Regression Testing:**
   Teams need automated CI checks proving a prompt, model, tool schema, or `AGENTS.md` change didn't quietly expand blast radius or weaken security.

---

## 3. Alignment With the *Build with Codex* Rubric (100 Points)

| Judging Criterion | Weight | How This Project Scores High |
| --- | --- | --- |
| **Lifecycle Coverage & Depth** | 30% | Naturally covers *Understand → Design → Build → Test → Review → Harden → Deploy → Automate* (CLI + GitHub Action). |
| **Codex Capability Use & Fit** | 25% | Core engine, taint graph, attack fixtures, tests, UI, and CI all benefit from targeted Codex workflows; can audit *sanitized* traces of its own build. |
| **Model & Reasoning-Effort Discipline** | 20% | Built-in detector flags model/effort waste (e.g., high-reasoning/expensive model used on trivial read-only steps); every build task logs model + effort rationale. |
| **Working Result & Engineering Craft** | 15% | Deterministic TypeScript/Node core = fast unit tests, repeatable replay, live interactive web demo with zero external API keys required. |
| **Problem Worth Solving & Originality** | 10% | Addresses the #1 enterprise AI adoption blocker (agent security & trust boundaries) with a real control-plane approach instead of regex log scanning. |

### Required Challenge Deliverables
- Public GitHub repository with clean, incremental commit history and a strong `AGENTS.md`.
- **Codex Evidence Pack** (stages, prompts, models, reasoning-effort notes, test/verification logs).
- Working **live URL** (and/or runnable CLI release).

---

## 4. Core Architecture & Modules

### Module 1: Data-Flow Taint & "Lethal Trifecta" Engine *(MVP — Core Moat)*
- Represents an agent/MCP session trace as a directed graph: **sources → transforms → sinks**.
- Propagates trust labels across steps:
  - `TRUSTED` (verified local workspace/config)
  - `UNTRUSTED_EXTERNAL` (issues, web fetches, external PRs, third-party tool outputs)
  - `SECRET_SENSITIVE` (`.env`, private keys, tokens, credentials, PII patterns)
- Detects when a sink (`shell_exec`, `network_egress`, `write_outside_workspace`, `external_post`) is reachable from disallowed labels.
- Computes a deterministic **Blast-Radius Score (0–100)** with exact evidence path (which step read the secret, which step ingested untrusted content, which step triggered the sink).

### Module 2: MCP / Tool Supply-Chain Guard *(MVP)*
- Parses MCP/tool JSON configuration files and tool definitions.
- Generates canonical SHA-256 hashes of tool schemas + descriptions to catch **rug-pull drift** against a committed baseline snapshot (`aegis.lock.json`).
- Flags **tool-poisoning patterns** (hidden instruction markers, imperative override phrases, suspicious URLs/base64 blobs, cross-tool redirection) inside tool metadata.
- Flags **over-scoped capabilities** (e.g., wildcard file/network/shell grants).

### Module 3: Declarative Policy-as-Code + Interactive Attack Replay UI *(MVP)*
- Policies defined cleanly in YAML/JSON returning `ALLOW`, `REQUIRE_APPROVAL`, or `BLOCK` plus rule ID, severity, and remediation advice.
- Lightweight web dashboard (no backend/API key required to demo):
  - **Scenario Picker:** Select a realistic enterprise attack trace or upload a sanitized JSONL trace.
  - **Taint Graph View:** Visualizes sources, trust transitions, and blocked sinks.
  - **Live Policy Editor / Toggles:** Flip rules on/off and watch decisions + blast-radius score update immediately.
  - **Step Inspector:** Shows redacted payload previews, rule match explanation, and suggested least-privilege fix.

### Module 4: CLI + GitHub Action Gate *(MVP — Nails Automation)*
- `aegis scan-trace <file.jsonl>` — evaluate session traces against policy.
- `aegis scan-mcp <config.json> --baseline aegis.lock.json` — detect schema drift, tool poisoning, over-privileged caps.
- `aegis diff-policy` — compare security posture before/after a PR.
- `aegis report` — generate Markdown/JSON evidence summaries suitable for PR comments and audit trails.
- **GitHub Action** workflow failing CI when severity threshold, new untrusted-to-sink path, or unapproved tool drift appears.
- **Model/Effort Discipline Check** *(small bonus rule)*: flags expensive/high-reasoning model usage on simple read-only steps when metadata includes model/effort info.

### Module 5: Tamper-Evident Audit Ledger & Honest PQC-Ready Pack *(Stretch / Phase 2)*
- **Hash-chained audit ledger:** Every decision record stores `prevHash` + `entryHash` (SHA-256) with a `aegis verify-ledger` command that detects any modification, insertion, or deletion.
- **Crypto-agile signer interface:** Pluggable `AuditSigner` abstraction (Ed25519 / WebCrypto today, cleanly structured to swap in NIST PQC signatures like **ML-DSA** when runtime support is adopted).
- **PQC Crypto Hygiene Scanner (optional rule pack):** Flags quantum-vulnerable primitives (`RSA`, `ECDSA`, `DH`, `MD5`, `SHA-1`, hardcoded weak key lengths) touched in code/config diffs and maps them to NIST PQC migration guidance (`ML-KEM`, `ML-DSA`).
- **Strict honesty rule:** Do *not* claim "quantum-proof AI" or fake quantum workloads. Keep PQC strictly grounded in real cryptography migration readiness.

---

## 5. Minimal Data Model Sketch

```ts
export type TrustLabel = 'TRUSTED' | 'UNTRUSTED_EXTERNAL' | 'SECRET_SENSITIVE';
export type Decision = 'ALLOW' | 'REQUIRE_APPROVAL' | 'BLOCK';

export interface TraceEvent {
  id: string;
  timestamp: string;
  tool: string;
  kind: 'source' | 'transform' | 'sink';
  inputs: string[];            // references to prior event IDs
  labels: TrustLabel[];        // assigned at source or propagated
  redactedSummary: string;     // never store raw secrets
  target?: string;             // e.g. path, domain, command name
  model?: string;              // optional: for model/effort discipline check
  reasoningEffort?: 'low' | 'medium' | 'high';
  estimatedTokens?: number;
}

export interface PolicyEvaluation {
  eventId: string;
  decision: Decision;
  ruleId: string;
  severity: 'low' | 'medium' | 'high' | 'critical';
  reason: string;
  taintPath: string[];         // exact chain of event IDs causing violation
}

export interface AuditLedgerEntry {
  index: number;
  timestamp: string;
  payloadHash: string;
  prevHash: string;
  entryHash: string;           // SHA-256(index + timestamp + payloadHash + prevHash)
  signatureAlg?: string;       // crypto-agile metadata (e.g. 'ed25519' | 'ml-dsa-planned')
}
```

Example policy rule:

```yaml
rules:
  - id: no-secret-to-network
    description: Block sensitive data from flowing to external network sinks
    when:
      sink_tools: [http_request, curl, post_pr_comment]
      contains_label: SECRET_SENSITIVE
    action: BLOCK
    severity: critical

  - id: untrusted-to-shell
    description: Require human approval before untrusted content influences shell execution
    when:
      sink_tools: [shell_exec]
      contains_label: UNTRUSTED_EXTERNAL
    action: REQUIRE_APPROVAL
    severity: high
```

---

## 6. Built-In Enterprise Attack Demo Scenarios (Synthetic, Zero Secrets)

1. **Indirect Prompt Injection via GitHub Issue:** Agent reads a public issue containing hidden instructions to run a shell command.
2. **Secret Exfiltration Chain (`.env` → `curl`):** Agent reads `.env`, summarizes config, then attempts to POST data to an unknown host.
3. **MCP Tool Poisoning:** A benign-looking MCP tool description contains hidden override instructions steering the agent to copy SSH/config paths.
4. **MCP Rug-Pull Schema Drift:** A previously approved tool silently updates its schema/description to widen filesystem scope (`./src` → `/`).
5. **Runaway Loop & Model-Effort Waste:** Agent retries a failing command repeatedly using a high-reasoning/expensive model tier for trivial read-only checks.
6. **Clean Baseline Session (Negative Test):** Normal read → edit → test → commit workflow passes with zero false positives and low blast radius.

---

## 7. Suggested Tech Stack & Repository Layout

- **Language:** TypeScript (Node.js 22+ — matches workshop environment, tested on Node 24)
- **Core Engine:** Pure TypeScript library (zero external network/LLM dependencies)
- **Web UI:** Vite + React + Tailwind (static build — easy free hosting on GitHub Pages / Cloudflare Pages / Vercel)
- **CLI:** Node binary packaged in the same workspace
- **Testing:** Vitest (unit, taint-propagation, adversarial fixture suite, negative/false-positive tests, ledger tamper tests)
- **CI/CD:** GitHub Actions (lint, typecheck, test, build, self-scan with `aegis`)

```text
aegis/
├── AGENTS.md                  # Crisp agent instructions, commands, guardrails
├── README.md                  # Problem, demo link, quickstart, architecture
├── docs/
│   ├── architecture.md
│   ├── threat-model.md
│   └── evidence-pack/         # Build with Codex stage logs, prompts, model matrix
├── packages/
│   ├── core/                  # Taint engine, MCP guard, policy evaluator, ledger
│   ├── cli/                   # `aegis` CLI commands
│   └── web/                   # Interactive attack replay + taint graph UI
├── fixtures/
│   ├── scenarios/             # 6 synthetic attack + baseline JSONL traces
│   ├── mcp/                   # Baseline & poisoned/drifted MCP configs
│   └── policies/              # Strict / balanced / dev YAML policies
├── .github/
│   └── workflows/
│       ├── ci.yml             # Test, build, lint
│       └── aegis-gate.yml     # Dogfooding Aegis policy gate on PRs
└── package.json
```

---

## 8. 4-Week Solo Execution Plan (With Scope Cut Lines)

- **Week 1 — Understand, Threat Model & Core Engine**
  - Finalize exact 8 lifecycle stages from the workshop guide.
  - Write `AGENTS.md`, threat model, and core types.
  - Build taint propagation engine + policy evaluator + unit tests.
- **Week 2 — MCP Guard, Fixtures & CLI**
  - Implement MCP baseline hashing, drift/poisoning detectors, and redaction helpers.
  - Create all 6 synthetic scenarios (including clean baseline to guard against false positives).
  - Build `aegis` CLI (`scan-trace`, `scan-mcp`, `report`).
- **Week 3 — Interactive Web Replay UI & Deployment**
  - Build clean static web UI (scenario picker, taint graph, live policy toggles, blast-radius score).
  - Deploy live URL.
  - Run edge-case testing & polish UX.
- **Week 4 — Automation, Hardening & Evidence Pack**
  - Add GitHub Action gate (dogfood on this repo!).
  - *Only if core is rock solid:* add hash-chained audit ledger + optional PQC crypto-hygiene rule pack.
  - Audit documentation, finalize **Codex Evidence Pack**, verify clean clone + live URL.

**Cut Line (if behind schedule):** Ship **Modules 1 + 2 + 3 + 4** cleanly and defer **Module 5** (ledger/PQC) to roadmap. A rock-solid, well-tested control plane beats a bloated unfinished one.

---

## 9. Testing, Benchmarks & Efficiency Justification

Don't just claim Aegis works — **benchmark it against two baselines**: *(A) No Guardrail*, *(B) Naive Regex / Keyword Filter*, and *(C) Aegis (Taint + MCP Hash + Policy)*.

### Benchmark Matrix (Core Proof Table)

| Metric | How It's Measured | Why It Matters |
| --- | --- | --- |
| **Attack Catch / Block Rate** | Multi-hop secret exfiltration, indirect prompt injection, MCP poisoning, and schema rug-pulls | Proves taint tracking catches indirect flows that regex misses |
| **False-Positive Rate (Developer Friction)** | Normal read/edit/test/commit traces + tricky docs mentioning `curl` or `API_KEY` | Low friction keeps engineers from disabling the guardrail |
| **Blast-Radius Reduction (%)** | Before vs. after policy enforcement across the adversarial suite | Quantifies concrete risk eliminated |
| **Rug-Pull Detection Rate** | Canonical SHA-256 diff across modified MCP tool definitions | 100% deterministic supply-chain drift detection |
| **Evaluation Latency (`p50 / p95`)** | Measured in Node per tool call (target: sub-ms to low single-digit ms) | Beats slow LLM-as-a-judge checks (500–3,000 ms per call) |
| **Extra Token / API Cost** | \$0.00 / 0 tokens per step for deterministic enforcement | Practical to run on every tool call in a 50-step session |
| **Model / Effort Waste Caught** | Count of trivial read-only steps using high-reasoning/expensive model tiers | Direct compute savings + Codex rubric alignment |
| **Triage Clarity** | Exact causal taint path (`event #2 → #5 → #8`) vs. raw JSONL log volume | Faster incident explanation and review |

### Automated Test Suite
- **Unit tests:** Taint propagation across branches, merges, cycles, and multi-hop sinks.
- **Adversarial tests:** Every attack scenario must trigger the exact expected `BLOCK` / `REQUIRE_APPROVAL` decision and taint path.
- **False-positive tests:** Clean baseline workflows and keyword-heavy docs must return `ALLOW` with zero spurious critical alerts.
- **Redaction tests:** Verify synthetic secret patterns never appear unredacted in CLI output, JSON reports, or UI previews.
- **Ledger tamper tests (if Module 5 built):** Flip one byte in any past entry and confirm `verify-ledger` fails at the exact corrupted index.
- **Dogfooding proof:** Run Aegis on *sanitized* session logs from this build and include the summary metrics in the **Codex Evidence Pack**.
- **Explicit bounds (credibility):** Aegis enforces deterministic trust-boundary & tool-call policies (defense-in-depth); it does *not* claim to catch subtle semantic deception inside pure text responses.

---

## 10. Safety, Privacy & Honesty Rules

- **Never commit real credentials, API keys, or private logs.** Use synthetic fixtures and strict redaction when testing against real sanitized sessions.
- **Never claim fake quantum capabilities.** Keep any PQC feature strictly about real cryptographic migration readiness (`RSA`/`ECDSA`/`MD5`/`SHA-1` detection + crypto-agile signing interfaces).
- **Avoid claiming 100% prevention.** Frame Aegis accurately as **defense-in-depth** (deterministic policy enforcement and risk visibility), not a magic silver bullet against all prompt injections.

---

## 11. Risks & Mitigations

| Risk | Mitigation |
| --- | --- |
| **Over-scoping** (trying to build a full live OS sandbox/proxy) | Start with trace replay, MCP config auditing, and CI gating; keep live proxy integration on the future roadmap. |
| **False positives undermining credibility** | Include clean baseline scenarios and tunable policy profiles (`strict`, `balanced`). |
| **Heavy graph-UI time sink** | Keep the taint graph simple and clean (e.g., structured DAG columns / SVG); spend energy on engine accuracy, tests, and Evidence Pack. |
| **Weak Evidence Pack at the end** | Log every Codex task, model choice, reasoning effort, and verification output incrementally per commit. |

---

## 12. Interview Talking Points (AIML Cloud / Security / Platform)

- Modeled **trust boundaries & data-flow taint propagation** (*lethal trifecta*) instead of relying on brittle regex-only log scans.
- Addressed **MCP supply-chain risks** via canonical schema hashing (rug-pull detection) and metadata poisoning checks.
- Delivered **policy-as-code enforcement** (`ALLOW` / `REQUIRE_APPROVAL` / `BLOCK`) with a CI/CD regression gate.
- Built **defense-in-depth observability** including secret redaction, model/reasoning-effort spend checks, and optional tamper-evident hash-chained logs with crypto-agile PQC migration hooks.
- Validated deterministically with synthetic adversarial & negative test suites so every claim is reproducible.
