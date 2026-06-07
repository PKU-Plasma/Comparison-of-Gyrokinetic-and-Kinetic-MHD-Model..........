RESEARCH ARTICLE | SEPTEMBER 28 2017

# Nonlinear co-existence of beta-induced Alfvén eigenmodes and beta-induced Alfvén-acoustic eigenmodes √

Junyi Cheng $^{ID}$ ; Wenlu Zhang $^{ID}$ ; Zhihong Lin $^{ID}$ ; Ding Li; Chao Dong; Jintao Cao

![](images/3547bccb1ac7fee95ad44d91c1d185f96791433beeb1c68d489c924c9516b401.jpg)

Check for updates

Phys. Plasmas 24, 092516 (2017)

https://doi.org/10.1063/1.5004676

![](images/c6ddf46c892e0d29304b8b683152f9ee2973e791ad2a4e482329543d01ab49ce.jpg)  
View Online

![](images/9158ab15b9160763e05978783ca4a994e9ed318c8cc11e32c84780feccae0c26.jpg)  
Export Citation

# Articles You May Be Interested In

Gyrokinetic particle simulation of beta-induced Alfven-acoustic eigenmode

Phys. Plasmas (April 2016)

Beta-induced Alfvén-acoustic eigenmodes in National Spherical Torus Experiment and DIII-D driven by beam ions

Phys. Plasmas (April 2009)

Theory of Alfvén-slow frequency gaps and discovery of Alfvén-slow eigenmodes in tokamaks

Phys. Plasmas (August 2019)

![](images/9b06b7ba6853323249d5d13c707d3fb8aaf2a2d90a0e58140833d4c2052d5f95.jpg)

<details>
<summary>natural_image</summary>

Abstract digital artwork with flowing blue light streaks on black background, no text or symbols present
</details>

# AIP Advances

# Why Publish With Us?

![](images/bb4418fde7871b21907d63e419fdb0901c54f8c1d83a9d5e36d0320b19440d66.jpg)  
21 DAYS
average time
to 1st decision

![](images/af2741241063c58bd8fb3721bba72d1de919efabc9637843774ea0c3e0a01b7d.jpg)  
OVER 4 MILLION
views in the last year

![](images/cb3e493be5a04b6fb880a3c93dc64b537632fc57626efa9867c79f51fdff8d6d.jpg)  
INCLUSIVE
scope

Learn More

![](images/4772418f416221e7126820f596908260cf4ea172c64fc74e2ac03f18130f6fa3.jpg)  
AIP Publishing

# Nonlinear co-existence of beta-induced Alfvén eigenmodes and beta-induced Alfvén-acoustic eigenmodes

Junyi Cheng, $^{1,2,3}$ Wenlu Zhang, $^{1,2,3,4,a)}$ Zhihong Lin, $^{4,5}$ Ding Li, $^{1,2,3}$ Chao Dong, $^{2,3}$ and Jintao Cao $^{2,3}$

$^{1}$ Department of Modern Physics, University of Science and Technology of China, Hefei, Anhui 230026, China

$^{2}$ Beijing National Laboratory for Condensed Matter Physics and CAS Key Laboratory of Soft Matter Physics, Institute of Physics, Chinese Academy of Sciences, Beijing 100190, China

$^{3}$ University of Chinese Academy of Sciences, Beijing 100049, China

$^{4}$ Department of Physics and Astronomy, University of California, Irvine, California 92697, USA

$^{5}$ Fusion Simulation Center, Peking University, Beijing 100871, China

(Received 21 April 2017; accepted 13 September 2017; published online 28 September 2017)

The nonlinear co-existence of $\beta$ -induced Alfvén eigenmode (BAE) and $\beta$ -induced Alfvén-acoustic eigenmode (BAAE) is found in simulations using the gyrokinetic toroidal code, which provides a new mechanism responsible for BAAE excitation in tokamaks. Here, the normalized pressure $\beta$ is the ratio between plasma thermal pressure and magnetic pressure. The nonlinear simulation results show that the BAAE branch emerges after the BAE branch is saturated. The mode structure's evolution shows that existence of BAAE will change the original BAE mode structure. The perturbed distribution functions in the velocity phase space show that a new resonance region manifesting the wave-particle resonance in the BAAE branch appears during the nonlinear co-existence stage.

Published by AIP Publishing. https://doi.org/10.1063/1.5004676

# I. INTRODUCTION

Energetic particles, including fast ions and fast electrons produced by the fusion reaction and auxiliary heating, can excite various Alfvén instabilities in magnetic confinement fusion plasma such as toroidicity-induced Alfvén eigenmode (TAE), $^{1}$ $\beta$ -induced Alfvén eigenmode (BAE), $^{2,3}$ reversed shear Alfvén eigenmode (RASE), $^{4,5}$ and $\beta$ -induced Alfvén-acoustic eigenmode (BAAE), $^{6,7}$ which may induce significant transport and degrade the overall plasma confinement. $^{8-10}$ Here, the normalized pressure $\beta$ is the ratio between plasma thermal pressure and magnetic pressure. The BAE is formed by finite compressibility induced by the geodesic curvature of equilibrium magnetic field and plasma pressure. $^{11-13}$ The weakly-damped BAE has been widely observed in DIII-D, $^{2}$ TFTR, $^{14}$ FTU, $^{15}$ HL-2A, $^{16}$ and Tore-Supra, $^{17}$ and has been investigated by simulations using various codes, such as the gyrokinetic toroidal code (GTC), $^{18}$ the MHD-gyrokinetic hybrid code (XHMGC) $^{19}$ and the particle/MHD hybrid code (M3D). $^{20}$ The Alfvén instabilities related to fast electrons were widely observed, such as the internal kink mode and fishbone in DIII-D, $^{21}$ BAE and fishbone in HL-2A. $^{22,23}$ The fast-electron driven BAE was identified for the first time both in Ohmic and electron cyclotron resonance heating plasma in HL-2A $^{23,24}$ and has been verified in linear simulations $^{25}$ using GTC. The BAAE is formed through the coupling of the shear Alfvén continuum and the acoustic continuum in the toroidal geometry, which was first formulated based on the magneto-hydrodynamics (MHD) approach. $^{6,7}$ BAAE is then derived through kinetic theory. $^{26}$ Recently, the formulation of BAAE $^{27}$ is retained by solving the radial envelope equation in the balloning mode theory taking into account kinetic effects of thermal plasmas. BAAE has then been observed in various tokamaks such as DIII-D, $^{26}$ JET, $^{6,7}$ NSTX, $^{28}$ and ASDEX $^{29}$ tokamak, and LHD, $^{30}$ HSX, $^{31}$ and H1 $^{32}$ stellators. And BAAE in toroidal plasmas is verified and studied by gyrokinetic particle simulations. $^{33,34}$

The frequency of BAAE is lower than the frequency of BAE, since the BAAE spectral gap is below the BAE spectral gap in the Alfvén continuum. Due to BAAE's low frequency, it is heavily damped by ion kinetic effects, $^{35-37}$ especially when ion temperature ( $T_i$ ) and electron temperature ( $T_e$ ) are comparable, which has been verified by simulations. $^{33}$ With a strong drive of fast particles, the non-perturbative effect $^{38,39}$ of fast particles should be considered, which will modify radially local dispersion relation $^{34}$ and thus build up a new wave-particle energy exchange channel. On the other hand, a strong drive will possibly excite multiple Alfvén modes at the same time. Meanwhile, multiple mode co-existence will lead to mode-mode coupling and mode overlap, which may generate cascaded transport that enhances the cross field transport of particle, momentum and energy, therefore degrading the overall system performance. Accordingly, the phenomenon of the co-existence of BAE and BAAE is found at ASDEX $^{29}$ and NSTX, $^{28}$ where BAE and BAAE have similar mode numbers and radial location. Especially at NSTX, large particle losses emerge during the co-existence of multiple low frequency Aflvén eigenmodes (AEs), BAE, and BAAE. Besides, recent GTC simulations $^{34}$ show that dominant mode changes from BAAE in larger tokamak to BAE in small tokamak, due to dependence of wave-particle resonance condition on tokamak size. Considerably, increased fast particle losses due to coupling with RASE and TAE $^{10}$ have already been established. Thus, the co-existence of BAE and BAAE will not only provide a new possibility for BAAE excitation, but also provide a typical case to investigate the nonlinear physics of mode-mode coupling and mode overlap and its impact to particle, moment, and energy transport, which is potentially very important in the future larger tokamak, such as ITER $^{40}$ and DEMO.

In the current work, the co-existence of BAE and BAAE is found in GTC nonlinear simulations, when the pressure gradient of fast electron is big enough. GTC $^{41-43}$ has been successfully applied to the simulation of microturbulence, $^{44,45}$ pressure-driven Alfvén eigenmdoes (AEs), $^{18,46}$ current-driven instabilities, $^{47,48}$ and radio frequency waves $^{49,50}$ in fusion plasmas. The wavelet analysis shows that BAAE begins to be observed after BAE is saturated. The mode structure in the linear stage behaves as pure BAE; in the nonlinear stage, the mode structure changes due to overlap of two modes. The phase space structure of the perturbed distribution function of fast electrons shows that the wave-particle resonance region for the BAAE mode appears after BAE saturation and intensity becomes stronger in the later nonlinear time. All these results show that the BAAE and BAE instabilities co-exist in the nonlinear simulations, which provides a new mechanism for BAAE excitation in tokamaks.

This paper is organized as follows: Physical model is presented in Sec. II. Parameters and equilibrium in the simulations are presented in Sec. III. The analysis of the simulation results is in Sec. IV. Section V is the discussion and summary.

# II. PHYSICAL MODEL

The gyrokinetic equations $^{51}$ are used to describe the plasma of toroidal systems in five-dimensional phase space

$$
\frac {d}{d t} f _ {\alpha} (\mathbf {X}, \mu , v _ {\parallel}, t) \equiv \left[ \frac {\partial}{\partial t} + \dot {\mathbf {X}} \cdot \nabla + \dot {v} _ {\parallel} \frac {\partial}{\partial v _ {\parallel}} - \mathcal {C} _ {\alpha} \right] f _ {\alpha} = 0, \tag {1}
$$

$$
\dot {\mathbf {X}} = v _ {\parallel} \frac {\mathbf {B}}{B _ {0}} + \mathbf {v} _ {E} + \mathbf {v} _ {c} + \mathbf {v} _ {g}, \tag {2}
$$

$$
\dot {v} _ {\parallel} = - \frac {1}{m _ {\alpha}} \frac {\mathbf {B} ^ {*}}{B _ {0}} \cdot (\mu \nabla B _ {0} + Z _ {\alpha} \nabla \phi) - \frac {Z _ {\alpha}}{m _ {\alpha} c} \frac {\partial A _ {\parallel}}{\partial t}, \tag {3}
$$

where gyro-center position X, magnetic moment $\mu$ , and parallel velocity $v_{\parallel}$ are selected as a complete set of independent variables, and the index $\alpha=i$ , e, fe represents the particle species of thermal ion, thermal electron, and fast electron, respectively. $Z_{\alpha}$ is the particle charge, $m_{\alpha}$ is the particle mass, $C_{\alpha}$ is the collisional operator, $\phi$ and $A_{\parallel}$ are the electrostatic potential and the vector potential parallel to $B_{0}$ , respectively. Here, $B_{0} \equiv B_{0}b_{0}$ is the equilibrium magnetic field, $B = B_{0} + \delta B$ , $B^{*} = B_{0}^{*} + \delta B$ , $B_{0}^{*} = B_{0} + (B_{0}v_{\parallel}/\Omega_{\alpha})\nabla \times b_{0}$ , $\Omega_{\alpha}$ is the cyclotron frequency of species $\alpha$ . The compressional component of the magnetic field perturbation is excluded by assuming $\delta B_{\parallel} = 0$ , so that the magnetic field perturbation can be prescribed as $\delta B = \nabla \times (A_{\parallel}b_{0})$ . The $E \times B$ drift $v_{E}$ , magnetic curvature drift $v_{c}$ , and grad-B drift $v_{g}$ are given by

$$
\mathbf {v} _ {E} = \frac {c \mathbf {b} _ {0} \times \phi}{B _ {0}}, \tag {4}
$$

$$
\mathbf {v} _ {c} = \frac {v _ {\parallel} ^ {2}}{\Omega_ {\alpha}} \nabla \times \mathbf {b} _ {0}, \tag {5}
$$

$$
\mathbf {v} _ {g} = - \frac {\mu}{m _ {\alpha} \Omega_ {\alpha}} \mathbf {b} _ {0} \times \nabla B _ {0}. \tag {6}
$$

Since the Larmor radii of electrons are much smaller compared with the characteristic spatial scale of BAE which is of the same order of the thermal ion Larmor radius, the drift-kinetic limit is used for electrons $^{25}$ for simplicity while the finite Larmor effect is retained for the thermal ion.

For thermal electrons, the transit frequency and bounce frequency are much higher than the BAE frequency, since the mess of electrons is very small. On the other hand, their precession frequency is much lower than the BAE frequency, since their energy is smaller compared with fast electrons. Due to the lack of effective resonance resources, the thermal electrons provide the little kinetic effect to the fast-electron driven BAE mode. For the low frequency mode $\omega \ll k_{\parallel}v_{e}$ , the thermal electron is further simplified to the fluid-kinetic hybrid model, $^{42,52}$ which consists of a lowest-order adiabatic part and a high-order non-adiabatic part with linear and nonlinear kinetic terms.

In the lowest order of the fluid-kinetic hybrid model, by integrating Eq. (1) in the velocity space and keeping the first-order terms, the fluid continuity equation of thermal electrons can be described by

$$
\frac {\partial \delta n _ {e}}{\partial t} + B _ {0} \mathbf {b} _ {0} \cdot \nabla \left(\frac {n _ {0 e} \delta u _ {\parallel e}}{B _ {0}}\right) + B _ {0} \mathbf {v} _ {E} \cdot \nabla \left(\frac {n _ {0 e}}{B _ {0}}\right)
$$

$$
- n _ {0 e} (\mathbf {v} _ {*} + \mathbf {v} _ {E}) \cdot \frac {\nabla B _ {0}}{B _ {0}} = 0, \tag {7}
$$

where $\mathbf{v}_{*} = \mathbf{b}_{0}\times \nabla (\delta P_{e\parallel} + \delta P_{e\perp}) / (n_{0e}m_{e}\Omega_{e}),\delta P_{e\parallel} = \int d\mathbf{vm}v_{\parallel}^{2}$ $\delta f_e,\delta P_{e\perp} = \int d\mathbf{v}\mu B_0\delta f_e.\delta n_e = \int d\mathbf{v}\delta f_e$ is the perturbed thermal electron density, $n_{0e}\delta u_{\parallel e} = \int d\mathbf{v}v_{\parallel}\delta f_e$ is the perturbed electron parallel velocity, $n_0e = \int d\mathbf{v}f_{0e},f_{0e}$ is the equilibrium distribution function of the thermal electron, and $\delta f_{e} = f_{e} - f_{0e}$ is the perturbed distribution function of the thermal electron. Note that $\int d\mathbf{v} = \int_0^{+\infty}d\mu \int_{-\infty}^{+\infty}dv_\parallel 2\pi B_0 / m.$

The perturbed parallel velocity of the thermal electron in the above equation is calculated by inverting the parallel Ampère's law

$$
e n _ {0 e} \delta u _ {\parallel e} = \frac {c}{4 \pi} \nabla_ {\perp} ^ {2} A _ {\parallel} + Z _ {i} n _ {0 i} \delta u _ {\parallel i} - e n _ {0 f e} \delta u _ {\parallel f e}. \tag {8}
$$

The vector potential $A_{\parallel}$ in the above equation is obtained by using Faraday's law

$$
\frac {1}{c} \frac {\partial A _ {\parallel}}{\partial t} = - \mathbf {b} _ {0} \cdot \nabla \phi - \delta E _ {\parallel} = \mathbf {b} _ {0} \cdot \nabla (\phi_ {e f f} - \phi), \tag {9}
$$

where an effective scalar potential $\phi_{eff}$ is defined to represent the parallel electric field,

$$
\delta E _ {\parallel} \equiv - \mathbf {b} _ {0} \cdot \nabla \phi - \frac {1}{c} \frac {\partial A _ {\parallel}}{\partial t} = - \mathbf {b} _ {0} \cdot \nabla \phi_ {e f f}.
$$

In order to calculate the effective potential $\phi_{eff}$ , Eq. (1) is expanded in terms of $\delta_m \equiv \omega/(k_\parallel v_e)$ for thermal electrons. The leading order equation reads

![](images/ad1445e1f618a595cba1040fa3b293aedc5663a07574bea81c7496d8be145094.jpg)

<details>
<summary>line</summary>

| r/a  | q     |
| ---- | ----- |
| 0.0  | 1.9   |
| 0.2  | 2.0   |
| 0.4  | 2.1   |
| 0.6  | 2.2   |
| 0.8  | 2.3   |
| 1.0  | 2.4   |
</details>

![](images/5f238f25eddca8c04a9de6347601fb03c7a96effedb96584f3ac4f44302f4535.jpg)

<details>
<summary>line</summary>

| r/a   | Value  |
|-------|--------|
| 0.0   | 0.050  |
| 0.2   | 0.048  |
| 0.4   | 0.040  |
| 0.5   | 0.032  |
| 0.6   | 0.028  |
| 0.8   | 0.025  |
| 1.0   | 0.025  |
</details>

$$
v _ {\parallel} \mathbf {b} _ {0} \cdot \delta f = - v _ {\parallel} \frac {\delta B _ {0}}{B _ {0}} \cdot \nabla f _ {0 e} | _ {v _ {\perp}} + v _ {\parallel} \frac {e f _ {0 e}}{T _ {e}} \mathbf {b} _ {0} \cdot \nabla \phi_ {e f f}. \tag {10}
$$

The above Eq. (10) has a solution that can be written as

$$
\delta f = \frac {e f _ {0 e}}{T _ {e}} \phi_ {e f f} + \frac {\partial f _ {0 e}}{\partial \psi_ {0}} \bigg | _ {v _ {\perp}} \delta \psi , \tag {11}
$$

where $\psi_{0}$ and $\delta\psi$ are the equilibrium and perturbed poloidal flux, respectively. Equation (11) describes the adiabatic response of thermal electrons, that is, thermal electrons are isothermal along the perturbed magnetic field line, with the Boltzmann response to scalar potential. In deriving Eq. (11), we assume an equilibrium Maxwellian distribution for the parallel velocity with no inhomogeneity along the field line $b_{0} \cdot \nabla f_{0e} = 0$ . The notation $\nabla f|_{v_{\perp}}$ means derivation taken at $v_{\perp} = const$ instead of $\mu = const$ .

![](images/8f65a90de03b2ebd5734862b2aeb2e7571cc56cec152918abe5ed2a98582eb3f.jpg)

<details>
<summary>line</summary>

| √(ψ/ψ_w) | m=2    | m=3    | m=4    | m=5    | m=6    | m=7    | m=8    | m=9    | m=10   | m=11   | m=5    | m=6    | m=7    |
| -------- | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| 0.1      | 1.0    | 0.9    | 0.6    | 0.5    | 0.5    | 0.5    | 0.5    | 0.5    | 0.5    | 0.5    | 0.2    | 0.2    | 0.2    |
| 0.2      | 1.1    | 1.0    | 0.5    | 0.6    | 0.6    | 0.6    | 0.6    | 0.6    | 0.6    | 0.6    | 0.2    | 0.2    | 0.2    |
| 0.3      | 1.2    | 1.1    | 0.4    | 0.7    | 0.7    | 0.7    | 0.7    | 0.7    | 0.7    | 0.7    | 0.2    | 0.2    | 0.2    |
| 0.4      | 1.3    | 1.2    | 0.3    | 0.8    | 0.8    | 0.8    | 0.8    | 0.8    | 0.8    | 0.8    | 0.2    | 0.2    | 0.2    |
| 0.5      | 1.4    | 1.3    | 0.2    | 0.9    | 0.9    | 0.9    | 0.9    | 0.9    | 0.9    | 0.9    | 0.2    | 0.2    | 0.2    |
| 0.6      | 1.3    | 1.2    | 0.3    | 1.0    | 1.0    | 1.0    | 1.0    | 1.0    | 1.0    | 1.0    | 0.2    | 0.2    | 0.2    |
| 0.7      | 1.2    | 1.1    | 0.4    | 1.1    | 1.1    | 1.1    | 1.1    | 1.1    | 1.1    | 1.1    | 0.2    | 0.2    | 0.2    |
| 0.8      | 1.1    | 1.0    | 0.5    | 1.2    | 1.2    | 1.2    | 1.2    | 1.2    | 1.2    | 1.2    | 0.2    | 0.2    | 0.2    |
| 0.9      | 1.0    | 0.9    | 0.6    | 1.3    | 1.3    | 1.3    | 1.3    | 1.3    | 1.3    | 1.3    | 0.2    | 0.2    | 0.2    |
</details>

FIG. 2. Alfvénic and acoustic continua for the most unstable toroidal mode n=3 are calculated using an eigenvalue code ALCON with poloidal harmonics $m \in [-20, 20]$ . The thick lines are the Alfvénic branches and the thin ones are the acoustic branches. The BAE and BAAE spectral gaps are marked.   
FIG. 1. Safety factor q profile (a) and fast electron density $n_{fe}$ profile (b) in our simulations. The dashed lines correspond to the values around the rational surface q=2.

Integrating Eq. (11) over the velocity space, $\phi_{eff}$ can be expressed as

$$
\frac {e \phi_ {e f f}}{T _ {e}} = \frac {\delta n _ {e}}{n _ {0 e}} - \frac {\delta \psi}{n _ {0 e}} \frac {\partial n _ {0 e}}{\partial \psi_ {0}}. \tag {12}
$$

The poloidal flux $\partial\delta\psi/\partial t=-c\partial(\phi_{eff}-\phi)/\partial\alpha_{0}$ , where $\alpha_{0}=q(\psi_{0})\theta-\zeta$ is the magnetic field line label in terms of the poloidal angle $\theta$ and toroidal angle $\zeta$ in the magnetic coordinate.

In the lowest order, the pressure term in Eq. (7) is written as

$$
\delta P _ {e \parallel} = \delta P _ {e \perp} = e n _ {0 e} \phi_ {e f f} + \frac {\partial (n _ {0 e} T _ {e})}{\partial \psi_ {0}} \delta \psi . \tag {13}
$$

The system can be closed with the gyro-kinetic Poisson's equation $^{53}$

$$
\frac {Z _ {i} ^ {2} n _ {i}}{T _ {i}} (\phi - \tilde {\phi}) = \sum_ {\alpha = e, i, f e} Z _ {\alpha} \delta n _ {\alpha}, \tag {14}
$$

where $\tilde{\phi}=\sum_{k}\phi_{k}\Gamma_{0}(k_{\perp}^{2}\rho_{i}^{2})$ is the second gyro-phase-averaged electrostatic potential. $^{54}$

# III. PARAMETERS AND EQUILIBRIUM

In this work, an equilibrium with a concentric cross-section has been used for simplicity. The safety factor profile [Fig. 1(a)] is $q = 1.797 + 0.8(\psi / \psi_w) - 0.2(\psi / \psi_w)^2$ , where $\psi$ is the poloidal flux, $\psi = 0$ is on the magnetic axis, and $\psi = \psi_w$ is at the plasma boundary. The inverse aspect ratio is $\epsilon \equiv a / R_0 = 0.333$ in terms of tokamak minor radius $a$ at wall and on-axis major radius $R_0$ . The $q = 2$ rational surface is located at the local minor radius $r = 0.5a$ . The thermal electron density $n_{0e}$ is uniform and the fast electron density [Fig. 1(b)] is $n_{fe} = 0.05n_{0e}(1.0 + 0.25(\tanh((0.2 - \psi / \psi_w) / 0.1) - 1.0))$ , so the fast electron density gradient reaches its maximum with $R_0 / L_{nfe} = 10$ near the $q = 2$ surface, where $L_{nfe}$ is the density gradient scale length of fast electron. The thermal ion density $n_{0i}$ is obtained by the quasi-neutral condition $Z_i n_{0i} = n_{0e} + n_{fe}$ , where the thermal ion's charge number is $Z_i = 1$ . The thermal plasma temperature is uniform with $T_i = T_e$ . The fast electrons are loaded as a local Maxwellian distribution for simplicity with uniform temperature $T_{fe}=25T_{e}$ . The thermal plasma's on-axis beta is $\beta=4\pi n_{0e}(T_{e}+T_{i})/B_{0}^{2}=0.01436$ with $B_{0}$ being the on-axis magnetic field. In the nonlinear simulations, a toroidal mode filter is used to select the most unstable mode n=3, which has $k_{\theta}\rho_{i}=0.125$ at the q=2 rational surface. Here, $k_{\theta}=nq/r$ is the poloidal wave-vector, $\rho_{i}=\sqrt{m_{i}T_{i}}/eB_{0}$ is the thermal ion gyro-radius, $a=477\rho_{i}$ , and $m_{i}$ is the ion mass. The parallel wave number is defined as $k_{\parallel}=(nq-m)/qR$ in terms of major radius R, and it is almost zero at the rational surface. Given all these plasma equilibrium profiles, the frequency of the upper accumulation point of the BAE gap is $\omega_{0}=\sqrt{11T_{i}/2m_{i}R_{0}^{2}}\approx2.34v_{i}/R_{0}$ with the ion thermal velocity $v_{i}=\sqrt{T_{i}/m_{i}}$ and it can correspond to the continuum spectrum (Fig. 2) of the n=3 toroidal mode, which is obtained using an eigenvalue code called ALCON $^{55}$ that solves the Alfvén continua with acoustic coupling.

![](images/62c2267bd1948dfd4729ba393b846ba9592525ba34bc9d105d6aa7845b2c0f2d.jpg)

<details>
<summary>line</summary>

| ω₀t | φ (black line) | φ (red line) |
| --- | -------------- | ------------ |
| 0   | 0.00           | 0.00         |
| 5   | ~0.00          | ~0.00        |
| 10  | ~0.08          | ~0.07        |
| 15  | ~0.03          | ~0.04        |
| 20  | ~0.01          | ~0.00        |
</details>

![](images/7ba97be85be6203acef6524be561d08612cdd4884eb73529df634c4db094b843.jpg)

<details>
<summary>line</summary>

| ω/ω₀ | a.u. |
|------|------|
| -2.0 | 0.0  |
| -1.5 | 0.0  |
| -1.0 | 0.0  |
| -0.5 | 0.0  |
| 0.0  | 0.0  |
| 0.5  | 0.0  |
| 1.0  | 1.0  |
| 1.5  | 0.0  |
| 2.0  | 0.0  |
</details>

FIG. 3. Time history (a) and frequency spectrum (b). In panel (a), the black line is the real part and the red line is the imaginary part of electrostatic potential. In panel (b), the red line represents $\omega_{0}$ , and the blue line represents $0.2\omega_{0}$ , which is around the BAAE frequency.

![](images/28d2cb583e82cb09bea674966463e27dbd87b298317e419dac2fbcb986dfb0ec.jpg)

<details>
<summary>line</summary>

| ω₀t | Value (a) | Value (B) |
| --- | --------- | --------- |
| 0   | ~0.9      | ~0.0      |
| 5   | ~0.9      | ~0.0      |
| 10  | ~1.5      | ~0.0      |
| 15  | ~0.8      | ~0.06     |
| 20  | ~0.1      | ~0.0       |
</details>

FIG. 4. Time evolution of (a) amplitude of electrostatic potential $|e\phi/T_{e}|$ and dominant frequency $\omega$ (black) of wavelet analysis, and (b) frequency power spectrum. The left axis of panel (a) and (b) is $\omega/\omega_{0}$ . The right axis of panel (a) is in the arbitrary unit. The unit of the power intensity in panel (b) is arbitrary.

# IV. RESULTS AND ANALYSIS

# A. History and spectrum

The nonlinear simulation here is an initial value problem and starts with small amplitude random noise. The BAE instability is built-up around the q=2 rational surface, and its amplitude oscillates with a real frequency $\omega_{BAE}=0.85\omega_{0}$ and grows with a rate $\gamma=0.11\omega_{0}$ or $\gamma/\omega_{BAE}=13\%$ , which means that this is a quite strongly driven case. Figure 3(a) shows the time evolution of the $(n,m)=(3,6)$ mode at the mode rational surface. The mode reaches a non-regular oscillation state after saturation with its amplitude being $|e\phi/T_{e}|=0.075$ . The Fourier analysis of the electrostatic potential $\phi$ in Fig. 3(b) shows that a new branch is found around $\omega\approx0.2\omega_{0}$ in the BAAE spectral gap besides the BAE frequency branch. In Fig. 2, the BAAE spectral gap resides in a frequency range which is lower than the BAE spectral gap, and these two modes may locate in the same neighboring region of the rational surface with the same dominant mode number. The wavelet analysis in Fig. 4 shows that there are two frequency regions. The lower region falls in the BAAE spectral gap and the higher region falls in the BAE spectral gap. The BAAE frequency branch is clearly evident right after the BAE instability is saturated. This indicates that BAE and BAAE co-exist in the nonlinear stage of our simulations.

![](images/174d923d19be2d57bedfe7c383cd8854e0c3044c0949a50c454a4af4b2e9b0bf.jpg)

<details>
<summary>heatmap</summary>

| x    | y     | value  |
|------|-------|--------|
| 0.8  | 0.2   | -0.10  |
| 0.9  | 0.1   | -0.05  |
| 1.0  | 0.0   | 0.00   |
| 1.1  | -0.1  | 0.05   |
| 1.2  | -0.2  | 0.10   |
</details>

![](images/cf8005bd2bf37090a48b340efd20a171db41a6eaedb23e6140b2e30b46e828fe.jpg)

<details>
<summary>radar</summary>

| φ    | Value |
|------|-------|
| 0.8  | -0.04 |
| 0.9  | -0.02 |
| 1.0  | 0.00  |
| 1.1  | 0.02  |
| 1.2  | 0.04  |
</details>

![](images/f2196af334c17275135b92b3e2c3f2cf6044a785543cced4c21502995cdf8619.jpg)

<details>
<summary>heatmap</summary>

| x    | y    | value  |
|------|------|--------|
| 0.8  | 0.2  | -0.10  |
| 0.9  | 0.1  | -0.05  |
| 1.0  | 0.0  | 0.00   |
| 1.1  | -0.1 | 0.05   |
| 1.2  | -0.2 | 0.10   |
</details>

![](images/ace8edbce7a781da7d4e56070d358e2db1042750f70f4b6eb861e8bf1f9a6253.jpg)

<details>
<summary>line</summary>

| r/a   | m=5    | m=6    | m=7    |
|-------|--------|--------|--------|
| 0.2   | 0.0    | 0.0    | 0.0    |
| 0.3   | 0.1    | 0.3    | 0.0    |
| 0.4   | 0.2    | 0.8    | 0.1    |
| 0.5   | 0.1    | 1.0    | 0.15   |
| 0.6   | 0.0    | 0.8    | 0.1    |
| 0.7   | 0.0    | 0.3    | 0.0    |
| 0.8   | 0.0    | 0.0    | 0.0    |
</details>

![](images/1fa98f5364f4386a4cb9844f2f0080cab90a07ae593de2ed0fbe0c15ec89792a.jpg)

<details>
<summary>line</summary>

| r/a   | φ (a.u.) - Blue | φ (a.u.) - Black | φ (a.u.) - Green |
|-------|-----------------|------------------|------------------|
| 0.2   | ~0.0            | ~0.0             | ~0.0             |
| 0.3   | ~0.1            | ~0.05            | ~0.05            |
| 0.4   | ~0.8            | ~0.1             | ~0.1             |
| 0.5   | ~1.0            | ~0.15            | ~0.15            |
| 0.6   | ~0.7            | ~0.05            | ~0.05            |
| 0.7   | ~0.3            | ~0.0             | ~0.0             |
| 0.8   | ~0.1            | ~0.0             | ~0.0             |
</details>

![](images/41add9db7efdd646238e499f531c124dac488fac23c09c0a5c21c58de617615b.jpg)

<details>
<summary>line</summary>

| r/a   | φ (a.u.) |
|-------|----------|
| 0.2   | 0.0      |
| 0.3   | 0.1      |
| 0.4   | 0.8      |
| 0.5   | 1.0      |
| 0.6   | 0.1      |
| 0.7   | 0.0      |
| 0.8   | 0.0      |
</details>

FIG. 5. Poloidal mode structures (a)–(c) and radial profiles (d)–(f) of electrostatic potential $e\phi/T_{e}$ at three selected typical time points. The dotted circle in panel (a)–(c) is the q=2 rational surface. The x axis in panel (a)–(c) is the major radius $R/R_{0}$ and the y axis is the vertical distance from the midplane. Time steps for each column from left to right are, respectively, labeled as A–C in Fig. 4.

![](images/defe6e9624ec2ac890ba468a64b1da97d59834fb59ccf6070ca8716b4db9ec58.jpg)

<details>
<summary>other</summary>

| Angle | Radius | Value |
|-------|--------|-------|
| 0°    | 0.0    | -0.04 |
| 95°   | 0.0    | -0.02 |
| 190°  | 0.0    | 0.00  |
| 285°  | 0.0    | 0.02  |
| 380°  | 0.0    | 0.04  |
| 475°  | 0.0    | -0.02 |
| 570°  | 0.0    | -0.04 |
| 665°  | 0.0    | -0.02 |
| 760°  | 0.0    | 0.00  |
| 855°  | 0.0    | 0.02  |
| 950°  | 0.0    | 0.04  |
| 1045° | 0.0    | -0.02 |
| 1140° | 0.0    | -0.04 |
| 1235° | 0.0    | -0.02 |
| 1330° | 0.0    | 0.00  |
| 1425° | 0.0    | 0.02  |
| 1520° | 0.0    | 0.04  |
| 1615° | 0.0    | -0.02 |
| 1710° | 0.0    | -0.04 |
| 1805° | 0.0    | -0.02 |
| 1900° | 0.0    | 0.00  |
| 2005° | 0.0    | 0.02  |
| 2110° | 0.0    | 0.04  |
| 2215° | 0.0    | -0.02 |
| 2310° | 0.0    | -0.04 |
| 2415° | 0.0    | -0.02 |
| 2510° | 0.0    | 0.00  |
| 2615° | 0.0    | 0.02  |
| 2710° | 0.0    | 0.04  |
| 2815° | 0.0    | -0.02 |
| 2910° | 0.0    | -0.04 |
| 3015° | 0.0    | -0.02 |
| 3110° | 0.0    | 0.00  |
| 3215° | 0.0    | 0.02  |
| 3310° | 0.0    | 0.04  |
| 3415° | 0.0    | -0.02 |
| 3510° | 0.0    | -0.04 |
| 3615° | 0.0    | -0.02 |
| 3710° | 0.0    | 0.00  |
| 3815° | 0.0    | 0.02  |
| 3910° | 0.0    | 0.04  |
| 4015° | 0.0    | -0.02 |
| 4110° | 0.0    | -0.04 |
| 4215° | 0.0    | -0.02 |
| 4315° | 0.1    | -         |
| Note: The data is in a ring format with alternating color bands for each direction of rotation.
</details>

FIG. 6. The evolution of the mode structure. The time point A, B, C corresponds to $200R_{0}/v_{i}$ , $310R_{0}/v_{i}$ , $375R_{0}/v_{i}$ in the video, respectively. Multimedia view: http://doi.org/10.1063/1.5004676.1

# B. Poloidal mode structure

Then, we choose mode structures at three typical time points for further investigation. In the linear stage (point A in Fig. 4), the mode structure has the same poloidal polarization [Fig. 5(d)] as the pure e-BAE. $^{25}$ In the nonlinear stage (point B in Fig. 4) when BAE's amplitude is nearly minimum in the oscillation process, a new mode branch emerges on the larger radius side of original BAE and it has lower rotation velocity in the $\theta$ direction than the BAE branch during the evolution of mode structure (Fig. 6). Therefore, we can infer that this new branch corresponds to BAAE. In the nonlinear stage (point C in Fig. 4) where BAE's amplitude is predominant again, the mode structure behaves like BAE again.

# C. $\delta f$ and $\delta^{2}f$ in $(E, \lambda)$ space

Generally, the wave-particle resonance condition $^{56}$ for low-frequency waves is $\omega - k_{\parallel}v_{\parallel} - p\omega_{t} = 0$ for purely passing particles, and $\omega - n\omega_{pre} - p\omega_{b} = 0$ for deeply trapped particles, where p is an integer number, and $\omega_{t}, \omega_{b}$ , and $\omega_{pre}$ , are the guiding center transit, bounce, and procession frequency, respectively. The relative strength of resonances can be inferred from the square of the perturbed distribution function of the fast electron $\delta f_{fe}^{2}$ in the phase space. $^{57,58}$ $\delta f_{fe}^{2}$ is a function of the equilibrium constants of motion (E, $\lambda$ ), where E is the guiding center kinetic energy and $\lambda = \mu B_{0}/E$ is a measurement of pitch angle. In the linear stage, only the wave-particle resonance for BAE instability is visible in the $\delta f^{2}$ (Fig. 7(a)] and $\delta f$ [Fig. 8(a)] plots. In the early nonlinear stage, $\delta f$ [Fig. 8(b)] does not show BAAE frequency, but $\delta f^{2}$ [Fig. 7(b)] begins to show up the BAAE frequency. In the late nonlinear stage, the resonance region of BAAE is very clear for both $\delta f^{2}$ [Fig. 7(c)] and $\delta f$ [Fig. 8(c)]. The evolution of the phase space corresponds to wavelet analysis results—the co-existence of BAE and BAAE is found in the nonlinear stage.

# V. DISCUSSION AND CONCLUSIONS

In this work, the co-existence phenomenon of BAE and BAAE is found in the nonlinear simulations by using GTC, which provides a new mechanism for BAAE excitation in the presence of strong damping for BAAE in tokamak. In our simulations, the Fourier analysis and wavelet analysis show that after the saturation of BAE, a new frequency branch in the BAAE spectral gap is observed. Next, the poloidal mode structures are investigated. It is found that in the nonlinear stage, a new mode branch emerges on the larger radius side of the original BAE, and this new mode branch has a lower rotation speed in the $\theta$ direction than the BAE branch during the evolution of mode structure, which is consistent with the frequency analysis. And the phase space structures of the fast electron perturbed distribution function show that a new resonance region corresponding to BAAE frequency appears after saturation of BAE. Therefore, all the above related aspects suggest that the new mode emerging in our nonlinear simulations is a BAAE branch, nonlinearly co-existing with the BAE branch.

![](images/f006197e1a391584b68c4b8a943391e727b489b0fa7203dfdaea825b25081190.jpg)

<details>
<summary>heatmap</summary>

| λ    | E/Te  | Σδf²(λ, E) |
|------|-------|------------|
| 0.0  | 0     | 225.0      |
| 0.2  | 0     | 208.3      |
| 0.4  | 0     | 196.9      |
| 0.6  | 0     | 184.3      |
| 0.8  | 0     | 172.5      |
| 1.0  | 150   | 168.8      |
| 1.2  | 50    | 160.6      |
| 1.4  | 0     | 152.0      |
</details>

![](images/4d4a53cf4ebce511d79c710f0b79e480a1ba3d9f4051a979c48f425b41d1dd49.jpg)

<details>
<summary>heatmap</summary>

| λ    | E/Te  | Σδf²(λ, E) |
|------|-------|------------|
| 0.0  | 0     | 0.000      |
| 0.2  | 0     | 0.000      |
| 0.4  | 0     | 0.000      |
| 0.6  | 0     | 0.000      |
| 0.8  | 0     | 0.000      |
| 1.0  | 50    | 778.1      |
| 1.2  | 100   | 933.8      |
| 1.4  | 150   | 1245       |
</details>

![](images/8cabb426cf1476a24eab89a68747eb0495aad7c3710e15ca55ab3e4bb30c99a2.jpg)

<details>
<summary>heatmap</summary>

| λ    | E/Te  | Σδf²(λ, E) |
|------|-------|------------|
| 0.0  | 0     | 0.000      |
| 0.2  | 0     | 0.000      |
| 0.4  | 0     | 0.000      |
| 0.6  | 0     | 0.000      |
| 0.8  | 50    | 165.0      |
| 1.0  | 150   | 330.0      |
| 1.2  | 50    | 495.0      |
| 1.4  | 0     | 660.0      |
| 1.6  | 0     | 825.0      |
| 1.8  | 0     | 990.0      |
| 2.0  | 0     | 1155.0     |
| 2.2  | 0     | 1320.0     |
</details>

FIG. 7. Phase space $(E, \lambda)$ structures of $\delta f_{fe}^{2}$ . Dot lines are the wave-particle resonance lines for trapped particles processional frequency $\omega_{BAE} = \omega_{d} = n\omega_{pre}$ . Dotted-dashed lines are the resonance lines for trapped particles processional frequency $\omega_{BAAE} = \omega_{d} = n\omega_{pre}$ . Time steps $(a)-(c)$ are labeled as A–C in Fig. 4.

![](images/a231766a8587b282a18ee69d1e9f06194e03aab145ade737369ccddc7900de30.jpg)

<details>
<summary>scatter</summary>

| λ    | E/Te | Σδf     |
|------|------|---------|
| 1.0  | 150  | 260.0   |
| 1.2  | 50   | 173.5   |
| 1.4  | 0    | 87.00   |
</details>

![](images/31b8c3b5b60b8bbd98a4549e65b586a38a6762bf3213e1fc73efefea65eff836.jpg)

<details>
<summary>heatmap</summary>

| X Range | Y Range | Value |
|---------|---------|-------|
| 0.0-0.8 | 0-150   | -490.0 |
| 0.8-1.2 | 0-150   | -270.0 |
| 1.2-1.4 | 0-150   | -50.00 |
| 1.2-1.4 | 50-150  | 170.0 |
| 1.2-1.4 | 50-150  | 390.0 |
| 1.2-1.4 | 50-150  | 610.0 |
| 1.2-1.4 | 50-150  | 830.0 |
| 1.2-1.4 | 50-150  | 1050.0 |
| 1.2-1.4 | 50-150  | 1270.0 |
</details>

![](images/d697328cac5ed62b233f1f80f66a1c5b8174b44a4d3ccf7f98c7c204028597fc.jpg)

<details>
<summary>heatmap</summary>

| λ    | E/Te | Σδf(λ, E) |
|------|------|-----------|
| 0.0  | 0    | -590.0    |
| 0.2  | 0    | -355.0    |
| 0.4  | 0    | -120.0    |
| 0.6  | 0    | 115.0     |
| 0.8  | 0    | 350.0     |
| 1.0  | 150  | 585.0     |
| 1.2  | 100  | 820.0     |
| 1.4  | 50   | 1055.0    |
| 1.6  | 25   | 1290.0    |
</details>

FIG. 8. Phase space $(E, \lambda)$ structures of $\delta f_{fe}$ . Dot lines are the wave-particle resonance lines for trapped particles processional frequency $\omega_{BAE} = \omega_{d} = n\omega_{pre}$ . Dotted-dashed lines are resonance lines for trapped particles processional frequency $\omega_{BAAE} = \omega_{d} = n\omega_{pre}$ . Time steps $(a)-(c)$ are labeled as A–C in Fig. 4.

In addition, we change the profiles and successfully repeat the co-existence phenomenon, which indicates that there should be a certain physical mechanism. One possible intuitive idea is that the free energy excites BAAE instability after BAE absorbing enough free energy and being saturated. The latter is dominant at the beginning. Furthermore, the co-existence phenomenon is also found in the fast ion driven cases, which is not discussed in this paper. The co-existence of BAE and BAAE has been discussed and investigated through mode structures and phase space structures. This work has setup a useful case that can be used to investigate the nonlinear physics of the mode-mode coupling and mode overlap, which may lead to enhancement of particle, moment, and energy transport and will be presented in the near future.

# ACKNOWLEDGMENTS

Authors gratefully acknowledge the useful discussions with Wei Chen, Xuantong Ding, Liming Yu, Yaqi Liu, Huashen Zhang, and Chenxi Zhang. This work was supported by the China National Magnetic Confinement Fusion Science Program under Grant Nos. 2013GB111003 and 2013GB112011, the National Natural Science Foundation of China under Grant Nos. 11675257 and 11675256, the Strategic Priority Research Program of Chinese Academy of Sciences under Grant No. XDB16010300, the Key Research Program of Frontier Science of Chinese Academy of Sciences under Grant No. QYZDJ-SSW-SYS016, and the External Cooperation Program of Chinese Academy of Sciences under Grant No. 112111KYSB20160039. This research used resources of the National Supercomputer Center in Tianjin (NSCC-TJ), the Oak Ridge Leadership Computing Facility at Oak Ridge National Laboratory (OLCF) (DOE Contract No. DE-AC05-00OR22725), and the National Energy Research Scientific Computing Center (NERSC) (DOE Contract No. DE-AC02-05CH11231).

$^{1}$ G. Y. Fu and J. W. Van Dam, Phys. Fluids B 1, 1949 (1989).   
$^{2}$ W. W. Heidbrink, E. J. Strait, M. S. Chu, and A. D. Turnbull, Phys. Rev. Lett. 71, 855 (1993).   
$^{3}$ W. W. Heidbrink, E. Ruskov, E. M. Carolipio, J. Fang, M. A. van Zeeland, and R. A. James, Phys. Plasmas 6, 1147 (1999).

$^{4}$ H. L. Berk, D. N. Borba, B. N. Breizman, S. D. Pinches, and S. E. Sharapov, Phys. Rev. Lett. 87, 185002 (2001).

$^{5}$ B. N. Breizman, H. L. Berk, M. S. Pekker, S. D. Pinches, and S. E. Sharapov, Phys. Plasmas 10, 3649 (2003).

$^{6}$ N. N. Gorelenkov, H. L. Berk, E. Fredrickson, S. E. Sharapov, and JET EFDA Contributors, Phys. Lett. A 370, 70 (2007).

$^{7}$ N. N. Gorelenkov, H. L. Berk, N. A. Crocker, E. D. Fredrickson, S. Kaye, S. Kubota, H. Park, W. Peebles, S. A. Sabbagh, S. E. Sharapov, D. Stutmat, K. Tritz, F. M. Levinton, H. Yuh, and the NSTX Team and JET EFDA Contributors, Plasma Phys. Controlled Fusion 49, B371 (2007).

$^{8}$ E. J. Strait, W. W. Heidbrink, A. D. Turnbull, M. S. Chu, and H. H. Duong, Nucl. Fusion 33, 1849 (1993).

$^{9}$ M. Podestà, R. E. Bell, N. A. Crocker, E. D. Fredrickson, N. N. Gorelenkov, W. W. Heidbrink, S. Kubota, B. P. LeBlanc, and H. Yuh, Nucl. Fusion 51, 063035 (2011).

$^{10}$ M. Garcia-Munoz, I. G. J. Classen, B. Geiger, W. W. Heidbrink, M. A. Van Zeeland, S. Äkäslompolo, R. Bilato, V. Bobkov, M. Brambilla, G. D. Conway, S. D. Graça, V. Igochine, P. Lauber, N. Luhmann, M. Maraschek, F. Meo, H. Park, M. Schneller, G. Tardini, and the ASDEX Upgrade Team, Nucl. Fusion 51, 103013 (2011).

$^{11}$ M. S. Chu, J. M. Greene, L. L. Lao, A. D. Turnbull, and M. S. Chance, Phys. Fluids B 4, 3713 (1992).

$^{12}$ F. Zonca, L. Chen, and R. A. Santoro, Plasma Phys. Controlled Fusion 38, 2011 (1996).

$^{13}$ B. N. Breizman, M. S. Pekker, and S. E. Sharapov, Phys. Plasmas 12, 112506 (2005).

$^{14}$ R. Nazikian, Z. Chang, E. D. Fredrickson, E. Mazzucato, S. H. Batha, R. Bell, R. Budny, C. E. Bush, C. Z. Cheng, A. Janos, F. Levinton, J. Manickam, D. K. Mansfield, H. K. Park, G. Rewoldt, S. Sabbagh, E. J. Synakowski, W. Tang, G. Taylor, and L. E. Zakharov, Phys. Plasmas 3, 593 (1996).

$^{15}$ P. Buratti, P. Smeulders, F. Zonca, S. V. Annibaldi, M. D. Benedetti, H. Kroegler, G. Regnoli, O. Tudisco, and the FTU-Team, Nucl. Fusion 45, 1446 (2005).

$^{16}$ W. Chen, X. Q. Ji, Q. W. Yang, X. T. Ding, Y. Liu, B. B. Feng, Y. Huang, W. Li, Y. Zhou, J. Zhou, X. M. Song, L. C. Li, X. R. Duan, and the HL-2A Team, J. Phys. Soc. Jpn. 79, 044501 (2010).

$^{17}$ C. Nguyen, X. Garbet, R. Sabot, L. G. Eriksson, M. Goniche, P. Maget, V. Basiuk, J. Decker, D. Elbeze, T. A. Huysmans, A. Macor, J. L. Segui, and M. Schneider, Plasma Phys. Controlled Fusion 51, 095002 (2009).

$^{18}$ H. S. Zhang, Z. Lin, and I. Holod, Phys. Rev. Lett. 109, 025001 (2012).

$^{19}$ X. Wang, S. Briguglio, L. Chen, C. Di Troia, G. Fogaccia, G. Vlad, and F. Zonca, Phys. Rev. E 86, 045401 (2012).

$^{20}$ W. Park, E. V. Belova, G. Y. Fu, X. Z. Tang, H. R. Strauss, and L. E. Sugiyama, Phys. Plasmas 6, 1796 (1999).

$^{21}$ K. L. Wong, M. S. Chu, T. C. Luce, C. C. Petty, P. A. Politzer, R. Prater, L. Chen, R. W. Harvey, M. E. Austin, L. C. Johnson, R. J. La Haye, and R. T. Snider, Phys. Rev. Lett. 85, 996 (2000).

$^{22}$ X. T. Ding, Y. Liu, G. C. Guo, E. Y. Wang, K. L. Wong, L. W. Yan, J. Q. Dong, J. Y. Cao, Y. Zhou, J. Rao, Y. Yuan, H. Xia, Y. Liu, and the HL-1M Group, Nucl. Fusion 42, 491 (2002).

$^{23}$ W. Chen, X. T. Ding, Q. W. Yang, Y. Liu, X. Q. Ji, Y. P. Zhang, J. Zhou, G. L. Yuan, H. J. Sun, W. Li, Y. Zhou, Y. Huang, J. Q. Dong, B. B. Feng, X. M. Song, Z. B. Shi, Z. T. Liu, X. Y. Song, L. C. Li, X. R. Duan, Y. Liu, and HL-2A Team, Phys. Rev. Lett. 105, 185004 (2010).

$^{24}$ W. Chen, X. T. Ding, Y. Liu, Q. W. Yang, X. Q. Ji, G. L. Yuan, Y. P. Zhang, M. Isobe, Y. B. Dong, Y. Huang, J. Zhou, Y. Zhou, W. Li, B. B. Feng, X. M. Song, J. Q. Dong, Z. B. Shi, X. R. Duan, and HL-2A Team, Nucl. Fusion 51, 063010 (2011).   
$^{25}$ J. Y. Cheng, W. L. Zhang, Z. Lin, I. Holod, D. Li, Y. Chen, and J. T. Cao, Phys. Plasmas 23, 052504 (2016).   
$^{26}$ N. N. Gorelenkov, M. A. Van Zeeland, H. L. Berk, N. A. Crocker, D. Darrow, E. Fredrickson, G. Y. Fu, W. W. Heidbrink, J. Menard, and R. Nazikian, Phys. Plasmas 16, 056107 (2009).   
$^{27}$ L. Chen and F. Zonca, Phys. Plasmas 24, 072511 (2017).   
$^{28}$ D. S. Darrow, E. D. Fredrickson, N. N. Gorelenkov, A. L. Roquemore, and K. Shinohara, Nucl. Fusion 48, 084004 (2008).   
$^{29}$ D. Curran, P. Lauber, P. J. Mc Carthy, S. da Graca, V. Igochine, and the ASDEX Upgrade Team, Plasma Phys. Controlled Fusion 54, 055001 (2012).   
$^{30}$ M. Isobe, K. Ogawa, A. Shimizu, M. Osakabe, S. Kubo, K. Toi, and the LHD Experiment Group, Plasma Sci. Technol. 17, 276 (2015).   
$^{31}$ C. B. Deng, D. L. Brower, B. N. Breizman, D. A. Spong, A. F. Almagri, D. T. Anderson, F. S. B. Anderson, W. X. Ding, W. Guttenfelder, K. M. Likin, and J. N. Talmadge, Phys. Rev. Lett. 103, 025003 (2009).   
$^{32}$ S. R. Haskey, B. D. Blackwell, C. Nuhrenberg, A. Konies, J. Bertram, C. Michael, M. J. Hole, and J. Howard, Plasma Phys. Controlled Fusion 57, 095011 (2015).   
$^{33}$ H. S. Zhang, Y. Q. Liu, Z. Lin, and W. L. Zhang, Phys. Plasmas 23, 042510 (2016).   
$^{34}$ Y. Q. Liu, Z. Lin, H. S. Zhang, and W. L. Zhang, Nucl. Fusion 57, 114001 (2017).   
$^{35}$ F. Zonca, A. Biancalani, I. Chavdarovski, L. Chen, C. Di Troia, and X. Wang, J. Phys.: Conf. Ser. 260, 012022 (2010).   
$^{36}$ D. Y. Eremin and A. Könies, Phys. Plasmas 17, 012108 (2010).   
37I. Chavdarovski1 and F. Zonca, Phys. Plasmas 21, 052506 (2014).   
$^{38}$ N. N. Gorelenkov and W. W. Heidbrink, Nucl. Fusion 42, 150 (2002).

$^{39}$ C. Z. Cheng, N. N. Gorelenkov, and C. T. Hsu, Nucl. Fusion 35, 1639 (1995).   
$^{40}$ See www.iter.org for improvement of device parameters.   
$^{41}$ Z. Lin, T. S. Hahm, W. W. Lee, W. M. Tang, and R. B. White, Science 281, 1835 (1998).   
$^{42}$ I. Holod, W. L. Zhang, Y. Xiao, and Z. Lin, Phys. Plasmas 16, 122307 (2009).   
$^{43}$ Y. Xiao, I. Holod, Z. X. Wang, Z. Lin, and T. G. Zhang, Phys. Plasmas 22, 022516 (2015).   
$^{44}$ W. L. Zhang, Z. Lin, and L. Chen, Phys. Rev. Lett. 101, 095001 (2008).   
$^{45}$ Y. Xiao and Z. Lin, Phys. Rev. Lett. 103, 085004 (2009).   
$^{46}$ W. L. Zhang, I. Holod, Z. Lin, and Y. Xiao, Phys. Plasmas 19, 022507 (2012).   
$^{47}$ J. McClenaghan, Z. Lin, I. Holod, W. J. Deng, and Z. X. Wang, Phys. Plasmas 21, 122519 (2014).   
$^{48}$ D. J. Liu, W. L. Zhang, J. McClenaghan, J. Q. Wang, and Z. Lin, Phys. Plasmas 21, 122520 (2014).   
$^{49}$ A. Kuley, Z. Lin, J. Bao, X. S. Wei, Y. Xiao, W. L. Zhang, G. Y. Sun, and N. J. Fisch, Phys. Plasmas 22, 102515 (2015).   
$^{50}$ J. Bao, Z. Lin, A. Kuley, and Z. X. Lu, Plasma Phys. Controlled Fusion 56, 095020 (2014).   
$^{51}$ A. J. Brizard and T. S. Hahm, Rev. Mod. Phys. 79, 421 (2007).   
$^{52}$ Z. Lin and L. Chen, Phys. Plasmas 8, 1447 (2001).   
$^{53}$ W. W. Lee, J. Comput. Phys. 72, 243 (1987).   
$^{54}$ Z. Lin and W. W. Lee, Phys. Rev. E 52, 5646 (1995).   
$^{55}$ W. Deng, Z. Lin, I. Holod, Z. Wang, Y. Xiao, and H. Zhang, Nucl. Fusion 52, 043006 (2012).   
$^{56}$ L. Chen, J. Geophys. Res. 104, 2421, doi:10.1029/1998JA900051 (1999).   
$^{57}$ H. S. Zhang and Z. Lin, Phys. Plasmas 17, 072502 (2010).   
$^{58}$ H. S. Zhang, Z. Lin, W. Deng, I. Holod, Z. X. Wang, Y. Xiao, and W. L. Zhang, Phys. Plasmas 20, 012510 (2013).