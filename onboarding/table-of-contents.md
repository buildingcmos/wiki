# Table of Contents

### Module 0: Onboarding

* [0.1 What a chip is, and why it works](/pages/CXrpciK2I0wpd2V3VRxk)
* [0.2 The fab at 10,000 feet](/pages/OtTzTw914JOtmIXrregd)
* [0.3 The whole process](/pages/LalIJlao949ltLQwJIBW)
* [0.4 How to use this guide ](/pages/MVNbiODJbh36F3namXwf)

### Module 1: Fabrication

* **1.1 Electricity refresher.** Voltage, current, resistance, capacitance, Ohm's law, RC time constants.
* **1.2 Atoms to crystals.** Atomic structure, bonding, crystal lattices, silicon's diamond cubic structure, Miller indices (why wafers are cut the way they are).
* **1.3 Energy bands.** Deep dive: from atomic orbitals to bands, band gap, why insulators, metals and semiconductors differ.
* **1.4 Carriers.** Electrons and holes, effective mass, density of states, Fermi-Dirac statistics, the Fermi level, intrinsic carrier concentration.
* **1.5 Doping.** N-type and P-type, donors and acceptors, ionization, majority and minority carriers, the mass-action law, how the Fermi level moves.
* **1.6 Carrier transport.** Drift, diffusion, mobility, scattering, resistivity vs. doping, the Einstein relation.
* **1.7 Generation and recombination.** Lifetime, SRH, why contamination ruins devices (and why our open-air furnace matters).

### Module 2: Theory

* **2.1 The PN junction.** Depletion region, built-in potential, forward and reverse bias, the diode equation, breakdown. (The junction is the "first junction" milestone.)
* **2.2 Metal-semiconductor contacts.** Schottky vs. ohmic contacts. Directly relevant to the solder, silver epoxy and aluminum contacts in our plan.
* **2.3 The MOS capacitor.** Accumulation, depletion, inversion, flat-band, threshold voltage, C-V curves. (Our stand-in for dopant profiling.)
* **2.4 The MOSFET.** Deep dive: gradual channel approximation, linear and saturation regions, I-V equations, transconductance, subthreshold behavior, on/off ratio.
* **2.5 Real-world non-idealities.** Oxide charge, interface traps, leakage, short-channel effects, why a hand-made transistor has high threshold and poor on/off ratio.
* **2.6 NMOS vs. PMOS vs. CMOS.** Logic gates, the inverter, why CMOS won, what CMU's results mean for our route.
* **2.7 Device-level thinking for circuits (optional).** Simple inverters and ring oscillators as test structures.

### Part 3: Materials and Cleanliness

* **3.1 Wafers.** How silicon is made (Czochralski), grades, orientation, doping, thickness, what we buy and why.
* **3.2 Thermal oxide (SiO₂).** Why it's special, the Deal-Grove model, dry vs. wet (steam) growth, thickness vs. time and temperature, interference colors as a thickness check.
* **3.3 Metals and other films.** Aluminum, copper, gold and silver epoxy. Resistivity, adhesion, electromigration, why aluminum.
* **3.4 Contamination and cleaning.** Particles, metals, organics, native oxide. RCA-type cleans, solvent cleans, why a clean process matters more than clever equipment.
* **3.5 Cleanroom behavior.** Gowning, handling, labeling, what to do and not do around wafers.

### Part 4: Process Steps (Physics and Practice)

* **4.1 Photolithography.** Photoresist chemistry (positive vs. negative), spin coating, soft bake, exposure, develop. Deep dive: diffraction, resolution limits, depth of focus, overlay and alignment.
* **4.2 Our stepper.** How a DLP-based projection stepper works: optics, the DMD, demagnification, stage motion, focus, field stitching, resolution and overlay measurement.
* **4.3 Etching.** Wet vs. dry, isotropic vs. anisotropic, selectivity, undercut. Deep dive: HF/BOE chemistry for oxide, and plasma/RIE physics for later.
* **4.4 Doping by diffusion.** Fick's laws, constant-source vs. limited-source diffusion, junction depth, sheet resistance, spin-on dopants. Why dose control is hard and what an implanter would fix.
* **4.5 Thin-film deposition.** Evaporation, sputtering, electroless plating, plus a primer on vacuum physics (mean free path, pump types, pressure ranges).
* **4.6 Thermal processing.** Tube furnace design and control, temperature profiles, ramp rates, annealing, forming gas.
* **4.7 Process integration.** Putting steps in order: the full NMOS flow, why each step precedes the next, self-aligned vs. metal-gate flows, and where each can go wrong.
* **4.8 Design and masks.** Layout basics, design rules, alignment marks, test structures, KLayout, how masks become stepper patterns.

### Part 5: Measurement and Characterization

* **5.1 Optical inspection.** Microscopy, color-based thickness estimation, defects.
* **5.2 Electrical measurement.** Four-point probe, I-V curves, C-V curves, transistor extraction (threshold, mobility, on/off), measurement error and uncertainty.
* **5.3 Using the probe station and Analog Discovery.** Probing technique, contact resistance, noise, grounding.
* **5.4 Statistics for fabs.** Yield, variation, designing experiments (DOE), when two runs actually differ, keeping a lab notebook that someone else can reproduce.
* **5.5 What we can't measure.** Thickness, profile and composition tools we don't have (ellipsometry, SIMS, AFM) and the workarounds.

### Part 6: Safety and Operations

* **6.1 Hazard overview.** Chemical, thermal, electrical, optical (UV and projector), pressure and vacuum.
* **6.2 HF safety.** Why it is uniquely dangerous, calcium gluconate, PPE, handling, waste, emergency response. A serious, mandatory section.
* **6.3 Other chemicals.** Solvents, developer, resist, dopants, acids and bases: SDS reading, storage, incompatibilities, disposal.
* **6.4 High-temperature and high-voltage equipment.** Furnace safety, power supplies, plasma systems.
* **6.5 Olin's rules and process.** Chemical Hygiene Plan, buddy system, training and certification, approvals, who to call.
* **6.6 Emergencies.** Spills, burns, exposures, fire, and a drill everyone has actually done.

### Part 7: Building the Tools

* **7.1 Engineering for a fab.** Precision mechanics, thermal expansion, vibration, and why tolerance matters.
* **7.2 Optics and imaging.** Lenses, aberrations, cameras, illumination, focus and metrology for the stepper.
* **7.3 Motion control.** Stepper motors and drivers, flexure stages, resolution vs. accuracy, backlash, closed-loop options.
* **7.4 Electronics and control.** Temperature controllers (PID), thermocouples, relays and SSRs, microcontrollers, data logging.
* **7.5 Vacuum systems.** Roughing and turbo pumps, gauges, seals, leak checking.
* **7.6 Working with the shop.** Design for manufacture, tolerances, drawings, and a build-test-document workflow.

### Part 8: Reading the Landscape

* **8.1 How to read a process paper or SOP.** What to trust, what to question.
* **8.2 Case studies.** CMU's NMOS process, Zeloof's garage fab, Toronto's hand-made transistor SOP, IIT Bombay's tool builds.
* **8.3 Beyond our fab.** Modern CMOS, FinFETs, EUV, ion implantation, ALD and CVD, what the gaps in our fab teach about industry.
* &#x38;**.4 Frontier topics (optional).** Compound semiconductors, power devices, MEMS, photonics, alternative approaches.

### Part 9: Capstone and Contribution

* **9.1 Reproducibility.** Writing an SOP someone else can run, keeping the gap log, making a BOM that stays honest.
* **9.2 Contributing back.** How to write for the Hacker Fab docs without repeating someone else's debugging.
* **9.3 Self-check.** A milestone-gated competency checklist and a short oral exam for each stage before the team can start buying.

#### Appendices

* **A. Math toolkit.** The calculus, differential equations and probability this guide uses, with a short refresher.
* **B. Glossary.** Every term, defined once.
* **C. Constants and quick reference.** Material properties, process conditions, unit conversions.
* **D. Reading list.** Textbooks and papers, ordered by level.
* **E. Problem sets with solutions**. Per part, built around our own process.

<br>
