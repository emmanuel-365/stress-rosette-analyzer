# 2D Stress & Strain Rosette Analyzer (EMT 5203)

An interactive, single-file web application for **2D plane stress transformation**, **Mohr's circle visualization**, and **strain rosette analysis** (rectangular and delta), built for **EMT 5203 Experimental Stress Analysis** at Dedan Kimathi University of Technology (2026/2027).

## Features

- **2D Stress Analysis:** Computes average normal stress ($\sigma_{\text{avg}}$), circle radius / max in-plane shear stress ($\tau_{\max}$), principal stresses ($\sigma_1, \sigma_2$) and directions ($\theta_{p1}, \theta_{p2}$), shear plane angles ($\theta_s$), absolute max shear stress ($\tau_{\text{abs,max}}$), and transformed stresses ($\sigma_{x'}, \sigma_{y'}, \tau_{x'y'}$) on an arbitrary plane $\theta$.
- **Interactive Visuals:** Drag directly on Mohr's circle or use the $\theta$ slider to rotate the stress element in real time, with clearly labeled axes, units, tension/compression/shear colors, and live step-by-step equation breakdowns.
- **Strain Rosette Analysis:** Supports both **rectangular ($0^\circ, 45^\circ, 90^\circ$)** and **delta ($0^\circ, 60^\circ, 120^\circ$)** rosettes. Computes $\varepsilon_x, \varepsilon_y, \gamma_{xy}$, principal strains and directions, out-of-plane strain $\varepsilon_z$, shear modulus $G$, and plane stresses ($\sigma_1, \sigma_2, \sigma_x, \sigma_y, \tau_{xy}$). Includes a rosette geometry diagram, strain Mohr's circle, and one-click transfer of computed stresses to the 2D Stress tab.
- **Live Validation Suite:** Built-in comparison table evaluating all 4 validation scenarios directly against independent hand calculations.

## Assumptions & Sign Conventions

- **Plane stress:** $\sigma_z = \tau_{xz} = \tau_{yz} = 0$.
- **Material model:** Homogeneous, isotropic, linear-elastic material obeying Hooke's law ($E > 0$, $-1 < \nu < 0.5$).
- **Small strains:** Strains are entered in microstrain ($\mu\varepsilon = 10^{-6}$).
- **Stress sign convention:** Tensile normal stresses are positive ($+\sigma$), compressive are negative ($-\sigma$). Positive shear stress ($+\tau_{xy}$) acts in the $+y$ direction on the $+x$ face.
- **Rotation angle $\theta$:** Positive counter-clockwise (CCW) from the $+x$ axis.
- **Mohr's circle convention (Beer & Johnston / Hibbeler):** Horizontal axis is normal stress $\sigma$ (or strain $\varepsilon$) positive to the right; vertical axis is shear stress $\tau$ (or $\gamma/2$) **positive downward**, so that a CCW rotation of $\theta$ on the physical element corresponds to a **CCW rotation of $2\theta$** on Mohr's circle.

## Governing Equations

### 2D Stress Transformation

$$\sigma_{\text{avg}} = \frac{\sigma_x + \sigma_y}{2}, \qquad R = \tau_{\max} = \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}$$

$$\sigma_{1,2} = \sigma_{\text{avg}} \pm R, \qquad \theta_{p1} = \frac{1}{2}\operatorname{atan2}(2\tau_{xy},\, \sigma_x - \sigma_y)$$

$$\sigma_{x'} = \sigma_{\text{avg}} + \frac{\sigma_x - \sigma_y}{2}\cos(2\theta) + \tau_{xy}\sin(2\theta)$$

$$\sigma_{y'} = \sigma_{\text{avg}} - \frac{\sigma_x - \sigma_y}{2}\cos(2\theta) - \tau_{xy}\sin(2\theta)$$

$$\tau_{x'y'} = -\frac{\sigma_x - \sigma_y}{2}\sin(2\theta) + \tau_{xy}\cos(2\theta)$$

### Strain Rosette Equations

- **Rectangular ($0^\circ, 45^\circ, 90^\circ$):**
  $$\varepsilon_x = \varepsilon_a, \qquad \varepsilon_y = \varepsilon_c, \qquad \gamma_{xy} = 2\varepsilon_b - (\varepsilon_a + \varepsilon_c)$$
- **Delta ($0^\circ, 60^\circ, 120^\circ$):**
  $$\varepsilon_x = \varepsilon_a, \qquad \varepsilon_y = \frac{2(\varepsilon_b + \varepsilon_c) - \varepsilon_a}{3}, \qquad \gamma_{xy} = \frac{2}{\sqrt{3}}(\varepsilon_b - \varepsilon_c)$$

### Principal Strains & Plane Stress Hooke's Law

$$\varepsilon_{1,2} = \frac{\varepsilon_x + \varepsilon_y}{2} \pm \sqrt{\left(\frac{\varepsilon_x - \varepsilon_y}{2}\right)^2 + \left(\frac{\gamma_{xy}}{2}\right)^2}, \qquad \theta_{p1} = \frac{1}{2}\operatorname{atan2}(\gamma_{xy},\, \varepsilon_x - \varepsilon_y)$$

$$\sigma_1 = \frac{E}{1 - \nu^2}(\varepsilon_1 + \nu\varepsilon_2), \qquad \sigma_2 = \frac{E}{1 - \nu^2}(\varepsilon_2 + \nu\varepsilon_1), \qquad G = \frac{E}{2(1 + \nu)}$$

## Validation Scenarios (Hand Calculations vs. App)

### Case 1 — 2D Stress: Combined Tension & Positive Shear
Inputs: $\sigma_x = 80\text{ MPa}$, $\sigma_y = -40\text{ MPa}$, $\tau_{xy} = 25\text{ MPa}$, $\theta = 30^\circ$.
- $\sigma_{\text{avg}} = (80 - 40)/2 = 20.00\text{ MPa}$
- $R = \sqrt{60^2 + 25^2} = \sqrt{4225} = 65.00\text{ MPa}$

| Parameter | Hand Calc | App Computed |
| :--- | :---: | :---: |
| $\sigma_1$ (MPa) | 85.00 | 85.00 |
| $\sigma_2$ (MPa) | -45.00 | -45.00 |
| $\theta_{p1}$ (°) | 11.31 | 11.31 |
| $\tau_{\max}$ (MPa) | 65.00 | 65.00 |
| $\sigma_{x'}$ at $30^\circ$ (MPa) | 71.65 | 71.65 |
| $\tau_{x'y'}$ at $30^\circ$ (MPa) | -39.46 | -39.46 |

### Case 2 — 2D Stress: Compression & Negative Shear
Inputs: $\sigma_x = -60\text{ MPa}$, $\sigma_y = 20\text{ MPa}$, $\tau_{xy} = -45\text{ MPa}$, $\theta = -20^\circ$.
- $\sigma_{\text{avg}} = (-60 + 20)/2 = -20.00\text{ MPa}$
- $R = \sqrt{(-40)^2 + (-45)^2} = \sqrt{3625} = 60.21\text{ MPa}$

| Parameter | Hand Calc | App Computed |
| :--- | :---: | :---: |
| $\sigma_1$ (MPa) | 40.21 | 40.21 |
| $\sigma_2$ (MPa) | -80.21 | -80.21 |
| $\theta_{p1}$ (°) | -65.82 | -65.82 |
| $\tau_{\max}$ (MPa) | 60.21 | 60.21 |
| $\sigma_{x'}$ at $-20^\circ$ (MPa) | -21.72 | -21.72 |
| $\tau_{x'y'}$ at $-20^\circ$ (MPa) | -60.18 | -60.18 |

### Case 3 — Rectangular Rosette ($0^\circ, 45^\circ, 90^\circ$), Steel
Inputs: $\varepsilon_a = 300\,\mu\varepsilon$, $\varepsilon_b = 150\,\mu\varepsilon$, $\varepsilon_c = -100\,\mu\varepsilon$, $E = 200\text{ GPa}$, $\nu = 0.30$.

| Parameter | Hand Calc | App Computed |
| :--- | :---: | :---: |
| $\varepsilon_x$ ($\mu\varepsilon$) | 300.00 | 300.00 |
| $\gamma_{xy}$ ($\mu\varepsilon$) | 100.00 | 100.00 |
| $\varepsilon_1$ ($\mu\varepsilon$) | 306.16 | 306.16 |
| $\varepsilon_2$ ($\mu\varepsilon$) | -106.16 | -106.16 |
| $\theta_{p1}$ (°) | 7.02 | 7.02 |
| $\sigma_1$ (MPa) | 60.29 | 60.29 |
| $\sigma_2$ (MPa) | -3.14 | -3.14 |

### Case 4 — Delta Rosette ($0^\circ, 60^\circ, 120^\circ$), Aluminum
Inputs: $\varepsilon_a = 400\,\mu\varepsilon$, $\varepsilon_b = 250\,\mu\varepsilon$, $\varepsilon_c = -150\,\mu\varepsilon$, $E = 70\text{ GPa}$, $\nu = 0.33$.

| Parameter | Hand Calc | App Computed |
| :--- | :---: | :---: |
| $\varepsilon_y$ ($\mu\varepsilon$) | -66.67 | -66.67 |
| $\gamma_{xy}$ ($\mu\varepsilon$) | 461.88 | 461.88 |
| $\varepsilon_1$ ($\mu\varepsilon$) | 494.96 | 494.96 |
| $\varepsilon_2$ ($\mu\varepsilon$) | -161.63 | -161.63 |
| $\theta_{p1}$ (°) | 22.35 | 22.35 |
| $\sigma_1$ (MPa) | 34.69 | 34.69 |
| $\sigma_2$ (MPa) | 0.13 | 0.13 |

## Deployment to GitHub Pages

1. Create a new **public** GitHub repository (e.g., `emt5203-stress-rosette-analyzer`).
2. Upload `index.html` and `README.md` to the repository root (no build tools or dependencies required).
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
5. After 1–2 minutes, GitHub Pages will publish your live app at `https://<your-username>.github.io/<repo-name>/`.
