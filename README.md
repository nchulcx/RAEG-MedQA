# RAEG-MedQA

**[Download the code and evaluation records](./RAEG-MedQA.zip?raw=true)** · Python 3.10+ · Offline replay · 30 tests

This repository accompanies *Separating cloud demand from egress permission: A privacy-constrained, local-first framework for small-language-model medical question answering* by Chunxin Liu, Zheng Hu, Ying Zhang, Jing Shi and Xiaobao Zhu.

## What does RAEG do?

A local model answers each question using retrieved evidence and stores its answer. A router identifies questions that could benefit from cloud assistance. The role-aware egress gate (RAEG) then decides whether the question may leave the device. It uses context to distinguish identifying details from medical clues, such as a clinician’s surname and a name embedded in a disease term.

The replay analysis asks how accuracy changes when a policy sends fewer questions, selects different questions or edits their text. It uses stored decisions and outcomes, so readers can examine these comparisons without sending any questions to a cloud service.

## Quick start

Download **RAEG-MedQA.zip** using the link above. Open a terminal in the folder containing that file and run the following commands.

```sh
python -m zipfile -e RAEG-MedQA.zip .
cd local-first-medical-qa
python -B src/reproduce.py
python -B -m unittest discover -s tests
```

The replay and tests use the Python standard library. They require no GPU, model weights, API keys or network connection. The first line of the replay output should read

```text
24 replays, 1382 distinct permitted questions, 7 edited.
```

## Results to check

The script regenerates three files in `results/`. The archive includes reference copies of all three.

| File | What to look for |
| --- | --- |
| `replay.csv` | Across four models and two cohorts, confidence-based gated consultation improved accuracy by 5.10–12.99 percentage points over local retrieval-augmented answering. The gate permitted 36.6–44.5% of questions. |
| `ungated_curves.csv` | Compare three routers with ten random rankings across eleven planned request budgets. |
| `identity.csv` | On the separate 288-input challenge, 173 inputs met all three criteria for transmission permission, identifier coverage and task preservation. |

**A worked example.** For Qwen3-4B on the 1,000 same-source questions, the first 500 requests in the router ranking yielded 717 correct answers across the cohort. Reducing the count to 377 yielded 707. Selecting the 377 requests permitted by RAEG yielded 692. Processing those requests left the count at 692. The successive differences separate the contributions of request volume, question selection and text editing.

Task preservation and identifier removal are scored separately. RAEG preserved predefined task information in 179 of 181 permitted challenge requests. Among the 51 permitted requests with injected identifiers, six retained a complete identifier.

## Package contents and scope

- `src/raeg/` contains the gate implementation. The inner `README.md` describes the optional neural detectors and terminology resources.
- `data/` contains derived evaluation records. `DATA.md` defines each field and denominator.
- `tests/` checks the replay, challenge scoring and gate logic using test detectors.
- `metadata/` records model revisions and source provenance.

The offline scripts reproduce selected analyses from cached outcomes. Training, live cloud inference, confidence intervals and timing experiments are outside their scope. The archive excludes original question text, clinical notes, textbook passages, answer keys and model weights. This research implementation has not been validated for clinical deployment.

## Archive integrity

SHA-256 for `RAEG-MedQA.zip`

```text
758b841d4de2952c0c4efe9cf4371717ea9b8d6428ddb5db6501c03c232c014d
```
