# Finding the Limiting Constraint

> When several causes could explain the same delay, choose a small test that makes them predict different results. Use the result to decide where a change would help.

## 1. Context Path Trigger

Use this when a step looks expensive, several teams are waiting, or a component improved while the overall result barely moved.

> Follow one unit of work from arrival to completion. Give two explanations for the delay. What could we change that would distinguish them? How much could the user gain if each explanation were true?

## 2. Problem Shape

A queue forms at a handoff. The team that owns the queue can see the wait, so it starts optimizing the handoff. Yet a slow handoff and a late arrival from the previous stage can look identical to everyone waiting. A faster handoff helps in the first case. Redistributing upstream work might help in the second.

Two conditions make the choice worth investigating. The possible causes call for different fixes, and choosing the wrong one would consume meaningful effort or put another outcome at risk.

## 3. Source Domain

This method draws on production-flow analysis and controlled performance experiments. Both follow an item to completion, locate what holds it up, and check whether relieving one constraint simply moves the queue. The OpenKernel serving challenge supplies the worked example in section 10. Our submitted patch and the leading entries have published whole-system results. The diagnostic experiments below are proposals a participant could have used before seeing those entries.

## 4. Core Principles

1. **Define the outcome at its point of use.** Pick the unit of useful work, the beneficiary, the demand it must handle, and the quality or resource limits an improvement must respect.
2. **Follow the same work through contrasting conditions.** Try an ordinary case and a case where the symptom reliably appears. Record when work arrives, when it can start, and when its result becomes useful.
3. **Give each explanation a distinct prediction.** Two labels for the same symptom offer little guidance. Look for an observation that would make one fix more promising and the other less so.
4. **Estimate how much the user could recover.** Count repeated costs, identify which waits delay completion, and account for work that overlaps them. A stage can also limit total capacity even when one item never waits for it.
5. **Accept a change against the original outcome.** A shorter local timer establishes a local effect. Check completed work, quality, and the next queue under the same demand before adopting the change.

## 5. Operating Model

| Step | What to do | Decision it supports |
|---|---|---|
| Establish a baseline | Capture one completed case and repeat under representative load. Record variation, incomplete cases, and the conditions needed for a fair comparison. | Which observable loss is reproducible and worth explaining? |
| Trace the loss | Mark the first point where the cases diverge. At a handoff, record when each party was ready. | Who owns the decision, resource, or dependency that could produce the delay? |
| Bound the opportunity | Estimate the recoverable share under each plausible cause, including the cost of the proposed remedy. | Could the change be large enough to matter, even if it worked? |
| Run a distinguishing test | Change one relevant condition. Write down what each explanation predicts, a disconfirming result, and a stop condition. | Which cause gained support? If both predict the observation, what additional evidence would separate them? |
| Verify and repeat | Compare the candidate and the baseline on the original workload. Check work completed, user delay, quality, and resources. Where two changes depend on one another, test them separately and together if feasible. | Adopt a verified gain, revise the explanation, or keep the baseline. Then locate the new constraint. |

For example, consider an illustrative 100 ms request. A 20 ms transfer overlaps 17 ms of necessary computation, exposing 3 ms of direct delay on that path. Halving a separate, fully exposed 10 ms calculation could recover 5 ms. Under concurrent demand the transfer might also occupy a link needed by other requests. Measure that queue before using the single-request calculation to rank capacity improvements.

## 6. Transfer Map

| Situation | Competing explanations | Small test and decision |
|---|---|---|
| Customer applications wait for review | Specialists are fully occupied, or completed checks sit until a twice-daily handoff. | Release checks more often with the same reviewers. If the delay moves to the specialist queue, examine capacity. If total time falls, examine the release policy. |
| Orders wait for packing | Packing is slow, or one missing item delays otherwise complete orders. | Compare arrival of the last item with the start of packing. Test earlier picking for the late item and measure complete orders shipped per shift. |
| A report is slow to open | Reading the records is expensive, or each viewer repeats an identical calculation. | Vary the number of viewers while holding the records fixed. Count distinct inputs, repeated calculations, and time until a correct report appears. |

These are illustrative tests. Their predictions depend on keeping demand and quality comparable.

## 7. Failure Modes and Mitigations

| Failure mode | Early warning | Mitigation |
|---|---|---|
| Blaming the step where a wait is recorded | Most workers wait at a barrier and one arrives late. | Inspect the late worker’s preceding work and measure the exchange after everyone is ready. |
| Buying one improvement with another user’s time | Small requests finish sooner while long requests accumulate. | Track both populations, completed volume, and unfinished work. |
| Double-counting savings | Several component timers cover the same interval. | Mark overlap on a timeline and retest the combined change end to end. |
| Learning too much from one run | The predicted gain is similar to ordinary run-to-run variation. | Repeat matched comparisons within budget. Retain uncertainty if the effect remains unresolved. |
| Missing a necessary combination | A change removes duplicate work but introduces a costly handoff. | Measure both costs. Where justified, test the change together with a cheaper handoff and include the baseline as a control. |

## 8. Anti-Patterns

- Selecting a fix because its component is familiar or easy to benchmark.
- Treating a better aggregate score as proof of the contribution of every change in a bundle.
- Extending an investigation after a single clear cause, reversible fix, and end-to-end check already settle the decision.

## 9. Bold-Idea Prompts

- What is the cheapest observation that would make us abandon our favorite explanation?
- If this step became instantaneous tomorrow, who would still be waiting, and for what?
- What could we learn by moving some work to an idle participant, after paying the cost of the handoff?
- Fill in the prediction before the trial. “If [cause] explains the delay, changing [one condition] should move [observable]. Seeing [contrary result] would lead us to investigate [alternative]. We adopt the change if [outcome] improves while [constraint] still holds.”

## 10. Example Applications

### Worked example — OpenKernel serving

The challenge ran long, multi-turn coding conversations on one machine with eight H200 GPUs. For each of four load points, the judge compared throughput at stock SGLang’s per-user speed. The aggregate score was the geometric mean across the four comparisons. Submissions also had to preserve correctness and meet a time-to-first-token limit. The final prize order incorporated review with SGLang maintainers. [Serving rules](https://openkernelchallenge.dev/rules#serving) · [Score definitions and data](https://huggingface.co/datasets/paradigmxyz/muse-spark-open-kernel-challenge) · [Final standings](https://openkernelchallenge.dev/leaderboard)

**A first experiment with no knowledge of the winners.** Replay a conversation alone, then while another user submits a long prompt. Measure time to first token, gaps between output tokens, and total throughput. Suppose the first user’s output pauses. If the scheduler is making it wait behind the prompt, shortening prompt chunks should shorten pauses during prompt processing. If cached conversation history was evicted, the pauses should instead track transfers or recomputation. If one device was overloaded, its peers should reach the same handoff earlier. Each prediction points to a different intervention. With only a remote score and no timing trace, matched changes can narrow the candidates, though the underlying cause can remain unresolved.

**Our submission — 1.0609×.** Each token uses a subset of the model’s specialized networks, called experts. When an expert received few rows, the stock matrix operation still processed padded rows. We grouped populated rows in eights and folded a gating calculation into the projection, avoiding an intermediate write. That earned a 6.09% serving gain. In its later profile of the stock system, Paradigm found that all five original kernel workloads combined occupied roughly half of execution time. In a simple fixed-work calculation, removing that entire half gives about 2×. That bound explains why a much larger gain required looking beyond our chosen calculation. [Our submitted patch](https://github.com/paradigmxyz/muse-spark-open-kernel-challenge/pull/264) · [Organizer’s analysis](https://www.paradigm.xyz/writing/muse-spark-open-kernel-challenge-conclusion)

**What several leaders changed.** Stock’s full-attention layers needed an entire long prompt’s history, while its sliding-window layers needed only the recent portion for attention. For a 70,000-token prompt, Paradigm estimated about 273 MiB per GPU for full attention and 23 MiB for the active windows. Stock nevertheless reserved about 70% of the cache budget for sliding-window layers. Retuning allocation let more conversations stay resident. During initial prompt processing, several token-wise operations also ran redundantly on all eight GPUs. Teams divided that work by token and reduced the cost of exchanging the results. They combined adjacent GPU operations to avoid repeated launches and intermediate writes. These changes freed capacity, eliminated duplicate arithmetic, and reduced the movement of intermediate results. [Organizer’s technical account](https://www.paradigm.xyz/writing/muse-spark-open-kernel-challenge-conclusion)

| Reviewed prize place | Entrant | Published throughput score |
|---|---|---:|
| 1 | DongyunZou | 4.123× |
| 2 | ZhimaoL | 3.969× |
| 3 | LeshengJin | 4.071× |
| 4 | pjmullin3 | 4.494× |

**DongyunZou — lend capacity when demand becomes uneven.** Even after dividing the prompt, a particular batch could route too many tokens to experts on one GPU. Other GPUs would wait at the next handoff. This patch could copy a busy expert to a less occupied GPU for that batch. It also sent expert outputs directly to the GPU responsible for the token. Separately, it allowed an existing conversation to verify several proposed next tokens during a new prompt’s processing. Lending an expert spends bandwidth to recover idle capacity. Mixing prompt work with verification lets a short request advance while a longer one occupies the machine. [First-prize patch](https://github.com/paradigmxyz/muse-spark-open-kernel-challenge/pull/2)

**ZhimaoL — use different evidence on first turns and follow-ups.** For long first prompts, the patch split work across GPUs and staged cache write-backs in chunks, amortizing the overhead of many small transfers. On follow-ups, the user’s own conversation could contain code that was about to recur. The patch proposed a continuation from that history and let the full model check it. When a copied block verified in full, verification could extend to as many as 128 candidate rows per request. A long correct proposal saves model passes. A poor proposal still incurs verification cost. [Second-prize patch](https://github.com/paradigmxyz/muse-spark-open-kernel-challenge/pull/4)

**LeshengJin — pay once for a layout that repeated work can reuse.** The patch reorganized expert weights at model load and used separate calculation paths for small generation batches and large prompt batches. It freed old sliding-window entries, with the authors reporting room for about twice as many cached tokens. It also allowed active conversations to verify draft tokens while a new prompt was being processed. Loading became more involved, but subsequent requests could reuse the layout, keep more history resident, and spend less time waiting. [Third-prize patch](https://github.com/paradigmxyz/muse-spark-open-kernel-challenge/pull/3)

**pjmullin3 — predict contention before a queue forms.** The router’s weights offer a clue about which experts tend to activate together. The patch placed correlated experts on different GPUs at load time, then used observed routing counts to place additional expert copies. DongyunZou could react to a busy batch. Using the weights let pjmullin3 prevent some imbalance before the first request. The complete patch earned the highest raw score, including 5.40× and 3.97× at the one-user and 32-user reference speeds respectively. [Highest-scoring patch](https://github.com/paradigmxyz/muse-spark-open-kernel-challenge/pull/1) · [Award review](https://openkernelchallenge.dev/updates#2026-12-07-1100)

The published runs measure the complete patches. The patch descriptions support the mechanisms above. Assigning a share of the 4× gain to any one change would require a comparison with that change removed under the same workload. The internal OpenKernel submission record is task `01a1effe-7d45-7e41-9e08-ad91cfe07468`.

## 11. Summary

When two causes produce the same symptom, an experiment is valuable if its outcomes lead to different decisions. Estimate how much each remedy could recover, write down the observation that would change your mind, and measure at the point where someone receives the result. A queue that moves downstream reveals the next place to investigate. A shorter end-to-end wait at the required quality supports adopting the change.
