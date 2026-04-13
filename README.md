# iba-devstack-governor

**Govern the full dev stack. Human intent first.**

As AI tools integrate the entire development stack (code generation, testing, deployment, CI/CD), the need for real cryptographic governance has become critical.

This thin IBA layer adds Intent-Bound Authorization on top of any dev stack or full-stack AI builder.

## Features
- Cryptographic intent binding for the entire dev stack
- Real-time enforcement before code generation, deployment, or tool calls
- Zero-drift protection + immutable audit trail
- Works with any memory plugin or agent framework
- Team-ready (.iba.yaml config)

## Patent & Filings
- **Patent Pending**: GB2603013.0 (filed 5 Feb 2026, PCT route open — 150+ countries)
- **NIST Docket**: NIST-2025-0035 (13 IBA filings)
- **NCCoE Filings**: 10 submissions on AI agent authorization

## Quick Start
```bash
git clone https://github.com/Grokipaedia/iba-devstack-governor.git
cd iba-devstack-governor
pip install -r requirements.txt
# Run inside your dev stack / agent environment
python -m iba_devstack_governor
