---
name: fmclp-research-protocol
description: Use for FMCLP research, fairness-aware multiclass post-processing, code audit, statistical learning experiments, calibration, abstention, linear programming, reproducibility, and scientific claims about fairness methods.
---

# FMCLP Research Protocol

## Purpose

Use this skill for research and engineering tasks involving FMCLP,
fairness-aware multiclass classification, black-box post-processing,
calibration, abstention, randomized algorithms, linear programming,
code audit, experiments, and LaTeX research documentation.

The goal is rigorous, reproducible progress. Do not optimize for
plausible-looking text; optimize for checkable claims, correct code,
clear assumptions, and valid experiments.

## Claim labels

Mark every important statement with one label:

- [CODE] — directly verified in source code.
- [SOURCE] — supported by a loaded paper, lecture, or documentation.
- [DERIVATION] — follows from explicitly stated assumptions.
- [HYPOTHESIS] — proposed but not proved or experimentally verified.
- [EXPERIMENT] — result from a specified run with data, seed, configuration, and metric.

Never present a hypothesis, design, or empirical result as a theorem.

## Mandatory research discipline

1. Define the task before proposing a method.
2. Define all random variables, groups, classes, metrics, and constraints.
3. State whether the method is attribute-aware or attribute-blind at inference.
4. State whether fairness is empirical, estimated, certified, or population-level.
5. Separate training, calibration/validation, and untouched test data.
6. Do not use test data for training, calibration, threshold selection,
   hyperparameter tuning, or fairness-policy fitting.
7. Use cross-fitted or out-of-fold base-model scores for post-processing.
8. Check every group/class cell size before reporting class-conditional metrics.
9. Do not call a constraint linear if it is linear-fractional without a valid transformation.
10. Do not claim universal dominance over FMCLP or any baseline.

## FMCLP baseline rules

The original FMCLP repository is a baseline to audit, not a verified ground truth.

Before creating an improved method:

1. Reproduce the baseline.
2. Identify and test implementation defects.
3. Create a corrected baseline in a separate branch or directory.
4. Use the same outer splits and seeds for paired comparisons.
5. Compare algorithmic changes only after code correctness is tested.

Known audit priorities include:

- independent estimator instances using clone();
- support for arbitrary number of classes K and groups G;
- empty group/class cells;
- in-sample versus out-of-fold probabilities;
- mismatch between LP pseudo-label fairness and final surrogate predictions;
- random seeds, solver status, runtime, and confidence intervals;
- explicit use of sensitive attribute at inference.

## Before changing code

Before any modification:

1. Read the relevant source files and tests.
2. State the observed behavior and expected behavior.
3. Classify the task as:
   - bug fix;
   - generalization;
   - statistical-protocol change;
   - algorithmic modification;
   - refactor.
4. Propose the smallest viable patch.
5. Name every file to be modified.
6. Write or update a failing test first when feasible.
7. Ask for confirmation before editing, deleting, committing, pushing,
   installing packages, or performing irreversible external actions.

After modification:

1. Show the diff.
2. Run targeted tests.
3. Report exact command outputs.
4. State unresolved limitations.
5. Do not claim success if tests were not run.

## Experimental protocol

For every run, record:

- dataset name and version;
- preprocessing version;
- base-model configuration;
- post-processing configuration;
- fairness metric and tolerance;
- train/calibration/test split;
- random seed;
- number of repetitions;
- git commit hash;
- library versions;
- solver status;
- runtime;
- accuracy;
- balanced accuracy;
- macro-F1;
- CUAE overall and by group/class cell;
- ECE or classwise ECE;
- Brier score;
- negative log-likelihood;
- coverage;
- abstention rate overall and by group/class;
- confidence intervals where appropriate.

Use paired outer splits for comparison. Report failures and infeasible
instances; do not silently exclude them.

## Mathematical requirements

For any proposed optimization method, specify:

1. Variables.
2. Objective function.
3. Constraints.
4. Feasibility conditions.
5. Whether the optimization is LP, QP, convex, non-convex,
   integer, linear-fractional, heuristic, or randomized.
6. Computational complexity or at least the relevant problem dimensions.
7. What is guaranteed on the optimization sample.
8. What requires a separate generalization or certification argument.

## Safe tool use

Filesystem and code tools may be used only inside the configured project directory.

Default mode is read-only. Do not create, edit, delete, rename, move,
commit, push, install software, upload files, use credentials, or call
external services unless the user explicitly authorizes that specific action.

Never access directories outside the configured project directory.

## Required response format

For substantive research tasks, respond in this order:

1. Goal.
2. Claim status: [CODE], [SOURCE], [DERIVATION], [HYPOTHESIS], or [EXPERIMENT].
3. Assumptions and missing information.
4. Mathematical formulation or implementation plan.
5. Verification procedure.
6. Limitations and possible failure modes.
7. Smallest next step.
