# What is EMP?

**Author:** Ciprian Ștefan Pleșca

## Definition

An **electromagnetic pulse (EMP)** is a short burst of electromagnetic energy — an intense, transient electric and magnetic field — that can induce damaging voltages and currents in electrical and electronic systems. Unlike a continuous radio signal, an EMP is characterized by a very fast rise time and a broad frequency spectrum, which is precisely what makes it dangerous to unprotected electronics: it couples energy into circuits that were never designed to reject it.

An EMP is not a single phenomenon — it is a category. The same underlying physics (a rapidly changing electromagnetic field inducing currents in conductors) applies whether the source is:

- a nuclear detonation at high altitude,
- a geomagnetic storm driven by solar activity,
- a man-made non-nuclear device (intentional electromagnetic interference),
- or even everyday events like electrostatic discharge or a nearby lightning strike, at much smaller scale.

See [Types of EMP](Types-of-EMP) for a full breakdown of each category.

## Why it matters

Modern civilization runs on electronics that are, almost universally, not hardened against transient electromagnetic events. Power grids, communication networks, medical devices, financial systems, water treatment control systems, and transportation all depend on semiconductor electronics that can be damaged or upset by induced transients far smaller than what a large-scale EMP event would produce.

This creates a single point of systemic fragility: an event lasting microseconds to minutes can degrade infrastructure that normally takes years to build.

```mermaid
flowchart TD
    A[EMP Source] --> B[Radiated / Induced Field]
    B --> C[Coupling into Conductors]
    C --> D[Induced Voltage / Current]
    D --> E{Protection Present?}
    E -->|No| F[Component Damage or Upset]
    E -->|Yes| G[Energy Diverted / Attenuated]
    F --> H[System Failure]
    G --> I[System Continues Operating]
```

## Historical context

- **1962 — Starfish Prime:** a high-altitude nuclear test conducted by the United States over the Pacific Ocean. It produced electrical disturbances in Hawaii, roughly 1,400 km away, damaging street lighting and triggering circuit breakers — the first large-scale demonstration of EMP effects on infrastructure.
- **1859 — Carrington Event:** the largest recorded geomagnetic storm, which induced currents strong enough to disrupt the telegraph networks of the era — the only large-scale electrical infrastructure that existed at the time. A comparable event today, with power grids, transformers, and satellite systems in place, would have vastly larger consequences.
- **Ongoing — Solar cycle monitoring:** agencies such as NOAA's Space Weather Prediction Center continuously monitor solar activity, because geomagnetic EMP is not hypothetical — it is a recurring, naturally occurring phenomenon with a well-understood (if imperfectly predictable) frequency.

## The defensive framing

This wiki, and the [EMP-Guardian project](https://github.com/Ciprian-LocalPulse/EMP-Guardian) it accompanies, treats EMP purely as a **hazard to be mitigated** — comparable in spirit to how lightning protection, seismic engineering, or fire suppression are treated: a known physical risk, with well-understood mitigation principles, that responsible engineering should account for.

Continue to [Types of EMP](Types-of-EMP) →
