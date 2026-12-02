---
type: index
status: canonical-index
scope: team-repo report artifacts
owner: Team 13
canonical: true
updated: 2026-12-01
purpose: Help graders and teammates locate the submitted papers, report drafts and their provenance.
workflow: submission
---

# reports/

This directory indexes frozen proposal, midpoint, and conference-paper exports,
the current statistical-realism report, and a superseded IEEE report draft.
Submitted or emailed PDFs are historical records; do not replace them in place.
CourseWorks final report and presentation artifacts live in
[`../deliverables/`](../deliverables/README.md). Living documentation and source
material live in [`../docs/`](../docs/); historical planning records live in
[`../planning/archive/`](../planning/archive/).

## Submitted and shared reports

| File | Date and format | Status and provenance |
|---|---|---|
| [`2026-04-02_proposal.pdf`](2026-04-02_proposal.pdf) | Apr 2, 2026 · PDF, 6 pages | Team 13 research proposal, frozen from the team Overleaf project and emailed to mentor Dr. Dhaval Patel. |
| [`2026-04-06_midpoint_submission.pdf`](2026-04-06_midpoint_submission.pdf) | Apr 6, 2026 · PDF, 5 pages | HPML midpoint report submitted through CourseWorks. |
| [`SmartOpsBench_NeurIPS_2026.pdf`](SmartOpsBench_NeurIPS_2026.pdf) | May 7, 2026 · PDF, 16 pages | NeurIPS 2026 paper submission. The submission was not selected; the submitted PDF is preserved unchanged. |

SmartGridBench was submitted to arXiv on 2026-11-30 under Wei Alexander Xin's account (wax1@columbia.edu). There is no public identifier or URL yet.
The submission source package is maintained outside this directory.

## Current report and drafts

| File | Status | Notes |
|---|---|---|
| [`realism_statistical_v1.md`](realism_statistical_v1.md) | Current baseline report | 5 of 27 statistical-realism checks passed. The report itself labels the evidence directional and pre-tuning; this is not a full realism pass. See its [JSON results](realism_statistical_v1.json) and [`../docs/dga_realism_statistical_validation.md`](../docs/dga_realism_statistical_validation.md). |
| [`realism_statistical_v0.md`](realism_statistical_v0.md) | Superseded | Earlier synthetic-only report; superseded by v1 and retained for comparison. |
| [`final_report_ieee_draft.md`](final_report_ieee_draft.md) | Superseded draft | May 3 Markdown back-port draft. The final IEEE report was submitted as `../deliverables/SmartGridBench_Final_Paper.pdf`; this draft is not the submitted report. |

## Archive

[`archive/README.md`](archive/README.md) inventories superseded proposal,
midpoint, and presentation drafts. [`build_notes/README.md`](build_notes/README.md)
indexes the presentation draft's provenance record.

## Conventions

- Preserve submitted and emailed artifacts byte-for-byte; corrections get a new,
  dated artifact.
- Keep current working drafts at the top level. Move superseded drafts into
  `archive/` only when their replacement is established.
- Source files and reproducibility notes belong in their source directories,
  not beside frozen rendered exports.
