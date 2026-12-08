# Conditional Scaling and Resource Planning

> Use measured scaling relationships to choose the next bounded allocation of work, while keeping quality, uncertainty, hardware cost and the required consumer outcome explicit.

A fitted curve supports a conditional prediction within its tested regime. It does
not establish unlimited improvement, customer demand, revenue or a safe resource
commitment. The reusable mechanism is to expose the variables and error sources
that a headline curve hides, then test the next prediction before expanding.

This blueprint retains its existing file path for references. The mechanism below
is supported by fully read primary papers and qualified by the benchmark
examples below. Source numerical experiments were not rerun here; no local
performance gain or production adoption is claimed.

---

## 1. Context Path Trigger

Use this blueprint when deciding how much more computation, data, state or model
capacity to allocate, and whether a result at one scale predicts the next scale.

- `hold quality fixed while changing resources`
- `separate sampling error from approximation bias`
- `check the extrapolation, not only the largest run`
- `count independent cases separately from reused observations`
- `turn the fitted curve into a falsifiable next experiment`

Recommended prompt seed:

```text
Use Conditional Scaling and Resource Planning. Freeze the required observable,
quality tolerance, workload and acceptance oracle. Separate the independent
resource dimensions and missing error sources. Give a bounded next experiment,
a prediction with uncertainty, a stop condition and the state needed to recover.
Keep a technical prediction separate from deployment and commercial evidence.
```

---

## 2. Problem Shape

A system improves as resources grow, but the reported relationship combines
several changes: more data, a different approximation, a larger model, a new
machine, a looser error tolerance or a narrower evaluation population.

The resulting curve can answer the wrong question. A small statistical error bar
can exclude a large approximation error. A finite system can be precisely solved
without approaching the required large-system limit. Multiple observations of
one trajectory can look like many independent training cases. A lower aggregate
error can conceal worse behavior in an important component.

The decision owner needs a prediction for a specified outcome under a bounded
allocation. A curve without its workload, assumptions, uncertainty and cost
boundary cannot supply that prediction.

---

## 3. Source Domain

**Computational fluid dynamics and learned simulation models.**
[Fluid Intelligence](https://arxiv.org/pdf/2511.20455), arXiv version 1 (2025),
separates data generation from model training and studies how numerical fidelity,
mesh size, time steps, model size, training samples and transient data affect
cost. Its coefficients include borrowed empirical calibrations and illustrative
hardware assumptions. The paper explicitly calls for calibration for each CFD
use case. See pages 11–25 and Appendix B.

**Numerical many-electron physics.**
[Solutions of the Two Dimensional Hubbard Model](https://arxiv.org/pdf/1505.02290),
arXiv version 2 (2015), compares methods with different approximations and limit
procedures. It preserves finite-system data alongside extrapolated estimates and
states which uncertainties each method's error bars omit. Agreement on energy
does not imply agreement on magnetization or other observables. See sections III,
IV and IX, and Tables II–VI.

These sources motivate the planning contract below. The transfer to APIs,
indexers, storage, retrieval and other systems is a proposed engineering method,
not a claim that a physics result proves performance in those systems. Neither
paper establishes commercial demand from a technical scaling relationship.

---

## 4. Core Principles

1. **Freeze the question before fitting the curve.** Name the observable, units,
   workload, distribution, configuration, required tolerance and acceptance
   oracle. A change to these fields creates a different comparison.
2. **Separate independent growth dimensions.** Keep problem size, fidelity,
   independent cases, correlated observations, model capacity, passes over data,
   parallelism and hardware distinct. Change one dimension deliberately, or
   state which interactions the experiment can identify.
3. **Attach an error budget to each estimate.** Record sampling noise, numerical
   error, approximation bias, solver convergence, finite-size effects and
   extrapolation uncertainty separately. An unquantified component remains
   unknown; absence of an error bar is not zero error.
4. **Compare the requested limit.** Preserve the measured finite points and the
   extrapolation rule. Solving a finite cluster, truncated series or narrow
   cylinder more precisely does not by itself validate the required limit.
5. **Measure delivered cost at the same quality.** Include preparation,
   generation, encoding, transfer, training or computation, retained state,
   serving, verification and recovery where they affect the decision. Peak
   hardware throughput is a capacity assumption until sustained work is measured.
6. **Treat agreement as scoped evidence.** Identify shared solvers, datasets,
   reference states and assumptions. Check the required consumer observables
   independently; agreement on a sum can result from compensating errors.
7. **Spend against a falsifiable next prediction.** Bound the next attempt and
   specify what would invalidate the fit or the allocation. Keep out-of-regime,
   unavailable and unreliable estimates out of automatic acceptance.

---

## 5. Operating Model

```text
Required outcome and tolerance
  -> frozen workload and independent oracle
  -> measured baseline plus separate error and resource dimensions
  -> conditional model and explicit validity range
  -> bounded next experiment at a new point
  -> compare observed quality, cost and uncertainty with the prediction
  -> accept the qualified result, revise the model, or hold further expansion
```

### Owners and handoffs

| Owner | Owns | Must provide at the handoff |
|-------|------|----------------------------|
| Outcome owner | Required consumer behavior and tolerance | Observable, population, unavailable-state behavior and authority |
| Measurement owner | Raw observations and their identities | Workload, configuration, seeds or repetitions, failures and units |
| Model owner | Fit, assumptions and extrapolation | Supported range, omitted errors, prediction and falsifying evidence |
| Verifier | Comparison against the frozen requirement | Independent checks and a disposition for every material discrepancy |
| Execution owner | Bounded attempt and recovery | Resource caps, cancellation, retained prior state and restart or restore proof |

One person may fill several roles. The verifier still needs evidence that does
not merely repeat the model's assumptions. An existing owner or task record can
carry these fields; this pattern does not require a new service or review board.

### Minimum comparison record

Keep the following with the result rather than embedding it in an unexplained
score:

- **Identity:** source or implementation revision, data population, input and
  output representations, approximation, hardware and relevant runtime settings.
- **Target:** observable, units, tolerance, evaluation cases and the limit being
  estimated, such as fixed workload, infinite size or steady-state behavior.
- **Growth dimensions:** independent case count, observations per case, problem
  size, fidelity, model capacity, repetitions, concurrency and retained state.
- **Uncertainty:** included statistical components, excluded biases, convergence
  evidence, extrapolation rule and any unavailable or unreliable estimates.
- **Cost:** actual work, sustained throughput, critical-path elapsed time,
  aggregate device time, bytes moved and retained, and verification/recovery work.
- **Decision:** predicted range, observed result, failure disposition, next cap,
  stop condition, owner and exact recovery action.

Do not average finite estimates, extrapolated estimates and explicitly unreliable
entries into one apparent consensus. Preserve an estimate's validity and its
footnotes as data, alongside its numeric value.

### Build the resource model from the work

The CFD paper supplies a useful *conditional* decomposition:

```text
Generation work ~ independent cases × cells × time steps × work per cell-step
Training work   ~ epochs × trajectories × selected time pairs ×
                  work coefficient × (encoder input cost + model processing cost)
```

The refined training expression on pages 22–23 uses an encoder channel dimension
and latent-token count; the shorter expression above is a planning sketch. Its
linearity and constants are architecture-dependent, not universal laws.

A useful hardware estimate is `work / (peak rate × sustained efficiency)`. Record
where efficiency was measured and how it varies with shape, precision, memory
traffic and parallelism. Aggregate GPU hours do not determine elapsed time without
an execution schedule. Overlapped stages require an observed critical path;
summing every stage's elapsed time can also misstate the delivered latency.

Count stored objects explicitly: variables × bytes per value × spatial samples ×
retained time samples × independent cases, adjusted only by measured compression
or sharing. A storage figure per snapshot cannot silently become a figure per
trajectory. Likewise, many time pairs from one trajectory do not become the same
number of independent geometries.

When using an error decomposition, distinguish bounds from identities. A triangle
inequality can provide an upper bound on combined errors under compatible norms.
It does not, by itself, prove that a surrogate can never outperform its simulator
or establish a universal irreducible error floor.

### Validate the next point

1. Freeze the baseline, acceptance rules, excluded errors and finite resource
   allowance before running the candidate.
2. Fit only within the measured regime. Preserve the underlying points and the
   sensitivity to the chosen fit, especially when few scales are available.
3. Choose a new point that can expose the assumption driving the decision. Use
   independent cases or a separate implementation where feasible; state shared
   dependencies. A resource ceiling that prevents a defensible test leaves the
   extrapolation inconclusive.
4. Compare quality and consumer behavior first, then compare cost at that quality.
   Record failed, rejected, timed-out and missing cases in their expected population.
5. Hold expansion if the error budget is incomplete, a published value conflicts
   with its formula, the fit misses the new point, or the relevant regime changes.
   Diagnose the responsible dimension before allocating a larger run.

A source table or passing model fit is a lead for this process. It is not proof
that the local experiment passed.

### Check that the benchmark enforces the requirement

Reconcile each expected case against its timing, completion state, correctness
result and configuration. Keep completed, below-threshold and fully optimized
cases separate. Recompute headline counts from the underlying rows; preserve a
contradiction instead of silently choosing the more favorable statement.

Read the acceptance path as well as the arithmetic: reference construction,
comparison, tolerance, failure propagation and the caller's final decision.
Printing an error or returning successfully does not establish that a numerical
requirement passed. A reusable scheduling example also does not establish that
another implementation uses the same precision, data layout or workload. If the
acceptance gate is absent or its caller is unavailable, keep correctness
unqualified while recording the performance observation separately.

### Stop, recovery and commercial boundaries

Retain the prior measured baseline, input/configuration identities and the state
required to reproduce or restore the affected component. Stop or cancel within
the admitted cap; settle outstanding work and preserve its cost and observations.
Use a separately authorized rollback if a live component was changed. A failed
prediction alone does not authorize production mutation.

For an economic decision, add observed workflow adoption, repeat use, willingness
to pay and delivered cost as separate evidence. Technical improvement supplies
none of those measurements by mathematical implication. This blueprint does not
recommend a financial allocation or establish an investment return.

---

## 6. Transfer Map

| Source-domain element | Mechanism to preserve | Proposed transfer |
|----------------------|-----------------------|-------------------|
| Finite cluster plus thermodynamic extrapolation | Measure the requested limit and expose the fit | Compare API warm-up, indexer catch-up and sustained tail operation separately |
| Statistical error excluding fixed-node or constrained-path bias | Keep unknown systematic error explicit | Separate benchmark variance from missing events, biased samples or stale prices |
| Independent trajectories plus correlated time pairs | Count cases and reused observations separately | Distinguish requests, unique tasks, users, blocks and repeated attempts |
| Energy agreement with magnetization disagreement | Validate each required observable | Check publication, API values, subscriptions, UI state and recovery independently |
| Data generation plus encoding and model processing | Model the complete resource path | Budget collection, decoding, persistence, query assembly, transfer and rendering |
| Shape-sensitive extrapolation | Keep representation and geometry in the regime | Requalify when fanout, partitioning, skew, payload size or workload mix changes |

---

## 7. Failure Modes and Mitigations

| Failure mode | Early warning signal | Mitigation |
|--------------|----------------------|------------|
| Precise result with omitted bias | Tiny error bars disagree across methods | Name excluded components and obtain a distinct reference or keep the result unqualified |
| Invalid limit promoted from a table | Footnote says unreliable; only two scales support a fit | Preserve validity metadata and hold acceptance until the limit is defensible |
| Larger system with weaker approximation | Capacity per site or retained expansion fails to grow | Hold accuracy fixed and expose both growth dimensions |
| Aggregate agreement hides component errors | Total matches while components or observables disagree | Test the required components and consumer outcomes separately |
| Forecast coefficients borrowed from another regime | Changed architecture, fidelity, dataset or hardware | Recalibrate locally and record the unsupported range |
| Correlated observations counted as independent cases | Many pairs or retries come from few underlying cases | Preserve the grouping and report both counts |
| Peak throughput substituted for sustained work | Runtime is dominated by memory, preparation or transfer | Measure sustained stage rates and the complete critical path |
| Published formula and table disagree | Literal-input reconstruction misses the displayed value | Retain both, flag the discrepancy and exclude it from automatic allocation |
| Technical gain promoted to commercial proof | Capability improves without measured repeat use | Keep adoption and delivered economics as separate unfinished checks |

---

## 8. Anti-Patterns

Do not add an extrapolation model for a one-off task whose complete workload can
be measured directly at acceptable cost. Do not create a separate service merely
to store fields that fit in the existing experiment or task record.

Avoid these implementations:

- Declaring unbounded demand or guaranteed returns from a power-law fit.
- Replacing the agreed quality or failure oracle to make a cheaper run pass.
- Treating a converged inner solver as convergence of the outer approximation.
- Pooling incompatible fidelities, input representations or output observables.
- Assuming every small error bar includes systematic bias or has the same meaning.
- Silently repairing a source equation or discarding a table's invalidity footnote.
- Reporting only accepted cases, the fastest run or the largest finite system.
- Repeating a benchmark without a new question, changed input or unresolved check.

---

## 9. Bold-Idea Prompts

```text
Which resource dimension is increasing while approximation quality is quietly
falling? Design a comparison that keeps the required accuracy fixed.
```

```text
What two component errors could cancel in our headline metric? Choose an
independent observable that would expose the cancellation.
```

```text
What is the smallest new point that could falsify our allocation model? Include
its cost cap, missing-case accounting, stop condition and recovery evidence.
```

---

## 10. Example Applications

**CFD resource planning — source-backed case.** The 2025 paper combines data
creation and model training, with borrowed coefficients and explicit hardware
assumptions. Its Table 4 XXLarge training value does not match reconstruction
from the printed Equation 35 inputs: approximately `3.32e26` FLOPs versus the
published `3.99e26`. Keep that discrepancy unresolved rather than treating the
published cost as a verified bill. Its storage basis also needs clarification
before multiplying a per-sample estimate across saved time states. These checks
used printed inputs; no training or hardware benchmark was executed.

**Hubbard comparison — source-backed case.** Table V's footnote explicitly says
the DMET extrapolated value for `U/t=8, n=0.875` is not meaningful because cluster
shapes support different orders. It gives a finite-cluster estimate separately.
Keep the numeric entry and its disqualification together. The paper also shows
that close energies can coexist with discrepant magnetization, so energy alone
cannot qualify every physical observable. Its prose and tabulated DMRG result in
the same difficult regime leave an additional qualification ambiguity unresolved.

**Query benchmark population — source-backed qualification.** The
[pg_clickhouse article](https://clickhouse.com/blog/introducing-pg_clickhouse)
says 21 of 22 queries run below one second. Its displayed new-FDW column instead
contains **17 subsecond queries, 21 completed queries and 12 full pushdowns**.
Q2 is cancelled; Q13, Q16, Q20 and Q21 exceed one second. These are different
populations. Preserve the contradiction and the literal timings; a faster plan
or full pushdown alone does not establish result equivalence. All 22 linked SQL
files were read at
[the resolved repository revision](https://github.com/Vonng/pgtpc/tree/9528c005248a90f1c5b7421f12d619431291ae89/tpch/queries),
with file identities checked against its tree. That pin identifies the retrieved
files, not the revision actually benchmarked. No SQL or benchmark was executed;
Q15 also creates and drops a view, so the bundle cannot be assumed read-only.

**Numerical benchmark acceptance — source-backed qualification.** The pinned
[ThunderKittens FP8 example](https://github.com/HazyResearch/ThunderKittens/blob/6c27e28c8115d1839d9eeeb530913c184a75fc87/kernels/matmul/FP8/matmul.cu)
illustrates persistent-grid scheduling. Its benchmark uses one square 4096 case,
FP8-rounded inputs and output, two warm-ups and ten timed iterations. Static
inspection finds that `if (1)` counts every element in the error-reporting loop;
no numerical tolerance determines acceptance. `run_benchmark` can return an
error, while `main` ignores that return value and returns zero. This establishes
a missing acceptance gate in this file; it does not establish a runtime accuracy
failure. The file implements pure E4M3 FP8 and does not contain Cursor's MXFP8
expert-training pipeline. Its scheduling heuristic, precision compatibility,
numerical acceptance and training quality therefore remain separate claims.
The source was read in full and never compiled or executed.

**Architecture capacity and constraint boundaries — source-backed cases.**
The full [attention study and supplement](https://proceedings.mlr.press/v139/dong21a.html)
separate the number of heads, depth, weight bounds, initial residual and useful
expressivity. More paths do not independently establish more usable capacity.
Its ablations also caution that removing a component from a trained model changes
the input distribution of the remaining components. Treat the published bounds
as conditional claims; their proof details were read, with unresolved assumption
qualifications retained in the research review, and were not independently certified.

The complete [MC-LSTM paper and appendix](https://proceedings.mlr.press/v139/hoedt21a.html)
show why resource comparisons must freeze the final observable. A conserved
internal total can be rescaled by a later readout, or split into the measured
output and an explicit sink. The hydrology ensemble improves peak-flow bias
while its overall efficiency score is below the unconstrained LSTM. Single-model
and ensemble low-flow results also differ. Preserve the chosen metric and
aggregation instead of declaring an unrestricted accuracy win.

Its Table B.8 excludes one basin whose nine redistribution-ablation runs all
became NaN, reporting the aggregate over four remaining basins. Keep the failed
basin and runs in the expected population. Table B.5 reports MC-LSTM traffic
RMSE below MAE; under identical units and error weighting that ordering is
impossible. The reductions or units need clarification before those literal
numbers can support an allocation; do not silently swap or repair them.

The appendix reports a memory-saving redistribution approximation that worsened
prediction quality and additional modules rejected without a significant gain.
Its runtime comparison covers five forward passes of one fixed shape against a
custom LSTM. It does not establish full training cost or deployment performance
against an optimized implementation. **Proposed transfer:** compare cost only
after the required quality, final representation, failure population and source
boundary agree; retain cheaper but inadequate variants as unsuccessful results.
None of these source experiments was rerun here.

**Indexer or API optimization — proposed local application.** Freeze the expected
population, correctness, freshness, unavailable-state behavior and recovery
requirements before comparing configurations. Measure catch-up, current serving
and update delivery separately, with real resource limits. A lower query time
that loses records, serves older state or omits necessary work does not satisfy
the same objective. The actual production owner and experiment remain to be
mapped and verified; no local adoption or performance result follows from this
example.

---

## 11. Summary

A scaling relationship is useful when it predicts a specified outcome under
explicit assumptions and survives a bounded test at the next relevant point.
Keep accuracy, approximation, independent cases, extrapolation and complete
resource costs visible. Preserve unknowns and invalid estimates through the
decision boundary, and verify the required consumer outcome before accepting a
gain. Technical scaling, operational qualification and commercial demand require
their own evidence.
