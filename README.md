# Building Supervised AI Agents

A progressive educational research project exploring **Independent Supervision with Adaptive Recovery (ISAR)** - from deterministic verification and semantic review to task memory, diagnosis-driven recovery, adaptive supervision and a final comparative benchmark.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg) [![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/lucalullo/building-supervised-ai-agents)

[Kaggle notebook](https://www.kaggle.com/code/lucalullo/building-supervised-ai-agents) · [Technical report](project-report.pdf)

[![Project roadmap and proposed architecture](project-infographic.png)](project-infographic.png)

## Overview

An agent may complete its planned operations without meeting the original goal. Building Supervised AI Agents explores how explicit checks, independent semantic judgments, task state and diagnosis-driven recovery could help detect and address such failures.

The study starts with small, inspectable Python experiments rather than a general agent framework. ISAR is a proposed architecture; its overall reliability, efficiency and novelty remain to be established.

## Current capabilities

- Deterministic verification of two-integer addition and comparison with test expectations.
- Local Qwen3-4B review of results and expected judgments.
- Structured task memory, verification invalidation and simulated authorized goal tracking.
- Rule-based diagnosis, targeted arithmetic recovery, bounded attempts and safe waiting for missing or invalid data.

These capabilities are demonstrated in V1-V3 through controlled examples, not a general-purpose agent.

## Architecture

The following diagram summarizes the five-version design. The evidence reported below is limited to the controlled notebook examples.

```text
Approved objective / constraints / task memory
    → worker proposes an action
    → mandatory permission, contract and precondition checks
    → authorized execution / observed result
    → direct checks and semantic review when needed
    → supported: continue or verify final goal
      contradicted: diagnose, recover and reverify
      uncertain: seek evidence, escalate, defer or stop
    → update state while preserving prior evidence and decisions
```

Agreement is not proof of truth. Formal permissions and mandatory checks remain independent of adaptive review.

## Version guide

The sequence is organized by version. Each version has its own technical report and infographic. The documentation of V4 and V5 focuses on the architecture and evaluation methodology, without reporting measured results.

| Version | Focus | Notebook | Report | Infographic |
| --- | --- | --- | --- | --- |
| V01 | **Independent supervision** - Separate a test expectation from the correctness of its result. | [Notebook](v1-independent-supervision/building-supervised-ai-agents.ipynb) | [PDF](v1-independent-supervision/version-report.pdf) | [PNG](v1-independent-supervision/version-infographic.png) |
| V02 | **Task memory and goal tracking** - Keep the approved goal and verification context distinct from mutable task state. | [Notebook](v2-task-memory-and-goal-tracking/building-supervised-ai-agents.ipynb) | [PDF](v2-task-memory-and-goal-tracking/version-report.pdf) | [PNG](v2-task-memory-and-goal-tracking/version-infographic.png) |
| V03 | **Diagnosis and autonomous recovery** - Identify the problem before choosing a bounded, appropriate recovery action. | [Notebook](v3-diagnosis-and-autonomous-recovery/building-supervised-ai-agents.ipynb) | [PDF](v3-diagnosis-and-autonomous-recovery/version-report.pdf) | [PNG](v3-diagnosis-and-autonomous-recovery/version-infographic.png) |
| V04 | **Adaptive supervision** - Escalate semantic review when evidence, risk or disagreement warrants it. | [Notebook](v4-adaptive-supervision/building-supervised-ai-agents.ipynb) | [PDF](v4-adaptive-supervision/version-report.pdf) | [PNG](v4-adaptive-supervision/version-infographic.png) |
| V05 | **Final agent and benchmark** - Integrate the components and measure the incremental value of supervised recovery. | [Notebook](v5-final-agent-and-benchmark/building-supervised-ai-agents.ipynb) | [PDF](v5-final-agent-and-benchmark/version-report.pdf) | [PNG](v5-final-agent-and-benchmark/version-infographic.png) |

## Observed results

- **V1:** The four reference cases match their expected deterministic judgments. A deliberately incorrect expected judgment is detected in the modified test set. Qwen3-4B produces brief free-text analyses with some imprecise wording.
- **V2:** A result-only validity check misses a change of inputs. Comparing the result, numbers, objective and constraints detects the demonstrated changes; authorization is simulated.
- **V3:** The recovery example corrects a stored sum from 25 to 20, rechecks modified input, restores a simulated authorized objective and waits for missing or invalid data.

The deterministic cells reproduced their saved outputs during a review; the LLM was not rerun. The examples do not establish reliability on unfamiliar tasks or a general advantage over other supervision methods.

## Getting started

### Requirements

Python 3 and Jupyter. V1-V3 use PyTorch, Transformers and Hugging Face Hub to load Qwen/Qwen3-4B. Model loading requires an appropriate runtime and access to the model weights if they are not cached. Dependency requirements may change as the project develops.

```bash
pip install jupyter torch transformers huggingface_hub
```

### Data and execution

The current notebooks use small synthetic arithmetic cases defined in the notebook rather than an external dataset. For local study, start Jupyter in the project directory:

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

- Arithmetic examples are small and deterministic; their results do not establish reliability on unfamiliar or adversarial tasks.
- Reviewer contexts may be isolated while errors remain correlated. Consensus and confidence do not guarantee correctness.
- The prototype does not implement full semantic constraint enforcement, production authorization, persistent memory or general tool recovery.
- General multi-reviewer reliability, adaptive supervision effectiveness and comparative benchmark performance require experimental validation.

## Project status

The five-version roadmap moves from verification and task-state integrity to targeted recovery, adaptive review and comparative benchmarking. Evidence reported here is limited to the controlled V1-V3 examples. The V4-V5 reports document the architecture and evaluation methodology; they do not report measured outcomes. The benchmark protocol compares initial and final correctness, errors corrected, regressions, abstention, resource use and cost against appropriate baselines.

## Related projects

- [Building AI Agent](https://github.com/lucalullo/building-ai-agent)
- [Building Agentic AutoML](https://github.com/lucalullo/building-agentic-automl)
- [Building LLM Technologies](https://github.com/lucalullo/building-llm-technologies)

## License

This project is licensed under the [MIT License](LICENSE). Third-party models and dependencies remain subject to their own terms.

## Author

Created by [Luca Lullo](https://github.com/lucalullo).

[Portfolio](https://www.lucalullo.dev/) · [Kaggle](https://www.kaggle.com/lucalullo) · [GitHub](https://github.com/lucalullo)
