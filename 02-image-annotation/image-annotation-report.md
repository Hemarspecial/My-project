# Project 02 — Object Detection Annotation and Quality Assessment

**Adeyeri Omotola | December 2026 | Independent practice portfolio**

## Objective and methodology

I created five original photographs of everyday objects and manually labeled them using rectangle shapes in CVAT. The exercise demonstrates object detection annotation, class consistency, repeated instances, occlusion, truncation, and negative samples. I retained my first export (CVAT for images 1.1 XML), reviewed the annotations with AI-assisted feedback, made the corrections myself in CVAT, and exported a second version.

The practice guideline requires one tight axis-aligned box per recognizable visible object, with the correct class and no cast shadows; partly obscured objects use the Occluded flag and only their visible extent, while objects truncated by the frame are clipped at the image edge. Unrelated objects are ignored.

## Dataset and annotation inventory

Five self-created still photographs, each 1,080 × 1,440 pixels. No external dataset, client work, or automated labeling was used.

| Image | Scenario | Bottle | Cup | Book | Total |
|---|---|---:|---:|---:|---:|
| 01 | Fully visible objects | 1 | 1 | 1 | 3 |
| 02 | Repeated objects | 2 | 1 | 1 | 4 |
| 03 | Occlusion | 2 | 1 | 1 | 4 |
| 04 | Truncation | 1 | 1 | 1 | 3 |
| 05 | Negative example | 0 | 0 | 0 | 0 |
| **Total** | | **6** | **4** | **4** | **14** |

## Quality audit and corrected export

The first export included all 14 expected objects, with no missing instances, wrong class labels or duplicate annotations observed in the assisted review. The negative example contains no boxes. The rear bottle in image 03 is correctly flagged as occluded; the book in image 04 is truncated at the right image edge (x = 1080) rather than flagged as occluded.

Four boxes needed boundary refinement. I corrected those four and exported V2. The XML comparison verified that the other ten boxes and all class and occlusion flags remained unchanged.

| Image | Object | Issue | V1 → V2 correction (pixels) |
|---|---|---|---|
| 02 | Book | Tighten coverage of the visible book extent | Left 719.80 → 713.70; top 535.70 → 532.70; bottom 902.70 → 911.80 |
| 03 | Rear bottle | Lower edge omitted visible portion | Bottom 395.34 → 428.80; occluded flag retained |
| 03 | Cup | Lower edge slightly above base | Bottom 708.76 → 717.80 |
| 03 | Book | Upper edge slightly too low | Top 383.60 → 371.50 |

The revised boundaries were checked against the source photos with AI-assisted visual overlays. The corrected export has 14 manually sourced boxes within image bounds and one occlusion flag. All four requested refinements were implemented and the initial count was preserved. The 4/14 revised-box count (28.6%) describes corrections made, not model accuracy or inter-annotator agreement.

## Evidence and limitations

- The sanitized V1 and V2 XML extracts preserve image names, dimensions, classes, source, occlusion flags, bounding-box coordinates and z-order. They omit task/owner metadata; they are evidence extracts, not guaranteed standalone CVAT imports.
- The comparison CSV records matched boxes and their before/after coordinate values.
- The five original photographs are published with their original CVAT filenames and dimensions, without EXIF metadata. The images contain incidental product and book text; the full raw CVAT exports remain private. [View the source photographs](images/).
- This is a small, self-created practice dataset. There was no independent human reviewer, external gold standard, measured IoU, model evaluation, precision/recall calculation or client quality score. AI assisted with feedback, comparison and report preparation; I performed the manual labeling and corrections.

## Skills demonstrated

CVAT manual annotation, object instance separation, bounding-box quality review, occlusion and truncation handling, XML export, systematic correction and documentation.
