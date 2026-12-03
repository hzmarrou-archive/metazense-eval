# Metazense Evaluation: Requirements (Phase 1)

| Field | Value |
|---|---|
| Document ID | EV-REQ-001 |
| Version | 0.6 (draft) |
| Date | 2026-12-02 |
| Status | Draft for review |
| Writing standard | ASD-STE100, approximately 80%. Deviations: product names, technical names, requirement keywords. |

### Change history

| Version | Change |
|---|---|
| 0.1–0.2 | The evaluation requirements were part of one combined document (section "FR-EVAL"). |
| 0.3 | Separation into three projects. This document contains the evaluation requirements only. Old IDs FR-EVAL-01 to FR-EVAL-06 are now EV-FR-xx (see the "Was" column). |
| 0.4 | Decision EV-D-02 closed: we keep a held-out set (EV-FR-50 to EV-FR-55). |
| 0.5 | Scoring of the duplication register (Section 4.7), demo scenario checks (Section 4.8), a simple heuristic baseline (EV-FR-32), concrete questions EV-CQ-16 to EV-CQ-21. |
| 0.6 | Scoring of the diagnosis (Section 4.9): cause hypotheses, justified needs, evidence, recommendations. Scores for each diagnostic pack. EV-CQ-22, EV-CQ-23. |

---

## 1. About this document

This document gives the requirements for the evaluation harness. The harness measures the quality of Metazense against a test enterprise with a known architecture.

### 1.1 Separation rule

The harness is one of three separate projects:

| Project | Purpose | Relation to the harness |
|---|---|---|
| `metazense` | The platform. | Gives its export (MZ FR-EXP-03). It does not read anything from the harness. |
| `autosure` | The test enterprise. | Gives its ground truth, noise register and change records. |
| `metazense-eval` | The evaluation harness (this project). | The only project that reads both the ground truth and the Metazense output. |

### 1.2 Document set

| No. | Document | Content | Status |
|---|---|---|---|
| 01 | `01-requirements.md` | What the harness must do (this document) | Draft |
| 02 | `02-competency-questions-spec.md` | The concrete competency questions and their correct answers | To do |
| 03 | `03-alignment-spec.md` | How the harness maps Metazense elements to ground truth elements | To do |
| 04 | `04-scoring-spec.md` | Metrics, formulas, reports | To do |
| 05 | `05-baseline-tools-spec.md` | How the harness runs and scores the third-party tools | To do |

### 1.3 Requirement keywords

| Keyword | Meaning |
|---|---|
| MUST | The requirement is mandatory. |
| SHOULD | The requirement is recommended. If you do not obey it, write the reason. |
| MAY | The requirement is optional. |

---

## 2. Definitions

| Term | Definition |
|---|---|
| Alignment | The mapping between an element in the Metazense output and an element in the ground truth. |
| Baseline | The score of a third-party tool on the same test enterprise. |
| Calibration | The agreement between the confidence values of Metazense and the real correctness. |
| Held-out set | A part of the ground truth that the harness never shows in detail to the Metazense developers. |
| Precision | The part of the items that Metazense found that are correct. |
| Recall | The part of the correct items that Metazense found. |
| Run | One evaluation of one Metazense version on one AutoSure version. |

---

## 3. Inputs

| Input | Source | Format |
|---|---|---|
| Ground truth | `autosure` | ArchiMate Model Exchange File Format, plus BPMN for the process (see AutoSure decision AS-D-02) |
| Noise register | `autosure` | YAML |
| Change records | `autosure` | One for each evolution step |
| Metazense export | `metazense` | RDF (Turtle or JSON-LD), with evidence and confidence (MZ FR-EXP-03) |
| Baseline tool outputs | Third-party tools | Their own formats |
| Planted facts register | `autosure` | AutoSure requirements, Section 4.13, and the ground truth files |
| Correct duplication register | `autosure` | Part of the ground truth: one line for each duplication, with type, justification and correct action |
| Metazense duplication register | `metazense` | CSV (FR-DUP-11) |
| Metazense data product contract | `metazense` | ODCS YAML (FR-DPC-01) |
| Planted causes register | `autosure` | AutoSure requirements, Section 4.14, and the ground truth files |
| Metazense diagnosis | `metazense` | Symptoms, mechanisms, cause hypotheses and recommendations in the export (FR-EXP-03) |

---

## 4. Functional requirements

### 4.1 Alignment

| ID | Was | Requirement |
|---|---|---|
| EV-FR-01 | — | The harness MUST map each element in the Metazense output to zero or one element in the ground truth. |
| EV-FR-02 | — | The harness MUST map the Metazense ontology to the ArchiMate element types and relation types. |
| EV-FR-03 | — | The harness MUST record each alignment with its method (exact identifier, name rule, manual). |

### 4.2 Scores

| ID | Was | Requirement |
|---|---|---|
| EV-FR-10 | FR-EVAL-01, 02 | The harness MUST calculate precision and recall for elements and for relations, for each layer. |
| EV-FR-11 | — | The harness MUST calculate a separate score for the relations across layers. These relations show the quality of the linker. |
| EV-FR-12 | FR-EVAL-03 | The harness MUST calculate the score for each competency question. |
| EV-FR-13 | — | The harness MUST calculate the part of the noise items that Metazense found. |
| EV-FR-14 | — | The harness SHOULD calculate the calibration of the confidence values. Example: of all relations with confidence 0.9 or more, which part is correct? |
| EV-FR-15 | FR-EVAL-04 | The harness MUST calculate the precision and the recall of change detection after each evolution step. It MUST use the change record of AutoSure as the correct answer. |

### 4.3 Competency questions

| ID | Was | Requirement |
|---|---|---|
| EV-FR-20 | — | The harness MUST contain a concrete version of each generic Metazense competency question (MZ CQ-01 to CQ-15) for AutoSure. |
| EV-FR-21 | — | The harness MUST get the correct answer of each concrete question from the ground truth, automatically. |

The concrete questions for AutoSure Phase 1:

| ID | Generic | Concrete question for AutoSure |
|---|---|---|
| EV-CQ-01 | CQ-01 | Which steps does the process Motor Claim Handling have, and in which sequence? |
| EV-CQ-02 | CQ-02 | Which application supports each step of Motor Claim Handling? |
| EV-CQ-03 | CQ-03 | Which API endpoints does the step Policy Validation call? |
| EV-CQ-04 | CQ-04 | Which tables does the step Claim Registration write to? |
| EV-CQ-05 | CQ-05 | Which business capability does each application support? |
| EV-CQ-06 | CQ-06 | Which applications call Policy Administration, and through which interface? |
| EV-CQ-07 | CQ-07 | If we remove Policy Administration, which process steps stop? |
| EV-CQ-08 | CQ-08 | If we change the column `claim_status` of the claims table, which code, pipelines, reports and process steps must change? |
| EV-CQ-09 | CQ-09 | Where does personal customer data occur, and where does it go? |
| EV-CQ-10 | CQ-10 | Which events does Claims Management publish, and which components consume them? |
| EV-CQ-11 | CQ-11 | On which containers and databases does each application run? |
| EV-CQ-12 | CQ-12 | Which integrations exist in the code but not in the enterprise documents? |
| EV-CQ-13 | CQ-13 | Which statements in the enterprise documents do not agree with the code? |
| EV-CQ-14 | CQ-14 | What changed in the architecture between the baseline and evolution step 1? |
| EV-CQ-15 | CQ-15 | Which elements have a low confidence, and is the low confidence justified? |
| EV-CQ-16 | CQ-16 | Which physical copies of the repair invoices exist, where are they, and how are they made? |
| EV-CQ-17 | CQ-17 | Which repair metrics have the same name but different formulas, or different names but the same formula? |
| EV-CQ-18 | CQ-18 | Which copies of the Repair Partner Performance data have no reads since 2026-04-01, and what do they cost each month? |
| EV-CQ-19 | CQ-19 | Who owns each copy of the Repair Partner Performance data, which teams use it, and what is its probable purpose? |
| EV-CQ-20 | CQ-20 | What are the sources, transformations, copies and consumers of Repair Partner Performance? |
| EV-CQ-21 | CQ-21 | Which step of Motor Claim Handling has the longest waiting time, and which technical elements realize it? |
| EV-CQ-22 | CQ-22 | Which operating-model causes explain the findings of DP-01 and DP-02, and with which evidence? |
| EV-CQ-23 | CQ-23 | Which recommendations for Repair Partner Performance and Motor Claim Handling are process, ownership or governance fixes? |

### 4.4 Baselines

| ID | Was | Requirement |
|---|---|---|
| EV-FR-30 | FR-EVAL-06 | The harness MUST run third-party tools on AutoSure and score them with the same metrics. Phase 1 tools: CodeBoarding, OpenMetadata alone, PM4Py. |
| EV-FR-31 | — | The harness SHOULD show for each layer which tool gives the best score. |
| EV-FR-32 | — | The harness MUST run a simple heuristic baseline for duplication. It represents one day of work of a data engineer: SQL rules on the query history (for example: tables with no reads for 90 days, tables made with `CREATE TABLE AS SELECT`) and the lineage of OpenMetadata. Metazense MUST give a clearly better score than this baseline. |

### 4.5 History and reports

| ID | Was | Requirement |
|---|---|---|
| EV-FR-40 | FR-EVAL-05 | The harness MUST store the scores of each run, with the Metazense version and the AutoSure version. |
| EV-FR-41 | — | The harness MUST show the scores over time. |
| EV-FR-42 | — | The harness MUST make a report for the Metazense developers. The report MUST show the scores and the types of errors. |
| EV-FR-43 | — | The report MUST NOT show the details of the held-out set. It MAY show only its total score. See decision EV-D-02. |

### 4.6 Held-out set

| ID | Was | Requirement |
|---|---|---|
| EV-FR-50 | EV-D-02 | The harness MUST divide the test material into a development set and a held-out set. |
| EV-FR-51 | — | The held-out set MUST contain approximately 30% of the noise items, one complete evolution step, and a second concrete version of each competency question (for different elements). |
| EV-FR-52 | — | For the development set, the harness MUST show all scores and all errors with details. |
| EV-FR-53 | — | For the held-out set, the harness MUST show only the total scores. It MUST NOT show the errors or the items. |
| EV-FR-54 | — | The harness MUST run the held-out set only at the end of a phase, or when the user requests it. Each held-out run MUST be recorded. |
| EV-FR-55 | — | The harness MUST show the difference between the development score and the held-out score. A large difference is a warning for overfitting. |

### 4.7 Duplication register scoring

| ID | Requirement |
|---|---|
| EV-FR-60 | The harness MUST compare the Metazense duplication register with the correct duplication register. |
| EV-FR-61 | The harness MUST calculate the precision and the recall of the findings (was each duplication found, and is each finding a real duplication?). |
| EV-FR-62 | The harness MUST calculate the accuracy of the finding type (physical copy, virtual copy, repeated transformation, conflicting metric, repeated access path). |
| EV-FR-63 | The harness MUST calculate the agreement of the proposed action with the correct action. |
| EV-FR-64 | The harness MUST calculate the recall of the findings that the metadata platform did not know (copies outside the catalog). This is a main differentiator. |
| EV-FR-65 | The harness MUST calculate the recall of the metric conflicts. |
| EV-FR-66 | The harness MUST compare the monthly cost of each copy with the cost in the ground truth. The difference SHOULD be less than 10%. |
| EV-FR-67 | The harness SHOULD check the draft data product contract: the share of the factual fields that are correct, and the share of the open fields that are correctly marked as open. |

### 4.8 Demo scenario checks

| ID | Requirement |
|---|---|
| EV-FR-70 | For each demo scenario (DS-A to DS-G), the harness MUST check the expected results of the demo script (AutoSure document 08). |
| EV-FR-71 | The result of each demo check MUST be "pass" or "fail", with the missing or wrong items. |
| EV-FR-72 | Phase 1 acceptance MUST use the demo checks of DS-A and DS-B. |

### 4.9 Diagnosis scoring

| ID | Requirement |
|---|---|
| EV-FR-80 | For each planted symptom, the harness MUST check if the primary cause category of the planted cause is in the top 3 cause hypotheses of Metazense (top-3 recall). |
| EV-FR-81 | The harness MUST calculate the precision of the cause hypotheses: the share of proposed causes that match a planted cause category. |
| EV-FR-82 | The harness MUST check the justified needs: for PC-02 and PC-07, Metazense MUST NOT propose a problem cause. Each false problem cause is an error. |
| EV-FR-83 | The harness MUST check that each cause hypothesis refers to at least one item of the planted evidence (for example the correct ticket or document). |
| EV-FR-84 | The harness SHOULD check that the fix type of each recommendation agrees with the correct recommendation. |
| EV-FR-85 | The harness MUST give all scores for each diagnostic pack (DP-01, DP-02) separately. |
| EV-FR-86 | The harness MUST check that the diagnosis names teams and roles, not persons (Metazense NFR-12). |

---

## 5. Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| EV-NFR-01 | Isolation | The harness MUST be the only component that reads both the ground truth and the Metazense output. |
| EV-NFR-02 | Independence | The harness MUST NOT change the Metazense output or the ground truth. |
| EV-NFR-03 | Reproducibility | Two runs with the same inputs MUST give the same scores. |
| EV-NFR-04 | Hosting | The harness MUST run on infrastructure that we control. |
| EV-NFR-05 | Traceability | Each score MUST refer to the requirement or the competency question that it measures. |

---

## 6. Open decisions

| ID | Decision | Options | Recommendation | How to decide |
|---|---|---|---|---|
| EV-D-01 | How does the harness align Metazense elements with ground truth elements? | (A) Exact match on a technical identifier (for example a table name or a file path). (B) Rules on names and types. (C) A manual mapping file. (D) A mix: A first, then B, then C for the rest. | D. | Document 03. |


### 6.1 Closed decisions

| ID | Decision | Result | Date |
|---|---|---|---|
| EV-D-02 | Do we keep a held-out set to prevent overfitting? | Yes. See Section 4.6. | 2026-12-02 |

---

## 7. Acceptance criteria for Phase 1

1. The harness reads the AutoSure ground truth and the Metazense export.
2. The harness gives element and relation scores for each layer.
3. The harness gives a score for each of the 15 concrete competency questions.
4. The harness gives the change detection score for evolution step 1.
5. The baseline scores of CodeBoarding, OpenMetadata alone and PM4Py are available.
6. The scores of each run are stored and can be compared.
7. The duplication register scores (EV-FR-60 to EV-FR-66) are available, with the comparison to the heuristic baseline (EV-FR-32).
8. The demo checks of DS-A and DS-B pass.
9. The diagnosis scores (EV-FR-80 to EV-FR-86) are available for DP-01 and DP-02.
