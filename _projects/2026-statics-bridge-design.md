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

- All horizontal member lengths are 2.0 m
- All vertical member lengths are 2.5 m 
- All diagonal member lengths are \sqrt{2.0^2 + 2.5^2} = 3.202 m 
- $\sin\theta = 0.7809$, $\cos\theta = 0.6247$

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
- E = 200 GPa, σ_y = 250 MPa, p = 7850 kg/m^3

Total amount of material for 1 Truss (length) = 12.0 m + (2.0 x 4)m + (3 x 2.5)m + (6 x 3.202)m = 46.71 m



