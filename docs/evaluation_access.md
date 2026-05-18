# Evaluation Access

ChildAgentEval is designed as an evaluation infrastructure rather than a static
benchmark dataset. The platform administers controlled interactive tasks to AI
agents, logs behavior during browser-based execution, and reports developmental
alignment patterns across cognitive factors.

## Why the Full Protocol Is Restricted

The benchmark is inspired by the Wechsler Intelligence Scale for Children (WISC)
and follows psychometric administration principles. Because the Wechsler scales
contain copyrighted clinical materials, we cannot publicly release the full
evaluation protocol, protected item content, answer keys, scoring rubrics,
normative conversion details, or any materials that could enable reconstruction
of the original assessment.

This restriction protects the validity and integrity of clinical instruments
while still allowing controlled research evaluation of AI agents.

## Role of ChildAgentEval

ChildAgentEval functions as a model-agnostic evaluation layer. External
researchers can evaluate their own models by providing controlled access to the
model, while the ChildAgentEval team administers the benchmark under consistent
interaction and scoring procedures.

The goal is to measure whether an agent can align its behavior with a target
developmental stage, not merely whether it can maximize raw task accuracy.

## How to Request an Evaluation

Please email **yifan26@illinois.edu** with the subject:

```text
ChildAgentEval Evaluation Request - [Model Name]
```

Include the following information:

1. Model name, version, and organization.
2. Access method: API endpoint, hosted demo, local checkpoint, or other setup.
3. Supported modalities: text-only, vision-language, browser agent, or custom.
4. Inference constraints: temperature, decoding settings, context limits, rate limits, and tool-use restrictions.
5. Target evaluation setting: baseline, skill-guided, selected age bands, or full evaluation.
6. Any confidentiality, publication, or attribution requirements.
7. Primary contact name and email.

Do not send API keys, private credentials, or unreleased model weights through
GitHub issues. Email us first so that we can coordinate an appropriate secure
access path.

## What We Can Return

Subject to the evaluation arrangement, we can provide:

- Normalized benchmark summaries.
- Cognitive factor profiles.
- Developmental trajectory plots.
- High-level behavioral observations.
- Error-pattern summaries that do not expose protected test content.

We cannot release protected item-level clinical content, answer keys, complete
administration scripts, or restricted scoring materials.

## Research Scope

ChildAgentEval is for research use only. It should not be interpreted as a
clinical intelligence test for AI systems, a diagnostic instrument, or a measure
of human cognitive ability. Results describe agent behavior under a controlled
interactive evaluation environment.
