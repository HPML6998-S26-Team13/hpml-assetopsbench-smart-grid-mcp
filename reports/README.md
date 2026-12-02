---
type: index
status: canonical-index
scope: team-repo report artifacts
owner: Team 13
canonical: true
updated: 2026-12-01
purpose: Help contributors locate working reports and historical report drafts.
workflow: analysis
---

# reports/

This directory holds working and analytic report material: statistical-realism
reports and a superseded IEEE report draft. Submitted proposal, midpoint,
conference-paper, and CourseWorks PDFs are indexed in
[`../deliverables/`](../deliverables/README.md) and remain historical records;
do not replace them in place. Living documentation and source material live in
[`../docs/`](../docs/); historical planning records live in
[`../planning/archive/`](../planning/archive/).

The NeurIPS-based preprint was submitted to arXiv on 2026-11-30 under Wei Alexander Xin's account (wax1@columbia.edu). It is public as [arXiv:2612.00963v1](https://arxiv.org/abs/2612.00963v1). The team [deliverables index](../deliverables/README.md) links the May NeurIPS submission.

## Current report and drafts

| File | Status | Notes |
|---|---|---|
| [`realism_statistical_v1.md`](realism_statistical_v1.md) | Current baseline report | 5 of 27 statistical-realism checks passed. The report itself labels the evidence directional and pre-tuning; this is not a full realism pass. See its [JSON results](realism_statistical_v1.json) and [`../docs/dga_realism_statistical_validation.md`](../docs/dga_realism_statistical_validation.md). |
| [`realism_statistical_v0.md`](realism_statistical_v0.md) | Superseded | Earlier synthetic-only report; superseded by v1 and retained for comparison. |
| [`final_report_ieee_draft.md`](final_report_ieee_draft.md) | Superseded draft | May 3 Markdown back-port draft. The final IEEE report was submitted as `../deliverables/SmartGridBench_Final_Paper.pdf`; this draft is not the submitted report. |

## Archive

[`archive/README.md`](archive/README.md) inventories the superseded proposal
and midpoint PDF drafts. The editable presentation drafts are indexed in
[`../deliverables/archive/presentation-drafts.md`](../deliverables/archive/presentation-drafts.md),
with build provenance in [`../deliverables/build_notes/README.md`](../deliverables/build_notes/README.md).

## Conventions

- Preserve submitted and emailed artifacts byte-for-byte; corrections get a new,
  dated artifact.
- Keep current working drafts at the top level. Move superseded drafts into
  `archive/` only when their replacement is established.
- Source files and reproducibility notes belong in their source directories,
  not beside frozen rendered exports.
