# Planck-Scale Photon Energy and the Generalized Uncertainty Principle

![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)
![pdfLaTeX](https://img.shields.io/badge/pdfLaTeX-1E3A8A?style=for-the-badge)
![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey?style=for-the-badge)

An independent **theoretical physics note** (not peer-reviewed) on what happens when a photon's wavelength reaches the **Planck length**, and on the **Generalized Uncertainty Principle (GUP)** that follows from it.

A single photon with wavelength $\lambda = l_P$ carries an energy $E = 2\pi E_P \approx 1.229 \times 10^{10}\,\mathrm{J}$, about $12.29\,\mathrm{GJ}$ in one quantum of light. Its equivalent mass corresponds to a heuristic Schwarzschild radius larger than its own wavelength, which raises the obvious question: does it collapse into a black hole? Short answer: no, not on its own, Lorentz invariance protects it. But localizing Planck-scale energy inside a center-of-mass frame does trigger gravitational backreaction, and that is exactly what produces a minimum measurable length.

---

## Abstract

Probing spacetime down to the Planck length $l_P = \sqrt{\hbar G/c^3}$ requires radiation of correspondingly short wavelength and extreme energy. Combining the Heisenberg uncertainty principle with general relativity yields the Generalized Uncertainty Principle, which predicts a non-zero minimum measurable length $\Delta x_{\min} = \sqrt{\beta_0}\,l_P$ (reducing to $\Delta x_{\min} \sim l_P$ conditionally for $\beta_0 \sim \mathcal{O}(1)$). This note reviews the exact energetics of a Planck-scale photon, resolves the frame-dependence caveat, derives the GUP via the Adler–Santiago Heisenberg microscope thought experiment, examines its physical implications across String Theory and Loop Quantum Gravity, and reviews quantitative experimental bounds on $\beta_0$.

---

## What's inside

- **Exact energetics:** $E = 2\pi E_P$, where the $2\pi$ comes from distinguishing the ordinary wavelength $\lambda = l_P$ from the reduced wavelength $\bar{\lambda} = l_P$, with CODATA 2022 values and both conventions tabulated side by side.
- **Schwarzschild radius vs. Lorentz invariance:** why $r_s = 4\pi l_P > \lambda$ does *not* mean an isolated photon forms a black hole (Aichelburg–Sexl shockwave, frame-dependent energy), and when gravitational collapse actually becomes relevant.
- **GUP derivation:** the Adler–Santiago Heisenberg microscope with gravitational backreaction, both the Newtonian impulse estimate and the linearized-GR version, giving $\Delta x \ge \frac{\hbar}{2\Delta p} + \frac{\beta_0}{2}\frac{l_P^2}{\hbar}\Delta p$.
- **Minimum measurable length:** $\Delta x_{\min} = \sqrt{\beta_0}\,l_P$ at $\Delta p_{\mathrm{crit}} = m_P c/\sqrt{\beta_0}$, the three regimes (quantum / Planck / trans-Planckian), and the UV/IR duality of the bound.
- **String Theory & Loop Quantum Gravity:** where each framework agrees with the heuristic GUP and where it diverges (string length vs. Planck length, T-duality, D0-branes, area gap vs. length operator, Lorentz invariance).
- **Phenomenology:** the deformed commutator $[x,p] = i\hbar\left(1 + \beta_0 \frac{l_P^2}{\hbar^2}p^2\right)$, experimental upper bounds on $\beta_0$ from Landau levels to quartz acoustic resonators, and the composite-body ("soccer-ball") caveat that governs how macroscopic bounds should be read.
- **Quantum computing connections:** holographic error-correcting codes, quantum simulation of quantum gravity, and fundamental physical limits on computation.

---

## Repository structure

```text
.
├── planck_scale_photon_energy_en.tex   # English source
├── planck_scale_photon_energy_en.pdf   # English PDF
├── planck_scale_photon_energy_fr.tex   # French source
├── planck_scale_photon_energy_fr.pdf   # French PDF
├── LICENSE                             # CC BY 4.0
└── README.md
```

The English and French versions are the same note: equations, numbers, citations, and references are identical, only the prose changes.

---

## Building the PDFs

Both sources compile with **pdfLaTeX** (the Overleaf default). Run it twice so the cross-references and citations settle:

```bash
pdflatex planck_scale_photon_energy_en.tex
pdflatex planck_scale_photon_energy_en.tex

pdflatex planck_scale_photon_energy_fr.tex
pdflatex planck_scale_photon_energy_fr.tex
```

Packages used: `geometry`, `inputenc`/`fontenc`, `lmodern`, `babel`, `amsmath`, `amssymb`, `booktabs`, `tabularx`, `array`, `enumitem`, `pgfplots` (with `fillbetween`, for the GUP figure), and `hyperref`. All standard, nothing exotic to install.

---

## Key results

```math
E(\lambda = l_P) = 2\pi E_P \approx 1.229 \times 10^{10}\,\mathrm{J}
```

```math
\Delta x \ge \frac{\hbar}{2\Delta p} + \frac{\beta_0}{2}\frac{l_P^2}{\hbar}\Delta p,
\qquad
\Delta x_{\min} = \sqrt{\beta_0}\,l_P
```

$\Delta x_{\min} \sim l_P$ is conditional on $\beta_0 \sim \mathcal{O}(1)$; the note is explicit about that throughout, including why the strongest-looking macroscopic bounds on $\beta_0$ weaken by a factor $N^2$ under the constituent-level interpretation.

---

## License

This work is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Share it, adapt it, just credit the author.

## Author

Mathis Nguyen Mory — [@byfrxst](https://github.com/byfrxst)

