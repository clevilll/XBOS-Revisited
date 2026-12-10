# AI Usage and Disclosure — XBOS-Revisited (m-XBOS)

## 1. Purpose and Scope

Generative AI was used as a supplementary programming and prototyping tool to support the reproducibility and computational optimization of the original Cross-Interaction-Based Outlier Score (XBOS) implementation.

The objective was to introduce minimal and targeted implementation improvements while preserving the original algorithmic principles.

## 2. AI Tool and Model Information

| Attribute | Details |
|---|---|
| Provider | OpenAI |
| Tool | ChatGPT |
| LLM version | GPT-6.2 (current documentation session) |
| Access method | ChatGPT web interface |
| Access date | 2026-12-10 (current documentation session) |
| Historical model versions | To be documented where available |
| Purpose | AI-assisted programming, debugging, optimization, testing, and documentation |

## 3. AI-Assisted Development Activities

| Activity | Purpose |
|---|---|
| Source-code analysis | Examine the original XBOS Python implementation and related implementations |
| Bug identification | Identify implementation flaws and numerical inconsistencies |
| Bottleneck identification | Investigate K-Means configuration, cluster interactions, and observation-level scoring |
| Minimal code modification | Address identified issues while preserving algorithmic principles |
| Code optimization | Investigate NumPy vectorization and efficient scoring |
| Unit testing | Propose tests for numerical consistency and edge cases |
| Experimental notebooks | Support reproducible comparative evaluation |

## 4. Representative Prompts

The following prompts are reconstructed examples illustrating the development workflow rather than verbatim historical records.

| ID | Representative prompt |
|:---:|---|
| P01 | Review the original XBOS Python implementation and identify potential implementation flaws. |
| P02 | Investigate K-Means initialization, iteration limits, convergence, and runtime bottlenecks. |
| P03 | Identify computational bottlenecks and propose minimal code modifications. |
| P04 | Optimize the implementation using NumPy while preserving the original XBOS cross-interaction scoring mechanism. |
| P05 | Propose tests for constant features, duplicate values, small clusters, and numerical stability. |
| P06 | Compare the original and optimized implementations in terms of detection performance, numerical consistency, and execution time. |

## 5. AI-Assisted Development Log

| Date | LLM version | Prompt ID | Affected file | Related commit | Validation |
|---|---|:---:|---|---|---|
| To be documented | To be confirmed | P01–P06 | m-XBOS implementation (filename to be confirmed) | Pending | Source-code review and comparative validation (status to be confirmed) |
| 2026-12-10 | GPT-6.2 | — | AI_USAGE.md | Pending | Human review of disclosure pending |

## 6. Human Oversight and Validation

The development workflow includes:

- Reviewing the original XBOS technical description and source code.
- Examining available reference implementations.
- Reviewing discussions with the original XBOS developer regarding identified issues.
- Reviewing AI-generated suggestions and code modifications.
- Performing comparative experiments and planning additional unit tests.
- Evaluating numerical consistency and computational efficiency.

## 7. Limitations

AI-generated code and recommendations may contain errors, methodological inconsistencies, or unintended algorithmic modifications.

Consequently, AI-assisted contributions require independent human review and experimental validation.

## 8. Attribution and Scientific Responsibility

Generative AI is not considered the originator of the underlying outlier detection algorithms.

Original XBOS contributions remain attributed to Kanatoko and the original developers. See the [original XBOS repository](https://github.com/Kanatoko/XBOS-anomaly-detection) and [2018 technical introduction](https://www.scutum.jp/information/waf_tech_blog/2018/03/waf-blog-054.html). The project maintainer retains responsibility for implementation correctness, methodological decisions, experimental results, and scientific claims.

## 9. Disclosure Status

This disclosure concerns implementation-level optimization of XBOS, not the separate AXBOS methodological extensions. Profiling and controlled comparisons are required to establish actual bottlenecks and verify scoring equivalence. The final m-XBOS source and commit history have not been audited for this disclosure. Historical development activities are described from the project discussion; completion of individual changes and tests must be confirmed.

This document is maintained throughout the research and development process. Historical prompts, model versions, access dates, and associated code modifications will be recorded where available.
