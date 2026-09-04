# Effects on Electronics

**Author:** Ciprian Ștefan Pleșca

## Coupling mechanisms — how energy gets in

An EMP does not need a direct connection to damage a system. Energy couples into electronics through several distinct paths:

```mermaid
flowchart TD
    Source[EMP Field] --> Front[Front-door coupling]
    Source --> Back[Back-door coupling]
    Front --> Ant[Intentional antennas /<br/>RF receivers directly exposed]
    Back --> Cable[Long cables acting as<br/>unintentional antennas]
    Back --> PCB[PCB traces and<br/>internal loops]
    Back --> Ground[Ground loops and<br/>power distribution]
    Ant --> Damage[Component stress / failure]
    Cable --> Damage
    PCB --> Damage
    Ground --> Damage
```

- **Front-door coupling** — energy enters through a system's intended RF path (an antenna, a receiver front-end). Relevant mainly for communication equipment.
- **Back-door coupling** — energy enters through paths never designed to carry RF: power cables, signal cables, ground connections, or even PCB trace loops acting as unintentional antennas. This is the dominant coupling path for most infrastructure, and the harder one to defend against, because it affects equipment with no radio function at all.

## Failure modes

Induced transients cause two broad categories of failure:

| Category | Description | Recoverable? |
|---|---|---|
| **Upset** | Temporary malfunction — a logic state flips, a microcontroller resets, a memory bit corrupts | Usually yes, after power cycle or reset |
| **Damage** | Physical destruction — junction breakdown in a semiconductor, dielectric breakdown in a capacitor, burnt PCB trace | No — requires component replacement |

Semiconductors are disproportionately vulnerable because their functional structures operate at low voltages and small physical scales — a transient that would be harmless to a relay-based system can destroy a modern integrated circuit almost instantly.

## Why fast-rise-time transients are worse

From the induction equation covered in [Physics and Waveforms](Physics-and-Waveforms):

```
V(t) = − A · dB/dt
```

A pulse with a very fast rise time produces a very large `dB/dt`, which produces large induced voltages even in small loops (short cables, PCB traces) — loops that would be completely unaffected by a slower transient of the same peak amplitude. This is the central reason E1-type events (nanosecond rise time) are considered the most damaging phase of a nuclear HEMP event, despite E3 carrying more total energy over its longer duration.

## Real-world precedent (non-nuclear)

Two well-documented, non-EMP-weapon events illustrate the same physics at smaller scale:

- **1989 Quebec blackout** — a geomagnetic storm induced currents in Hydro-Québec's power grid, tripping protective relays and causing a province-wide blackout within about 90 seconds. This is a documented, real-world demonstration of E3-type / geomagnetic coupling into long conductors.
- **Routine lightning-induced damage** — utilities and telecom operators regularly report equipment damage from lightning-induced transients on long cable runs, even without a direct strike — a smaller-scale, everyday analog of back-door coupling.

## Which systems are most exposed

| System type | Exposure reason |
|---|---|
| Power transmission grids | Very long conductors, ideal for both E3 and geomagnetic coupling |
| Telecommunications infrastructure | Long cable runs, sensitive low-voltage electronics |
| SCADA / industrial control systems | Often legacy hardware, minimal EMC hardening |
| Data centers | Dense, high-value electronics, often with long structured cabling |
| Medical electronics | Direct impact on safety-critical function |
| Vehicles and aircraft (modern, electronics-heavy) | Networked electronic control units, often with long wiring harnesses |

Continue to [Shielding and Protection](Shielding-and-Protection) →
