# Aegis — Taint-Aware Runtime Firewall & Audit Lab for AI Agents

A deterministic, zero-trust security control plane for AI coding and MCP agents — built for the **GeeksforGeeks × OpenAI *Build with Codex*** challenge.

> **Status:** Planning & architecture phase (design doc ready; implementation starting with the workshop lifecycle guide).

## Problem

AI agents are increasingly given access to source code, secrets, shells, and external tools. Without trust-boundary enforcement, a single session can hit the **"lethal trifecta"**:

1. **Private / sensitive data** (`.env`, API keys, internal repos)
2. **Untrusted external input** (GitHub issues, PRs, READMEs, web content, third-party tool outputs)
3. **External action / sink** (shell execution, HTTP egress, posting comments, writing outside workspace)

## Planned Core Modules

1. **Data-Flow Taint & "Lethal Trifecta" Engine** — directed graph (`source → transform → sink`) propagating trust labels and computing a deterministic blast-radius score.
2. **MCP / Tool Supply-Chain Guard** — canonical SHA-256 schema hashing for rug-pull drift, tool-poisoning checks, and over-scoped capability alerts.
3. **Policy-as-Code + Interactive Attack Replay UI** — declarative `ALLOW` / `REQUIRE_APPROVAL` / `BLOCK` policies with live browser replay (zero API keys required).
4. **CLI + GitHub Action Gate** — CI enforcement for traces, MCP configs, policy diffs, and model/reasoning-effort waste checks.
5. **Stretch (Phase 2):** SHA-256 hash-chained tamper-evident audit ledger & honest PQC migration-readiness rule pack.

## Docs

- [Full Design & Plan](idea-1-taint-aware-agent-firewall.md)

## Safety Note

This project uses **synthetic fixtures and redacted summaries only**. Never commit real API keys, credentials, or private agent logs.
