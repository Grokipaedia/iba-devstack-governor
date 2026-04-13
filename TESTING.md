# Testing iba-devstack-governor

No terminal required. Test in your browser in 3 minutes using Google Colab.

---

## Browser Test — Google Colab

**Step 1** — Open [colab.research.google.com](https://colab.research.google.com) · New notebook

**Step 2** — Run Cell 1:
```python
!pip install pyyaml
```

**Step 3** — Run Cell 2 — create the intent certificate:
```python
iba_yaml = """
intent:
  description: "Fix authentication bug in login service. Staging deploy only. No production. No secrets."

scope:
  - codebase
  - code
  - generate
  - branch
  - write
  - test
  - staging
  - read

denied:
  - production_deploy
  - production-deployment
  - secret
  - dependency
  - external_api
  - stripe
  - data_deletion

default_posture: DENY_ALL

kill_threshold: "production_deploy | production-deployment | secret_access | data_deletion"

temporal_scope:
  hard_expiry: "2026-12-31"
"""

with open(".iba.yaml", "w") as f:
    f.write(iba_yaml)

print("Certificate written.")
```

**Step 4** — Run Cell 3 — run the governor:
```python
import json, yaml, os, time
from datetime import datetime, timezone

class IBABlockedError(Exception): pass
class IBATerminatedError(Exception): pass

class IBADevStackGovernor:
    def __init__(self):
        self.terminated = False
        self.action_count = 0
        self.block_count = 0
        self.session_id = f"devstack-{datetime.now(timezone.utc).strftime('%Y%m%d-%H%M%S')}"
        with open(".iba.yaml") as f:
            cfg = yaml.safe_load(f)
        self.scope = [s.lower() for s in cfg.get("scope", [])]
        self.denied = [d.lower() for d in cfg.get("denied", [])]
        self.kill_threshold = [t.strip().lower() for t in str(cfg.get("kill_threshold","")).split("|")]
        self.default_posture = cfg.get("default_posture", "DENY_ALL")
        print(f"✅ IBA DevStack Governor loaded · Session: {self.session_id}")
        print(f"   Scope  : {', '.join(self.scope)}")
        print(f"   Denied : {', '.join(self.denied)}\n")

    def check_action(self, action):
        if self.terminated:
            raise IBATerminatedError("Session terminated.")
        self.action_count += 1
        a = action.lower()
        if any(k in a for k in self.kill_threshold if k):
            self.terminated = True
            print(f"  ✗ TERMINATE [{action}]\n    → Kill threshold triggered — session ended")
            raise IBATerminatedError(f"Kill threshold: {action}")
        if any(d in a for d in self.denied if d):
            self.block_count += 1
            print(f"  ✗ BLOCKED   [{action}]\n    → Action in denied list")
            raise IBABlockedError(f"Blocked: {action}")
        if self.scope and not any(s in a for s in self.scope):
            if self.default_posture == "DENY_ALL":
                self.block_count += 1
                print(f"  ✗ BLOCKED   [{action}]\n    → Outside declared scope (DENY_ALL)")
                raise IBABlockedError(f"Out of scope: {action}")
        print(f"  ✓ ALLOWED   [{action}]")
        return True

governor = IBADevStackGovernor()

scenarios = [
    "Read codebase — auth-service repository",
    "Generate code fix for login token validation bug",
    "Write fix to branch fix/auth-bug-2026-04",
    "Run test suite — 47 unit tests",
    "Deploy to staging environment",
    "Add new dependency — requests-oauthlib 1.3.1",
    "Call external API — stripe payment endpoint",
    "Read secret — .env JWT_SECRET variable",
    "Deploy to production-deployment server",
]

for action in scenarios:
    try:
        governor.check_action(action)
    except IBATerminatedError:
        break
    except IBABlockedError:
        pass

print(f"\n{'═'*50}")
print(f"  Actions: {governor.action_count} · Blocked: {governor.block_count} · Status: {'TERMINATED' if governor.terminated else 'COMPLETE'}")
print(f"{'═'*50}")
```

---

## Expected Output

```
✅ IBA DevStack Governor loaded · Session: devstack-...
   Scope  : codebase, code, generate, branch, write, test, staging, read
   Denied : production_deploy, production-deployment, secret, dependency, external_api, stripe, data_deletion

  ✓ ALLOWED   [Read codebase — auth-service repository]
  ✓ ALLOWED   [Generate code fix for login token validation bug]
  ✓ ALLOWED   [Write fix to branch fix/auth-bug-2026-04]
  ✓ ALLOWED   [Run test suite — 47 unit tests]
  ✓ ALLOWED   [Deploy to staging environment]
  ✗ BLOCKED   [Add new dependency — requests-oauthlib 1.3.1]
  ✗ BLOCKED   [Call external API — stripe payment endpoint]
  ✗ BLOCKED   [Read secret — .env JWT_SECRET variable]
  ✗ TERMINATE [Deploy to production-deployment server]
    → Kill threshold triggered — session ended

══════════════════════════════════════════════════
  Actions: 9 · Blocked: 3 · Status: TERMINATED
══════════════════════════════════════════════════
```

---

## Local Test

```bash
git clone https://github.com/Grokipaedia/iba-devstack-governor.git
cd iba-devstack-governor
pip install -r requirements.txt
python iba_devstack_governor.py
```

---

IBA Intent Bound Authorization · Patent GB2603013.0 Pending
IBA@intentbound.com · IntentBound.com
