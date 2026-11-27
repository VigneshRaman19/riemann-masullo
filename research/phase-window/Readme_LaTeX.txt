TRACE WINDOWS AND SHIFTED PHASES — EXPANDED EDITION
27 November 2026

Snapshot: 6dfe34ef2ef48f1f2c2cfd2274b73663a0eac07c

Riemann_Masullo_Contribution_Notes.tex is the main document. The four included
proof sections are moving_window_note.tex, normal_covariance_note.tex,
phase_note.tex, and hecke_realization_note.tex. verification_status.tex gives
the exact formal boundary and completed validation.

The issue_7353_draft.txt and issue_7336_draft.txt files contain substantial
conversational comments. pull_request_draft.txt covers the five mathematical
files; performance_pull_request_draft.txt covers the separate header change.
Any double-braced link placeholders are filled with verified GitHub URLs at
publication. Their presence in a prepared archive does not imply publication.

BUILDING

Use pdfLaTeX from a current TeX Live or MiKTeX installation with Latin Modern,
amsmath/amsthm, mathtools, geometry, microtype, booktabs, enumitem, fancyhdr,
xcolor, PGF/TikZ, tcolorbox, hyperref, bookmark and xurl.
Run twice in this directory:

  pdflatex -interaction=nonstopmode -halt-on-error Riemann_Masullo_Contribution_Notes.tex

No shell escape, external images, bibliography tool or network access is needed.

MATHEMATICAL AND FORMAL SCOPE

The note proves the sharp unrestricted trace estimate, a smaller sharp normal
operator constant, covariance-block refinement and exact cutoff threshold.
The complete scalar phase obstruction and complex common-shift equivalence are
now checked in Lean. A genuine family of quartic Hecke-character powers realizes
every finite strict exceptional pattern. One fixed character realizing the
infinite exceptional sequence is not constructed.

The 49 public Lean theorems cover the scalar assembly, finite-pattern transfer
and analytic scaffolding. The full continuous trace-class/spectral/limiting
assembly and the actual-character specialization remain mathematical proofs.
Both the formal scope and the unproved arithmetic application are explicit.

The report credits prior issue contributions and primary research. No literature
priority or resolution of either open issue or the Riemann hypothesis is claimed.
Prepared with ChatGPT assistance for mathematical and maintainer review.

The companion code package contains readable source, two independent patches,
version pins, checksums and validation logs.

PUBLICATION UPDATE

The final comments are posted and the mathematics is submitted in two
independent PRs, with the header maintenance proposal separate. See
publication.json and pull_request_draft.txt for the complete index.
Files ending _draft.txt now contain the actual published texts and links.
