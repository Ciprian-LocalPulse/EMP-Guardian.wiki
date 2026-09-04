# Detection and Response

**Author:** Ciprian Ștefan Pleșca

This page explains, at a conceptual level, how an active EMP detection and response system — such as EMP-Guardian — works. For the implementation itself, see the [main repository](https://github.com/Ciprian-LocalPulse/EMP-Guardian).

## Why detection is hard

A detection system must distinguish a genuine fast transient from:

- ordinary industrial switching events,
- routine RF interference (radio transmitters, radar, cellular signals),
- minor electrostatic discharge,

...while still reacting within microseconds when a real event occurs. A naive fixed-voltage comparator triggers constantly on harmless events; a system tuned too conservatively misses real ones. This is a classic **detection theory** trade-off between false positive rate and false negative rate.

## The decision algorithm, conceptually

```mermaid
flowchart TD
    A[Sample sensor signal] --> B{Above amplitude<br/>threshold?}
    B -->|No| A
    B -->|Yes| C{Sustained for<br/>confirmation window?}
    C -->|No| A
    C -->|Yes| D{Rate of rise<br/>consistent with fast transient?}
    D -->|No| A
    D -->|Yes| E[Event confirmed]
    E --> F[Trigger protective response]
    F --> G[Latch state<br/>apply hysteresis]
    G --> H[Report event]
```

Three criteria, combined, reduce false positives dramatically compared to a single threshold check:

1. **Amplitude threshold** — the signal must exceed a minimum level.
2. **Confirmation window** — the signal must remain above threshold for a minimum duration, filtering out single-sample noise spikes.
3. **Hysteresis** — once triggered, the system uses a lower threshold to reset, preventing rapid oscillation between states near the threshold boundary.

## Latency budget

The total reaction time — from the physical onset of a transient to the protective action being fully engaged — is the single most important performance metric for an active detection system, because it directly determines how much of the fast E1-type transient reaches the protected equipment before mitigation engages.

```mermaid
gantt
    title Example Latency Budget (illustrative)
    dateFormat X
    axisFormat %sµs
    section Signal Path
    Conditioning circuit propagation : 0, 1
    ADC sampling : 1, 2
    Decision logic evaluation : 2, 4
    Actuator switching : 4, 8
```

Every stage in this chain is a candidate for optimization, and every implementation should measure its own real latency rather than assume a textbook value — this is precisely the kind of parameter that requires laboratory validation, not theoretical estimation alone.

## Fail-safe design principle

A detection and response system should default to the **protected state** if it loses power or suffers an internal fault — never to the unprotected state. This "fail-safe, not fail-open" principle is standard across safety-critical engineering (interlocks, industrial safety systems) and applies directly here: a detection system that silently fails into an unprotected state is worse than having no active protection at all, because it creates false confidence.

## Relationship to passive shielding

Active detection and response is explicitly a **supplementary layer**, not a substitute for passive shielding (see [Shielding and Protection](Shielding-and-Protection)). Passive shielding provides constant, always-on attenuation; active response provides an additional, fast-reacting layer for the specific window of time during which a transient is present. Relying on active response alone leaves equipment exposed during any period before the system engages.

Continue to [Standards and References](Standards-and-References) →
