### Hi, I'm Guidobeth Sáez 👋

Theoretical condensed-matter physicist at **Forschungszentrum Jülich**, and a self-taught programmer. I like to
build my own tools to explore how quasiparticles — electrons, magnons, phonons — carry heat, spin and charge, and what
topology and quantum geometry do to them.

<p>
  <a href="https://orcid.org/0000-0003-1401-2531"><img src="https://img.shields.io/badge/ORCID-0000--0003--1401--2531-A6CE39?logo=orcid&logoColor=white" alt="ORCID"></a>
  <a href="https://scholar.google.com/citations?user=rVNq1dAAAAAJ"><img src="https://img.shields.io/badge/Google%20Scholar-profile-4285F4?logo=googlescholar&logoColor=white" alt="Google Scholar"></a>
  <a href="https://www.researchgate.net/profile/Guidobeth-Saez"><img src="https://img.shields.io/badge/ResearchGate-profile-00CCBB?logo=researchgate&logoColor=white" alt="ResearchGate"></a>
  <img src="https://img.shields.io/badge/magnons-2166AC" alt="magnons">
  <img src="https://img.shields.io/badge/heat-EE6A33" alt="heat">
  <img src="https://img.shields.io/badge/light-2CA25F" alt="light">
  <img src="https://img.shields.io/badge/multiferroics-6E6E6E" alt="multiferroics">
</p>

## 🧪 At work: FLEUR ⟶ Wannier functions

My main project is **[`wannierlib`](https://iffgit.fz-juelich.de/fleur/fleur/-/tree/wannierlib)**: a Wannier-function
library inside FLEUR that hands first-principles Wannier functions to the codes below.

<p align="center"><img src="concept_map.svg" width="760" alt="FLEUR (wannierlib) to Wannier functions to Wannier90, WannierBerri, ju_WIP and OrbiTrans"></p>

| | |
|:---:|---|
| <a href="https://iffgit.fz-juelich.de/fleur/fleur"><img src="logos/fleur_logo.png" height="64" alt="FLEUR"></a> | **FLEUR** — all-electron full-potential (FLAPW) density-functional theory code developed at Forschungszentrum Jülich; `wannierlib` lives here |
| <a href="https://wannier90.readthedocs.io"><img src="logos/wannier90_logo.svg" height="44" alt="Wannier90"></a> | **Wannier90** — maximally localized Wannier functions: tight-binding models, band interpolation, Berry phases and transport |
| <a href="https://docs.wannier-berri.org"><img src="logos/wannierberri_logo.png" height="52" alt="WannierBerri"></a> | **WannierBerri** — fast Wannier interpolation of Berry-phase properties: anomalous Hall effect, orbital magnetization, nonlinear responses |
| <img src="logos/juwip_logo.png" height="64" alt="ju_WIP"> | **ju_WIP** — Jülich Wannier Interpolation Program: optical conductivity and second-order Keldysh photoresponses (photocurrents, inverse Faraday effect, spin photocurrents) |
| <img src="logos/orbitrans_logo.png" height="40" alt="OrbiTrans"> | **OrbiTrans** — orbital and spin transport from Wannier functions: orbital and spin currents (DC and AC), orbital magnetization, surface Green functions |

<p align="center"><img src="figures/dft_wannier.png" width="360" alt="Wannier-function isosurface from FLEUR"></p>

## 🧲 Micromagnetism

<a href="https://github.com/nanoguido/micromagnetism-tools">
  <img src="logos/magtools_logo.svg" width="420" alt="mag-tools">
</a>

**[mag-tools](https://github.com/nanoguido/micromagnetism-tools)** — my toolkit around a [mumax³ fork](https://github.com/nanoguido/3) for curved magnets: anisotropy and DMI that follow the surface normal, GPU mode maps, FMR spectra and reproducible cluster runs.

Where I started: magnetization textures in nanowires — modulated permalloy wires, Bloch points and hopfions — and
now skyrmions on curved, modulated nanotubes. Simulated with

| | |
|:---:|---|
| <a href="https://mumax.github.io"><img src="logos/mumax_logo.png" height="56" alt="mumax3"></a> | **mumax³** — GPU-accelerated micromagnetic simulations (Landau–Lifshitz–Gilbert dynamics, finite differences) |
| <a href="https://math.nist.gov/oommf/"><img src="logos/oommf_logo.gif" height="44" alt="OOMMF"></a> | **OOMMF** — the NIST Object Oriented MicroMagnetic Framework, the reference finite-difference micromagnetic solver |
| <a href="https://ubermag.github.io"><img src="logos/ubermag_logo.png" height="48" alt="Ubermag"></a> | **Ubermag** — Python ecosystem to drive micromagnetic simulations (OOMMF, mumax³) from Jupyter: define, run and analyse in one workflow |

<p align="center"><img src="figures/hopfion_modes.png" width="720" alt="Spin-wave modes of a hopfion in a nanocylinder"></p>

## 🔭 For fun: Qinetic

<a href="https://github.com/nanoguido/qinetic">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nanoguido/qinetic/main/docs/logo/final/qinetic_logo_dark.svg">
    <img src="https://raw.githubusercontent.com/nanoguido/qinetic/main/docs/logo/final/qinetic_logo_light.svg" width="360" alt="Qinetic">
  </picture>
</a>

Quantum kinetic theory of quasiparticle transport: write a material in a text file, get its heat, spin, charge and
light responses, and a virtual lab to see what an experiment would measure. Every tutorial is checked against a
published result.

<p align="center"><a href="https://github.com/nanoguido/qinetic"><img src="figures/qinetic.png" width="380" alt="Qinetic"></a></p>

## 📄 Selected papers

- **Model for nonrelativistic topological multiferroic matter** — Phys. Rev. Lett. 131, 226801 (2023) · [doi](https://doi.org/10.1103/PhysRevLett.131.226801)
- **Toward fully multiferroic van der Waals spinFETs** — Nano Lett. (2024) · [doi](https://doi.org/10.1021/acs.nanolett.4c01146)
- **Emerging topological multiferroics from the 2D Rice–Mele model** — npj 2D Mater. Appl. (2024) · [doi](https://doi.org/10.1038/s41699-024-00478-5)
- **Phenomenological theory of electromagnons in multiferroic systems** — Phys. Rev. B 111, 214401 (2025) · [doi](https://doi.org/10.1103/PhysRevB.111.214401)
- **Controlled nucleation of hopfions with field pulses** — Sci. Rep. (2026)
- **Quantized toroidal waves on ferrotoroidal magnets** — Phys. Rev. B 111, 174415 (2025) · [doi](https://doi.org/10.1103/PhysRevB.111.174415)

All publications on [Google Scholar](https://scholar.google.com/citations?user=rVNq1dAAAAAJ), [ResearchGate](https://www.researchgate.net/profile/Guidobeth-Saez) and [ORCID](https://orcid.org/0000-0003-1401-2531).

## 🧭 Working on

nonlinear magnon transport · quantum geometry · magnon hydrodynamics and viscosity · odd-parity magnets
