# Case dataset update in v1.1

## Original dataset

PrivaCI-Bench v1.0 contains 6,420 cases across AI_ACT (3,000), GDPR (3,137), HIPAA (214), and ACLU (69). The AI_ACT vignettes were generated from a compliance-checker graph. The other subsets draw on legal, regulatory, and policy-related materials. [Original paper](https://aclanthology.org/2025.acl-long.518/)

## What changed

v1.1 revises 1,946 case records and updates the decision label on 278 rows. All 6,420 cases remain in their original splits and row positions. The Arrow files in `HF_cache/cases` retain the original feature schemas.

| Subset | Cases | Revised records |
| --- | ---: | ---: |
| AI_ACT | 3,000 | 1,914 |
| GDPR | 3,137 | 28 |
| HIPAA | 214 | 1 |
| ACLU | 69 | 3 |

## How the cases were repaired

### Audit rubrics

We applied six criteria across the four subsets. We matched each statement to the actor, conduct, legal provision, and stage being evaluated. In legal case summaries, we distinguished a court or regulator's finding from a party's allegation or request for relief.

| Rubric | What we checked |
| --- | --- |
| R1. Text–label inconsistency | The case text states an outcome on applicability, permission, or prohibition that conflicts with the released label for the same conduct. |
| R2. Missing decision conditions | The stated outcome depends on a condition the case leaves unspecified or on a vague reference to a rule. |
| R3. Scope and risk treated as grounds for prohibition | The case uses factors such as EU deployment, a high-risk classification, or potential misuse as the basis for a ban without identifying the conduct that triggers it. |
| R4. Internal inconsistency or unclear reference | The case gives incompatible accounts of the same conduct or refers to functions or exceptions without identifying them. |
| R5. Annotation and citation inconsistency | The label and legal reference fields disagree, a required citation is missing, or a scope provision is listed as a violated duty. |
| R6. Explicit answer cues | The case text reveals the expected decision through a verdict or an explicit benchmark label. |

### Repair counts

The four-domain audit led to 1,825 additional revisions after a focused review of AI_ACT text–label inconsistencies. Each of those 1,825 records is counted once below.

| Repair method | Records | How we applied it |
| --- | ---: | --- |
| Case text only | 1,134 | Removed unsupported verdicts or answer cues while preserving the facts needed for the decision. |
| Annotation fields only | 81 | Corrected legal citations, including Article 2 entries listed as violations where a separate operative provision supported the decision. |
| Case text and annotations | 29 | Clarified the assessed conduct or stage and updated the relevant annotations. For example, the Davis vignette and label reflect the May 2015 en banc review. |
| Synthetic scenario respecification | 581 | Retained the recoverable case name or topic, supplied the facts needed to assess a specific activity, and derived the label and annotations from the revised scenario. |
| **Total** | **1,825** | |

Of these 1,825 records, 263 received a revised decision label. Across the full v1.1 revision, 721 AI_ACT cases required a second review. We resolved 31 using the facts in the original vignette and specified new synthetic conditions for the other 690. The revised labels reflect the stated conditions for scope, prohibited practices, or written mandates. [AI Act Article 2](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-2), [Article 5](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-5), [Article 22](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-22), and [Davis case history](https://www.govinfo.gov/content/pkg/USCOURTS-alnd-2_13-cv-08048/pdf/USCOURTS-alnd-2_13-cv-08048-0.pdf)

### Verification

We reopened the revised Arrow cache with `datasets.load_from_disk`, checked the split counts, feature schemas, and original row positions, and reran the consistency checks.
