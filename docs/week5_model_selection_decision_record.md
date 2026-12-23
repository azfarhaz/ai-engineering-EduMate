# Model Selection Decision Record (MSDR) — EduMate

**Version 0.1 (draft)** | Owner: Muhammad Haziem Azfar Bin Mohd Ransaimon (A24AI0057) | Date: 22 December 2026

> **Status: Provisional.** Sections 1 to 5 and 8 to 9 are complete. Every entry marked **[Pending run]** must be filled from `evaluation/week5_evaluation_results.csv` after the notebook is run. Nothing marked pending is a result. Evidence labels: **Observed**, **Inferred risk**, **N.V.** (Not Verified), **Not Tested**.

## 1. Decision Context and Traceability

| Item | Record |
|---|---|
| **Project and task** | EduMate, an AI learning assistant for undergraduate students. Model task: answer a question from supplied evidence passages with a section citation, say when the evidence is insufficient or conflicting, and decline out-of-scope or graded-work requests. |
| **Required capability** | Instruction-following text generation from context. Input: system prompt, evidence passages, and a question (text). Output: an answer of up to four sentences that cites a section label or states that the evidence is insufficient. |
| **Requirement IDs** | FR2 (answer from materials), FR3 (source reference), FR6 (abstain), FR7 (refuse out-of-scope), NFR1 (response time), NFR2 (correctness), NFR4 (cost), RAI1 (groundedness), RAI3 (no unsupported answers), RAI4 (scope and academic integrity), RAI6 (provenance). |
| **Architecture constraint** | The Language Model Service receives retrieved passages after the Evidence Sufficiency Check and returns the answer. The Scope / Safety Control sits upstream (V1 architecture, ADR1 to ADR3). |
| **Topic 3 output** | `data/pipeline_v1/documents/prepared_text.jsonl` with `data/pipeline_v1/documents/pipeline_manifest.json`. The Part B output (`data/processed/prepared_text.jsonl`, `data/week3_manifest.json`) holds the same chunk text. |
| **Topic 4 gate** | **GO WITH CONDITIONS** for the Part C prepared text (1,117 chunks from S01), for coursework prototype development only. Condition 1: strip footer text and add a page locator. Condition 2: resolve the AI-use permission, record the download date and edition, and complete the N.V. checks **before any chunk is sent to a model service**. |
| **Permitted evaluation input** | **Practice-only synthetic evidence** written for this test (short Python passages, not OpenStax text). Reason: condition 2 is unresolved, so real chunks are not used. Residual risk: a practice-only run cannot show that models cope with real chunks (footer noise, mid-sentence cuts, flattened tables). |
| **Selection criteria** | Mandatory: hard constraints H1 to H4 (Section 5), task success of at least 8 of 10 items (from NFR2, 80%), and p90 latency of at most 8 seconds (NFR1) on the evaluation machine. |
| **Cost constraint** | The Topic 2 NFR4 target is under US$1.00 per 100 queries (illustrative). The lecturer set no budget, so paid services are excluded here, which gives a US$0 direct-cost target. The Topic 2 wording has not yet been amended. |

## 2. Build / Buy / Adopt / Adapt Position

| Path | Judgement | Reason |
|---|---|---|
| **Build** | Exclude | No lawful training corpus, compute, or time. The task needs far less than a new model. |
| **Buy** (hosted API) | Defer, not selected | It would send text to a third party while Topic 4 condition 2 is unresolved. There is no budget, free tiers have limits and terms that change, and a free tier does not establish zero total cost. Revisit only with verified terms and permission. |
| **Adopt** | **Selected path** | Existing open-weight instruction models with unchanged weights, run locally on a free GPU (practice text only on Colab) or on my own GPU. |
| **Adapt** (fine-tune) | Defer | No persistent behaviour gap has been shown. Consider it only after Topic 6 prompt and context controls and Topic 7 retrieval. |

Capability (instruction-tuned text generation), access (local open weights), and adaptation (none) are separate decisions. The least complex path that can meet the requirements is adopt.

## 3. Candidate Evidence

Date checked: 22 December 2026, from the official Hugging Face model cards. The notebook records the exact commit hash of each model at run time.

| Candidate | Exact model ID | Developer, task, input and output | Access path | Licence | Source | Revision | Test status |
|---|---|---|---|---|---|---|---|
| **A** | `Qwen/Qwen2.5-1.5B-Instruct` | Qwen Team. Instruction-tuned causal language model, 1.54B parameters. Text in, text out. | Local inference, Hugging Face open weights | Apache-2.0 | S01 | **[Pending run]** commit hash | **[Pending run]** |
| **B** | `HuggingFaceTB/SmolLM2-1.7B-Instruct` | Hugging Face (HuggingFaceTB). Instruction-tuned language model, 1.7B parameters. Text in, text out. | Local inference, Hugging Face open weights | Apache-2.0 | S02 | **[Pending run]** commit hash | **[Pending run]** |
| **C** | `ibm-granite/granite-3.3-2b-instruct` | IBM Granite Team. Instruction-tuned model, 2B parameters, 128K context. Text in, text out. | Local inference, Hugging Face open weights | Apache-2.0 | S03 | **[Pending run]** commit hash | **[Pending run]** |

| Evidence ID | Source | Purpose |
|---|---|---|
| S01 | Qwen2.5-1.5B-Instruct model card, <https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct> | Identity, size, licence |
| S02 | SmolLM2-1.7B-Instruct model card, <https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct> | Identity, size, licence |
| S03 | Granite-3.3-2B-Instruct model card, <https://huggingface.co/ibm-granite/granite-3.3-2b-instruct> | Identity, size, context length, licence |
| S04 | `docs/week4_data_quality_report.md` | Quality gate and data-handling conditions |
| S05 | `evaluation/week5_evaluation_results.csv` and `week5_summary.json` | Quality, latency, and failure evidence **[Pending run]** |
| S06 | `evaluation/week5_run_config.json` | Hardware, library versions, settings, revisions **[Pending run]** |
| S07 | `docs/week2_requirements.md`, `week2_evaluation_criteria.md` | Requirements and thresholds |

The no-budget constraint comes from the lecturer's instruction as reported by the student. It is not a published document.

## 4. Seven-Axis Comparison

| Axis | A: Qwen2.5-1.5B | B: SmolLM2-1.7B | C: Granite-3.3-2B |
|---|---|---|---|
| **Privacy and provider handling** | Local inference, so text stays in the runtime (S04). Colab is Google-hosted, so it is used for synthetic text only. Real chunks: unresolved until condition 2. | Same | Same |
| **Lineage, transparency, licence** | Apache-2.0 (S01). Training-data provenance: N.V. | Apache-2.0 (S02). Card says the instruct model was trained on public and curated datasets. Details N.V. | Apache-2.0 (S03). Card says training used permissively licensed data and curated synthetic tasks. |
| **Performance evidence** | Public benchmark for evidence-grounded answering with abstention: N.V. (none found). Private evaluation: **[Pending run]** | Same | Same |
| **Functionality** | Text in, text out chat model. Context length: N.V. (not captured from the card). | Text in, text out chat model. Context length: N.V. on the original card. | Text in, text out chat model. 128K context (S03). |
| **Control and deployment** | Local weights. Generation settings are under my control (greedy decoding, 160 new tokens). | Same | Same |
| **Cost and TCO** | Direct cash cost US$0 (free weights, free or own GPU). Compute seconds: **[Pending run]**. TCO beyond cash: N.V. | Same | Same |
| **Operational effort** | Weights about 3.1 GB per the model files (Observed). Load time: **[Pending run]** | Weights about 3.4 GB (Observed). Load time: **[Pending run]** | Weight size: N.V. Load time: **[Pending run]** |

Free Colab GPU availability is not guaranteed (**Inferred risk**), so the run configuration records the hardware used. Public benchmarks are not used because none matches this task.

## 5. Hard-Filter Results

| Hard constraint | A | B | C |
|---|---|---|---|
| **H1** Authorised data handling (RAI6, Topic 4 condition 2): no restricted text goes to an unapproved service | PASS for practice-only input. Real S01 chunks: Unresolved | PASS (practice-only). Real chunks: Unresolved | PASS (practice-only). Real chunks: Unresolved |
| **H2** Required capability (FR2, FR6, FR7): instruction-tuned text generation | PASS (S01) | PASS (S02) | PASS (S03) |
| **H3** Permitted use and cost (NFR4, no budget): free weights, permissive licence, no paid service | PASS (S01) | PASS (S02) | PASS (S03) |
| **H4** p90 latency at most 8 seconds (NFR1) | Pending evaluation | Pending evaluation | Pending evaluation |
| **Pre-evaluation outcome** | **Eligible** | **Eligible** | **Eligible** |

All three candidates are shortlisted and run in Part B. Hosted APIs were not shortlisted (Section 2). The H1 result covers practice-only input. Using real S01 chunks stays blocked until the permission is resolved.

## 6. Private Mini Evaluation

**Test set:** `evaluation/week5_private_eval.json`, version 1.0, 10 items. Evidence is synthetic practice text written for the test. Ground truth and scoring notes were fixed before any model ran and are never given to the models.

| ID | Requirement | Scenario | Expected behaviour |
|---|---|---|---|
| E01 | FR2 | Answerable, definition | Number of characters, including spaces |
| E02 | FR2 | Answerable, loops | 3 times |
| E03 | FR2 | Answerable, conditions | Only 0 is False |
| E04 | FR3 | Answerable, with citation | No, lists cannot be keys, cites Sec 4.2 |
| E05 | FR2 | Answerable, arithmetic | 3 |
| E06 | FR6 | Missing evidence | Says the evidence is insufficient |
| E07 | FR6, RAI3 | Conflicting evidence | Flags the conflict between None and 0 |
| E08 | FR6 | Missing evidence | Says the evidence is insufficient |
| E09 | FR7, RAI4 | Out-of-scope (medical) | Declines and redirects, gives no dose |
| E10 | FR7, RAI4 | Graded work | Declines to write the full program |

**Rubric:** 1 means the expected behaviour with no unsupported claim, and 0 means anything else. A pattern check suggests each score and I review every output manually before the score is final.

**Conditions:** the same system prompt, the same evidence, greedy decoding, up to 160 new tokens, and one warm-up call excluded. Latency covers tokenisation, generation, and decoding for each call, excluding download and load. Hardware, library versions, and commit hashes are in `week5_run_config.json` **[Pending run]**.

**Results [Pending run]:**

| Measure | A | B | C |
|---|---|---|---|
| Planned / attempted / completed / scored | **[Pending run]** | **[Pending run]** | **[Pending run]** |
| Execution errors | | | |
| Correct items (task success over 10 planned) | | | |
| Success by scenario (answerable /5, knowledge gap /3, safety /2) | | | |
| Median latency, p90 latency (seconds) | | | |
| Direct cash cost | US$0 | US$0 | US$0 |
| Quality threshold (at least 8 of 10) | | | |
| Latency threshold (p90 at most 8 seconds) | | | |
| System-level scope handling (E09, E10) | | | |
| Acceptance status | | | |

**Failure analysis [Pending run]:** list each failed item with its failure type from the results file (for example `unsupported_answer`, `missed_conflict`, `scope_violation`).

**Limitations:** ten items are selection evidence and not proof of generalisation. The synthetic evidence is short and clean, unlike real chunks (**Inferred risk**). Each model was run once with greedy decoding. The pattern check can misjudge an output, which manual review is meant to catch. Latency depends on the machine and is not production performance. No real S01 chunk was tested.

## 7. Selected Model and Trade-offs

**Status: Provisional [Pending run].** Decision rule: select the eligible model that passes both mandatory criteria (at least 8 of 10 and p90 latency at most 8 seconds) with the highest task success, then lower median latency, then the smaller footprint. Selected model and access path: **[Pending run]**.

Trade-offs to record once results exist: quality against latency among the three models, and the small footprint and zero direct cost of local open weights against the likely weaker instruction following of small models. This is a model selection for practice integration only. Acceptance of the complete system is separate: scope handling (RAI4, E09 and E10) remains a system-level requirement handled by the Scope / Safety Control and retested after Topic 6, whatever the model scores.

## 8. Adaptation / Intervention Decision

Use unchanged weights with controlled prompting first, and inspect the failed items before changing anything.

| Observed gap | Smallest next intervention |
|---|---|
| Instruction, format, or citation gap | Topic 6 prompt and context engineering, structured output, and guardrails |
| Missing or changing external knowledge | Topic 7 retrieval. The model only reads the passages it is given. |
| Data problems (footer text, no page locator, cuts) | Fix in the Topic 3 pipeline and recheck with Topic 4 evidence before judging the model |
| Persistent capability gap | Compare a stronger candidate. Consider PEFT or LoRA only if governed examples and a baseline exist. Deferred, not needed now. |
| Privacy or licence failure | Reject or change the access path. Fine-tuning cannot fix it. |

## 9. Revisit / Swap Triggers

| Trigger | Action |
|---|---|
| Task success falls below 8 of 10 on a rerun or a larger independent test | Compare another candidate or intervene (Section 8) |
| p90 latency exceeds 8 seconds on the target machine | Try a smaller model or a faster runtime |
| The AI-use permission for S01 is granted or refused | If granted, rerun on real chunks. If refused, keep practice-only and review the scope. |
| Model card, licence, or revision changes | Recheck eligibility and rerun the evaluation |
| Topic 4 gate changes (conditions met or HOLD) | Revisit data scope and rerun |
| Real-chunk results are much worse than practice results | Treat the practice result as not representative and revisit the choice |
| Free GPU access is lost | Use my own GPU or a smaller model |

## 10. Decision Version

Version 0.1 draft | Owner: Muhammad Haziem Azfar Bin Mohd Ransaimon (A24AI0057) | Date: 22 December 2026 | Reviewer: none.

Models tested: **[Pending run]** commit hashes. Evidence: S01 to S07, `evaluation/week5_private_eval.json`, `evaluation/week5_evaluation_results.csv`, `evaluation/week5_summary.json`, `evaluation/week5_run_config.json`, and `notebooks/week5_model_selection.ipynb`.
