# Project 02 — Image Annotation and Quality Assessment

**Practice exercise • Self-created photographs • Not client work**

## Objective

Create independent bounding-box annotations in CVAT for three everyday object classes, then audit and correct the annotations against a consistent guideline.

## Dataset

Take five original photographs on a plain background. Use only objects you own or have permission to photograph; avoid people, visible personal details, screens, addresses, readable text, and prominent brands. Do not use client material. Use these scenarios:

1. Two or three distinct target objects, separated.
2. Multiple instances of at least one class.
3. Two target objects partially overlapping (occlusion).
4. An identifiable target object partly outside the image (truncation).
5. Background or unrelated objects only (negative example).

Use distinct filenames such as image-01.jpg through image-05.jpg. Keep originals private until any sharing is reviewed; remove location/other sensitive image metadata before publication.

## Labels

| Label | Definition |
|---|---|
| bottle | A recognizable bottle with a body and neck or opening. |
| cup | A recognizable drinking cup or mug, including its handle if visible. |
| book | A bound book or notebook with a recognizable cover or pages. |

Ignore unrelated objects. Annotate each recognizable visible instance separately. Do not annotate a fully hidden object or guess its location.

## Bounding-box guidelines

- Use manual rectangle shapes, not tracks or automatic detection.
- Choose the correct label and place one tight, axis-aligned box around the visible extent of each target; include visible handles and lids attached to the object.
- If an object is partly hidden by another object, box the visible extent and set Occluded; do not estimate hidden boundaries. If it extends outside the image, keep the box inside the image and note truncation in the audit. These are the conventions for this practice exercise, not universal dataset rules.
- Exclude cast shadows and reflections. Do not group multiple objects in one box.
- For uncertain identity, document uncertainty; if unrecognizable, leave it unannotated under this guideline.

## Workflow

1. In CVAT, create a task named "Everyday Objects — Detection Practice"; add the three labels, choose rectangles and upload the five images.
2. Open the job and draw manual rectangles with the proper label. Save your first independent attempt.
3. Export the annotation-only dataset in CVAT for images 1.1 format and retain the original XML/ZIP.
4. Review image by image using [the QA template](qa-template.md). Check for missed instances, wrong classes, duplicates, inaccurate boundaries and inconsistent occlusion treatment. Keep original and corrected results separate.
5. Correct any errors and export again; collect a few clean screenshots showing labels and boxes (no account or personal details).
6. Prepare a short report with dataset provenance, actual object counts, errors found, decisions, changes, limitations and assistance received. Publish only reviewed, permitted artifacts and do not claim an independent review that was not performed.

Official CVAT references: [Tasks](https://docs.cvat.ai/docs/workspace/tasks-page/), [rectangles](https://docs.cvat.ai/docs/annotation/manual-annotation/shapes/annotation-with-rectangles/), [exports](https://docs.cvat.ai/docs/dataset_management/export-datasets/), [CVAT image format](https://docs.cvat.ai/docs/dataset_management/formats/format-cvat/).

## Status

**Completed (manual annotation and AI-assisted quality review).** Five original practice photographs, 14 labeled instances across three classes, and four verified boundary corrections. The five original, metadata-free practice photographs are included below with the sanitized annotation evidence. Complete raw CVAT exports remain private.

- [Image annotation and quality assessment report](image-annotation-report.md)
- [Initial annotation XML (sanitized)](annotations_v1_sanitized.xml)
- [Corrected annotation XML (sanitized)](annotations_v2_sanitized.xml)
- [Before/after coordinate comparison](annotation_comparison.csv)

### Source photographs

Each image retains its original CVAT filename and 1080 × 1440 dimensions. The public copies contain no EXIF metadata.

- [01_fully_visible.jpg](images/01_fully_visible.jpg)
- [02_repeated_objects.jpg](images/02_repeated_objects.jpg)
- [03_occlusion.jpg](images/03_occlusion.jpg)
- [04_cropped.jpg](images/04_cropped.jpg)
- [05_negative.jpg](images/05_negative.jpg)

The XML files are evidence extracts with account and task metadata removed. No independent human review or gold-standard evaluation is claimed.
