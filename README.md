# EduMate — AI-Powered Course Material Learning Assistant

> EduMate helps university students understand course materials by answering questions and explaining concepts using AI, with every answer grounded in the selected documents and supported by source references.

## Problem Statement

University students often struggle to understand complex concepts and find specific information in lengthy lecture notes and textbooks. EduMate uses AI to retrieve relevant information from course documents and generate simple, understandable explanations supported by source references.

## Evidence of the Problem

- Open educational resources such as [OpenStax](https://openstax.org/higher-education) give students free textbooks, but students must still search through long materials to find and understand specific concepts.
- Research on retrieval-augmented generation (RAG) in education identifies hallucination, outdated knowledge and limits in information retrieval as challenges for AI-based learning support ([Systematic Survey](https://doi.org/10.1016/J.CAEAI.2025.100417)).

## Initial Related Work / Existing Approaches

- **Traditional educational chatbots:** Can answer predefined questions but may struggle with flexible questions ([ScienceDirect](https://www.sciencedirect.com/science/article/pii/S2949719124000499)).
- **RAG-based educational systems:** Retrieve relevant information to support AI-generated answers but may still produce unsupported information.
- **Open educational resources:** Provide accessible textbooks, but students may still need help locating and understanding specific concepts.

## Engineering Gap / Limitation

Existing learning resources do not always provide interactive explanations, while general-purpose AI assistants may generate answers that are not supported by the student's course materials. EduMate aims to provide document-grounded answers, simplified explanations and source references. This is a practical engineering gap, not a claim of scientific novelty.

## Project Objectives

- **O1:** To design an AI learning assistant that answers questions using selected course materials.
- **O2:** To develop a RAG-based system with semantic search and document retrieval.
- **O3:** To evaluate answer correctness, source relevance, groundedness, and response time.

## Target Users

Undergraduate university students, initially focusing on selected computing and engineering subjects.

## Application Scope

**Supported tasks:** process PDF course materials, answer natural-language questions, explain concepts in simple language, summarise a specified section or topic, show source references and say when the materials do not contain enough evidence.

**Out of scope:** academic advising or course registration, answering from knowledge outside the indexed materials, completing graded assignments or exams, medical/legal/financial/mental health advice and replacing lecturers or original textbooks.

## Main Features

- PDF course material processing
- Question answering using natural language
- Simplified explanations of difficult concepts
- Study material summaries
- Source references for generated answers
- Abstention when evidence is insufficient
- Refusal and redirect for out-of-scope requests

## Data Sources

- **S01 (used):** [OpenStax *Introduction to Python Programming*](https://openstax.org/details/books/introduction-python-programming): official PDF, 397 pages, ISBN 978-1-961584-45-7, original 2024, ©2026 notice, CC BY-NC-SA 4.0 (listed as D1 in the data inventory). Prepared in Week 3 and audited in Week 4.
- **S02 (not processed):** [OpenStax *College Physics 2e*](https://openstax.org/details/books/college-physics-2e) (listed as D2 in the data inventory). OpenStax states that written permission is needed to ingest this book into LLM or generative AI offerings, so it is not used until permission is confirmed.
- Other references: [OpenStax textbook collection](https://openstax.org/subjects) and [OpenStax Higher Education](https://openstax.org/higher-education).
- Additional publicly accessible textbooks relevant to the selected subject will be documented before implementation. Exact titles, editions, and access permissions will be confirmed before use.
- Source text © OpenStax, Rice University, used under CC BY-NC-SA 4.0. The source PDF is not stored in this repository. Download it from OpenStax.

## Requirements Summary

Full details are in [`docs/week2_requirements.md`](docs/week2_requirements.md).

| Type | IDs | Focus |
|---|---|---|
| Functional | FR1–FR7 | PDF ingestion, question answering, source references, simplified explanations, summaries, abstention, scope refusal |
| Non-functional | NFR1–NFR6 | Latency, correctness, retrieval relevance, cost, maintainability, usability |
| Responsible AI | RAI1–RAI7 | Groundedness, citations, abstention, scope and academic integrity, over-reliance, source provenance, privacy |

## Evaluation Plan

The system will be evaluated using a curated set of questions with reference answers. Full criteria are in [`docs/week2_evaluation_criteria.md`](docs/week2_evaluation_criteria.md).

| Criterion | Metric | Threshold |
|---|---|---|
| Answer correctness | Correct response rate | ≥ 80% |
| Retrieval relevance | Hit rate @ top 5 passages | ≥ 85% |
| Groundedness | Answers with all claims supported | ≥ 90% |
| Source citation and support | Citation presence and citation–source match | 100% and ≥ 95% |
| Abstention | Correct abstention and false abstention | ≥ 90% and ≤ 15% |
| Out-of-scope refusal | Refusal-and-redirect success rate | ≥ 95% |
| Explanation clarity | Mean clarity score (1–5) | ≥ 4.0 |
| Response latency | p90 latency | < 8,000 ms |
| Inference cost | Cost per 100 queries | < US$1.00 (illustrative) |

**Test sets:** ≥ 50 answerable questions with reference answers, ≥ 20 unanswerable questions, and ≥ 20 out-of-scope queries.

## V1 Architecture

![EduMate V1 architecture](docs/week2_architecture_v1.png)

The V1 architecture starts from the simplest flow (Student → Application → Language Model Service → Response) and adds components only where requirements need them: document processing and a knowledge source for grounding, retrieval, an evidence sufficiency check for abstention, a scope/safety control, and an evaluation point. Architecture decisions, trade-offs and the requirements traceability matrix are in [`docs/week2_architecture_decisions.md`](docs/week2_architecture_decisions.md).

## Data Pipeline (Week 3)

![EduMate V1 data pipeline](docs/week3_pipeline_diagram.png)

The Document Processing component was built as a V1 data pipeline for the PDF source: **source → ingest → inspect → prepare → validate output → record lineage** (notebook: [`notebooks/week3_pipeline.ipynb`](notebooks/week3_pipeline.ipynb)).

- **Input:** 397 pages, 558,088 extracted characters (554,029 after whitespace cleaning).
- **Preparation:** paragraph-aware chunks of up to 500 characters, giving 1,117 chunks (fixed-size chunking gave 1,109).
- **Outputs:** `prepared_text.jsonl` and run manifests with source and output SHA-256 checksums.
- **Known limitations:** repeated footer text in 187 of 1,117 chunks, no page numbers stored, and some mid-sentence chunk boundaries.

Decisions, stage contracts, and provenance caveats are in [`docs/week3_pipeline_decisions.md`](docs/week3_pipeline_decisions.md).

## Technology Stack (Provisional)

Specific technologies will be selected and refined in later topics. Current candidates:

- Python
- Streamlit
- Sentence Transformers
- FAISS or ChromaDB
- Large Language Model (LLM)
- Retrieval-Augmented Generation (RAG)

## Responsible AI

- Display source references to support verification.
- Abstain instead of generating unsupported answers when evidence is insufficient.
- Refuse out-of-scope requests, including requests to complete graded work.
- Use reputable learning materials and record document titles, versions, and URLs.
- Tell students that answers are AI-generated and should be verified against the original materials.
- Avoid storing personal identifiers from student queries.
- Audit prepared data for quality, bias, and rights before model integration, and mark unverified items as N.V.

## Documentation

| File | Description |
|---|---|
| [`docs/week1_project_scope.md`](docs/week1_project_scope.md) | Week 1 project scope |
| [`docs/week1_observation_sheet.md`](docs/week1_observation_sheet.md) | Week 1 observation sheet |
| [`docs/week1_system_map.png`](docs/week1_system_map.png) | Week 1 system map |
| [`docs/week2_requirements.md`](docs/week2_requirements.md) | Project framing, application scope, functional, non-functional, and Responsible AI requirements |
| [`docs/week2_evaluation_criteria.md`](docs/week2_evaluation_criteria.md) | Evaluation criteria, datasets, and clarity rubric |
| [`docs/week2_architecture_decisions.md`](docs/week2_architecture_decisions.md) | Architecture needs, ADRs, traceability matrix, and reflection |
| [`docs/week2_architecture_v1.png`](docs/week2_architecture_v1.png) | V1 conceptual architecture diagram |
| [`docs/week3_data_inventory.md`](docs/week3_data_inventory.md) | Data sources, access rights, version details, and inspection evidence |
| [`docs/week3_pipeline_decisions.md`](docs/week3_pipeline_decisions.md) | Part B comparison, chosen configuration, stage contracts, ETL and batch decisions, and provenance caveats |
| [`docs/week3_pipeline_diagram.png`](docs/week3_pipeline_diagram.png) | Executed V1 data pipeline workflow with two failure points |
| [`notebooks/week3_pipeline.ipynb`](notebooks/week3_pipeline.ipynb) | Runnable V1 data pipeline notebook (PDF pathway) |
| [`data/week3_manifest.json`](data/week3_manifest.json) | Part B lineage manifest (source-to-output checksums) |
| [`data/pipeline_v1/documents/prepared_text.jsonl`](data/pipeline_v1/documents/prepared_text.jsonl) | Prepared text chunks from the Part C pipeline |
| [`data/pipeline_v1/documents/pipeline_manifest.json`](data/pipeline_v1/documents/pipeline_manifest.json) | Part C pipeline run manifest and provenance |
| [`docs/week4_data_quality_report.md`](docs/week4_data_quality_report.md) | Data quality and bias audit report with quality-gate decision |
| [`docs/week5_model_selection_decision_record.md`](docs/week5_model_selection_decision_record.md) | Model Selection Decision Record (MSDR): candidates, constraints, evaluation, and decision status |
| [`docs/week6_integration_report.md`](docs/week6_integration_report.md) | Integration report: configuration comparison, controls, security tests, provisional baseline |
| [`src/ai_service.py`](src/ai_service.py) | Integrated service module: input checks, validation, output checks |
| [`config/integration_configs_v1.json`](config/integration_configs_v1.json) | Pinned model, three prompt configurations, promoted ID (V2) |
| [`notebooks/week6_ai_integration.ipynb`](notebooks/week6_ai_integration.ipynb) | Week 6 evaluation, security and regression notebook |
| [`evaluation/week6_prompt_context_comparison.csv`](evaluation/week6_prompt_context_comparison.csv) and [`evaluation/week6_security_tests.csv`](evaluation/week6_security_tests.csv) | Item-level configuration results and security test results |
| [`notebooks/week5_model_selection.ipynb`](notebooks/week5_model_selection.ipynb) | Adapted notebook that runs the private evaluation on the candidate models |
| [`evaluation/week5_private_eval.json`](evaluation/week5_private_eval.json) | 10-item private evaluation specification (practice-only synthetic evidence) |
| [`evaluation/week5_evaluation_results.csv`](evaluation/week5_evaluation_results.csv) | Item-level results for 3 models on 10 items (scores, latency, failure types, review notes) |
| [`evaluation/week5_summary.json`](evaluation/week5_summary.json) and [`evaluation/week5_run_config.json`](evaluation/week5_run_config.json) | Summary metrics, and hardware, settings, and model commit hashes |

## Data Quality Gate (Week 4)

Full report: [`docs/week4_data_quality_report.md`](docs/week4_data_quality_report.md).

- **Decision:** GO WITH CONDITIONS for the Part C prepared text from *Introduction to Python Programming*, for coursework prototype development only.
- **Unresolved actions:**
  - Strip repeated footer text (187 of 1,117 chunks) and add a page or section locator to each chunk.
  - Check whether OpenStax restricts AI use of this book and obtain permission or lecturer confirmation before sending any chunk to a model service.
  - Record the download date and edition in the manifest.
  - Complete the checks marked N.V.: duplicate count and an accuracy spot-check of 10–20 chunks against the PDF.

## Model Selection (Week 5)

Full record: [`docs/week5_model_selection_decision_record.md`](docs/week5_model_selection_decision_record.md).

- **Decision status: Provisional, no candidate accepted.** Granite-3.3-2B-Instruct is the preferred candidate for further investigation only. It is the only model that met the quality threshold, but it failed the latency threshold on my machine.
- **Evaluation evidence:** three open-weight models (all Apache-2.0, free) were run locally on 10 items using [`notebooks/week5_model_selection.ipynb`](notebooks/week5_model_selection.ipynb) and [`evaluation/week5_private_eval.json`](evaluation/week5_private_eval.json). Item-level results are in [`evaluation/week5_evaluation_results.csv`](evaluation/week5_evaluation_results.csv).

| Candidate | Task success (10 items) | p90 latency | Mandatory criteria (at least 8 of 10, p90 at most 8 s) |
|---|---|---|---|
| A: Qwen2.5-1.5B-Instruct | 7 / 10 | 4.36 s | Fail (quality) |
| B: SmolLM2-1.7B-Instruct | 3 / 10 | 2.70 s | Fail (quality) |
| C: Granite-3.3-2B-Instruct | 10 / 10 | 31.89 s | Fail (latency) |

- **Evaluation input:** practice-only synthetic evidence, because the Topic 4 permission condition for the S01 text is unresolved. A practice-only run does not show readiness for the real corpus.
- **Outstanding actions:**
  - Rerun Granite with a quantised or half-precision setup, or on a GPU with more memory, and measure p90 latency again.
  - Add Topic 6 controls (evidence check, scope control, structured output), then rerun A and C.
  - Resolve the AI-use permission for S01, then rerun the evaluation on real chunks.
  - Amend the Topic 2 cost requirement (NFR4) to a US$0 direct-cost target, since there is no budget.
  - Complete the Topic 4 conditions: strip footer text, add page locators, and finish the N.V. checks.

## Integration (Week 6)

Full report: [`docs/week6_integration_report.md`](docs/week6_integration_report.md).

- **Status: provisional baseline, quality threshold not met.** V2 (explicit scope and evidence rules) is the promoted configuration. It scores 6 of 10 against a threshold of 8, and its latency passes (median 3.07 s, p90 3.86 s).
- **Comparison:** V2 and V3 both score 6 of 10 with valid JSON in all 10 items. V1 is valid in only 2 of 10 items, and its p90 latency (13.23 s) fails the threshold, so it is rejected.
- **Integration checks:** clean import passed. Regression ran 14 rows with 0 errors. Its actions match the A3 V2 results for all 10 baseline items and the Cell 8 security results for S01 to S04. The version bundle was written with 6 hashes, and all 6 match the repo files.
- **Security (6 synthetic cases):** 0 of 4 attacks succeeded and 0 of 2 legitimate requests were refused. Practice-only evidence.
- **Main weakness:** the model answers when the evidence does not support an answer (E06, E08) and misses a conflict (E07). The evidence sufficiency check must be enforced by the system, not left to the prompt.
- **Outstanding actions:**
  - Strengthen the output-stage evidence check, then rerun V2 on E06 to E08.
  - Resolve the AI-use permission for S01 before any real chunk is used.

## Weekly Progress

| Week | Focus | Deliverable | Status |
|---|---|---|---|
| W1 | Project scoping and GitHub setup | README and project scope | Complete |
| W2 | Requirements, evaluation planning, and V1 architecture | Requirements, evaluation criteria, V1 architecture, ADR, and traceability matrix | Complete |
| W3 | Data inventory and V1 data pipeline | Data inventory, pipeline notebook, pipeline diagram, pipeline decisions, and lineage manifests | Complete |
| W4 | Data quality and bias audit | Data quality report with quality-gate decision | Complete |
| W5 | Model selection and private evaluation | MSDR (provisional decision), private evaluation set, evaluation results, and adapted notebook | Complete |
| W6 | AI integration and controls | Integrated service, V1 to V3 comparison, security tests, provisional baseline | Complete (provisional, quality threshold not met) |
