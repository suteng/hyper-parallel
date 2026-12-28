# HyperInfraRSI improvement design

Status: proposed follow-up design. This document adds no runtime behavior or
configuration keys. The current executable contract remains
[contracts.md](contracts.md), and the implemented optional policy remains
[evolution.md](evolution.md). Examples of future records below are design
requirements, not accepted CLI or JSON fields.

## Purpose and scope

Make a research method a versioned asset that an Agent can propose, compare,
revise and retire. Keep the experiment contract and independent acceptance
requirements fixed during each comparison. An expert workflow earns its
place by improving outcomes or reducing comparable cost relative to a
freely planned Agent baseline.

Free planning and expert guidance are experimental arms, not claims that one
architecture is universally superior. A Skill may itself contain a mandatory
workflow. Audit those instructions when defining the control arm, rather
than classifying a system only by whether it has a workflow engine.

The current controller executes host-Agent proposals. It does not contain a
second LLM, train model weights, generate proposals or automatically deploy a
new planner. This design extends that division of responsibilities.

| Layer | Current foundation | Proposed extension |
| --- | --- | --- |
| L1: task improvement | MFU Riser and AutoResearch execute and evaluate trials | Portable adapters, broader objectives and cheaper screening |
| L2: Skill improvement | Reviewed `.agent/` updates, regressions and lesson revisions | Applicability metadata, retrieval evaluation and controlled reuse studies |
| L3: workflow improvement | The Agent can propose reviewed changes to guidance and tools | Explicit policy identities, optional workflows, ablations and retirement |
| L4: improvement-method improvement | Matched run comparison and holdout-review recommendations | Repeated independent policy evaluation, scoped promotion and rollback |

These are different levels of evidence. A completed retrospective, a new Skill
or one cheaper rejected trial does not establish recursive improvement.

## Fixed contract and replaceable methods

Separate three responsibilities:

1. **Experiment contract:** user objective, model and data semantics,
   initialization, numerical tolerances, measurement boundary, budget,
   source identities and required acceptance evidence.
2. **Research policy:** hypothesis generation, optional expert guidance,
   proposal ordering, branch selection, profiling requests and exploration
   allocation within the fixed contract.
3. **Method evaluation:** matched tasks, seeds and budgets; comparison of
   complete outcomes; independent holdout review; scoped registration or
   retirement of a policy version.

The first responsibility remains fixed for a comparison series. A policy can
choose how to gather evidence, but cannot weaken the evidence required to
accept a result. Changing the objective or evaluator starts a separately
versioned campaign with its own baseline.

```mermaid
flowchart TB
    C["Fixed objective, acceptance and budget"] --> R["Experiment runner"]
    P["Versioned research policy"] --> R
    R --> E["Measured evidence and complete cost"]
    E --> B["Best result and validated alternatives"]
    B --> P
    E --> M["Matched method comparison"]
    A["Free planning, expert guidance, Agent revision"] --> M
    M --> H["Independent holdout review"]
    H --> V["Scoped policy registration or retirement"]
    V --> P
```

Start by representing a policy as a versioned Skill, configuration or script
that uses the existing controller. Introduce additional orchestration only
when a measured limitation justifies it.

## P0: recovery, accounting and observation

### Recoverable learning lock

The current repository-learning lock uses exclusive file creation and removes
the file in `finally`. If the process exits before `finally`, the residual
file prevents the next consolidation attempt. An isolated process-exit probe
reproduces this behavior.

Use a process-released advisory lock on filesystems with the required POSIX
semantics. Retain owner metadata for diagnostics. A lease-based deployment
must verify termination of the old owner before reuse; elapsed time alone
must not authorize concurrent writers.

Acceptance criteria:

- Abrupt owner termination allows the next writer to proceed safely.
- Concurrent live writers cannot both apply changes.
- Recovery preserves review evidence and does not repeat an applied patch.
- Multi-host deployments document filesystem locking guarantees.

### Distinguish charged cost from verified allocation

The ledger records `charged_device_seconds` on each result. The current report
table reads optional `metrics.allocated_device_seconds`. A billed `defer` or
`crash` with no measurement can consequently display no per-trial cost.

Report charged, verified allocated and pending reserved device time separately.
Do not replace a missing verified allocation with a measurement claim. Label
shared-campaign totals so linked series do not double-count the same ledger.

Acceptance criteria:

- A billed negative screen displays its charge even without `measurement.json`.
- Failed cleanup, recovery, overshoot and settled trials remain distinguishable.
- Result rows reconcile with the campaign ledger after recovery.

### Read-only report rendering

The current `report()` path can invoke learning reconciliation. With a valid
review and an applying consolidation mode, reporting can therefore cause
repository updates.

Make rendering read-only. Keep evidence reconciliation and patch application
in explicit `learn` and `finalize` transitions. Preserve a clear distinction
between performance acceptance and completed experience review.

Acceptance criteria:

- Repeated rendering leaves source, registry and experiment state unchanged.
- Rendering a pending or failed run still produces an honest partial report.
- Explicit consolidation retains existing integrity and regression checks.

## P1: portable and economical experiments

### Standard adapter capabilities

Provide a reusable adapter layer around the existing argv stages:

- Device and environment preflight, including supported Python, framework,
  runtime, operator-package and device identities.
- Independent worker source hashes and complete rank coverage.
- Reproducible initialization, inputs, optimizer state and numerical probes.
- Synchronized complete-update timing with declared all-rank aggregation.
- Separate profiling, trace binding and positive path-engagement evidence.
- Trial-owned worker cleanup, terminal receipts and failure classification.

Decompose cost into import, context initialization, compilation, worker startup,
measured execution, profiling, validation and cleanup before selecting an
optimization. Small workloads may spend far more time preparing a trial than
executing the steady-state measurement window; quantify this per workload.

Evaluate warm workers and compatible compilation-cache reuse for screening.
Reset weights, optimizer, RNG and mutable state, and independently verify the
loaded candidate. Account for the full device reservation, including warm-pool
idle time. Acceptance and confirmation retain independent fresh-process checks.

Run cheap availability, numerical and engagement checks before expensive
profiling where possible. The final positive gate still requires all frozen
evidence. Negative-only early exit must never become positive acceptance or
archive evidence. Preserve low-memory stepping stones when the planner has
not authorized an upper-bound early stop.

Acceptance criteria:

- Cold and warm screens use equivalent logical inputs and initialization.
- Incompatible source or runtime changes invalidate cached execution.
- Startup savings are separated from steady-state training gains.
- A false engagement or numerical check cannot be promoted through reuse.

### Objectives with explicit units

The current schema and ranking use MFU. Design a backward-compatible objective
specification with kind, unit, direction, target and useful-work definition.
Candidate kinds include step latency, useful throughput and physical MFU.
Keep rows/s, non-padding tokens/s and utilization as distinct quantities.

Only physical MFU requires a supported device-peak reference and a frozen
architecture-aware FLOPs convention. A latency test should not need an
arbitrary peak denominator to satisfy the schema. Preserve existing v1 MFU
runs and require a new series when changing objective semantics.

Acceptance criteria:

- Each objective's direction and target are checked in its native units.
- MFU rejects missing peak provenance or incomplete work accounting.
- Work, inputs and numerical gates remain invariant within a series.
- Reports distinguish measured values, estimates and unavailable metrics.

### Measurement duration and repeatability

Freeze both a minimum sample count and a minimum accumulated measurement
duration. Calibrate noise using matched A/A runs on the actual allocation.
Define repetitions, seed handling and decision thresholds before candidate
selection. A fixed count of very short updates does not ensure stable timing.

Use interleaved paired measurements and conservative uncertainty estimates.
Retain independent confirmations and quarantine failed repeats. Screening and
acceptance remain separate; a change to their measurement contract requires
a linked or independent series under the existing transition rules.

Acceptance criteria:

- A short noisy window cannot qualify solely by meeting the step count.
- All-rank timing and the inclusive measurement window are auditable.
- A/A calibration does not claim improvement.
- Numerical tolerances are not relaxed after observing a failed candidate.

## P1: search and resource allocation

### Balanced bounded archive

The current frontier is ordered by increasing memory and then truncated to
capacity. In an illustrative synthetic sequence with `(MFU, peak)` points
`(10, 1)`, `(20, 2)`, `(29, 3)` and best `(30, 4)`, capacity two retains the
first two alternatives and drops the near-best third point. These are test
values, not hardware measurements. This is a retention bias to evaluate,
not a numerical-correctness failure.

Evaluate explicit retention of the minimum-memory and highest-performance
alternative endpoints. Fill remaining capacity using frontier coverage or an
epsilon grid and optimization-scope diversity. Define deterministic behavior
when capacity cannot hold both endpoints. Treat noise-equivalent points
conservatively and preserve useful dependencies for later combinations.

Acceptance criteria:

- Synthetic frontiers cover endpoint retention, missing memory, equal points,
  tiny capacities and rejected sources.
- Restore still verifies provenance and compares against the current best.
- A measured multi-step memory-enabling case evaluates the policy's utility.

### Calibrated proposal ranking

Retain critical-path replay as advisory. Record predicted savings, estimated
cost, feasibility and uncertainty, then compare them with measured outcomes.
Calibrate estimates by workload and optimization scope before introducing
more elaborate selection algorithms.

Evaluate expected valid gain per experiment cost, retaining exploration
capacity and memory-enabling proposals. Reserve enough remaining trial slots
and device time for the planned acceptance and confirmation sequence.
Calibration must not turn an optimistic estimate into a positive gate.

Acceptance criteria:

- Hidden work remains correctly separated from exposed critical-path work.
- Stale or invalid replay inputs remain rejected.
- Prediction errors and failed attempts remain in the calibration dataset.
- Insufficient confirmation capacity is reported before spending the entire
  remaining budget on an unconfirmable candidate.

### Physical leases and failure semantics

A shared device-time ledger is not physical device placement. Integrate a
scheduler or reliable per-device leases before parallel writers can select
the same allocation. Record device identities, trial owner, job identity,
heartbeat and verified termination. Cleanup must affect only owned workers.

Preserve existing decisions while adding structured failure kind, phase and
retryability. Distinguish numerical mismatch, inactive path, OOM, environment
failure, timeout and cleanup failure. Keep negative research outcomes separate
from infrastructure incidents when estimating policy quality.

Acceptance criteria:

- Conflicting independent roots cannot simultaneously acquire one device.
- A stale owner is terminated or verified absent before reassignment.
- Recovery is idempotent and does not stop unrelated jobs.
- Multi-agent experiments use isolated candidate workspaces and the same
  comparison contract as serial experiments.

## P2: reusable knowledge with applicability

Extend lesson records with operation and shape, dtype, topology, framework
and runtime versions, preconditions, counterexamples and invalidated versions.
Filter incompatible experience before lexical or semantic ranking. Measure
retrieval recall, duplicate lessons and incorrect applicability on a fixed
review set.

Retain the existing distinction between lesson-use associations and causal
benefit. A lesson citation, a completed RSI report and the number of Skills
are not capability metrics. Evaluate use/no-use ablations before claiming an
improvement from knowledge reuse. Keep deployment identities in run artifacts.

Incremental inventory and retrieval indexes can reduce repeated repository
scanning at larger campaign sizes. Verify that caching preserves source and
evidence freshness; measure its cost before prioritizing it over execution.

Acceptance criteria:

- Retrieval tests include cross-language, version and shape counterexamples.
- Every retained lesson names its measured applicability and limits.
- Updates, reuse, deferral and retirement preserve lineage and rollback.
- Reuse evaluation reports failures and additional retrieval/LLM cost.

## Method evaluation and policy lifecycle

### Matched research-policy arms

| Arm | Planning policy | Evaluation question |
| --- | --- | --- |
| A | Agent with capability Skills and free planning | What is the capability baseline of the selected Agent? |
| B | The same Agent with explicit expert guidance | What incremental value does that guidance add? |
| C | The same Agent with a revised candidate policy | Does the new research method improve matched outcomes? |

All arms share required correctness evidence, available execution interfaces,
workload definitions, model version and resource accounting. Pin the prompt
and Skill differences that constitute the treatment. Count planning tokens
and context retrieval so extra reasoning is not an unreported resource.

Use multiple independent tasks and seeds. Freeze the task suite, success
criterion, numerical gates and budget before running comparisons. Keep
holdout tasks separate from adaptive policy selection. After a foundation-model
upgrade, repeat the free-planning and guided comparisons to establish whether
the old guidance still adds value.

### Records and independent evaluation

A future policy record should identify its parent, Agent/model version,
prompt/Skill/script hashes, hypotheses, applicability, permitted choices and
rollback artifact. A campaign record should pin task and seed manifests,
baselines, evaluator and dependency identities, allocation, budget, outcomes
and complete cost. These records are proposed; existing `lesson_ids` are not
a substitute for a method identity.

Keep the evaluator and its relevant dependencies fixed across arms. The current
`validator_files` protects explicitly declared files; automate the remaining
identity coverage. Evolving an evaluator is a separate reviewed change with
its own regression evidence and campaign version, not an in-flight policy
optimization.

The proposed policy lifecycle is draft, screened, evaluated, promoted,
deprecated and rolled back. Screening alone cannot promote a default policy.
A reference-only success requires investigation. Promotion is scoped to
validated conditions, retains a rollback version and does not weaken any
acceptance requirement. Retirement archives the policy and its evidence;
it does not erase historical experiments.

### Evolution-efficiency reporting

Define capability `Q` over a fixed task distribution, using success and
within-task normalized quality rather than subtracting unrelated model MFUs.
Report cost first as a vector of device-seconds, wall time, LLM tokens/fees
and human intervention time. A scalar cost needs declared, fixed conversion
weights.

`eta = delta(Q) / C` and successive positive-efficiency ratios can summarize
matched stages. They are unstable near zero and do not independently prove
recursive acceleration. Always include target success rate, cost/time to
confirmed target, unsuccessful budget consumption, paired seed outcomes
and holdout performance. An unconfirmed run has no measured cost-to-target.

The existing `compare` and `review` provide a foundation: preserve failures,
report paired costs only with their success coverage, and treat a holdout
recommendation as triage rather than automatic deployment. Add policy,
planning-cost and task-manifest records before making broader Meta-RSI claims.

## Delivery sequence and evidence boundary

| Milestone | Deliverable | Required evidence |
| --- | --- | --- |
| P0 | Recovery-safe learning lock, honest cost rows and read-only reports | Process-exit/concurrency probes, ledger reconciliation and rendering idempotence |
| P1 experiment foundation | Objective contract, adapter capabilities, duration/noise calibration and leases | Unit coverage plus matched single- and multi-device workloads |
| P1 search | Balanced archive, calibrated replay and confirmation capacity | Synthetic edge cases and measured branch-dependent tasks |
| P1 method evaluation | A/B/C arms, complete cost and policy lifecycle | Independent matched acceptance runs, seeds and holdout review |
| P2 knowledge | Applicability-aware retrieval and controlled reuse | Retrieval evaluation and task-level reuse ablations |

Each implementation follows normal review, regression and compatibility checks.
A design document does not close its acceptance criteria. Bounded negative-screen
savings demonstrate that mechanism only; they do not establish physical MFU
gains, general planner improvement or recursive acceleration. No planned
runtime interfaces in this document are implemented by adding this reference.
