# Optically pumped magnetometers: fact sheet

Study notes for the OPM Branch, made 29 Nov 2026. Its facts were first checked against their Sources on 25 Nov 2026. Every fact names its Source and where in it the fact is. **E** marks an Established fact, **C** a Contested claim or a projection.

**The thread is wearable MEG:** an OPM measuring the brain's field from the scalp. It is where the most sensitive OPMs are used, and it ties this Branch to its links on the map: lasers, vapour cells and shielding feed OPMs, OPMs feed MEG, and OPMs compete with SQUIDs.

## The questions

To think with as you read, not to answer on cue.

1. Why is the brain's field so hard to measure, and what did that force on MEG for decades?
2. How does light turn a vapour of atoms into a compass?
3. What sets how quiet a sensor can be?
4. Why must the most sensitive OPMs sit near zero field, and how is that field made?
5. How can a sensor that is noisier than a SQUID see more?
6. What can OPM-MEG do now that it could not before, and what can it still not do?

## Chunks

One sitting each, 20 to 30 minutes, in this order. Write the date in Done when a chunk is finished. If one runs past 30 minutes, stop and ask for it to be split.

### Core path

| # | Reading | Size | Look for | Done |
|---|---|---|---|---|
| 1 | ★ Tierney et al. 2019, §1 Introduction, §2.1 "A brief history" and §2.2 "In a nutshell". https://pmc.ncbi.nlm.nih.gov/articles/PMC6988110/ | about 1,500 words, no equations | The whole picture first: why OPMs matter for MEG, where they came from, and how one works in plain words. | |
| 2 | Boto et al. 2018, the Summary and the main text (stop at "Materials and Methods"). https://pmc.ncbi.nlm.nih.gov/articles/PMC6063354/ | about 1,600 words | The first wearable MEG: what having sensors on the head let a person do. Questions 1 and 6. | |
| 3 | Boto et al. 2018, Figures 1 to 4 and their captions | about 650 words, four figures | Slow looking: the old helmet against the new one, the results, the coils, the ball game. | |
| 4 | Budker and Romalis 2007, §I, then §II from its start up to and including the short paragraph on how sensitivity scales with atom number, magnetic moment and relaxation time (stop before the paragraph on wall relaxation and paraffin coatings). https://arxiv.org/html/physics/0611246v1 | about 1,300 words, Fig. 1, Eqs. 1 and 2 | How atoms and light measure a field, and the basic limit in Eq. 1. Questions 2 and 3. | |
| 5 | Budker and Romalis 2007, the rest of §II: from the paragraph on wall relaxation and paraffin coatings to the end of the section | about 1,200 words, Fig. 2 | Why buffer gas and wall coatings help, and how SERF escapes spin-exchange relaxation. Question 4. | |
| 6 | Tierney et al. 2019, the opening of §3 and §3.1 "Angular momentum" | about 500 words, 4 equations | Spin as angular momentum, and the gyromagnetic ratio: about 7 Hz per nT for rubidium-87. | |
| 7 | Tierney et al. 2019, §3.2 "Fine structure splitting and the D1/D2 transitions" and §3.3 "Hyperfine structure splitting" | about 500 words, 5 equations | Which atomic lines the laser is tuned to, and why the levels split. | |
| 8 | Tierney et al. 2019, §3.4 "Zeeman splitting and optical pumping" | about 900 words | How pumping lines the spins up, and what the field then does to them. Question 2. | |
| 9 | Tierney et al. 2019, §3.5 "Zero field and suppression of relaxation due to spin exchange" | about 900 words, 2 equations | Why zero field: the SERF regime from the sensor-builder's side. Question 4. | |
| 10 | Brookes et al. 2022, "Brain imaging via MEG". https://pmc.ncbi.nlm.nih.gov/articles/PMC10465236/ | one section; length not checked | The 100 fT problem, SQUIDs at 4 K, and why they sit centimetres from the head. Question 1. | |
| 11 | Brookes et al. 2022, "The technical advantages of OPMs" and Box 3 | one section and a box; length not checked | Closer is louder: four to five times the signal. Box 3: how little field a wearable sensor can bear. Question 5. | |
| 12 | Brookes et al. 2022, "Towards wearability", then Boto et al. 2018, Methods §1.4 "Field Nulling Coils" | one section, then about 480 words | From the Earth's 60 µT down to a fraction of a nanotesla: passive shielding, then coils. Question 4. | |
| 13 | Boto et al. 2018, Methods §1.1 "System overview" and §1.2 "OPM sensors" | about 900 words | Inside one sensor: cell, laser, heater, photodiode. | |
| 14 | Brookes et al. 2022, "Neuroscientific applications" | one section; length not checked | Children, epilepsy, and what wearability opens up. Question 6. | |
| 15 | Brookes et al. 2022, "Challenges" and "Outstanding questions" | one section and a box; length not checked | What is not solved: heat, metal near the head, walking, babies. Question 6. | |

The Brookes chunks (10, 11, 12, 14, 15) were sized by section name only. If one runs long, it is the first to split.

### Deep track

The maths of the signal, for after the Core path. Tierney et al. 2019, §4 and §5. Fewer words per chunk, because the equations carry the content.

| # | Reading | Size | Look for | Done |
|---|---|---|---|---|
| D1 | §4.1 "Magnetic fields and matter: a steady state solution", up to Eq. 17 | about 6 equations | Setting up the spin's equation of motion. | |
| D2 | §4.1, Eqs. 18 to 23 | about 6 equations | Solving it in the steady state. | |
| D3 | §4.1, Eqs. 24 to 29, to the end of the subsection | about 250 words, 6 equations | What the steady-state solution says the sensor reads. | |
| D4 | §4.2 "Magnetic fields and matter: in the presence of amplitude modulation" | about 450 words, 5 equations (Eqs. 30 to 34) | Why the field is modulated, and how that turns into a signal. | |
| D5 | §4.3 "Linearity of response" | about 430 words, 1 equation (Eq. 35) | Over what range the output is proportional to the field. | |
| D6 | §4.4 "Improving or compromising sensitivity" | about 480 words, 4 equations (Eqs. 36 to 39) | The trade-offs between bandwidth, sensor size and sensitivity. Question 3. | |
| D7 | §4.5 "A bound on cross-talk induced gain changes" | about 650 words, 6 equations (Eqs. 40 to 45) | How neighbouring sensors disturb each other, and the limit on it. | |
| D8 | §4.6 "The final signal equation" | about 330 words, 1 equation (Eq. 46) | The whole sensor in one equation. | |
| D9 | §5 "Discussion" | about 1,250 words, no equations | What the equations mean for building MEG arrays. | |

### Optional

| # | Reading | Size | Look for | Done |
|---|---|---|---|---|
| + | Budker and Romalis 2007, §III "Additional Characteristics of a Magnetometer" | about 1,100 words | What else matters besides sensitivity. | |
| + | Budker and Romalis 2007, §IV.A "Biological Magnetic Fields" and §IV.C "Measuring Magnetic Fields in Space" | about 580 words | Two uses side by side: brains and space. | |
| + | Budker and Romalis 2007, §IV.B, §IV.D, §IV.E and §V | about 1,400 words, Figs. 3 and 4 | Fundamental physics, NMR, cold atoms, and where the field was heading in 2007. | |
| + | Schofield et al. 2023, "Quantum enabled functional neuroimaging: the why and how of magnetoencephalography using optically pumped magnetometers", *Contemporary Physics*. https://pmc.ncbi.nlm.nih.gov/articles/PMC10923587/ | not opened yet; needs splitting into chunks first | A second, more recent walk through the same ground, written for physicists. | |

## Facts

Checked against their Sources on 25 Nov 2026. Grouped by the chunk they come from.

### From Tierney 2019 (chunks 6 and 9)

- **E** The precession frequency is proportional to the field, f = γB. For rubidium-87, γ is about 7 Hz per nT. *Tierney 2019, §3.1.* (Re-checked 29 Nov 2026.) So a 50 nT field gives about 350 Hz.
- **E** The most sensitive mode works only in fields below about 10 nT, so the sensors run in a magnetically shielded room, with coils that null what is left. *Tierney 2019,* as cited on the map (MAP.md, shielding feeds OPMs).

### From Boto 2018 (chunks 2, 3, 12 and 13)

- **E** In the first wearable MEG, a person nodded, stretched, drank and played a ball game, with head movements over ±10 cm, while the sensors moved with the head. *Boto 2018, Introduction and Methods §2.2.*
- **E** A 275-channel cryogenic MEG system weighs about 450 kg. *Boto 2018, Fig. 1.*
- **E** The first wearable system's coils took the room's static field from 22 nT to 0.44 nT. *Boto 2018, Fig. 3.*
- **E** One commercial sensor, used in that system, holds a 3 × 3 × 3 mm cell of rubidium-87 vapour heated to about 150 °C, a 795 nm laser on the D1 line, and a silicon photodiode. Its outside stays close to body temperature. *Boto 2018, Introduction and Methods §1.2.*

### From Budker and Romalis 2007 (chunks 4 and 5)

- **E** Light tuned to an atomic transition pumps the atoms' spins into one direction. In a field the spins precess at the Larmor frequency. That changes how the vapour absorbs and turns light, which a probe beam or a photodiode reads. *Budker and Romalis 2007, §I and Fig. 1.*
- **E** The atoms are alkali metals (rubidium, caesium or potassium) as a vapour in a glass cell. Buffer gas or wall coatings slow the loss of spin polarisation at the cell walls. *Budker and Romalis 2007, §II.*
- **E** The basic limit: the uncertainty in a field falls as 1/√(N τ T), with N atoms, coherence time τ and measuring time T. *Budker and Romalis 2007, Eq. 1.*
- **E** In the spin-exchange-relaxation-free (SERF) regime, frequent collisions between alkali atoms stop wiping out their spin. It works only in fields below about 10 nT, with a dense vapour of about 10¹⁴ atoms per cm³. *Budker and Romalis 2007, §II.* (Re-checked 29 Nov 2026.)
- **E** SERF magnetometers have shown better than 1 fT/√Hz. **C** Their fundamental limits are projected below 0.01 fT/√Hz. *Budker and Romalis 2007, §II, citing Kominis et al. 2003.*

### From Brookes 2022 (chunks 10, 11, 12, 14 and 15)

**Chunk 10, "Brain imaging via MEG"**
- **E** The brain's field at the scalp is about 100 fT.
- **E** So brain fields are measured inside a magnetically shielded room, and for decades with SQUIDs: sensors cooled to about 4 K in liquid helium, fixed in a helmet that keeps them about 2 cm or more from the scalp.
- **E** SQUID-MEG is costly to buy and maintain, and needs a steady supply of liquid helium or a reliquefier.

**Chunk 11, "The technical advantages of OPMs" and Box 3**
- **E** A sensor is about the size of a 2 × 4 Lego brick, with a noise floor of about 7 to 10 fT/√Hz, against about 2 to 5 fT/√Hz for SQUIDs.
- **E** The brain's field falls with the square of the distance, so moving sensors from about 2 cm to a few millimetres from the scalp raises the signal. (Also *Boto 2018, Introduction.*)
- **C** Simulations give four to five times the signal in many cortical areas, and about two times for deeper ones. **E** One measured response rose about twofold in signal to noise.
- **E** Box 3: a typical shielded room leaves about 10 to 70 nT. A wearable OPM needs under about 1.5 nT. One stops working if the field it sits in changes by more than about 3 nT, and even a head turn of about 4° in a 30 nT room can stop it.

**Chunk 12, "Towards wearability"**
- **E** The Earth's field is about 60 µT, more than a hundred million times the brain's.
- **E** Passive shielding takes the Earth's 60 µT to about 5 nT. Adding active nulling coils takes it to about 200 pT, a shielding factor of about 300,000.
- **E** QuSpin, of Louisville, Colorado, was the first to sell OPMs, in 2016. (Also *Boto 2018, Methods §1.1.*)

**Chunk 14, "Neuroscientific applications"**
- **E** Arrays have scanned a 2-year-old and a 5-year-old. Children with epilepsy aged 5 to 9 gave a significantly higher signal to noise than with SQUID-MEG.

**Chunk 15, "Challenges" and "Outstanding questions"**
- **E** OPMs need no cryogenics, but their heated cells warm the head. Aerogel insulates them today. **C** Future arrays may need active cooling.
- **E** Metal near the head, such as deep brain stimulators or dental braces, is an open problem for a sensor with so small a range.
- **E** Not yet done: walking, and babies under one, who cannot hold up a helmet's weight.
- **C** Triaxial sensors measure three directions and can calibrate out cross-talk between sensors. Helium-4 OPMs, which need no heating, are proposed.
- **E** Shielded rooms are still cumbersome and expensive. *("Outstanding questions".)*

### Other kinds of OPM

- **E** Earth-field caesium magnetometers, flown in airborne surveys for critical minerals, are another kind of OPM. *USGS Mojave 2024* (see MAP.md).

### Who and how big

Company figures are the company's own claims.

- QuSpin lists its current sensor head at 12.4 × 16.6 × 24.4 mm, typically 7 to 10 fT/√Hz from 3 to 100 Hz, with a range of ±5 nT. It lists a sensor at $10,000 for one to three, falling to $7,700 each for 16 to 32. *QuSpin, QZFM Gen-3 product page.*
- Cerca Magnetics, a University of Nottingham spin-out, sells OPM-MEG systems. It says there are about 150 traditional MEG scanners in operation, and that its system is offered for research and has no medical or regulatory approvals. *Cerca Magnetics, home page; Brookes 2022, "Declaration of interests".*
- FieldLine, of Boulder, Colorado, says its HEDscan takes up to 512 sensors. *FieldLine, home page.*
- **E** The first wearable MEG was funded by Wellcome, the UK Quantum Technology Hub for Sensors and Metrology (EPSRC), the Medical Research Council, and the US NIH through grants that developed QuSpin's sensors. *Boto 2018, Acknowledgements.*

## Worked numbers

Derived from the facts above, not stated by any Source. The source depth and the 100 fT anchor are assumptions.

- **Noise in a band.** A noise floor in fT/√Hz is a density. Over a bandwidth B the noise is the density times √B. So 10 fT/√Hz over 100 Hz is 100 fT, the same size as the brain's response. That is why MEG averages many trials.
- **Averaging.** Averaging N trials lowers random noise by √N, the same √N as in Budker and Romalis's Eq. 1.
- **Closer against quieter.** Take a source 10 mm below the scalp giving 100 fT at a SQUID's 20 mm. With signal² = (100 fT)² × (30 / (10 + standoff))⁴ and noise² = floor² × 64 Hz / trials, the fewest trials for a signal-to-noise ratio of 10 are:

  | Standoff | 7 fT/√Hz | 10 fT/√Hz | 15 fT/√Hz |
  |---|---|---|---|
  | 5 mm | 2 | 4 | 9 |
  | 10 mm | 7 | 13 | 29 |
  | 15 mm | 16 | 31 | 70 |
  | 20 mm | 32 | 64 | more than 100 |

  Close in, even the noisiest sensor wins. At a SQUID's distance, quiet is not enough. That is question 5.

## Detours

Things the readings assume, added when you name a term you met and did not know. None yet.

<!-- One block per term:
### Term
*Met in:* chunk N, §x · *Asked:* date

What it is, in two or three plain sentences.

*Why this reading needs it:* one sentence.
*One source:* a short, trusted introduction, actually opened.
-->

## Connections

- **On the map:** lasers, vapour cells and magnetic shielding feed OPMs. OPMs feed MEG and mineral exploration. OPMs compete with SQUIDs and with NV magnetometers. See MAP.md.
- **Next Branches:** chunks 10 to 12 are half of a `meg` and a `shielding` fact sheet already.
- **The Deep track** is where the physics turns into signal processing and estimation: noise, bandwidth, modulation and cross-talk.

## Not yet verified

- **Brookes 2022 chunk sizes.** Its PMC page showed a browser check on 29 Nov 2026, so its section lengths were not measured. Chunks 10, 11, 12, 14 and 15 may be longer than 30 minutes.
- **Facts carried, not re-opened.** Every fact above was checked against its Source on 25 Nov 2026. On 29 Nov only these were re-opened: Tierney §3.1 (γ ≈ 7 Hz/nT) and Budker and Romalis §II (SERF below about 10 nT, about 10¹⁴ cm⁻³, buffer gas and wall coatings).
- **Deep track boundaries.** The split of §4.1 at Eqs. 17 and 23 assumes §4 starts at Eq. 12, worked out from the equation counts in §3. Check when you reach D1.
- **The paragraph boundaries in chunks 4 and 5** come from a paragraph-by-paragraph outline of Budker and Romalis §II made on 29 Nov 2026.
- **Schofield et al. 2023** and **Kominis et al. 2003** have not been opened.
- **The quantum sensing market's size** (McKinsey Quantum Technology Monitor) has never been opened, so it is not here.

## Sources

1. Tierney et al., "Optically pumped magnetometers: from quantum origins to multi-channel magnetoencephalography", *NeuroImage* 199, 598 to 608 (2019). CC BY 4.0. https://pmc.ncbi.nlm.nih.gov/articles/PMC6988110/ · doi 10.1016/j.neuroimage.2019.05.063. Opened 24 and 25 Nov 2026; section outline and §3.1 re-opened 29 Nov 2026.
2. Boto et al., "Moving magnetoencephalography towards real-world applications with a wearable system", *Nature* 555, 657 to 661 (2018), author manuscript. https://pmc.ncbi.nlm.nih.gov/articles/PMC6063354/ · doi 10.1038/nature26147. Read 25 Nov 2026; section outline 29 Nov 2026. Cited only, not copied.
3. Budker and Romalis, "Optical magnetometry", *Nature Physics* 3, 227 to 234 (2007). https://arxiv.org/abs/physics/0611246 · doi 10.1038/nphys566. Read 25 Nov 2026 (arXiv text); §II re-opened 29 Nov 2026. Cited only, not copied.
4. Brookes et al., "Magnetoencephalography with optically pumped magnetometers (OPM-MEG): the next generation of functional neuroimaging", *Trends in Neurosciences* 45(8), 621 to 634 (2022). CC BY 4.0. https://pmc.ncbi.nlm.nih.gov/articles/PMC10465236/ · doi 10.1016/j.tins.2022.05.008. Read 25 Nov 2026.
5. U.S. Geological Survey, Ball and MacQueen, airborne survey of the western Mojave Desert, 2024 (data release, 2026). CC0. See MAP.md. Opened 24 Nov 2026.
6. QuSpin, QZFM Gen-3 product page. https://quspin.com/products-qzfm/ · Read 25 Nov 2026. A company's own claims.
7. Cerca Magnetics, home page. https://www.cercamagnetics.com/ · Read 25 Nov 2026. A company's own claims.
8. FieldLine, home page. https://fieldlineinc.com/ · Read 25 Nov 2026. A company's own claims.
