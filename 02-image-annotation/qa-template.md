# Image annotation QA — submission template

**Status:** Blank; fill from your actual annotation exercise.

- Evaluator:
- Dataset source and permission:
- Date / CVAT format:
- Assistance used:

## Per-image audit

Identify visible target instances from the image, then compare with the first export. On the negative example, check that unrelated objects were not labeled. Count each observed defect; do not assume totals before review.

| Image | Visible target instances | Original boxes | Missed instance | Wrong class | Duplicate / unrelated box | Boundary error | Occlusion error | Notes and correction |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| 01 | | | | | | | | |
| 02 | | | | | | | | |
| 03 | | | | | | | | |
| 04 | | | | | | | | |
| 05 | | | | | | | | |

## Defects and actions

For every defect, record image number, label, what you observed, rule violated, change, and severity (major for missed targets, wrong categories, duplicate/unrelated objects or materially inaccurate bounds; minor for small boundary errors that do not substantially change coverage). Record uncertainty objectively.

## Quality checks

- [ ] All five images reviewed, including negative example.
- [ ] One box for each recognizable target; no extraneous boxes.
- [ ] Boxes fit the visible object and stay within image bounds.
- [ ] Classes and occlusion flags consistent with guidelines.
- [ ] Original annotation export retained and corrections exported separately.
- [ ] No personal data or restricted material in public artifacts.

## Findings

- Total target instances and annotated boxes:
- Defects identified before revision (by category):
- Most frequent or consequential issue:
- Suggested preventive measure:
- What changed after review:
- Limitations and assistance received:

Attach original and corrected XML exports, reviewed sample screenshots and an image list. Share photos only after verifying permission and privacy; remove sensitive metadata first.
