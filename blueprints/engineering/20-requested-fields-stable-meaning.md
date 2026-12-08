# Requested Fields With Stable Meaning

> Reduce structured inference work by requesting only needed fields while testing that changing the requested field set preserves the meaning and quality of fields shared between requests.

## 1. Context Path Trigger

Use for costly structured extraction, one model serving several consumers, selective metadata enrichment, or a classifier whose answer changes when another output field is requested.

Triggers: selective field extraction; field compliance versus field invariance; output schema changes meaning; fewer tokens at fixed quality.

Prompt seed: “Separate requested fields, computed dependencies, entity grain, accepted truth and presentation. Show which work can disappear without changing a shared field’s contract.”

## 2. Problem Shape

A model learns several related tasks together, but every consumer does not need every result. Always generating every field spends tokens and compute. Simply dropping fields from the prompt can change the model’s interpretation or answers, even for a field still requested.

A cheaper output is useful only if it retains the required semantic and accuracy contract. Identical answers across two schemas can still be consistently wrong. Conversely, a legitimate contextual task can require a field to change when its conditions change; do not impose invariance across different questions.

## 3. Source Domain

[Shopify’s Global Catalogue account](https://shopify.engineering/leveraging-multimodal-llms) describes per-entity multitask models for media, products and variants. It reports better generalization after randomly selecting which output fields each training instance requests, rather than always training the model to return every field. It separately evaluates requested-field compliance and field invariance.

The author reports a median-latency reduction from two seconds to 500 milliseconds and a 40% GPU-related reduction. The article describes that reduction as GPU usage in one passage and GPU token usage in another; neither provides a frozen local cost denominator. These are publisher observations, not a reproduced benchmark or proof that every workload benefits.

Research provenance: technical-blog-blueprints-20261018, continuation 85, frozen batch-nine position 224. The complete captured article and four integral figures were read. The cited ICLR page supplies an abstract, not a completed reading of the talk. The currently redirected taxonomy release exceeded the inherited response cap and was not downloaded. No taxonomy dataset, entire repository, model, account, deployment or source command was inspected or executed. Source-group closure and production adoption remain unfinished.

## 4. Core Principles

1. **Specify field meaning before selecting work.** Name each field’s entity grain, source version, taxonomy/schema version, required evidence and unavailable states.
2. **Train and test the actual selection contract.** A model trained only on full output may not handle arbitrary subsets reliably.
3. **Separate compliance, invariance and accuracy.** Returning exactly the requested keys, preserving their meaning across request masks, and being correct require different oracles.
4. **Retain joint reasoning where it helps.** Selecting output fields need not forbid useful internal dependencies among tasks.
5. **Measure complete delivery cost.** Count preprocessing, retrieval, inference, tokens, validation, retries and fallback per accepted result.
6. **Keep inferred enrichment distinct from source truth.** A structured model output does not become authoritative merely because several consumers reuse it.

## 5. Operating Model

Consumer requirement → versioned entity snapshot → requested-field contract → bounded inference → schema and semantic validation → accepted enrichment or explicit uncertainty → consumer.

Use the existing inference owner to resolve the request mask and enforce the output contract. The source owner retains raw facts and identity. The evaluation owner supplies independently reviewed expected values. Consumers declare which fields they require rather than treating a missing key as zero or a negative answer.

| Observation | Oracle | Important limit |
|---|---|---|
| Requested-field compliance | Required keys present, unrequested keys absent, schema valid | Valid shape does not prove correct values |
| Shared-field invariance | Paired requests on the same versioned entity and shared field definition | Agreement does not prove accuracy |
| Task quality | Accepted labels or reviewed semantic criteria by field and hierarchy level | Model agreement alone is not a truth oracle |
| Uncertainty and coverage | Missing, abstained, rejected and human-routed cases counted explicitly | Lower error on fewer easy cases can hide lost coverage |
| Efficiency | Total resources and latency per accepted required result | Fewer output tokens can leave preprocessing or fallback costs unchanged |

For an unchanged entity x and fixed model/configuration, compare a shared field f under requested sets S and T that both include f. Freeze all other task conditions. For deterministic contracts, test equality or the agreed canonical equivalence. For stochastic output, freeze decoding controls and evaluate repeated paired samples using declared tolerances and independent semantic judgments. Do not promise exact equality from an ordinary probabilistic model.

Test single fields, normal combinations, rare combinations and fields with genuine dependencies. Specify when an added field changes the task itself, making a different answer legitimate. Output omission is different from unknown, unsupported, withheld, failed or abstained; preserve those distinctions through storage and consumers.

Randomized output masks during training are Shopify’s reported mechanism, not a universal recipe. Choose sampling coverage from the actual request distribution while retaining tests for uncommon required combinations. Keep model version, input snapshot, entity grain, taxonomy and evaluation policy fixed during a comparison. A single consolidated multi-entity model remains an explored direction in the source, not an established replacement for its per-entity models.

For retained results or caches, include every factor that can change the answer in the identity contract. Candidate factors include source revision, model version, taxonomy version, task and request-mask semantics. Share a field across masks only when its contract and validation permit that reuse. This is a proposed transfer rule; the article does not establish a complete cache design.

Budget prompt/input bytes, output tokens, entity fanout, model calls, concurrent GPU work, preprocessing time, validation, human fallback, retries and retained result versions. Bound the allowed masks instead of creating an unbounded combinatorial test or cache space. Benchmark cold and warm conditions, batching and tail latency as well as median latency.

Recovery restores the prior inference/model contract and preserves raw source records. Quarantine invalid derived values and recompute only affected versioned entities through the existing owner. Do not overwrite merchant/source truth or interpret a model rollback as undoing downstream decisions already taken.

## 6. Transfer Map

| Source element | Mechanism | Other applications |
|---|---|---|
| Random task-field subsets during fine-tuning | Learn the selection contract directly | Document extraction and code-analysis reports |
| Field compliance metric | Verify output admission separately from content quality | Typed API enrichment |
| Field invariance metric | Test semantic interference from output-schema changes | Search metadata and risk explanations |
| Media/product/variant models | Preserve the grain of the inferred fact | Asset, account and position annotations |
| Arbiter abstention with human fallback | Retain unresolved cases explicitly | Classification pipelines with costly errors |

This blueprint owns inference behavior. [Server-Owned Presentation Contract](18-server-owned-presentation-contract.md) owns shared presentation decisions. A renderer that selects fields cannot establish that an upstream model kept their meaning stable.

## 7. Failure Modes and Mitigations

| Failure | Warning signal | Mitigation |
|---|---|---|
| Fewer fields change a shared answer | Paired-schema disagreement | Revise training, dependencies or the field contract |
| Shape passes while answers deteriorate | High compliance with lower task accuracy | Keep independent semantic evaluation |
| Synthetic labels contaminate evaluation | Test reviewers repeatedly accept suggested errors | Use reviewed holdouts and measure suggestion/order bias |
| Unknown becomes an absent key | Consumers silently fill defaults | Represent not-requested and unresolved states separately |
| Cache mixes revisions or entity grains | Stale or cross-entity enrichment | Version the actual answer dependencies |
| Token savings increase fallback work | Lower inference tokens but higher total cost | Measure accepted-output coverage and end-to-end resources |

## 8. Anti-Patterns

Do not replace an already cheap deterministic lookup with a model. Do not demand invariance across genuinely changed context, taxonomy or task definitions. Do not use a single “quality” score for compliance, invariance and accuracy.

Avoid claiming cost savings from token counts alone, arbitrating labels only by majority model agreement, or treating current taxonomy metadata as historical-version parity. Avoid generating all fields internally and claiming proportional compute deletion merely because a serializer returns fewer.

## 9. Bold-Idea Prompts

- Which output field can be removed from most requests without changing another required answer?
- Which schema change unexpectedly changes the model’s interpretation of an unchanged entity?
- Is the output stable because it is grounded, or because the same model repeats its mistake?
- Can a small set of validated masks cover the actual consumer workload?
- Which fallback cost grows when inference gets cheaper?

## 10. Example Applications

1. **Commerce enrichment.** Product search requests category and brand; media review requests image properties at media grain. Shared facts retain their version and field definitions rather than being mixed across variants.
2. **Technical document extraction.** A consumer asks for mechanisms and failure boundaries without requesting unrelated narrative fields. Paired tests verify that adding a summary does not alter the extracted mechanism’s supported meaning.
3. **Operational annotation, proposed.** An explanation service requests only display-needed annotations while authoritative balances, status and admission decisions remain with their deterministic owners. The model cannot rewrite canonical financial or operational facts.

A proposed isolated experiment freezes a reviewed entity set, request masks, model/configuration and resource ceiling. Compare full-output and selective-output policies at equal coverage. Fail for degraded required-field accuracy, semantic interference, silently dropped uncertainty, excess retries or higher total cost per accepted result. Include rare masks and version changes. No such local experiment was run here.

## 11. Summary

Selective structured inference can delete unnecessary generation, but its safety depends on an explicit field contract. Test shape, shared-field meaning, accuracy and accepted coverage separately, then measure total delivery cost before adopting the optimization.
