# Getting Started

Ten minutes from install to your first governed check.

## 1. Look before anything (read-only, zero risk)

```bash
cd your-repo
npx asdlc-cli plan
```

Detects your stack and proposes a mode: **greenfield** (small repo — gates
block from day one) or **legacy** (existing code — everything starts
baselined; only NEW drift blocks).

## 2. Install governance

```bash
npx asdlc-cli init
```

Creates: `.asdlc/` (config, state, empty baseline, waivers), registry
templates (`docs/BUSINESS_RULES.md`, `docs/ARCHITECTURE.md`), an AGENTS.md
constitution for your AI coding agents (appended under a marker — existing
content untouched), a starter boundaries config, and a CI workflow. **No CI
detected → status is PARTIAL**, honestly: pre-commit hooks are skippable; CI
is the real wall.

## 3. Legacy repos: capture the baseline

```bash
npx asdlc-cli audit
# review .asdlc/reports/<date>/proposed-baseline.json, then:
npx asdlc-cli baseline accept --from .asdlc/reports/<date>/proposed-baseline.json \
  --approved-by <your-name> --approval-ref "<where you decided this, e.g. PR #1>"
```

The approval fields are mandatory by design — an AI cannot accept a baseline
on its own.

## 4. The everyday command

```bash
npx asdlc-cli check
```

Exit 0 = green (legacy: zero NEW findings). Exit 1 = new drift or a crashed
gate. A crashed or missing scanner reports **ERROR, never PASS**.

## 5. Write your first registry entry

Open `docs/BUSINESS_RULES.md` and write ONE sentence defining your most
bug-prone business term ("Pending means…", "A duplicate lead is…"). That
sentence is the highest-leverage line in the whole system — most drift bugs
are two screens disagreeing about a definition nobody ever wrote down.

## False positive?

```bash
npx asdlc-cli waiver draft --fingerprint <from check output> --gate duplication \
  --scope src/file.ts --reason "why the policy is wrong here"
```

The draft is **inactive** until a human fills in the approval fields — and it
expires on a date, after which the finding comes back red.
