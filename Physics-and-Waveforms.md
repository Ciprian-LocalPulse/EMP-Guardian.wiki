# Physics and Waveforms

**Author:** Ciprian Ștefan Pleșca

This page covers the mathematical description of EMP transients as used in **civilian and military immunity testing standards** — the same models used to design and validate protection equipment (including EMP-Guardian). These waveform models are publicly standardized (see [Standards and References](Standards-and-References)) precisely so that equipment manufacturers can test immunity without needing access to an actual weapon or event.

## The double-exponential pulse model

The standard analytical model for a fast transient (used for the HEMP E1 waveform in IEC 61000-2-9 and MIL-STD-188-125) is the **double-exponential function**:

```
E(t) = E0 · k · ( e^(−α·t) − e^(−β·t) )
```

Where:

- `E(t)` — electric field strength at time *t*
- `E0` — peak field amplitude (a standardized reference value, e.g. 50 kV/m for the classic E1 test waveform)
- `k` — normalization constant so the peak of the function equals `E0`
- `α` — decay rate constant (controls the falling edge / pulse width)
- `β` — rise rate constant (controls the rising edge, β ≫ α for a fast front)
- `t` — time from pulse onset

This waveform has a **fast rise** (governed by β, typically sub-nanosecond to a few nanoseconds) and a **slower decay** (governed by α, typically hundreds of nanoseconds). It is the reference waveform used across the E1 phase of HEMP testing.

```mermaid
graph LR
    A["t = 0<br/>Onset"] --> B["Rise phase<br/>governed by β"]
    B --> C["Peak amplitude E0"]
    C --> D["Decay phase<br/>governed by α"]
    D --> E["t → ∞<br/>Field returns to zero"]
```

## The three HEMP phases as a time-domain sequence

```mermaid
gantt
    title HEMP Event Timeline (illustrative, log-scale durations)
    dateFormat X
    axisFormat %s
    section E1
    Fast transient (ns) : 0, 1
    section E2
    Intermediate (µs–ms) : 1, 3
    section E3
    Slow / quasi-DC (s–min) : 3, 10
```

*(Note: this Gantt chart uses arbitrary relative units to illustrate sequence and relative duration — E1, E2, and E3 differ by many orders of magnitude in real time and are not drawn to a linear scale.)*

## Spectral content

Because the E1 waveform has a very fast rise time, its energy is spread across a **very broad frequency band** — from below 1 MHz up to several hundred MHz or beyond, depending on the exact rise time. This is derived from the Fourier transform of the double-exponential pulse:

```
E(f) = E0 · k · [ 1/(α + j2πf) − 1/(β + j2πf) ]
```

The practical implication: a fast-rising-edge transient cannot be filtered out by narrowband techniques. Protection has to work across a wide spectrum — which is why shielding effectiveness (physical attenuation) matters more than frequency-selective filtering alone for the fastest EMP components.

## Skin depth and shielding physics

A conductor exposed to a time-varying field attenuates it as the field penetrates the material — the basis of shielding. The **skin depth** `δ` (the depth at which field strength falls to 1/e of its surface value) is:

```
δ = √( 2 / (ω·μ·σ) )
```

Where:

- `ω` — angular frequency of the field (`ω = 2πf`)
- `μ` — magnetic permeability of the shielding material
- `σ` — electrical conductivity of the shielding material

**Key insight:** skin depth decreases with increasing frequency. High-frequency components of an E1-type pulse are attenuated more easily by a thin conductive shield than low-frequency components — but low-frequency, slowly-varying fields (like E3 or geomagnetic events) require different mitigation (e.g., transformer neutral blocking), not just a thin copper shield.

## Shielding effectiveness

Total shielding effectiveness `SE` (in decibels) of an enclosure is typically expressed as the sum of three terms:

```
SE(dB) = A + R + B
```

Where:

- `A` — **absorption loss**, from the field losing energy as it passes through the conductive material:
  ```
  A(dB) = 8.686 · (t / δ)
  ```
  with `t` = shield thickness, `δ` = skin depth at the frequency of interest.

- `R` — **reflection loss**, from the impedance mismatch between free space and the shielding material.
- `B` — a correction term for **multiple internal reflections**, significant mainly for thin shields at low frequencies.

This is the formula referenced in `docs/hardware_specs.md` of the EMP-Guardian repository, where a target attenuation (e.g. > 80 dB) is stated as a design goal to be validated experimentally, not assumed.

## Induced voltage — the coupling equation

For any conductive loop (a cable run, a PCB trace loop, a sensor coil) exposed to a changing magnetic field, the induced voltage follows Faraday's law of induction:

```
V(t) = − dΦ/dt = − A · dB/dt
```

Where:

- `Φ` — magnetic flux through the loop
- `A` — loop area
- `B` — magnetic flux density
- `dB/dt` — rate of change of the field (this is why fast-rise-time pulses like E1 are disproportionately damaging — they maximize `dB/dt`)

This same equation is the operating principle behind the **Rogowski coil** sensor referenced in EMP-Guardian's hardware design (`hardware/bom.csv`) — the coil's output voltage is proportional to the rate of change of the current it encircles:

```
V_sensor(t) = − M · (dI/dt)
```

Where `M` is the mutual inductance between the coil and the conductor being monitored. This is precisely why a Rogowski coil is well suited as a *fast transient detector*: its output is naturally largest exactly when the threat (a fast-rising pulse) is most dangerous.

Continue to [Effects on Electronics](Effects-on-Electronics) →
