# Natural Convection from Continuous Finned Heat Sinks: CFD Replication Study

A numerical replication of the continuous-fin heat sink baseline from Yeh, Yeh & Chung (2007) using **ANSYS Fluent 2022 R1**. The study checks whether a model built in a different solver, with a different meshing approach, reproduces the published heat dissipation.

Group project for *GERM-352: Fundamentals of Research Methodology*, Department of Mechanical Engineering, Military Institute of Science and Technology (MIST), Dhaka, September 2026.

> This is an abridged version of the course submission. The literature review table has been omitted.

## Key result

| Source | Q (W) | Difference from present result |
|---|---|---|
| **Present study (ANSYS Fluent)** | **91.44** | n/a |
| Reference paper: CFD (Flotherm) | 96.6 | 5.34% |
| Reference paper: U-channel correlation | 91.78 | 0.37% |

The Fluent model agrees closely with the reference correlation and reasonably with the original Flotherm result. This covers one geometry at one fin spacing, so it shows that the baseline can be reproduced. It does not establish the general reliability of the correlation.

![Temperature contour](images/temperature-contour-front.png)

## Objective

Yeh, Yeh & Chung modelled a vertical continuous-fin heat sink in Flotherm and used the Van De Pol–Tierney U-channel correlation to find the optimum fin spacing. Their study used a single commercial solver, and we did not find an independent reproduction of it on another CFD platform. This project rebuilds their baseline case in Fluent and compares the predicted heat dissipation with both their correlation and their CFD result.

## Model setup

**Geometry** (matches the reference baseline)

| Fin width | Heat sink length | Fin spacing | Fin height | Fin thickness | Base thickness | Fins |
|---|---|---|---|---|---|---|
| 10.341 in | 15 in | 0.439 in | 2.0 in | 0.1 in | 0.2 in | 20 |

The fin spacing of 0.439 in was taken from the reference paper, not independently derived. The fluid domain is 20 in × 45 in × 10 in.

**Physics**
- Steady, laminar, incompressible flow with the Boussinesq approximation for buoyancy
- Conjugate heat transfer: conduction in the aluminum solid coupled with the air flow
- Rayleigh number about 2.4×10⁵ based on the 2 in fin height (about 1×10⁸ based on the 15 in vertical length), below the transition value of about 10⁹ in both cases

**Boundary conditions**
- Heat sink base at a fixed 353.15 K (176 °F)
- Ambient air at 322.15 K (120 °F)
- All outer domain boundaries set as pressure outlets (0 Pa gauge), since the reference paper describes air entering from more than one boundary
- Gravity applied along the vertical direction of the heat sink

**Mesh and solver**
- Structured multizone hexahedral mesh with edge-sizing and bias controls (no inflation layers)
- Coupled pressure-velocity scheme, Body Force Weighted pressure, Second Order Upwind for momentum and energy

![Fluid domain and heat sink](images/heatsink-geometry.png)

## Grid independence

| Mesh | Elements | Q (W) | Change in Q |
|---|---|---|---|
| Coarse | 138,996 | 80.24 | n/a |
| Medium | 413,316 | 91.37 | 12.2% |
| **Fine (used)** | **748,800** | **91.44** | 0.08% |
| Very fine | 1,241,136 | 92.17 | 0.78% |

The fine mesh was used for all reported results. Because Q rose a further 0.78% on the very-fine mesh, the solution is mesh-independent to within about 1%, not strictly asymptotic. Even the very-fine value remains about 4.6% below the reference CFD result.

![Grid independence plot](images/grid-independence.png)

## Flow field

Air enters through the channel bases and across the fin tips, rises through the fin channels, and leaves from the top of the domain as a buoyant plume. Entrant and exit mass flow rates agree closely (0.003655 kg/s in, 0.003680 kg/s out), which indicates mass is conserved across the domain.

![Velocity and plume visualization](images/velocity-profile.png)

## Discussion

- **Agreement with the correlation (0.37%)** suggests the physical model, boundary conditions and material properties are set up correctly.
- **The 5.34% gap to the Flotherm result** is most likely due to differences in meshing (Flotherm's structured Cartesian grid vs. a body-fitted hexahedral mesh here), the absence of inflation layers, and differences in property evaluation. These explanations are plausible but were not tested.
- **Gravity direction matters.** In early trials, an incorrectly oriented gravity vector gave a much lower, non-physical heat transfer rate even though every other setting was correct. For natural convection, the gravity direction should be checked against the geometry first.

## Limitations

- Only the continuous-fin configuration at one fin spacing was modelled
- The staggered and in-line arrays and the fin-spacing sweep from the reference paper were not reproduced
- Radiation was not modelled
- The grid study is not strictly asymptotic (see above)
- No inflation layers were used, so near-wall resolution relies on edge sizing and bias
- The comparison is against a single baseline case from one reference paper

## Repository contents

- [`report/`](report/): full technical report (PDF)
- [`presentation/`](presentation/): project presentation (PDF)
- [`images/`](images/): figures used in this README

Fluent case and data files are not included because of their size.

## Authors

Group 08, Department of Mechanical Engineering, MIST:
Audamya Monsur, Golam Morshed, Md. Zawad Hossain, Md. Salman Siam, Aratrika Bonny

## Reference

Yeh, L. T., Yeh, J., and Chung, B. T. F. (2007). *Natural Convection from Finned Heat Sinks*. Proceedings of IPACK2007, ASME InterPACK '07, Paper No. IPACK2007-2036.

Van De Pol, D. W., and Tierney, J. K. (1973). Free Convection Nusselt Number for Vertical U-Shaped Channels. *Journal of Heat Transfer*, Vol. 95.
