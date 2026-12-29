# Analysis of Lung Tissue Heterogeneity on Photon Attenuation and Collision Kerma Estimation

**RN5002 - Nuclear Systems Applications | Research-Based Learning Project**

A Python-based numerical simulation investigating the influence of lung tissue heterogeneity on primary photon attenuation, energy fluence distribution, and collision kerma estimation in a simplified layered phantom.

---

## Overview

In external photon radiotherapy, the presence of heterogeneous tissues can influence photon attenuation and energy deposition. Lung tissue has a substantially lower density than soft tissue due to its air content, resulting in different photon attenuation characteristics.

This project develops a simplified one-dimensional numerical model to investigate the effects of lung tissue heterogeneity on photon transport through a layered phantom.

The simulation evaluates photon intensity, energy fluence, and collision kerma estimation under different phantom configurations.

## Objectives

This project aims to:

1. Identify differences in photon attenuation between homogeneous and heterogeneous phantoms.
2. Analyze the influence of lung tissue density on photon intensity, energy fluence, and collision kerma estimation.
3. Analyze the influence of lung tissue thickness on photon intensity, energy fluence, and collision kerma estimation.


## Methodology

The simulation employs the exponential attenuation law for primary photons:

$$
I(x)=I_0\exp\left(-\sum_i \mu_i x_i\right)
$$

The linear attenuation coefficient is determined by:

$$
\mu_i=\rho_i\left(\frac{\mu}{\rho}\right)_i
$$

For monoenergetic photons, energy fluence is calculated as:

$$
\Psi(x)=E_\gamma\Phi(x)
$$

Collision kerma is estimated using the mass energy-absorption coefficient:

$$
K_{\mathrm{col}}(x)=
\Psi(x)\left(\frac{\mu_{\mathrm{en}}}{\rho}\right)
$$

The calculations are performed along the phantom depth using a discretized one-dimensional geometry.

## Simulation Configuration

| Parameter | Value |
|---|---|
| Photon energy | 6 MeV (monoenergetic) |
| Phantom geometry | 1D layered slab |
| Total phantom thickness | 20 cm |
| Spatial interval | 0.1 cm |
| Initial photon fluence | 1 photon/cm² |
| Soft tissue density | 1.06 g/cm³ |
| Lung tissue density | 0.20, 0.25, 0.31 g/cm³ |

### Simulation Scenarios

**Scenario 1 - Homogeneous and Heterogeneous Phantoms**

- Homogeneous phantom: 20 cm soft tissue.
- Heterogeneous phantom: 5 cm soft tissue, 10 cm lung tissue, and 5 cm soft tissue.

**Scenario 2 - Lung Density Variation**

Lung density is varied while maintaining a constant lung thickness of 10 cm:

- 0.20 g/cm³
- 0.25 g/cm³
- 0.31 g/cm³

**Scenario 3 - Lung Thickness Variation**

Lung thickness is varied while maintaining a constant density of 0.25 g/cm³:

- 5 cm
- 10 cm
- 15 cm

The soft tissue layers are adjusted symmetrically to maintain a total phantom thickness of 20 cm.

## Repository Structure

```text
RN5002-RBL-Lung-Heterogeneity/
│
├── README.md
├── requirements.txt
│
├── notebooks/
│   └── simulasi_atenuasi_paru.ipynb
│
├── results/
│   ├── figures/
│   └── data/
│
└── references/
    └── references.md
```

## Technologies and Libraries

The project is developed using Python and Jupyter Notebook.

| Tool / Library | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Simulation environment |
| NumPy | Numerical calculations |
| Pandas | Data processing and organization |
| Matplotlib | Data visualization |

## How to Run

**1. Clone this repository**

```bash
git clone https://github.com/USERNAME/RN5002-RBL-Lung-Heterogeneity.git
```

**2. Navigate to the project directory**

```bash
cd RN5002-RBL-Lung-Heterogeneity
```

**3. Install the required libraries**

```bash
pip install -r requirements.txt
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open and run the notebook**

Open `notebooks/simulasi_atenuasi_paru.ipynb` and execute the cells sequentially.


## Results and Visualizations

### Scenario 1 – Homogeneous and Heterogeneous Phantoms

![Homogeneous and Heterogeneous Comparison](results/figures/Gambar_IV_3_perbandingan.png)

### Scenario 2 – Lung Density Variation

![Lung Density Variation](results/figures/Gambar_IV_7_perbandingan.png)

### Scenario 3 – Lung Thickness Variation

![Lung Thickness Variation](results/figures/Gambar_IV_11_perbandingan.png)

### Additional Simulation Results

Additional figures and numerical results are available in the following directories:

- [Simulation Figures](results/figures/)
- [Numerical Data](results/data/)

## Model Limitations

This project implements a simplified primary-photon attenuation model based on the exponential attenuation law.

The simulation does not explicitly account for:

- Scattered photon transport.
- Secondary electron transport.
- Charged particle equilibrium and disequilibrium.
- Photon buildup effects.
- Full clinical absorbed dose calculations.

The 6 MeV monoenergetic photon source is an idealized approximation and is not equivalent to a clinical 6 MV LINAC photon beam, which has a polyenergetic spectrum.

Therefore, the calculated collision kerma should be interpreted as an estimate based on primary photon energy fluence, not as a clinical absorbed dose distribution.

## References

1. Hubbell, J. H., & Seltzer, S. M. (1995). *Tables of X-Ray Mass Attenuation Coefficients and Mass Energy-Absorption Coefficients*. NISTIR 5632. National Institute of Standards and Technology.
2. Miften, M., Wiesmeyer, M., Kapur, A., & Ma, C.-M. (2001). Comparison of RTP dose distributions in heterogeneous phantoms with the BEAM Monte Carlo simulation system. *Journal of Applied Clinical Medical Physics, 2*(1), 21-31.
3. Podgorsak, E. B. (Ed.). (2005). *Radiation Oncology Physics: A Handbook for Teachers and Students*. International Atomic Energy Agency.

## Project Information

**Course:** RN5002 - Nuclear Systems Applications  
**Institution:** Institut Teknologi Bandung  
**Academic Year:** 2026

**Contributors:**
- Kaesya Paradilla
- Adiyasa Pratama Putra

---

*This repository contains the computational implementation and numerical results of the Research-Based Learning project.*
