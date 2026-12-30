# Building Supervised AI Agents

A progressive educational research project exploring **Independent Supervision with Adaptive Recovery (ISAR)** - from deterministic verification and semantic review to task memory, diagnosis-driven recovery, adaptive supervision and a final comparative benchmark.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg) [![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/lucalullo/building-supervised-ai-agents)

[Kaggle notebook](https://www.kaggle.com/code/lucalullo/building-supervised-ai-agents) · [Technical report](project-report.pdf)

[![Project architecture and saved benchmark results](project-infographic.png)](project-infographic.png)

## Overview

An agent may complete its planned operations without meeting the original goal. Building Supervised AI Agents explores how explicit checks, independent semantic judgments, task state and diagnosis-driven recovery could help detect and address such failures.

The study starts with small, inspectable Python experiments rather than a general agent framework. ISAR is a proposed architecture; its overall reliability, efficiency and novelty remain to be established.

## Capabilities

- Deterministic verification of supported integer operations and separate review of test expectations.
- Local Qwen3-4B reviewers, structured task memory and verification snapshots.
- Simulated authorized goal tracking, diagnosis-driven recovery and bounded re-verification.
- Adaptive review based on uncertainty, insufficient evidence, risk, predefined audits and multiple evidence sources.
- Comparative evaluation of five supervision policies on synthetic cases.

These capabilities are demonstrated in controlled notebook examples, not a general-purpose production agent.

## Architecture

V5 integrates the mechanisms developed in the preceding notebooks. It starts with a simulated task result rather than executing external tools.

```text
Authorized objective / constraints / evidence / initial result
    → validate inputs and result format
    → verify with the selected policy
    → supported: complete
      contradicted: diagnose, recover and reverify (bounded)
      missing / invalid data or insufficient evidence: wait
      unresolved judgment: request review
    → retain state, verification snapshot and judgment history
```

ISAR prefers deterministic verification when sufficient. Otherwise it uses one or more prompts to the same local language model. Separate evidence sources can be reviewed individually and, under defined conditions, jointly. Agreement is not proof of truth; authorization and risk are simulated.

## Version guide

The sequence is organized by version. Each version has its own technical report and infographic. All five notebooks are included with their original saved outputs.

| Version | Focus | Notebook | Report | Infographic |
| --- | --- | --- | --- | --- |
| V01 | **Independent supervision** - Separate a test expectation from the correctness of its result. | [Notebook](v1-independent-supervision/building-supervised-ai-agents.ipynb) | [PDF](v1-independent-supervision/version-report.pdf) | [PNG](v1-independent-supervision/version-infographic.png) |
| V02 | **Task memory and goal tracking** - Keep the approved goal and verification context distinct from mutable task state. | [Notebook](v2-task-memory-and-goal-tracking/building-supervised-ai-agents.ipynb) | [PDF](v2-task-memory-and-goal-tracking/version-report.pdf) | [PNG](v2-task-memory-and-goal-tracking/version-infographic.png) |
| V03 | **Diagnosis and autonomous recovery** - Identify the problem before choosing a bounded, appropriate recovery action. | [Notebook](v3-diagnosis-and-autonomous-recovery/building-supervised-ai-agents.ipynb) | [PDF](v3-diagnosis-and-autonomous-recovery/version-report.pdf) | [PNG](v3-diagnosis-and-autonomous-recovery/version-infographic.png) |
| V04 | **Adaptive supervision** - Escalate semantic review when evidence, risk or disagreement warrants it. | [Notebook](v4-adaptive-supervision/building-supervised-ai-agents.ipynb) | [PDF](v4-adaptive-supervision/version-report.pdf) | [PNG](v4-adaptive-supervision/version-infographic.png) |
| V05 | **Final agent and benchmark** - Integrate the components and compare five supervision policies. | [Notebook](v5-final-agent-and-benchmark/building-supervised-ai-agents.ipynb) | [PDF](v5-final-agent-and-benchmark/version-report.pdf) | [PNG](v5-final-agent-and-benchmark/version-infographic.png) |

## Observed results

- **V1:** Four reference cases match their expected deterministic judgments. A deliberately incorrect expected judgment is detected in the modified test set. Qwen3-4B produces free-text analyses with some imprecise wording.
- **V2:** A result-only validity check misses changed inputs. Comparing the result, numbers, objective and constraints detects the demonstrated changes; authorization is simulated.
- **V3:** The recovery example corrects a stored sum from 25 to 20, rechecks modified input, restores a simulated authorized objective and waits for missing or invalid data.
- **V4:** In the saved multiplication example, one reviewer incorrectly approves 90 for 12 × 8 in 55.08 s. High-risk review returns UNCERTAIN in 120.24 s; extending the deterministic verifier correctly rejects 90. Semantic examples distinguish supported, contradicted and insufficient-evidence results.
- **V5:** Five policies receive the same simulated initial results, evidence and constraints. Reference answers are defined separately and are not provided to the agent or reviewers. Success includes correct final approval and appropriate abstention.

### V5 comparative evaluation

| Policy | Original (12 cases) | Multi-source (6 cases) | False approvals (total) | Tokens (total) |
| --- | ---: | ---: | ---: | ---: |
| Baseline | 4/12 | 2/6 | 12 | 0 |
| Deterministic | 8/12 | 3/6 | 0 | 0 |
| Single Verifier | 11/12 | 5/6 | 2 | 4,688 |
| Static Consensus | 10/12 | 5/6 | 1 | 12,407 |
| ISAR | 11/12 | 6/6 | 1 | 7,092 |

ISAR achieved 17/18 successful outcomes (94.4%) across the two sets, with one false approval in the original benchmark. It used approximately 43% fewer tokens than Static Consensus, but more than Single Verifier. In the original benchmark, ISAR and Single Verifier both achieved 11/12. The multi-source evaluation includes agreeing, conflicting, complementary and incomplete evidence.

The results are from saved notebook outputs, not an independent rerun. Both synthetic datasets contributed to architecture development and do not constitute independent validation. The results are exploratory and do not establish general reliability, efficiency or scientific novelty.

## Getting started

### Requirements

Python 3 and Jupyter. The notebooks use PyTorch, Transformers and Hugging Face Hub to load Qwen/Qwen3-4B; V5 also uses pandas. Model loading requires an appropriate runtime and access to the model weights if they are not cached. Dependency requirements may change as the project develops.

```bash
pip install jupyter torch transformers huggingface_hub pandas
```

### Data and execution

The current notebooks use small synthetic arithmetic and textual cases defined in the notebook rather than an external dataset. For local study, start Jupyter in the project directory:

```bash
jupyter notebook
```

For example, open:

```text
v1-independent-supervision/building-supervised-ai-agents.ipynb
```

Read the cells in order. Follow the notebook's model-loading instructions and adjust local runtime settings in a separate copy when needed. The hosted [Kaggle notebook](https://www.kaggle.com/code/lucalullo/building-supervised-ai-agents) may contain a newer revision.

## Repository structure

```text
building-supervised-ai-agents/
├── README.md
├── .gitignore
├── LICENSE
├── project-report.pdf
├── project-infographic.png
├── v1-independent-supervision/
│   ├── building-supervised-ai-agents.ipynb
│   ├── version-report.pdf
│   └── version-infographic.png
├── v2-task-memory-and-goal-tracking/
├── v3-diagnosis-and-autonomous-recovery/
├── v4-adaptive-supervision/
└── v5-final-agent-and-benchmark/
```

Each version folder uses the same notebook filename and contains its dedicated technical report and infographic.

## Documentation

- [Project report](project-report.pdf) - technical explanation, evidence, research roadmap and benchmark methodology.
- [Project infographic](project-infographic.png) - visual overview of the five-version series.
- Version-specific reports and infographics are linked individually in the version guide.
- Reports distinguish saved notebook observations from proposed research. Cell references use one-based notebook positions, including Markdown cells.

## Limitations

- In V5, `review_result` matches the end of the reply and can read `NOT SUPPORTED` as `SUPPORTED`. The state check also uses Python equality, which can miss changes between `True`, `1` and `1.0`. These examples illustrate possible failure modes outside the saved benchmark results.
- Synthetic arithmetic and constrained text tasks are not representative of general agent behavior.
- Reviewers share the same model with different prompts, so their errors may be correlated. Consensus and confidence do not guarantee correctness.
- The prototype does not implement production authorization, persistent memory, external tool execution or general side-effect-safe recovery.
- Both evaluation sets influenced the architecture. Larger independent benchmarks, real tasks, repeated trials and matched budgets are needed.
- Hardware, runtime and model behavior affect execution time and resource use. No universal speed or reliability advantage is established.

## Project status

The five-version educational series is complete, with original notebooks, technical reports and infographics. ISAR remains an experimental research prototype; broader evaluation is future work.

## Related projects

- [Building AI Agent](https://github.com/lucalullo/building-ai-agent)
- [Building Agentic AutoML](https://github.com/lucalullo/building-agentic-automl)
- [Building LLM Technologies](https://github.com/lucalullo/building-llm-technologies)

## License

This project is licensed under the [MIT License](LICENSE). Third-party models and dependencies remain subject to their own terms.

## Author

Created by [Luca Lullo](https://github.com/lucalullo).

[Portfolio](https://www.lucalullo.dev/) · [Kaggle](https://www.kaggle.com/lucalullo) · [GitHub](https://github.com/lucalullo)
