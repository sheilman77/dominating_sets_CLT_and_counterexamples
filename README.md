# Domination polynomial research report and recovered files

Prepared December 5, 2026 for Steven Heilman.

## New report

- dominating_set_research_report.pdf: revised 23-page report with 32 references and three figures.
- dominating_set_research_report.tex: LaTeX source with an embedded bibliography; keep the figures/ folder alongside it when compiling.
- figures/: original 12-vertex graph and 32-vertex tree figures from Du--Heilman--Panova, with source URLs and hashes in PROVENANCE.md. The third figure is the user-supplied bipartite hub construction, included as an unmodified PNG; its notation is defined in Section 2.3.

Compile with a standard TeX Live installation:

    pdflatex dominating_set_research_report.tex
    pdflatex dominating_set_research_report.tex

The report covers two explicit 70,949-vertex counterexamples, the earlier
317,440-vertex pair, the recovered 76,195-vertex numerical construction,
and the recovered unpublished eventual-tree-unimodality argument. Section 1.2
now discusses and illustrates the small non-log-concave examples from
Du--Heilman--Panova, and distinguishes them from non-unimodality.

Counterexample descriptions: Section 2 starts on page 6, Section 3 on page 10, and Section 4 on page 13. The original small-example figures are on pages 4--5; the replacement Figure 3 is on page 9.

## Verification

    python3 verification/hub_identity_check.py
    python3 verification/small_examples_check.py
    python3 verification/counterexample_independent_check.py
    python3 recovered/tree_source/certificates/run_certificates.py

All use the Python standard library. The hub identity check exhaustively verifies the polynomial identity on five small graphs, including each hub-conditioned term. It does not claim non-unimodality of the pictured hub graph. The small-example check enumerates
all subsets of the 9- and 12-vertex graphs and uses exact polynomial recursion
for the 32-vertex tree, decoded from the figure's Pruefer code. Its full
output is in verification/exact_checks.json. All three examples are unimodal
but fail log-concavity; the modes are 5, 7, and 20 respectively.

The finite counterexample check uses
exact integers and outward rounding. Its output is included. The recovered
tree certificates all passed; see verification/tree_certificate_audit.md.
The finite certificates are not a formal verification of the whole theorem.

The older program can be run with:

    python3 recovered/alikhani_peng_counterexample_verifier.py

It requires NumPy and SciPy. Its floating-point outputs are included and
explicitly distinguished from exact enclosures in the report.

## Recovered originals

The recovered/ directory preserves the original working files, including:

- domination_polynomials.tex and .pdf: September 23, 2026, saved version 5.
- tree_source/: source and certificate contents of the corresponding archive.
- alikhani_peng_counterexample_report.md and verifier.py.
- arbitrary_oscillations_domination_sequences.tex and .pdf.
- consecutive_domination_zigzags.tex and .pdf.
- earlier partial proof and activity-interval notes and certificate archives.

These historical notes have different verification levels. The oscillation
and consecutive-zigzag proofs were preserved but not fully re-audited in this
reconstruction. The tree theorem is identified as unpublished working work,
not an externally peer-reviewed result. Recent public candidate preprints are
likewise labeled unrefereed. No smallest-order counterexample is claimed.

SHA256SUMS.txt records the files included in this package.
