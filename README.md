# Disordered Hyperuniform Metasurfaces: Circular & Square Geometries {Simulation and analysis results will be updated soon}

This repository contains the design, simulation, and structural analysis scripts for **disordered hyperuniform (DHU) metasurfaces** arranged in **circular** and **square** boundary geometries. 

Unlike periodic metasurfaces that suffer from diffraction grating lobes and directional dependence, disordered hyperuniform metasurfaces suppress long-wavelength density fluctuations while maintaining rotational isotropy. This enables broad-angle wavefront shaping, isotropic photonic bandgaps, and suppressed diffuse scattering.

---

## Key Features & Geometries

This project explores two primary finite-size boundary geometries to evaluate edge effects, scattering profiles, and electromagnetic performance:

### 1. Circular Metasurface Geometry
* **Rotational Symmetry:** Eliminates corner-induced diffraction artifacts and provides uniform azimuthal scattering across 360 degrees.
* **Radial Uniformity:** Ideal for metalenses, beam-steering apertures, and omnidirectional absorbers where isotropic optical responses are critical.
* **Boundary Handling:** Generated using radial-density-preserving stealthy hyperuniform point patterns cropped or relaxed within a circular aperture of radius \(R\).

### 2. Square Metasurface Geometry
* **Array & Chip Integration:** Matches standard wafer dicing, pixel footprints, and rectangular waveguide/sensor layouts.
* **Periodic Boundary Compatibility:** Allows seamless tiling and straightforward comparison against conventional periodic square lattices in FDTD and FEM solvers.
* **Boundary Handling:** Generated under periodic boundary conditions within an \(L \times L\) domain to strictly preserve the zero-wavenumber structure factor condition, \(\lim_{k \to 0} S(k) = 0\).

---

## Structural Comparison

| Parameter | Circular Geometry | Square Geometry |
| :--- | :--- | :--- |
| **Domain Definition** | Disk of radius \(R\) | Box of side length \(L\) |
| **Boundary Conditions** | Hard-wall / radial confinement | Periodic (toroidal) or truncated |
| **Azimuthal Isotropy** | High (no geometric corners) | Moderate (4-fold boundary symmetry) |
| **Primary Use Cases** | Metalenses, vortex beam generators, isotropic diffusers | On-chip photonics, large-area tiling, benchmark simulations |

---

## Repository Structure

```text
├── src/
│   ├── generate_dhu_square.py     # Generates hyperuniform point patterns in a square domain
│   ├── generate_dhu_circular.py   # Generates/maps hyperuniform patterns onto a circular aperture
│   ├── structure_factor.py        # Computes S(k) and verifies stealthiness parameter (χ)
│   └── export_gds.py              # Exports meta-atom coordinates to GDSII / CAD formats
├── simulations/
│   ├── COMSOL(FEA)/FTDT_setup/                # Electromagnetic simulation templates
│   └── scattering_analysis/       # Far-field radiation and transmission scripts
└── results/
    └── figures/                   # Structure factor plots and field profiles
```

---

## Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd dhu-metasurfaces
   ```

2. **Install dependencies:**
   ```bash
   pip install numpy scipy matplotlib gdstk gdsfactory finufft
   ```


---

## License

Distributed under the MIT License. See `LICENSE` for more information.
