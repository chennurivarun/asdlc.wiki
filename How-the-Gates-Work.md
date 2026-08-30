# How the Gates Work

`asdlc check` runs five gates. Each wraps a proven open-source scanner or a
validation ASDLC owns. One exit code: 0 only when every enabled gate is green.

| Gate | What it checks | Engine |
|---|---|---|
| **duplication** | Copy-pasted / near-identical code blocks (min 60 tokens; tests excluded by default) | jscpd |
| **boundaries** | Architecture rules — who may import whom, derived from your `docs/ARCHITECTURE.md` | dependency-cruiser |
| **patterns** | Governed rules you write (e.g. "raw DB errors must not reach a client response") | Semgrep |
| **registry** | The rulebook itself: registry exists, referenced paths resolve, waivers well-formed, **expired waivers surface as findings** | built-in |
| **contracts** | Your contract-test suite for governed concepts | your test runner |

## Verdicts

- `PASS` — clean
- `PASS*` — findings exist but all are baselined/waived (legacy mode)
- `FAIL` — **new** findings: not in the baseline, not waived
- `ERROR` — the scanner crashed or is missing. **Never reported as PASS.**
- `SKIP` — gate disabled or unconfigured, with the reason. SKIPPED is not PASS.

## Fingerprints (why baselines survive refactors)

Every finding gets a fingerprint from `gate : rule : path : identity` —
deliberately **line-independent**, so editing elsewhere in a file doesn't
churn your baseline. Identity includes a whitespace-normalized hash of the
matched code, so two different violations in the same file can never share a
fingerprint — a new violation cannot hide behind a baselined one.

## The legacy ratchet

Existing repos aren't punished for their history: `audit` captures current
findings as a **proposed** baseline; a human accepts it (with a recorded
approval pointer); from then on only NEW findings block. Debt burns down
through audits, never silently grows.

## Waivers

Every suppression lives in `.asdlc/waivers.yml` with a reason, a human
approver, a pointer to where approval was given, and an **expiry date**.
Expiry ends suppression — the finding turns red again until renewed or fixed.
Drafts (from `waiver draft`) are structurally inactive until a human
completes the approval fields.
