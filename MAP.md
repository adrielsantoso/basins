# Quantum sensing: the map

Eleven Branches in three rings, joined by Feeds and Competes links. Approved on 24 November 2026; every link's reason was checked against its Sources that day. A Branch with no link is not wrong, only not yet sourced. Each Branch gets its own fact sheet in `study/<id>/` when it is studied. The first is `opms`.

## The Branches

| Ring | Id | Branch | What it is |
|---|---|---|---|
| Enablers | `lasers` | lasers | Narrow, stable light tuned to an atom's transitions, which pumps and reads the atoms in a sensor. |
| Enablers | `vapour-cells` | vapour cells | Small sealed glass cells holding an alkali metal vapour, the atoms an optical magnetometer reads. |
| Enablers | `nv-diamond` | NV diamond | Diamond grown or treated to hold nitrogen-vacancy centres, defects whose spin can be read with light. |
| Enablers | `shielding` | magnetic shielding | Rooms and enclosures that keep out the Earth's field and magnetic noise so weak fields can be measured. |
| Sensors | `opms` | optically pumped magnetometers | Magnetometers that measure a field through the spins of atoms in a vapour, pumped and read by light. |
| Sensors | `nv-magnetometers` | NV magnetometers | Magnetometers that measure a field through the spins of nitrogen-vacancy centres in diamond. |
| Sensors | `squids` | SQUIDs | Superconducting quantum interference devices: magnetometers cooled until a loop of wire superconducts. |
| Sensors | `atom-interferometers` | atom interferometers | Sensors that split and rejoin clouds of cold atoms to measure acceleration, rotation and gravity. |
| Applications | `meg` | MEG | Magnetoencephalography: mapping the brain's activity from the magnetic fields it makes. |
| Applications | `navigation` | navigation | Finding position without satellite signals, from motion, gravity or the Earth's magnetic field. |
| Applications | `mineral-exploration` | mineral exploration | Finding ore bodies underground from the small changes they make in magnetic and gravity fields. |

## Feeds links

| From | To | Why | Sources |
|---|---|---|---|
| lasers | OPMs | A laser tuned to the atoms' transition, such as 795 nm for rubidium-87, pumps the atoms into a state that feels the field, and a probe beam reads it. | Tierney 2019 |
| vapour cells | OPMs | The atoms an optically pumped magnetometer reads are a heated alkali vapour, rubidium or caesium, sealed in a small glass cell. | Tierney 2019 |
| magnetic shielding | OPMs | The most sensitive mode works only in fields below about 10 nT, so the sensors run in a magnetically shielded room, with coils that null what is left. | Tierney 2019 |
| NV diamond | NV magnetometers | The sensor is the diamond: how many nitrogen-vacancy centres it holds, and how long their spins keep their phase, set how sensitive it can be. | Barry 2020 |
| lasers | NV magnetometers | Green light, often a single 532 nm laser, sets the nitrogen-vacancy spins and reads them out through the light they give back. | Barry 2020 |
| lasers | atom interferometers | Lasers trap and cool the atoms, then laser pulses split each atom into two paths and bring the paths back together. | Vovrosh 2023 |
| SQUIDs | MEG | MEG has mostly been done with SQUIDs, superconducting sensors kept at cryogenic temperatures. | Tierney 2019 |
| OPMs | MEG | Optically pumped magnetometers need no cryogenic cooling, so they can sit within millimetres of the scalp in a wearable MEG system. | Tierney 2019 |
| OPMs | mineral exploration | Airborne surveys for critical minerals fly caesium vapour magnetometers, an optically pumped kind, to map the magnetic field of the ground below. | USGS Mojave 2024, Tierney 2019 |
| atom interferometers | mineral exploration | Portable atom gravimeters have run truck-borne gravity surveys of the rock below, and are expected to serve oil and mineral prospecting. | Vovrosh 2023 |
| atom interferometers | navigation | Atom-interferometer accelerometers drift less than classical ones but measure slowly, so they are being combined with them for inertial navigation, so far in simulation. | Wang 2021, Vovrosh 2023 |

## Competes links

| Between | Why | Sources |
|---|---|---|
| OPMs and SQUIDs | Both measure the brain's fields for MEG. SQUIDs are the established sensor; OPMs need no cooling, sit closer to the head, and gain three to five times the signal from the cortex. | Tierney 2019 |
| NV magnetometers and OPMs | Both read weak fields with light. NV sensors are small and solid, but today reach about 1 pT per root hertz, roughly a thousand times less sensitive than the best vapour-cell sensors. | Barry 2020 |

## Sources

All opened on 24 November 2026.

- **Tierney 2019.** Tierney et al., "Optically pumped magnetometers: from quantum origins to multi-channel magnetoencephalography", *NeuroImage* 199, 598 to 608 (2019). CC BY 4.0. https://pmc.ncbi.nlm.nih.gov/articles/PMC6988110/ · doi 10.1016/j.neuroimage.2019.05.063
- **Barry 2020.** Barry et al., "Sensitivity optimization for NV-diamond magnetometry", *Reviews of Modern Physics* 92, 015004 (2020), §I.A. https://arxiv.org/abs/1903.08176 · doi 10.1103/RevModPhys.92.015004
- **Vovrosh 2023.** Vovrosh, Dragomir, Stray and Boddice, "Advances in portable atom interferometry-based gravity sensing", *Sensors* 23, 7651 (2023), §2 and §3.4. CC BY 4.0. https://pmc.ncbi.nlm.nih.gov/articles/PMC10490657/ · doi 10.3390/s23177651
- **Wang 2021.** Wang et al., "Enhancing inertial navigation performance via fusion of classical and quantum accelerometers", arXiv:2103.09378 (2021). CC BY 4.0. https://arxiv.org/abs/2103.09378
- **USGS Mojave 2024.** Ball and MacQueen, "Airborne electromagnetic and magnetic survey of the western Mojave Desert, California, 2024", U.S. Geological Survey data release (2026). CC0 1.0. https://www.usgs.gov/data/airborne-electromagnetic-and-magnetic-survey-western-mojave-desert-california-2024 · doi 10.5066/P18JCA5M
