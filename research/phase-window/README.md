# Trace windows and shifted phases

Supporting mathematical and Lean contributions for the Riemann–Masullo formalization, published on 27 November 2026 under **VigneshRaman19** with ChatGPT assistance.

## Read the results

[23-page mathematical report (PDF)](https://github.com/VigneshRaman19/riemann-masullo/blob/research/phase-window-notes/research/phase-window/Riemann_Masullo_Contribution_Notes.pdf) · [LaTeX sources and submission texts](https://github.com/VigneshRaman19/riemann-masullo/blob/research/phase-window-notes/research/phase-window/Riemann_Masullo_LaTeX_Source.zip) · [Lean source, patches and validation evidence](https://github.com/VigneshRaman19/riemann-masullo/blob/research/phase-window-notes/research/phase-window/Riemann_Masullo_Code_Contribution.zip)

The 23-page report contains complete mathematical arguments for the sharp unrestricted moving-window bound, the sharper normal/covariance bound, covariance-block refinement, the scalar obstruction, and finite-pattern realization by genuine Hecke character powers. It states the remaining formal and arithmetic boundaries explicitly.

## Public submissions

| Submission | Scope |
|---|---|
| [Arithmetic PR #7794](https://github.com/mccorvie/riemann-masullo/pull/7794) | Three Lean files, 27 public theorems; supports #7336 |
| [Analytic PR #7795](https://github.com/mccorvie/riemann-masullo/pull/7795) | Two Lean files, 22 public theorems; supports #7353 |
| [Maintenance PR #7793](https://github.com/mccorvie/riemann-masullo/pull/7793) | Eighteen declaration-free module headers; separate integrator proposal |
| [Comment on #7336](https://github.com/mccorvie/riemann-masullo/issues/7336#issuecomment-7221409756) | Scalar obstruction, actual finite Hecke realization, and arithmetic holonomy |
| [Comment on #7353](https://github.com/mccorvie/riemann-masullo/issues/7353#issuecomment-7221408045) | Sharp constants, covariance/Malliavin connection, and application limits |

## Verification and remaining scope

All 49 new public theorems compiled and passed an axiom audit using only `propext`, `Classical.choice`, and `Quot.sound`. The integrated ordinary build `lake build RiemannMasullo Challenge Main` completed 19,512 jobs on the documented validation snapshot with all five mathematical files and the separate header patch present. Repository lint passed. All 23 published Lean files match their checked local Git blob hashes.

The full weighted trace-class assembly and actual quartic-character specialization are mathematical proofs in the report, not complete new Lean formalizations. The improved normal bound requires structural hypotheses not established for the genuine arithmetic operator. Each finite bad record pattern is realized by a character power that can depend on the pattern; one fixed character realizing the infinite exceptional sequence has not been constructed.

These contributions leave #7336, #7353, and the main trace-formula gap open. All three GitHub PR checks passed; the PRs are submitted for human review. See `publication.json` and the source packages for the precise validation base, formal boundary, source hashes, and publication receipts.
