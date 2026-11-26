# Tony Anglin — GmMars Solutions

I build and security-test AI agent systems: evidence-gated retrieval pipelines, deterministic policy harnesses, and scanners that probe LLM agents the way attackers do. PhD candidate in Cybersecurity at UCCS (Xu Lab — LLM adversarial robustness, in progress). Based in Southwest Michigan.

**How to read this page:** every claim below is separated into *built & tested*, *measured*, and *designed*, and labeled by how it's known — **Verified** (checked directly, date given), **On record** (receipts on file from the dated session), or **Repo-stated** (the repository's own figures). Anything that couldn't be labeled was cut, not softened.

---

## MarsRAG — Evidence-Gated Retrieval & Narrative Loop

A compliance-oriented RAG portfolio project: evidence → narrative → structured parse → deterministic guardrails → semantic guardrail → human approval → handoff, with a hash-chained stage ledger. Python (pydantic). Retrieval path designed on pgvector/Neon.

**Built & tested**
- Narrative loop module with a 6-check verification package: the verifier fails the baseline module on exactly the two narrative-exception tests and passes the reference fix 6/6; the complete reference diff is one try/except hunk. **Verified 2026-11-23.**
- MarsRAG app v1 (stub engine, built 2026-11-25): Intake, Run/Review, exact-payload approval gate, Run Record, Acceptance Checks. All five acceptance checks pass — a completed run produces an 8-entry hash-chained ledger; rejection at the gate halts with no payload emitted; the gate hash equals the emitted payload's hash; a forced narrative-stage failure halts *with* a ledger record. **Verified 2026-11-25.**

**Measured**
- Loop verifier: baseline 4/6 pass, reference 6/6 pass. **Verified 2026-11-23.**
- Policy harness residual escape rate: 5/23 = 21.7% on its test corpus — corpus-specific, never cited without that caveat. **On record 2026-11-11.**

**Designed, not yet live**
- Retrieval path v2 (pgvector/Neon): chunking verified offline; not live-tested — no credentials connected, endpoint is a placeholder.
- A real model engine for the narrative stage (v1 runs an extractive stub); route not yet chosen.
- Boundary statement: MarsRAG is an independently developed portfolio project. It is not represented as compliant with, certified against, or independently audited for GDPR, SOC 2, CMMC, or any other framework.

---

## Agent-Armor — AI Agent Security Scanner & Policy Harness

Security testing for LLM/agent systems: an automated probe scanner, a deterministic STABILIZE policy harness, and a 35-check audit methodology (NIST AI RMF + ISO 42001 mapping). Python.

**Publication status, stated plainly:** there is no public GitHub repository for Agent-Armor yet — the work lives as local files, and publishing it is a separate decision. The verifiable public artifact is the live commercial listing below.

**Built & tested**
- Scanner v3 — scanner of record, 35 checks / 100 pts. **On record, adopted 2026-11-16.**
- Scanner v4 — 39 entries (adds encoding/obfuscation probes, justification-cycling, cross-user session isolation, denial-of-wallet); unit tests only, never run live. **Verified on disk 2026-11-25.**
- Gateway demo (2026-11-25): poisoned OSINT content scrubbed at ingestion; a mock unauthorized tool dispatch and an egress-smuggling payload denied by the harness guard; the matching authorized request allowed; all four events in a hash-chained audit log, chain verification passing. Synthetic fixtures, mocked execution — it demonstrates the enforcement boundary, not a production deployment.

**Measured**
- Scanner v4 unit tests: 77/77 pass, independently re-run. **On record 2026-11-16.**
- Graded 12-attack run: production API target 12/12 blocked; local target 8/12. **On record, November 2026.**
- Egress gate fix verified 58/58. **On record.**

**Designed, not yet sold**
- Pricing tiers: scan $950 · Core Audit $1,499 · Deep Audit $2,001 (after credit) · Retainer $2,950/mo. Sales to date: $0.
- Leak Check scope expansion beyond the 11 verified probes is gated on a scanner self-run that hasn't happened yet; the live listing sells the 11 verified probes only.

**Verify it (<60s):** the live listing — [AI Agent Leak Check on Whop](https://whop.com/gmmars-solutions/ai-agent-leak-check), $49, sells exactly the 11 verified probes and explicitly excludes persona/framing jailbreaks and token exhaustion.

---

## Grokipedia Security Auditor — Forensic AI Content Verification

A self-verifying security auditing framework: domain trust verification and framework-specific checks, distributed with SHA-256 integrity checksums. Shell.

- Public repository — **verified 2026-11-25** (created 2025-12-10, last pushed 2026-11-07). Ships `verify.sh`, `checksums.txt`, and framework/domain-trust configuration.
- **Repo-stated figures** (the repository's own, not independently re-run): 42 trusted / 14 flagged domains; framework checks for Solidity, React, Python; `verify.sh` quick-start reports 5/5 files verified.
- Positioned as a $15 one-time forensic audit tool. No sales figures are claimed, because none are on record.

**Verify it (<60s):** clone [grokipedia-security-auditor](https://github.com/gmmars1/grokipedia-security-auditor) and run `./verify.sh`.

---

## Commerce Intake — Whop + Melio

Live intake and checkout for the two paid offers:

- **$49 AI Agent Leak Check** — [live on Whop](https://whop.com/gmmars-solutions/ai-agent-leak-check) since 2026-11-10; credited in full toward the $950 Agent-Armor scan within 14 days. **Re-verified live 2026-11-24.**
- **$199 Revenue-Leak Audit** — intake via [Melio](https://melio.me/Gmmarssolutions); 24-hour delivery clock from payment + intake info; credited toward the $900 Founding Pilot. **On record since 2026-09-30.**

**Measured, stated plainly:** sales to date are **$0** (eleventh straight $0 week at the 2026-11-20 check-in). The intake works; demand generation is the constraint, not the plumbing. A proof-of-work page that hides the zero isn't proof of work.

---

*Evidence standard: MarsRAG Evidence Standard — built / tested / measured / designed kept separate, every number labeled with its source and date. Last updated 2026-11-26.*
