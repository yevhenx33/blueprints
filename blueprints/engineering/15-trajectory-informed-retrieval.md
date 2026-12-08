# Trajectory-Informed Retrieval

> Learn which evidence should arrive earlier from completed task traces, then verify the retrieval change against independently checked outcomes and its full operating cost.

---

## 1. Context Path Trigger

Use when an agent repeatedly searches before finding useful evidence, natural-language requests poorly match identifiers, or a growing corpus makes context selection expensive.

Trigger phrases: `learn retrieval from task trajectories`, `rank evidence by downstream usefulness`, `combine exact and semantic search`, `measure retrieval at the completed task`.

Prompt seed:

```text
Separate candidate retrieval, ranking, evidence verification and task completion.
Find what earlier evidence would have changed the decision. Preserve exact
lookups, permissions and snapshot identity. Design a frozen comparison that
can reject the learned retriever even if its similarity scores improve.
```

## 2. Problem Shape

A search system may return plausible matches while omitting the file or document that resolves a task. Agents compensate with repeated queries, file opens and broad context. Optimizing textual similarity alone does not establish useful evidence coverage or a correct final result.

Exact search remains valuable when the query contains a symbol, address, error string or known filename. Semantic retrieval can help when the request describes behavior whose implementation uses different words. The engineering problem is to improve their combination without hiding missed dependencies, stale evidence, cost or evaluation leakage.

## 3. Source Domain

**Primary source:** Cursor, [Improving agent with semantic search](https://cursor.com/blog/semsearch), published 6 November 2025. The complete available article and both technical charts were read. This is a publisher's account, not an independently reproduced benchmark or an inspection of its training dataset or implementation repository.

The source describes a custom embedding model, a code indexing pipeline, lexical search alongside semantic search, and training labels derived from agent sessions. A model ranks what content would have been helpful earlier in a session; the embedding model is trained to align similarity scores with those rankings.

The chart reports relative offline improvements of 23.5% for Composer, 8.7% for Gemini 2.5 Pro, 6.5% for GPT-5, 11.9% for Grok Code and 14.7% for Sonnet 4.5. The prose reports a 12.5% average; its weighting is unspecified. Online comparisons report code-retention gains of 0.3% overall and 2.6% on repositories with at least 1,000 files, plus a dissatisfied-request effect of 2.2%.

The article does not provide the evaluation dataset, exact training recipe, cohort sizes, confidence intervals, complete tool budgets, retention window or enough metric definitions to reproduce these results. Its broad necessity claim is not a universal conclusion about every task or model. Do not treat reported percentages as percentage-point changes without a defined denominator.

## 4. Core Principles

1. **Learn usefulness from the task path.** A later useful file is a candidate training signal about earlier retrieval, not proof that every opened file helped.
2. **Keep generation and verification separate.** Retrieval proposes evidence; the original source and the task's independent checks establish facts and outcomes.
3. **Preserve complementary access paths.** Keep exact lookup available for identities and literals while testing semantic search for vocabulary gaps.
4. **Match the evaluation boundary.** Measure useful evidence coverage and completed-task results, not just embedding similarity, clicks or retained lines.
5. **Version evidence and representation together.** An embedding must identify the source revision, chunking rules and index generation it represents.
6. **Charge the whole mechanism.** Include trace review, label generation, training, indexing, refresh, query latency and context tokens.

Principles about leakage, versioning, permissions and recovery below are proposed engineering transfer rules. The source article does not establish those implementation details.

## 5. Operating Model

```text
Versioned source corpus + permitted completed-task traces
  -> identify useful evidence and the earlier decision point
  -> create qualified ranking labels
  -> train or configure a candidate retriever
  -> build a versioned index
  -> retrieve through exact and semantic paths
  -> inspect authoritative source evidence
  -> independently verify the task outcome
  -> retain, revise or reject the candidate
```

**Ownership and inputs.** The retrieval owner controls corpus admission, source revisions, chunk identities, index generation and routing. The source owner retains authority over the underlying facts. An evaluator owns held-out cases and their acceptance checks. Existing permissions apply to trace capture, training examples and query results.

**Label construction.** Bind each label to the query as it existed at that point, the available corpus snapshot, candidate chunks, trace provenance and the eventual outcome. Keep successful and unsuccessful traces distinct. Exclude secrets and unauthorized material. Later information can supervise training, but it must not appear as an online input that would have been unavailable at the earlier step. Split by task and repository or time where necessary to prevent train/evaluation overlap.

**Retrieval contract.** Return a source identifier, revision and location with each result. Filter by current access rights before supplying content. Preserve exact identifiers and an explicit missing-result state. Similarity is neither a freshness guarantee nor a correctness score. If a source changed or disappeared, resolve its current identity before relying on the old chunk.

**Decision experiment.** Freeze representative tasks, source snapshots, model settings, tools, token and time limits, permissions and the outcome oracle. Compare lexical-only, semantic-only and combined retrieval using identical total budgets. Include a simple existing baseline before adding training. Separate exact-symbol tasks, behavioral questions, multi-file tasks and cases with no answer in the corpus.

Record required-evidence recall, incorrect citations, final task acceptance, corrections, latency, context use and total compute/storage. Report failures and missing pairs. Label a shuffled-ranking control as an optional diagnostic, not a substitute for task correctness. Human or model judging of relevance alone is insufficient to establish a system improvement.

**Promotion and recovery.** Set local pass/fail thresholds before the experiment. Reject a candidate that violates authority, loses required identities, fabricates evidence, exceeds a hard budget or fails the agreed task-quality gate. Keep the previous retriever/index generation available. Promote with matched source/embedding/chunk versions and an atomic routing change; restore the prior route if the gate fails. Revoke stale or unauthorized material from serving and handle its training lineage under the applicable retention policy.

### Independent source: learn from a journey, then serve within the workload

Airbnb's [Embedding-Based Retrieval for Airbnb Search](https://airbnb.tech/ai-ml/embedding-based-retrieval-for-airbnb-search/)
provides a second concrete application of journey-derived supervision. Its
complete available body and six figures were read. Queries are grouped into a
trip, the eventual booked listing supplies the positive, and listings exposed
or interacted with but not booked supply harder negatives. The source reports
that random negatives made training too easy and performed poorly. These are
booking-supervision labels, not the agent-evidence rankings in Cursor's account.

**Proposed transfer:** bind supervision to the complete relevant journey while
retaining the query, exposure set and available features at each decision.
An unbooked listing is not universally irrelevant, and an opened file is not
necessarily useful. Account for exposure and outcome selection; split related
journeys across training and evaluation only under an explicit leakage rule.
The source does not establish an unbiased label distribution or a causal gain
from negative sampling alone.

Airbnb precomputes the listing tower daily and runs the query tower online.
Keep model, feature cut, embedding and cluster generations compatible. Apply
current eligibility filters separately from an older embedding: similarity does
not establish live price, availability, permission or canonical source identity.
In its workload, IVF integrated cluster assignments into existing search filters;
HNSW had slightly better recall but unacceptable update-memory and filtered-query
latency tradeoffs. This is a workload-specific choice, not a general ordering of
the algorithms. Measure update cost, retained bytes, cluster skew, filtered
recall, latency and downstream task quality together.

The source observes more balanced clusters with Euclidean distance, but its
hypothesis that dot product ignores magnitude is mathematically incorrect. With
`q=(1,0)`, `v=(1,0)` and `w=(2,0)`, `q·v=1` and `q·w=2` despite identical
directions. Cosine normalization removes magnitude; raw dot product does not.
Do not transfer that explanation as a mechanism. Reproduce clustering with the
actual normalization, training objective and candidate population before
attributing imbalance to the metric. The reported booking lift has no disclosed
effect size here, and the cluster illustration is not a controlled comparison.

The serving diagram also combines IVF with other retrieval sources before
filtering to top K. Verify candidate coverage before later ranking: a stronger
ranker cannot recover a required candidate already discarded. No Airbnb dataset,
implementation repository, local retriever or production path was inspected or
changed for this addition.

## 6. Transfer Map

| Source mechanism | Transferable rule | Possible target |
|---|---|---|
| Agent searches and later file opens | Use completed paths to propose better earlier evidence | Code navigation or incident-document retrieval |
| LLM rankings supervise embeddings | Keep label provenance and independently test usefulness | Ranking a large technical-document corpus |
| Grep and semantic search coexist | Preserve exact identity while testing semantic discovery | Symbol lookup plus behavior-oriented code questions |
| Offline and online evaluation | Distinguish retrieval capability from user outcomes | Frozen issue resolution followed by a bounded trial |
| Larger-codebase effects | Report workload strata and indexing cost | Decide whether a small project needs an index at all |
| Trip-level outcomes and exposed hard negatives | Preserve journey, exposure and temporal provenance | Multi-step document or product discovery |
| Daily candidate tower plus filtered IVF | Separate reusable representation from live eligibility | A bounded candidate index beside an existing source owner |

For RLD, a possible application is locating code or technical documentation relevant to a producer, API or recovery issue. Semantic retrieval must not become the owner of account balances, chain state, prices or canonical protocol identities. This blueprint proposes no production change and reports no local deployment gain.

## 7. Failure Modes and Mitigations

| Failure | Observable signal | Mitigation |
|---|---|---|
| Hindsight leakage | Evaluation depends on future file contents or task answers | Pin the earlier snapshot and separate training from held-out cases |
| Weak labels reward browsing | Frequently opened files rank well without affecting acceptance | Qualify labels by outcome and audit false positives |
| Semantic match loses identity | Similar names resolve to the wrong symbol or source | Retain exact lookup and source revision checks |
| Stale or mixed index generation | Retrieved spans disagree with current source | Bind chunk, embedding and corpus versions; restore a consistent generation |
| Access leakage | Results expose another user's or repository's content | Apply permission boundaries to capture, indexing and serving |
| Proxy metric improvement | More retained code or higher similarity accompanies worse correctness | Use independent task checks and report both outcomes |
| Hidden operating cost | Query savings are outweighed by refresh or training | Measure total workload cost and compare with a simpler baseline |
| Missing answer is concealed | Plausible unrelated chunks fill every result slot | Preserve no-answer cases and measure incorrect evidence |

## 8. Anti-Patterns

- Training a custom model before showing that simpler retrieval fails a recurring task.
- Replacing deterministic exact lookups with approximate matching.
- Treating code retention as proof of correctness, security or saved engineering time.
- Reusing published improvements as a forecast for a different corpus or agent.
- Evaluating on the traces or repositories used to generate training labels.
- Feeding more context without measuring omissions, downstream quality and total cost.
- Expanding a documentation exercise into wholesale dataset or repository inspection.

## 9. Bold-Idea Prompts

```text
Which repeated investigation could be shortened by supplying one missing source
earlier, and how would we verify that it caused a better accepted result?
```

```text
Where does exact identity matter more than semantic similarity? Design the
retrieval boundary so a plausible match cannot silently replace the right fact.
```

## 10. Example Applications

1. **Code investigation, proposed.** Freeze historical issues and the corresponding source revisions. Compare exact and combined retrieval under the same agent budget. Independently verify the identified owner and required patch behavior. A high similarity score with the wrong write path fails.
2. **Technical blueprint discovery, proposed.** Use completed research questions to rank relevant mechanisms earlier. Read the source documents in full before accepting claims; do not use retrieval excerpts as full-reading credit. Measure source coverage, contradiction detection and reviewer-accepted conclusions.
3. **Incident response, proposed.** Retrieve prior incident evidence and runbooks, then confirm current configuration and live facts through their owners. An old incident with similar wording cannot establish the present cause. Keep exact component IDs and a no-match outcome.

## 11. Summary

Completed task traces can supply supervision about which evidence would have helped earlier. Transfer this as a testable retrieval mechanism: preserve exact access paths, source identity and permissions; qualify hindsight-derived labels; and compare accepted task outcomes at matched cost. The source supports a concrete training direction and reported evaluations, while local effectiveness, reproducibility and production suitability remain to be demonstrated.
