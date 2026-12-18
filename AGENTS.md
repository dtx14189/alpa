# Project Context

This is a university distributed systems research project
investigating the integration of Zero Bubble pipeline
scheduling into Alpa's automatic parallelization framework.

## Research Objectives

1. Extend Alpa's stage profiling information.
2. Develop a Zero Bubble-aware latency cost function.
3. Modify the inter-operator optimization algorithm.
4. Experimentally evaluate the proposed approach.

## Experimental Baselines

- Original Alpa placement + 1F1B scheduling.
- Original Alpa placement + Zero Bubble scheduling.
- Modified Alpa placement + Zero Bubble scheduling.

## Context

- research/papers/: Reference papers and proposal.
- research/notes/: Research findings and design decisions.
- TODO.md: Current tasks and project status.
- experiments/: Experimental configurations and results.

## Guidelines

- Preserve existing Alpa functionality where possible.
- Explain significant implementation decisions.
- Distinguish established results from research hypotheses.
- Test changes before considering them complete.
- Keep research notes and TODO.md updated.
- Prioritize a manageable scope for a university project.