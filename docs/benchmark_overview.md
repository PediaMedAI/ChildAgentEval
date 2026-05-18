# Benchmark Overview

ChildAgentEval evaluates cognitive age alignment in interactive AI agents. The
central question is whether an agent can reason, remember, explain, and make
errors in ways that are appropriate for a target developmental stage.

## Public Design Summary

The platform adapts psychometric assessment principles into web-native tasks.
Agents interact with a live browser environment, complete task sequences, and
produce responses under standardized constraints.

At a high level, the benchmark examines four cognitive factors:

| Factor | What it captures |
| --- | --- |
| Gc | Verbal knowledge, abstraction, vocabulary, and comprehension |
| Gf/Gv | Fluid reasoning, visual reasoning, and spatial problem solving |
| WM | Short-term retention and manipulation of information |
| PSI | Timed visual-symbolic processing and action efficiency |

The benchmark records both final task outcomes and behavioral traces such as
action choices, timing, transitions, and intermediate interaction patterns.

## Age Bands

The paper reports experiments over four representative developmental anchors:

| Anchor age | Skill-guided age band |
| --- | --- |
| 7 | 6-8 |
| 10 | 9-11 |
| 13 | 12-14 |
| 16 | 15-17 |

## Evaluation Conditions

The paper compares two main conditions:

| Condition | Description |
| --- | --- |
| Baseline | The model receives nominal target-age information but no explicit cognitive filters. |
| Skill-Guided | The model is configured with age-specific cognitive skill constraints distilled from developmental data. |

## What Is Not Released

This public repository does not release the complete evaluation protocol,
protected item content, answer keys, clinical scoring rubrics, or proprietary
normative conversion details. See
[evaluation_access.md](evaluation_access.md) for controlled evaluation requests.
