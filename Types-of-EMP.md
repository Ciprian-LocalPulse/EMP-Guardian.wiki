# Types of EMP

**Author:** Ciprian Ștefan Pleșca

EMP events are classified by source. Each type has a different energy scale, spectral content, and geographic footprint — which is why a single, one-size-fits-all protection strategy does not exist. Classification matters because it determines what a protection system needs to detect and how fast it needs to react.

```mermaid
graph TD
    EMP[Electromagnetic Pulse] --> Nuclear[Nuclear HEMP]
    EMP --> Geomagnetic[Geomagnetic / Solar]
    EMP --> IEMI[Intentional EMI - Non-Nuclear]
    EMP --> Natural[Natural Transients]
    Natural --> Lightning[Lightning-Induced Pulse]
    Natural --> ESD[Electrostatic Discharge]
```

## 1. Nuclear EMP (HEMP — High-altitude Electromagnetic Pulse)

Produced by a nuclear detonation at high altitude (above roughly 30 km). The gamma radiation released interacts with the atmosphere and Earth's magnetic field, producing an extremely fast, high-amplitude electromagnetic transient that can affect an area spanning hundreds to thousands of kilometers.

HEMP is conventionally described as having **three distinct phases** — E1, E2, E3 — each with different physics, timing, and coupling mechanisms. This decomposition is public, standardized knowledge (see [Physics and Waveforms](Physics-and-Waveforms)) used specifically for **designing protection and immunity testing**, not for weapon design.

| Phase | Duration | Character | Primary risk |
|---|---|---|---|
| E1 | Nanoseconds | Very fast rise time, broadband | Damages semiconductors directly |
| E2 | Microseconds to milliseconds | Similar to lightning-induced transients | Compounds E1 damage; well-understood via existing lightning protection |
| E3 | Seconds to minutes | Slow, similar to geomagnetic storms | Saturates and damages large transformers |

## 2. Geomagnetic EMP (Solar / GMD — Geomagnetic Disturbance)

Caused by solar coronal mass ejections (CMEs) interacting with Earth's magnetosphere. The resulting geomagnetically induced currents (GICs) primarily threaten **long conductors** — power transmission lines, pipelines, undersea cables — because the induced voltage scales with conductor length.

Unlike HEMP, geomagnetic EMP:
- develops over minutes to hours, not nanoseconds,
- is a recurring, naturally occurring phenomenon (solar cycles),
- primarily threatens power grid transformers through slow, quasi-DC current injection.

## 3. Intentional Electromagnetic Interference (IEMI) — Non-Nuclear EMP

Man-made devices designed to generate a localized, high-power electromagnetic transient without a nuclear component (e.g., high-power microwave or pulsed-power sources). IEMI events are typically:
- much shorter range than HEMP (meters to hundreds of meters, depending on source power),
- higher in specific frequency bands rather than broadband like E1,
- a documented category in civilian and military standards (see [Standards and References](Standards-and-References)) precisely so that critical infrastructure can be tested for immunity against it.

> This wiki does not describe how IEMI sources are constructed. It only addresses detection and shielding — the defensive side of the equation.

## 4. Natural Transients (comparison baseline)

Everyday electromagnetic transients — lightning strikes and electrostatic discharge (ESD) — share the same underlying coupling physics as EMP, at a much smaller scale and localized range. They are useful as a **calibration reference**: any circuit that cannot survive ordinary ESD or nearby lightning-induced transients has no chance against a larger-scale EMP event. This is why EMP-hardening engineering typically starts from existing lightning/ESD protection practices and extends them.

## Comparative summary

| Type | Rise time | Spatial scale | Primary coupling |
|---|---|---|---|
| Nuclear HEMP (E1) | ~ns | Continental | Direct radiative coupling |
| Nuclear HEMP (E3) | seconds–minutes | Continental | Quasi-DC, transformer saturation |
| Geomagnetic | minutes–hours | Continental/regional | Long-conductor induced current |
| IEMI | ns–µs | Local (m–hundreds of m) | Direct radiative / conducted |
| Lightning | µs | Local | Direct strike / induced |
| ESD | ns | Contact-scale | Direct contact / induced |

Continue to [Physics and Waveforms](Physics-and-Waveforms) →
