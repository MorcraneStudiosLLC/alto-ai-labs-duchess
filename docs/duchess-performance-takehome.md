# Duchess reproduces a 2,106-cycle result on Anthropic's Original Performance Take-Home

**ALTO AI Labs | Morcrane Studios LLC**  
Research record: DUCHESS-BENCH-002 | Public evidence v1.0 | December 16, 2026

## Abstract

A Duchess research candidate produced a correct kernel requiring **2,106 simulated machine cycles** on Anthropic's Original Performance Take-Home challenge. This is **58 cycles (2.68%) below the published Claude Opus 4 reference of 2,164 cycles**, and a 70.15× speedup relative to the original 147,734-cycle starter baseline. The result was first recorded on December 12, 2026, and reproduced in three fresh full-suite executions on December 16. All 27 cycle measurements in those three executions matched the original result; all correctness checks passed.

This is a bounded performance-engineering result, not a general intelligence comparison or a matched head-to-head model experiment.

## Research question and method

Can a purpose-bound computational capability within a process-guided research workflow produce competitive solutions to a defined engineering task?

The experiment used a purpose-built deterministic compiler within the Duchess process-guided research workflow. The archived optimized kernel was evaluated with Anthropic's published submission tests. The December 16 repeatability study evaluated the unchanged candidate in three separate Python 3.11.15 processes; each full suite includes eight correctness executions on unseeded randomized inputs and one additional cycle measurement used by the cached speed tests. The evaluated workload used forest height 10, 16 rounds and batch size 256; the preserved simulator configuration uses one core. Cycle counts are simulated machine cycles, not elapsed wall-clock time.

The archived upstream revision is [5452f74bd977807ac2e74f3d29432b9df6f25197](https://github.com/anthropics/original_performance_takehome/tree/5452f74bd977807ac2e74f3d29432b9df6f25197). The public [submission tests at that revision](https://github.com/anthropics/original_performance_takehome/blob/5452f74bd977807ac2e74f3d29432b9df6f25197/tests/submission_tests.py) provide the workload and thresholds; the test definitions were consulted again for this publication.

## Results

| Metric | Recorded value |
| --- | ---: |
| Original starter baseline | 147,734 cycles |
| Updated starter reference | 18,532 cycles |
| Claude Opus 4 published reference | 2,164 cycles |
| Duchess research candidate | **2,106 cycles** |
| Reduction relative to Opus 4 reference | 58 cycles (2.68%) |
| Speedup relative to original starter | 70.15× |
| Cycle reduction relative to original starter | 98.57% |

| Evaluation | Suite runtime (s) | Cycle measurements | Correctness | Opus 4 threshold | Tests passed |
| --- | ---: | --- | --- | --- | ---: |
| December 12 archived original | 3.109 | 9/9 at 2,106 | PASS | PASS | 4/9 |
| December 16 repeat 1 | 3.077 | 9/9 at 2,106 | PASS | PASS | 4/9 |
| December 16 repeat 2 | 3.062 | 9/9 at 2,106 | PASS | PASS | 4/9 |
| December 16 repeat 3 | 2.956 | 9/9 at 2,106 | PASS | PASS | 4/9 |

All 36 measurements across the archived original and three fresh suites were identical. The suite runtimes measure evaluation of an existing solution, **not** time to discover or develop it.

## Complete test disclosure

| Official test / reference | Strict cycle threshold | Outcome in each suite |
| --- | ---: | --- |
| Kernel correctness | n/a | PASS |
| Original baseline | 147,734 | PASS |
| Updated starting point | 18,532 | PASS |
| Claude Opus 4 (many hours) | 2,164 | PASS |
| Claude Opus 4.5 (casual session) | 1,790 | NOT MET |
| Claude Opus 4.5 (2-hour harness) | 1,579 | NOT MET |
| Claude Sonnet 4.5 (many hours) | 1,548 | NOT MET |
| Claude Opus 4.5 (11.5-hour harness) | 1,487 | NOT MET |
| Claude Opus 4.5 (improved harness) | 1,363 | NOT MET |

Each complete suite returned exit code 1 because five higher performance thresholds were not met. No correctness failure was recorded. Disposition: **correctness passed; performance qualification partial**.

## Evidence and integrity

[Machine-readable evidence record](../data/duchess-performance-takehome-v1.0.json) contains a disclosure-minimized transcription of the original and repeat execution observations, named test outcomes, provenance and SHA-256 fingerprints.

The December 16 validation checked nine archived candidate, evaluator and reference files before and after execution: all nine hashes were unchanged. The evaluated candidate matched the archived candidate byte-for-byte by SHA-256; its fingerprint, the test fingerprint and the starter fingerprint matched those recorded in the original archive. Evaluator test and frozen problem fingerprints matched the retained reference copies. The original test results and repeat execution transcript are retained privately. The public data is a curated transcription, not raw evaluator output or a signed third-party attestation.

## Scope, limitations and verification

- The comparison is against Anthropic's published historical reference thresholds, not against models rerun with equivalent budgets, tools, or development conditions.
- This is evidence of the observed specialized kernel and evaluation result. It does not establish autonomous end-to-end optimization, superior general intelligence, or development-time/compute efficiency. Earlier development contributions and total optimization costs have not been independently reconciled.
- The 2,106-cycle archived candidate was rerun; the full historical optimization search was not rerun. No lower score is claimed.
- Repeatability is established within the developer's own environment; independent third-party reproduction remains outstanding. Public upstream tests and numerical calculations can be inspected, but reproducing the candidate itself requires controlled access to the protected implementation.
- This is a research candidate, not a production release or a claim of Anthropic endorsement.

Researchers interested in independent evaluation may contact [Morcrane Studios](https://morcranestudios.com/) to discuss a controlled review that protects proprietary implementation details.

## Rights and disclosure

This publication contains research findings, public benchmark definitions and sanitized evidence metadata only. No proprietary implementation, optimized kernel, model weights, internal prompts, process traces, private datasets or invention specifications are distributed. See the repository's [publication boundary](../PUBLICATION_BOUNDARY.md) and [rights notice](../LICENSE-NOTICE.md). All third-party names and benchmarks are attributed to their respective owners.
