# FAQ

**Is this a linter?**
No. Linters check code style; ASDLC governs *meaning*. Its core artifact is a
human-written registry of what your business terms mean; the gates enforce
that implementations stay consistent with it. It runs alongside your linter.

**Does it work with Claude Code / Cursor / Codex / Copilot?**
Yes — it's agent-agnostic by design. `init` writes an AGENTS.md constitution
that any coding agent reads, and `check` is a CLI any agent (or CI) can run.
It complements Spec Kit, BMAD, and Kiro rather than competing: they structure
new work; ASDLC keeps the whole codebase consistent over time.

**Will it find all my drift?**
No, and distrust anyone who claims otherwise. Gates prove the absence of
*known, expressible* violation classes. Clone detection sees textual
similarity, not semantic equivalence — two different-looking functions that
disagree about what "Pending" means are found by audits and registry
discipline, not by scanners. Evidence from the pilot: mechanical gates alone
caught 1 of 7 real bugs; the registry layer covered all 7.

**Why does every audit matter? We already cleaned up once.**
Because drift is fractal — in the pilot, the *cleanup itself* drifted within
weeks (a cured rule grew a second implementation; new features started
cloning routes again). Prevention lowers the rate; only continuous detection
bounds it.

**Can the AI just edit the baseline / waivers to get green?**
Not legitimately: accepting a baseline or activating a waiver requires
`--approved-by <human>` and `--approval-ref <pointer>`, drafted waivers are
structurally inactive, and gate configs are meant to be CODEOWNERS-protected.
A determined human can still cheat — the tool enforces honesty, it can't
manufacture it.

**What does it cost to try?**
`npx asdlc-cli plan` and `npx asdlc-cli audit` are read-only (audit writes
reports under `.asdlc/` only). Nothing else changes until you run `init`.

**Windows?**
The code is path-safe by construction but CI-untested on Windows (it's on the
[roadmap](https://github.com/chennurivarun/asdlc/blob/main/ROADMAP.md)).
Reports welcome.

**Python / Go / Java?**
v0.x targets JS/TS. The protocol is language-agnostic; adapters (import-linter
for Python, etc.) are on the roadmap and are a great first contribution.

**Where did this come from?**
A production app built almost entirely by AI agents had 7 recurring bugs from
4 root causes — all one disease. The full story with numbers:
[the case study](https://github.com/chennurivarun/asdlc/blob/main/case-study/CASE_STUDY.md).
