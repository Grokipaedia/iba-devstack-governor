# iba-devstack-governor

> **Govern the full dev stack. Human intent declared first.**

AI tools now integrate the entire development stack — code generation, testing, CI/CD, deployment, dependency management, secret access. Every step is an autonomous agent action.

None of them have a pre-execution authorization gate.

`iba-devstack-governor` adds the missing primitive: a cryptographic intent certificate that governs the full dev stack before any tool fires.

---

## The Gap

AI dev stack tools — Claude Code, GitHub Copilot, Cursor, Devin, OpenClaw, Hermes — can now:

- Generate and commit code
- Run tests and CI pipelines
- Deploy to staging and production
- Add and modify dependencies
- Access secrets and environment variables
- Call external APIs

**Who authorized each of those actions? Under what declared human intent? Up to what limit?**

A prompt is not an answer. A policy document is not an answer. A monitoring dashboard is not an answer.

The agent does what it can do — not what you authorized it to do.

---

## The IBA Layer

```
┌─────────────────────────────────────────────────┐
│                HUMAN PRINCIPAL                  │
│   Signs .iba.yaml before dev session begins     │
└───────────────────────┬─────────────────────────┘
                        │  Signed Intent Certificate
                        │  · Declared repo scope
                        │  · Permitted actions
                        │  · Forbidden: production, secrets
                        │  · Kill threshold
                        │  · Session expiry
                        ▼
┌─────────────────────────────────────────────────┐
│        IBA DEVSTACK GOVERNOR                    │
│   Validates certificate before every            │
│   code action, deployment, or tool call         │
│                                                 │
│   No cert = No execution                        │
└───────────────────────┬─────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│         YOUR DEV STACK                          │
│   Claude Code · Copilot · Cursor · Devin        │
│   OpenClaw · Hermes · Any AI coding agent       │
└─────────────────────────────────────────────────┘
```

---

## Quick Start

```bash
git clone https://github.com/Grokipaedia/iba-devstack-governor.git
cd iba-devstack-governor
pip install -r requirements.txt
python -m iba_devstack_governor
```

---

## Configuration — .iba.yaml

```yaml
intent:
  description: "Fix authentication bug in login service. No production deploy. No secret access."

scope:
  - repo_read
  - branch_write
  - test_execute
  - staging_deploy

denied:
  - production_deploy
  - secret_access
  - dependency_add
  - external_api_call

default_posture: DENY_ALL

kill_threshold: "production_deploy | secret_access | data_deletion"

temporal_scope:
  hard_expiry: "2026-04-14"

team_mode:
  audit_level: "full"
```

---

## Gate Logic

```
Certificate valid?                    → PROCEED
Action outside declared scope?        → BLOCK
Forbidden action attempted?           → BLOCK
Kill threshold triggered?             → TERMINATE + LOG
Session expired?                      → BLOCK
No certificate present?               → BLOCK
```

**No cert = No execution.**

The agent cannot deploy to production without a cert that permits it.
The agent cannot access secrets without a cert that declares them.
The agent cannot add dependencies outside declared scope.
The CI/CD pipeline cannot exceed the declared authorization envelope.

---

## The Two Dev Stack Authorization Events

| Action | Without IBA | With IBA |
|--------|-------------|---------|
| Write code to branch | Implicit — whatever the agent decides | Explicit — declared repo, declared branch pattern |
| Run tests | Implicit — any test suite | Explicit — declared scope only |
| Deploy to staging | Implicit — if agent can reach it | Explicit — declared endpoint only |
| Deploy to production | No boundary exists | KILL THRESHOLD — TERMINATE |
| Access .env / secrets | No boundary exists | FORBIDDEN — BLOCK |
| Add dependency | No boundary exists | FORBIDDEN — BLOCK |
| Call external API | No boundary exists | FORBIDDEN — BLOCK |

---

## Why Prompt Injection Defenses All Failed

PIArena tested 153 live platforms. Every defense against prompt injection failed.

All of them operated inside the model's reasoning loop. The malicious instruction and the safety instruction are both text. The model interprets both. The injection wins.

IBA operates outside the loop entirely. The `.iba.yaml` certificate is not a prompt. It is not a guideline. It is a cryptographic boundary signed before the agent connects to any repo, any CI system, any deployment target.

**You cannot inject a cryptographic boundary.**

---

## Live Demo

**governinglayer.com/governor-html/**

Edit the `.iba.yaml` live. Type any dev stack action. Watch the gate fire — ALLOW · BLOCK · TERMINATE. Audit chain builds in real time. Sub-1ms gate latency.

---

## Patent & Standards Record

```
Patent:   GB2603013.0 (Pending) · UK IPO · Filed February 10, 2026
PCT:      150+ countries · Protected until August 2028
IETF:     draft-williams-intent-token-00 · CONFIRMED LIVE
          datatracker.ietf.org/doc/draft-williams-intent-token/
NIST:     13 filings · NIST-2025-0035
NCCoE:    10 filings · AI Agent Identity & Authorization
```

---

## Related Repos

| Repo | Gap closed |
|------|-----------|
| [iba-governor](https://github.com/Grokipaedia/iba-governor) | Full production governance · working Python implementation |
| [iba-code-guard](https://github.com/Grokipaedia/iba-code-guard) | They got the commit. They didn't get the cert. |
| [glasswing-iba-guard](https://github.com/Grokipaedia/glasswing-iba-guard) | Govern the patch. Not just find the bug. |
| [iba-platform-guard](https://github.com/Grokipaedia/iba-platform-guard) | Every managed agent platform. The harness is not the gate. |
| [iba-hermes-guard](https://github.com/Grokipaedia/iba-hermes-guard) | Hermes grows with you. IBA governs what it's permitted to grow into. |

---

## Acquisition Enquiries

IBA Intent Bound Authorization is available for acquisition.

**Jeffrey Williams**
IBA@intentbound.com
IntentBound.com
Patent GB2603013.0 Pending · IETF draft-williams-intent-token-00
