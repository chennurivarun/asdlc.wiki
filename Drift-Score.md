# Drift Score

Since v0.2, every `asdlc audit` grades the repo **A–F** — a coverage-badge
equivalent for AI-code governance.

```
Drift score: B (78/100) — open 2, baseline 41, coverage 5/5, governed 7
```

## What moves it

| Component | Max penalty | Why |
|---|---|---|
| Open (new, ungoverned) findings | −25 | New drift is the cardinal sin |
| Baseline debt remaining | −15 | Debt drags but is survivable |
| Expired waivers unaddressed | −5 | A red flag about process health |
| Gates not running (SKIPPED/ERROR) | −25 | Not running = not governed |
| No registry at all | −30 | Meaning living nowhere IS the disease |

Bands: **A ≥ 90 · B ≥ 75 · C ≥ 60 · D ≥ 40 · F < 40**

## The badge

Every audit writes `.asdlc/badge.json` in shields.io endpoint format. Commit
it, then in your README:

```markdown
![drift](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/<you>/<repo>/main/.asdlc/badge.json)
```

## For scripts

```bash
npx asdlc-cli audit --score     # prints exactly: "B 78"
```

## Honest limits (non-negotiable)

The score measures **governance activity, not correctness**. A high score
means the machinery runs and nothing new slipped past it — not that your
definitions are right. That remains human work. Weights are provisional (v0)
until three or more validated pilots exist.
