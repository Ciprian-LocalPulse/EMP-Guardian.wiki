# Standards and References

**Author:** Ciprian Ștefan Pleșca

This page lists the standards that define EMP-related testing, terminology, and protection requirements. These are the same standards referenced in `docs/compliance.md` of the main repository. They are listed here for orientation; consult the original published standards documents for authoritative, complete requirements — this page is a summary, not a substitute.

## Military standards (United States)

| Standard | Scope |
|---|---|
| **MIL-STD-188-125** | EMP protection requirements for fixed and transportable ground-based C4I facilities |
| **MIL-STD-461** | Electromagnetic interference/compatibility requirements for military equipment and subsystems |

## Civilian / international standards

| Standard | Scope |
|---|---|
| **IEC 61000-4-25** | Test methods for evaluating equipment immunity to HEMP |
| **IEC 61000-2-9** | Description of the HEMP environment — radiated disturbance (defines the standardized E1 waveform referenced in [Physics and Waveforms](Physics-and-Waveforms)) |
| **IEC 61000-4-2 / -4-4 / -4-5** | Immunity testing for ESD, fast transients (bursts), and surges respectively — the "everyday" analogs referenced in [Effects on Electronics](Effects-on-Electronics) |
| **EU Directive 2014/30/EU** | General electromagnetic compatibility requirements for equipment placed on the EU market |

## Space weather / geomagnetic references

| Source | Scope |
|---|---|
| **NOAA Space Weather Prediction Center** | Real-time monitoring and forecasting of geomagnetic storm activity |
| **NERC (North American Electric Reliability Corporation) GMD standards** | Grid operator requirements for geomagnetic disturbance risk management |

## Export control awareness (informational, not legal advice)

Certain physical components relevant to EMP protection or testing equipment (broadband sensors, high-speed switching devices) may fall under dual-use export control regimes depending on jurisdiction and destination — for example, the EU Dual-Use Regulation 2021/821, or ITAR/EAR in the United States. This is noted here for awareness only; consult qualified legal counsel for any institutional or cross-border activity.

## How these standards relate to this project

The EMP-Guardian repository's design targets (detection latency, shielding attenuation goals, waveform assumptions) are explicitly derived from — and should be validated against — the testing methodologies described in the standards above, rather than treated as independently verified values. This is stated plainly in the project's `MANIFESTO.md`.

Continue to [Glossary](Glossary) →
