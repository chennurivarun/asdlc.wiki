# ASDLC Wiki

**Anti-drift governance for AI-built codebases.**

AI coding agents are amnesiac contributors: every session writes locally good
code with no memory of what the last session built. The result is *concept
drift* — the same business rule implemented five different ways, half-removed
fields, tests that mirror bugs, recurring defects. ASDLC makes that governable.

## Start here

- [[Getting Started]] — install to first green check in ten minutes
- [[How the Gates Work]] — what each of the five gates actually checks
- [[Drift Score]] — the A–F grade and the README badge
- [[FAQ]] — honest answers, including what this does NOT do

## The five principles

1. **Meaning is authored, code is derived** — definitions live in one
   human-owned registry
2. **Builder, auditor, and healer are separate sessions** — one context
   cannot police itself
3. **Verification is continuous and adversarial** — tests from criteria,
   never from code
4. **Authority is explicit** — agents propose, humans approve, approvals
   leave pointers
5. **Detection bounds what prevention misses** — drift may be written; it
   must not survive the next audit

## Links

- [Repository](https://github.com/chennurivarun/asdlc) ·
  [Roadmap](https://github.com/chennurivarun/asdlc/blob/main/ROADMAP.md) ·
  [Case study](https://github.com/chennurivarun/asdlc/blob/main/case-study/CASE_STUDY.md) ·
  [The spec (Anti-Drift Playbook v3.1.1)](https://github.com/chennurivarun/asdlc/blob/main/spec/ANTI_DRIFT_PLAYBOOK_v3.1.1.md)
- npm: `npm install -g asdlc-cli` (the command is `asdlc`)
