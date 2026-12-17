# Single-Layer Graphene | Quantum Transport & Electronic Spectroscopy

**Amr Abdelwahab** · Theoretical and computational condensed matter physics

`Atomistic tight binding` · `NEGF` · `Caroli–Landauer` · `Transmission eigenchannels` · `Thermoelectric transport`

A finite, 356-orbital graphene monolayer ribbon is treated as an open quantum system coupled to two diagonal wide-band reservoirs. The study connects the microscopic Hamiltonian to its discrete electronic spectrum, complex resonance poles, coherent transmission eigenchannels and finite-temperature electrical and thermoelectric response. It retains all 10,000 original matrix entries without truncation, fitted rescaling or reconstruction.

**[Download the complete research archive · Version 2.0](Single_Layer_Graphene_GitHub_v2.zip)** — Python source, original Hamiltonian, 30 PNG/PDF figure pairs, numerical tables and 16 automated tests.

![Research atlas: DOS, electronic transmission, finite-bias current and Seebeck coefficient](SLG_Research_Atlas.png)

### Research highlights

| 356 orbitals | 10,000 matrix entries | 30 scientific figures |
|:---:|:---:|:---:|
| Exact finite-device Hamiltonian | Zero Hermiticity defect | PNG + vector PDF |
| **8 × 8** contact resolvent | **4** transmission eigenchannels | **95,960** current-quadrature nodes |

- **Exact open-system reduction:** a contact-projected Dyson equation and a complex-pole representation provide complementary routes to the same finite-matrix transmission.
- **Spectral resolution:** isolated DOS and orbital LDOS, resonance widths, eigenchannel spectra, local peak refinement and sensitivity to the imaginary regulator and energy-grid resolution.
- **Transport:** finite-bias current, I–V curves, differential conductance, energy-resolved and cumulative current, and equilibrium Landauer moments.
- **Numerical verification (16 automated tests):** independent direct solves, projected resolvents, channel bounds, reciprocity, quadrature refinement and an analytic differential-conductance identity.

**Navigation:** [Model](#1-physical-system-and-contact-geometry) · [Methods](#2-open-system-formulation) · [Results](#4-selected-numerical-results) · [Reproduction](#6-reproduction) · [References](#7-references)

## 1. Physical system and contact geometry

| Quantity | Value |
|---|---|
| Central system | Single-layer graphene ribbon |
| Hamiltonian | 356 × 356, real symmetric; 10,000 nonzero entries |
| Source | Doped silicon (Si), phenomenological reservoir |
| Drain | Indium antimonide (InSb), phenomenological reservoir |
| Contact orbital indices (zero-based) | S = {0, 3, 178, 181}; D = {174, 177, 352, 355} |
| Chemical potentials | μS = 1.100 eV; μD = 0.085 eV |
| Contact broadening per orbital | γS = γD = 0.020 eV |
| Bias at the nominal operating point | 1.015 V |

The material labels and input potentials follow the supplied source code. The electrodes are diagonal, energy-independent wide-band reservoirs, not microscopic semiconductor Hamiltonians. No explicit electrode surface states, doping density, interface band alignment or real-space coordinate file is supplied. Orbital-index maps therefore do not establish spatial edge localization.

## 2. Open-system formulation

For the isolated Hamiltonian H, define the orthogonal contact projectors P_S and P_D. In the wide-band limit,

$$\Gamma_\alpha=\gamma_\alpha P_\alpha,\qquad \Sigma_\alpha^r=-\frac{i}{2}\Gamma_\alpha.$$

$$G^r(E)=[(E+i\eta)I-H+i(\Gamma_S+\Gamma_D)/2]^{-1}.$$

The Caroli transmission is evaluated from the contact block:

$$\mathcal T(E)=\operatorname{Tr}[\Gamma_S G^r\Gamma_D G^a]=\gamma_S\gamma_D\sum_{i\in S,j\in D}|G^r_{ij}(E)|^2.$$

The eigenvalues of the transmission matrix are the squared singular values of $\sqrt{\gamma_S\gamma_D}G^r_{SD}$. The plotted transmission is spin-independent, with a maximum of four available contact channels. Spin degeneracy is included in the current prefactor, not the transmission.

### Exact resolvent reduction and resonance spectroscopy

The isolated spectral representation $H=Q\epsilon Q^\dagger$ yields the contact-projected resolvent $g_C=Q_C(E+i\eta-\epsilon)^{-1}Q_C^\dagger$. Dyson's identity then gives

$$G_C^r=[I+ig_C\Gamma_C/2]^{-1}g_C.$$

Only an 8 × 8 linear system is needed at each energy after the isolated eigendecomposition. A second implementation uses the complex poles and residues of the effective Hamiltonian $H_{\rm eff}=H-i(\Gamma_S+\Gamma_D)/2$. The imaginary parts of the poles quantify contact-induced resonance widths. These two formulations are checked against direct 356-dimensional linear solves. The pole representation is an efficient numerical evaluation of the same resolvent, not a new scattering approximation.

## 3. Finite-temperature and thermoelectric response

With energies numerically expressed in eV, the spin-degenerate Landauer current is

$$I(T)=\frac{2e^2}{h}\int \mathcal T(E)[f(E,\mu_S,T)-f(E,\mu_D,T)]\,dE,$$

where the numerical eV integration corresponds to volts per elementary charge, and $f(E,\mu,T)=[1+\exp((E-\mu)/(k_BT))]^{-1}$. The zero-temperature limit uses a step distribution. Finite-temperature calculations use a stable logistic function, not an additional reciprocal of the logistic function. Pole-aware Gauss–Legendre quadrature resolves narrow transmission resonances; display grids are not used to integrate the current.

Linear-response moments at a common chemical potential are computed from

$$L_j=\int (E-\mu)^j\mathcal T(E)(-\partial_E f)\,dE.$$

In the numerical eV convention, $G=(2e^2/h)L_0$, $S=-L_1/(TL_0)$ in V/K, and $\kappa_e=(2e^2/h)(L_2-L_1^2/L_0)/T$ in W/K. The voltage sweeps vary both potentials symmetrically around 0.5925 eV; the Hamiltonian is held fixed. Phonons, interactions beyond the supplied single-particle matrix, electrostatic self-consistency and inelastic scattering are not included.

## 4. Selected numerical results

| Observable | Calculated result |
|---|---:|
| Isolated spectrum | −10.26079992 to 5.84165059 eV |
| Maximum sampled transmission (0.001 eV grid, η=10⁻¹⁰ eV) | 1.31318038 |
| Current at 0 K | 0.53635554 µA |
| Current at 100 K | 0.52362000 µA |
| Sampled current minimum (150 K) | 0.52243852 µA |
| Current at 300 K | 0.52347314 µA |
| Current at 600 K | 0.52459818 µA |
| Current at 1000 K | 0.52909938 µA |
| Maximum direct-solver discrepancy at six test energies | 7.08 × 10⁻¹³ |
| Maximum current difference between quadrature orders 12 and 20 (201 temperatures) | 1.72 × 10⁻⁸ µA |

All current values above use η = 10⁻¹⁰ eV and quadrature order 20. The finite-bias current decreases initially, reaches a sampled minimum near 150 K, then increases over the remaining temperature interval. These are model predictions, not experimental measurements. The maximum transmission is a grid-sampled value, not a certified global maximum. A positive numerical regulator introduces artificial absorption; a finite-regulator sweep is provided rather than assuming exact convergence as η→0.

### Differentiation under the Landauer integral

For the fixed midpoint $\bar\mu=(\mu_S+\mu_D)/2$ and $\mu_{S,D}=\bar\mu\pm V/2$ in the numerical eV convention, with a bias-independent Hamiltonian and positive temperature,

$$\frac{dI}{dV}=\frac{G_0}{2k_BT}\int \mathcal T(E)\left[f_S(1-f_S)+f_D(1-f_D)\right]\,dE,\qquad G_0=2e^2/h.$$

This analytic derivative is independently compared with finite differences of the I–V curve (Figure 29). It is nonnegative in this model; this conclusion would not automatically survive a bias-dependent transmission. Figure 30 resolves the current accumulated as the upper integration energy increases. The local resonance study (Figure 28) refines the largest sampled peak inside the nominal bias window, without claiming a global maximum.

## 5. Scientific figure catalogue

30 figures are supplied in publication-friendly PNG and PDF formats. The analyses cover:

- Isolated electronic structure: Hamiltonian connectivity, hopping amplitudes, discrete spectrum, DOS, IPR, contact overlap and orbital-resolved LDOS.
- Open-system spectroscopy: transmission, broadening, bias-window zoom, grid sensitivity, transmission eigenchannels and complex resonance widths.
- Transport: current versus temperature, regulator and quadrature sensitivity, reservoir occupations, energy-resolved current integrand, I–V curves, differential conductance and bias–temperature landscape.
- Linear response and contacts: electrical conductance, Seebeck coefficient, electronic thermal conductance, contact coupling and orbital projectors.

Additional figures 27–30 provide a four-panel research atlas, local resonance refinement, analytic differential-conductance validation and cumulative energy-resolved current. See the complete figure catalogue (`docs/figure-catalogue.md` inside the ZIP). Numeric tables are in `data/`, with the original input matrix retained byte-for-byte. The DOS and LDOS refer to the isolated device; contact projections use the original orbital indices rather than reconstructed geometry.

![Full figure gallery](SLG_30_figures_overview.jpg)

## 6. Reproduction

Extract the archive and enter the `single-layer-graphene/` directory first.

```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
python reproduce.py
```

The scripts reproduce the figures and numerical tables from the supplied Hamiltonian. A SHA-256 manifest is included for the archived files. The GitHub Actions workflow runs the numerical test suite when the repository contents are extracted into a GitHub repository (it does not run from inside a ZIP attachment). For efficient local execution on BLAS-based installations, `OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 python reproduce.py` is recommended. The environment used to generate this release is documented in `docs/environment.txt`.

```text
single-layer-graphene/
├── README.md
├── model.py                 # Hamiltonian loader, NEGF and Landauer solver
├── reproduce.py             # Scientific figures and numerical data
├── requirements.txt
├── data/                    # Original Hamiltonian and calculated tables
├── original/                # Unmodified original Python source
├── figures/                 # 30 PNG/PDF figure pairs
├── tests/                   # Numerical and mathematical checks
└── docs/                    # Figure catalogue, gallery and environment
```

The original source is preserved as an archival input; `model.py` is the maintained implementation. It uses complete matrix loading, the Hermitian Caroli contraction, stable Fermi occupations and explicit units. The original source is not the recommended execution entry point.

## 7. References

- R. Landauer, *Spatial variation of currents and fields due to localized scatterers in metallic conduction*, IBM Journal of Research and Development **1**, 223–231 (1957).
- C. Caroli et al., *Direct calculation of the tunneling current*, Journal of Physics C **4**, 916–929 (1971).
- S. Datta, *Electronic Transport in Mesoscopic Systems*, Cambridge University Press (1995).
- H. Haug and A.-P. Jauho, *Quantum Kinetics in Transport and Optics of Semiconductors*, Springer (2008).

The repository is a finite-device computational study. The input matrix and original source may be redistributed only with the appropriate rights. No open-source license is assigned by this release.
