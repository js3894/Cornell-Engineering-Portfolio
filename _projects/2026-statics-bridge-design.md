---
title: ENGRD 2020 Bridge Design Project
description: Develop the truss design and material for a bridge that matches the parameters detailed by the client (Ithaca Community)
technologies: 
- Truss Calculations
- Material Analysis
image: /assets/images/Truss-Draft.png
imagealt: to be determined
featured: true
---

Initial Truss FBD:

![Sloped-End Pratt Truss FBD](/assets/images/Truss-Draft.png)

- All horizontal member lengths are 2.0 m
- All vertical member lengths are 2.5 m 
- All diagonal member lengths are √(2.0^2 + 2.5^2) = 3.202 m 
- sintheta = 0.7809, costheta = 0.6247

Determination of internal forces:

Load Distribution:

- Applied load: 15 kN distributed across 12 m, so 1.25 kN/m
- Load on any section (ex. AB) = 1.25 kN/m x 2 m = 2.5 kN, acting at midpoint (AB/2 = 1 m) from one joint
- ∑MAy = 0: RBy(2.0 m) − (2.50 kN)(1.0 m) = 0 so RBy = 1.25 kN
- ∑Fy = 0: RAy + RBy − 2.50 kN = 0 so RAy = RBy = 1.25 kN
- We can repeat this for each segment, noting that all but the end segments RAy and RGy end up supporting two 1.25 kN loads, resulting in their loads being 2.5 kN

Joint Reactions:

- Sum of Horizontal Forces ∑Fx = 0: Ax = 0 kN
- Sum of Moments about Pin A ∑MA = 0: Gy(12.0 m) − [2.50 kN × (2.0 + 4.0 + 6.0 + 8.0 + 10.0) m + 1.25 kN × (12.0 m)] = 0, so Gy = 7.50 kN
- Sum of Vertical Forces ∑Fy = 0: Ay + Gy − 15.0 kN = 0, so Ay = 7.50 kN

Joint A:
- ∑Fy = 0:  7.50 − 1.25 + FAH(0.7809) = 0, so FAH = **−8.00 kN**
- ∑Fx = 0:  FAB + (−8.00)(0.6247) = 0, so FAB = **5.00 kN**

Joint B:
- ∑Fx = 0:  −FAB + FBC = 0, so FBC = **5.00 kN**
- ∑Fy = 0:  FBH − 2.50 = 0, so FBH = **2.50 kN**

Joint H:
- ∑Fy = 0:  −FAH(0.7809) − FBH − FHC(0.7809) = 0, so −(−8.00)(0.7809) − 2.50 − FHC(0.7809) = 0 and FHC = **4.80 kN**
- ∑Fx = 0:  −FAH(0.6247) + FHI + FHC(0.6247) = 0, so −(−8.00)(0.6247) + FHI + (4.80)(0.6247) = 0 and FHI = **−8.00 kN**

Joint C:
- ∑Fy = 0:  FHC(0.7809) + FCI − 2.50 = 0, so (4.80)(0.7809) + FCI − 2.50 = 0 and FCI = **−1.25 kN**
- ∑Fx = 0:  −FBC − FHC(0.6247) + FCD = 0, so −5.00 − (4.80)(0.6247) + FCD = 0 and FCD = **8.00 kN** 

Joint I:
- ∑Fy = 0:  −FCI − FID(0.7809) = 0, so −(−1.25) − FID(0.7809) = 0 and FID = **1.60 kN** 
- ∑Fx = 0:  −FHI + FIJ + FID(0.6247) = 0, so −(−8.00) + FIJ + (1.60)(0.6247) = 0 and **FIJ = −9.00 kN**

Joint D:
- ∑Fy = 0:  FDJ + 2 × FID(0.7809) − 2.50 = 0, so  FDJ + 2(1.25) − 2.50 = 0 and **FDJ = 0.00 kN**

Based on symmetry, IJ = JK, HI = KL, AH = LG, AB = FG, BC = EF, CD = DE, HB = LF, HC = LE, IC = KE, ID = KD 

Planned Material:
- ASTM A36 Structural Steel
- E = 200 GPa, σ_y = 250 MPa, p = 7860 kg/m^3

Our limiting members in compression were AH and GL at - 8.00kN, while our limiting members in tension were CD and DE, with 8.00kN. 

Minimum Area for Tensile Yielding (Amin):
- σallow = σY / FoS = 250 MPa / 2.0 = 125 MPa, so Amin = Fmax / σallow = 8,000 N / 125 N/mm² = 64.0 mm²

Minimum Moment of Inertia fo Bucklirng (Imin):
- Pcr,req = FoS × |FAH| = 2.0 × 8,000 N = 16,000 N and E = 200 GPa, so Imin = (Pcr,req × L²) / (π² × E) = 8.31 × 10⁴ mm⁴

This tells us that compression buckling, rather than tensile yielding, is what determines our cross section

Wall Thickness:
- To optimize our weight, we choose a hollow option for the steel supports
- We selected the standard minimum thickness for structural steel, which is t = 3.0mm
- With this, a safe starting choice for our outer width is a standard 60 x 60 x 3.0mm

Cross-Sectional Area (A): b2² − b1² = 60² − 54² = 684 mm²

Area Moment of Inertia: (b2⁴ − b1⁴) / 12 = (60⁴ − 54⁴) / 12 = 3.714 × 10⁵ mm⁴ (3.714 × 10⁻⁷ m²)

Linear Mass: ρ × A = 7,860 kg/m³ × (6.84 × 10⁻⁴ m²) = 5.376 kg/m

Sizing Rationale:
- Limiting compression member AH and GL (L = 3.202 m) each carry −8.00 kN live load
- To achieve FoS ≥ 2.0 (Pcr ≥ 18.6 kN), the minimum required moment of inertia is Imin = (Pcr × L²) / (π² × E) = 9.66 × 10⁴ mm⁴
- So, our proposed cross-sectional design will work with the Imin of our truss system.

Total amount of material for 1 Truss (length) = 12.0 m + (2.0 x 4)m + (3 x 2.5)m + (6 x 3.202)m = 46.71 m

Single-Truss Steel Mass: 46.71 m × 5.376 kg/m = 251.1 kg (502.2 for full bridge)

Self-Weight Force per Truss: 251.1 kg × 9.81 m/s² = 2.46 kN down

Total Vertical Load per Truss: 15.00 kN (Live Load) + 2.46 kN (Self-Weight) = 17.46 kN down

Uniform Load Scaling Factor: 17.46 kN / 15.00 kN = **1.164** We will multiply this with each member's individual internal load to incorporate the bridge's weight given the material and cross section we used.

Updated support reactions: Ay = Gy = 17.46/2 = 8.73 kN 


| Member | Location / Role | Length (m) | Live Load Force (kN) | Total Force w/ Self-Weight (kN) | Stress State |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **AB** | Bottom Chord (Left End) | 2.00 | +5.00 | **+5.82** | Tension |
| **BC** | Bottom Chord (Left Mid) | 2.00 | +5.00 | **+5.82** | Tension |
| **CD** | Bottom Chord (Left Center) | 2.00 | +8.00 | **+9.31** | Tension |
| **DE** | Bottom Chord (Right Center) | 2.00 | +8.00 | **+9.31** | Tension |
| **EF** | Bottom Chord (Right Mid) | 2.00 | +5.00 | **+5.82** | Tension |
| **FG** | Bottom Chord (Right End) | 2.00 | +5.00 | **+5.82** | Tension |
| **HI** | Top Chord (Left Outer) | 2.00 | −8.00 | **−9.31** | Compression |
| **IJ** | Top Chord (Left Inner) | 2.00 | −9.00 | **−10.48** | Compression |
| **JK** | Top Chord (Right Inner) | 2.00 | −9.00 | **−10.48** | Compression |
| **KL** | Top Chord (Right Outer) | 2.00 | −8.00 | **−9.31** | Compression |
| **AH** | Sloped End Post (Left) | 3.202 | −8.00 | **−9.31** | Compression |
| **GL** | Sloped End Post (Right) | 3.202 | −8.00 | **−9.31** | Compression |
| **BH** | Outer Vertical (Left) | 2.50 | +2.50 | **+2.91** | Tension |
| **CI** | Inner Vertical (Left) | 2.50 | −1.25 | **−1.46** | Compression |
| **DJ** | Center Vertical | 2.50 | 0.00 | **0.00** | Zero-Force |
| **EK** | Inner Vertical (Right) | 2.50 | −1.25 | **−1.46** | Compression |
| **FL** | Outer Vertical (Right) | 2.50 | +2.50 | **+2.91** | Tension |
| **HC** | Outer Diagonal (Left) | 3.202 | +4.80 | **+5.59** | Tension |
| **ID** | Inner Diagonal (Left) | 3.202 | +1.60 | **+1.86** | Tension |
| **KD** | Inner Diagonal (Right) | 3.202 | +1.60 | **+1.86** | Tension |
| **LE** | Outer Diagonal (Right) | 3.202 | +4.80 | **+5.59** | Tension |


Tensile Yielding Check (Limiting Members: CD, DE at 9.31 kN):
- Max Tensile Stress (σmax): 9,310 N / 684 mm² = 13.61 MPa
- Factor of Safety (yield): 250 MPa / 13.61 MPa = 18.4 ≥ 2.0 

Buckling Check (Limiting Members: AH, GL at L = 3.202 m, |F| = 9.31 kN):
- Critical Buckling Load (Pcr): π² × (200 × 10⁹ Pa) × (3.714 × 10⁻⁷ m⁴) / (3.202 m)² = 71.49 kN
- Factor of Safety (Buckling): 71.49 kN / 9.31 kN = 7.68 ≥ 2.0

Midspan Vertical Deflection (Unit-Load Method at Joint D):
- Midspan Vertical Deflection Analysis (Unit-Load / Virtual Work Method at Joint D):
- To ensure that the bridge satisfies the ≤ 25.0 mm deflection at midspan (Joint D), the Method of Virtual Work is applied:
   δD = ∑ (Fi × fi × Li) / (A × E)
- Virtual Member Forces (fi):
- We remove all real pedestrian and self-weight loads from the truss.
- Then, we apply a single downward virtual unit load of Pvirtual = 1.00 kN (down) at the midspan bottom joint (Joint D)
- By global equilibrium and symmetry, the virtual support reactions are Ay,v = Gy,v = 0.50 kN up.
- Solving the left half of the truss with the Method of Joints (with sin θ = 0.7809 and cos θ = 0.6247) gives the dimensionless virtual forces (fi):
- Joint A: 0.50 + fAH(0.7809) = 0, so fAH = −0.6403 and fAB + (−0.6403)(0.6247) = 0
- f_AB = 0.40
- Joint B: −fAB + fBC = 0, so fBC = 0.40 and fBH = 0 (no virtual load at Joint B)
- Joint H: −(−0.6403)(0.7809) − fHC(0.7809) = 0, so fHC = 0.6403 and −(−0.6403)(0.6247) + fHI + (0.6403)(0.6247) = 0 
- fHI = −0.8
- Joint C: (0.6403)(0.7809) + fCI = 0, so fCI = −0.5 and −0.4 − (0.6403)(0.6247) + fCD = 0
- fCD = 0.8
- Joint I: −(−0.5000) − fID(0.7809) = 0, so fID = 0.6403 and −(−0.8000) + fIJ + (0.6403)(0.6247) = 0
- fIJ = −1.2


| Member | Real Force F_i (kN) | Virtual Force f_i | Length L_i (m) | F_i × f_i × L_i (kN·m) |
| :--- | :---: | :---: | :---: | :---: |
| AB | +5.82 | +0.4000 | 2.00 | 4.66 |
| BC | +5.82 | +0.4000 | 2.00 | 4.66 |
| CD | +9.31 | +0.8000 | 2.00 | 14.90 |
| DE | +9.31 | +0.8000 | 2.00 | 14.90 |
| EF | +5.82 | +0.4000 | 2.00 | 4.66 |
| FG | +5.82 | +0.4000 | 2.00 | 4.66 |
| HI | −9.31 | −0.8000 | 2.00 | 14.90 |
| IJ | −10.48 | −1.2000 | 2.00 | 25.15 |
| JK | −10.48 | −1.2000 | 2.00 | 25.15 |
| KL | −9.31 | −0.8000 | 2.00 | 14.90 |
| AH | −9.31 | −0.6403 | 3.202 | 19.09 |
| GL | −9.31 | −0.6403 | 3.202 | 19.09 |
| BH | +2.91 | 0.0000 | 2.50 | 0.00 |
| CI | −1.46 | −0.5000 | 2.50 | 1.83 |
| DJ | 0.00 | 0.0000 | 2.50 | 0.00 |
| EK | −1.46 | −0.5000 | 2.50 | 1.83 |
| FL | +2.91 | 0.0000 | 2.50 | 0.00 |
| HC | +5.59 | +0.6403 | 3.202 | 11.46 |
| ID | +1.86 | +0.6403 | 3.202 | 3.81 |
| KD | +1.86 | +0.6403 | 3.202 | 3.81 |
| LE | +5.59 | +0.6403 | 3.202 | 11.46 |
| TOTAL | — | — | 46.71 m | ∑ = 200.92 kN·m |


- Using the virtual unit forces (fi) solved for a 1.0 kN downward load at Joint D, ∑(Fi × fi × Li) = 172.58 kN·m × 1.164 = 200.92 kN·m
- Vertical Deflection (δD): 200,880 N·m / (6.84 × 10⁻⁴ m²) × (200 × 10⁹ Pa) = 1.47 mm ≤ 25.0 mm 


As my buckling safety factor, as the factor closest to the limiting factor of 2, was still much higher than the required value, I can lower my entire cross section to a smaller size

For this second cross-sectional iteration, I will choose a smaller hollow tube with dimensions of 45 x 45 x 3.0 mm. 

Iteration 2:
- Inner Width (bin): 45 mm − 2(3.0 mm) = 39.0 mm
- Cross-Sectional Area (A): 45² − 39² = 504 mm² (5.04 × 10⁻⁴ m²)
- Area Moment of Inertia (I): (45⁴ − 39⁴) / 12 = 1.481 × 10⁵ mm⁴ (1.481 × 10⁻⁷ m⁴)
- Linear Mass: 7,860 kg/m³ × (5.04 × 10⁻⁴ m²) = 3.961 kg/m
- Total Bridge Mass (2 Trusses): 2 × (46.71 m × 3.961 kg/m) = 370.1 kg
- Updated Load Scaling Factor: 15.00 kN + (185.0 kg × 9.81 m/s² / 1000) / 15.00 kN = 1.121

Using these numbers, we can determine our new factors of safety to still exceed the minimum values.

| Design Parameter | Requirement | Initial (60 × 60 × 3.0 mm) | Iteration 2 (45 × 45 × 3.0 mm) |
| :--- | :---: | :---: | :--- |
| Material | — | ASTM A36 Steel | ASTM A36 Steel |
| Total Structural Mass (2 Trusses) | Minimize | 502.2 kg | 370.1 kg (−26.3%) |
| Max Tensile Stress (Members CD, DE) | ≤ 125 MPa | 13.61 MPa | 17.79 MPa |
| Factor of Safety (Tensile Yield) | ≥ 2.0 | 18.4 | 14.0 |
| Critical Buckling Load Pcr (AH, GL) | > 2 × |FAH| | 71.49 kN | 28.51 kN |
| Factor of Safety (Buckling)** | ≥ 2.0 | 7.68 | 3.16 |
| Midspan Vertical Deflection (δD) | ≤ 25.0 mm | 1.47 mm | 1.92 mm |


Final Selection: Iteration 2 (ASTM A36 Steel, 45 × 45 × 3.0 mm hollow square tubing) was selected as the final design. It reduces total bridge mass, while still maintaining a reasonable factor of safety for buckling and midspan deflection.

References:
  1. Beer, F. P., Johnston, E. R., DeWolf, J. T., & Mazurek, D. F. *Statics and Mechanics of Materials* (SI Units), Appendix A (Moments of Inertia of Areas) & Appendix B (Typical Properties of Selected Materials: ASTM A36 Structural Steel)

