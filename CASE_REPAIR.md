# Case dataset update in v1.1

## Original dataset

PrivaCI-Bench v1.0 contains 6,420 cases across AI_ACT, GDPR, HIPAA, and ACLU. The AI_ACT cases are synthetic vignettes generated from a compliance-checker graph. [Original paper](https://aclanthology.org/2025.acl-long.518/)

## What changed

v1.1 revises 121 AI Act cases flagged for review. The case text changed in all 121 records and the decision label changed in 15. All 6,420 cases retain their original splits, row positions, and feature schemas. The other 6,299 cases are identical to v1.0.

| Subset | Cases | Revised cases | Decision labels changed |
| --- | ---: | ---: | ---: |
| AI_ACT | 3,000 | 121 | 15 |
| GDPR | 3,137 | 0 | 0 |
| HIPAA | 214 | 0 | 0 |
| ACLU | 69 | 0 | 0 |
| **Total** | **6,420** | **121** | **15** |

## How the cases were repaired

### Repair methods

| Method | Cases | How it was applied |
| --- | ---: | --- |
| Clarify synthetic scenarios | 109 | Retained the original topic and supplied facts about the assessed actor, activity, and deployment conditions. Updated the decision and annotation fields to match the clarified scenario. |
| Edit case text and annotations | 8 | Clarified the conduct or removed a conflicting conclusion, then aligned the relevant labels, information-flow fields, or citations. |
| Edit case text only | 4 | Removed or clarified misleading language while preserving the facts and existing annotations. |
| **Total** | **121** | |

Among the 15 decision label changes, 12 moved from `permit` to `not applicable`, one from `prohibit` to `not applicable`, and two from `prohibit` to `permit`.

### Audit rubrics

A case could trigger multiple rubrics. The counts show how many of the 121 cases triggered each check before repair.

| Rubric | What we checked | Cases flagged |
| --- | --- | ---: |
| R1. Text–label inconsistency | Whether the narrative outcome conflicts with the decision label for the assessed conduct. | 117 |
| R2. Missing decision conditions | Whether the case states the facts needed to apply the relevant rule or exception. | 28 |
| R3. Scope or risk treated as sufficient for prohibition | Whether a prohibition is grounded in specific conduct covered by the cited provision. | 23 |
| R4. Internal inconsistency or unclear reference | Whether the text consistently identifies the actor, conduct, and exception under review. | 28 |
| R5. Annotation and citation inconsistency | Whether the decision label and citations agree and whether cited scope provisions are recorded as scope references. | 3 |
| R6. Explicit answer cues | Whether the case text gives away the expected decision through an explicit verdict or label. | 117 |

### Verification

We compared every released row with v1.0 and confirmed that only the 121 selected AI_ACT rows differ. We reopened the Arrow cache with `datasets.load_from_disk` and checked the row counts, order, and schemas. The release archive includes a row index and a change log for the revised cases.
