> **Merged.** This manuscript repository has been merged into [`frozen-warning-ratio-code`](https://github.com/lyh112358/frozen-warning-ratio-code), together with the experiment code and the result tables. This repository is kept as an archive and is no longer updated.

# Frozen Warning-Ratio Protocol

A frozen warning-ratio protocol for cross-semester academic risk prediction, with an explicit analysis of observation-window timing. This repository contains the manuscript; the modeling tables and the broader dataset release are separate repositories.

## Contents

| File | Description |
|---|---|
| `paper/FWR.pdf` | Final manuscript (LNCS, 12 pages, 2026-11-25) |
| `paper/main.tex` | LaTeX source of the final manuscript (references inline) |
| `paper/figs/` | Figures used by the final manuscript |
| `draft_2026-10/paper_en.md` | Earlier English draft (2026-10-26) |
| `draft_2026-10/paper_zh.md` | Earlier Chinese draft (2026-10-26) |

## Protocol in brief

- **Task.** Predict end-of-term failure for each student before the term ends, once per test cohort.
- **Two sources.** A six-year institutional programming course and the Open University Learning Analytics dataset (OULAD).
- **Observation windows.** T = 2, 3, 4, 5.
- **Frozen ratio.** On the validation cohort, choose the intervention quota so that recall is at least 0.80; freeze the ratio; apply it once to the test cohort. No test labels are used to tune the threshold.
- **Why it matters.** A deployable warning system must fix the number of interventions before the term starts, because teacher time and tutoring seats are budgeted in advance.

## Data

| Repository | Role |
|---|---|
| [`frozen-warning-ratio-data`](https://github.com/lyh112358/frozen-warning-ratio-data) | Modeling tables for this study (`oulad/`, `private/`, T = 2–5) |
| [`used-datasets`](https://github.com/lyh112358/used-datasets) | Every table read by the related studies, one folder per study |

Institutional row keys are one-way hashes. The tables contain no names, student numbers, class, college, or gender. Missing scores are left missing. The OULAD keys are the public student keys of Kuzilek, Hlosta, and Zdrahal (*Scientific Data*, 2017, CC BY 4.0).

## Related code

- Public code and result tables: [frozen-warning-ratio-code](https://github.com/lyh112358/frozen-warning-ratio-code)
- Private experiment backup: `frozen-warning-ratio-workspace` (the full `warning_experiments` engine)
- Public implementation of the KSEM 2026 line: [ksem2026-kinematic-risk-ensemble](https://github.com/lyh112358/ksem2026-kinematic-risk-ensemble)

## Status

Finalized manuscript: `paper/FWR.pdf` (2026-11-25). It has not been published; there is no venue record for it. The October 2026 drafts are kept under `draft_2026-10/`.

## Citation

```bibtex
@misc{li2026frozenratio,
  title  = {Frozen Warning Ratio: Quota Stability and Window Timing for Cross-Semester Academic Early Warning},
  author = {Li, Yinghe and Chen, Juan and Jia, Haiyang},
  year   = {2026},
  note   = {Manuscript},
  url    = {https://github.com/lyh112358/frozen-warning-ratio-protocol}
}
```

## License

Text and figures: CC BY 4.0 unless stated otherwise. Code in related repositories: MIT.