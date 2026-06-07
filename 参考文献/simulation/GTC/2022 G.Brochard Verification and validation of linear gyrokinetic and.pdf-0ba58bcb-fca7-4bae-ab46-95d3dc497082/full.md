# PAPER

# Verification and validation of linear gyrokinetic and kinetic-MHD simulations for internal kink instability in DIII-D tokamak

To cite this article: G. Brochard 2022 62 036021

View the article online for updates and enhancements.

# You may also like

Linear stability of the ITER 15 MA scenarioagainst the alpha fishbone G. Brochard, R. Dumont, H. Lütjens et al.

Kinetic thermal ion effects on maintaininghigh beta plasmas above the Mercier criterion in the Large Helical Device M. Sato and Y. Todo

Guiding-centre theory for kinetic-- magnetohydrodynamic modes in strongly flowing plasmas S Lanthaler, J P Graves, D Pfefferlé et al.

# Verification and validation of linear gyrokinetic and kinetic-MHD simulations for internal kink instability in DIII-D tokamak

G. Brochard1,8,∗ , J. Bao2,8, C. Liu3,8 , N. Gorelenkov3, G. Choi1, G. Dong3 , P. Liu1, J. Mc.Clenaghan4, J.H. Nicolau1 , F. Wang5, W.H. Wang1 , X. Wei1 , W.L. Zhang2 , W. Heidbrink1 , J.P. Graves6 , Z. Lin1 and H. Lütjens7

1 Department of Physics and Astronomy, University of California, Irvine, California 92697, United States of America   
2 Institute of Physics, Chinese Academy of Sciences, Beijing 100190, China   
3 Princeton Plasma Physics Laboratory, Princeton University, PO Box 451, Princeton, New Jersey 08543, United States of America   
4 General Atomics, PO Box 85608, San Diego, CA 92186-5608, United States of America   
5 School of Physics, Dalian University of Technology, Dalian 116024, China   
6 École Polytechnique F´ed´erale de Lausanne (EPFL), Swiss Plasma Center (SPC), CH-1015 Lausanne, Switzerland   
7 CPHT, CNRS, École Polytechnique, Institut Polytechnique de Paris, Route de Saclay, 91128 Palaiseau, France

E-mail: gbrochar@uci.edu

Received 20 September 2021, revised 15 December 2021

Accepted for publication 6 January 2022

Published 28 January 2022

![](images/31d1c535585aed302b4418a46d4906d4c0bd8e555e42e1c53a95ef5ddec856f4.jpg)  
CrossMark

# Abstract

Verification and linear validation of the internal kink instability in tokamak have been performed for both gyrokinetic (GTC) and kinetic-MHD codes (GAM-solver, M3D-C1-K, NOVA, XTOR-K). Using realistic magnetic geometry and plasma profiles from the same equilibrium reconstruction of the DIII-D shot #141216, these codes exhibit excellent agreement for the growth rate and mode structure of the internal kink mode when all kinetic effects are suppressed. The simulated radial mode structures, obtained from linear simulations, are in reasonable agreement with the normalised electron cyclotron emission measurement after adjusting, within the experimental uncertainty, the safety factor q = 1 flux-surface location in the equilibrium reconstruction. Compressible magnetic perturbations strongly destabilize the kink, while poloidal variations of the equilibrium current density reduce the growth rate of the kink. Furthermore, kinetic effects of thermal ions are found to decrease the kink growth rate in kinetic-MHD simulations, but increase the kink growth rate in gyrokinetic simulations, due to the additional drive of the ion temperature gradient and parallel electric field. Kinetic thermal electrons are found to have negligible effects on the internal kink instability.

Keywords: gyrokinetic, kinetic-MHD, tokamak, DIII-D, internal kink, validation and verification

(Some figures may appear in colour only in the online journal)

# 1. Introduction

Large equilibrium currents in magnetically confined plasmas often excite magnetohydrodynamic (MHD) instabilities including ideal kink modes [1] and resistive tearing modes [2], which can limit burning plasma performance and threaten fusion device integrity [3]. These current-driven macroscopic instabilities have been extensively studied using MHD theory [1, 4, 5] and simulations [6–8]. However, the linear excitation and nonlinear evolution of MHD instabilities often depend on kinetic effects at microscopic scales and on the nonlinear coupling of multiple physical processes, e.g. microturbulence, neoclassical transport, and energetic particle effects. Therefore, fully self-consistent simulations of these current-driven MHD modes require a kinetic approach. Some kinetic effects such as the kinetic contribution $\delta W _ { \mathrm { k } }$ to the energy principle’s potential energy [9, 10] and the neoclassical polarization due to toroidally trapped particles [5, 11] have been incorporated in kinetic-MHD simulations, with a fluid moment closure using current or pressure calculated from thermal and/or fast ion distribution function(s) [12–17].

Although linear and nonlinear kinetic effects are fully retained in the nonlinear gyrokinetic equation [18], effects of equilibrium current have been neglected in most of gyrokinetic simulations [19]. The gyrokinetic simulation model is suitable for describing low frequency plasma instabilities including microinstabilities [20], meso-scale Alfven eigenmodes excited by energetic particles [21] and MHD modes driven by the equilibrium current and plasma pressure gradients [21, 22]. Recently, a gyrokinetic simulation model with equilibrium current [23] has been implemented in the gyrokinetic toroidal code (GTC) [24], which was subsequently utilized for linear simulation of internal kink [25], resistive [26] and collisionless [27] tearing modes, and drift-tearing modes [28] in a cylinder or a high aspect-ratio tokamak with circular cross-section. Beside the kinetic contribution to the energy principle’s potential energy and the neoclassical polarization in kinetic-MHD simulations, gyrokinetic simulations also contain effects of finite parallel electric field (e.g. mode conversion to kinetic Alfv´en wave and driftwave instability drive due to thermal plasma pressure gradients) and off-diagonal terms of the pressure tensor. Furthermore, GTC has also incorporated compressible magnetic perturbations to maintain perpendicular force balance [29], which have been neglected in most of the previous gyrokinetic simulations. Recent GTC simulations found that these compressible magnetic perturbations can be important for interchange-like modes [29, 30] with realistic $\beta$ (ratio of kinetic pressure to magnetic pressure) in tokamak plasmas, consistent with analytic theory [31, 32].

In this work, we initiate a verification and validation (V & V) study [33] for gyrokinetic and kinetic-MHD simulations of the current-driven internal kink instability in a real tokamak experiment. The verification focuses on a benchmark between a gyrokinetic turbulence code GTC [24, 34], two kinetic-MHD initial value codes M3D-C1 [17, 35, 36] and XTOR-K [16, 37, 38], and two kinetic-MHD eigenvalue codes GAM-solver [39–41] and NOVA-K [42, 43]. The validation focuses on comparing the linear global simulation results of the current-driven instability with the experimental measurements in the DIII-D discharge #141216. The dominant mode in this experiment has a toroidal mode number n = 1 and appears first as a stationary internal kink mode, and later evolves into a fishbone mode featuring frequency down chirping. All these five codes exhibit excellent agreement for the growth rate and mode structure of the $n = 1$ internal kink mode when all kinetic effects are suppressed. The simulated linear radial mode structures are in reasonable agreement with the normalised electron cyclotron emission (ECE) measurements after adjusting, within the experimental uncertainty, the radial location of the safety factor $q = 1$ flux-surface in the equilibrium reconstruction. Our study also finds that compressible magnetic perturbations strongly destabilize the kink, which is consistent with analytic theory [44], while poloidal variations of the equilibrium current density reduce the growth rate of the kink. Furthermore, kinetic effects of thermal ions decrease the kink growth rate in kinetic-MHD simulations, but increase the kink growth rate in the gyrokinetic simulations, due to the additional drive of the ion temperature gradient and parallel electric field. Finally, kinetic effects of thermal trapped electrons have a negligible impact on the internal kink instability.

We note that this is the first V & V for the global gyrokinetic simulation of current-driven MHD modes in a real tokamak experiment. Previous V & Vs for global gyrokinetic simulation focused on meso-scales Alfv´en eigenmodes excited by energetic particles [45, 46] and microturbulence [47]. The validated global gyrokinetic simulations will enable integrated simulations incorporating multiple physical processes and treating both kinetic and fluid nonlinearities on an equal footing. Such integrated simulations of the nonlinear interactions between microturbulence, meso-scale Alfv´en eigenmodes, and macroscopic kinetic-MHD modes are needed to predict realistically the confinement properties of energetic particles in burning plasmas [21, 48] such as ITER. First-principles simulations effectively utilizing the most powerful supercomputers can also provide a large database for training reduced models and deep learning algorithms [49], which can be used for real time prediction and control of burning plasmas.

The rest of the paper is organized as follows. The target DIII-D experiment and its equilibrium reconstruction are described in section 2. The verification for the internal kink simulations in the MHD limit is presented in section 3. The linear validation of the MHD simulations against experimental ECE measurements is detailed in section 4. Kinetic effects of thermal ions and electrons on the kink instability are discussed in section 5. Finally, conclusions and discussions are given in section 6.

# 2. Description of the DIII-D discharge #141216

The DIII-D discharge selected for analysis is a beam-heated, strongly shaped, H-mode plasma with ELMs. After an ohmic phase, beam heating that begins at 1000 ms triggers an Hmode transition; then increasing beam power starting at 1640 s causes increasing MHD activities, including the kink activity at 1.75 s that is the focus of this study. The spectrogram of the experimental discharge is displayed in figure 1; the time evolution of a similar discharge appears in figure 6 of [50]. This spectrogram is obtained from the poloidal magnetic field fluctuations measured by multiple externally located magnetic probes, which resolve temporal-frequency and toroidal mode numbers. The plasma shape is a lower single null divertor with elongation $\kappa = 1 . 8$ and upper and lower triangularity of $\delta _ { \mathrm { { u } } } =$ 0.44 and $\delta _ { \mathrm { l } } = 0 . 6 1$ . The toroidal field is 2.0 T, the plasma current is 0.8 MA, and the safety factor at the surface that encloses 95% of the toroidal flux is $q _ { 9 5 } = 6 . 8$ . The plasma is heated by 5.8 MW of deuterium neutral beams with injection energies of 75–81 keV that are all injected in the midplane in the direction of the plasma current. Plasma parameters at the magnetic axis include the electron density $n _ { \mathrm { e } } = 5 \times 1 0 ^ { 1 9 } ~ \mathrm { m } ^ { - 3 } ,$ , electron and ion temperatures of $T _ { \mathrm { e } } = 4 . 0 \mathrm { k e V }$ and $T _ { \mathrm { i } } = 5 . 0$ keV, $Z _ { \mathrm { e f f } } ~ = ~ 1 . 5$ with carbon being the dominant impurity. The toroidal rotation is 19 kHz at the $q = 1$ position. The ion temperature, toroidal rotation and carbon density are measured by charge exchange recombination spectroscopy of carbon impurities [51]. The toroidal rotation was not retained in the simulations, since the internal kink growth rate was found to be four times higher than the experimental shearing rate at the $q = 1$ surface.

![](images/22d4731dcf3994ee730539c3e617613ca9e2b4b3549188b94fa12711713a16d3.jpg)  
Figure 1. Experimental spectrogram in ms measured on the DIII-D discharge #141216. The first toroidal harmonics from n = 1 to 3 are respectively displayed in black, red and blue. A clear $n = 1$ internal kink mode appears around $t = 1 7 5 0$ ms, while a n = 1 fishbone mode emerges at t  1890 ms.

The magnetic configuration of the DIII-D discharge #141216 at t = 1750 ms is reproduced with the kinetic EFIT code [52]. The reconstruction includes internal magnetic field measurements obtained with motional stark effect (MSE) to constraint the equilibrium. EFIT only considers isotropic equilibrium when performing a reconstruction. For the present discharge, the isotropic assumption holds as the beam heating is mostly co-passing with an injection angle at $v _ { \parallel } / v \sim 0 . 6$ , as calculated by TRANSP. It leads to $P _ { \mathrm { f , \parallel } } / P _ { \mathrm { f , \perp } } = 0 . 9 3$ , with $P _ { \mathrm { f } , \parallel } , P _ { \mathrm { f } , \perp }$ the parallel and perpendicular fast ion pressure. Considering the upper experimental bound of the fast ion pressure $P _ { \mathrm { f } } = 0 . 5 P _ { \mathrm { t o t } }$ , it leads to a ratio between total parallel and perpendicular pressure of $P _ { \parallel } / P _ { \perp } \geqslant 0 . 9 6$ , which shows that the isotropic assumption used in the reconstruction is reasonable.

Among the five codes used in this benchmark, three of them (NOVA-K, M3D-C1 and XTOR-K) cannot read directly and convert to their own coordinates system the output file provided by the EFIT code, since they rely on their own Grad–Shafranov solver to provide them with an MHD equilibrium. Therefore, each of these codes have reconstructed independently their own MHD equilibrium, with the constraint that the total pressure profile, the q profile and the last closed flux surface need to be almost identical to the EFIT one. This method is motivated by the fact that an axisymmetric MHD equilibrium is fully determined by the Grad–Shafranov equation if those three quantities are fixed. GTC and GAMsolver are however able to read and convert the EQDSK format, that is the standard EFIT output. Since the CHEASE equilibrium solver code [53], used to generate XTOR-K’s input, also has the EQDSK format as one of its standard formats, the CHEASE equilibrium is directly use as input in both GAMsolver and GTC, to ensure that the equilibria between the different codes are as identical as possible. For the same reason, M3D-C1 and NOVA-K equilibria are generated based on the XTOR-K one.

The time chosen for the discharge is in between two ELMs bursts, which is why there is no pressure pedestal for this H-mode plasma. Equilibrium quantities as outputted from all codes and EFIT are displayed in figure 2. The radial coordinate used for the profiles is the square root of the normalized toroidal flux $\rho = \sqrt { \psi _ { \mathrm { T } } / \psi _ { \mathrm { T , l c f s } } }$ , where $\psi _ { \mathrm { T } }$ is the toroidal flux and $\psi _ { \mathrm { T , l c f s } }$ the toroidal flux at the last closed flux surface. The pressure and safety factor profiles agree very well among all codes and EFIT. In particular the position of the $q = 1$ surface, the on-axis and minimum safety factor values q and q $q _ { 0 }$ $q _ { \mathrm { m i n } }$ are exactly the same between all codes. The positions in the poloidal plane of the magnetic flux surfaces also match very well for the rational surfaces of $q = 1 \ \mathrm { t o } \ 4$ . Small differences arise between XTOR-K and EFIT q profiles and flux surfaces for $\rho > 0 . 8$ , since XTOR-K can only use up-down symmetric equilibria. These differences are however too small, and too far away from the $q = 1$ position at $\rho = 0 . 2 6$ to affect the internal kink mode. Given how sensitive the internal kink instability is on the fine details of the MHD equilibrium at the core plasma, this step is crucial to ensure that a precise code verification can obtained for the internal kink instability in DIII-D.

# 3. Verification of internal kink simulations in ideal MHD limit

The code verification is performed using linear simulations from two perturbative eigenvalue codes (GAM-solver, NOVA-K) and three non-perturbative initial value codes, featuring one gyrokinetic code (GTC) and two kinetic-MHD codes (M3D-C1, XTOR-K). GTC is the only code implemented from a gyrokinetic formalism. The main features of each code are summarized in table 1. They are discussed in greater details with their respective simulation settings in appendix A.

The linear simulations are performed in the ideal MHD limit. For kinetic-MHD codes, this constitutes a natural limit of their full MHD model with plasma compressibility using an adiabaticity of 5/3. However for gyrokinetic codes, such a limit is more unusual. In GTC, it is achieved thanks to recent upgrades of the gyrokinetic simulation model incorporating the equilibrium current $J _ { \parallel , 0 }$ [23] and parallel magnetic compressibility $\delta B _ { \parallel }$ [29]. When taking the limit of a massless electron fluid, neglecting all kinetic effects, and assuming no parallel electric field $( \phi _ { \mathrm { e f f } } = 0$ , where ${ \bf { E } } _ { \parallel } =$ $- \nabla \phi _ { \mathrm { e f f } } )$ , GTC gyrokinetic simulation model reduces to the ideal MHD model, which gives rise to the following vorticity equation [23, 54]

![](images/4b5d18c0074d1d3304433c8a87a7da4199680bfb1b926f3b2eb82321b8b03f2b.jpg)

<details>
<summary>line</summary>

| ρ    | XTOR-K | GAM-solver | GTC  | M3D-C1 | NOVA | EFIT |
|------|--------|------------|------|--------|------|------|
| 0.0  | 1.0    | 1.0        | 1.0  | 1.0    | 1.0  | 1.0  |
| 0.2  | 1.0    | 1.0        | 1.0  | 1.0    | 1.0  | 1.0  |
| 0.4  | 2.0    | 2.0        | 2.0  | 2.0    | 2.0  | 2.0  |
| 0.6  | 4.0    | 4.0        | 4.0  | 4.0    | 4.0  | 4.0  |
| 0.8  | 7.0    | 7.0        | 7.0  | 7.0    | 7.0  | 7.0  |
| 1.0  | 13.0   | 13.0       | 13.0 | 13.0   | 13.0 | 13.0 |
</details>

(a）

![](images/c2f0efae1adcf7a340d653e02386c2adada9424d04dd686380176c8c795dbeb4.jpg)

<details>
<summary>line</summary>

| ρ    | XTOR-K | GAM-solver | GTC   | M3D-C1 | NOVA  | EFIT  |
|------|--------|------------|-------|--------|-------|-------|
| 0.00 | 0.92   | 0.92       | 0.92  | 0.92   | 0.92  | 0.92  |
| 0.05 | 0.91   | 0.91       | 0.91  | 0.91   | 0.91  | 0.91  |
| 0.10 | 0.90   | 0.90       | 0.90  | 0.90   | 0.90  | 0.90  |
| 0.15 | 0.89   | 0.89       | 0.89  | 0.89   | 0.89  | 0.89  |
| 0.20 | 0.90   | 0.90       | 0.90  | 0.90   | 0.90  | 0.90  |
| 0.25 | 0.95   | 0.95       | 0.95  | 0.95   | 0.95  | 0.95  |
| 0.30 | 1.15   | 1.15       | 1.15  | 1.15   | 1.15  | 1.15  |
| 0.35 | 1.17   | 1.17       | 1.17  | 1.17   | 1.17  | 1.17  |
</details>

（b）

![](images/2669758808fd7e5be4019aa5cc4d4fbd040f21236803526aa7e94a324d5b175a.jpg)

<details>
<summary>contour</summary>

| Method       | q   | R (m) Range | Z (m) Range |
| ------------ | --- | ----------- | ----------- |
| NOVA-K       | 1   | ~1.5–2.0    | ~-0.8–0.9   |
| GTC          | 1   | ~1.5–2.0    | ~-0.8–0.9   |
| XTOR-K       | 1   | ~1.5–2.0    | ~-0.8–0.9   |
| M3D-C1       | 1   | ~1.5–2.0    | ~-0.8–0.9   |
| GAM-solver   | 1   | ~1.5–2.0    | ~-0.8–0.9   |
| EFIT         | 1   | ~1.5–2.0    | ~-0.8–0.9   |
| LCFS         | 1   | ~1.5–2.0    | ~-0.8–0.9   |
| LCFS         | 2   | ~1.5–2.0    | ~-0.8–0.9   |
| LCFS         | 3   | ~1.5–2.0    | ~-0.8–0.9   |
| LCFS         | 4   | ~1.5–2.0    | ~-0.8–0.9   |
</details>

（c）

![](images/e8e316dd08a96e1af80312b88e3e681c1e77ca529563c532225f81ea86a38fe6.jpg)

<details>
<summary>line</summary>

| ρ    | XTOR-K | GTC   | M3D-C1 | NOVA  | GAM-solver | EFIT  |
|------|--------|-------|--------|-------|------------|-------|
| 0.0  | 80000  | 80000 | 80000  | 80000 | 80000      | 80000 |
| 0.2  | 75000  | 75000 | 75000  | 75000 | 75000      | 75000 |
| 0.4  | 50000  | 50000 | 50000  | 50000 | 50000      | 50000 |
| 0.6  | 25000  | 25000 | 25000  | 25000 | 25000      | 25000 |
| 0.8  | 10000  | 10000 | 10000  | 10000 | 10000      | 10000 |
| 1.0  | 0      | 0     | 0      | 0     | 0          | 0     |
</details>

(d）  
Figure 2. Features of the numerical equilibria used in all codes for the kink benchmark, reconstructed from the DIII-D shot #141216 at t = 1750 ms. (a) Safety factor profile (b) safety factor profile in the core. (c) Flux surfaces in the poloidal plane. (d) Total plasma pressure in $\mathrm { P a }$ .

Table 1. Comparison of the simulation models used for the code verification. PIC stands for particle in cell, GK for gyrokinetic, DKE for drift kinetic equation, and δ f /full- f stand for the simulation methods used to evolved respectively the perturbed or total distribution functions. 

<table><tr><td>Code</td><td>Formalism</td><td>Type</td><td>Fast ions</td><td>Thermal ions</td><td>Electrons</td></tr><tr><td>GAM-solver</td><td>Kinetic-MHD</td><td>Eigenvalue</td><td>Kinetic</td><td>Fluid</td><td>Fluid</td></tr><tr><td>GTC</td><td>Gyrokinetic</td><td>Initial value</td><td>PIC GK, δf</td><td>PIC GK, δf</td><td>DKE fluid-kinetic</td></tr><tr><td>M3D-C1</td><td>Kinetic-MHD</td><td>Initial value</td><td>PIC GK, δf</td><td>Fluid/PIC GK, δf</td><td>Fluid</td></tr><tr><td>NOVA-K</td><td>Kinetic-MHD</td><td>Eigenvalue</td><td>Kinetic</td><td>Fluid</td><td>Fluid</td></tr><tr><td>XTOR-K</td><td>Kinetic-MHD</td><td>Initial value</td><td>PIC kinetic, full-f</td><td>Fluid/PIC kinetic, full-f</td><td>Fluid</td></tr></table>

$$
\frac {\omega^ {2}}{v _ {\mathrm{A}} ^ {2}} \nabla_ {\perp} ^ {2} \phi + \mathbf {i B} _ {0} \cdot \nabla \left[ \frac {\nabla_ {\perp} ^ {2} (k _ {\parallel} \phi)}{B _ {0}} \right] + \mathbf {i b} _ {0} \tag {1}
$$

$$
\times \nabla (k _ {\parallel} \phi) \cdot \nabla \left(\frac {J _ {\parallel , 0}}{B _ {0}}\right) - \mathrm{i} \omega \mu_ {0} \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}} \cdot \nabla \delta P = 0.
$$

Here $\omega$ stands for the mode frequency, $v _ { \mathrm { A } }$ the Alfv´en speed, φ the electrostatic potential, $B _ { 0 }$ the equilibrium magnetic field, κ the magnetic curvature and $\delta P$ the perturbed plasma pressure. Note that this model incorporates the compressible magnetic perturbation $\delta B _ { \parallel }$ to maintain perpendicular force balance. The effects of the compressible magnetic perturbation $\delta B _ { \parallel }$ , which have been neglected in most of gyrokinetic simulations, can be very important even for modest beta when simulating low frequency MHD modes such as interchange and kink instabilities for realistic $\beta$ in existing and future tokamak plasmas [30–32, 44]. The same argument also holds for a broad class of long wavelength drift-Alfv´en waves [55, 56]. The plasma is isothermal in GTC fluid limit, which corresponds to a ratio of specific heat of $\Gamma = 1$ . The MHD codes yield almost the same results for the internal kink instability with $\Gamma = 5 / 3$ and Γ = 1, which allows a precise benchmark between gyrokinetic and MHD codes. It should be noted here that full plasma compressibility is retained in GTC when kinetic ions and non-adiabatic electrons are included.

![](images/ab4f3f718439e53dcfd114711487bd1892b7b200467e272cb7346e59abc5cda7.jpg)

<details>
<summary>line</summary>

| β = 2μ₀P_tot(0)/B₀² (%) | XTOR-K | GTC | NOVA | M3D-C1 | GAM-solver |
| ---------------------- | ------ | --- | ---- | ------ | ---------- |
| 1                      | 0      | 0   | 0    | 0      | 0          |
| 3                      | 0.7    | 1.6 | 1.2  | 1.1    | 1.6        |
| 4                      | 2.3    | 2.8 | 2.6  | 2.5    | 3.2        |
| 5.5                    | 4.5    | 4.1 | 4.3  | 4.2    | 4.9        |
</details>

Figure 3. On-axis beta-scan of the internal kink growth rate obtained from the different codes, in the ideal MHD limit. An excellent quantitative agreement is obtained between codes using MHD and gyrokinetic formalisms.

To ensure that a quantitative agreement is met in the code benchmark, $\textsf { a } \beta$ scan of the internal kink growth rate is performed. The total pressure profile ranges from a fourth to the full EFIT pressure. For all cases considered the q profile is kept constant by modifying accordingly the current profile used as input in CHEASE equilibrium reconstruction. This is done to vary as few significant parameters as possible, since the internal kink growth rate is very sensitive to the q profile shape. When only scanning the pressure profile, it is expected that the growth rate will monotonically increase with increasing pressure [1], the mode being unstable past a threshold beta value.

The growth rates obtained from the beta scan are displayed in figure 3. It can be observed qualitatively that for all codes, the growth rates do increase monotonically with the on-axis beta, and that the kink threshold is located near $\beta _ { \mathrm { a x i s } } \sim 1 \%$ . Quantitatively, an excellent agreement is obtained between all codes. The coefficients of variation $\mathrm { C V } _ { \gamma } = \sigma _ { \gamma } / \mu _ { \gamma }$ for each beta case are shown in table 2, where $\sigma _ { \gamma }$ stands for the standard deviation and $\mu _ { \gamma }$ the mean. The coefficient for the lowest pressure case is artificially high because this MHD equilibrium is close to the internal kink threshold, and therefore not included in table 2. Excluding this point, the coefficient average is 6.6%, with 2.9% for the experimental case. Since the ideal MHD limit is considered, the mode frequency is zero for all cases. In general, the internal kink mode frequency is the result of kinetic ion effects, such as their diamagnetic drift and the wave-particle resonance, which will be included in section 5.

Table 2. Coefficients of variations for the growth rates from all codes. 

<table><tr><td> $\beta_{axis}$ </td><td>2.8%</td><td>4.2%</td><td>5.6%</td></tr><tr><td> $CV_{\gamma}$ </td><td>12%</td><td>4.9%</td><td>2.9%</td></tr></table>

To complete the code verification, the mode structure of the internal kink with the experimental pressure is compared between the codes in figures 4 and 5. Figure 4 displays the electrostatic potential in the poloidal plane while figure 5 shows the poloidal harmonics of the electrostatic potential for the toroidal mode $n = 1$ . As it can be seen on these figures, an excellent agreement is obtained as well for the mode structures. In figure 4, a clear $m = 1$ structure, well confined inside the $q = 1$ surface, can be observed for all codes. The toroidal angle for each case has been adjusted to show the same phase between all codes. A subdominant $m = 2$ harmonic, confined inside the $q = 2$ surface, can also be identified in every simulation. These results are confirmed in figure 5, where it can be seen that the $m = 1$ harmonic is indeed dominant. The $m = 1$ electrostatic potential increases linearly until it peaks near $q = 1$ , which is consistent with linear theory. The position of the mode peak agrees well between the codes, with an average value of $\rho = 0 . 2 3$ and a variation coefficient of 3.9%. A subdominant $m = 2$ harmonic does exist in all simulations, with a peak amplitude ranging between 10% to 20% of the $m = 1$ mode peak amplitude. The differences in the $m = 2$ harmonic profile is explained by the fact that the codes of the benchmark use different coordinates system (Cartesian, Boozer, flux, equal arc, see appendix A), which leads to somewhat different sub-dominant m harmonics due to coupling with the dominant $m = 1$ harmonic. A similar comment applies for the $m = 0$ harmonic.

Two key physical elements have been identified as essential to obtain a valid code verification. The first element is the accurate calculation of the equilibrium current that drives the kink instability. In kinetic-MHD codes, the equilibrium current is directly obtained from the curl of the equilibrium magnetic field, without any approximations. Kinetic-MHD codes cannot run with inaccurate equilibrium current since the fields are not evolved perturbatively, the equilibrium fields need to respect the Grad–Shafranov equation explicitly. In gyrokinetic codes, the equilibrium current can also be calculated from the curl of the equilibrium magnetic field, which is typically taken as input from MHD equilibrium codes such as EFIT and CHEASE. However, the effects of the equilibrium current have been neglected (i.e. no kink drive) in most of the gyrokinetic codes, which typically only calculate perturbed current. For instabilities not mainly driven by equilibrium current, such an approximation is possible since only the perturbed fields are evolved in gyrokinetic simulations. Recently, GTC gyrokinetic simulations have incorporated effects of the equilibrium current in the simulations of the Alfv´en eigenmodes [23], kink [25] and tearing [26] modes. In GTC, the equilibrium current is directly derived from the curl of the magnetic field provided by EFIT or CHEASE, expressed in Boozer coordinates as

![](images/0a66ae97ed700c662eaba2e4bc26a3e36bbe74d35f829d329a38b7ed0bf60819.jpg)

<details>
<summary>contour</summary>

| R (m) | Z (m) | Value |
|-------|-------|-------|
| 1.5   | 0.0   | 0.8   |
| 1.5   | -0.2  | 0.6   |
| 1.5   | 0.2   | 0.4   |
| 1.5   | -0.4  | 0.2   |
| 1.5   | 0.6   | 0.0   |
| 1.5   | -0.8  | -0.2  |
| 2.0   | 0.0   | 0.8   |
| 2.0   | -0.2  | 0.6   |
| 2.0   | 0.2   | 0.4   |
| 2.0   | -0.4  | 0.2   |
| 2.0   | 0.6   | 0.0   |
| 2.0   | -0.8  | -0.2  |
| 1.5   | 0.8   | 0.8   |
| 1.5   | -0.6  | 0.6   |
| 1.5   | 0.4   | 0.4   |
| 1.5   | -0.2  | 0.2   |
| 1.5   | 0.0   | 0.0   |
| 1.5   | -0.2  | -0.2  |
| 1.5   | 0.4   | -0.4  |
| 1.5   | -0.6  | -0.6  |
| 1.5   | 0.8   | -0.8  |
| 1.5   | -0.8  | -1.0  |
| 2.0   | 0.8   | 0.8   |
| 2.0   | -0.6  | 0.6   |
| 2.0   | 0.4   | 0.4   |
| 2.0   | -0.2  | 0.2   |
| 2.0   | 0.0   | 0.0   |
| 2.0   | -0.2  | -0.2  |
| 1.5   | -0.8  | -0.8  |
| 1.5   | -1.0  | -1.0  |
| 2.0   | -1.0  | -1.0  |
| 1.5   | -1.2  | -1.2  |
| 1.5   | -1.4  | -1.4  |
| 1.5   | -1.6  | -1.6  |
| 1.5   | -1.8  | -1.8  |
| 1.5   | -2.0  | -2.0  |
| 1.5   | -2.2  | -2.2  |
| 1.5   | -2.4  | -2.4  |
| 1.5   | -2.6  | -2.6  |
| 1.5   | -2.8  | -2.8  |
| 1.5   | -3.0  | -3.0  |
| 1.5   | -3.2  | -3.2  |
| 1.5   | -3.4  | -3.4  |
| 1.5   | -3.6  | -3.6  |
| 1.5   | -3.8  | -3.8  |
| 1.5   | -4.0  | -4.0  |
| 1.5   | -4.2  | -4.2  |
| 1.5   | -4.4  | -4.4  |
| 1.5   | -4.6  | -4.6  |
| 1.5   | -4.8  | -4.8  |
| 1.5   | -5.0  | -5.0  |
| 1.5   | -5.2  | -5.2  |
| 1.5   | -5.4  | -5.4  |
| 1.5   | -5.6  | -5.6  |
| 1.5   | -5.8  | -5.8  |
| 1.5   | -6.0  | -6.0  |
| 1.5   | -6.2  | -6.2  |
| 1.5   | -6.4  | -6.4  |
| 1.5   | -6.6  | -6.6  |
| 1.5   | -6.8  | -6.8  |
| 1.5   | -7.0  | -7.0  |
| 1.5   | -7.2  | -7.2  |
| 1.5   | -7.4  | -7.4  |
| 1.5   | -7.6  | -7.6  |
| 1.5   | -7.8  | -7.8  |
| 1.5   | -8.0  | -8.0  |
| 1.5   | -8.2  | -8.2  |
| 1.5   | -8.4  | -8.4  |
| 1.5   | -8.6  | -8.6  |
| 1.5   | -8.8  | -8.8  |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...    |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ...   |
| ...    | ...    | ... nan|
| ...    | ...    | ... nan|
| ...    | ...    | ... nan|
| ...    | ...    | ... nan|
| ...    | ...    | ... nan|
| ...    | ...    | ... nan|
| ...    | ...    | ... nan|
| ...    | ...    | ... nan|
| ...    | ...    | ... nan|
| ...    | ...    | ... nan|
| ...    | ...    | ... nan|
</details>

(a）

![](images/0b2a0c5053324a06ad88550b8b2909bab2205e8c1395e6e396323d48d9603d2b.jpg)

<details>
<summary>contour</summary>

| R (m) | Z (m) | Value |
|-------|-------|-------|
| 1.5   | 0.0   | 0.8   |
| 1.5   | -0.2  | 0.6   |
| 1.5   | -0.4  | 0.4   |
| 1.5   | -0.6  | 0.2   |
| 1.5   | -0.8  | 0.0   |
| 1.5   | -1.0  | -0.2  |
| 2.0   | 0.0   | 0.8   |
| 2.0   | -0.2  | 0.6   |
| 2.0   | -0.4  | 0.4   |
| 2.0   | -0.6  | 0.2   |
| 2.0   | -0.8  | 0.0   |
| 2.0   | -1.0  | -0.2  |
</details>

(b）

![](images/cec68784690c5da7154238a1d1409d74da4ac605aeab54b1b96430c10b3eefb4.jpg)

<details>
<summary>contour</summary>

| R (m) | Z (m) | Value |
|-------|-------|-------|
| 1.5   | 0.0   | 0.8   |
| 1.5   | -0.2  | 0.6   |
| 1.5   | -0.4  | 0.4   |
| 1.5   | -0.6  | 0.2   |
| 1.5   | -0.8  | 0.0   |
| 1.5   | -1.0  | -0.2  |
| 2.0   | 0.0   | 0.8   |
| 2.0   | -0.2  | 0.6   |
| 2.0   | -0.4  | 0.4   |
| 2.0   | -0.6  | 0.2   |
| 2.0   | -0.8  | 0.0   |
| 2.0   | -1.0  | -0.2  |
</details>

（c）

![](images/d3de31aabd5555d64f4f308aedba6eb5f51dd8231f4b057bb6bc91a2f0722bb0.jpg)

<details>
<summary>contour</summary>

| R (m) | Z (m) | Value |
|-------|-------|-------|
| 1.5   | 0.0   | 0.8   |
| 1.5   | -0.2  | 0.6   |
| 1.5   | -0.4  | 0.4   |
| 1.5   | -0.6  | 0.2   |
| 1.5   | -0.8  | 0.0   |
| 1.5   | -1.0  | -0.2  |
| 2.0   | 0.0   | 0.8   |
| 2.0   | -0.2  | 0.6   |
| 2.0   | -0.4  | 0.4   |
| 2.0   | -0.6  | 0.2   |
| 2.0   | -0.8  | 0.0   |
| 2.0   | -1.0  | -0.2  |
</details>

(d）

![](images/a6b4b08dc61633304ade0aa88586e8596725ede6504a9e0958b3cd37fc2f3ec9.jpg)  
（e）  
Figure 4. Mode structure in the poloidal plane for the electrostatic potential φ from the different codes. The black lines correspond to the flux surfaces from q = 1 to q = 4. The electrostatic potential mode structure agrees very well between all codes used in the benchmark.

$$
\nabla \times \mathbf {B} _ {0} = \frac {\partial g}{\partial \psi} \nabla \psi \times \nabla \zeta + \left(\frac {\partial I}{\partial \psi} - \frac {\partial \delta}{\partial \theta}\right) \nabla \psi \times \nabla \theta , \tag {2}
$$

where $g , I , \delta$ stand respectively for the covariant toroidal, poloidal and radial components of the magnetic field. While $\delta = 0$ in the cylindrical geometry and in the $s - \alpha$ model for the high aspect-ratio tokamak with concentric circular crosssection [23, 25, 26], the component of the equilibrium current associated with the δ term in equation (2) cannot be neglected in general geometry. It corresponds to an essential toroidal correction associated with the radial component of the magnetic field in the Boozer coordinates, crucial for valid toroidal equilibria. The term associated with δ in equation (2) represents the poloidal variation of the equilibrium current, which maintains the self-consistency between the pressure and current drives for the MHD modes. We find that when this poloidal variation is artificially suppressed in GTC simulations, the internal kink growth rate increases by a factor of 4. The inclusion of the δ term in the equilibrium current is therefore essential for the code verification. In GTC, the δ term only appears in the equilibrium current, since this term is by definition removed from the Hamiltonian formulation on which GTC is based, where a specific change of variable to a new guiding center position removes this term, without any approximation in the magnetic geometry (see [57], section 3.2, P68, equation (3.16)).

![](images/e76e123de246530d57195884a8034e888661c4d32c38610064b3d89143c75292.jpg)

<details>
<summary>line</summary>

| q    | m=0  | m=1  | m=2  | m=3  | m=4  | m=5  | m=6  | m=7  |
|------|------|------|------|------|------|------|------|------|
| 1    | 0.0  | 1.0  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  |
| 2    | 0.0  | 0.0  | 0.1  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  |
| 3    | 0.0  | 0.0  | 0.15 | 0.05 | 0.0  | 0.0  | 0.0  | 0.0  |
| 4    | 0.0  | 0.0  | 0.1  | 0.1  | 0.05 | 0.0  | 0.0  | 0.0  |
| 5    | 0.0  | 0.0  | 0.05 | 0.15 | 0.1  | 0.05 | 0.0  | 0.0  |
| 6    | 0.0  | 0.0  | 0.05 | 0.15 | 0.15 | 0.1  | 0.05 | 0.05 |
| 7    | 0.0  | 0.0  | 0.05 | 0.15 | 0.2  | 0.15 | 0.1  | 0.1  |
| 8    | 0.0  | 0.0  | 0.05 | 0.15 | 0.25 | 0.2  | 0.15 | 0.15 |
| 9    | 0.0  | 0.0  | 0.05 | 0.15 | 0.3  | 0.25 | 0.2  | 0.2  |
| 10   | 0.0  | 0.0  | 0.05 | 0.15 | 0.35 | 0.3  | 0.25 | 0.25 |
| 11   | 0.0  | 0.0  | 0.05 | 0.15 | 0.4  | 0.35 | 0.3  | 0.3  |
| 12   | 0.0  | 0.0  | 0.05 | 0.15 | 0.45 | 0.4  | 0.35 | 0.35 |
| 13   | 0.0  | 0.0  | 0.05 | 0.15 | 0.5  | 0.45 | 0.4  | 0.4  |
| 14   | 0.0  | 0.0  | 0.05 | 0.15 | 0.55 | 0.5  | 0.45 | 0.45 |
| ... (approximate values) for q=1 to q=4 are not explicitly labeled in the chart.
</details>

![](images/27770782ac01a7ad0f3414768142bd7ae2112a245224540ab655cfc740ec0a41.jpg)

<details>
<summary>line</summary>

| q   | m=0  | m=1  | m=2  | m=3  | m=4  | m=5  | m=6  | m=7  |
|-----|------|------|------|------|------|------|------|------|
| 1   | 0.0  | 1.0  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  |
| 2   | 0.0  | 0.0  | 0.1  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  |
| 3   | 0.0  | 0.0  | 0.2  | 0.1  | 0.0  | 0.0  | 0.0  | 0.0  |
| 4   | 0.0  | 0.0  | 0.2  | 0.1  | 0.0  | 0.0  | 0.0  | 0.0  |
| 5   | 0.0  | 0.0  | 0.1  | 0.1  | 0.0  | 0.0  | 0.0  | 0.0  |
| 6   | 0.0  | 0.0  | 0.1  | 0.1  | 0.0  | 0.0  | 0.0  | 0.0  |
| 7   | 0.0  | 0.0  | 0.1  | 0.1  | 0.0  | 0.0  | 0.0  | 0.0  |
| >3  | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
</details>

![](images/7cd28df89f2dd0f40775975e341a452c02e12b217b0e26aacadf4e340441f99b.jpg)

<details>
<summary>line</summary>

| ρ    | m=0   | m=1   | m=2   | m=3   | m=4   | m=5   | m=6   | m=7   |
|------|-------|-------|-------|-------|-------|-------|-------|-------|
| 0.0  | 0.15  | 0.15  | 0.0   | 0.0   | 0.0   | 0.0   | 0.0   | 0.0   |
| 0.2  | 0.0   | 1.0   | 0.0   | 0.0   | 0.0   | 0.0   | 0.0   | 0.0   |
| 0.4  | 0.1   | 0.1   | 0.15  | 0.05  | 0.05  | 0.05  | 0.05  | 0.05  |
| 0.6  | 0.05  | 0.05  | 0.1   | 0.05  | 0.05  | 0.05  | 0.05  | 0.05  |
| 0.8  | 0.0   | 0.0   | 0.0   | 0.0   | 0.0   | 0.0   | 0.0   | 0.0   |
| 1.0  | 0.0   | 0.0   | 0.0   | 0.0   | 0.0   | 0.0   | 0.0   | 0.0   |
</details>

（c）

![](images/b54b21793d7ae72cd96a5d179d26cb6b95023c6a51a283610076c853a94c37a0.jpg)

<details>
<summary>line</summary>

| q    | m=0  | m=1  | m=2  | m=3  | m=4  | m=5  | m=6  | m=7  |
|------|------|------|------|------|------|------|------|------|
| 1    | 0.0  | 1.0  | 0.1  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  |
| 2    | 0.0  | 0.0  | 0.1  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  |
| 3    | 0.0  | 0.0  | 0.1  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  |
| 4    | 0.0  | 0.0  | 0.1  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  |
| 5    | 0.0  | 0.0  | 0.1  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  |
| 6    | 0.0  | 0.0  | 0.1  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  |
| 7    | 0.0  | 0.0  | 0.1  | 0.0  | 0.0  | 0.0  | 0.0  | 0.0  |
| >8   | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >9   | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >18  | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >28  | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >38  | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >48  | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >58  | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >68  | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >78  | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >88  | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >98  | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >188 | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >288 | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >388 | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >488 | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >588 | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >688 | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >788 | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >888 | <1   | <1   | <1   | <1   | <1   | <1   | <1   | <1   |
| >988+|
</details>

![](images/ce43cc5110983032f852cd5186dfe09455f7ecef0148a40ff7c06d5137a81a73.jpg)

<details>
<summary>line</summary>

| ρ    | m=0   | m=1   | m=2   | m=3   | m=4   | m=5   | m=6   | m=7   |
|------|-------|-------|-------|-------|-------|-------|-------|-------|
| 0.0  | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 |
| 0.2  | 0.050 | 1.000 | 0.010 | 0.010 | 0.010 | 0.010 | 0.010 | 0.010 |
| 0.4  | 0.020 | 0.100 | 0.050 | 0.050 | 0.050 | 0.050 | 0.050 | 0.050 |
| 0.6  | 0.010 | 0.050 | 0.020 | 0.020 | 0.020 | 0.020 | 0.020 | 0.020 |
| 0.8  | 0.015 | 0.025 | 0.015 | 0.015 | 0.015 | 0.015 | 0.015 | 0.015 |
| 1.0  | 0.025 | 0.015 | 0.015 | 0.015 | 0.015 | 0.015 | 0.015 | 0.015 |
</details>

（e）  
Figure 5. Radial mode structure of the electrostatic potential φ obtained from the different codes for different m harmonics, as a function of the normalized toroidal flux ρ. All harmonics are normalized by the maximum value of the m = 1 harmonic. The structure of the $m = 1$ harmonic agrees very well between all codes used in the benchmark. The dashed lines correspond to the flux surfaces from q = 1 to q = 4.

The second essential physical element is the inclusion of the compressible magnetic fluctuations $\delta B _ { \parallel } .$ , to recover the limit of full MHD rather than reduced MHD which neglects $\delta B _ { \parallel } .$ Both GTC and M3D-C1 are able to operate with or without $\delta B _ { \parallel }$ , but these fluctuations are intrinsically built in the other codes. When $\delta B _ { \parallel }$ is neglected, the internal kink mode is stable in both GTC and M3D-C1 simulations, for all on-axis beta cases. For this DIII-D experimental equilibrium, the on-axis beta is of order 5%, which means that the $\delta B _ { \parallel }$ effects can be very important even for this realistic $\beta$ value that is often considered as a low beta limit in many theory and simulations. In recent analytical work [44], the $\delta B _ { \parallel }$ contribution is shown to be strongly destabilizing for the internal kink instability in tokamak plasmas with finite beta, to the extent that internal kink modes are unlikely to be excited in reduced MHD. The numerical results obtained from this particular beta equilibrium in general geometry qualitatively agree with the analytical theory in the limit of circular flux surfaces and large aspect ratio. Therefore, compressible magnetic fluctuations cannot be neglected for the internal kink instability in general geometry for realistic beta plasmas. This is a well-known aspect as the $\delta B _ { \parallel }$ fluctuations are necessary for the minimization of the potential energy in the energy principle.

To further underline the importance of $\delta B _ { \parallel }$ fluctuations in our simulations, the perturbed parallel and perpendicular magnetic fields are displayed in the poloidal plane in figure 6. The mode structures of both perturbed quantities are found to be similar between all codes, and more importantly, the $\delta B _ { \parallel } / \mathrm { m a x } ( \delta B _ { \perp } )$ ) ratio is found to be also the same, about 25%.

# 4. Linear validation of internal kink simulations in MHD limit

Now that the code verification has been achieved, the simulation results obtained from XTOR-K and GTC are compared with the ECE measurements obtained from the DIII-D experiment. Electron temperature fluctuations are measured by a 40 channel radiometer that detects the second harmonic emission between 40–140 GHz [58].

As illustrated in figure 7, the simulated $\delta T _ { \mathrm { e } } / T _ { \mathrm { e } }$ mode structures obtained from the original EFIT equilibrium agree qualitatively with the ECE measurement. $\delta T _ { \mathrm { e } } / T _ { \mathrm { e } }$ relates closely to the MHD displacement that can be expressed as $\xi _ { \mathrm { r } } = \delta T _ { \mathrm { e } } / \partial _ { \mathrm { r } } T _ { \mathrm { e } }$ during the linear phase of the internal kink instability. One should note here that the eigenfunctions from linear simulations are compared with the the nonlinearly saturated experimental results. If fluid nonlinearities dominate the nonlinear phase, the nonlinear mode structure can depart significantly from the linear one. This will be the subject of a future work, as nonlinear effects are beyond the scope of this exercise.

![](images/199a67b33d116df6d41e67b3f3f676545e876249e825a810e52c6deb01ebdc18.jpg)  
(a)

![](images/5a5108bc64d42b2f7dbcaf93ec3f27e5b589400e7bffb6894a0700a22133e063.jpg)  
(b)

![](images/f6530c59fcb46dfa3825cf94a598bb8b16465af8f95265d6e7dd50bfc91cb2d3.jpg)

<details>
<summary>heatmap</summary>

| R (m) | Z (m) | Intensity |
|-------|-------|---------|
| 1.2   | -0.8  | 0.1     |
| 1.2   | -0.6  | 0.2     |
| 1.2   | -0.4  | 0.3     |
| 1.2   | -0.2  | 0.4     |
| 1.2   | 0.0   | 0.5     |
| 1.2   | 0.2   | 0.6     |
| 1.2   | 0.4   | 0.7     |
| 1.2   | 0.6   | 0.8     |
| 1.2   | 0.8   | 0.9     |
| 1.4   | -0.8  | 0.1     |
| 1.4   | -0.6  | 0.2     |
| 1.4   | -0.4  | 0.3     |
| 1.4   | -0.2  | 0.4     |
| 1.4   | 0.0   | 0.5     |
| 1.4   | 0.2   | 0.6     |
| 1.4   | 0.4   | 0.7     |
| 1.4   | 0.6   | 0.8     |
| 1.4   | 0.8   | 0.9     |
| 1.6   | -0.8  | 0.1     |
| 1.6   | -0.6  | 0.2     |
| 1.6   | -0.4  | 0.3     |
| 1.6   | -0.2  | 0.4     |
| 1.6   | 0.0   | 0.5     |
| 1.6   | 0.2   | 0.6     |
| 1.6   | 0.4   | 0.7     |
| 1.6   | 0.6   | 0.8     |
| 1.6   | 0.8   | 0.9     |
| 1.8   | -0.8  | 0.1     |
| 1.8   | -0.6  | 0.2     |
| 1.8   | -0.4  | 0.3     |
| 1.8   | -0.2  | 0.4     |
| 1.8   | 0.0   | 0.5     |
| 1.8   | 0.2   | 0.6     |
| 1.8   | 0.4   | 0.7     |
| 1.8   | 0.6   | 0.8     |
| 1.8   | 0.8   | 0.9     |
| 2.0   | -0.8  | 0.1     |
| 2.0   | -0.6  | 0.2     |
| 2.0   | -0.4  | 0.3     |
| 2.0   | -0.2  | 0.4     |
| 2.0   | 0.0   | 0.5     |
| 2.0   | 0.2   | 0.6     |
| 2.0   | 0.4   | 0.7     |
| 2.0   | 0.6   | 0.8     |
| 2.0   | 0.8   | 0.9     |
| 2.2   | -0.8  | 0.1     |
| 2.2   | -0.6  | 0.2     |
| 2.2   | -0.4  | 0.3     |
| 2.2   | -0.2  | 0.4     |
| 2.2   | 0.0   | 0.5     |
| 2.2   | 0.2   | 0.6     |
| 2.2   | 0.4   | 0.7     |
| 2.2   | 0.6   | 0.8     |
| 2.2   | 0.8   | 0.9     |
</details>

![](images/3cc1e4110332761cf7a2b8280e9f5e243649a9fb2c9caca43365741211c8e5b2.jpg)

<details>
<summary>heatmap</summary>

| R (m) | Z (m) | δ B_II / max(I δ B_⊥ I) |
|-------|-------|------------------------|
| 1.5   | 0.0   | 0.2                    |
| 1.5   | 0.2   | 0.1                    |
| 1.5   | 0.4   | 0.0                    |
| 1.5   | 0.6   | -0.1                   |
| 1.5   | 0.8   | -0.2                   |
| 1.5   | 1.0   | -0.3                   |
| 1.5   | 0.8   | -0.2                   |
| 1.5   | 0.6   | -0.1                   |
| 1.5   | 0.4   | 0.0                    |
| 1.5   | 0.2   | 0.1                    |
| 1.5   | 0.0   | 0.2                    |
| 1.5   | -0.2  | 0.1                    |
| 1.5   | -0.4  | 0.0                    |
| 1.5   | -0.6  | -0.1                   |
| 1.5   | -0.8  | -0.2                   |
| 1.5   | -1.0  | -0.3                   |
| 2.0   | 0.0   | 0.2                    |
| 2.0   | 0.2   | 0.1                    |
| 2.0   | 0.4   | 0.0                    |
| 2.0   | 0.6   | -0.1                   |
| 2.0   | 0.8   | -0.2                   |
| 2.0   | 1.0   | -0.3                   |
| 2.0   | 0.8   | -0.2                   |
| 2.0   | 0.6   | -0.1                   |
| 2.0   | 0.4   | 0.0                    |
| 2.0   | 0.2   | 0.1                    |
| 2.0   | 0.0   | 0.2                    |
| 2.0   | -0.2  | 0.1                    |
| 2.0   | -0.4  | 0.0                    |
| 2.0   | -0.6  | -0.1                   |
| 2.0   | -0.8  | -0.2                   |
| 2.0   | -1.0  | -0.3                   |
</details>

(d）

![](images/22f60049474e8fe68f85d7cde2292bc86dd28c6b176e4d04b9e8f778b9e23193.jpg)

<details>
<summary>heatmap</summary>

| R (m) | Z (m) | δ B_II / max(I δ B_⊥ I) |
|-------|-------|------------------------|
| 1.0   | -1.0  | 0.0                    |
| 1.0   | -0.8  | 0.0                    |
| 1.0   | -0.6  | 0.0                    |
| 1.0   | -0.4  | 0.0                    |
| 1.0   | -0.2  | 0.0                    |
| 1.0   | 0.0   | 0.0                    |
| 1.0   | 0.2   | 0.0                    |
| 1.0   | 0.4   | 0.0                    |
| 1.0   | 0.6   | 0.0                    |
| 1.0   | 0.8   | 0.0                    |
| 1.0   | 1.0   | 0.0                    |
| 1.5   | -1.0  | 0.0                    |
| 1.5   | -0.8  | 0.0                    |
| 1.5   | -0.6  | 0.0                    |
| 1.5   | -0.4  | 0.0                    |
| 1.5   | -0.2  | 0.0                    |
| 1.5   | 0.0   | 0.0                    |
| 1.5   | 0.2   | 0.0                    |
| 1.5   | 0.4   | 0.0                    |
| 1.5   | 0.6   | 0.0                    |
| 1.5   | 0.8   | 0.0                    |
| 1.5   | 1.0   | 0.0                    |
| 2.0   | -1.0  | 0.0                    |
| 2.0   | -0.8  | 0.0                    |
| 2.0   | -0.6  | 0.0                    |
| 2.0   | -0.4  | 0.0                    |
| 2.0   | -0.2  | 0.0                    |
| 2.0   | 0.0   | 0.0                    |
| 2.0   | 0.2   | 0.0                    |
| 2.0   | 0.4   | 0.0                    |
| 2.0   | 0.6   | 0.0                    |
| 2.0   | 0.8   | 0.0                    |
| 2.0   | 1.0   | 0.0                    |
| 2.5   | -1.0  | 0.0                    |
| 2.5   | -0.8  | 0.0                    |
| 2.5   | -0.6  | 0.0                    |
| 2.5   | -0.4  | 0.0                    |
| 2.5   | -0.2  | 0.0                    |
| 2.5   | 0.0   | 0.0                    |
| 2.5   | 0.2   | 0.0                    |
| 2.5   | 0.4   | 0.0                    |
| 2.5   | 0.6   | 0.0                    |
| 2.5   | 0.8   | 0.0                    |
| 2.5   | 1.0   | 0.0                    |
| 3.0   | -1.0  | 0.0                    |
| 3.0   | -0.8  | 0.0                    |
| 3.0   | -0.6  | 0.0                    |
| 3.0   | -0.4  | 0.0                    |
| 3.0   | -0.2  | 0.0                    |
| 3.0   | 0.0   | 0.0                    |
| 3.0   | 0.2   | 0.0                    |
| 3.0   | 0.4   | 0.0                    |
| 3.0   | 0.6   | 0.0                    |
| 3.0   | 0.8   | 0.0                    |
| 3.0   | 1.0   | 0.0                    |
| 3.5   | -1.0  | 0.0                    |
| 3.5   | -0.8  | 0.0                    |
| 3.5   | -0.6  | 0.0                    |
| 3.5   | -0.4  | 0.0                    |
| 3.5   | -0.2  | 0.0                    |
| 3.5   | 0.0   | 0.0                    |
| 3.5   | 0.2   | 0.0                    |
| 3.5   | 0.4   | 0.0                    |
| 3.5   | 0.6   | 0.0                    |
| 3.5   | 0.8   | 0.0                    |
| 3.5   | 1.0   | 0.0                    |
| 4.0   | -1.0  | 0.0                    |
| 4.0   | -0.8  | 0.0                    |
| 4.0   | -0.6  | 0.0                    |
| 4.0   | -0.4  | 0.0                    |
| 4.0   | -0.2  | 0.0                    |
| 4.0   | 0.0   | 0.15                   |
| 4.0   | 0.2   | -1    |
| 4,     | -1    | -1                     |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|           |       |                         |
|          nan|        nan|                         |
|          nan|        nan|                         |
|          nan|        nan|                         |
|          nan|        nan|                         |
|          nan|        nan|                         |
|          nan|        nan|                         |
|          nan|        nan|                         |
|          nan|        nan|                         |
|          nan|        nan|                         |
|          nan|        nan|                         |
|          nan|        nan|                         |
|          nan|        nan|                                         |
|          nan|        nan|                                         |
|          nan|        nan|                                         |
|          nan|        nan|                                         |
|          nan|        nan|                                         |
|          nan|        nan|                                         |
|          nan|        nan|                                         |
|          nan|        nan|                                         |
|          nan|        nan|                                         |
|          nan|        nan|                                         |
|          nan|        nan|                                         |
|          nan|        nan|                                         (note: this is not explicitly provided in the code.)      |

The contour lines represent the level of the parameter variation for each parameter value (q = q=1 to q=4). The color scale ranges from -1 to +1, and the label 'edge' indicates the edge of the curve.
</details>

（e）

![](images/9ae677435ec64501dc79b8a48d5f278498cdfbf70f4cf64bfd19c6724ee04b57.jpg)

<details>
<summary>heatmap</summary>

| R (m) | Z (m) | δ B_II / max(I δ B_⊥ I) |
|-------|-------|------------------------|
| 1.2   | 0.8   | 0.0                    |
| 1.4   | 0.6   | 0.0                    |
| 1.6   | 0.4   | 0.0                    |
| 1.8   | 0.2   | 0.0                    |
| 2.0   | 0.0   | 0.0                    |
| 2.2   | -0.2  | 0.0                    |
</details>

(f）  
Figure 6. Mode structure in the poloidal plane for shear magnetic perturbation δB (upper panels) and compressible magnetic perturbation $\delta B _ { \parallel }$ (lower panels) from the different codes. The black contours correspond to the flux surfaces from q = 1 to q = 4.

The profiles are normalised by their maximum value to compare quantitatively the mode structures, without considering the saturation physics. A clear m = 1 harmonic is present in each mode structure, with positive and negative perturbed electron temperature located asymmetrically across the magnetic axis. Satellite higher m harmonics can also be observed since the mode structure does not vanish after peaking near the q = 1 surface. However, a quantitative agreement is not obtained between simulations and the experiment, since the mode structure peaks at different locations.

Given that the overall simulated mode structure seems to be only shifted compared to the experimental one, the quantitative mismatch probably comes from the uncertainty of the q = 1 position in the reconstructed EFIT equilibrium. The EFIT equilibrium is reconstructed using magnetics, MSE, and kinetic pressure data. The original equilibrium is in good agreement with the magnetics data (reduced chi-squared approximately unity), excellent agreement with the MSE data (reduced chi-squared well below unity), and good agreement with the pressure data. The computed flux surfaces have the same electron temperature on both sides of the magnetic axis. To obtain better agreement with the simulated mode structure, a new equilibrium is computed by moving the $q = 1$ fluxsurface slightly (within experimental uncertainty) inward to $\rho = 0 . 1 6$ . This inward-shifted equilibrium is in better agreement with the magnetics data and equally good agreement with the pressure and $T _ { \mathrm { e } }$ data but the fit to the MSE data is relatively poor (reduced chi-squared $\sim 2 )$ , so this reconstruction strains the limits of plausibility. Nevertheless, a new MHD equilibrium is created from CHEASE with this new q profile, keeping the last closed flux surface unchanged. However, the total pressure had to be changed as well because the internal kink instability was not excited using the original EFIT total pressure. With the original pressure profile and the modified q profile, the pressure gradient is almost flat in the entire q = 1 volume, as displayed in figure 8(b), which is not favorable to trigger the internal kink in analytical theory [1]. The pressure gradient therefore needs to be increased to excite the kink.

![](images/2b7f8a9b16ae1290253d53596bc4a365a938532e6002a24add078b8e8629864f.jpg)

<details>
<summary>line</summary>

| R (m) | GTC, shifted inward q=1 | XTOR-K, shifted inward q=1 | GTC, original equilibrium | XTOR-k, original equilibrium | ECE measurement |
|-------|--------------------------|----------------------------|---------------------------|------------------------------|-----------------|
| 1.4   | ~0.2                     | ~0.1                       | ~0.0                      | ~0.0                         | ~0.0            |
| 1.5   | ~0.15                    | ~0.05                      | ~-0.05                    | ~-0.05                       | ~0.0            |
| 1.6   | ~0.1                     | ~0.1                       | ~0.8                      | ~0.9                         | ~0.3            |
| 1.7   | ~0.9                     | ~0.95                      | ~0.7                      | ~0.8                         | ~0.95           |
| 1.8   | ~0.0                     | ~0.0                       | ~-0.2                     | ~-0.2                        | ~-0.2           |
| 1.9   | ~-0.9                    | ~-0.8                      | ~-0.6                     | ~-0.6                        | ~-0.6           |
| 2.0   | ~0.2                     | ~-0.3                      | ~-0.4                     | ~-0.4                        | ~0.2            |
| 2.1   | ~0.1                     | ~-0.2                      | ~-0.2                     | ~-0.2                        | ~0.1            |
| 2.2   | ~0.0                     | ~-0.1                      | ~-0.1                     | ~-0.1                        | ~0.0            |
</details>

Figure 7. Normalized perturbed electron temperature $\delta T _ { \mathrm { e } } / T _ { \mathrm { e } }$ against the major radius R, obtained from GTC and XTOR-K MHD simulations (blue and red lines), and from the ECE measurement of the 21 kHz n = 1 mode (black solid circle with error bar). Dotted lines correspond to MHD simulations using the original EFIT equilibrium, and solid lines to the modified EFIT equilibrium with the q = 1 flux-surface shifted inward, see figure 8. The error bars are inferred from the random error in an ensemble of five Fourier transforms centered at 1750 ms.

As shown in figure 8(b), more than half of the total pressure comes from fast ions. Given that the experimental measurement errors on the fast ion pressure are non-negligible at the core plasma, the on-axis total pressure profile may have been underestimated in the original equilibrium reconstruction. Instead of the original EFIT pressure profile, the TRANSP total pressure is used for the new MHD equilibrium, which corresponds to the upper bound of the experimental pressure, which represents the sum of the pressures from the different plasma species. The new MHD equilibrium is then another physical alternative to the original one, a certain range of equilibria being plausible due to the non-negligible error bars of the measurements at the core plasma.

Using the modified MHD equilibrium, a reasonable agreement is obtained between the simulated and the experimental mode structures. On the high field side the agreement is excellent, while there is a slight mismatch for the mode peak on the low field side, still acceptable considering the error bars on the ECE measurement. Towards the plasma edge the mode structure differs between the simulations and the experiment. Finite mode structure near the edge is due to small but finite higher m harmonics. A small structure also appears on the ECE measurement at the magnetic axis, which is not recovered by GTC and XTOR-K simulations. Given that the ECE measurement has a resolution length of 1.5 cm at the magnetic axis, this small structure could be a measurement artefact. It could also be attributed to the 1, 1 helicoidal shift of the magnetic axis that arises nonlinearly for the internal kink instability. However, as we have not treated the nonlinear physics, we leave this discussion for future work.

Both gyrokinetic and kinetic-MHD codes have therefore been partially validated in the limit of ideal MHD against ECE measurement from DIII-D. As expected from linear theory, the internal kink is very sensitive to parameters such as the pressure and q profiles in the core. The experimental uncertainties in this zone make the internal kink difficult to reproduce from a traditional EFIT reconstruction. Kinetic-MHD and gyrokinetic simulations can therefore also be used to provide a more precise localization of some key parameters for the internal kink instability such as the position of the q = 1 flux-surface. A full validation between simulations and experimental results will require to include all ion kinetic effects and nonlinear physics in gyrokinetic and kinetic-MHD simulations. This is beyond the scope of the present study, and will be treated in a future work.

![](images/45432cb61a0c1f65755a37f92cb80072e4fb64688aea51bc70ab32e483d284db.jpg)

<details>
<summary>line</summary>

| ρ    | Original q profile | Inward-shifted q profile |
|------|--------------------|--------------------------|
| 0.00 | 0.92               | 0.93                     |
| 0.05 | 0.91               | 0.94                     |
| 0.10 | 0.90               | 0.96                     |
| 0.15 | 0.89               | 0.98                     |
| 0.20 | 0.90               | 1.02                     |
| 0.25 | 0.95               | 1.10                     |
| 0.30 | 1.15               | 1.18                     |
</details>

(a）

![](images/d130049d4784c56c2d8218aa31075f63609e99a90478a531cb544e15474b21f4.jpg)

<details>
<summary>line</summary>

| ρ    | TRANSP total pressure (×10⁴ Pa) | Original EFIT total pressure (×10⁴ Pa) | TRANSP fast ion pressure (×10⁴ Pa) | TRANSP thermal ion pressure (×10⁴ Pa) |
|------|----------------------------------|----------------------------------------|------------------------------------|---------------------------------------|
| 0.0  | 10.5                             | 8.0                                    | 5.0                                | 2.0                                   |
| 0.2  | 9.0                              | 7.5                                    | 4.5                                | 1.8                                   |
| 0.4  | 6.0                              | 5.0                                    | 2.5                                | 1.0                                   |
| 0.6  | 3.0                              | 2.5                                    | 1.0                                | 0.5                                   |
| 0.8  | 1.0                              | 1.0                                    | 0.5                                | 0.2                                   |
| 1.0  | 0.0                              | 0.0                                    | 0.0                                | 0.0                                   |
</details>

(b)   
Figure 8. Comparison of (a) the q profiles and (b) the total pressure profiles between the original and inward-shifted EFIT reconstructions. The TRANSP total pressure is used with the inward-shifted q profile to excite the internal kink instability.

# 5. Kinetic effects of thermal plasmas on internal kink instability

The V & V of kinetic-MHD and gyrokinetic codes in the ideal MHD limit constitutes a necessary step before kinetic effects can be studied in gyrokinetic simulations of macroscopic instabilities. So far, large scale kinetic-MHD instabilities such as the fishbone mode have mostly been analysed numerically thanks to nonlinear codes relying on a MHD formalism [59–61]. In these codes, some kinetic effects can be added by including pressure/current moments in the MHD momentum equation. A comparison with results obtained from a gyrokinetic formalism is therefore interesting since the kinetic-MHD formalism does not include the kinetic Alfv´en wave, parallel Landau damping and drift-wave physics when two-fluid effects, and more specifically a finite parallel electric field, are not retained in the MHD equations. It should however be noted that the kinetic-MHD formalism can include this physics with two-fluid effects, as shown in [62].

In this paper, comparisons between initial values kinetic-MHD codes (M3D-C1, XTOR-K) and gyrokinetic codes (GTC) are presented. As mentioned above, two-fluid effects and off-diagonal terms of the pressure/current tensor are not considered in the kinetic-MHD codes, removing the kinetic Alfv´en wave, parallel Landau damping and drift-waves physics. These effects are present by default in GTC simulations, where the ion gyrokinetic equation [18] is solved using the particle method [19]. The electron drift kinetic equation (DKE) is solved using the fluid-kinetic hybrid model [34, 63], where the perturbed electron distribution function is expanded order by order. In the lowest order, electron response is adiabatic and thus reduced to the massless fluid. Electron kinetic effects are then incorporated in the higher order non-adiabatic responses.

The physical models used between the gyrokinetic code and kinetic-MHD codes with kinetic effects are therefore different, which implies that results may qualitatively differ. Moreover, out of simplicity, isotropic Maxwellian distribution functions were used to describe kinetic species. While this is reasonable for thermal ions and electrons, this is not the case for energetic particles. The fast ion distribution in this DIII-D discharge was obtained via co-passing beam injection; it then departs significantly from an isotropic one. As a result, kinetic effects of fast ions have not been included in this study and are left for future work.

Kinetic effects of bulk ions and electrons on the internal kink instability are included one after the other in order to isolate their individual effects. XTOR-K treats kinetic ions with a 6D phase-space dynamics, while M3D-C1 and GTC use a 5D guiding center model. Thermal ion density and temperature profiles are obtained from experimental measurements. A thermal ion temperature scan for the internal kink growth rate is performed, as displayed in figure 9(a), ranging from $T _ { \mathrm { i } } = 0$ up to the measured ion temperature. In each case, the electron temperature is adjusted so that the total plasma pressure is kept unchanged. This allows to single out thermal ion kinetic effects. Profiles for the ions and electrons are provided in figure 9(b). The on-axis parameters for thermal ions and electrons are $n _ { \mathrm { i , 0 } } = n _ { \mathrm { e , 0 } } = 4 . 8 8 \times 1 0 ^ { 1 9 } \ \mathrm { m } ^ { - 3 } , \ T _ { \mathrm { i , 0 } } = 2 . 8$ keV, $T _ { \mathrm { e } , 0 } = 7 . 6$ keV, Z = 1.48, $m _ { \mathrm { i } } = 2 m _ { \mathrm { p } }$ where $m _ { \mathrm { p } }$ is the proton mass, the ion–ion collision frequency is $\nu _ { \mathrm { i i } } = \dot { 9 } . 7 \times 1 0 ^ { 2 } ~ \mathrm { s ^ { - 1 } }$ . For these parameters, the average bounce frequency of thermal ions can be estimated as $\omega _ { \mathrm { b , i } } \sim 4 . 0 \times 1 0 ^ { 4 } \mathrm { s } ^ { - 1 }$ . The thermal ions therefore lie in the banana regime since ${ \nu _ { \mathrm { i i } } } \ll \omega _ { \mathrm { b } }$ . Since electron temperature is higher than the ion temperature, the electrons also lie in the banana regime. No collision effects are taken into account in both gyrokinetic and kinetic-MHD simulations. Toroidal plasma rotation is not retained in all simulations, since the equilibrium shearing rate is four times lower than the internal kink growth rate in the ideal MHD limit. In these gyrokinetic/kinetic-MHD simulations, the internal kink has a finite mode frequency for all cases, but it is in most cases much smaller than the growth rate, and therefore too low to be measured precisely with these initial value codes in reasonable simulation time. For the case $T _ { \mathrm { i } } = T _ { \mathrm { i , t r a n s p } } ,$ the mode frequency obtained by GTC is of order $\omega \sim 4 \times 1 0 ^ { 4 }$ rad $\mathrm { s } ^ { - 1 }$ , somewhat higher than the ion diamagnetic frequency $\omega _ { * , \mathrm { i } } = 2 . 4 1 \times 1 0 ^ { 4 }$ rad $\mathrm { s } ^ { - 1 }$ .

![](images/f1bbf874d7f6f986a92f07412d5a5e6370690457ada980670d92fe25afdde9ca.jpg)

<details>
<summary>line</summary>

| T_i,0 / T_i,TRANSP | M3D-C1 | XTOR-K | GTC with FLR effects | GTC without FLR effects | GTC, FLR + flat T_i gradient |
| ------------------ | ------ | ------ | -------------------- | ---------------------- | ---------------------------- |
| 0                  | 41000  | 44000  | 36000                | 36000                  | 36000                        |
| 0.2                | 32000  | 40000  | 45000                | 44000                  | 40000                        |
| 0.4                | 29000  | 36000  | 45000                | 45000                  | 37000                        |
| 0.6                | 28000  | 33000  | 45000                | 45000                  | 35000                        |
| 0.8                | 26000  | 29000  | 47000                | 45000                  | 33000                        |
| 1.0                | 24000  | 24000  | 50000                | 45000                  | 32000                        |
</details>

![](images/65f627ff16d2ad0c907ef81eab47a24275286229f8ae7e2f214ad7e9863b13ac.jpg)

<details>
<summary>line</summary>

| ρ    | P_tot, original EFIT | P_i,TRANSP | P_e   |
|------|----------------------|------------|-------|
| 0.0  | 80000                | 20000      | 60000 |
| 0.2  | 75000                | 18000      | 58000 |
| 0.4  | 50000                | 12000      | 35000 |
| 0.6  | 25000                | 6000       | 15000 |
| 0.8  | 5000                 | 2000       | 3000  |
| 1.0  | 1000                 | 500        | 1000  |
</details>

(b)   
Figure 9. (a) Thermal ion temperature scan for the internal kink growth rate obtained from M3D-C1, XTOR-K and GTC. (b) Pressure profiles for thermal electrons and ions. The thermal ion pressure is taken from TRANSP simulations, the electron pressure profile is defined such that the sum of electron and ion pressures adds up to the total pressure obtained from original EFIT pressure.

As illustrated in figure 9(a), kinetic thermal ions have stabilizing effects on the internal kink instability in kinetic-MHD simulations. M3D-C1 and XTOR-K agree both qualitatively and quantitatively on the kink growth rate. This stabilizing effect is probably due to trapped thermal ions that are known to provide a stabilizing contribution to the energy principle through both the $\delta W _ { \mathrm { k } }$ term [10] and the ion inertial enhancement [5] (or neoclassical polarization [11]). Diamagnetic effects from thermal ions only contribute weakly to the stabilization, as $\omega _ { * , \mathrm { i } } ^ { 2 } / 4 \ll \gamma _ { \mathrm { M H D } } ^ { 2 } .$ , where $\gamma _ { \mathrm { M H D } }$ is the internal kink growth rate in the ideal MHD limit. If $\delta W _ { \mathrm { k } } ,$ the thermal ions kinetic contribution is considered negligible, the kink growth rate yields $\gamma = \sqrt { \gamma _ { \mathrm { M H D } } ^ { 2 } - \omega _ { * , \mathrm { i } } ^ { 2 } / 4 }$ [64]. On the other hand, gyrokinetic simulations find that kinetic thermal ions have a destabilizing effect with increasing temperature. A possible explanation could be that the thermal ion gradient brings an additional drive to the internal kink mode, as it does for the drift-wave instabilities. This effect is only present in the gyrokinetic formalism incorporating driftwave and kinetic shear Alfv´en wave physics associated with finite parallel electric field. It can also be noted that finite Larmor radius (FLR) effects provide a finite destabilization effect with increasing ion temperature.

To verify this additional instability drive by the ion temperature gradient, GTC simulations with flat thermal ion temperature are therefore performed, while keeping the total pressure profile unchanged. A temperature scan with uniform ion temperature is displayed in figure $9 ( a )$ . It can be seen that with a flat ion temperature profile, gyrokinetic thermal ions have a stabilizing effect on the internal kink, which is similar to the results obtained in kinetic-MHD simulations. A quantitative agreement cannot be achieved because with the flat ion temperature profile, the dominant stabilising contribution from the $\delta W _ { \mathrm { k } }$ term decreases, as the $| \nabla p _ { \mathrm { i } } |$ is now smaller. Yet this kinetic stabilization is not fully suppressed, as it would have been the case if the stabilization would have been mostly brought by the ion diamagnetic rotation, since for this case $\nabla p _ { \mathrm { i } } \approx n _ { \mathrm { i } } \nabla T _ { \mathrm { i } }$ . This probably explains why the stabilization is lower in GTC simulations with $\nabla T _ { \mathrm { i } } = 0$ . The thermal ion pressure could not be kept constant by imposing $\nabla T _ { \mathrm { i } } = 0$ 号 as a change in $T _ { \mathrm { i } }$ cannot be compensated by a change in $n _ { \mathrm { i } }$ since the ion density profile is required to be the same as the electron density profile to preserve quasi-neutrality. Yet, the qualitative agreement between gyrokinetic and kinetic-MHD simulations indicates that the same physical mechanisms, leading to kink stabilization, are present in both formalisms. In the energy/pitch-angle diagram $( E , \lambda = \mu B _ { 0 } / E )$ , considering all $P _ { \varphi } { \mathrm { : } }$ , resonant phase space structures can be observed for trapped particles in both kinetic-MHD and gyrokinetic simulations, confirming the kinetic nature of the kink stabilization. Even with this flat temperature profile and in the limit of $T _ { \mathrm { i } } \to 0$ , the kink growth rate from the gyrokinetic simulation is slightly larger than that from the ideal MHD simulation, which is due to the finite parallel electric field (i.e. kinetic shear Alfv´en wave). These results show that the inclusion of drift-wave and kinetic shear Alfv´en wave physics is necessary to capture all kinetic effects in the dynamics of macroscopic instabilities.

The mode structure of the internal kink instability obtained from GTC and M3D-C1 simulations with kinetic thermal ions is shown in figure 10. The simulation domain used for gyrokinetic simulations with GTC is slightly smaller than for fluid simulations, with $\psi _ { \mathrm { e d g e } } = 0 . 8 \psi _ { \mathrm { l c f s } }$ where $\psi _ { \mathrm { e d g e } }$ is the edge flux surface of the simulation domain. The kink growth rate decreases slightly due to the smaller edge flux surface, which is chosen to avoid numerical instabilities at the edge plasma. The internal kink mode structure in both GTC and M3D-C1 simulations with kinetic thermal ions is similar to the one obtained in the ideal MHD limit. The overall mode structure in the poloidal plane is the same as in figures 4(b) and (c). The m = 1 harmonic of the electrostatic potential is however slightly broadened with kinetic thermal ions in GTC simulations according to figure 10(c).

![](images/a33963d28dfd6a388658b561b639f7d7d8d5718967327f42042f54046fcdd5bf.jpg)  
Figure 10. (a) and (b) Electrostatic potential of the internal kink in the poloidal plane and (c) and (d) poloidal harmonics of the $n = 1$ electrostatic potential with gyrokinetic ions.

The thermal ion temperature scan in figure 9(a) was performed with and without the inclusion of trapped electron kinetic effects in GTC simulations. Trapped electrons were found to have no effects on the internal kink growth rate and frequency, nor on its mode structure. It can therefore be concluded that trapped electrons do not play a role in the internal kink linear dynamics.

# 6. Conclusion and perspectives

The DIII-D discharge #141216 is used in this paper to carry out a verification and linear validation study on the internal kink instability for gyrokinetic and kinetic-MHD codes. The EFIT reconstruction of the experimental discharge is reprocessed through the equilibrium solver CHEASE in order to provide an identical input for all codes, which is crucial for a precise benchmark. An excellent quantitative agreement is obtained between all codes for the internal growth rate in the ideal MHD limit. The mode structures between all codes also agree very well, with a dominant $n = m = 1$ harmonic emerging in all cases. Several physical elements are identified as essential to obtain a quantitative agreement between gyrokinetic and kinetic-MHD codes. The equilibrium current used in gyrokinetic codes needs to be calculated precisely by including δ, the radial covariant component of the magnetic field, the poloidal variations of the equilibrium current being often discarded in gyrokinetic codes, even though they have an important effect on low-n MHD modes. The second essential physical element is the inclusion of compressible magnetic fluctuations $\delta B _ { \parallel }$ . The internal kink is found stable in both GTC and M3D-C1 simulations when $\delta B _ { \parallel }$ is artificially suppressed. This result is consistent with recent analytical work [44] showing that neglecting the $\delta B _ { \parallel }$ contribution has a strong stabilizing effect on the internal kink instability, to the extent that kink modes are unlikely to be recovered in the reduced MHD limit.

Linear simulation results obtained from GTC and XTOR-K in the limit of ideal MHD are then compared against experimental measurements. The simulated $\delta T _ { \mathrm { e } } / T _ { \mathrm { e } }$ mode structures are found to be in reasonable agreement with the ECE measurements after adjustment of the $q = 1$ position in the equilibrium reconstruction. This constitutes a partial validation in the linear limit, that will need to generalised in a future study by including kinetic effects for all ion species and nonlinear effects. The equilibrium reconstruction being subject to uncertainties, especially at the core plasma where experimental measurements are the most challenging, gyrokinetic/kinetic-MHD simulations can therefore be used to constrain some key parameters such as the $q = 1$ position.

After the verification and linear validation of internal kink simulations in the ideal MHD limit, the kinetic effects of thermal ions and electrons are investigated using the initial value codes GTC, M3D-C1 and XTOR-K. Kinetic thermal ions are found to have stabilizing effects in kinetic-MHD simulations, where growth rates obtained between M3D-C1 and XTOR-K quantitatively agree with each other. Kinetic thermal ions are however destabilizing in gyrokinetic GTC simulations, due to an additional drive brought by the thermal ion temperature gradient and the finite parallel electric field. Trapped electrons are not observed to have any effects on the internal kink mode.

Future work focused on the fishbone instability in ITER scenarios and related DIII-D discharges will be conducted with realistic fast ion distributions. Both the present kink V & V and the future fishbone V & V studies constitute essential steps towards comprehensive GTC simulations describing realistically all channels for plasma confinement properties and energetic particle transport in burning plasmas. Such simulations will be able to accurately predict alpha particle transport, critical for ITER experiments.

# Acknowledgments

The authors would like to thanks Liu Chen for helpful discussions. This work is supported by the US Department of Energy (DOE) SciDAC project ISEP, and used resources of the Oak Ridge Leadership Computing Facility at Oak Ridge Natinal Laboratory (DOE Contract No. DE-AC05-00OR22725) and the National Energy Research Scientific Computing Center (DOE Contract No. DE-AC02-05CH11231). It is also funded by the US Department of Energy (DOE) under contract No. DE-AC02-09CH11466. This research used the Traverse cluster at Princeton University. This study is partially based upon work using the DIII-D National Fusion Facility, a DOE Office of Science user facility, under Awards DE-FC02-04ER54698 and DE-SC0020337. This work has been carried out within the framework of the EUROfusion Consortium and has received funding from the Euratom research and training programme 2014–2018 and 2019–2020 under Grant Agreement No. 633053. The views and opinions expressed herein do not necessarily reflect those of the European Commission. We benefited from HPC resources of CINES from GENCI (Projects No. 0510813) and the PHYMATH mesocenter at Ecole Polytechnique. This report was prepared as an account of work sponsored by an agency of the United States Government. Neither the United States Government nor any agency thereof, nor any of their employees, makes any warranty, express or implied, or assumes any legal liability or responsibility for the accuracy, completeness, or usefulness of any information, apparatus, product, or process disclosed, or represents that its use would not infringe privately owned rights. Reference herein to any specific commercial product, process, or service by trade name, trademark, manufacturer, or otherwise does not necessarily constitute or imply its endorsement, recommendation, or favoring by the United States Government or any agency thereof. The views and opinions of authors expressed herein do not necessarily state or reflect those of the United States Government or any agency thereof

# Appendix A. Simulations models and setups

# A.1. Gyrokinetic model

A.1.1. GTC. GTC [24, 34, 47] is a global nonlinear gyrokinetic code employing a PIC module to describe gyrokinetic ions and electrons with both $\delta f$ and full- f methods. Ion species are described with gyrokinetic equations, while the electron dynamics is obtained from the DKE. The DKE can either be solved with a conservative scheme preserving the tearing parity [65], or with a fluid-kinetic formulation [34] removing the tearing parity by expanding the perturbed electron distribution function into the adiabatic contribution at the lowest order, and non-adiabatic effects at the higher orders. The MHD limit can be recovered by neglecting ion kinetic effects and only considering adiabatic electrons. The perturbed electromagnetic field is obtained from the gyrokinetic Poisson equation and Ampère’s law. The compressional component of magnetic perturbation $\delta B _ { \parallel }$ has been implemented in GTC using gyrokinetic perpendicular Ampere’s law [29], which reduces to the perpendicular force balance in the long wavelength limit. The $\delta B _ { \parallel }$ effect can be important for kink instability since it cancels out the stabilizing ‘drift-reversal’ effects of the guiding center grad-B drifts associated with the perpendicular diamagnetic current in finite- $\cdot \beta$ plasmas. An artificial stabilizing effect can be introduced when $\delta B _ { \parallel }$ is turned off in the simulation since the perpendicular force balance is not enforced anymore. GTC has been originally used to study microturbulence in tokamak plasmas [24] before being applied to Alfv´en type meso-scales instabilities [45, 46, 66] and more recently large scale kinetic-MHD instabilities [25–28]. In this paper, the fluid–electron model is used to solve the electron DKE. At lowest order, with only adiabatic electrons, the limit of ideal full MHD is obtained in section 3. Higher orders are then retained in section 5 to recover kinetic effects of trapped electrons. Kinetic thermal ions are also included in section 5. All kinetic species are described using isotropic Maxwellian distributions without equilibrium rotation. The whole simulation domain is used for ideal MHD simulations, while simulations with kinetic species use $\rho \in [ 0 , 0 . 8 ]$ to avoid numerical instabilities. Dirichlet boundary conditions are applied at the center of the poloidal mesh and at the plasma boundary. The time step size is $t = 0 . 0 4 5 \tau _ { \mathrm { A } }$ , where $\tau _ { \mathrm { A } } = V _ { \mathrm { A } } / R _ { 0 }$ is the Alfv´en time, with $V _ { \mathrm { { A } } }$ the Alfv´en speed and $R _ { 0 }$ the major radius. GTC uses Boozer coordinates and global field-aligned mesh [47, 67] for the kink simulations. The radial and poloidal grid size spacings are respectively $\Delta r / \rho _ { \mathrm { i } } \sim 3 . 8 , r \Delta \theta \rho _ { \mathrm { i } } \sim 7 . 5$ , where $\rho _ { \mathrm { i } }$ is thermal ion Larmor radius, and 24 grid points are used in the parallel direction. For each kinetic species, 200 marker particles are used per cell.

# A.2. Kinetic-MHD hybrid models

A.2.1. GAM-solver. General Alfv´enic Mode solver (GAMsolver) is a newly developed eigenvalue code for solving the dispersion relation of various drift-Alfv´enic modes in experimental geometry. The perturbed fields in GAM-solver are represented using Fourier series expansion in poloidal and toroidal directions, and the finite difference method in the radial direction and spectral method in poloidal and toroidal directions are applied to construct the operator matrices. In current progress, the MHD module in GAM-solver builds on the reduced ideal MHD model using slow sound approximation [41] and the drift and resistive MHD model with full plasma compressibility [41], which have been verified with Alfv´en eigenmode, kink mode and kinetic ballooning mode physics [41]. The gyrokinetic module in GAM-solver is based on well-circulating and deeply trapped approximations, which has been successfully applied to explain the energetic electron excitation of Alfv´en eigenmodes observed in EAST experiments recently [40]. For the simulation results of ideal kink mode in present work, the fully ideal MHD model in GAMsolver is used to be consistent with other codes on ideal kink mode physics, which includes the MHD vorticity equation with geodesic compressibility [39], and the parallel sound wave compressibility effect [41], while the diamagnetic and resistive effects are removed. The radial grid number is 500, and the poloidal Fourier harmonic number is 21 in the range from m = 10 to m = 10. Dirichlet boundary conditions are applied at the center of the poloidal mesh and at the plasma boundary.

A.2.2. M3D-C1. M3D-C1 is a kinetic-MHD simulation code which can be used to study the interaction between MHD activities and kinetic effects brought by energetic particles. In this model, the bulk plasma is described using the MHD equations, and EPs are modeled following kinetic equations and described by markers. The MHD calculation is based on the finite-element MHD code M3D-C1 [17, 35, 36], which solves extended-MHD equations using high-order finite-elements on an unstructured mesh with Cartesian coordinates. At the edge plasma, a no-slip boundary is used for the MHD velocity, and a Dirichlet boundary condition for the magnetic field. No boundary condition are required at the center of the poloidal mesh, due to the Cartesian nature of M3D-C1 coordinate system. The particles are advanced following drift-kinetic equations using a slow manifold Boris algorithm [68], which has been tested to show good long-time conservation property. The coupling with the MHD equation is conducted using either pressure coupling [59] or current coupling [69], where the pressure or current is calculated by integrating the moments of particles with the $\delta f$ method. A gyrokinetic model including the FLR effect is also developed. In M3D-C1, $\delta B _ { \varphi }$ can be artificially set to zero to approach the reduced MHD model, which gives results consistent with linear theory and GTC results.

In the benchmark results presented in this paper, a 2D mesh with 16 000 elements and a spectral representation in the toroidal direction are used for the MHD calculation. $4 \times 1 0 ^ { 6 }$ particles are used for the kinetic simulation. The mesh has a high density near $q = 1$ flux surface in order to resolve the mode structure of ideal kink instability. Kinetic particles are initialized with isotropic Maxwellian distribution functions.

A.2.3. NOVA-K. NOVA-K [42, 43] is a kinetic extension of the ideal MHD code NOVA [70, 71]. The NOVA code has been successfully applied earlier to m/n = 1/1 ideal kink destabilization by bulk plasma pressure [71] where the code was benchmarked against several other ideal MHD codes. The perturbative approach to the ideal mode stabilization by energetic ions with the plasma rotation was considered in applications to JET NBI sawtooth stabilization [43, 72]. In NOVA-K approach to this problem the perturbative distribution function response to flat top kink mode plasma displacement allows to include the fast ion contribution through real part of their potential energy. Stabilizing effects on 1/1 internal kink mode by NBI hot ions was demonstrated for JET DT experiments with NBI heating in high performance discharges for beam ions and fusion alphas [43]. It was found that the plasma sheared rotation in JET reduced the stabilizing effect of NBI ions on the growth rate of 1/1 internal mode.

In the benchmark exercise of this paper 151 and 128 number of points were used in radial and poloidal directions respectively. The number of poloidal harmonics was 24. A Dirichlet boundary condition is applied at the edge plasma, and $\xi _ { m } = 0 \mathrm { f o r } m ^ { 2 } \neq 1$ and $\partial _ { \psi } \xi _ { m } = 0$ for $m ^ { 2 } = 1$ at the center of the poloidal mesh, ξ being the MHD displacement [71]. An equal-arc coordinate system is used in these simulations.

A.2.4. XTOR-K. XTOR-K [16, 37, 38] is a nonlinear kinetic-MHD code originally developed for the study of macroscopic fluid instabilities in tokamak plasmas. It was notably applied for the simulation of the internal kink mode [6, 73], tearing modes [7], sawtooth cycling [8, 74] and NTMs [75]. In the code, the bulk plasma is described by a set of nonlinear resistive two-fluid MHD equations, solved implicitly with a Newton–Krylov algorithm using flux surface coordinates (ψ, θ, ϕ). At the edge plasma, XTOR-K uses a free-slip boundary condition for the MHD velocity, while no boundary conditions are required for the magnetic field. At the center of the poloidal mesh, the boundary conditions are imposed using the same method as in CHEASE [53].

XTOR-K was later extended to include kinetic effects of multiple ion species with a kinetic PIC module. Kinetic macroparticles are described in 6D to retain wave-particle resonances with ions’ gyrofrequency and to incorporate exactly ion FLR effects. A full- f method is used in XTOR-K to capture the kinetic-MHD dynamics over long nonlinear hybrid simulations. Kinetic ions are pushed on the electromagnetic field computed from XTOR-K fluid module, with a Boris–Buneman scheme. The particle moments are projected on a orthogonal grid $( R , \varphi , Z )$ . The particle advance is performed self-consistently with the MHD advance by injecting pressure and current kinetic moments $\mathbf { P } _ { k } , \mathbf { J } _ { k }$ into the MHD perpendicular momentum equation. The kinetic-MHD version of XTOR-K was recently used to study the alpha fishbone instability in ITER plasmas [16, 61].

In the benchmark results presented in this paper, a (201, 64, 12) flux grid is used for the MHD module and a (401, 12, 401) Cartesian grid for the kinetic module. A few hundred millions of macro-particles are employed to describe thermal ions. Kinetic particles are initialized with isotropic Maxwellian distribution functions.

# ORCID iDs

G. Brochard https://orcid.org/0000-0002-3208-3651   
C. Liu https://orcid.org/0000-0002-6747-955X   
G. Dong https://orcid.org/0000-0002-7734-3736   
J.H. Nicolau https://orcid.org/0000-0003-1470-1820   
W.H. Wang https://orcid.org/0000-0001-8743-0430   
X. Wei https://orcid.org/0000-0001-7486-0407   
W.L. Zhang https://orcid.org/0000-0002-7136-2119   
W. Heidbrink https://orcid.org/0000-0002-6942-8043   
J.P. Graves https://orcid.org/0000-0002-7959-7959

# References

[1] Bussac M.N., Pellat R., Edery D. and Soule J.L. 1975 Internal kink modes in toroidal plasmas with circular cross sections Phys. Rev. Lett. 35 1638–41

[2] Furth H.P., Killeen J. and Rosenbluth M.N. 1963 Finiteresistivity instabilities of a sheet pinch Phys. Fluids 6 459

[3] Hender T.C. et al 2007 Disruption the ITPA MHD, and Magnet Group. Chapter 3: MHD stability, operational limits and disruptions Nucl. Fusion 47 S128–202

[4] Connor J.W. and Hastie R.J. 1985 The effect of shaped plasma cross sections on the ideal internal kink mode in a tokamak UKAEA Memorandum

[5] Graves J.P., Hastie R.J. and Hopcraft K.I. 2000 The effects of sheared toroidal plasma rotation on the internal kink mode in the banana regime Plasma Phys. Control. Fusion 42 1049–66

[6] Bondeson A., Vlad G. and Lütjens H. 1992 Resistive toroidal stability of internal kink modes in circular and shaped tokamaks Phys. Fluids B 4 1889–900

[7] Lütjens H., Luciani J.F. and Garbet X. 2001 Nonlinear threedimensional MHD simulations of tearing modes in tokamak plasmas Plasma Phys. Control. Fusion 43 A339–48

[8] Halpern F.D., Lütjens H. and Luciani J.-F. 2011 Diamagnetic thresholds for sawtooth cycling in tokamak plasmas Phys. Plasmas 18 102501   
[9] Kruskal M.D. and Oberman C.R. 1958 On the stability of plasma in static equilibrium Phys. Fluids 1 275   
[10] Chen L., White R.B. and Rosenbluth M.N. 1984 Excitation of internal kink modes by trapped energetic beam ions Phys. Rev. Lett. 52 1122–5   
[11] Rosenbluth M.N. and Hinton F.L. 1998 Poloidal flow driven by ion-temperature-gradient turbulence in tokamaks Phys. Rev. Lett. 80 724–7   
[12] Park W. et al 1992 Three-dimensional hybrid gyrokineticmagnetohydrodynamics simulation Phys. Fluids B 4 2033–7   
[13] Todo Y., Sato T., Watanabe K., Watanabe T.H. and Horiuchi R. 1995 Magnetohydrodynamic Vlasov simulation of the toroidal Alfv´en eigenmode Phys. Plasmas 2 2711–6   
[14] Briguglio S., Vlad G., Zonca F. and Kar C. 1995 Hybrid magnetohydrodynamic-gyrokinetic simulation of toroidal Alfv´en modes Phys. Plasmas 2 3711–23   
[15] Kim C.C., Sovinec C.R. and Parker S.E. 2004 Hybrid kinetic-MHD simulations in general geometry Comput. Phys. Commun. 164 448–55   
[16] Brochard G., Dumont R., Lütjens H. and Garbet X. 2020 Linear stability of the ITER 15 MA scenario against the alpha fishbone Nucl. Fusion 60 086002   
[17] Chang L., Jardin S.C., Qin H., Xiao J., Ferraro N.M. and Breslau J. 2021 Hybrid simulation of energetic particles interacting with magnetohydrodynamics using a slow manifold algorithm and GPU acceleration (arXiv:2107.13663)   
[18] Brizard A.J. and Hahm T.S. 2007 Foundations of nonlinear gyrokinetic theory Rev. Mod. Phys. 79 421–68   
[19] Lee W.W. 1983 Gyrokinetic approach in particle simulation Phys. Fluids 26 556   
[20] Tang W.M. 1978 Microinstability theory in tokamaks Nucl. Fusion 18 1089–160   
[21] Chen L. and Zonca F. 2016 Physics of Alfv´en waves and energetic particles in burning plasmas Rev. Mod. Phys. 88 015008   
[22] Chen L. and Hasegawa A. 1991 Kinetic theory of geomagnetic pulsations: 1. Internal excitations by energetic particles J. Geophys. Res. 96 1503–12   
[23] Deng W., Lin Z. and Holod I. 2012 Gyrokinetic simulation model for kinetic magnetohydrodynamic processes in magnetized plasmas Nucl. Fusion 52 023005   
[24] Lin Z., Hahm T.S., Lee W.W., Tang W.M. and White R.B. 1998 Turbulent transport reduction by zonal flows: massively parallel simulations Science 281 1835–7   
[25] McClenaghan J., Lin Z., Holod I., Deng W. and Wang Z. 2014 Verification of gyrokinetic particle simulation of currentdriven instability in fusion plasmas: I. Internal kink mode Phys. Plasmas 21 122519   
[26] Liu D., Zhang W., McClenaghan J., Wang J. and Lin Z. 2014 Verification of gyrokinetic particle simulation of currentdriven instability in fusion plasmas: II. Resistive tearing mode Phys. Plasmas 21 122520   
[27] Liu D., Bao J., Han T., Wang J. and Lin Z. 2016 Verification of gyrokinetic particle simulation of current-driven instability in fusion plasmas: III. Collisionless tearing mode Phys. Plasmas 23 022502   
[28] Shi H., Zhang W., Feng H., Lin Z., Dong C., Bao J. and Li D. 2019 Verification of gyrokinetic particle simulation of current-driven instability in fusion plasmas: IV. Drift-tearing mode Phys. Plasmas 26 092512   
[29] Ge D., Bao J., Bhattacharjee A., Brizard A., Lin Z. and Peter P. 2017 Gyrokinetic particle simulations of the effects of compressional magnetic perturbations on drift-Alfvenic instabilities in tokamaks Phys. Plasmas 24 081205   
[30] Choi G.J., Liu P., Wei X.S., Nicolau J.H., Dong G., Zhang W.L., Lin Z., Heidbrink W.W. and Hahm T.S. 2021

Gyrokinetic simulation of low-frequency Alfv´enic modes in DIII-D tokamak Nucl. Fusion 61 066007   
[31] Berk H.L. and Dominguez R.R. 1977 Variational method for electromagnetic waves in a magneto-plasma J. Plasma Phys. 18 31–48   
[32] Tang W.M., Connor J.W. and Hastie R.J. 1980 Kineticballooning-mode theory in general geometry Nucl. Fusion 20 1439–53   
[33] Greenwald M. 2010 Verification and validation for magnetic fusion Phys. Plasmas 17 058101   
[34] Holod I., Zhang W.L., Xiao Y. and Lin Z. 2009 Electromagnetic formulation of global gyrokinetic particle simulation in toroidal geometry Phys. Plasmas 16 122307   
[35] Jardin S.C., Ferraro N., Breslau J. and Chen J. 2012 Multiple timescale calculations of sawteeth and other global macroscopic dynamics of tokamak plasmas Comput. Sci. Disc. 5 014002   
[36] Ferraro N.M. and Jardin S.C. 2009 Calculations of two-fluid magnetohydrodynamic axisymmetric steady-states J. Comput. Phys. 228 7742–70   
[37] Lütjens H. and Luciani J.-F. 2008 The XTOR code for nonlinear 3D simulations of MHD instabilities in tokamak plasmas J. Comput. Phys. 227 6944–66   
[38] Lütjens H. and Luciani J.-F. 2010 XTOR-2f: a fully implicit Newton–Krylov solver applied to nonlinear 3D extended MHD in tokamaks J. Comput. Phys. 229 8130–43   
[39] Bao J., Zhang W.L., Li D. and Lin Z. 2020 Effects of plasma diamagnetic drift on Alfv´en continua and discrete eigenmodes in tokamaks J. Fusion Energy 39 382–9   
[40] Zhao N. et al 2021 Multiple Alfv´en eigenmodes induced by energetic electrons and nonlinear mode couplings in EAST radio-frequency heated H-mode plasmas Nucl. Fusion 61 046013   
[41] Bao J. (private communication)   
[42] Gorelenkov N.N., Cheng C.Z. and Fu G.Y. 1999 Fast particle finite orbit width and Larmor radius effects on low-n toroidicity induced Alfv´en eigenmode excitation Phys. Plasmas 6 2802–7   
[43] Gorelenkov N.N., Nave M.F.F., Budny R., Cheng C.Z., Fu G.Y., Hastie J., Manickam J. and Park W. 2000 Effect of plasma rotation on sawtooth stabilization by beam ions Technical Report Proc. 27th European Physical Society Conf. Controlled Fusion Plasma Physics   
[44] Graves J.P., Zullino D., Brunetti D., Lanthaler S. and Wahlberg C. 2019 Reduced models for parallel magnetic field fluctuations and their impact on pressure gradient driven MHD instabilities in axisymmetric toroidal plasmas Plasma Phys. Control. Fusion 61 104003   
[45] Spong D.A. et al 2012 Verification and validation of linear gyrokinetic simulation of Alfv´en eigenmodes in the DIII-D tokamak Phys. Plasmas 19 082511   
[46] Taimourzadeh S. et al 2019 Verification and validation of integrated simulation of energetic particles in fusion plasmas Nucl. Fusion 59 066006   
[47] Xiao Y., Holod I., Wang Z., Lin Z. and Zhang T. 2015 Gyrokinetic particle simulation of microturbulence for general magnetic geometry and experimental profiles Phys. Plasmas 22 022516   
[48] Liu P., Wei X., Lin Z., Brochard G., Choi G., Heidbrink W.W. and Nicolau J. H. 2021 Regulation of Alfv´en eigenmodes by microturbulence in fusion plasms Phys. Rev. Lett. (submitted)   
[49] Dong G., Wei X., Bao J., Brochard G., Lin Z. and Tang W. 2021 Deep learning based surrogate models for first-principles global simulations of fusion plasmas Nucl. Fusion 61 126061   
[50] Heidbrink W.W. et al 2015 Synergy between fast-ion transport by core MHD and test blanket module fields in DIII-D experiments Nucl. Fusion 55 083023

[51] Gohil P., Burrell K.H., Groebner R.J. and Seraydarian R.P. 1990 High spatial and temporal resolution visible spectroscopy of the plasma edge in DIII-D Rev. Sci. Instrum. 61 2949–51   
[52] Lao L.L., Ferron J.R., Groebner R.J., Howl W., John H.S., Strait E.J. and Taylor T.S. 1990 Equilibrium analysis of current profiles in tokamaks Nucl. Fusion 30 1035–49   
[53] Lütjens H., Bondeson A. and Sauter O. 1996 The CHEASE code for toroidal MHD equilibria Comput. Phys. Commun. 97 219–60   
[54] Wei X. (private communication)   
[55] Zonca F. and Chen L. 2006 Resonant and non-resonant particle dynamics in Alfv´en mode excitations Plasma Phys. Control. Fusion 48 537–56   
[56] Zonca F. and Chen L. 2014 Theory on excitations of drift Alfv´en waves by energetic particles: II. The general fishbone-like dispersion relation Phys. Plasmas 21 072121   
[57] White R.B. 2014 The Theory of Toroidally Confined Plasmas (London: Imperial College Press)   
[58] Austin M.E. and Lohr J. 2003 Electron cyclotron emission radiometer upgrade on the DIII-D tokamak Rev. Sci. Instrum. 74 1457–9   
[59] Fu G.Y., Park W., Strauss H.R., Breslau J., Chen J., Jardin S. and Sugiyama L.E. 2006 Global hybrid simulations of energetic particle effects on the n = 1 mode in tokamaks: internal kink and fishbone instability Phys. Plasmas 13 052517   
[60] Vlad G., Fusco V., Briguglio S., Fogaccia G., Zonca F. and Wang X. 2016 Theory and modeling of electron fishbones New J. Phys. 18 105004   
[61] Brochard G., Dumont R., Lütjens H., Garbet X., Nicolas T. and Maget P. 2020 Nonlinear dynamics of the fishbone-induced alpha transport on ITER Nucl. Fusion 60 126019   
[62] Wang X., Zonca F. and Chen L. 2010 Theory and simulation of discrete kinetic beta induced Alfv´en eigenmode in tokamak plasmas Plasma Phys. Control. Fusion 52 115005   
[63] Lin Z. and Chen L. 2001 A fluid–kinetic hybrid electron model for electromagnetic simulations Phys. Plasmas 8 1447–50   
[64] Ara G., Basu B. and Coppi B. 1978 Magnetic reconnection and m = 1 oscillations in current carrying plasmas Ann. Phys., NY 111 504–5   
[65] Bao J., Liu D. and Lin Z. 2017 A conservative scheme of drift kinetic electrons for gyrokinetic simulation of kinetic-MHD processes in toroidal plasmas Phys. Plasmas 24 102516   
[66] Deng W., Lin Z., Holod I., Wang Z., Xiao Y. and Zhang H. 2012 Linear properties of reversed shear Alfv´en eigenmodes in the DIII-D tokamak Nucl. Fusion 52 043006   
[67] Lin Z., Ethier S., Hahm T.S. and Tang W.M. 2002 Size scaling of turbulent transport in magnetically confined plasmas Phys. Rev. Lett. 88 195004   
[68] Xiao J. and Qin H. 2021 Slow manifolds of classical Pauli particle enable structure-preserving geometric algorithms for guiding center dynamics Comput. Phys. Commun. 265 107981   
[69] Todo Y. and Sato T. 1998 Linear and nonlinear particlemagnetohydrodynamic simulations of the toroidal Alfv´en eigenmode Phys. Plasmas 5 1321–7   
[70] Cheng C.Z. and Chance M.S. 1986 Low-n shear Alfv´en spectra in axisymmetric toroidal plasmas Phys. Fluids 29 3695   
[71] Cheng C.Z. 1992 Kinetic extensions of magnetohydrodynamics for axisymmetric toroidal plasmas Phys. Rep. 211 1–51   
[72] Graves J.P., Sauter O. and Gorelenkov N.N. 2003 The internal kink mode in an anisotropic flowing plasma with application to modeling neutral beam injected sawtoothing discharges Phys. Plasmas 10 1034–47   
[73] Lütjens H., Bondeson A. and Vlad G. 1992 Ideal MHD stability of internal kinks in circular and shaped tokamaks Nucl. Fusion 32 1625–36

[74] Nicolas T., Sabot R., Garbet X., Lütjens H., Luciani J.-F., Guimaraes-Filho Z., Decker J. and Merle A. 2012 Non-linear magnetohydrodynamic simulations of density evolution in tore supra sawtoothing plasmas Phys. Plasmas 19 112305

[75] Maget P., F´evrier O., Garbet X., Lütjens H., Luciani J.-F. and Marx A. 2016 Corrigendum: extended magneto-hydrodynamic model for neoclassical tearing mode computations (2016 Nucl. Fusion 56 086004) Nucl. Fusion 59 049501