# Directional Connection Lifecycle

> Keep receive progress, local write state, protocol framing, reuse permission, effect settlement and cleanup separate when a connection changes state.

## 1. Context Path Trigger

Use this blueprint for remote closes that leave pooled clients apparently connected, EOF after an apparently successful write, large requests that hang while small requests fail quickly, or cleanup that only runs for locally initiated closes.

Prompt seed: “Trace peer close through transport, reader, protocol operation, pool retirement and cleanup. Identify which observation authorizes each transition.”

## 2. Problem Shape

A connection is a full-duplex interaction with several owners. One boolean often blends “writer has not closed,” “peer can still send,” “a response is complete,” “a request may be retried,” and “the pool may hand out this object.” The states can diverge without an exception at the first write.

A small request can enter a buffer and fail later when reading its response. A larger request can block on write flow control. Neither observation proves whether the remote operation took effect. A fix must follow the state change into the protocol adapter, pool and cleanup consumers.

## 3. Source Domain

[Slack’s connection investigation](https://slack.engineering/were-all-just-looking-for-connection/) reports SQL EOF errors during its asyncio migration. Its test observed receive EOF while the writer still reported that it was not closing. Its instrumentation subsequently exposed defects in WebSocket state, pooled HTTP clients, reconnect handling, pool removal and Redis cleanup. The source reports these outcomes; they have not been reproduced in this workspace.

The directly cited [Python stream chapter](https://docs.python.org/3/library/asyncio-stream.html) defines receive EOF, buffered reads, writer flow control and close completion. The cited [POSIX shutdown page](https://man7.org/linux/man-pages/man3/shutdown.3p.html) distinguishes disabling receive, send and both directions, with an explicit warning that Linux behavior may differ. The currently captured Python chapter includes later-version changes and is not proof of parity with Slack’s historical runtime.

Research provenance: technical-blog-blueprints-20261018, continuation 84, frozen batch-nine position 211. The primary text, raw examples, available diagrams and both cited manual chapters were read. One inline image returned 404; embedded source links and other direct technical documents remain unfinished. No source example, credential, network service or production experiment was executed.

## 4. Core Principles

1. **Represent the observed direction.** A local writer state is not a peer receive-state oracle.
2. **Retain buffered protocol progress.** EOF and a complete response are different facts; a valid final frame may still need delivery before retirement.
3. **Authorize reuse at the protocol boundary.** An open transport alone does not establish clean framing or permit a new operation.
4. **Give cleanup one lifecycle owner.** Remote close, local close, cancellation, failed reconnect and exceptions must reach retirement and bounded cleanup.
5. **Preserve ambiguous effects.** Write acceptance or drain completion does not prove remote execution or commit. Reconcile non-idempotent effects at their authoritative owner before replay.
6. **Observe disagreement before replacing an abstraction.** Compare existing connection claims with transport/protocol evidence, then fix the owning adapter and its consumers.

## 5. Operating Model

Peer event or local action → directional observation → buffered protocol handling → operation disposition → retire or reuse → cleanup completion.

The connection adapter owns transport observations and lifecycle transitions. The protocol adapter owns framing and response completion. The pool owns checkout permission and removal. The operation owner decides whether an uncertain request can be retried. These may be roles within one existing component; this blueprint does not require new services.

| Fact | Direct evidence or owner | What it does not establish |
|---|---|---|
| Local write side is closing | Writer/transport close API | Peer EOF, response completion or remote commit |
| Receive EOF has been acknowledged | Reader API with its documented buffer semantics | Empty transport buffers at every layer |
| Buffered data completes a response | Protocol decoder and expected request/frame | Connection can accept another request |
| Writing may resume | Flow-control notification or drain | Remote application acceptance or execution |
| Operation succeeded | Protocol response plus the operation’s required effect oracle | Every other multiplexed stream succeeded |
| Connection may return to pool | Protocol-specific reuse predicate and current lifecycle generation | A separate cached “connected” flag is still correct |
| Cleanup is complete | Owner’s release/removal receipt | Outstanding business effects were rolled back |

In Python’s cited chapter, at_eof() requires both an empty reader buffer and a prior feed_eof(). A negative result is therefore insufficient to prove a live peer. is_closing() reports stream closure or closure in progress. drain() governs write-buffer watermarks; it can return immediately. close() followed by wait_closed() waits for underlying closure. Transfer these distinctions to the target runtime’s documented public API instead of copying private Python fields.

On receive termination, stop admitting new work when the protocol requires retirement, finish or fail the already admitted operation according to framing, remove the connection from reusable inventory, and converge on cleanup. Protocols that permit half-close must retain that capability deliberately. A WebSocket with unsolicited messages cannot reuse a SQL-specific rule that any unread data indicates corruption.

If reconnect fails, retain the original operation’s disposition and retire the failed connection. Bound cleanup time and preserve an explicit unresolved state if cleanup cannot be verified. A fallback can abort a transport only when the target runtime contract and task authority permit it; it cannot manufacture a successful business result.

Measure active versus reusable connections, disagreements by protocol and close initiator, pool removals, cleanup latency/failures, write-buffer stalls, incomplete frames, ambiguous operations and later effects. Bound metric labels; connection IDs belong in appropriately retained diagnostic traces rather than unbounded metric series.

Recovery is removal of the unsafe connection from reuse and reconciliation of its outstanding operation. Reconnection supplies a new transport; it does not settle the old operation. Keep retry policy with [Intent, Attempts and Observed Effects](14-intent-attempt-and-effect-reconciliation.md).

### Cancellation and object lifetime are separate facts

The exact [Envoy asynchronous HTTP-filter documentation file](https://github.com/envoyproxy/envoy/blob/main/source/docs/async_http_filters.md), captured at commit 102ffd252d0e55926d754e43a534d2c621f45c80, adds an asynchronous consumer boundary to connection retirement. Its complete 46-line source was read as data. The surrounding repository and the file’s cited examples were not inspected recursively.

The document distinguishes callback thread ownership, a callback racing with decodeHeaders, and destruction while work is in flight. Its AsyncClient example transfers completion to the original dispatcher. Cancellation may still leave an already queued callback, so deferred destruction must preserve the object until that callback can finish. The example also handles immediate completion: resuming decoding from inside decodeHeaders and then returning StopIteration would violate the intended state transition.

Its alternative weak-pointer pattern checks object lifetime before doing queued work. The text also mentions a cancellation flag; that does not by itself establish memory safety for an implementation that captures other dangling state. These are documented mechanisms and boundary conditions, not a locally verified Envoy implementation.

**Proposed transfer:** retirement must specify when new work stops, what already admitted callbacks may do, who owns their thread, and when resources can actually be destroyed. Keep “cancel requested,” “no future callback can be queued,” “queued callbacks settled” and “object released” distinct. Test immediate completion, queued completion during cancellation, disconnect before callback, failed reconnect and cleanup exceptions through the actual adapter and consumers. A closed socket alone cannot prove callback settlement or authorize replay of an uncertain remote operation.

Evidence: continuation 85 of technical-blog-blueprints-20261018, direct source from Spotify’s incident article. No filter callback, source example, private implementation field, service or production configuration was executed or changed. Other direct sources and historical-version parity remain open.


## 6. Transfer Map

| Source element | Transferable mechanism | Other applications |
|---|---|---|
| SQL writer remains open after receive EOF | Separate local resource state from remote progress | HTTP keep-alive pools, RPC channels |
| WebSocket unread-data exception | Define health in the protocol’s own framing model | Push feeds and subscriptions |
| Redis cleanup skipped on remote close | Close initiator must not bypass resource ownership | Worker leases and subscription registries |
| Larger RPC payload stalls on writes | Exercise both buffering and backpressure paths | Export pipelines and streaming uploads |
| Duplicated connected flag disagrees with reader | Derive admission from the owning state transition | Session reuse and worker availability |

The analogy to worker leases concerns owner-derived admission only. A lease timeout is not transport EOF and needs its own fencing and effect rules.

## 7. Failure Modes and Mitigations

| Failure mode | Early warning | Mitigation |
|---|---|---|
| Writer-open treated as connection health | EOF on first response read | Use directional observations plus protocol reuse rules |
| EOF discards a complete buffered result | Missing final response during graceful close | Decode the buffered final frame before retiring |
| Drain treated as acknowledgement | Duplicate writes after timeout | Preserve ambiguity and consult the effect owner |
| Peer close bypasses cleanup | Idle objects remain in pool or subscription registry | Converge every close initiator on one cleanup path |
| A SQL-specific check is copied to WebSockets | Valid pushes trigger disconnects | Specify framing and unsolicited-message behavior per adapter |
| Reconnect exception restores a stale flag | Failed connection is checked out again | Make failed reconnect terminal for that lifecycle generation |
| Fix hides a cleanup leak | Fewer exceptions but growing descriptors | Verify retirement, release and later pool behavior together |

## 8. Anti-Patterns

Do not add a second lifecycle service when an existing adapter can own the transitions. Do not force all protocols to close both directions immediately, use time since the last request as universal proof of health, or treat an error-free local write as settlement.

Avoid blind SQL replay after EOF. Avoid globally swallowing EOF or reconnect exceptions. Avoid testing only a locally initiated close, an empty payload, or a single successful replacement connection. A working health panel is insufficient evidence that the pool stopped lending the old connection.

## 9. Bold-Idea Prompts

- Which “connected” flags can be deleted and replaced by one owner-derived reuse decision?
- Which event makes a connection unusable before any business request notices it?
- Which cleanup path assumes that this process initiated the close?
- Where can a larger payload expose a state error that small requests conceal?
- Can the final buffered response remain deliverable while the transport is already retired?

## 10. Example Applications

1. **Database pool.** A proxy closes an idle connection. The adapter observes receive termination, preserves any complete response, excludes the old generation from checkout and completes cleanup. An unanswered mutation remains ambiguous until its effect owner resolves it.
2. **WebSocket subscription.** The adapter distinguishes valid unsolicited frames from stale request-response data. Remote close removes the subscription and pooled transport exactly once while the recovery owner tracks any missed application events.
3. **RPC export.** A bounded test compares small and backpressure-sized payloads under peer close, partial response, cancellation and failed reconnect. The expected outcome includes operation disposition, retirement and cleanup, not just absence of a hang.

A proposed isolated transfer experiment should pin the runtime and protocol, use a fixed connection/payload/concurrency limit and deadline, and test both close initiators. Cover EOF before a response, a complete response followed by EOF, a partial frame, writer backpressure, unsolicited valid data and reconnect failure. Fail if a retired generation returns to the pool, an ambiguous mutation is silently replayed, valid buffered output disappears, or cleanup exceeds its bound. No such local experiment has been run for this blueprint.

## 11. Summary

Connection health is a permission derived from directional transport evidence, protocol progress and resource ownership. Keep it separate from remote effect settlement, converge all termination paths on bounded cleanup, and verify the resulting operation and pool behavior before claiming a fix.
