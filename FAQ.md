# FAQ

**Author:** Ciprian Ștefan Pleșca

### Is EMP protection only relevant for military applications?

No. While militaries have the most mature standards (MIL-STD-188-125, MIL-STD-461), the same physics threatens civilian infrastructure — power grids, hospitals, data centers, telecommunications. Geomagnetic EMP in particular is a purely natural hazard that affects everyone equally, regardless of military relevance.

### How likely is a large-scale EMP event?

Nuclear HEMP requires a nuclear detonation and is therefore tied to broader geopolitical risk assessment, which is outside the scope of this wiki. Geomagnetic EMP, by contrast, is a recurring, naturally occurring phenomenon — solar cycles produce disturbances of varying intensity on a roughly 11-year cycle, and large events (comparable in scale to the 1859 Carrington Event) are considered low-probability but non-negligible over multi-decade timescales, which is why grid operators actively monitor space weather.

### Can a home Faraday cage fully protect my electronics?

A well-built enclosure can provide meaningful attenuation, but "full protection" depends entirely on construction quality — continuity of the conductive surface, proper sealing of every seam and penetration, and adequate thickness for the frequencies of concern (see the shielding effectiveness formula in [Physics and Waveforms](Physics-and-Waveforms)). A cage with unsealed gaps or unfiltered cable penetrations can perform far below its theoretical rating.

### Does unplugging equipment protect it?

Partially. Removing a device from the power grid or long cable runs removes the largest coupling path (back-door coupling through long conductors), which helps significantly against E3/geomagnetic effects in particular. It does not protect against direct radiative coupling (front-door, or back-door via short internal loops) for the fast E1-type component, which is why unplugging alone is not equivalent to proper shielding.

### Why does this project focus on detection rather than just building better shielding?

Passive shielding and active detection solve different parts of the problem, described in [Shielding and Protection](Shielding-and-Protection). Passive shielding provides constant, always-on attenuation but is fixed once built. Active detection and response adds a layer that can isolate especially sensitive equipment, log the event, and support system-level response — useful where equipment cannot be fully enclosed, or as defense-in-depth alongside shielding.

### Is any of this information restricted or classified?

No. Everything in this wiki — the physics, the standardized test waveforms, the shielding formulas — is drawn from publicly published civilian and military standards used for equipment testing and immunity certification. None of it describes how to generate, direct, or weaponize an electromagnetic pulse.

### Where can I learn more?

Start with the standards listed in [Standards and References](Standards-and-References), and cross-reference with the implementation-specific documentation in the [EMP-Guardian repository](https://github.com/Ciprian-LocalPulse/EMP-Guardian)'s `docs/` folder.

Back to [Home](Home)
