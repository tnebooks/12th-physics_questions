---
name: classify-questions
description: >-
  Classify 12th Physics questions (English and/or Tamil) into the topic folders
  under questions/science/physics/. Use when the user asks to classify, tag,
  categorize, or organize extracted or existing physics questions by chapter or
  topic.
---

# Classify Questions by Topic

Classify physics questions (from `pdf-to-md` outputs, mark-wise files, or individual questions in English and Tamil) into the existing topic folders under `questions/science/physics/`.

## Topic Folders (`questions/science/physics/`)

Always classify into one of these 11 exact folder names (do not invent new folder names unless the user explicitly asks):

1. `electrostatics` — Electric charge, Coulomb's law, electric field, electric flux, Gauss's law, electric potential, equipotential surfaces, electric dipole, capacitors, capacitance, dielectric, Van de Graaff generator.
2. `current-electricity` — Electric current, drift velocity, Ohm's law, resistance, resistivity, carbon resistors, Kirchhoff's laws, Wheatstone bridge, meter bridge, potentiometer, cells/EMF/internal resistance, Joule's heating, Seebeck/Peltier/Thomson effects.
3. `magnetism-and-magnetic-effects-of-electric-current` — Earth's magnetism, magnetic dipole, bar magnet, Biot–Savart law, Ampere's circuital law, solenoid, toroid, Lorentz force, cyclotron, force on current-carrying conductor, moving coil galvanometer, ammeter/voltmeter conversion.
4. `electromagnetic-induction-and-alternating-current` — Magnetic flux, Faraday's laws, Lenz's law, motional EMF, eddy currents, self-induction, mutual induction, AC generator, transformer, RMS/peak values, LCR series/parallel circuits, resonance, power factor, LC oscillations.
5. `electromagnetic-waves` — Displacement current, Maxwell's equations, properties of EM waves, electromagnetic spectrum (radio, microwave, IR, visible, UV, X-rays, gamma rays), Fraunhofer lines, absorption/emission spectra.
6. `ray-optics` — Reflection, spherical mirrors, mirror formula, refraction, Snell's law, total internal reflection, optical fibers, prisms, dispersion, lenses, lens maker's formula, power of lens, microscopes, telescopes, Rayleigh scattering.
7. `wave-optics` — Wavefront, Huygens' principle, interference, Young's double-slit experiment (YDSE), diffraction, single-slit diffraction, grating, resolving power, polarization, Brewster's law, Malus's law, Polaroids, Nicol prism / calcite crystal.
8. `dual-nature-of-radiation-and-matter` — Electron emission (thermionic, field, photoelectric, secondary), photoelectric effect, Einstein's photoelectric equation, stopping potential, photocell, de Broglie wavelength, Davisson–Germer experiment, X-ray production and spectra.
9. `atomic-and-nuclear-physics` — Cathode rays, J.J. Thomson experiment, Millikan's oil drop, Rutherford/Bohr atom models, hydrogen spectrum, nuclear size/radius/density, mass defect, binding energy, nuclear fission/fusion, radioactivity (alpha, beta, gamma decay), half-life, carbon dating.
10. `electronics-and-communication` — Energy bands, intrinsic/extrinsic semiconductors, p-n junction diode, rectifiers, Zener diode, LED, photodiode, solar cell, BJT transistors, amplifiers, oscillators, logic gates (AND, OR, NOT, NAND, NOR, XOR), De Morgan's theorems, modulation (AM, FM, PM), antennas, range of communication, fiber optic/satellite/radar communication.
11. `recent-developments-in-physics` — Nanoscience and nanotechnology, nanomaterials, nanoparticles, robotics, medical physics (X-ray imaging, MRI, CT, ultrasound), smart materials (shape memory alloys / muscle wires), cosmology, Higgs boson / elementary particles, gravitational waves.

## Rules

1. **Use exact folder slugs:** Always use the exact kebab-case folder name listed above.
2. **Keep English and Tamil aligned:** When classifying bilingual pairs (e.g., from `pdf-to-md`), assign the exact same topic folder to corresponding English and Tamil questions.
3. **Primary topic for cross-topic questions:** If a question touches two topics, assign the primary topic where the core concept or formula is taught in 12th Physics, and optionally mention the secondary topic in a note.
4. **Flag uncertainty:** If a question's topic is ambiguous, give your best classification and list it under a short **Notes** section explaining why.
5. **Do not modify question text:** Keep question text verbatim when quoting or displaying classified questions.

## Output Format

Unless the user asks to write files directly into the topic folders, present the classification clearly in Markdown:

- **Summary table or grouped list** by mark section (`1 Mark`, `2 Mark`, `3 Mark`, `5 Mark`) or by topic folder, showing:
  - Question index / short snippet
  - Assigned topic folder (`questions/science/physics/<topic>`)
- **Topic counts** (how many questions fell into each topic).
- **Notes** (any cross-topic or ambiguous classifications).

If the user explicitly asks to save classified questions into `questions/science/physics/<topic>/`:
- **Do not create new files.** Fit each classified question into the closest matching **existing** `.md` / `_ta.md` file in that topic folder and append it (keeping English and Tamil aligned).
- Only create a new `<slug>.md` / `<slug>_ta.md` file if the topic folder has no existing files or the user explicitly asks for new files.
