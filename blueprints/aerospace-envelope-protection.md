# Flight Envelope Protection

> A blueprint for designing systems that prevent operators from exceeding structural or operational limits — even under maximum control input — by embedding hard and soft boundaries directly into the control layer, with explicit degradation modes when the system can no longer trust its own sensors.

---

## 1. Context Path Trigger

Use this blueprint when you want to make a model think like a fly-by-wire flight control systems engineer who designs limits that the operator cannot override, alongside degradation modes for when the limiting system itself becomes unreliable.

Trigger phrases:

- `what is the hard limit the operator cannot exceed?`
- `prevent the user from hurting themselves, even at full input`
- `what happens when we can no longer trust our own sensors?`
- `hard envelope vs. soft envelope — which philosophy fits?`
- `design the reversionary mode`

Recommended prompt seed:

```text
Use the aerospace envelope protection blueprint as a thinking lens. Identify the critical parameters in this system (the equivalents of airspeed, angle of attack, load factor, bank angle). For each parameter, define the safe operating envelope, the protection mechanism (hard limit vs. soft warning), and the degradation mode if the sensor that monitors that parameter fails. Then analyze: does the protection system itself have a single point of failure?
```

---

## 2. Problem Shape

Any system where an operator (human or automated) has direct control over actions that can cause irreversible damage faces three tensions:

1. **Authority vs. protection** — The operator needs full control to handle unexpected situations, but full control also permits actions that exceed structural or operational limits. The default answer is to warn the operator (pop-up dialogs, yellow indicators). Warnings are ignored under stress, time pressure, or cognitive overload — precisely when limits are most likely to be exceeded.

2. **Sensor trust vs. protection availability** — Envelope protection depends on accurate sensor data (airspeed, angle of attack, altitude). If a sensor fails or provides erroneous data, the protection system can either continue protecting based on bad data (dangerous — it may force the aircraft into an unsafe state) or disengage (leaving the operator without protection). Neither option is safe in isolation.

3. **Simplicity of override vs. catastrophic misuse** — If the operator can easily override the protection, they will do so in non-emergency situations (convenience, efficiency). If the operator cannot override at all, they are helpless when the protection system itself malfunctions. The MCAS case study on the Boeing 737 MAX demonstrated the catastrophic consequence of a protection system that was difficult to identify, difficult to override, and based on a single sensor with no redundancy.

The default answer in software systems is input validation and rate limiting. These are necessary but insufficient: they do not address what happens when the validation system itself receives bad inputs, they do not define degradation modes, and they do not distinguish between hard limits (system prevents exceedance) and soft limits (system warns but allows).

---

## 3. Source Domain

- **Industry/domain:** Fly-by-wire (FBW) flight control systems — commercial aviation (Airbus A320 family normal law, Boeing 777 P-limiter), military aviation (F-16 FLCS, F-22 vehicle management system), spacecraft safe-mode triggers (ISS, Mars rovers).
- **Typical environment:** The pilot's control inputs are interpreted by a flight control computer that can modify, limit, or override those inputs before they reach the control surfaces. The computer has authority to prevent the pilot from exceeding aerodynamic or structural limits. Sensors (pitot tubes, angle-of-attack vanes, inertial reference units) provide the data the computer needs to determine where the aircraft is relative to its limits.
- **Stakes:** Loss of life (all souls on board), loss of vehicle ($100M–$400M aircraft). Two 737 MAX crashes (Lion Air Flight 610, October 2018; Ethiopian Airlines Flight 302, March 2019, both investigated by KNKT, EAIB, and NTSB/JATR) killed 346 people due to a flawed envelope protection system — demonstrating that a poorly designed protection mechanism is more dangerous than no protection at all.
- **Why the domain developed this practice:** The introduction of fly-by-wire in the 1970s–1980s created the opportunity to mediate between pilot input and control surface output. Airbus, beginning with the A320 (first flight 1987), chose a "hard protection" philosophy: the flight control computer prevents the pilot from exceeding limits regardless of control input. Boeing, beginning with the 777 (first flight 1994), chose a "soft protection" philosophy: the control system provides increasing resistance and alerts as limits are approached, but the pilot retains ultimate authority to override. Both philosophies have strengths and failure modes. The 737 MAX MCAS represented a third, unintended philosophy: a protection system that the pilot could not easily identify or override, creating a single-point-of-failure in a flight-critical system.

---

## 4. Core Principles

1. **Hard Envelope vs. Soft Envelope** — In a hard-envelope system (Airbus philosophy), the flight control computer imposes absolute limits: the pilot can pull the stick fully aft, but the computer will limit the angle of attack to a value below the aerodynamic stall angle. The pilot cannot stall the aircraft in normal law. In a soft-envelope system (Boeing philosophy), the control system provides tactile feedback (increasing stick force), aural warnings, and stick shaker activation as limits are approached, but the pilot can push through. The choice between philosophies depends on the domain: hard envelopes are appropriate when exceeding the limit is always catastrophic and the protection system is highly reliable; soft envelopes are appropriate when the operator may need to exceed normal limits in emergency situations that the designer could not anticipate.

2. **Control Law Degradation** — The protection system operates in multiple modes with progressively reduced capability, triggered by sensor failures or system faults. Airbus A320 family control laws define three primary modes:
   - **Normal Law:** Full envelope protection — angle-of-attack limiting, load factor limiting (−1g to +2.5g), bank angle protection (automatic recovery beyond 33°), pitch attitude protection, overspeed/underspeed protection. The pilot flies with confidence that the computer will not permit structural or aerodynamic exceedance.
   - **Alternate Law:** Some protections available, others degraded or lost. Triggered by partial sensor failure or specific system faults. Load factor protection may revert to a simple limiter. Angle-of-attack protection may switch from direct alpha limiting to a low-speed stability function. The pilot is informed of exactly which protections remain.
   - **Direct Law:** Minimal or no protection. Control surface deflection is proportional to stick input with only basic gain scheduling. Triggered by multiple sensor failures or flight control computer faults. The pilot has full authority and full responsibility. This is the reversionary mode — the system defaults to maximum operator authority when it can no longer guarantee the quality of its own protection.

3. **Alpha Protection (Angle-of-Attack Limiting)** — The single most critical envelope protection. Exceeding the critical angle of attack causes aerodynamic stall — loss of lift, loss of control. In Normal Law, the Airbus system commands a maximum angle of attack (α-floor) regardless of pilot input. The pilot can pull the sidestick fully aft and the computer will limit the pitch-up command to maintain alpha below the stall threshold. This protection requires accurate angle-of-attack sensor data — when AoA data is unreliable, alpha protection is automatically lost and the system degrades to Alternate Law.

4. **Sensor Voting and Cross-Checking** — Envelope protection is only as reliable as the sensors it depends on. Critical parameters use multiple independent sensors with a voting or comparison logic:
   - **Voting (2-of-3 or 3-of-3):** Three independent sensors measure the same parameter. If one disagrees, it is voted out and the protection continues using the remaining two. If two disagree, the system cannot determine which is correct and degrades the associated protection.
   - **Cross-checking:** Sensors measuring different but physically related parameters are compared for consistency (e.g., indicated airspeed vs. ground speed + wind model). Inconsistency triggers a warning and potential degradation.
   - **Single-sensor failure mode (the MCAS anti-pattern):** If a protection system relies on a single sensor with no redundancy and no cross-check, a sensor failure directly causes a protection system malfunction. This is the root cause of the 737 MAX MCAS failures: the MCAS system relied on a single AoA vane, and when that vane provided erroneous data, MCAS repeatedly commanded nose-down trim based on a false stall indication.

5. **Reversionary Modes** — When the system can no longer trust its sensor inputs or its own control law integrity, it must revert to a mode that gives maximum authority to the operator while removing protections that could act on bad data. The hierarchy:
   - Normal (full protection, full sensor confidence)
   - Alternate (partial protection, degraded sensor suite)
   - Direct (no protection, direct operator control)
   - Mechanical Reversion (if applicable — physical cable backup, analog backup)
   
   Each transition is explicitly annunciated. The operator always knows which mode is active and why. Transitions toward less protection are automatic (triggered by sensor faults); transitions toward more protection require explicit conditions (all sensors recovered, self-test passed).

6. **Override Authority Design** — The operator must have a clearly defined, trained, and accessible method to override or disconnect the protection system in an emergency. This override must be:
   - **Discoverable:** The crew knows it exists before they need it (training, checklist, prominent placement).
   - **Accessible:** Can be executed within seconds, under stress, in turbulence, with partial information.
   - **Effective:** Disconnects the protection system completely and immediately.
   - **Non-ambiguous:** The crew knows with certainty that the protection is now off.
   
   The MCAS anti-pattern violated all four criteria: pilots were not trained on MCAS, the runaway stabilizer procedure (the override) was not immediately obvious as the correct response, MCAS could re-engage after being overridden, and there was no dedicated MCAS disconnect switch.

---

## 5. Operating Model

```
┌────────────────────────────────────────────────────────────────────────────┐
│                      ENVELOPE PROTECTION RUNTIME                           │
│                                                                            │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐                   │
│  │  AoA Sensor 1│   │  AoA Sensor 2│   │  AoA Sensor 3│                   │
│  └──────┬───────┘   └──────┬───────┘   └──────┬───────┘                   │
│         │                  │                  │                             │
│         └──────────────────┼──────────────────┘                            │
│                            ▼                                                │
│                  ┌──────────────────┐                                       │
│                  │  Sensor Voting / │                                       │
│                  │  Cross-Check     │                                       │
│                  │                  │                                       │
│                  │  3 agree → valid │                                       │
│                  │  2 agree → use 2,│                                       │
│                  │    flag 1 faulty │                                       │
│                  │  all disagree →  │                                       │
│                  │    DEGRADE       │                                       │
│                  └────────┬─────────┘                                       │
│                           │                                                 │
│              ┌────────────▼───────────┐                                     │
│              │   Mode Selection Logic  │                                    │
│              │                         │                                    │
│              │  Sensors OK → NORMAL    │                                    │
│              │  Partial  → ALTERNATE   │                                    │
│              │  Failed   → DIRECT      │                                    │
│              └────────────┬───────────┘                                     │
│                           │                                                 │
│         ┌─────────────────┼──────────────────┐                              │
│         ▼                 ▼                  ▼                              │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐                       │
│  │ NORMAL LAW  │  │ ALTERNATE    │  │ DIRECT LAW   │                       │
│  │             │  │ LAW          │  │              │                        │
│  │ α-limit     │  │ Load factor  │  │ No envelope  │                       │
│  │ g-limit     │  │ limit only   │  │ protection   │                       │
│  │ bank prot.  │  │              │  │              │                        │
│  │ speed prot. │  │ Degraded AoA │  │ Proportional │                       │
│  │ pitch prot. │  │ protection   │  │ stick-to-    │                        │
│  │             │  │              │  │ surface      │                       │
│  └──────┬──────┘  └──────┬───────┘  └──────┬───────┘                       │
│         │                │                 │                                │
│         └────────────────┼─────────────────┘                               │
│                          ▼                                                  │
│              ┌───────────────────┐                                          │
│              │  Operator Input   │                                          │
│              │  + Protected      │                                          │
│              │  Command Output   │                                          │
│              └─────────┬─────────┘                                          │
│                        │                                                    │
│              ┌─────────▼─────────┐                                          │
│              │  ANNUNCIATION     │                                          │
│              │  ─ Current mode   │                                          │
│              │  ─ Active limits  │                                          │
│              │  ─ Lost protections│                                         │
│              │  ─ Sensor status  │                                          │
│              └───────────────────┘                                          │
└────────────────────────────────────────────────────────────────────────────┘

OVERRIDE PROTOCOL:
┌─────────────────────────────────────────────────────────────┐
│  1. Operator identifies protection system malfunction       │
│  2. Operator activates override (dedicated switch/command)  │
│  3. System confirms override is active (annunciation)       │
│  4. All automated protections disconnected                  │
│  5. Operator has full direct authority                       │
│  6. Override does NOT re-engage automatically               │
│     (operator must explicitly restore protection)           │
└─────────────────────────────────────────────────────────────┘
```

### Actors and Roles

| Role | Responsibility |
|------|---------------|
| Envelope Protection System | Monitors parameters, enforces limits, manages mode transitions |
| Sensor Suite | Provides the data the protection system needs (AoA, airspeed, altitude, load factor) |
| Voter/Cross-Check Logic | Determines sensor validity, triggers degradation when sensors disagree |
| Mode Selection Logic | Selects the appropriate control law based on sensor availability and system health |
| Operator (Pilot / Human-in-the-Loop) | Provides control inputs within the current mode's authority; can override in emergency |
| Annunciation System | Informs the operator of current mode, active protections, and lost capabilities |
| Maintenance System | Records sensor faults and mode transitions for post-operation review |

### Metrics

| Metric | Definition | Interpretation |
|--------|-----------|----------------|
| Time in Normal Law | % of operation time spent in full-protection mode | Should be > 99.9% for a well-functioning system. Low percentages indicate chronic sensor issues. |
| Degradation event rate | Mode transitions per 1,000 operating hours | Increasing rate indicates sensor fleet aging or environmental exposure issues. |
| Sensor disagreement rate | Cross-check failures per operating hour | Leading indicator of sensor degradation before full failure. |
| Protection activation rate | How often the limiter actually engages (operator attempts to exceed envelope) | High rate may indicate operator training gaps or envelope set too conservatively. |
| Override usage rate | Operator overrides per 1,000 hours | Should be near zero. Any non-zero value requires incident investigation. |
| Time to override | Seconds from protection malfunction symptom to successful override | Must be achievable under high workload. > 10 seconds for a critical override is a design defect. |

---

## 6. Transfer Map

| Source-domain element | Abstract principle | Transfer target examples |
|----------------------|--------------------|-----------------------------|
| Hard envelope (system prevents exceedance regardless of operator input) | Certain parameters have absolute limits that no operator action can breach | **DeFi:** Smart contract enforced maximum borrow-to-value ratio — the contract rejects transactions that would exceed the limit, regardless of governance or admin key input. **API:** Hard rate limit enforced at the load balancer — the application cannot exceed it even if the rate limiting middleware crashes. **AI Agent:** Hard budget cap — the agent's execution environment refuses to approve spend beyond the cap, regardless of the agent's reasoning. |
| Soft envelope (system warns and resists but operator can override) | Parameters have limits that the operator is strongly discouraged from exceeding but can push through in emergencies | **Trading:** Position size warning with increasing friction — 80% of limit shows yellow, 95% shows red with confirmation dialog, 100% requires manager override. The trader can still act, but the system makes it progressively harder. **Cloud spend:** Soft budget alerts at 50%, 80%, 100% of quota. Hard stop at 120%. **Product:** Feature flag that warns operators of risky configuration but allows override with logged rationale. |
| Control law degradation (Normal → Alternate → Direct) | As system confidence in its own data decreases, protection reduces gracefully rather than failing abruptly | **Data Pipeline:** Full mode (validated, enriched, all quality checks) → Degraded mode (basic validation only, enrichment skipped, data flagged as partially validated) → Pass-through mode (raw data forwarded without processing, consumer warned). **Smart Contract Oracle:** Full mode (3 oracle sources agree) → Degraded mode (2 sources agree, 1 stale — use 2, flag) → Circuit breaker (0 or 1 sources — halt price-dependent operations). **Content Moderation:** Full mode (ML + human review) → Degraded mode (ML only, flagged for delayed human review) → Safe mode (block all new content until review capacity restored). |
| Sensor voting / cross-checking (multiple independent measurements of the same parameter) | Critical inputs use redundant, independent sources with comparison logic to detect erroneous data | **Oracle Design:** Use 3 price feeds (Chainlink, Pyth, TWAP). If 2 agree within tolerance, use median. If all 3 diverge, halt price-dependent operations. **Database Reads:** For critical financial reads, query both primary and replica; if results differ, alert and use primary. **ML Inference:** Run inference on two model versions; if predictions diverge beyond threshold, flag for human review. |
| The MCAS anti-pattern (single-sensor protection with inadequate override) | A protection system that relies on one sensor, acts autonomously, is difficult to identify, and is difficult to override is more dangerous than no protection | **Automated Trading:** A risk circuit breaker that reads from one market data feed, triggers automatically, cannot be easily identified by the trader as the cause of unexpected behavior, and re-arms after manual override — this is MCAS for finance. Fix: multiple feeds, clear annunciation, manual reset only. **AI Safety:** A guardrail that uses one classifier to detect harmful outputs, silently modifies the output, and provides no indication to the user that modification occurred — the user cannot calibrate their trust. Fix: transparent flagging, multiple classifiers, user override with logging. |
| Reversionary mode (when sensors fail, give maximum authority to the operator and remove automated protections) | When the system cannot trust its own inputs, it should defer to the operator rather than act on potentially wrong data | **Automated Deployment:** If the health check system itself is unhealthy (monitoring down), do NOT auto-rollback based on absence of health data. Instead: halt automated deployment, notify the operator, let the human decide. **Algorithmic Trading:** If the market data feed is stale or suspect, disable automated trading and switch to manual-only mode rather than trading on stale prices. **AI Agent:** If the agent's confidence model reports uncertainty above threshold, pause autonomous action and escalate to human decision-maker. |
| Override authority design (discoverable, accessible, effective, non-ambiguous) | The mechanism to disable automated protection must be trained, reachable under stress, immediately effective, and clearly confirmed | **SaaS Admin:** The "break glass" override for access control must be: documented in runbook, executable in < 60 seconds, immediately effective, and logged with operator identity and timestamp. **CI/CD:** The manual deploy override (skip failing tests in emergency) must be: a named command (not a hidden flag), require explicit confirmation, log who invoked it and why, and not auto-revert. **DeFi:** The emergency pause function must be: known to all multisig holders, executable in one transaction, immediately effective across all contract functions, and emit an event for monitoring. |

---

## 7. Failure Modes and Mitigations

| Failure mode | Early warning signal | Mitigation |
|--------------|----------------------|------------|
| Single-sensor dependency — protection relies on one input with no redundancy (MCAS failure pattern) | No sensor voting or cross-check exists for a critical parameter; the failure mode analysis shows "single sensor failure → protection malfunction → hazardous condition" | Mandate redundant, independent sensors for every parameter that feeds an envelope protection function. Cross-check sensors against physically related measurements. Never design a protection system that relies on a single input. |
| Uncommanded protection activation on good data — the protection fires when it shouldn't, restricting the operator unnecessarily | Operator reports being "fought by the system" during normal operations; high protection activation rate relative to baseline | Review envelope boundary settings — are they too conservative? Verify sensor calibration. Implement a "disagreement annunciation" that tells the operator when the protection system is actively limiting their input, so they can assess whether the limitation is appropriate. |
| Protection on bad data — the protection fires because a sensor is providing erroneous data, forcing the system toward the real limit rather than away from it | Sensor disagreements logged but not acted upon (cross-check warnings ignored); protection activation correlates with sensor fault codes | Sensor cross-checking must trigger mode degradation, not just a warning. If sensor A says the system is near the limit but sensors B and C disagree, the system should vote out sensor A and continue with B and C — not use A's data to limit the operator. |
| Override unavailable — the operator needs to disconnect the protection but cannot find, reach, or execute the override mechanism under stress | Operator training evaluations show poor override execution time; override procedure requires multiple non-obvious steps; override is undocumented | Dedicate a physical switch or prominent command for override. Train operators on override procedure regularly. Test override execution time under high-workload simulation. The override must be a single, decisive action. |
| Automatic re-engagement after override — operator disconnects protection, but the system re-arms itself, re-engaging the malfunctioning protection | Post-override, the system resumes the same erroneous behavior that triggered the override; operator must repeatedly override | Override must latch OFF until the operator explicitly restores protection. Automatic re-engagement is acceptable ONLY after the triggering fault is cleared AND the operator confirms restoration. The MCAS system's automatic re-engagement after trim-wheel override was a direct contributor to the 737 MAX accidents. |
| Silent degradation — the system transitions to a lower protection mode without adequately informing the operator | Operator actions are inconsistent with the current mode (e.g., attempting a maneuver that requires Normal Law protections while in Alternate Law); post-incident analysis reveals operator was unaware of mode | Mode transitions must produce: visual annunciation (current mode displayed prominently), aural alert (distinct sound per mode transition), and tactile feedback if applicable. The annunciation must persist, not just flash momentarily. |

---

## 8. Anti-Patterns

Do **not** use this blueprint when:

- **The operator is the expert and the system is the novice.** In early-stage systems where the designer cannot yet define the correct envelope boundaries, hard limits prevent the operator from exploring the actual operating space. Use soft limits and telemetry to learn the envelope before enforcing it.
- **The system has no safety-critical parameters.** If there is no parameter whose exceedance causes irreversible damage, envelope protection adds complexity without benefit. Not every system needs a "stall limiter."
- **Override is impossible by design.** Smart contracts, once deployed, cannot be overridden in real-time (absent a pause function). If the system has no mechanism for operator override, the hard-envelope philosophy is the only option — but the designer must accept that a miscalibrated limit or bad sensor data cannot be corrected in operation.
- **The operating environment is fully known and deterministic.** Envelope protection is most valuable when the operator faces surprise, stress, and incomplete information. In a fully deterministic system with complete observability, input validation is sufficient.

Common bad implementations:

- **Warning-only protection for catastrophic parameters** — If exceeding the limit causes irreversible damage, a pop-up dialog is not protection. The user will click "OK" under time pressure. Use hard enforcement for irreversible consequences and soft warnings for recoverable consequences.
- **Protection without annunciation** — The system silently limits the operator's input. The operator does not know why their commands are having reduced effect. This creates confusion, distrust, and workarounds. Every time the protection engages, the operator must know.
- **Single-sensor protection without override (MCAS pattern)** — The most dangerous anti-pattern in this domain. A protection system that acts on one sensor, acts autonomously, and cannot be easily overridden will eventually encounter a sensor failure and drive the system into the danger it was designed to prevent.
- **Envelope set by committee with no empirical validation** — Protection limits defined in a conference room without flight test, load test, or simulation data. The limits are either too conservative (operators learn to ignore or work around them) or too permissive (they don't protect when needed). Limits must be empirically validated.
- **All-or-nothing degradation** — The system is either in full protection or no protection, with nothing in between. This forces a cliff-edge transition from "fully protected" to "fully exposed." Graduated degradation modes preserve the most critical protections even as lesser protections are shed.

---

## 9. Bold-Idea Prompts

```text
Identify the critical parameters in our system — the equivalents of angle of attack, airspeed, and load factor. For each: what is the safe operating envelope, what happens if it is exceeded, and do we use hard enforcement or soft warnings? Is our choice appropriate for the severity of exceedance?
```

```text
Design the control law degradation for our system. What are the protection modes (Normal, Alternate, Direct)? For each mode: what protections are active, what triggers the transition to a lower mode, and how is the operator informed? What is our "Direct Law" — the minimum safe state when we cannot trust our own monitoring?
```

```text
Run the MCAS test on our automated safety systems. For each: does it rely on a single sensor or data source? Does it act autonomously? Can the operator identify when it is active? Can the operator override it in under 10 seconds? Does it re-engage after override? If any answer is "yes" for the first two and "no" for the last three, we have an MCAS-class vulnerability.
```

```text
Apply sensor voting to our most critical data inputs. What would it look like to have three independent sources for our most important parameter? What is the voting logic when they disagree? What do we do when all three diverge — halt, degrade, or use a default?
```

```text
Design the "break glass" override for our most critical automated protection. It must be: discoverable (documented and trained), accessible (executable in < 60 seconds under stress), effective (immediately disables the protection), and non-ambiguous (the operator knows with certainty that the protection is now off). Does our current override meet all four criteria?
```

---

## 10. Example Applications

1. **DeFi Circuit Breaker Design** — A lending protocol applies the hard/soft envelope pattern to its liquidation parameters: the smart contract enforces a hard ceiling on borrow-to-value ratio (hard envelope — contract rejects transactions that would exceed it, no override possible on-chain). A separate off-chain monitoring layer provides soft warnings at 70% and 85% of the liquidation threshold (soft envelope — notifications, UI warnings, suggested actions). Oracle degradation follows control law logic: Normal mode (3 oracle feeds agree within tolerance — full protocol operation), Alternate mode (2 feeds agree, 1 stale — protocol operates with elevated monitoring and reduced maximum position size), Direct mode (< 2 feeds available — new borrows halted, existing positions monitored with last-known-good prices, liquidations paused until oracle recovery). The pause function (emergency override) requires 3-of-5 multisig, is documented in the protocol's emergency procedures, and emits an on-chain event consumed by all monitoring dashboards.

2. **AI Agent Autonomy Controls** — An autonomous agent framework applies envelope protection to agent actions: Normal mode (agent can read, query, compute, write within its authorized scope — all actions within envelope), Alternate mode (agent's confidence score drops below threshold — agent can still read and compute but write actions require human approval), Direct mode (anomaly detector flags unexpected behavior pattern — agent is suspended, all pending actions queued for human review). The "sensor" is the agent's own confidence calibration model and an independent anomaly detector (dissimilar redundancy — different model architecture, trained on different data). If both monitoring systems disagree on whether the agent's behavior is normal, the system degrades to Alternate (more restrictive) rather than continuing in Normal. Override: the human supervisor can restore full autonomy via an explicit command that is logged with rationale and cannot auto-escalate.

3. **Automated Trading Risk System** — A proprietary trading desk applies the full envelope protection architecture: hard limits on position size, daily P&L loss, and order rate are enforced at the exchange gateway level (hard envelope — the gateway rejects orders that would breach limits regardless of the trading algorithm's intent). Soft limits on sector concentration and correlation exposure are enforced by the risk engine with increasing friction (warnings → confirmation required → desk head override required). Market data degradation follows control law logic: Normal (all feeds active and consistent) → Alternate (one feed stale — switch to backup, reduce maximum order size) → Direct (all feeds unreliable — cancel all open orders, flatten to manual-only mode). The kill switch (override) is a physical button on the desk head's terminal that immediately cancels all open orders and disables automated trading. It is tested weekly.

4. **Cloud Infrastructure Cost Controls** — A platform team applies envelope protection to cloud spend: hard budget cap enforced by the cloud provider's billing API (hard envelope — provisioning API returns errors beyond the cap). Soft alerts at 50%, 80%, and 100% of the monthly budget with escalating notification channels (email → Slack → PagerDuty). Degradation modes: Normal (all services provisioned as requested) → Alternate (non-production environments auto-scaled to minimum, new provisioning requires team lead approval) → Direct (all non-essential services shut down, only production minimum maintained). The "sensor" is the billing API's reported spend — if the billing API itself is delayed (sensor failure), the system assumes worst-case spend and moves to Alternate mode rather than continuing to provision without cost visibility.

---

## 11. Summary

Flight envelope protection embeds operational limits directly into the control layer, distinguishing between hard boundaries (the system prevents exceedance regardless of operator input) and soft boundaries (the system warns and resists but the operator retains override authority). The system degrades gracefully as sensor confidence decreases — shedding protections that depend on unreliable data while preserving those it can still trust — and always informs the operator of the current mode, active protections, and lost capabilities. The MCAS failure demonstrates the critical anti-pattern: a protection system that relies on a single sensor, acts autonomously, is not annunciated to the operator, and is difficult to override will eventually malfunction and cause the very outcome it was designed to prevent. The transferable insight is not "add limits" — it is "define the hierarchy of limits, design the degradation modes for when you cannot trust your own monitoring, and ensure the operator can always identify, understand, and override the protection system."
