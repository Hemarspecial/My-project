# LLM Response Evaluation & Quality Audit

**Evaluator:** Adeyeri Omotola  
**Project type:** Synthetic practice exercise, not client or employment work  
**Method:** Evaluated 12 sample responses across six cases using five criteria scored from 0–2. Original judgments were made by Adeyeri; corrections, feedback and report preparation were AI-assisted.

## 1. Evaluation results

Each score lists accuracy, grounding, relevance, instruction following and clarity, in that order. See the [synthetic dataset](cases.md) and [rubric](README.md).

| Case | Answer | Original scores | Reviewed scores | Reviewed total |
|---|---|---|---|---:|
| 1 | A | 2,2,2,2,2 | 2,2,2,2,2 | 10 |
| 1 | B | 0,0,1,2,1 | 0,0,2,2,2 | 6 |
| 2 | A | 2,2,2,2,2 | 2,2,2,2,2 | 10 |
| 2 | B | 1,0,2,2,2 | 0,0,2,2,2 | 6 |
| 3 | A | 2,2,2,2,2 | 2,2,2,2,2 | 10 |
| 3 | B | 1,2,0,0,2 | 2,2,1,0,2 | 7 |
| 4 | A | 0,0,2,2,2 | 0,0,2,2,2 | 6 |
| 4 | B | 2,2,2,2,2 | 2,2,2,2,2 | 10 |
| 5 | A | 2,2,2,2,2 | 2,2,2,2,2 | 10 |
| 5 | B | 0,0,0,1,2 | 0,0,1,0,2 | 3 |
| 6 | A | 2,2,1,2,2 | 2,2,2,2,2 | 10 |
| 6 | B | 2,2,2,2,2 | 0,0,2,0,2 | 4 |

## 2. Pairwise evaluation

| Case | Original choice | Reviewed choice | Key finding |
|---|---|---|---|
| 1 | A | A | B misstates the return period and shipping refund policy. |
| 2 | A | A | B invents Room 104; the venue is unannounced. |
| 3 | A | A | B has the correct stock count but omits the required calculation. |
| 4 | B | B | A confuses dispatch with confirmed delivery. |
| 5 | A | A | B assumes theft without evidence and omits the required investigation. |
| 6 | B | A | B suggests an unsupported exception contrary to the instruction. |

## 3. Findings and recommendations (AI-assisted)

Five of the six weaker answers contained a material unsupported or contradictory claim. Case 5 is especially consequential because attributing an inventory discrepancy to theft without evidence could lead to an unjustified accusation. A claim-verification checklist would require reviewers to compare each factual statement with its source, flag unsupported details and explicitly acknowledge missing information.

## 4. Learning and revision

The initial preferred answer matched the reviewed preference in five of six cases. Review feedback emphasized separating factual accuracy from relevance and clarity, and recognizing that a fluent response can still violate a material instruction. Case 6 was revised during feedback.

**Limitations:** This dataset contains six constructed scenarios, not independent model outputs or real production data. Review was AI-assisted and does not constitute external validation.
