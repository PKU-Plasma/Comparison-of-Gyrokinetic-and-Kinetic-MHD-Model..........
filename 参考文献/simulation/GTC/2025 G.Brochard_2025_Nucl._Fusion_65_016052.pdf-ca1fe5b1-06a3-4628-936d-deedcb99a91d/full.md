PAPER • OPEN ACCESS

# Saturation of fishbone instability through zonal flows driven by energetic particle transport in tokamak plasmas

To cite this article: G. Brochard  2025  65 016052

View the article online for updates and enhancements.

# You may also like

Transport and confinement physics:- Chapter 2 of the special issue: on the path to tokamak burning plasma operation M. Yoshida, R.M. McDermott, C. Angioni et al.

Experimental research on the TCVtokamak B.P. Duval, A. Abdolmaleki, M. Agostini et al.

Model-predictive kinetic control with data-- driven models on EAST D. Moreau, S. Wang, J.P. Qian et al.

# Saturation of fishbone instability through zonal flows driven by energetic particle transport in tokamak plasmas

G. Brochard1,2,∗, C. Liu3, X. Wei2, W. Heidbrink2, Z. Lin2, M.V. Falessi4,5, F. Zonca 4,6 , Z. Qiu4,6, N. Gorelenkov3, C. Chrystal7, X. Du7, J. Bao8, A.R. Polevoi1, M. Schneider1, S.H. Kim1, S.D. Pinches1, P. Liu2, J.H. Nicolau2 , H. Lütjens9 and the ISEP group

1 ITER organization, Route de Vinon-sur-Verdon, CS 90 046 13067 St., Paul Lez Durance, France   
2 Department of Physics and Astronomy, University of California, Irvine, CA 92697, United States of America   
3 Princeton Plasma Physics Laboratory, Princeton University, PO Box 451, Princeton, NJ 08543, United States of America   
4 Center for Nonlinear Plasma Science and C.R. ENEA Frascati, C.P. 65, 00044 Frascati, Italy   
5 Istituto Nazionale di Fisica Nucleare (INFN), Sezione di Roma, Piazzale Aldo Moro 2, Roma, Italy   
6 Institute for Fusion Theory and Simulation, School of Physics, Zhejiang University, Hangzhou, China   
7 General Atomics, PO Box 85608, San Diego, CA 92186-5608, United States of America   
8 Institute of Physics, Chinese Academy of Sciences, Beijing 100190, China   
9 CPHT, CNRS, Ecole Polytechnique, Institut Polytechnique de Paris, Route de Saclay, 91128 Palaiseau, ´ France

E-mail: guillaume.brochard@iter.org

Received 15 May 2024, revised 4 September 2024

Accepted for publication 26 September 2024

Published 11 December 2024

![](images/7e8e2886c5c30667c0b5f7d6bea6159676dabf0a2bfdc899732a4c55d52b3ff2.jpg)  
CrossMark

# Abstract

Gyrokinetic and kinetic-MHD simulations are performed for the fishbone instability in the DIII-D discharge #178631, chosen for validation of first-principles simulations to predict the energetic particle (EP) transport in an ITER pre-fusion baseline scenario. Fishbone modes are found to generate zonal flows, which dominate the fishbone saturation. The underlying mechanisms of the two-way fishbone-zonal flows nonlinear interplay are discussed in details. Numerical and analytical analyses identify the fishbone-induced EP redistribution as the dominant generation mechanism for zonal flows. The zonal flows modify the nonlinear dynamics of phase space zonal structures, which reduces the amount of EPs able to resonate with the mode, leading to a lower saturation amplitude. Simulation results including zonal flows agree quantitatively with DIII-D experimental measurements of the fishbone saturation amplitude and EP transport, supporting this novel saturation mechanism by self-generated zonal flows. Moreover, the wave-particle mode-locking mechanism is shown to determine quantitatively the fishbone frequency down-chirping, as evident in GTC simulation results in agreement with predictions from analytical theory. Finally, the fishbone-induced zonal flows are

![](images/93f6cd1f6cb9fc59d8648f3cbc9e8e71d1be6e3897f502336e19320751e58005.jpg)

Original Content from this work may be used under the terms of the Creative Commons Attribution 4.0 licence. Any

further distribution of this work must maintain attribution to the author(s) and the title of the work, journal citation and DOI.

possibly responsible for the formation of an ion internal transport barrier (ITB) in the DIII-D discharge. Based on the low EP transport and the large zonal flow shearing rates associated with the fishbone instability in gyrokinetic simulations of the ITER scenario, it is conjectured that high performance scenarios could be designed in ITER burning plasmas through fishbone-induced ITBs.

Keywords: energetic particles, zonal flows, fishbone, gyrokinetic, kinetic-MHD, ITB, chirping

(Some figures may appear in colour only in the online journal)

# 1. Introduction

Energetic Particles (EPs) play a critical role in burning plasmas such as those of ITER [1] by providing plasma self-heating through the thermalization of fusion-born alpha particles on the thermal bulk plasma which compensates for the power losses associated with collisional and turbulent transport. EPs however tend to destabilize plasma instabilities that arise at various spatial scales such as meso-scale Alfvén eigenmodes [2] and global kinetic-MHD modes, that degrade EP confinement in the core plasma. Understanding and predicting quantitatively the EP transport in burning plasmas is therefore essential to design plasma scenarios that can achieve high fusion performance, ITER operations aiming in particular at a fusion gain of Q ⩾ 10.

The instability named fishbone [3, 4] is one of these global kinetic-MHD modes that could induce a large EP transport due to their macroscopic extent that can cover up to half of the tokamak minor radius. The EP transport associated with this instability is mostly determined by the saturation amplitude of the fishbone mode. The saturation mechanism typically associated with fishbones is the flattening of the EP distribution gradients in phase space through wave-particle resonant interaction [5, 6]. However other nonlinear processes could participate in the saturation of fishbones, such as n = 0 zonal flows [7]. Zonal flows are indeed known to play a critical role in the nonlinear saturation of both drift-waves [8] and Alfvén eigenmodes [9–12]. As fishbones were observed in multiple kinetic-MHD simulations to nonlinearly generate zonal flows [6, 13, 14], such flows could have a significant impact on their saturation. However to quantify selfconsistently this impact, the kinetic contribution of thermal ions needs to be retained to account for the zonal flows’ collisionless damping [15]. Moreover, the generation mechanism for fishbone-induced zonal flows has not been clearly established, even though previous works conjectured that a zonal electric field could be produced through the fishbone EP redistribution [16–18]. Gyrokinetic simulations are required to confirm such a mechanism for the fishbone mode. The generation of strongly sheared zonal flows by fishbones could also have a significant impact of turbulent transport [19] through cross-scale interactions common in both fusion [20] and astrophysical plasmas [21]. Furthermore, the non-adiabatic frequency down-chirping of plasma waves, common in both laboratory [6, 22–25] and astrophysical plasmas [26, 27], plays an important role in the fishbone-induced EP transport. Theoretical studies [28, 29] attribute this phenomenon to a mode-locking occurring between the fishbone mode and resonant EPs, which maximizes wave-particle power transfer and leads to EP transport through avalanche processes. Illustrating self-consistently such a mechanism would therefore provide a better understanding of these nonlinear processes and help identify actuators that can reduce EP transport in tokamak plasmas.

In this work, first-principles simulations are performed to study the two-way nonlinear interplay between fishbone modes and zonal flows. A DIII-D experiment [30] is chosen for experimental validation of first-principles simulations to predict the EP transport in an ITER baseline scenario of the second Pre-Fusion Power Operation phase (PFPO-2) of the 2016 baseline [31–33]. Global gyrokinetic GTC [8, 34, 35] simulations self-consistently show that fishbone modes can generate zonal flows that dominate their saturation [36]. This novel mechanism for fishbone saturation is supported by quantitative agreements between the simulations with zonal flows and DIII-D measurements for the fishbone amplitude and the drop in neutron emissivity associated with EP transport. Successful comparisons between GTC simulations and analytical models [17, 18] demonstrate that fishbones indeed generate zonal flows through radial currents linked to the EP redistribution. Phase space analysis illustrates that zonal flows are able to induce a Doppler-shift on the fishbone resonances, thereby restricting the amount of particles able to interact resonantly with the mode through avalanche processes, which leads to lower saturation amplitudes. The chirping rate of fishbone modes in gyrokinetic simulations is found to agree quantitatively with theoretical predictions [28, 29] based on mode-locking, confirming that mode-locking is the underlying mechanism for the non-adiabatic chirping of fishbone modes. Moreover, the shearing rate of fishbone-induced zonal flows is found to exceed the linear growth rate of the most unstable drift-wave modes obtained from GTC electrostatic simulations. The potential suppression of turbulent transport is consistent with the formation of an ion-ITB (Internal Transport Barrier) in this DIII-D experiment shortly after the onset of fishbones, similarly to recent numerical/experimental analysis on the EAST tokamak [14]. These results further highlight the correlation that has long been suspected between fishbones and ITB formation [17], as fishbone modes have often been observed to precede the formation of transport barriers in a large number of tokamak experiments [16, 37–39]. Lastly, fishbone simulations for the ITER scenario recover a marginal EP redistribution and zonal flow shearing rate levels that are sufficient to mitigate microturbulence. The intentional destabilization of fishbone instabilities is therefore proposed as a way to enhance fusion performance in burning plasmas.

The rest of this paper is organized as follows. In section 2, the DIII-D discharge chosen as a matching case for the ITER scenario is discussed. The numerical models and tools used to performed first-principle fishbone simulations are presented in section 3. Results from nonlinear simulations with and without zonal flows, and their comparison with DIII-D measurements are reported in section 4. The underlying mechanisms of the two-way nonlinear interaction between fishbone and zonal flows are detailed in section 5. In section 6, comparisons between numerical and theoretical predictions identify mode-locking to be the key mechanism leading to fishbone frequency down-chirping. Experimental observations of an ion-ITB in the DIII-D experiment are presented in section 7, together with GTC electrostatic simulations highlighting the potential role of fishbone-induced zonal flows in microturbulence suppression. Section 8 discusses results obtained from GTC fishbone simulations for the ITER scenario. Finally, our key results and their perspectives are summarized in section 9.

# 2. Description of the DIII-D experimental discharge and the ITER scenario

The DIII-D discharge #178631 [30] analyzed in this work is a L-mode plasma heated by 3.8 MW of 81 keV deuterium beams in the co-current direction at the midplane, and by 1.0MW of 2nd harmonic central electron cyclotron heating (ECH). The plasma has a near-circular shape, with an elongation of $\kappa = 1 . 1 7$ , a triangularity of $\delta = 0 . 0 7$ , and is limited on the carbon inner wall. The major radius is $R _ { 0 } = 1 . 7 4 \mathrm { m }$ , the minor radius $a = 0 . 6 4 \mathrm { m }$ , the toroidal field is $B _ { 0 } = 2 . 0 \mathrm { T } .$ , the plasma current $I _ { \mathrm { p } } = 0 . 8 8 \mathrm { M A }$ , and the line-average electron density is $n _ { \mathrm { e } , 0 } = \dot { 2 } . 0 \times 1 0 ^ { 1 9 } \mathrm { m } ^ { - 3 }$ . This discharge has been chosen for validation of first-principles simulations, in order to predict the dynamics of EP-driven instabilities dynamics in a ITER pre-fusion baseline plasma during the PFPO-2 phase. This work is itself part of a larger collaboration between the SciDAC Integrated Simulation of Energetic Particles (ISEP) group and the ITPA-EP activities [40]. This collaboration analyses the EP transport in ITER baseline and steady-state plasmas at every relevant spatial scale, ranging from the microscopic scale $( L \sim \rho _ { \mathrm { i } }$ , with $\rho _ { \mathrm { i } }$ the thermal ion Larmor radius) with microturbulence, mesoscopic scale $( L \sim \rho _ { \mathrm { f } } ,$ with $\rho _ { \mathrm { f } }$ the fast ion Larmor radius) with Alfvén Eigenmodes (AEs) up to the macroscopic scale $( L \sim a )$ with MHD modes such as internal kink and fishbone modes. This work focuses on the macroscopic spatial scale with fishbone modes.

The selected ITER baseline scenario is a hydrogen Hmode plasma [31, 32] with $I _ { p } = 7 . 5 \mathrm { M A }$ and $B _ { 0 } = 2 . 6 5 \mathrm { T } ,$ , heated by 33 MW of co-passing tangential beams and 20 MW of ECH. Several criteria were used in selecting a DIII-D experiment matching this ITER scenario. The chosen DIII-D discharge needs to have EP-driven instabilities, preferably weakly driven, to extrapolate to the EP transport in ITER. The DIII-D pulse should also have a similar q profile, $T _ { \mathrm { e } } / T _ { \mathrm { i } }$ ratio, and normalized beta. The DIII-D discharge #178631 at $t =$ 1580 ms has been chosen for this analysis, primarily because it features eleven $n = 1$ fishbone bursts over $t \in [ 1 5 8 0 , 1 7 0 0 ]$ ms as observed in figure 1, and because the weakly reversed shear q profile of this configuration is known accurately and matches very well with the one from the ITER baseline scenario (see figure 3(b)). The normalized beta and temperature ratio are $\beta _ { \mathrm { N } } = 2 . 2$ and $T _ { \mathrm { e } } / T _ { \mathrm { i } } = 1 . 6 7$ in ITER and $\beta _ { \mathrm { N } } = 1 . 3$ and $T _ { \mathrm { e } } / T _ { \mathrm { i } } = 1 . 3 4$ in DIII-D. The time chosen to carry out firstprinciples based simulations of the DIII-D discharge is $t =$ 1580 ms, just before the first fishbone burst, as the EP distribution evolves classically before the MHD activity and can therefore be reconstructed accurately with the NUBEAM code [41]. The q profile is reconstructed using the EFIT code [42] with both Motional Stark Effects (MSEs) [43] and external magnetics constraints. It agrees very well with the ECE data, tracking temporally the $q _ { \mathrm { m i n } }$ value when reversed shear Alfvén eigenmodes (RSAE) and low frequency modes (LFM) are destabilized prior to the fishbone burst over $t \in [ 8 0 0 , 1 4 0 0 ]$ ms [30]. The time evolution of the $q _ { \mathrm { m i n } }$ value, on-axis quantities and auxiliary heating is displayed on figure 2. The time slice chosen for this analysis is marked by a dashed line. It can be observed that the heating power is constant for multiple fast ion slowing-down times before the onset of fishbone modes, which implies that the mode becomes unstable solely due to the drop of $q _ { \mathrm { m i n } }$ towards $q _ { \mathrm { m i n } } \sim 1$ , the kinetic drive from EPs varying weakly. This drop in $q _ { \mathrm { m i n } }$ is due to the relaxation of the ohmic component of the current density profile. A particularly interesting observation is that the core ion temperature increases by 50% after the onset of fishbones while the electron temperature barely changes, which implies that the fishbone modes potentially trigger an ion-ITB in this DIII-D plasma, as there is no additional heating power at that time. Such an observation is reminiscent of similar findings in ASDEX [16], MAST [37], HL-2A [29] and EAST [39] plasmas. Therefore, beyond being a good match for validation purposes, this discharge is also particularly well suited to study the nonlinear interplay between fishbones, zonal flows and microturbulence, as fishbones have been identified as the potential cause for increased plasma performance in a large number of tokamak experiments.

# 3. Simulation setups

The global gyrokinetic code GTC was the primary code used for the nonlinear modeling of n = 1 fishbone modes in the DIII-D discharge and the ITER scenario. As described in appendix A.1, GTC solves nonlinear gyrokinetic equations for both thermal and fast ions, while the electron drift kinetic equation is truncated to the electron adiabatic responses for the simulation of the low frequency fishbone instability reported in this paper. Two other first-principles codes, the kinetic-MHD codes M3D-C1 [44, 45] and XTOR-K [46, 47], were also utilized to provide comparisons of nonlinear modeling results with GTC. They are described respectively in appendix A.2 and A.3. The capability of a gyrokinetic electromagnetic code such as GTC to simulate low-n global MHD modes was recently demonstrated in a verification and validation (V&V) work [48]. This V&V study was conducted for n = 1 internal kink modes in another DIII-D plasma, the verification involving in particular a benchmark between GTC, M3D-C1, XTOR-K and two other MHD codes in the ideal MHD limit.

![](images/f51a4f67d0ab7599b5cf7ce0353aba085ed775b132ab96e5faeb5c3a911134bc.jpg)

<details>
<summary>heatmap</summary>

| TIME (ms) | FREQUENCY (kHz) |
| --------- | --------------- |
| 1500      | 0               |
| 1550      | 0               |
| 1600      | 20              |
| 1650      | 15              |
| 1700      | 10              |
</details>

Figure 1. Spectogram of the cross power between two magnetic probes separated toroidally by $a \sim \pi / 6$ angle, highlighting eleven $n = 1$ fishbone bursts over t [1580,1700] ms.

![](images/4eb70abcdbdc1d822e2a75ab4e593fb4d6adb73ea942cf1ac4cea2d0b2047baa.jpg)  
Figure 2. Time evolution of experimental signals from DIII-D discharge #178631 (a) Plasma current and minimum safety factor value (b) on-axis electron density (c) on-axis electron and ion temperature (d) Beam and Electron Cylclotron Heating (ECH) power.

The usual gyrokinetic ordering $k _ { | | } / k _ { \perp } \ll 1$ is respected for n = 1 global MHD modes, as $k _ { | | } \sim 0$ and $k _ { \perp } ^ { - 1 } \sim r _ { \mathrm { r e s } } ,$ , with $r _ { \mathrm { r e s } }$ the resonant surface at which $\mathbf { k } \cdot \mathbf { \ddot { B } } _ { 0 } = 0 , 1$ k being the mode wave vector.

The MHD equilibrium, the plasma profiles and the EP distribution of the DIII-D discharge at t = 1580 ms were respectively reconstructed by the EFIT, TRANSP [49], and NUBEAM [41] codes. The TRANSP plasma profiles were partly modified to enforce the pressure balance of the MHD equilibrium computed by EFIT, the sum of the partial pressures from TRANSP being larger than the total MHD pressure in EFIT. Given that the EP scalar pressure profile has the largest uncertainty in TRANSP simulations, it is redefined as $p _ { f } = p _ { \mathrm { t o t , E F I T } } - p _ { \mathrm { i } }$ ,TRANSP − pe,TRANSP, which still yields a large fast ion beta of $\beta _ { \mathrm { f } } / \beta _ { \mathrm { t o t } } = 5 4 \%$ . This modification is crucial to study global MHD modes, as a magnetic configuration that does not have a self-consistent pressure balance $\nabla p =$ $( \nabla \times { \bf B } _ { 0 } ) \times { \bf B } _ { 0 } / \mu _ { 0 }$ strongly modifies their linear stability [50]. The partial pressure profiles of the DIII-D configuration are displayed in figure 3(a).

The numerical EP distribution from the NUBEAM code is computed in the 4D phase space $( E , \nu _ { | | } , R , Z )$ , E being the particles’ kinetic energy, R and Z their cartesian position in the poloidal plane. This distribution is shown in figure 3(c) in the $( E , \nu _ { \parallel } / \nu )$ diagram, summing over the different (R, Z) contributions. Three injection energies can be observed at $E _ { 0 } \sim 7 0 \mathrm { k e V } ,$ $E _ { 0 } / 2$ and $E _ { 0 } / 3$ , which is characteristic of EP distributions resulting from beams with positive-ion sources [51], as used in DIII-D. Such a complex numerical distribution cannot however be used directly in GTC yet. The code using a PIC δf method to describe fast ions, representing an arbitrary numerical distribution $F _ { a r b }$ would require a precise computation of its first order derivatives $\nabla F _ { a r b } | _ { \mu , \nu _ { | | } }$ and $\partial _ { \nu _ { | | } } F _ { a r b } | _ { \mu , { \bf X } }$ in the phasespace vicinity of each marker to iterate the weight equation [35], which is not straightforward. A general method that can provide smooth $C ^ { 2 }$ inputs for $\delta f$ and full-F codes from numerical distributions, obtained with Fokker-Planck codes [41, 52] or experimental measurements [53], will soon be reported in another publication, expanding on a previous work [54] performed for the ITER IMAS (Integrated Modeling & Analysis Suite) platform [55]. Therefore, to circumvent this issue, the NUBEAM distribution is fitted analytically in GTC, M3D-C1 and XTOR-K, by employing a set of three anisotropic slowingdown distributions with different injection energies. This is an important step for the simulations of fishbone modes, as their drive is significantly modified when using realistic distributions such as slowing-down distributions, compared to equivalent Maxwellian distributions. The analytical distribution implemented in GTC reads

$$
F _ {\mathrm{SD,ani}} (v, \lambda , \psi) = \frac {1}{C} \frac {n _ {f} (\psi)}{v ^ {3} + v _ {c} ^ {3}} e ^ {- \left(\frac {\lambda - \lambda_ {0}}{\Delta \lambda}\right) ^ {2}} \sum_ {i = 1} ^ {3} \alpha_ {i} H \left(v _ {0} / \sqrt {i} - v\right) \tag {1}
$$

with v the particles velocity, $\lambda = \mu B _ { 0 } / E$ the pitch angle, ψ the poloidal flux, $n _ { \mathrm { f } }$ the EP density profile, $\nu _ { \mathrm { c } }$ the critical velocity, $\nu _ { 0 }$ the injection velocity, C a normalization constant and H the Heaviside function. The anisotropy of the distribution is described by a Gaussian in the λ direction, λ0 being the pitch angle peak and $\Delta \lambda$ the pitch angle width. The $\alpha _ { i }$ factors describe the strength of each injection energy peak, their value is within [0, 1] and their sum is equal to one. An analytical fit of the NUBEAM distribution using equation (1) is displayed on figure 3(d), where the following parameters have been chosen : $E _ { 0 } = 7 0 \mathrm { k e V } , \nu _ { 0 } = 2 . 5 9 \times$ $1 0 ^ { 6 } \mathrm { m . s ^ { - 1 } } , \lambda _ { 0 } = 0 . 6 , \Delta \lambda = 0 . 3 , \alpha _ { 1 } = 0 . 9 , \alpha _ { 2 } = 0 . 0 6 , \alpha _ { 3 } =$ 0.04. The critical velocity is also chosen to be constant to best fit the NUBEAM distribution, using $\nu _ { c } = 1 . 2 9 \nu _ { 0 }$ . Due to the beams alignment, the experimental distribution is mostly composed of co-going particles with $\nu _ { \parallel } / \nu > 0 .$ . The pitch angle Gaussian in equation (1) not discriminating against the $\nu _ { \parallel }$ direction, this feature of the NUBEAM distribution is enforced by only loading markers with $\nu _ { \parallel } > 0$ . The EP density profile is not directly taken from TRANSP, as TRANSP is using a Maxwellian approximation for EPs. Instead, the EP density profile is imposed as to maintain the pressure balance of the MHD equilibrium following $n _ { \mathrm { f } } = p _ { \mathrm { f } } / T _ { \mathrm { f } }$ , with $T _ { \mathrm { f } } =$ $\int \mathrm { d } ^ { 3 } \mathbf { v } \ m \nu ^ { 2 } ( F _ { \mathrm { S D , a n i } } / n _ { \mathrm { f } } )$ the equivalent Maxwellian temperature profile for slowing-down distributions. It should be noted here that the EFIT reconstruction considered in this work is isotropic, and does not take into account the anisotropic contribution from the beam ions. Retaining such a contribution in equilibrium codes is possible [56, 57], however the GTC code is not currently capable of handling anisotropic equilibria, which require describing 1D equilibrium quantities such as density profiles as 2D functions. A generalization of the GTC code towards anisotropic equilibria will be considered in a future work, as the EP beta in present-day tokamaks is significant, making therefore the MHD equilibrium non-negligibly anisotropic, which can affect the stability of global EP-driven modes. Such a limitation is however less stringent for future burning plasmas experiments, as the $\beta _ { \mathrm { f } } / \beta _ { \mathrm { t o t } }$ ratio will be of order 10%–20%, i.e. the ratio of the slowing down time to the energy confinement time.

The plasma profiles and the EP distribution for the selected ITER scenario have been computed with the ASTRA code [58, 59]. The partial pressure profiles and the EP distribution in the $( E , \nu _ { \parallel } / \nu )$ phase space diagram are shown on figures 4(a) and (b). The beam distribution is also mostly co-passing, and is fitted analytically in figure 4(c) with equation (1) using $E _ { 0 } = 8 7 0 \mathrm { k e V } , \nu _ { \mathrm { c } } = 7 . 0 7 \nu _ { 0 } , \lambda _ { 0 } = 0 . 3 4 , \Delta \lambda = 0 . 1 8 , \alpha _ { 1 } = 1$ .

In all nonlinear simulations, the simulation domains contain the whole plasma volume. GTC uses an outer edge buffer past $\rho _ { \mathrm { T } } \sim 0 . 8 .$ , with $\rho _ { \mathrm { T } }$ the normalized square root of the toroidal flux $\psi _ { \mathrm { T } } ,$ , after which all equilibrium gradients are removed in both DIII-D and ITER configurations. GTC simulations use gyrokinetic thermal and fast ions described with a $\delta f$ method, and massless fluid electrons evolved with an electron continuity equation [35]. The electron contribution to zonal density is artificially removed in nonlinear simulations, based on their adiabatic response and to avoid numerical instabilities. This aspect will be detailed further in section 5.1. M3D-C1 also uses a δf method with both thermal ion and fast ion kinetic effects. XTOR-K only describes kinetically the fast ions, with a full-F approach and a 6D full-orbit method resolving the EP gyroradius. Only the $n = 0$ and $n = 1$ modes are retained in GTC and M3D-C1 simulations, as to specifically study the interplay existing between $n = 1$ fishbone modes and $n = m = 0$ zonal flows. XTOR-K simulations are however restricted to the $n = 1$ modes only, for two reasons. Firstly because realistic simulations of zonal flows need to take into account their collisionless damping, due to both thermal and fast ions kinetic effects. Neglecting thermal ion kinetic effects would then underestimate the zonal flows residual levels [15]. Moreover, since XTOR-K employs a full-F method, the code does not split the $n = 0$ mode into equilibrium and perturbed parts to only evolve the perturbed components, as performed with codes using a δf method. When considering an isotropic MHD equilibrium with an anisotropic EP distribution, this leads to an important evolution of the $n = 0$ equilibrium that significantly perturbs the growth of the $n = 1$ fishbone modes. For these reasons, $n = 0$ modes are currently filtered out in XTOR-K simulations. Convergence studies have been carried out over spatial grid size, time step, number of particles per cells and radial boundary treatment in all codes. Specifically, the radial, poloidal and parallel/toroidal grid resolution used for GTC and XTOR-K were respectively $N _ { \psi } = 1 0 0 , 2 0 0 ; N _ { \theta } =$ 250 at $r = 0$ .5a (r∆θ is constant on each flux surface), 64; $N _ { \zeta | \varphi } = 2 4 , 1 2$ . M3D-C1 uses a 3D mesh with 8 poloidal planes at different toroidal angles, each poloidal plane containing 5629 triangle elements. In GTC we imposed a Gaussian radial boundary decay from $\rho _ { \mathrm { T } } \sim 0 . 8$ to $\rho _ { \mathrm { T } } = 1$ , while XTOR-K and M3D-C1 use respectively at the edge a free-slip and a no-slip boundary condition. In GTC simulations, $1 0 ^ { 3 }$ markers per cell were used for both thermal ions and fast ions, where a cell is a 3D volume $\Delta \psi \Delta \theta ( \psi ) \Delta \zeta$ in the torus, amounting to a total of $\sim 6 \times 1 0 ^ { 8 }$ markers for both species. XTOR-K full-f simulations uses $2 \times 1 0 ^ { 8 }$ markers, similarly to $[ 6 , 4 7 ]$ . In M3D-C1 simulations, $1 . 6 \times 1 0 ^ { 7 }$ particle markers were employed, evenly split between fast and thermal ions.

![](images/611ea4af144368bc68b813e6b81b3ff4c23e6825e76c30706c03526682567f57.jpg)

<details>
<summary>line</summary>

| ρ_T | P_tot,EFIT | P_e,TRANSP | P_i,TRANSP | P_f = P_tot - P_e - P_i |
| --- | --- | --- | --- | --- |
| 0.0 | 80000 | 25000 | 10000 | 43000 |
| 0.2 | 60000 | 20000 | 8000 | 35000 |
| 0.4 | 35000 | 12000 | 6000 | 22000 |
| 0.6 | 20000 | 7000 | 4000 | 12000 |
| 0.8 | 10000 | 4000 | 2500 | 6000 |
| 1.0 | 5000 | 2000 | 1500 | 3000 |
</details>

(a)

![](images/fa94baf1bac9bbcafa1a229ac91d311f92c71ddb27014c08a468010213455ce7.jpg)

<details>
<summary>line</summary>

| ρ_T | DIII-D #178631 | ITER #101006 |
| --- | --- | --- |
| 0.0 | 1.2 | 1.0 |
| 0.2 | 1.1 | 1.0 |
| 0.4 | 1.2 | 1.0 |
| 0.6 | 1.8 | 1.5 |
| 0.8 | 2.8 | 2.2 |
| 1.0 | 4.5 | 3.7 |
</details>

(b)

![](images/85a2440391711df0030a75d0ae2fbe3a4c2eff74f3451847a40b73d3c246bd31.jpg)

<details>
<summary>heatmap</summary>

| E(keV) | v∥/v | Density |
|--------|------|---------|
| 20     | 0.8  | High    |
| 60     | 0.6  | Medium  |
| 80     | 0.4  | Low     |
| 100    | 0.2  | Very Low|
</details>

（c）

![](images/1a405d7dcf22148d4e4010ae0d64ab207e0b87506a0c4e2019707059a4fc7b12.jpg)

<details>
<summary>heatmap</summary>

| E (keV) | v∥/v |
|---|---|
| 20 | 0.7 |
| 40 | 0.65 |
| 60 | 0.7 |
| 80 | 0.65 |
| 100 | 0.6 |
</details>

(d)

Figure 3. DIII-D #178631 numerical equilibrium at $t = 1 5 8 0$ ms. (a) Partial pressure profiles (b) Safety factor profiles, for both DIII-D and ITER scenarios. (c) NUBEAM and (d) analytical NBI distributions in the $( E , \nu _ { \parallel } / \nu )$ phase space diagram.   
![](images/bb25b7e6fa5065e7aa79c726f0d97f193c3654a15886952f531c4029a8e37589.jpg)

<details>
<summary>line</summary>

| ρ_T | P_tot, EFIT | P_e, ASTRA | P_i, ASTRA | P_f, ASTRA |
| --- | --- | --- | --- | --- |
| 0.0 | 120000 | 55000 | 45000 | 20000 |
| 0.2 | 110000 | 52000 | 42000 | 22000 |
| 0.4 | 95000 | 48000 | 38000 | 18000 |
| 0.6 | 75000 | 42000 | 32000 | 12000 |
| 0.8 | 55000 | 35000 | 28000 | 8000 |
| 1.0 | 35000 | 25000 | 22000 | 5000 |
</details>

(a)

![](images/263d42ea5f2f71e252449582232997964641139b40779bbd5204e50e994487ce.jpg)

<details>
<summary>heatmap</summary>

| E (MeV) | V/V    |
|---------|--------|
| 0.0     | 0.8    |
| 0.2     | 0.6    |
| 0.4     | 0.4    |
| 0.6     | 0.2    |
| 0.8     | 0.0    |
| 1.0     | -0.2   |
| 1.2     | -0.4   |
</details>

(b)

![](images/9e1824b41f03f974f56ca7ab895e73a18c4ee6c7d5b06f6138d37062de77116e.jpg)

<details>
<summary>heatmap</summary>

| E (MeV) | -0.5 | 0.0 | 0.5 |
|---------|------|-----|-----|
| 0.2     |      |     |     |
| 0.4     |      |     |     |
| 0.6     |      |     |     |
| 0.8     |      |     |     |
| 1.0     |      |     |     |
| 1.2     |      |     |     |
</details>

(c）  
Figure 4. ITER #1001 006 numerical equilibrium at $t = 1 5 8 0$ ms. (a) Partial pressure profiles (b) ASTRA and (c) analytical NBI distributions in the $( E , \nu _ { \parallel } / \nu )$ phase space diagram.

# 4. Nonlinear modeling validation against DIII-D experiment

# 4.1. Linear stability of the n = 1 fishbone

The linear stability of the DIII-D configuration to $n = 1$ fishbone modes is described on figure 5 using GTC linear simulations. In the absence of EPs, the $n = 1$ internal kink mode is found stable for this configuration. Fishbone modes are destabilized only when the realistic beam distribution described by equation (1) is used in GTC, past a EP pressure threshold at $p _ { \mathrm { f , t h r e s } } \sim 0 . 8 p _ { \mathrm { f } }$ . When the equivalent Maxwellian distribution is used instead of the anisotropic slowing-down distribution, the fishbone mode is fully stabilized. Slowing-down distributions therefore strongly enhances the drive of fishbone modes compared to Maxwellian distributions, which stresses the fact that global EP-driven modes can indeed be very sensitive to the considered EP distributions. A scan of the fishbone linear stability against the EP on-axis density is displayed in figure 5(a). At the experimental on-axis density $n _ { \mathrm { f , e x p } } ,$ the fishbone mode has a growth rate of $\gamma = 8 . 5 \times 1 0 ^ { 4 } \mathrm { s } ^ { - 1 }$ , and a mode frequency of $\omega / 2 \pi =$ 17kHz. In this paper, the positive sign convention for frequencies corresponds to the ion diamagnetic rotation direction. According to figure 1, the frequency of the $n = 1$ mode in DIII-D is $\omega _ { \mathrm { e x p , l a b } } / 2 \pi \sim 2 2 \mathrm { k H z }$ in the laboratory frame. Taking into account the equilibrium toroidal rotation at $q _ { \mathrm { m i n } } , \omega _ { \mathrm { t o r } } / 2 \pi \sim 8 \mathrm { k H z }$ , the experimental fishbone frequency is $\omega _ { \mathrm { e x p } } / 2 \pi \sim$ 14 kHz in plasma frame, which means that the GTC frequency is in reasonable agreement with the experiment. It should be noted that the fishbone growth rate in GTC simulations is larger than in M3D-C1 and XTOR-K simulations, which respectively have $\gamma = 2 . 4 \times 1 0 ^ { 4 } \mathrm { s } ^ { - 1 }$ and $\gamma = 6 . 7 \times 1 0 ^ { 4 } \mathrm { s } ^ { - 1 }$ . As highlighted in [48] for the internal kink instability, gyrokinetic simulations have additional drift-wave and kinetic shear Alfén wave physics when retaining kinetic ion effects, which tend to further destabilize MHD modes compared to kinetic-MHD simulations. This additional physics could also explain the larger fishbone growth rate observed with GTC. It should however be noted that the purpose of this work is not to conduct an explicit benchmark between the codes as in [48], which demonstrates excellent agreement between gyrokinetic and kinetic-MHD codes for the internal kink in the ideal MHD limit, but rather to provide nonlinear modeling comparisons.

The fishbone mode structure can be observed in the poloidal plane in figure $5 ( b )$ . The mode has a dominant $m = 1$ harmonic that peaks at $q _ { \mathrm { m i n } } = 1 . 0 9$ , and a subdominant yet significant $m = 2$ harmonic that vanishes past the $q = 2$ surface.

Fishbone modes are driven unstable by wave-particles resonances between the fishbone frequency and the EPs poloidal and toroidal frequencies, characterized by the following resonance condition in angle-action coordinates [6]

$$
\omega = l \Omega_ {2} (P _ {\zeta}, \lambda , \mu) + n \Omega_ {3} (P _ {\zeta}, \lambda , \mu) \tag {2}
$$

where l is a relative integer, $\Omega _ { 2 }$ is the poloidal bounce/transit frequency, $\Omega _ { 3 }$ is the toroidal precessional/transit frequency, and $( P _ { \zeta } , \lambda , \mu )$ are the actions i.e. the conserved quantities of the tokamak configuration, with $P _ { \zeta }$ the toroidal canonical momentum, and $\mu$ the magnetic moment. The relevant resonances lines can be identified by projecting the linearly perturbed EP distribution squared ${ \dot { \delta } } { \dot { f ^ { 2 } } }$ in the $( P _ { \zeta } , \lambda )$ phase space at a given $\mu ,$ the resonances being positioned at the locations in phase space where $\delta f ^ { 2 }$ peaks. Two distinct resonances have been found to drive the mode. Since both resonances co-exist at $\begin{array} { r } { \mu B _ { 0 } = 4 5 \mathrm { k e V } , } \end{array}$ this $\mu$ value has been chosen to highlight the nature of the resonances, and more generally to characterize the nonlinear phase space dynamics for this DIII-D configuration in the rest of the paper. The $\delta f ^ { 2 }$ and the $F _ { 0 }$ histograms are respectively displayed in the $( P _ { \zeta } , \lambda )$ diagram at $\mu B _ { 0 } = 4 5$ keV in figures $5 ( c )$ and (d). Two resonances can be identified in figure $5 ( c )$ , which belong to two distinct zones of the constants of motion (CoM) phase space topology, zones which are delimited by black lines in figures 5(c) and (d). These lines have been obtained by initializing EPs on a fine cartesian grid (2000×2000) in the CoM space, and evolving them onto the equilibrium magnetic field to recover their orbit in the poloidal plane. The CoM space topology, displayed on figure $6 ( a )$ , can then be obtained as a function of the particles $( R , \nu _ { \parallel } )$ values when their orbits cross the midplane on both the low field and high field sides. The topology in figure $6 ( a )$ is similar to what is described in [60], figure 3.3. This classification is performed here using a code currently being developed at the ITER organization, based on XTOR-K’s fully-kinetic particle pusher, which converts numerical/experimental distributions into smooth CoM distribution inputs for linear and first-principle codes. As mentioned in section 3, this work will be discussed in an upcoming publication. According to figures 5(c) and 6(a), one resonance is purely due to co-passing particles, while the other is mostly caused by trapped particles (both banana and potato orbits) and partly by stagnation orbits.

![](images/bafad6afae09eb30b1149387058eb2e2af029200b6427540d284969635025886.jpg)

<details>
<summary>line</summary>

| n_EP,0/n_EP,0,exp | γ (s⁻¹)     | ω/2π (Hz) |
| ----------------- | ----------- | --------- |
| 0.0               | 0           | 0         |
| 0.4               | 0           | 0         |
| 1.0               | 85000       | 20000     |
</details>

(a)

![](images/27c6497bf67ff1049a1e6f60e27c23c6e6f9f1b5c83bac0f83b94444717774bc.jpg)

<details>
<summary>contour</summary>

| R (m) | Z (m) | Value |
|-------|-------|-------|
| 1.2   | -0.6  | Low   |
| 1.4   | -0.4  | Medium|
| 1.6   | -0.2  | High  |
| 1.8   | 0.0   | Medium|
| 2.0   | 0.2   | Low   |
| 2.2   | 0.4   | Low   |
</details>

(b)

![](images/fe3d597f4dfcd54b03aa91235d8150448d3a9ceeed7d89706a9e0a05621a4e9f.jpg)

<details>
<summary>line</summary>

| P/ψ_wall | λ=μB₀/E (ω=ω_d) | λ=μB₀/E (ω=Ω₃-Ω₂) |
| -------- | --------------- | ----------------- |
| -0.3     | 1.1             | 0.8               |
| -0.2     | 1.05            | 0.9               |
| -0.1     | 1.0             | 0.95              |
| 0        | 1.0             | 1.0               |
| 0.1      | 0.95            | 0.75              |
| 0.2      | 0.65            | 0.65              |
| 0.3      | 0.6             | 0.6               |
</details>

(c）

![](images/c59273603b868d774262d7bf2c25cbe5db8efb9a26524de6cd4bca217780e407.jpg)

<details>
<summary>line</summary>

| P/ψ_wall | λ=μB₀/E (ω=ω_d) | λ=μB₀/E (ω=Ω₃-Ω₂) |
| -------- | --------------- | ----------------- |
| -0.3     | 1.1             | 0.85              |
| -0.2     | 1.05            | 0.8               |
| -0.1     | 1.0             | 0.75              |
| 0        | 1.0             | 0.7               |
| 0.1      | 0.95            | 0.65              |
| 0.2      | 0.9             | 0.6               |
| 0.3      | 0.85            | 0.6               |
</details>

(d)   
Figure 5. Kinetic-MHD stability of the DIII-D discharge from GTC gyrokinetic simulations. (a) Linear stability of the $n = 1$ fishbone mode against on-axis EP density. $( b ) n = 1$ mode structure of the electrostatic potential $\phi _ { n = 1 } . \left( c \right) \delta f ^ { 2 }$ and (d) $F _ { 0 }$ EP histograms in the $( P _ { \zeta } , \lambda )$ phase space diagram at $\mu B _ { 0 } = \dot { 4 } 5 \mathrm { k e V }$ .

![](images/b72b35dacb40e0c573a8829bc4be2d6593b44fb0354e32bc7d2cee07fbfed367.jpg)

<details>
<summary>area</summary>

CoM phase space topology, μB₀=45keV
| Region | Description |
|---|---|
| Lost | Blue region (unlabeled area) |
| Trapped (banana) | Red region (trapped in banana) |
| Counter-passing | Light blue segment (labeled 'Counter-passing') |
| Co/counter-passing | Yellow segment (labeled 'Co/counter-passing') |
| Co-passing | Green segment (labeled 'Co-passing') |
| Stagnation | Small red segment (labeled 'Stagnation') |
| No orbits | Dark blue region (unlabeled area) |
| Trapped (potato) | Medium blue region (labeled 'Trapped (potato)')
</details>

(a）

![](images/61b77c96ae568a74b51604d2e97d31c02b7128eef3dec7e7f103a0b774bd747a.jpg)

<details>
<summary>heatmap</summary>

Precessional/toroidal transit frequency, μB₀=45keV
| P_ζ/(Zεψ_e) | λ=μB₀/E | ω_d(kHz) |
|---|---|---|
| -0.2 | 1.1 | 0 |
| -0.15 | 1.05 | 0 |
| -0.1 | 1.0 | 0 |
| -0.05 | 0.95 | 0 |
| 0 | 0.9 | 0 |
| 0.05 | 0.85 | 0 |
| 0.06 | 0.85 | 0 |
The chart displays a color-coded contour plot with a dashed red line indicating the critical point of interest for the CoM topology. The legend defines three parameters: ω_d(kHz) in orange, ω=ω_d(μ,λ,P_φ) in red, and CoM topology in black outline.
</details>

Figure 6. (a) Topology of the $( P _ { \zeta } , \lambda , \mu B _ { 0 } = 4 5 \mathrm { k e v } )$ CoM phase space. (b) Precessional/toroidal frequency in the $( P _ { \zeta } , \lambda )$ diagram at $\mu B _ { 0 } = 4 5 \mathrm { k e V }$ .

The resonances identification is performed by following the time evolution of the particles’ poloidal and toroidal angles over their orbits in order to explicitly compute $\Omega _ { 2 }$ and $\Omega _ { 3 }$ in CoM space. $\Omega _ { 3 }$ is displayed in figure $6 ( b )$ . As can be observed in this figure, the EP precessional frequency mostly goes in the ion diamagnetic direction, to the exception of a small zone near the trapped-passing boundary where the precession reverses. This zone is known to destabilize electronic fishbones [23]. The red line in figure 6(b) highlights the location of the $l = 0$ precessional resonance $\omega = \Omega _ { 3 } = \omega _ { d } .$ , crossing CoM zones belonging to potato, banana and stagnation orbits. The same line is also plotted on figures $5 ( c )$ and $( d )$ , identifying the resonance in the trapped-stagnation region as the precessional resonance, as it coincides with the $\bar { \delta f ^ { 2 } }$ structure located in this region. The co-passing resonance is somewhat harder to identify, as the $\Omega _ { 2 } , \Omega _ { 3 }$ frequencies have similar values in this CoM zone, with $\Omega _ { 2 } / 2 \pi \sim \Omega _ { 3 } / 2 \pi \sim 1 . 5 \times 1 0 ^ { 5 }$ kHz. The fishbone frequency being about a tenth of these frequencies, the resonance in the co-passing part of phase space in figure $5 ( c )$ is most likely the $l = - 1$ drift-transit resonance $\omega = \Omega _ { 3 } - \Omega _ { 2 }$ . The $\Omega _ { 2 }$ frequency cannot however yet be computed with a large enough precision to draw a resonance line in CoM space. Instead, the blue line in figures $5 ( c )$ and $( d )$ and figure 6 is obtained from the position of the maximal $\delta f ^ { 2 }$ value at each $\lambda ,$ and therefore represents the $l = - 1$ drift-transit resonance. Lastly, it can be noted in figure $5 ( d )$ that at each resonance location $\partial F _ { 0 } / \partial P _ { \zeta } > 0$ since $F _ { 0 }$ increases with $P _ { \zeta }$ in the vicinity of the resonances), which is a necessary condition to drive kinetic-MHD modes in analytical theory [61], further illustrating that $l = 0$ precessional and $l = - 1$ drifttransit resonances are driving the fishbone mode in this DIII-D configuration.

# 4.2. Fishbone saturation dominated by self-generated zonal flows

As mentioned in section 3, the saturation of $n = 1$ fishbone modes is analyzed here with nonlinear GTC simulations only keeping $n = 1$ modes, with and without $n = m = 0$ zonal flows. This setting is meant to specifically study the two-way nonlinear interplay existing between fishbone modes and zonal flows. The excitation of zonal flows by fishbone bursts is a well-known aspect of this interplay, which was reported both experimentally in CHS [62] and HL-2A [38] plasmas, and numerically in low-n global kinetic-MHD simulations [6, 13, 14]. The nonlinear impact of zonal flows on the $n = 1$ fishbone saturation, if any, is however less clear, the fishbone saturation mechanism being mostly attributed to the flattening of the $\mathrm { E P }$ distribution around linear resonances [5, 6]. Previous numerical works showed that the inclusion of MHD nonlinearities reduces the mode amplitude at saturation of $n = 1$ fishbone instability, because of the additional dissipation brought by the $n = 0 - 4$ side-bands in kinetic-MHD simulations [5, 14]. Nonetheless, the role played specifically by zonal flows in the fishbone saturation was not identified, and needs to be further studied. Such a study requires the inclusion of kinetic thermal ions effects to estimate realistically the zonal flows levels [15], study which can be self-consistently performed with GTC gyrokinetic simulations.

The time evolution of the volume-averaged electrostatic potential $e \langle \phi \rangle / T _ { e }$ in GTC simulations is displayed in figure $7 ( a )$ . The blue and red lines stand respectively for the $n = 1$ mode with and without the inclusion of zonals flows, while the $n = m = 0$ zonal flows themselves are represented by the black line. From these results, it appears that the zonal flows inclusion dominates the fishbone saturation, which indicates that the underlying fishbone saturation mechanism is possibly more complex than the sole wave-particle resonant interaction. In both simulations, the $n = 1$ mode saturates around $t = 0 . 1 5$ ms with an amplitude of $\delta B / B _ { 0 } \sim 2 \times 1 0 ^ { - 3 }$ at $q _ { \mathrm { m i n } }$ with zonal flows, and $\delta B / B _ { 0 } \sim 8 \times 1 0 ^ { - 3 }$ without. The zonal flows are found to be force-driven by the $n = 1$ fishbone modes through $n = \pm 1$ coupling, their linear growth rate being twice that of the fishbone. Zonal flows also experience a spontaneous growth after the saturation of the primary wave, which is a common feature in gyrokinetic simulations [20, 29]. This zonal flow generation is reminiscent of that of Toroidal Alfvén eigenmodes (TAEs), which can likewise generate zonal flows through force-driven processes. It should however be noted that TAEs can also excite zonal flows through modulational instability [63], similarly to microscopic drift-waves such as Ion Temperature Gradients (ITGs) modes and Trapped Electron modes (TEM) [64]. Such results stress that zonal flows can be driven by instabilities occurring at every spatial scales in tokamak plasmas, and play a regulatory role on modes arising at these different scales, as microturbulence and AEs saturation levels are also impacted by zonal flows [8, 11]. It is therefore expected that the overall bulk and EP transport in burning plasmas will depend on complex cross-scale interactions, as recently shown in DIII-D plasmas [20], and discussed theoretically in [65]. It also implies that the inclusion microturbulence and meso-scale AEs can impact the fishbone saturation by affecting the overall zonal flow state. Cross-scale fishbone simulations will be conducted in a future study to quantify these effects. The mode structure of the $n = m = 0$ can be observed on figure $7 ( b )$ , where the radial profile of the zonal poloidal flow is displayed. In GTC the zonal flow ${ \bf { V } } _ { 0 0 }$ is defined as the $E \times B$ flow resulting from the zonal electrostatic potential $\mathbf { V } _ { 0 0 } = \mathbf { b } _ { 0 } \times \nabla \delta \phi _ { 0 0 } / B _ { 0 }$ . The zonal poloidal flow have a macroscopic extent, which differs from the usual microscopic and mesoscopic structures recovered with microturbulence and AEs [66]. This difference is due to the spatial scale of the primary wave (i.e. the fishbone) driving the zonal flows. The zonal flows peak near the $q _ { \mathrm { m i n } }$ location with $V _ { \theta } \sim 1 . 5 \mathrm { k m } { \cdot } \mathrm { s } ^ { - 1 }$ . They are strongly sheared within $\rho \in \left[ 0 , 0 . 6 \right]$ , which can affect microturbulent transport. This aspect will be discussed in greater length in section 7.

The simulated fishbone saturation amplitudes from GTC, M3D-C1 and XTOR-K simulations have been successfully compared to DIII-D experimental measurements, as discussed in [36], supporting the novel saturation mechanism of fishbone modes by self-generated zonal flows. In the limit without zonal flows, the radial envelope of $\delta T _ { \mathrm { e } }$ agrees well between XTOR-K and GTC simulations. However their saturation amplitude $\delta T _ { \mathrm { e } } \sim 5 0 0 - 6 0 0 \mathrm { e V }$ are still larger by about a factor three compared to the experimental level, $\delta T _ { \mathrm { e } } \sim 2 0 0 \mathrm { e V } .$ . With zonal flows in M3D-C1 and GTC simulations, both codes recover a quantitative agreement with the experimental $\delta T _ { \mathrm { e } }$ . Successful comparisons have also been obtained between the experimental neutron drop and the simulated one in GTC simulations. Without zonal flows, the simulated drop is $\delta \Gamma _ { \mathrm { N } } \geqslant 6 \%$ , while with zonal flows $\delta \Gamma _ { \mathrm { N } } \sim 1 . 1 \%$ , which lies within experimental levels $\delta \Gamma _ { \mathrm { N , e x p } } = 0 . 9 \% \pm 0 . 3 \%$ . The zonal flows inclusion therefore strongly reduces the EP transport after saturation, 15% of core EPs being redistributed outside of the $q _ { \mathrm { m i n } }$ surface without zonal flows, while only 3% are redistributed with zonal flows.

![](images/ddce90216a75985a8d49850c7c5ff994eca64b4e1a9e23b6bf5f5d70b9ce2337.jpg)

<details>
<summary>line</summary>

| Time (ms) | n=0, ZFs | n=1, without ZFs | n=1, with ZFs |
| --------- | -------- | ---------------- | ------------- |
| 0.06      | ~10^-4   | ~10^-4           | ~10^-4        |
| 0.08      | ~10^-3   | ~10^-3           | ~10^-3        |
| 0.10      | ~10^-2   | ~10^-2           | ~10^-2        |
| 0.12      | ~10^-1   | ~10^-1           | ~10^-1        |
| 0.14      | ~10^-1   | ~10^-1           | ~10^-1        |
| 0.16      | ~10^-1   | ~10^-1           | ~10^-1        |
| 0.18      | ~10^-1   | ~10^-1           | ~10^-1        |
| 0.20      | ~10^-1   | ~10^-1           | ~10^-1        |
</details>

(a)

![](images/185ad0c6701aa80b21e175feddf98534a0e47988992f09129cdaaf4558e96731.jpg)

<details>
<summary>line</summary>

| ρ_T | V_θ (km.s⁻¹) | σ |
| --- | --- | --- |
| 0.0 | 0.0 | 1.0 |
| 0.2 | -1.6 | 1.2 |
| 0.4 | -1.4 | 1.5 |
| 0.6 | -0.8 | 2.0 |
| 0.8 | -0.2 | 2.8 |
| 1.0 | 0.0 | 4.5 |
</details>

（(b)

Figure 7. (a) Time evolution of volume-averaged perturbed electrostatic potential $e \langle \phi \rangle / T _ { e } ( \mathrm { n } = 0 , 1 )$ . (b) Zonal poloidal flow $V _ { \theta } ~ ( \mathrm { k m \cdot s ^ { - 1 } } )$ after saturation at t = 0.19 ms in GTC simulations. Figure (a) is reproduced from [36]. CC BY 4.0.   
![](images/af73fff490708b300a016180a2ea09fc92ea20bee5dad90015221b6dbde79f6c.jpg)

<details>
<summary>line</summary>

| ρ_T | q_min=1.14 | q_min=1.09 | q_min=1.04 | EFIT |
| --- | --- | --- | --- | --- |
| 0.0 | 1.25 | 1.22 | 1.18 | 1.20 |
| 0.1 | 1.20 | 1.18 | 1.15 | 1.17 |
| 0.2 | 1.15 | 1.13 | 1.10 | 1.12 |
| 0.3 | 1.12 | 1.10 | 1.08 | 1.09 |
| 0.4 | 1.20 | 1.18 | 1.15 | 1.17 |
| 0.5 | 1.40 | 1.38 | 1.35 | 1.37 |
| 0.6 | 1.70 | 1.68 | 1.65 | 1.67 |
| 0.7 | 2.00 | 1.98 | 1.95 | 2.00 |
| 0.8 | 2.20 | 2.18 | 2.15 | 2.20 |
</details>

(a)

![](images/cfd5e6c0008faf638bbe1e74fd1782cd212794a889cc3a3edf69e647e6e233e6.jpg)

<details>
<summary>line</summary>

| q_min | δT_e (eV) | Series        |
|-------|-----------|---------------|
| 1.04  | 700       | no ZFs, CHEASE|
| 1.09  | 500       | no ZFs, EFIT  |
| 1.09  | 320       | ZFs, CHEASE   |
| 1.09  | 220       | ZFs, EFIT     |
| 1.14  | 600       | no ZFs, CHEASE|
| 1.14  | 270       | ZFs, CHEASE   |
</details>

Figure 8. (a) Safety factor profiles used for sensitivity scan (b) scan of saturation amplitude against $q _ { \mathrm { m i n } }$ in GTC simulations.

The fishbone instability being very sensitive to the q profile, whose EFIT reconstruction has a certain degree of uncertainty, a nonlinear scan of the fishbone saturation amplitude has been conducted by varying the $q _ { \mathrm { m i n } }$ value, as displayed in figure 8(a). Such a scan is necessary to confirm that the fishbone-induced zonal flows dominate the saturation of the $n = 1$ fishbone modes. In order to vary the q profile while computing self-consistently the related MHD equilibrium, the EFIT equilibrium has been reprocessed with the equilibrium solver code CHEASE [67]. The CHEASE q profile have been fitted analytically on the EFIT one to have the same $q _ { \mathrm { m i n } }$ and $\rho _ { q _ { \mathrm { m i n } } }$ values. Small variations can be observed between the two profiles, that mostly affect the magnetic shear profile. Based on the CHEASE reconstruction, two additional CHEASE equilibria have been computed, with q profiles that have been shifted as a whole by a constant factor 0.05 to study the impact of the $q _ { \mathrm { m i n } }$ value on the fishbone saturation. In all CHEASE reconstructions, the MHD pressure is kept constant to preserve the drive of the fishbone instability. GTC nonlinear simulations with and without zonal flows have been carried out with these new MHD equilibria. The related fishbone saturation amplitudes are displayed on figure 8(b). Overall, the inclusion of zonal flows in GTC simulations systematically reduces the fishbone amplitude by a factor 2–3, confirming their dominant role in the fishbone saturation. The fishbone amplitude also mostly decreases with increasing $q _ { \mathrm { m i n } }$ values, which is consistent with the stabilization of fishbone modes with $q _ { \mathrm { m i n } }$ values far from unity in analytical theory. Moreover, the small differences in magnetic shear between the CHEASE and EFIT equilibria lead to a 50% increase of the saturation amplitude with zonal flows using the CHEASE equilibrium, highlighting the strong sensitivity of the fishbone dynamics to the q profile.

# 5. Underlying mechanisms of the two-way fishbone-zonal flows interplay

While we showed self-consistently in section 4 that fishbone modes can generate zonal flows that in turn dominate the fishbone nonlinear saturation, the underlying mechanisms leading to this two-way interplay between zonal flows and fishbone have however not been unveiled. In this section, both the zonal flow generation and fishbone saturation mechanisms are described in details.

# 5.1. Generation of zonal flows by fishbone-induced EP transport

Fishbone modes have been suspected for a long time [16–18] to generate zonal flows through the resonant redistribution of EPs. From the MHD perspective, this redistribution leads to a radial current that can indeed drive a $\mathbf { J } \times \mathbf { B }$ torque, leading to the generation of poloidal flows. This can be equivalently formulated from the gyrokinetic perspective, by saying that the resonant EP transport is suspected to create a gyrocenter charge separation, creating a radial electric field that generates poloidal rotation through $E \times B$ flow. This assumption have been investigated with reduced models using an imposed fishbone mode evolution [17] or a predator–prey model [18], coupled with fluid equations to link the fishbone-induced radial current to the poloidal rotation [68, 69]. To confirm that the EP resonant redistribution is indeed the underlying mechanism for the fishbone-induced generation of poloidal flows, a gyrokinetic formalism is needed to evolved self-consistently both the fishbone instability and the zonal electric field resulting from the Poisson equation. The GTC code is therefore well suited to confirm this mechanism.

Two important approximations in these GTC simulations first need to be reported. As mentioned in section 3, a fluid description is adopted for the electronic population, and the contribution of fluid electrons to zonal density is artificially removed. This first assumption is based on the adiabatic response of electrons, the electrons remaining at lowest order confined to their flux surface. The electron zonal density is removed to prevent the onset of numerical instabilities. These numerical issues are most likely due to the second assumption used in GTC simulations. In the code formulation used [70], the zonal part of the Poisson equation is computed separately for accuracy purposes. When solving the zonal components of the Poisson equation, the zonal perturbed densities are computed with a flux-surface average considering the equilibrium flux surfaces. At the mode saturation however, the flux surfaces within the fishbone mode structure depart non-negligibly from the equilibrium ones, with $\delta \psi _ { n = 1 , \mathrm { { m a x } } } \sim 0 . 3 \psi _ { 0 }$ at $q _ { \mathrm { m i n } } .$ . This approximation may explain the possibly numerical highfrequency oscillation (of about 115 khZ) on the $n = 0$ electrostatic potential in the nonlinear phase, whose amplitude scales with particle noise when scanning the marker resolution in GTC simulations. For this reason, short nonlinear simulations are conducted with GTC to limit the impact of this approximation. Longer simulations, necessary for cross-scale analysis, will require to use a different formulation that does not split the zonal from the non-zonal response, as employed in [71] for the simulation of the cross-scale interaction between microturbulence and magnetic islands. The effects of the electron dynamics on the fishbone-induced zonal flow generation will also be investigated in a future study, using this formulation.

To isolate the contribution of the EP redistribution to the zonal flow generation in GTC simulations, the perturbed fluxaveraged radial currents of thermal and fast ions $\langle J _ { i } ^ { \psi } \rangle$ and $\langle J _ { f } ^ { \psi } \rangle$ are computed at each time step. The poloidal flow generation solely due to this radial ion flow can be explicitly computed using the electron and ion momentum equations, including the perturbed thermal and fast ion current as external currents [68, 69]. Retaining the neoclassical contribution of $\left. \mathbf { B } \cdot \nabla \cdot \Pi \right.$ , where Π is the anisotropic pressure tensor, the poloidal flow equation can be cast in the following form, using a large aspect ratio circular approximation for the flux-averaged quantities of the MHD equilibrium quantities [18]

$$
\begin{array}{l} \frac {\partial V _ {\theta}}{\partial t} = \frac {1}{\epsilon^ {2} q ^ {- 2} (1 + 2 q ^ {2} + 1 . 6 3 q ^ {2} \epsilon^ {- 1 / 2})} \\ \times \left[ - 1. 1 \nu_ {i i} \epsilon^ {1 / 2} V _ {\theta} - \frac {\epsilon}{n _ {i} m _ {i} R _ {0} q} \left(1 - \frac {\epsilon^ {2}}{q ^ {2}} \left[ 1 + 2 q ^ {2} \right]\right) \langle J _ {f, i} ^ {\psi} \rangle \right] \tag {3} \\ \end{array}
$$

where ϵ is the inverse aspect ratio, $\nu _ { i i } \sim 3 . 3 \times 1 0 ^ { 1 } \mathrm { s } ^ { - 1 }$ the ionion collision frequency and $J _ { f , i } ^ { \psi } = J _ { f } ^ { \psi } + J _ { i } ^ { \psi }$ the contravariant radial current. It should be noted here that the inclusion of $\nu _ { i i }$ has a negligible impact of the flow evolution over the considered GTC simulation time (\~ 0.2 ms). Given the marker gyrocenter velocity equation in GTC, its perturbed contravariant radial component reads

$$
\nu^ {\psi} = \dot {\mathbf {R}} \cdot \nabla \psi = \left(\mathbf {v} _ {E} + \mathbf {v} _ {\delta A _ {\parallel}} + \mathbf {v} _ {\delta B _ {\parallel}}\right) \cdot \nabla \psi \tag {4}
$$

with $\mathbf { V } _ { E } , \mathbf { V } _ { \delta A _ { \parallel } }$ and $\mathbf { V } _ { \delta B _ { \parallel } }$ respectively the $E \times B$ and the magnetic flutter perpendicular and parallel velocities, each associated to the perturbed scalar potentials $\delta \phi , \delta A _ { | | }$ and $\delta B _ { \parallel } .$ . The $J _ { f , i } ^ { \psi }$ profile is simply obtained by projecting radially the thermal and fast ion marker $\nu ^ { \psi }$ contributions.

Comparisons between the self-consistently evolved poloidal flow in GTC and the theoretical one taking only into account ion redistributions are displayed on figure 9. The time evolution of the volume-averaged poloidal flows is shown on figure $9 ( a )$ . As discussed the theoretical evolution is obtained from the integration of equation (3), taking into account the ion radial current profiles displayed respectively in the fishbone linear and nonlinear phases on figures 9(b) and (e). The EP radial current dominates the total ion response, the resonant interaction of EPs with the fishbone mode being stronger due to their larger energy. Among the three different radial drifts, the EP radial current is almost entirely due to the E B velocity, while the thermal ion radial current has both E B and parallel magnetic flutter contributions, even though the $E \times B$ velocity also dominates the thermal ions response. Such an observation is consistent with the fact that zonal flows $\delta \phi _ { 0 0 }$ have larger amplitude than the zonal fields $\delta A _ { \parallel , 0 0 } , \delta B _ { \parallel , 0 0 }$ in this DIII-D fishbone simulation.

![](images/9c1adda1f7f928f949339e8375b3d3e3409cbdd8724afae4ac816faceb43e26f.jpg)

![](images/cda82e3a16005947feab0b8786bfc705218e75a613f41299f187eaec80ac4f16.jpg)

<details>
<summary>line</summary>

| ρ_T | J_ψ,f (m.s⁻¹) | J_ψ,j (m.s⁻¹) |
| --- | --- | --- |
| 0.0 | 0.0 | 0.0 |
| 0.2 | 0.6 | 0.05 |
| 0.4 | 0.4 | 0.1 |
| 0.6 | 0.15 | 0.05 |
| 0.8 | 0.05 | 0.0 |
| 1.0 | 0.0 | 0.0 |
</details>

![](images/60fc2606a98b87197dd9d12b163052f78867d06093384d74c51ca4ef414431f9.jpg)

<details>
<summary>line</summary>

| ρ_T | V_θ,00 GTC (m·s⁻¹) | V_θ Theory (m·s⁻¹) |
| --- | --- | --- |
| 0.0 | 0.0 | 0.0 |
| 0.2 | -25.0 | -25.0 |
| 0.4 | -10.0 | -10.0 |
| 0.6 | -5.0 | -5.0 |
| 0.8 | 0.0 | 0.0 |
| 1.0 | 0.0 | 0.0 |
</details>

![](images/bfcba8274aa65ccf48750ef9f6d6d593f2bffe7395a0b232bae9fa84c259f939.jpg)

<details>
<summary>line</summary>

| ρ    | δn₀,₀/nₑ (×10⁻⁵) |
|------|------------------|
| 0.0  | 1.5              |
| 0.1  | -3.0             |
| 0.2  | -1.0             |
| 0.3  | 1.0              |
| 0.4  | 0.5              |
| 0.5  | 0.0              |
| 0.6  | 0.0              |
| 0.7  | 0.0              |
| 0.8  | 0.0              |
| 0.9  | 0.0              |
| 1.0  | 0.0              |
</details>

![](images/1f7fc8b929acd45a6d92858cceff317014c0cbef77dc6a18b3cfc4eebf7f2b37.jpg)

<details>
<summary>line</summary>

| ρ_T | J_ψ,f (m.s⁻¹) | J_ψ,i (m.s⁻¹) |
| --- | --- | --- |
| 0.0 | 0.0 | 0.0 |
| 0.2 | 11.0 | 1.0 |
| 0.4 | 13.5 | 2.0 |
| 0.6 | 3.0 | 0.5 |
| 0.8 | 0.0 | 0.0 |
| 1.0 | 0.0 | 0.0 |
</details>

![](images/bde5ed8f64fc70be36772ffff12235f7a213ad383daf2f988ecabe22fefe9fb0.jpg)

<details>
<summary>line</summary>

| ρ_T | V_θ,00 (m·s⁻¹) | V_θ (m·s⁻¹) |
| --- | --- | --- |
| 0.0 | 0 | 0 |
| 0.2 | -1000 | -2500 |
| 0.4 | -500 | -2500 |
| 0.6 | -250 | -500 |
| 0.8 | 0 | 0 |
| 1.0 | 0 | 0 |
</details>

![](images/bbbbf81cc8104afcf1995ec5a2eb362a55d43024f55183fec1c3640ae9d9bb96.jpg)

<details>
<summary>line</summary>

| ρ    | δn₀/nₑ(0) (×10⁻³) |
|------|-------------------|
| 0.0  | 2.5               |
| 0.1  | 3.0               |
| 0.2  | -1.0              |
| 0.3  | -0.5              |
| 0.4  | 0.0               |
| 0.5  | 0.5               |
| 0.6  | 0.0               |
| 0.7  | -0.5              |
| 0.8  | 0.0               |
| 0.9  | 0.0               |
| 1.0  | 0.0               |
</details>

Figure 9. (a) Time evolution of the volume-averaged poloidal flow in GTC simulations and analytical theory. (b) and (e) Thermal and fast ions current profiles in GTC simulations, respectively in the linear and nonlinear phase. (c) and (f ) Poloidal flow profiles in GTC simulations and analytical theory, in linear and nonlinear phase (d) and (g) Zonal perturbed density profiles in GTC simulations, in linear and nonlinear phase.

As can be seen on figure 9(a), in the linear phase the theoretical time evolution matches quantitatively with the GTC one, confirming that the EP redistribution is the underlying mechanism for the fishbone-induced zonal flow generation. This is further shown in figure 9(c), displaying the poloidal flow profiles in the linear phase, where it can be observed that these profiles are also in quantitative agreement. Small radial differences subsist, which can be either attributed to the geometrical approximations used in deriving equation (3), or sub-dominant contributions from other physical mechanisms. The zonal ion density profiles in the linear phase are displayed on figure 9(d). Following [72], the time evolution of the zonal density for a given plasma specie s must satisfy the following continuity equation

$$
\frac {\partial \delta n _ {s , 0 0}}{\partial t} = \frac {\partial \delta n _ {s , p o l , 0 0}}{\partial t} - \nabla \cdot \Gamma_ {\mathrm{NL}} \tag {5}
$$

where $\delta n _ { s , \mathrm { p o l } , 0 0 }$ is the zonal polarization density and $\Gamma _ { \mathrm { N L } }$ the nonlinear particle flux which corresponds to $J _ { s } ^ { \psi } { . }$ . For EPs, the perturbed polarization density is negligible which leads to an outward EPs transport, as $\partial _ { \psi } J ^ { \psi } > 0$ inside the $q _ { \mathrm { m i n } }$ surface and $\partial _ { \psi } J ^ { \psi } < 0$ outside of it. The thermal ion polarization density is however significant and corresponds to the return current counter-balancing the resonant radial current $J _ { f , i } ^ { \psi } . \operatorname { A s } J _ { f , i } ^ { \psi } > J _ { i } ^ { \psi }$ , the thermal ions undergo an inward pinch that is opposite to the EPs dynamics. Overall, as the amplitude of the EP zonal density response is larger than the thermal ions response, it leads to a gyrocenter charge separation which is consistent with the zonal electric field in [36] figure 1(d), or equivalently with the poloidal flow in figure 7(b). In the nonlinear phase it can be noticed on figures 9(a) and (f ) that the theoretical result over-estimates the poloidal flow by about a factor of 2 compared to GTC simulations. This may be explained by the fact that the zonal flows computation tends to become inaccurate in GTC simulations during the nonlinear phase, due to the distortion of the flux surfaces induced by the fishbone. On figure $9 ( a )$ , the theoretical and numerical results start indeed to depart from one another when the fishbone mode reaches saturation at $t \sim 0$ .14 ms, which could be suggestive of such an effect.

These results from self-consistent gyrokinetic simulations therefore confirm that the EP redistribution is the main mechanism for the generation of zonal flows during fishbone bursts. They indicate that wave-particle nonlinearity dominates the zonal flow generation in this DIII-D experiment with relatively weak fishbones. Wave-wave nonlinearity may become more important far away from marginality. For example, zonal flow generation is dominated by thermal plasma radial current driven by a strong RSAE in another DIII-D experiment [20]. Effects of kinetic electrons and flux surface distortion [71] will also need to be taken into account in a future work, to estimate quantitatively the saturated zonal flows levels in the fishbone nonlinear phase.

# 5.2. Saturation of fishbone modes through zonal flows-induced Doppler shift

The impact of zonal flows on the fishbone saturation can be characterized by looking at the time evolution of both the fishbone mode frequency and the phase space zonal structures (PSZS) [72, 73] in CoM space, displayed in figure 10. As can be seen on figure 10(a), at the nonlinear fishbone saturation near $t \sim 0 . 1 5$ ms, the mode frequency chirps down by about 10 kHz with and without zonal flows, which is typical of EPdriven instabilities in tokamak plasmas [29]. Just before saturation without zonal flows, the mode frequency experiences a brief up-chirping phase that may be attributed to ideal MHD nonlinear effects [74], related to the large mode amplitude near saturation. The dominant fishbone down-chirping has been theoretically predicted [28, 29] and observed in kinetic-MHD simulations [6, 22–24] to be related to a synchronization between the fishbone mode frequency and the EP resonant frequencies. This synchronization occurs to maximize the wave-particle power exchange by preserving the resonance conditions, which leads to a convective EP transport through a process referred to as an Energetic Particle Mode (EPM) avalanche. As a result, the resonance positions moves radially, generally outward in tokamak plasmas due to the negative equilibrium gradients, to include more EPs that were linearly unable to resonate with the mode.

In addition to the $n = 1$ mode frequency down-chirping, a Doppler-shift induced by zonal flows, defined as $\omega _ { E } =$ ${ \bf V } _ { 0 0 } \cdot ( m q \nabla \theta - n \nabla \zeta )$ in GTC simulations, can be observed in figure 10(a). The zonal Doppler shift leads to the modification of the resonance conditions as discussed in [29] (equation 4.182) and [6], the precessional frequency yielding in particular $\omega = \omega _ { d } + \omega _ { E }$ . The black line in figure 10(a) corresponds to the time evolution of the zonal Doppler shift plus the linear resonant precessional frequency $\omega _ { d , \mathrm { r e s } } = 1 7$ kHz. Its time evolution is almost exactly in phase with that of the $n = 1$ mode frequency ω in the simulations with zonal flows, which implies that the linear position in CoM space of the precessional resonance is almost preserved in the nonlinear phase, despite the mode-down chirping. PSZS linked to the precessional resonance should therefore remain static during the fishbone nonlinear saturation, instead of drifting in CoM space to reduce $\omega _ { d }$ in order to preserve the mode resonance during down-chirping.

This result is confirmed by the time evolution of the instantaneous EP transport $\partial _ { t } \delta f$ in the $( P _ { \zeta } , \lambda )$ diagram at $\mu B _ { 0 } =$ 45 keV, displayed on figures $1 0 ( b ) { - } ( e )$ . This quantity is used instead of the usual perturbed EP distribution δf [6], in order to precisely capture the evolution of the resonance positions under mode chirping and zonal flows-induced Doppler shift. During the late linear phase at $t = 0 . 1 3 \mathrm { m s }$ , described by both figures 10(b) and (c) without and with zonal flows, a hole and clump structure [75] develop around both resonance positions described in section 4.1. These PSZSs are characteristic of a resonant outward EP redistribution, the holes being located at larger $P _ { \zeta }$ values than the clumps, with $P _ { \zeta } \propto - \psi$ .

During the nonlinear phase at $t = 0 . 2 \mathrm { m s }$ , the PSZS experience different dynamics with and without zonal flows. As predicted above for the precessional resonance, without zonal flows, the associated hole and clump moves to lower $P _ { \zeta }$ to stay in resonance during the mode down-chirping, as $\omega _ { d } \propto 1 \sqrt { \psi } .$ . With zonal flows, the hole and clump stays indeed locked-in around the linear resonance position. Zonal flows are therefore able to significantly reduce the EP resonant drive by preventing the precessional resonance from exploring parts of the distributions function that were linearly non-resonant, thus limiting the extent of the EPM avalanche. This reduction in resonant drive is illustrated by the weaker amplitude of the hole and clump structure with and without zonal flows. This trapping of PSZS structures by zonal flows is reminiscent of the trapping of turbulence eddies by zonal flows in microturbulence [7, 76].

Regarding the drift-transit resonance, the associated hole and clump structure persists around its linear resonance position without zonal flows, potentially because the reduction in mode frequency is much lower than both the poloidal and transit frequencies, and because the weak magnetic shear broadens the resonance width in $P _ { \zeta }$ . However with zonal flows, the structure vanishes, which is typical of a resonance detuning. Two mechanisms could account for this resonance detuning. The zonal Doppler shift being a function of ψ, the drift-transit resonance is locally affected in the $( P _ { \zeta } , \lambda )$ ) diagram, and $\omega = \Omega _ { 3 } - \Omega _ { 2 } + \omega _ { E }$ may not have a solution due to the cancellation between $\Omega _ { 3 }$ and $\Omega _ { 2 }$ in the linear phase. The $E \times B$ flow shear could also affect the EP poloidal transit frequency $\Omega _ { 2 } ,$ , modifying as well the drift-transit resonance.

In conclusion, the zonal flows are able to strongly affect the dynamics of PSZS, by preventing them to either persist or drift in the CoM space, which reduces the fishbone resonant drive and dominates the fishbone saturation by limiting the EPM avalanche process. While the fishbone saturation mechanism remains the flattening of the EP distribution in the phase space resonance region, zonal flows can affect the locations in phase space where the wave-particle interactions are able to flatten the EP distribution.

![](images/5c27f747709c045759bee3f0de873b8b84e003ec5b1070c9eba4d75006a9739f.jpg)

<details>
<summary>line</summary>

| Time (ms) | ω/2π without ZFs | ω/2π with ZFs | (ω_d,res + δω_E)/2π |
| --------- | ----------------- | ------------- | ------------------- |
| 0.06      | 17.0              | 17.0          | 17.0                |
| 0.08      | 17.0              | 17.0          | 17.0                |
| 0.10      | 17.0              | 17.0          | 17.0                |
| 0.12      | 17.0              | 17.0          | 17.0                |
| 0.14      | 18.0              | 15.0          | 15.0                |
| 0.16      | 22.0              | 10.0          | 10.0                |
| 0.18      | 18.0              | 9.0           | 9.0                 |
| 0.20      | 15.0              | 6.0           | 6.0                 |
</details>

(a)

![](images/58ddf8208fe766d6caa657a02000bf733764bb939e3390e619516882876b06b6.jpg)

<details>
<summary>heatmap</summary>

| P / ψ_wall | λ = μ / B₀ / E | Value |
|------------|----------------|-------|
| -0.3       | 0.6            | -3    |
| -0.2       | 0.7            | -1    |
| -0.1       | 0.8            | 0     |
| 0          | 0.9            | 1     |
| 0.1        | 1.0            | 2     |
| 0.2        | 1.1            | 3     |
</details>

(b)

![](images/734b71d80f866e52d93a38fabf6a5a18edcfc399a50755e39b73a99db605d1ab.jpg)

<details>
<summary>heatmap</summary>

| P/ψ_wall | λ=μ/B₀/E | Value |
|----------|----------|-------|
| -0.3     | 0.6      | -3    |
| -0.2     | 0.7      | -2    |
| -0.1     | 0.8      | -1    |
| 0        | 0.9      | 0     |
| 0.1      | 1.0      | 1     |
| 0.2      | 1.1      | 2     |
| 0.2      | 1.1      | 3     |
</details>

（c）

![](images/b869859559ec0810a5ef96f5e86a9513fdda20c42cd3d4033e1f3aaa40cfdde7.jpg)

<details>
<summary>heatmap</summary>

| P/ψ_wall | λ=μ/B₀/E | Value |
|----------|----------|-------|
| -0.3     | 0.6      | -60   |
| -0.2     | 0.7      | -40   |
| -0.1     | 0.8      | -20   |
| 0        | 0.9      | 0     |
| 0.1      | 1.0      | 20    |
| 0.2      | 1.1      | 40    |
| 0.2      | 1.1      | 60    |
</details>

(d)

![](images/53162384303fa61d559570145d13454043a7b0bf4857b462d07cdc7e1ba05c5e.jpg)

<details>
<summary>heatmap</summary>

| P/ψ_wall | λ=μ/B₀/E | Value |
|----------|----------|-------|
| -0.3     | 1.1      | ~0    |
| -0.2     | 1.0      | ~5    |
| -0.1     | 0.9      | ~10   |
| 0.0      | 0.8      | ~15   |
| 0.1      | 0.7      | ~20   |
| 0.2      | 0.6      | ~-20  |
</details>

（e）  
Figure 10. (a) Time evolution of $n = 1$ mode frequency $\omega _ { n = 1 }$ and linearly resonant precessional frequency $\omega _ { d , \mathrm { r e s } }$ plus zonal $E \times B$ frequency ωE at $q _ { \mathrm { m i n } }$ in GTC simulations, reproduced from [36]. CC BY 4.0. (b)–(e) Instantaneous EP distribution $\partial _ { t } \delta f$ in linear (top) and nonlinear (bottom) phases, without (left) and with (right) zonal flows in the $( P _ { \zeta } , \lambda )$ CoM diagram at $\mu B _ { 0 } = 4 5$ keV in GTC simulations.

# 6. Chirping rates comparison during mode locking

The non-adiabatic frequency chirping of waves in plasma physics is not limited to tokamak plasmas, but also extends to space plasmas [77]. Chorus whistler waves in the Earth’s magnetosphere are driven by kinetic interactions between waves and electrons, that also couple electron transport to wave chirping [26, 27]. The chirping rate of such waves is determined by the phase locking occurring between the electronic population and the waves, as demonstrated in [27] through quantitative agreements for the chirping rate between analytical estimations and nonlinear PIC simulations. The mode-locking being also suspected to be key in the chirping dynamics of EPMs (as noted in [78]) and AEs in fusion plasmas [6, 22–25, 79, 80], a universal mechanism is possibly at play for the non-perturbative chirping of waves in plasmas physics [81]. The identification of such a mechanism is important in both astrophysical and fusion plasmas, as it can improve our understanding of magnetospheres on Earth and other planets, as well as help predicting the EPs transport in burning plasmas.

For these reasons, analytical comparisons based on modelocking are here conducted for the fishbone chirping rate in GTC simulation, a mode-locking occurring in GTC simulations at $t \in [ 0 . 1 4 , 0 . 1 6 ]$ ms between the fishbone frequency and the precessional EP frequency under the influence of zonal flows. Following [28, 29], the mode-locking condition can be expressed as $\dot { \omega } - \dot { \omega } _ { \mathrm { r e s } } = 0 ,$ with $\omega _ { \mathrm { r e s } } = \omega _ { d } + \omega _ { E }$ the precessional resonance. The precessional frequency and the zonal Doppler-shift being 3D functions of the constant of motions $\left( E , P _ { \zeta } , \mu \right)$ , with $\dot { \mu } = 0$ as the magnetic moment is a nonlinear invariant of motion, the mode-locking condition can be cast as [81]

$$
\dot {\omega} = \dot {P} _ {\zeta} \frac {\partial}{\partial P _ {\zeta}} \left(\omega_ {d} + \omega_ {E}\right) + \dot {E} \frac {\partial}{\partial E} \left(\omega_ {d} + \omega_ {E}\right). \tag {6}
$$

Note that this mode-locking condition is referred to a single particle, and therefore yields different chirping rates at different locations in CoM space along the considered resonant structure. The physical chirping rate is obtained as proper average among all particles that participate in the wave-particle power exchange [28, 29]. Neglecting the time evolution of the phase space island width associated with the precessional resonance [6], the time evolution of the particles toroidal canonical momentum and kinetic energy can be linked as $\dot { P } _ { \varphi } = n \dot { E } / \omega$ . Then using the concept of nonlinear equilibrium [72, 73], the wave-particle power exchange reads

$$
\dot {E} (E, \mu , P _ {\zeta}) = - \left\langle e \mathbf {v} _ {d} \cdot \nabla \delta \phi_ {n} \right\rangle_ {\alpha_ {2}} \tag {7}
$$

where $\langle \cdots \rangle _ { \alpha _ { 2 } }$ is the time averaging operator over the particles’ orbit, $\alpha _ { 2 }$ being the second angle of the angle-action formalism in tokamaks [6], and ${ \bf v } _ { d }$ the magnetic drift velocity that can be cast as [35]

$$
\mathbf {v} _ {d} = \frac {m v _ {\parallel} ^ {2}}{Z B _ {0} ^ {*}} \nabla \times \mathbf {b} _ {0} + \frac {\mu}{Z B _ {0} ^ {*}} \mathbf {b} _ {0} \times \nabla B _ {0}. \tag {8}
$$

Note that equations (6) and (7) are consistent with the ‘mode-particle pumping’ mechanism, originally conjectured to account for the EP ejection rate proportional to the fishbone amplitude [4, 82] and to explain the experimental evidence of EP losses [3]. Combining equations (6) and (7), the chirping rate associated with the precessional resonance for $n = 1$ fishbones due to mode-locking reads

$$
\dot {\omega} = - \frac {1}{2} \left| \frac {e \mathbf {v} _ {d} \cdot \nabla \delta \phi_ {n = 1}}{\omega} \right| _ {\alpha_ {2}} \left(\frac {\partial \omega_ {d}}{\partial P _ {\zeta}} + \frac {\partial \omega_ {E}}{\partial P _ {\zeta}} + \omega \left[ \frac {\partial \omega_ {d}}{\partial E} + \frac {\partial \omega_ {E}}{\partial E} \right]\right) \tag {9}
$$

where $| \cdots | _ { \alpha _ { 2 } }$ refers to the maximum of $\langle \cdots \rangle _ { \alpha _ { 2 } } ; \mathrm { i } . e$ . the peak value that is independent of the wave-particle phase. This condition is what maximizes wave-particle power exchange [27, 72]. In GTC, the average over a marker orbit, orbit that is fully determined by a given triplet of invariants $\left( E _ { i } , \mu _ { j } , P _ { \zeta , k } \right)$ , is performed by summing over the contribution of each markers belonging to the same $( i , j , k )$ CoM volume (through trilinear interpolation), divided by the number of contributions. This approach is exactly equivalent to a time average over one bounce/transit time, as markers in the same CoM volume are non-uniformly distributed along the corresponding orbit, with a weight characterized by the Hamiltonian equation of motions ([60] equations (3.28)–(3.31)). The wave-particle power exchange $W _ { n = 1 } = - e { \bf v } _ { d } \cdot \nabla \delta \phi _ { n = 1 }$ is implemented in Boozer coordinates, in which W can be explicitly computed as

$$
\begin{array}{l} W _ {n = 1} = \frac {2 E}{Z (g q + I)} \left[ \left(1 - \frac {\lambda}{H}\right) \left(\frac {\partial I}{\partial \psi} \frac {\partial \delta \phi_ {n = 1}}{\partial \zeta} - \frac {\partial g}{\partial \psi} \frac {\partial \delta \phi_ {n = 1}}{\partial \theta}\right) \right. \\ + \frac {1}{B _ {0}} \left(1 - \frac {\lambda}{2 H}\right) \\ \times \left(g \left[ \frac {\partial B _ {0}}{\partial \psi} \frac {\partial \delta \phi_ {n = 1}}{\partial \theta} - \frac {\partial B _ {0}}{\partial \theta} \frac {\partial \delta \phi_ {n = 1}}{\partial \psi} \right] \right. \\ \left. + I \left[ \frac {\partial B _ {0}}{\partial \zeta} \frac {\partial \delta \phi_ {n = 1}}{\partial \psi} - \frac {\partial B _ {0}}{\partial \psi} \frac {\partial \delta \phi_ {n = 1}}{\partial \zeta} \right]\right) \Bigg ] \tag {10} \\ \end{array}
$$

with ${ \bf B } _ { 0 } = g \nabla \zeta + I \nabla \theta$ the magnetic field, and $H = B _ { \mathrm { a x i s } } / B _ { 0 } .$ .

The comparison between the analytical, numerical and experimental chirping rates are reported on figure 11. The two terms associated respectively with the first order CoM derivatives of $\omega _ { r e s }$ and the wave-particle power exchange in equation (9) are displayed on figures 11(a) and (b). The $\partial \omega _ { d } / \partial P _ { \zeta }$ derivative is the dominant one in equation (9) at the CoM space position of interest, where the precessional PSZS is located on figure 10(e) $( P _ { \zeta } / e \psi _ { \mathrm { m a x } } \sim - 0 . 0 3 , \lambda \sim$ 1.01). In this zone indeed, $\partial \omega _ { d } / \partial P _ { \zeta } \sim 1 . 5 \times 1 0 ^ { 6 } \mathrm { s } ^ { - 2 } . \mathrm { e V } ^ { - 1 }$ , while $\partial \omega _ { E } / \partial P _ { \zeta } \sim 5 \times 1 0 ^ { 4 } \mathrm { s } ^ { - 2 } . \mathrm { e V } ^ { - 1 }$ , ω∂ω /∂E 4 $1 0 ^ { 3 } \mathrm { s } ^ { - 2 } . \mathrm { e V } ^ { - 1 }$ , $\omega \partial \omega _ { E } / \partial E \sim 1 \times 1 0 ^ { 3 } \mathrm { s } ^ { - 2 } . \mathrm { e V } ^ { - 1 }$ . At this CoM position, a negative structure can be observed for $W _ { n = 1 }$ during the chirping phase at $t = 0 . 1 4 7 5$ ms with $W _ { n = 1 } \sim$ $- 6 \times 1 0 ^ { 6 } \mathrm { e V . s ^ { - 1 } }$ , which corresponds to resonant EPs giving out energy to the $n = 1$ fishbone mode, therefore experiencing outward radial transport following $\begin{array} { r } { \dot { P } _ { \zeta } = n \dot { E } / \omega . } \end{array}$ . Large amplitude structures can also be observed on figure 11(b) at lower $P _ { \zeta }$ values in the trapped domain outside of the $q _ { \mathrm { m i n } }$ volume, i.e. mostly outside the fishbone mode structure. They correspond to a phase mixing process characteristic of EP Landau damping, as they oscillate in CoM space as a function of $\nu _ { \parallel } , \mu$ being fixed in figure 11(b). A comparison between analytical and numerical ω˙ is displayed on figure 11(c), where the time evolution of the GTC chirping rate and the analytical chirping rates at different locations in CoM space over the precessional PSZS are plotted. The positions in CoM where the different analytical chirping rates are computed are represented by color dots in figure 11(b), using the same color code as in figure 11(c). During the chirping phase, i.e. when equation (9) is valid, a quite good comparison is recovered between the numerical and analytical approaches at $t = 0 . 1 4 7 5$ ms, with $\dot { \omega } _ { G T C } \sim - 3 \times 1 0 ^ { 8 } \mathrm { s } ^ { - 2 }$ , and $\dot { \omega } _ { T H } \in [ - 5 . 7 , - 1 . 4 ] \times 1 0 ^ { 8 } \mathrm { s } ^ { - 2 }$ . A quantitative agreement is obtained with the weighted average around the $P _ { \zeta } / e \psi _ { e } = - 0 . 0 3 1$ location with $\dot { \omega } _ { T H } = - 3 , 4 \times 1 0 ^ { 8 } ~ \mathrm { s } ^ { - 2 }$ . These results confirm that mode-locking is the underlying mechanism leading to fishbone down-chirping in this GTC simulation, which implies it is indeed possibly an universal mechanism for the non-adiabatic chirping of waves in plasmas physics. Similar comparisons are currently being conducted with other EPMs [24] and EP-driven geodesic acoustic modes (EGAMs) [83] in tokamaks, to investigate the universal aspect of this mechanism.

![](images/a9480c76990aa3e877a28625f6ac817c87674f18f0af0b623e4ce5b3d58ac827.jpg)

<details>
<summary>line</summary>

| P_ζ/(Zeψ_e) | λ=μB₀/E | Value (x10⁶) |
|-------------|---------|--------------|
| -0.2        | 0.85    | -4           |
| -0.15       | 0.9     | -2           |
| -0.1        | 0.95    | 0            |
| -0.05       | 1.0     | 2            |
| 0           | 1.05    | 3            |
| 0.05        | 0.95    | -2           |
| 0.05        | 0.9     | -4           |
</details>

(a)

![](images/633043ac09f9c1d8646179adbf6924f60a3c4dfb27e10a9271741a564b83316f.jpg)

<details>
<summary>heatmap</summary>

| P_φ / Zeψ_e | λ = μB₀ / E | Value (×10⁷) |
|-------------|-------------|--------------|
| -0.2        | 0.6         | -1.5         |
| -0.1        | 0.7         | -0.5         |
| 0           | 0.8         | 0            |
| 0.1         | 0.9         | 0.5          |
| 0.2         | 1.0         | 1            |
| 0.2         | 1.1         | 1.5          |
</details>

(b)

![](images/490eb5b1d7edba1dabb656554856b86b676d173a3ba49e08f30f1cafe2a7f811.jpg)

<details>
<summary>line</summary>

| Time (ms) | ∂LωGTC | ∂LωTHP, Pζ/ψ_max=-0.004 | ∂LωTHP, Pζ/ψ_max=-0.016 | ∂LωTHP, Pζ/ψ_max=-0.031 | ∂LωTHP, Pζ/ψ_max=-0.045 |
| --------- | ------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ |
| 0.08      | ~0     | ~0                       | ~0                       | ~0                       | ~0                       |
| 0.1       | ~0     | ~0                       | ~0                       | ~0                       | ~0                       |
| 0.12      | ~0     | ~0                       | ~0                       | ~0                       | ~0                       |
| 0.14      | ~-0.2  | ~-0.1                    | ~-0.1                    | ~-0.1                    | ~-0.1                    |
| 0.16      | ~-0.5  | ~-0.3                    | ~-0.2                    | ~-0.2                    | ~-0.1                    |
| 0.18      | ~-0.8  | ~-1.0                    | ~-0.7                    | ~-0.5                    | ~-0.3                    |
</details>

（c）

![](images/04cb7a1715935fc2155d768e52b6120cb2762013eb8c0edd70854d17a8ec3248.jpg)

<details>
<summary>line</summary>

| Time (ms) | DIII-D | M3D-C1 | GTC  |
| --------- | ------ | ------ | ---- |
| 1580.0    | 22.0   | 24.0   | 17.0 |
| 1580.5    | 19.0   | 12.0   | 6.0  |
| 1581.0    | 16.0   | 8.0    | -    |
| 1581.5    | 15.0   | 6.0    | -    |
| 1582.0    | 14.0   | 5.0    | -    |
| 1582.5    | 13.5   | -      | -    |
</details>

Figure 11. (a) $\partial \omega _ { d } / \partial P _ { \zeta }$ derivative and (b) the perpendicular energy exchange $W _ { n = 1 } / 2$ in CoM phase space. (c) Comparison between the measured chirping rate in GTC simulation and the theoretical predictions over a $P _ { \zeta }$ range. (d) Comparison of the frequency time evolution between experimental measurements, M3D-C1 and GTC.

To conclude the chirping rates comparison in this DIII-D plasma, results from GTC and M3D-C1 simulations are compared with the time evolution of the experimental mode frequency in figure 11(d). It can observed that both M3D-C1 and the experimental chirping rates are much lower, with respectively $\bar { \dot { \omega } } _ { \mathrm { M 3 D - C 1 } } \sim - 1 . \bar { 8 } \times 1 0 ^ { 7 } \mathrm { s } ^ { - 2 }$ and $\dot { \omega } _ { \mathrm { e x p } } \sim - 7 . 5 \times$ $1 0 ^ { \bar { 6 } } \mathrm { s } ^ { - 2 }$ . The qualitative difference between simulated and experimental chirping rates may be explained by the lower dissipation existing in these $n = 0 , 1$ simulations, a cross-scale analysis being required to incorporate contribution from a wide spectrum of toroidal modes. The absence of particle source and collisions may also impact the dynamics, by competing with the readjustment of the resonance to maximize the wave-particle power exchange, thus affecting the chirping rate. Additionally, the differences between GTC and M3D-C1 could be attributed to the absence of resistivity in GTC simulations, which introduces a larger dissipation.

# 7. Ion-ITB formation during fishbone bursts in DIII-D discharge

As mentioned in section 2, the onset of fishbone bursts in this DIII-D discharge leads to an increase of the core $T _ { i }$ temperature. Such an increase cannot be explained by additional power brought by the beams, as they were at constant power for \~ 1300 ms before the sharp $T _ { i }$ increase at t 1600 ms in figure 2. A causality between the fishbone bursts starting at t  1580 ms and the increase in thermal ion temperature is therefore plausible, as the $n = 1$ fishbones are the dominant instabilities in this DIII-D plasma over $t \in [ 1 5 8 0 , 1 7 0 0 ] \mathrm { m s }$ .

To investigate further the link between fishbone modes and increased $T _ { i }$ confinement, the time evolution of different $T _ { i }$ channels on the low field slide, obtained from the charge exchange recombination spectroscopy (CXRS) diagnostic, are displayed in figure 12 over $t \in [ 1 5 6 0 , 1 6 2 0 ]$ ms. Each channel corresponds to a given radial position, and the four fishbone bursts occurring over this time interval at $t =$ 1581, 1594, 1607 and 1615 ms are marked by dashed lines.

![](images/036ceed168b9f20c3c4478b9d74f35ed06934e26da27ac5fbb833cb972eff36f.jpg)

<details>
<summary>line</summary>

| Time (ms) | ρ=0   | ρ=0.1 | ρ=0.15 | ρ=0.2 | ρ=0.26 | ρ=0.32 | ρ=0.38 | ρ=0.47 | ρ=0.55 |
|-----------|-------|-------|--------|-------|--------|--------|--------|--------|--------|
| 1560      | 3700  | 3300  | 2900   | 2500  | 2400   | 2000   | 1800   | 1600   | 1400   |
| 1570      | 3700  | 3200  | 2800   | 2400  | 2300   | 1950   | 1750   | 1550   | 1350   |
| 1580      | 3700  | 3200  | 2900   | 2500  | 2400   | 2000   | 1850   | 1650   | 1450   |
| 1590      | 3600  | 3200  | 2950   | 2550  | 2450   | 2050   | 1900   | 1700   | 1500   |
| 1600      | 3900  | 3600  | 3100   | 2650  | 2550   | 2150   | 1950   | 1750   | 1450   |
| 1610      | 4400  | 4100  | 3600   | 3300  | 2850   | 2150   | 1850   | 1750   | 1450   |
| 1620      | 5000  | 4450  | 4100   | 3650  | 3050   | 2150   | 1850   | 1750   | 1450   |
</details>

Figure 12. Time evolution of $T _ { i }$ channels during fishbone bursts from CXRS measurements in DIII-D shot #178 631.

An ion-ITB starting at $t \sim 1 5 9 5$ ms, i.e. 14 ms after the first fishbone burst, can clearly be observed in figure 12, as only core channels within $\rho \in [ 0 , 0 . 2 6 ]$ measure an increase in ion temperature. The maximum amplitude of the fishbone mode being located around $q _ { \mathrm { m i n } }$ at $\rho \sim 0 . 2 5$ , the foot of the ion-ITB seems related to the fishbone instability, which reinforces the possible causality between fishbone bursts and ion-ITB formation. These experimental results were reproduced in four other DIII-D discharges (#178632, #178640, #178641, #178642) using similar heating power, density, current and $q _ { \mathrm { m i n } }$ parameters compared to #178 631. Ion-ITBs were also observed in these plasmas after fishbone bursts, the ITB formation usually taking place \~ 10-20 ms after the first fishbone burst.

Since fishbone modes are found in GTC simulations to destabilize zonal flows in the DIII-D discharge #178631, ion-ITB formations in DIII-D plasmas could be explained by microturbulence suppression caused by a large fishboneinduced zonal flows shearing rates $\omega _ { E \times B } , \mathrm { i f } \omega _ { E \times B }$ exceeds the growth rate of the most unstable drift-wave [19] for these configurations. Evidence supporting this ITB formation mechanism were recently reported in [14], where fishbones were observed in kinetic-MHD simulations to have large enough shearing rates to suppress ITG turbulent transport in EAST plasmas [84], featuring ITB formation after the onset of fishbones. To confirm whether a similar mechanism could also explain the ITB formation in these DIII-D plasmas, highn electrostatic GTC simulations with kinetic trapped electrons are performed to identify the most unstable drift-wave mode. In these simulations the radial and poloidal grid size spacings are respectively $\Delta r = 0 . 3 5 \rho _ { i }$ and $r \Delta \theta = 0 . 7 \rho _ { i } .$ , with $\rho _ { i } = 4 \times 1 0 ^ { - 3 } \mathrm { m }$ the thermal ion Larmor radius, and 32 grid points are used in the parallel direction, and the toroidal mode domain considered is $n \in [ 3 0 , 5 0 ]$ . The most unstable driftwave is a collisionless trapped electron mode (CTEM) [85] localized at $\rho { = } 0 . 4 1$ , with a growth rate of $\gamma _ { \mathrm { T E M } } = 1 . 3 8 \times$ $1 0 ^ { 5 } \mathrm { s } ^ { - 1 }$ a wavelength of $k _ { \theta } \rho _ { i } \sim 0 . 5$ and a $n \sim 4 0$ dominant toroidal mode number. The fishbone-induced shearing rate at saturation in the GTC electromagnetic simulation is larger than the TEM growth rate over $\rho \in [ 0 . 2 , 0 . 5 5 ]$ , as reported in [36] figure 4(b). The fishbone-induced shearing rate indeed peaks at $\rho { = } 0 . 3 2$ with $\omega _ { E \times B } = 8 . 3 \times 1 0 ^ { 5 } \mathrm { s } ^ { - 1 }$ , and at the TEM location $\omega _ { E \times B } / \gamma _ { \mathrm { T E M } } \sim 3$ . The ratio of TEM radial to poloidal wavelength is also much larger than one as can be observed in [36] figure 4(a), which implies that the effective shearing rate [19] of the fishbone-induced zonal flows is large enough to suppress the TEM turbulence and explain the ion-ITB formation in DIII-D plasmas.

Cross-scale GTC simulations involving simultaneously fishbones and TEM turbulence will however be necessary, in order to demonstrate that microturbulence can be suppressed by fishbone modes by simulating self-consistently a transport barrier. Additional DIII-D experiments are also proposed to be conducted, in order to disentangle the different mechanisms that could lead to ITB formation. Weakly reversed magnetic shear configurations and equilibrium flows, present in these DIII-D plasmas, are also known to lead to ITB formation [86]. Reproducing the DIII-D discharge #178631 with monotonic q profiles would enable to isolate the impact of fishbones on the ITB formation, ITB formation preceded by fishbone modes having also been observed in EAST plasmas with monotonic q profiles [87].

# 8. Prediction of fishbone dynamics in ITER pre-fusion baseline scenario

With fishbone simulations having been validated against the DIII-D experiment, GTC can now be applied to predict realistically the fishbone-induced EP dynamics in the selected ITER pre-fusion scenario. The linear stability of the configuration described in figure 4 is examined in figure 13. Similarly to the DIII-D case, when an equivalent Maxwellian distribution is used instead of the realistic beam in figure $4 ( c ) , n = 1$ modes are stable in this ITER configuration. With the realistic beam, an EP density scan is performed for the n = 1 mode growth rate and frequency, displayed in figure 13(a), a n = 1 fishbone is destabilized past a EP beta threshold $\beta _ { \mathrm { E P } } \sim 0 . 7 5 \beta _ { \mathrm { E P , e x p } }$ with $\gamma = 4 . 4 \times 1 0 ^ { - 4 } \mathrm { s } ^ { - 1 }$ and $\omega / 2 \pi = 4 8 \mathrm { k H }$ z at nominal EP density. The fishbone mode structure is shown in figure 13(b). Again similarly to the DIII-D case, the mode has a dominant $m = 1$ harmonic that peaks at $q _ { \mathrm { m i n } } = 1 . 0 5$ , and a subdominant $m = 2$ sideband centered around $q = 2$ . The resonance driving the fishbone mode is however different for this configuration, as the tangential beams inject mostly co-passing particles. The integrated $\delta f ^ { 2 }$ signal being largest for $\mu B _ { 0 } \sim$ 160 keV, this value is used to identify the resonance in CoM phase space. The $F _ { 0 }$ and $\delta f ^ { 2 }$ histograms are displayed respectively in figures $1 3 ( c )$ and (d). As shown in figure 13(c), the EP distribution is indeed purely co-passing, the trapped CoM space domain being empty. Two resonant structures can be observed in figure 13(d), which are most likely belonging to the same $l = - 1$ drift-transit resonance $\omega = \Omega _ { 3 } - \Omega _ { 2 }$ . Indeed, in this CoM space zone, $\Omega _ { 3 } / 2 \pi \sim \Omega _ { 2 } / 2 \pi \sim 3 \times 1 0 ^ { 5 }$ Hz. Since the fishbone frequency is again only a tenth of the particle orbital frequencies, resonance lines cannot be drawn precisely for $\omega = \Omega _ { 3 } - \Omega _ { 2 }$ due the current accuracy in computing $\Omega _ { 2 }$ . It is however clear that the l = −1 resonance is the only one which can resonate with the fishbone mode, $\Omega _ { 2 }$ and $\Omega _ { 3 }$ having similar amplitudes. Both resonance locations are driving the fishbone mode as $\partial F _ { 0 } / \partial P _ { \zeta } > 0$ in their vicinity, as shown in figure 13(c).

![](images/bfb3d260259fa604d1d973efac69332b468509ff2033c44f909f33e31be0bf9e.jpg)

<details>
<summary>line</summary>

| n_f/n_f,ITER | γ (s⁻¹) | ω/2π (Hz) |
| ------------ | ------- | --------- |
| 0.0          | 0       | 0         |
| 0.2          | 0       | 0         |
| 0.4          | 0       | 0         |
| 0.6          | 0       | 0         |
| 0.8          | 1.7     | 5.2       |
| 1.0          | 4.4     | 4.9       |
</details>

![](images/6ac1402dd722822b70c6b3f59c5a5acb7b92ca6405a8cb581cd2df9c8d3de66b.jpg)

<details>
<summary>contour</summary>

| R (m) | Z (m) | Value |
|-------|-------|-------|
| 5     | 3     | Low   |
| 6     | 2     | Medium|
| 7     | 1     | High  |
| 8     | 0     | Low   |
</details>

(b)

![](images/87f02712c30c85698f4caa7bae2028116b61c723b67a9b98a4e3d2581e01d785.jpg)

<details>
<summary>line</summary>

| P_ζ/ψ_wall | λ=μ/B₀/E |
| ---------- | -------- |
| -0.3       | 1.2      |
| -0.2       | 1.1      |
| -0.1       | 1.0      |
| 0.0        | 1.0      |
| 0.1        | 0.2      |
| 0.2        | 0.2      |
</details>

(c)

![](images/c169367d4565eaa3cbbf2829bb0e13f63fa7a391afeaced566927e16e829cda7.jpg)

<details>
<summary>line</summary>

| P_ζ/ψ_wall | λ=μ/B₀/E |
| ---------- | -------- |
| -0.3       | 0.8      |
| -0.2       | 0.9      |
| -0.1       | 1.0      |
| 0.0        | 1.0      |
| 0.1        | 0.2      |
| 0.2        | 0.2      |
</details>

(d)   
Figure 13. Kinetic-MHD stability of the ITER scenario from GTC gyrokinetic simulations. (a) Linear stability of the $n = 1$ fishbone mode against on-axis EP density. $( b ) n = 1$ mode structure of the electrostatic potential $\phi _ { n = 1 } . ( c )$ $F _ { 0 }$ and (d) $\delta f ^ { 2 }$ EP histograms in the $( P _ { \zeta } , \lambda )$ phase space diagram at $\mu B _ { 0 } = 1 6 0 \mathrm { k e V }$ .

Nonlinear $n = 1$ GTC simulations are conducted on this ITER scenario, with and without zonal flows. The time evolution of the volume-averaged electrostatic potential is shown in figure 14(a). Zonal flows are again found to be force-driven, with a growth rate twice that of the n = 1 fishbone mode. The inclusion of zonal flows also leads to an earlier saturation of the fishbone mode towards $t \sim 0 . 2 7 \mathrm { m s }$ , with $\delta B / B _ { 0 } \sim 1 \times 1 0 ^ { - 4 }$ 一 with zonal flows and $\delta B / B _ { 0 } \sim 4 \times 1 0 ^ { - 4 }$ without zonal flows. The simulations with zonal flows cannot however be pushed further in the nonlinear phase, due to the onset of numerical instabilities. This issue is most likely due to the GTC code formulation used [70], which computes zonal densities on equilibrium flux surfaces, while at $t \sim 0 . 2 7$ ms the flux surfaces are significantly impacted at the core plasma with $\delta \psi _ { n = 1 } \sim 0 . 4 \psi _ { 0 }$ at $\rho = 0 . 2 5$ . As mentioned in section 5.1, the code formulation employed in [71] will be utilized in upcoming cross-scale GTC simulations involving both global kinetic-MHD and microturbulence. Nonetheless, it is still relevant to compare the fishbone-induced zonal flows shearing rate at the fishbone saturation with the linear growth rate of the most unstable drift-wave mode for this configuration, to see whether fishbone modes could also impact the turbulent transport in this ITER plasma. GTC electrostatic simulations with kinetic trapped electrons are therefore conducted, with a grid resolution of $N _ { \psi } = 5 0 0 , N _ { \theta } = 3 6 0 0$ at r = 0.5a (r∆θ is constant on each flux surface in GTC) and $N _ { \parallel } = 3 2$ . The toroidal mode domain retained in these simulations is $n \in [ 1 0 0 , 2 5 0 ]$ . The most unstable drift-wave is a TEM located at $\rho { = } 0 . 7 1$ , within the fishbone mode structure as shown in figure 13(b), with $n \sim 1 7 0$ , and a growth rate of $\gamma _ { \mathrm { T E M } } = 3 \times 1 0 ^ { 4 }$ . The microturbulence associated with the TEM in its nonlinear phase is displayed in figure 14(b). Since the TEM and the fishbone modes overlap in configuration space, zonal flows produced by the fishbone mode may suppress the turbulent transport induced by the TEM. To quantify this aspect, the time evolution of the fishbone-induced shearing rate $\omega _ { E \times B }$ at the TEM location is shown in figure 14(c). At the fishbone saturation, $\omega _ { E \times B } / \gamma _ { \mathrm { T E M } } \sim 7 .$ , which suggests that the formation of a fishbone-induced ITB in this ITER pre-fusion plasma near $\rho { = } 0 . 7 1$ is possible.

![](images/58dfb60c2695fa5bd708ccbe9e8a1666cb10e88f14657a0cba7234efdecdf058.jpg)

<details>
<summary>line</summary>

| Time (ms) | n=1, no ZFs | n=1, with ZFs | n=0,ZFs |
| --------- | ----------- | ------------- | ------- |
| 0.15      | -           | -             | -       |
| 0.20      | -           | -             | -       |
| 0.25      | -           | 0.1           | 0.01    |
| 0.30      | 1.0         | 1.0           | -       |
| 0.35      | 0.5         | 0.5           | -       |
| 0.40      | 0.8         | 0.8           | -       |
| 0.45      | 0.6         | 0.6           | -       |
| 0.50      | 0.7         | 0.7           | -       |
</details>

(a)

![](images/30c7a5a03b4ccd0be4717b172a27f47e239d811c4cb9438b91713b822453a0bb.jpg)

<details>
<summary>contour</summary>

| R (m) | Z (m) | Contour Type |
|-------|-------|--------------|
| 5.0   | 3.0   | φ_TEM        |
| 6.0   | 2.0   | q_min        |
| 7.0   | 1.0   | TEM          |
| 8.0   | 0.0   | q=2          |
</details>

(b)

![](images/dcefaf4d1fff91ef5f405cbda8e386e10bba3960c32c3be88f926fdb6dd4d4ed.jpg)

<details>
<summary>line</summary>

| Time (ms) | ωE×B/γTEM |
| --------- | --------- |
| 0.20      | 0.0       |
| 0.22      | 0.0       |
| 0.24      | 0.0       |
| 0.26      | 1.0       |
| 0.28      | 8.5       |
| 0.30      | 7.0       |
</details>

（c）  
Figure 14. (a) Time evolution of the volume-averaged perturbed electrostatic potential $e \langle \phi \rangle _ { r } / T _ { e } ( n = 0 , 1 )$ from GTC simulation of fishbone in ITER. (b) GTC simulation of TEM microturbulence (c) Fishbone-induced shearing rate at the TEM location.

The fishbone-induced EP transport is analyzed with the GTC simulation without zonal flows, the one with zonal flows not lasting long enough to quantify such a transport. The EP transport levels reported here therefore represent the upper bound of the transport expected in this ITER plasma, as zonal flows reduce the EP transport by lowering the fishbone saturation amplitude. The EP density profiles before and after the fishbone burst in GTC simulations are shown in figure 15(a). It can be observed that the EP redistribution only takes place within the $q _ { \mathrm { m i n } }$ surface at $\rho \sim 0 . 4$ . Only 2% of the EP population is redistributed by the fishbone, with both inward and outward EP fluxes due to presence of negative and positive EP pressure gradients within the $q _ { \mathrm { m i n } }$ volume. These low redistributions levels are confirmed by looking at $\delta f _ { \mathrm { E P } }$ in CoM space, displayed in figure 15. Hole and clump structures characterizing an outward EP transport form around each resonant position. However, their amplitude only correspond to a few percents of the initial EP distribution, which imply that the EP redistribution will be marginal in this ITER plasma, and should therefore not impact significantly the efficiency of the beam heating. This conclusion is similar to what was reported for the alpha-fishbone in a ITER 15 MA baseline DT scenario [6], where the amount of redistributed alpha particles is too low to affect significantly the burning plasma self-heating.

# 9. Conclusion and perspectives

In this paper, the fishbone-zonal flows interplay and its impact on the EP redistribution has been studied in DIII-D and ITER pre-fusion baseline plasmas. The DIII-D discharge has been selected as a matching case for the considered ITER scenario, in order to first validate nonlinear first-principle codes using DIII-D experimental measurements, before applying them to predict the fishbone dynamics in ITER. The gyrokinetic code GTC and the kinetic-MHD codes M3D-C1 and XTOR-K were used in this modeling analysis. A fishbone mode driven by both precessional and drift-transit resonances was found unstable for the DIII-D configuration. Zonal flows were observed to be generated by the fishbone mode, and to dominate the fishbone saturation in GTC simulations. These results imply that the fishbone saturation mechanism is more complex than the conventional picture of EP distribution flattening through resonant wave-particle interactions. Saturation levels for both the $\delta T _ { \mathrm { e } }$ envelope and the neutron drop in GTC simulation were found to be in quantitative agreement with ECE and neutron flux measurements in DIII-D, thus supporting this novel saturation mechanism of fishbone instability by self-generated zonal flows. The underlying mechanisms of the two-way fishbone-zonal flows interplay were then discussed in detail. The zonal flows’ generation was identified self-consistently with gyrokinetic simulations to be due to the fishbone-induced EP redistribution, which creates a gyrocenter charge separation leading to the emergence of a radial zonal electric field. This dominant contribution was demonstrated by successful comparisons with analytical theory only taking EP redistribution into account for the zonal flow generation. The mechanism for the fishbone saturation by self-generated zonal flows was identified in phase space, where a zonal Doppler-shift affects the nonlinear dynamics of PSZSs by modifying the position of the resonances. The zonal flows are therefore able to reduce the fishbone EP avalanche by preventing linearly non-resonant particles to resonate with the mode, through a locking of the precessional resonance in its linear position and a detuning of the drifttransit resonance. These effects therefore lead to lower saturation levels for the fishbone instability, by reducing the extent of the EP distribution flattening through wave-particle interactions. The down-chirping of the fishbone frequency was then shown using analytical theory to be entirely due to mode locking, with quantitative agreement between GTC and analytical chirping rates. These results imply that mode-locking may be a universal mechanism through which waves destabilized by wave-particles interaction undergo non-adiabatic frequency chirping in both laboratory and astrophysical plasmas, with similar results for whistler chorus waves [27]. Moreover, the fishbone-induced zonal flows were found likely responsible for an ion-ITB formation in the DIII-D discharge, since these zonal flows can suppress turbulent transport as their shearing rate is larger than the growth rate of the most unstable drift-wave mode. Finally, GTC simulations were performed on the ITER pre-fusion baseline scenario. A fishbone mode was observed to be excited by a drift-transit resonance. Zonal flows were also found to be generated by the fishbone mode and to dominate its nonlinear saturation. The zonal flows shearing rate at the drift-wave location is also large enough to suppress microturbulence in this ITER plasma, and could lead to ITB formation. The fishbone-induced EP transport is observed to be marginal in the limit without zonal flows, confirming previous findings for the alpha-fishbone in ITER 15 MA DT scenarios [6].

![](images/d25a8045fc04004665af0189f0dbb7521fb862e053050ad0bc8f918a781d3be9.jpg)

<details>
<summary>line</summary>

| ρ_T | n_EP (m⁻³) ×10¹⁷ (t=0ms) | n_EP (m⁻³) ×10¹⁷ (t=0.5ms) |
| --- | --- | --- |
| 0.0 | 3.2 | 3.2 |
| 0.1 | 3.5 | 3.5 |
| 0.2 | 3.1 | 3.1 |
| 0.3 | 3.2 | 3.2 |
| 0.4 | 2.1 | 2.1 |
| 0.5 | 1.5 | 1.5 |
| 0.6 | 0.8 | 0.8 |
| 0.7 | 0.5 | 0.5 |
| 0.8 | 0.3 | 0.3 |
| 0.9 | 0.1 | 0.1 |
| 1.0 | 0.0 | 0.0 |
</details>

(a）

![](images/0460419408efa5443711ebb9f9d29e7af891126eb6f86b32449c8fe9519f7093.jpg)

<details>
<summary>line</summary>

| P/ψ_wall | λ=μB₀/E |
| -------- | ------- |
| -0.2     | 1.15    |
| -0.15    | 1.10    |
| -0.1     | 1.05    |
| -0.05    | 1.00    |
| 0        | 1.00    |
| 0.05     | 0.95    |
| 0.1      | 0.85    |
| 0.15     | 0.70    |
| 0.2      | 0.50    |
</details>

(b)   
Figure 15. (a) EP density profile before and after fishbone burst without zonal flows. (b) Perturbed distribution function in $( P _ { \zeta } , \lambda )$ CoM phase space at $\mu B _ { 0 } { = } 1 6 0 \mathrm { k e V } )$ .

Global EP-driven instabilities such as the fishbone instability have been considered since their identification as modes to be avoided in burning plasmas such as those of ITER, as they can degrade plasma self-heating and damage the first wall through EP transport. However, since benign fishbones lead to negligible EP transport and can create strongly sheared zonal flows that may suppress turbulent transport, it could therefore be of great interest to trigger fishbone modes on purpose in ITER plasmas to increase fusion performance, rather than avoiding them. This could be done by optimizing the NBI and ICRH depositions, as well as the alpha pressure profile, to excite fishbone resonances. Nonetheless, the relevant experimental actuators that lead to strongly sheared fishboneinduced zonal flows first have not yet been identified theoretically nor experimentally. Additional first-principles simulations and tokamak experiments are therefore required to identify the optimal regimes in which fishbones generate such flows, without inducing a large EP loss. Furthermore, the causality between fishbone modes and ITB formation also needs to be established. Other physical mechanisms could explain ITB formation in tokamak discharge featuring fishbone modes, such as weakly reversed magnetic shear configurations and equilibrium flows [88]. The different mechanisms need to be disentangled to clearly establish that fishbone bursts are the dominant mechanism in the ITB formation observed in multiple tokamak experiments.

To address these aspects, new DIII-D experiments have been proposed to quantify the impact of the q profile, the EP pressure profile and the beam deposition on the nonlinear interplay between fishbones and ITBs, with a specific emphasis on the effects of fishbones driven by monotonic q profile on bulk confinement. Cross-scale gyrokinetic simulations self-consistently coupling drift-waves, AEs and fishbones will also be performed, with the overall zonal flow levels determined by each of these instabilities. The integrated simulation of a transport barrier through gyrokinetic simulations is essential to confirm microturbulence suppression by fishbone instabilities.

# Acknowledgment

The views and opinions expressed herein do not necessarily reflect those of the ITER Organization. This work was supported by DOE SciDAC ISEP, INCITE, and the ITPA-EP group. This material is based upon work supported by the U.S. DOE, Office of Science, Office of Fusion Energy Sciences, using the DIII-D National Fusion Facility, a DOE Office of Science user facility, under Award(s) DE-FC02-04ER54698 and DE-SC0020337, as well as computing resources from ORNL (DOE Contract DE-AC05-00OR22725), NERSC (DOE Contract DE- AC02-05CH11231), and PPPL (DOE Contract DE-AC02-09CH11466). This report was prepared as an account of work sponsored by an agency of the United States Government. Neither the United States Government nor any agency thereof, nor any of their employees, makes any warranty, express or implied, or assumes any legal liability or responsibility for the accuracy, completeness, or usefulness of any information, apparatus, product, or process disclosed, or represents that its use would not infringe privately owned rights. Reference herein to any specific commercial product, process, or service by trade name, trademark, manufacturer, or otherwise does not necessarily constitute or imply its endorsement, recommendation, or favoring by the United States Government or any agency thereof. The views and opinions of authors expressed herein do not necessarily state or reflect those of the United States Government or any agency thereof.

# Appendix A. Physics models to describe kinetic-MHD instabilities

As the first-principles codes used in this work all possess multi-level physics formulations, the system of equations explicty solved by each code to conduct the fishbone simulations presented in this work are detailed below. More informations on their complete multi-level physics capabilities can be found in [34, 35, 89] for GTC, [46, 47, 90] for XTOR-K, and [44, 45, 91, 92] for M3D-C1.

# A.1. GTC

The GTC physics model is based on the nonlinear gyrokinetic Vlasov–Maxwell set of equations [93]. The nonlinear gyrokinetic equation for an ion specie $s$ reads, neglecting collisions here

$$
\left(\partial_ {t} + \dot {\mathbf {X}} \cdot \nabla + \dot {v} _ {\parallel} \cdot \nabla_ {v _ {\parallel}}\right) [ F _ {s} + \delta f _ {s} ] = 0 \tag {A.1}
$$

with $F _ { s } , \delta f _ { s }$ respectively the equilibrium and perturbed ion distribution functions. The equations of motion can be expressed as (equations (26)–(27) in [93])

$$
\dot {\mathbf {X}} = v _ {| |} \frac {\mathbf {B} ^ {*}}{B _ {0 , | |} ^ {*}} + \mathbf {v} _ {E} + \mathbf {v} _ {d} + \mathbf {v} _ {b | |} \tag {A.2}
$$

$$
\dot {v} _ {\parallel} = - \frac {1}{m _ {s}} \frac {\mathbf {B} ^ {*}}{B _ {0 , \parallel} ^ {*}} \cdot \left(\mu \nabla B _ {0} + Z _ {s} \nabla \langle \delta \phi \rangle + \mu \nabla \delta \tilde {B} _ {\parallel , s}\right) - \frac {Z _ {s}}{m _ {s}} \frac {\partial \langle \delta A _ {\parallel} \rangle}{\partial t} \tag {A.3}
$$

with $\mathbf { B } ^ { * } = \mathbf { B } _ { 0 } + ( B _ { 0 } \nu _ { \parallel } / \Omega _ { \alpha } ) \nabla \times \mathbf { b } _ { 0 } + \delta \mathbf { B } _ { \perp } , ~ \delta \mathbf { B } _ { \perp }$ being the perturbed perpendicular magnetic field, ${ \bf B } _ { 0 } = B _ { 0 } { \bf b } _ { 0 }$ the equilibrium magnetic field, $\delta A _ { \parallel }$ and $\delta \mathbf { A } _ { \perp }$ the parallel and perpendicular components of the vector potential. The $\langle \cdot \rangle$ operator represents gyro-averaging and the $\widetilde { \cdot _ { s } }$ operator stands for double gyro-averaging (gyro-average + gyrocenter → particle coordinates transformation, see [35]). The $E \times B$ velocity, magnetic drift velocity and the gradient drift velocity caused by $\delta B _ { \parallel }$ are

$$
\mathbf {v} _ {E} = \frac {\mathbf {b} _ {0} \times \nabla \langle \delta \phi \rangle}{B _ {0 , \parallel} ^ {*}} \tag {A.4}
$$

$$
\mathbf {v} _ {d} = \frac {m _ {s} v _ {\parallel} ^ {2}}{Z _ {s} B _ {0 , \parallel} ^ {*}} \mathbf {b} _ {0} \times \boldsymbol {\kappa} + \frac {\mu}{Z _ {s} B _ {0} ^ {*}} \mathbf {b} _ {0} \times \nabla B _ {0} \tag {A.5}
$$

$$
\mathbf {v} _ {b \parallel} = \frac {\mu \mathbf {b} _ {0} \times \nabla \delta \tilde {B} _ {\parallel , s}}{Z _ {s} B _ {0} ^ {*}} \tag {A.6}
$$

where $\pmb { \kappa } = ( \mathbf { b } _ { 0 } \cdot \nabla ) \mathbf { b } _ { 0 }$ is the magnetic field curvature. GTC uses a PIC δf scheme to solve the Vlasov gyrokinetic equation. From equation (A.1), following [35], the perturbed weight $w _ { s } = \delta f _ { s } / F _ { s }$ of each marker evolves as

$$
\begin{array}{l} \frac {\mathrm{d} w _ {s}}{\mathrm{d} t} = \left(1 - w _ {s}\right) \times \left[ - \left(v _ {| |} \frac {\delta \mathbf {B} _ {\perp}}{B _ {0 , | |} ^ {*}} + \mathbf {v} _ {E} + \mathbf {v} _ {b | |}\right) \cdot \frac {\nabla F _ {s} | _ {\mu , v _ {| |}}}{F _ {s}} \right. \\ + \frac {1}{m _ {s}} \left(\frac {\mu \delta \mathbf {B} _ {\perp} \cdot \nabla B _ {0}}{B _ {0 , | |} ^ {*}} + \frac {\mathbf {B} ^ {*}}{B _ {0 , | |} ^ {*}} \cdot \nabla \left(Z _ {s} \langle \delta \phi \rangle - \mu \delta \tilde {B} _ {| |, s}\right) \right. \\ \left. \left. + Z _ {s} \frac {\langle \delta A _ {| |} \rangle}{\partial t}\right) \frac {\partial_ {v _ {| |}} F _ {s} \mid \mathbf {x} , \mu}{F _ {s , 0}} \right] \tag {A.7} \\ \end{array}
$$

For wavelength much longer than electron gyroradius, these gyrokinetic equations becomes electron drift-kinetic equations, which have been used in GTC simulations with kinetic electrons [71, 94]. To improve numerical efficiency, an innovative method described in [89] enables GTC to solve the electron drift kinetic equation using an asymptotic expansion that can be truncated to a set of hierarchical models from adiabatic response to primitive drift kinetic equation, depending on the physical processes being simulated. This method enables to circumvent numerical challenges linked to the fast electron dynamics such as the Courant condition [89]. In this paper, adiabatic electron response is sufficient to simulate the fishbone instability. The electron perturbed distribution function $\delta f _ { e }$ is split between an adiabatic part $\delta f _ { e } ^ { ( 0 ) }$ and non-adiabatic $\delta h _ { e }$ . The perturbed electron density $\delta n _ { e }$ is obtained from the electron continuity equation, which corresponds to the gyrokinetic electron equation integrated over velocity space. Following [35], it reads

$$
\begin{array}{l} \frac {\partial \delta n _ {e}}{\partial t} + \mathbf {B} _ {0} \cdot \nabla \left(\frac {n _ {0 , e} \delta u _ {| | , e}}{B _ {0}}\right) + B _ {0} \mathbf {v} _ {E} \cdot \left(\frac {n _ {0 , e}}{B _ {0}}\right) \\ - n _ {0, e} \left(\mathbf {v} _ {*}, _ {e} + \mathbf {v} _ {E}\right) \cdot \frac {\nabla B _ {0}}{B _ {0}} + \delta \mathbf {B} _ {\perp} \cdot \nabla \left(\frac {n _ {0 , e} u _ {0 , \| , e}}{B _ {0}}\right) - \frac {\nabla \times \mathbf {B} _ {0}}{e B _ {0} ^ {2}} \\ \cdot \left(\nabla \delta P _ {\parallel , e} + (\delta P _ {\perp , e} - \delta P _ {\parallel , e}) \frac {\nabla B _ {0}}{B _ {0}} - n _ {0, e} e \nabla \delta \phi\right) \\ + \nabla \cdot \left(\frac {\delta P _ {| | , e} \mathbf {b} _ {0} \nabla \times \mathbf {b} _ {0} \cdot \mathbf {b} _ {0}}{e B _ {0}}\right) + \delta \mathbf {B} _ {\perp} \cdot \nabla \left(\frac {n _ {0 , e} \delta u _ {| | , e}}{B _ {0}}\right) \\ + B _ {0} \mathbf {v} _ {E} \cdot \nabla \left(\frac {\delta n _ {e}}{B _ {0}}\right) + \frac {\delta n _ {e}}{B _ {0} ^ {2}} \left(\mathbf {b} _ {0} \times \nabla B _ {0} + \nabla \times \mathbf {B} _ {0}\right) \\ \cdot \nabla \delta \phi - \frac {\mathbf {b} _ {0} \times \nabla \delta B _ {\parallel}}{e} \cdot \nabla \left(\frac {P _ {0 , \perp , e} + \delta P _ {\perp , e}}{B _ {0} ^ {2}}\right) \\ - \frac {\nabla \times \mathbf {b} _ {0} \cdot \nabla \delta B _ {\parallel}}{e B _ {0} ^ {2}} (P _ {0, \perp , e} + \delta P _ {\perp , e}) = 0 \tag {A.8} \\ \end{array}
$$

where $\boldsymbol { u } _ { e , \parallel } = u _ { 0 , \parallel , e } + \delta \boldsymbol { u } _ { \parallel , e }$ is the electron flow velocity and $\mathbf { v } _ { * , e } = \mathbf { b } _ { 0 } \times \nabla ( \delta P _ { \parallel , e } + \delta P _ { \perp , e } ) / ( n _ { 0 , e } m _ { 0 , e } \Omega _ { e } )$ the electron diamagnetic flow. The inclusion of the equilibrium electron parallel flow $u _ { 0 , \parallel , e }$ enables GTC gyrokinetic simulation of the kink mode [95] and fishbone instability [36].

The parallel electric field $E _ { \parallel } = - \mathbf { b } _ { 0 } \cdot \nabla \delta \phi _ { \mathrm { e f f } }$ is computed in GTC at lowest order from the adiabatic response of electrons. Higher order corrections retaining the kinetic effects of electrons are discarded here, and can be included in GTC following [96]. At leading order in $\omega / k _ { \parallel } \nu _ { \parallel } , \delta \phi _ { e f f }$ can be expressed from the electron gyrokinetic equation as

$$
\delta f _ {e} = \frac {e \phi_ {\text { eff }}}{T _ {e}} F _ {0, e} - \frac {\mu}{T _ {e}} \delta B _ {\parallel} F _ {0, e} + \left. \frac {\partial F _ {0 , e}}{\partial \psi_ {0}} \right| _ {\nu_ {\perp}} \delta \psi \tag {A.9}
$$

which leads to

$$
\frac {e n _ {0 , e}}{T _ {e}} \phi_ {\text { eff }} = \delta n _ {e} + \frac {n _ {e , 0} \delta B _ {| |}}{B _ {0}} - \delta \psi \frac {\partial n _ {0 , e}}{\partial \psi_ {0}} \tag {A.10}
$$

where $\delta \psi$ is the poloidal flux. The time evolution of the perturbed poloidal flux is

$$
\frac {\partial \delta \psi}{\partial t} = - \frac {\partial}{\partial \alpha_ {0}} \left(\phi_ {\mathrm{eff}} - \delta \phi\right) \tag {A.11}
$$

and $\alpha = q ( \psi ) \theta - \zeta$ is the Clebsch angle. The adiabatic electron perturbed pressure can be obtained from equation (A.9)

$$
\delta P _ {e, \perp} = e n _ {0, e} \phi_ {\text {eff}} + \frac {\partial (n _ {e , 0} T _ {0 , e})}{\partial \psi_ {0}} \delta \psi - 2 \frac {\delta B _ {\parallel}}{B _ {0}} n _ {0, e} T _ {0, e} \tag {A.12}
$$

$$
\delta P _ {e, \parallel} = e n _ {0, e} \phi_ {\text { eff }} + \frac {\partial (n _ {0 , e} T _ {0 , e})}{\partial \psi_ {0}} \delta \psi - \frac {\delta B _ {\parallel}}{B _ {0}} n _ {0, e} T _ {0, e} \tag {A.13}
$$

The parallel vector potential $\delta A _ { \parallel }$ is obtained from the definition of the electric field as

$$
\frac {\partial \delta A _ {\parallel}}{\partial t} = \mathbf {b} _ {0} \cdot \nabla \left(\phi_ {\mathrm{eff}} - \delta \phi\right). \tag {A.14}
$$

In the long wavelength limit $k _ { \perp } \rho _ { s } < 1$ and neglecting terms on the order of $\beta \ll 1$ , the Poisson and perpendicular Ampère equations can be decoupled [35]. The Poisson equation is then given as

$$
\frac {Z _ {i} ^ {2} n _ {i}}{T _ {i}} \left(\delta \phi - \delta \tilde {\phi} _ {i}\right) = e \left(\sum_ {s \neq e} Z _ {s} \langle \delta n _ {s} \rangle - \delta n _ {e}\right) \tag {A.15}
$$

where it should be noted that the fast ions polarization density is neglected for now based on $n _ { 0 , f } / n _ { 0 , i } \ll 1$ . The zonal component of δϕ is solved separately from equation (A.15), following equation (15) in [70]. In this limit, the parallel and perpendicular components of Ampère’s equation are respectively

$$
e n _ {e} \delta u _ {\parallel , e} = \nabla_ {\perp} ^ {2} \delta A _ {\parallel} + \sum_ {s \neq e} e Z _ {s} n _ {s} \delta u _ {\parallel , s} \tag {A.16}
$$

$$
\begin{array}{l} \frac {\delta B _ {\parallel}}{B _ {0}} = - \frac {\beta_ {e}}{2 + \beta_ {e} + 2 \beta_ {i}} \left[ \frac {\beta_ {i}}{\beta_ {e}} \frac {Z _ {i}}{T _ {i}} \left(\frac {3}{2} \rho_ {i} ^ {2} \nabla_ {\perp} ^ {2} \delta \phi + \frac {5}{4} \rho_ {i} ^ {4} \nabla_ {\perp} ^ {4} \delta \phi\right) \right. \\ \left. + \frac {1}{P _ {0 , \perp , e}} \left(\delta n _ {e} T _ {0, e} + n _ {0, e} \frac {\partial T _ {0 , e}}{\partial \psi} \delta \psi + \sum_ {s \neq e} \delta P _ {\perp , s}\right) \right] \tag {A.17} \\ \end{array}
$$

where the fast ion contribution is neglected for now in equation (A.17).

Therefore, equations (A.2)–(A.8) and (A.10)–(A.17) form a closed system of equations for the nonlinear gyrokinetic simulations performed with GTC to study long wavelenght kinetic-MHD instabilies.

# A.2. M3D-C1

The equations utilized in M3D-C1 and the associated kinetic module are detailed in [92]. In the simulation whose results are discussed in this paper, both thermal ions and fast ions are considered as kinetic particles. The MHD equations with a pressure coupling scheme for kinetic particles are as follows:

$$
\begin{array}{l} \rho \left[ \frac {\partial \mathbf {v} _ {\perp}}{\partial t} + \left(\mathbf {v} _ {\perp} + \mathbf {v} _ {\parallel} \mathbf {b}\right) \cdot \nabla \mathbf {v} _ {\perp} \right] \\ = \mathbf {J} \times \mathbf {B} - \nabla_ {\perp} p _ {e} + \nu \nabla^ {2} \mathbf {v} _ {\perp} \\ - \nabla_ {\perp} \cdot \left[ P _ {i \parallel} \mathbf {b b} + P _ {i \perp} (\mathbf {I} - \mathbf {b b}) \right] - \nabla_ {\perp} \\ \cdot \left[ P _ {f \parallel} \mathbf {b b} + P _ {f \perp} (\mathbf {I} - \mathbf {b b}) \right], \tag {A.18} \\ \end{array}
$$

$$
\mathbf {J} = \frac {1}{\mu_ {0}} \nabla \times \mathbf {B}, \tag {A.19}
$$

$$
\frac {\partial \mathbf {B}}{\partial t} = - \nabla \times \mathbf {E}, \tag {A.20}
$$

$$
\mathbf {E} = - \mathbf {v} _ {\perp} \times \mathbf {B} + \eta \mathbf {J}. \tag {A.21}
$$

Here $\rho$ is the total ion mass density, $\mathbf { v } _ { \| }$ and $\mathbf { v } _ { \perp }$ are the MHD velocity parallel and perpendicular to the magnetic field B, J is the plasma current density, E is the electric field, ν and η are viscosity and resistivity coefficients. $\mathbf { P } _ { \parallel }$ and $\mathbf { P } _ { \perp }$ are the parallel and perpendicular components of the ion pressure tensor, and the subscript i and f represent thermal ion and fast ions. The electron pressure $p _ { \mathrm { e } }$ is determined by the product of electron density and temperature $( p _ { \mathrm { e } } = n _ { \mathrm { e } } T _ { \mathrm { e } } )$ . The temperature calculation incorporates both advection and diffusion,

$$
\begin{array}{l} \frac {\partial T _ {\mathrm{e}}}{\partial t} + \left(\mathbf {v} _ {\perp} + \mathbf {v} _ {\parallel} \mathbf {b}\right) \cdot \nabla T _ {\mathrm{e}} = - (\gamma_ {e} - 1) T _ {\mathrm{e}} \nabla \cdot \left[ \left(\mathbf {v} _ {\perp} + \mathbf {v} _ {\parallel} \mathbf {b}\right) \right] \\ + \nabla \cdot \left[ \kappa_ {\perp} \mathbf {I} + \kappa_ {\parallel} \mathbf {b b} \right] \cdot \nabla T _ {\mathrm{e}}, \tag {A.22} \\ \end{array}
$$

where $\gamma _ { \mathrm { e } }$ is the electron specific heat ratio, $\kappa _ { \parallel }$ and $\kappa _ { \perp }$ are the parallel and perpendicular heat transport coefficients.

The kinetic ion orbit follows the guiding-center equation of motion,

$$
\frac {\mathrm{d} \mathbf {X}}{\mathrm{d} t} = \frac {1}{B ^ {\star}} \left[ V _ {\parallel} \mathbf {B} ^ {\star} - \mathbf {b} \times \left(\mathbf {E} ^ {\star} - \frac {\mu}{q} \nabla B\right) \right], \tag {A.23}
$$

$$
m \frac {\mathrm{d} V _ {\parallel}}{\mathrm{d} t} = \frac {1}{B ^ {\star}} \mathbf {B} ^ {\star} \cdot (q \mathbf {E} ^ {\star} - \mu \nabla B), \tag {A.24}
$$

where

$$
\mathbf {B} ^ {\star} = \mathbf {B} + \frac {m V _ {\parallel}}{q} \nabla \times \mathbf {b}, \tag {A.25}
$$

$$
B ^ {\star} = \mathbf {B} ^ {\star} \cdot \mathbf {b}. \tag {A.26}
$$

$$
\mathbf {E} ^ {\star} = \mathbf {E} - \frac {1}{n _ {\mathrm{e}} e} \nabla_ {\|} p _ {\mathrm{e}} \mathbf {b}. \tag {A.27}
$$

Here X is the particle guiding center location, $V _ { \parallel }$ the particle parallel velocity. m is the ion mass. $\mu = m V _ { \perp } ^ { 2 } / 2 \ddot { B }$ is the magnetic moment. $\begin{array} { r } { \mathbf { b } = \mathbf { B } / B . } \end{array}$ .

The particle weight equation for $\delta f$ is,

$$
\frac {\mathrm{d} \delta f}{\mathrm{d} t} = - \left[ \left(\frac {\mathrm{d} \mathbf {X}}{\mathrm{d} t}\right) _ {1} \cdot \nabla + \left(\frac {\mathrm{d} \mathcal {E}}{\mathrm{d} t}\right) _ {1} \frac {\partial}{\partial \mathcal {E}} + \left(\frac {\mathrm{d} \xi}{\mathrm{d} t}\right) _ {1} \frac {\partial}{\partial \xi} \right] f _ {0}, \tag {A.28}
$$

where $\mathcal { E } = ( 1 / 2 ) m V ^ { 2 }$ is the particle kinetic energy and $\xi =$ $V _ { \parallel } / V$ is the velocity pitch angle. The $( \ldots ) _ { 1 }$ terms represent the difference between the results of the equations of motion calculated using both equilibrium and perturbed fields, and those calculated with only the equilibrium field.

The obtained δf is used to calculate the perturbed particle moments, including the density, parallel and perpendicular pressure for thermal and fast ions,

$$
\delta n _ {\mathrm{i,f}} = \int \left(\delta f + \frac {\delta B _ {\parallel}}{B _ {0} ^ {\star}} f _ {0}\right) B _ {0} ^ {\star} d ^ {3} \mathbf {v}, \tag {A.29}
$$

$$
\delta \rho = m _ {\mathrm{i}} \delta n _ {\mathrm{i}} + m _ {\mathrm{f}} \delta n _ {\mathrm{f}}, \tag {A.30}
$$

$$
\delta n _ {\mathrm{e}} = Z _ {i} \delta n _ {\mathrm{i}} + Z _ {\mathrm{f}} \delta n _ {\mathrm{f}}, \tag {A.31}
$$

$$
\begin{array}{l} \delta v _ {\parallel} = \frac {1}{n _ {\mathrm{e}}} \left[ \int Z _ {\mathrm{i}} V _ {\parallel} \left(\delta f + \frac {\delta B _ {\parallel}}{B _ {0} ^ {\star}} f _ {0}\right) B _ {0} ^ {\star} d ^ {3} \mathbf {v} - Z _ {\mathrm{i}} n _ {\mathrm{i}} v _ {\parallel \mathrm{i}, 0} \right. \\ \left. + \int Z _ {\mathrm{f}} V _ {| |} \left(\delta f + \frac {\delta B _ {| |}}{B _ {0} ^ {\star}} f _ {0}\right) B _ {0} ^ {\star} d ^ {3} \mathbf {v} - Z _ {\mathrm{f}} n _ {\mathrm{f}} v _ {| | \mathrm{f}, 0} \right], \tag {A.32} \\ \end{array}
$$

$$
\delta P _ {\parallel \mathrm{i}, \mathrm{f}} = \int m _ {\mathrm{i}, \mathrm{f}} V _ {\parallel , k _ {\mathrm{i}, \mathrm{f}}} ^ {2} \left(\delta f + \frac {\delta B _ {\parallel}}{B _ {0} ^ {\star}} f _ {0}\right) B _ {0} ^ {\star} d ^ {3} \mathbf {v}, \tag {A.33}
$$

$$
\delta P _ {\perp \mathrm{i}, \mathrm{f}} = \int \mu B _ {0} \left(\delta f + \frac {\delta B _ {\parallel}}{B _ {0} ^ {\star}} f _ {0} + \frac {\delta B _ {\parallel}}{B _ {0}} f _ {0}\right) B _ {0} ^ {\star} d ^ {3} \mathbf {v}. \tag {A.34}
$$

Here $m _ { \mathrm { i } }$ and $m _ { \mathrm { f } }$ are the ion mass, $Z _ { \mathrm { i } }$ and $Z _ { \mathrm { f } }$ are ion effective charge, $\nu _ { \parallel 0 }$ is the average parallel velocity of ion equilibrium distribution $f _ { 0 }$ .

# A.3. XTOR-K

The system of equations solved by XTOR-K in this work can be directly found in [47], and is presented below. The MHD velocity and bulk species velocities are defined as

$$
\mathbf {v} = \mathbf {v} _ {E \times B} + u _ {\mathrm{i}, \parallel} \hat {\mathbf {b}} \tag {A.35}
$$

$$
\mathbf {u} _ {i} = \mathbf {v}, \quad \mathbf {u} _ {\mathrm{e}} = \mathbf {v} + \left[ \left(\frac {Z _ {\mathrm{i}} n _ {\mathrm{i}}}{n _ {\mathrm{e}}} - 1\right) u _ {i, \parallel} + \left(\frac {J _ {\text {kin} , \parallel} ^ {q} - J _ {\parallel}}{e n _ {\mathrm{e}}}\right) \right] \hat {\mathbf {b}} \tag {A.36}
$$

with $\mathbf { V } _ { E \times B }$ the cross field drift velocity, $u _ { 1 , \parallel }$ the parallel velocity of bulk ions, $\hat { \bf b } = { \bf B } / B$ the direction of the magnetic field, $J _ { \parallel }$ the parallel total current, $\begin{array} { r } { { \bf J } _ { \mathrm { k i n } } ^ { q } = \sum _ { k } q _ { k } n _ { k } { \bf v } _ { k } } \end{array}$ the kinetic charge current, $n _ { k } \mathbf { v } _ { k }$ being the first order moment of the kinetic population k and $q _ { k }$ the charge of the kinetic population. The quasineutrality is preserved by imposing $\begin{array} { r } { n _ { \mathrm { e } } = Z _ { \mathrm { i } } n _ { \mathrm { i } } + \sum _ { k } Z _ { k } n _ { k } } \end{array}$ , with $n _ { \mathrm { e / i } }$ the bulk electron/ion density, $Z _ { \mathrm { i } , k }$ the charge number of the ion/kinetic species considered, and $n _ { k }$ the density of the kinetic specie k.

The single fluid resistive MHD equations solved by XTOR-K with full-f kinetic coupling are

$$
\partial_ {t} n _ {\mathrm{i}} = - \nabla \cdot (n _ {\mathrm{i}} \mathbf {v}) + \nabla \cdot D _ {\perp} \nabla n _ {\mathrm{i}} + S \tag {A.37}
$$

$$
\partial_ {t} u _ {\mathrm{i}, \parallel} + [ (\mathbf {v} \cdot \nabla) \mathbf {v} - \nabla \nu \nabla \mathbf {v} ] _ {\parallel} = - \frac {\nabla_ {\parallel} p _ {\mathrm{i}}}{m _ {\mathrm{i}} n _ {\mathrm{i}}} - \frac {Z _ {\mathrm{i}} \nabla_ {\parallel} p _ {\mathrm{e}}}{m _ {\mathrm{i}} n _ {\mathrm{e}}} \tag {A.38}
$$

$$
\mathbf {E} = - \mathbf {v} \times \mathbf {B} + \eta \mathbf {J} \tag {A.39}
$$

$$
\partial_ {t} \mathbf {B} = - \nabla \times \mathbf {E}, \nabla \times \mathbf {B} = \mathbf {J} \tag {A.40}
$$

$$
\begin{array}{l} \rho_ {\mathrm{i}} \partial_ {t} \mathbf {v} _ {\perp} + \left[ \rho_ {\mathrm{i}} (\mathbf {v} \cdot \nabla) \mathbf {v} \right] _ {\perp} + \partial_ {t} \sum_ {k} \mathbf {J} _ {\text { kin }, \perp} ^ {m} \\ = \mathbf {J} \times \mathbf {B} - \left[ \nabla p _ {\mathrm{i}} + \nabla p _ {\mathrm{e}} + \nabla \cdot \mathbf {P} _ {k} + \nabla \nu \nabla \mathbf {v} \right] _ {\perp} \tag {A.41} \\ \end{array}
$$

$$
\begin{array}{l} \partial_ {t} T _ {\mathrm{i}} = - \frac {2}{3} T _ {\mathrm{i}} \nabla \cdot \mathbf {v} - \mathbf {v} \cdot \nabla T _ {\mathrm{i}} \\ + \frac {1}{n _ {\mathrm{i}}} \left(\nabla . n _ {\mathrm{i}} \chi_ {\perp} ^ {\mathrm{i}} \nabla T _ {\mathrm{i}} + \nabla_ {\parallel}. n _ {\mathrm{i}} \chi_ {\parallel} ^ {\mathrm{i}} \nabla_ {\parallel} T _ {\mathrm{i}}\right) + H _ {\mathrm{i}} \tag {A.42} \\ \end{array}
$$

$$
\partial_ {t} T _ {\mathrm{e}} = - \frac {2}{3} T _ {\mathrm{e}} \left[ \nabla \cdot \mathbf {v} + \nabla_ {\parallel} u _ {\mathrm{e}, \parallel} \right] - \mathbf {v} \cdot \nabla T _ {\mathrm{e}} - u _ {\mathrm{e}, \parallel} \nabla_ {\parallel} T _ {\mathrm{e}}
$$

$$
+ \frac {1}{n _ {\mathrm{e}}} \left(\nabla . n _ {\mathrm{e}} \chi_ {\perp} ^ {\mathrm{e}} \nabla T _ {\mathrm{e}} + \nabla_ {\parallel}. n _ {\mathrm{e}} \chi_ {\parallel} ^ {\mathrm{e}} \nabla_ {\parallel} T _ {\mathrm{e}}\right) + H _ {\mathrm{e}} \tag {A.43}
$$

with E the electric field, $\mathrm { { { p _ { e / i } } } }$ and $T _ { \mathrm { e / i } }$ the bulk electron/ion pressures and temperatures, η the resistivity, $\rho _ { \mathrm { i } }$ the bulk ion volume density, ν the viscosity. The source terms are given by $S = - \nabla \cdot D _ { \perp } \nabla n _ { \mathrm { i , 0 } } , H _ { \mathrm { i } } = - 1 / n _ { \mathrm { i , 0 } } \nabla . n _ { \mathrm { i , 0 } } \chi _ { \perp } ^ { i } \nabla T _ { \mathrm { i , 0 } } .$ , and $H _ { \mathrm { e } } =$ $- 1 / n _ { \mathrm { e , 0 } } \nabla . n _ { \mathrm { e , 0 } } \chi _ { \perp } ^ { \mathrm { e } } \nabla T _ { \mathrm { e , 0 } }$ where the subscript 0 refers to the initial equilibrium profiles. In the present work, only the diagonal terms of the total kinetic pressure ${ \bf P } _ { k }$ are kept, given by

$$
\mathbf {P} _ {k} (\mathbf {r}, t) = \int \mathbf {u} \otimes \mathbf {u} F _ {k} (\mathbf {r}, \mathbf {u}, t) d ^ {3} \mathbf {u}
$$

$$
= \sum_ {i = 1} ^ {N} w _ {i} \mathbf {u} _ {k, i} \otimes \mathbf {u} _ {k, i} \delta [ \mathbf {r} - \mathbf {r} _ {k, i} (t) ] \tag {A.44}
$$

where $\mathbf { r } _ { k , i } , \mathbf { u } _ { k , i }$ are the position and velocity vectors of the ith kinetic particle, δ the Dirac function, N the number of macroparticles used and $w _ { i } = N _ { \mathrm { p h y s } } / N$ the constant particle weight, with $N _ { \mathrm { p h y s } }$ the number of physical particles. The full-orbit fullf markers are pushed with a Lorentz equation from the MHD electromagnetic fields

$$
\dot {\mathbf {r}} _ {k, n} = \mathbf {v} _ {k, n}, \quad \dot {\mathbf {v}} _ {k, n} = \frac {q _ {k}}{m _ {k}} \left[ \mathbf {E} \left(\mathbf {r} _ {k, n}\right) + \mathbf {v} _ {k, n} \times \mathbf {B} \left(\mathbf {r} _ {k, n}\right) \right] \tag {A.45}
$$

# Appendix B. Derivation of the gyrokinetic ion weight equation with anisotropic slowing down distribution

As previously discussed in section 3, the following anisotropic slowing-down distribution is considered in GTC, taking into account one injection energy for simplicity

$$
F _ {\mathrm{SD,ani}} (\psi , v, \lambda) = \frac {n _ {\mathrm{f}} (\psi)}{C} \frac {H (v _ {0} - v)}{v ^ {3} + v _ {c} ^ {3} (\psi)} \exp \left[ - \left(\frac {\lambda - \lambda_ {0}}{\Delta \lambda}\right) ^ {2} \right] \tag {B.1}
$$

the normalization constant C is given by

$$
C = \frac {2 \pi}{3} \ln \left[ 1 + \left(\frac {v _ {0}}{v _ {c}}\right) ^ {3} \right] \int_ {- 1} ^ {1} d \theta
$$

$$
\times \exp \left[ - \left(\frac {\sin^ {2} \theta B _ {0} / B - \lambda_ {0}}{\Delta \lambda}\right) \right] \sin \theta , \sin \theta = \frac {v _ {\perp}}{v} \tag {B.2}
$$

the critical velocity is defined in general as

$$
v _ {c} (\psi) = \left(\frac {3 \sqrt {\pi} m _ {\mathrm{e}}}{4 m _ {\mathrm{f}}}\right) ^ {1 / 3} \sqrt {\frac {T _ {\mathrm{e}} (\psi)}{m _ {\mathrm{e}}}} \tag {B.3}
$$

and $\nu _ { 0 }$ stands for the birth velocity, $n _ { \mathrm { f } }$ the fast ion density profile, λ0 the peak pitch angle of the distribution and ∆λ its width along λ. The critical velocity can also be taken as a constant to fit experimental distributions, as discussed in section 3.

When using such distributions, the ion weight equation needs to be modified since the terms $\partial _ { \nu _ { \parallel } } F | _ { \mu , { \bf R } } / F$ and $\nabla F | _ { \mu , \nu _ { \parallel } } / F$ are explicitly required, as shown in equation (A.7). Using the set of variables $( { \bf R } , \mu , \nu _ { \parallel } )$ , the anistropic slowing down distribution expands as

$$
\begin{array}{l} F _ {\mathrm{SD,ani}} \left(\mathbf {R}, v _ {\parallel}, \mu\right) \\ = \frac {n _ {\mathrm{f}} (\psi)}{C} \frac {\exp \left[ - \left(\left(\frac {\mu B _ {0}}{m f v _ {\parallel} ^ {2} / 2 + \mu B _ {0}} - \lambda_ {0}\right) / \Delta \lambda\right) ^ {2} \right]}{\left(v _ {\parallel} ^ {2} + 2 \mu B _ {0} / m _ {\mathrm{f}}\right) ^ {3 / 2} + v _ {c} ^ {3} (\psi)}. \tag {B.4} \\ \end{array}
$$

Since $B _ { 0 }$ depends on R, $\nabla F | _ { \mu , \nu _ { \parallel } } / F$ can be expressed as

$$
\left. \frac {\partial F _ {\mathrm{SD,ani}}}{\partial \mathbf {R}} \right| _ {\mu , v _ {\parallel}} = \left. \frac {\partial F _ {\mathrm{SD,ani}}}{\partial \mathbf {R}} \right| _ {\mu B _ {0}, v _ {\parallel}} + \frac {\partial F _ {\mathrm{SD,ani}}}{\partial (\mu B _ {0})} \mu \nabla B _ {0}. \tag {B.5}
$$

The derivatives of the anistropic slowing-down distribution required in the ion weight equation therefore read

$$
\frac {\partial_ {v _ {\parallel}} F _ {\mathrm{SD,ani}} | _ {\mu , \mathbf {R}}}{F _ {\mathrm{SD,ani}}} = 4 \left(\frac {\lambda - \lambda_ {0}}{\Delta \lambda^ {2}}\right) \frac {v _ {\parallel} \lambda}{v ^ {2}} - 3 \frac {v v _ {\parallel}}{v ^ {3} + v _ {c} ^ {3}} \tag {B.6}
$$

$$
\frac {\nabla F _ {\mathrm{SD,ani}} \big | _ {\mu , v _ {\parallel}}}{F _ {\mathrm{SD,ani}}} = \frac {\nabla n _ {\mathrm{f}}}{n _ {\mathrm{f}}} - 3 \frac {v _ {c} ^ {2} \nabla v _ {c}}{v ^ {3} + v _ {c} ^ {3}} \tag {B.7}
$$

$$
\begin{array}{l} \frac {\partial_ {\mu B _ {0}} F _ {\mathrm{SD,ani}} \left| v _ {\parallel} , \mathbf {R} \right.}{F _ {\mathrm{SD,ani}}} = \frac {1}{m _ {\mathrm{f}}} \left[ 4 \left(\frac {\lambda - \lambda_ {0}}{\Delta \lambda^ {2}}\right) \frac {(\lambda - 1)}{v ^ {2}} - 3 \frac {v}{v ^ {3} + v _ {c} ^ {3}} \right] \\ = \frac {v _ {\parallel}}{m _ {\mathrm{f}}} \frac {\partial_ {v _ {\parallel}} F _ {\mathrm{SD,ani}} | _ {\mu , \mathbf {R}}}{F _ {\mathrm{SD,ani}}} - \frac {4}{m _ {\mathrm{f}}} \frac {(\lambda - \lambda_ {0})}{v ^ {2} \Delta \lambda^ {2}}. \tag {B.8} \\ \end{array}
$$

Considering $\delta \mathbf { B } _ { \perp }$ ≈ $\mathbf { b } _ { 0 } \times \nabla \delta A _ { \| }$ and $\begin{array} { r } { { \bf { B } } _ { 0 } ^ { * } = { \bf { B } } _ { 0 } + B _ { 0 } \frac { \nu _ { \parallel } } { \Omega _ { f } } \nabla \times { \bf { b } } _ { 0 } , } \end{array}$ equation (A.7) can be expanded as

$$
\begin{array}{l} \frac {\mathrm{d} w _ {\mathrm{f}}}{\mathrm{d} t} = \left(1 - w _ {\mathrm{f}}\right) \left[ - \frac {\mathbf {b} _ {0}}{B _ {\parallel} ^ {*}} \times \nabla \left(\phi_ {\delta B _ {\parallel}} - v _ {\parallel} \delta A _ {\parallel}\right) \right. \\ \cdot \nabla \ln F _ {\mathrm{SD,ani}} | _ {\mu B _ {0}, v _ {\parallel}} + \frac {Z _ {\mathrm{f}}}{m _ {\mathrm{f}}} \left(\frac {\mathbf {v} _ {c} \cdot \nabla \phi_ {\delta} B _ {\parallel}}{v _ {\parallel}} \right. \\ \left. - \frac {\mathbf {b} _ {0} \times \nabla \delta A _ {\parallel} \cdot \nabla \phi_ {\delta} B _ {\parallel}}{B _ {\parallel} ^ {*}} - E _ {\parallel} + \frac {\mu \mathbf {B} _ {0}}{Z _ {\mathrm{f}} B _ {\parallel} ^ {*}} \cdot \nabla \delta B _ {\parallel}\right) \\ \times \frac {\partial \ln F _ {\mathrm{SD,ani}}}{\partial v _ {\parallel}} \bigg | _ {\mu , \mathbf {R}} + Z _ {\mathrm{f}} \mathbf {v} _ {g} \cdot \nabla \phi_ {\delta B _ {\parallel}} \frac {\partial \ln F _ {\mathrm{SD,ani}}}{\partial (\mu B _ {0})} \bigg | _ {v _ {\parallel}, \mathbf {R}} \\ + \frac {\mu \mathbf {b} _ {0} \times \nabla \delta A _ {\parallel}}{B _ {\parallel} ^ {*}} \cdot \nabla B _ {0} \left(v _ {\parallel} \frac {\partial \ln F _ {\mathrm{SD,ani}}}{\partial (\mu B _ {0})} \right| _ {v _ {\parallel}, \mathbf {R}} \\ \left. - \frac {1}{m _ {\mathrm{f}}} \frac {\partial \ln F _ {\mathrm{SD,ani}}}{\partial v _ {\parallel}} \Bigg | _ {\mu , \mathbf {R}}\right) \Bigg ] \tag {B.9} \\ \end{array}
$$

Using equations (B.6)–(B.8), equation (B.9) reduces to

$$
\begin{array}{l} \frac {\mathrm{d} w _ {\mathrm{f}}}{\mathrm{d} t} = (1 - w _ {\mathrm{f}}) \left[ - \frac {\mathbf {b} _ {0}}{B _ {\parallel} ^ {*}} \times \nabla (\phi_ {\delta B _ {\parallel}} - v _ {\parallel} \delta A _ {\parallel}) \right. \\ \cdot \left(\frac {\nabla n _ {\mathrm{f}}}{n _ {\mathrm{f}}} - \nabla v _ {c} \left[ \frac {3 v _ {c} ^ {2}}{v ^ {3} + v _ {c} ^ {3}} \right]\right) + \frac {Z _ {\mathrm{f}}}{m _ {\mathrm{f}}} \left(\mathbf {v} _ {d} \cdot \nabla \phi_ {\delta B _ {\parallel}} \right. \\ \left. - \frac {v _ {\parallel}}{B _ {\parallel} ^ {*}} \mathbf {b} _ {0} \times \nabla \delta A _ {\parallel} \cdot \nabla \phi_ {\delta B _ {\parallel}} - v _ {\parallel} E _ {\parallel} + \frac {v _ {\parallel} \mu \mathbf {B} _ {0}}{Z _ {\mathrm{f}} B _ {\parallel} ^ {*}} \cdot \nabla \delta B _ {\parallel}\right) \\ \times \left(4 \left[ \frac {\lambda - \lambda_ {0}}{\Delta \lambda^ {2}} \right] \frac {\lambda}{v ^ {2}} - 3 \frac {v}{v ^ {3} + v _ {c} ^ {3}}\right) - \frac {4 \mu}{B _ {\parallel} ^ {*} m _ {\mathrm{f}}} \frac {(\lambda - \lambda_ {0})}{v ^ {2} \Delta \lambda^ {2}} \mathbf {b} _ {0} \\ \left. \times \nabla B _ {0} \cdot \nabla (\phi_ {\delta B _ {| |}} - v _ {| |} \delta A _ {| |}) \right]. \tag {B.10} \\ \end{array}
$$

The third line of equations (B.9) and (B.10) cancels out for Maxwellian distributions since $\partial _ { \nu _ { | | } } F _ { M } | _ { \mu , { \bf R } } =$ $- ( m _ { \mathrm { f } } / \nu _ { \parallel } ) \partial _ { \mu B _ { 0 } } F _ { M } | _ { \nu _ { \parallel } , { \bf R } } .$ .

# ORCID iDs

G. Brochard  https://orcid.org/0000-0002-3208-3651   
C. Liu  https://orcid.org/0000-0002-6747-955X   
X. Wei  https://orcid.org/0000-0001-7486-0407   
W. Heidbrink  https://orcid.org/0000-0002-6942-8043   
Z. Lin  https://orcid.org/0000-0003-2007-8983   
M.V. Falessi  https://orcid.org/0000-0002-2105-226X   
F. Zonca  https://orcid.org/0000-0002-9270-4704   
Z. Qiu  https://orcid.org/0000-0002-7548-8819   
N. Gorelenkov  https://orcid.org/0000-0002-7345-8149   
C. Chrystal  https://orcid.org/0000-0003-3049-8658   
X. Du  https://orcid.org/0000-0001-6127-2825   
J. Bao  https://orcid.org/0000-0002-2890-0700   
S.D. Pinches  https://orcid.org/0000-0003-0132-945X   
P. Liu  https://orcid.org/0000-0002-6739-3684   
J.H. Nicolau  https://orcid.org/0000-0003-1470-1820

# References

[1] ITER Physics Expert Group on Energetic Particles, Heating and Current Drive and ITER Physics Basis Editors 1999 Nucl. Fusion 39 2471–95   
[2] Heidbrink W.W. 2008 Basic physics of Alfvén instabilities driven by energetic particles in toroidally confined plasmas Phys. Plasmas 15 055501   
[3] McGuire K. 1983 Phys. Rev. Lett. 51 1925   
[4] Chen L., White R.B. and Rosenbluth M.N. 1984 Phys. Rev. Lett. 521122-5   
[5] Fu G.Y. et al 2006 Phys. Plasmas 13 052517   
[6] Brochard G. et al 2020 Nucl. Fusion 60 126019   
[7] Diamond P.H., Itoh S.-I., Itoh K. and Hahm T.S. 2005 Plasma Phys. Control.Fusion 47 R35-R161   
[8] Lin Z., Hahm T.S., Lee W.W., Tang W.M. and White R.B. 1998 Science 281 1835-7   
[9] Spong D.A., Carreras B.A. and Hedrick C.L. 1994 Phys. Plasmas11503-10   
[10] Bass E.M. and Waltz R.E. 2010 Gyrokinetic simulations of mesoscale energetic particle-driven Alfvénic turbulent

transport embedded in microturbulence Phys. Plasmas 17 112319   
[11] Todo Y., Berk H.L. and Breizman B.N. 2012 Nucl. Fusion 52 094018   
[12] Zhang H. and Lin Z. 2013 Nonlinear generation of zonal fields by the beta-induced Alfvén eigenmode in tokamak Plasma Sci. Technol. 15 969–73   
[13] Shen W., Fu G.Y., Tobias B., Van Zeeland M., Wang F. and Sheng Z.-M. 2015 Nonlinear hybrid simulation of internal kink with beam ion effects in DIII-D Phys. Plasmas 22 042510   
[14] Ge W., Wang Z.-X., Wang F., Liu Z. and Xu L. 2022 Nucl. Fusion 63 016007   
[15] Rosenbluth M.N. and Hinton F.L. 1998 Phys. Rev. Lett. 80 724–7   
[16] Günter S. et al 2001 Nucl. Fusion 41 1283–90   
[17] Pinches S.D. et al 2001 28th EPS Conf. on Contr. Fusion and Plasma Phys. (Funchal) vol 25A p 57   
[18] Liu Z. and Fu. G. 2023 A simple model for internal transport barrier induced by fishbone in tokamak plasmas J. Plasma Phys. 89 905890612   
[19] Hahm T.S. and Burrell K.H. 1995 Phys. Plasmas 2 1648–51   
[20] Liu P. et al 2022 Phys. Rev. Lett. 128 185001   
[21] Giacalone J. and Jokipii J.R. 1999 Astrophys. J. 520 204–14   
[22] Wang F., Fu G.Y. and Shen W. 2016 Nonlinear fishbone dynamics in spherical tokamaks Nucl. Fusion 57 016034   
[23] Vlad G., Fusco V., Briguglio S., Fogaccia G., Zonca F. and Wang X. 2016 Theory and modeling of electron fishbones New J. Phys. 18 105004   
[24] Wang X., Briguglio S., Bottino A., Falessi M., Hayward-Schneider T., Lauber P., Mishchenko A., Villard L. and Zonca F. 2023 Nonlinear dynamics of nonadiabatic chirping-frequency Alfvén modes in tokamak plasmas Plasma Phys. Control. Fusion 65 074001   
[25] Zhang H.S., Lin Z. and Holod I. 2012 Nonlinear frequency oscillation of Alfvén eigenmodes in fusion plasmas Phys. Rev. Lett. 109 025001   
[26] Tao X., Zonca F. and Chen L. 2021 A trap release amplify model of chorus waves J. Geophys. Res. 126 e2021JA029585   
[27] Zonca F., Tao X. and Chen L. 2022 A theoretical framework of chorus wave excitation J. Geophys. Res. 127 e2021JA029760   
[28] Zonca F. et al 2015 New J. Phys. 17 013052   
[29] Chen L. and Zonca F. 2016 Rev. Mod. Phys. 88 015008   
[30] Heidbrink W.W., Van Zeeland M.A., Austin M.E., Bierwage A., Chen L., Choi G.J., Lauber P., Lin Z., McKee G.R. and Spong D.A. 2020 ‘BAAE’ instabilities observed without fast ion drive Nucl. Fusion 61 016029   
[31] Polevoi A.R. et al 2021 Nucl. Fusion 61 076008   
[32] Polevoi A.R. et al 2023 PFPO plasma scenarios for exploration of long pulse operation in ITER Nucl. Fusion 63 076003   
[33] Campbell D.J. et al 2016 ITER research plan within the staged approach (level iii - final version) ITR-24-005 (available at: www.iter.org/sites/default/files/media/2024-04/itr-24-005- ok1.pdf)   
[34] Deng W., Lin Z. and Holod I. 2012 Gyrokinetic simulation model for kinetic magnetohydrodynamic processes in magnetized plasmas Nucl. Fusion 52 023005   
[35] Dong G., Bao J., Bhattacharjee A., Brizard A., Lin Z. and Porazik P.2017Phvs.Plasmas 24 081205   
[36] Brochard G. et al 2024 Saturation of fishbone instability by self-generated zonal flows in tokamak plasmas Phys. Rev. Lett. 132 075101   
[37] Field A.R. et al 2011 Nucl. Fusion 51 063006   
[38] Chen W. et al 2016 Nucl. Fusion 56 044001   
[39] Gao X. et al 2018 Phys. Lett. A 382 1242–6   
[40] Lin Z. et al 2023 Prediction of energetic particle confinement in ITER operation scenarios Proc. of the 29th Int. Conf. on

Plasma Physics and Controlled Nuclear Fusion Research (London, 2023) (Int. Atomic Energy Agency, Vienna, Austria, 2023) p IAEA-CN/TH-2   
[41] Pankin A. et al 2004 Comput. Phys. Commun. 159 157–84   
[42] Lao L.L., John H.S., Stambaugh R.D., Kellman A.G. and Pfeiffer W. 1985 Reconstruction of current profile parameters and plasma shapes in tokamaks Nucl. Fusion 25 1611–22   
[43] Rice B.W., Nilson D.G. and Wróblewski D. 1995 Motional stark effect upgrades on DIII-D Rev. Sci. Instrum. 66 373–5   
[44] Jardin S.C., Ferraro N., Breslau J. and Chen J. 2012 Comput. Sci. Discovery 5 014002   
[45] Liu C. et al 2022 Comput. Phys. Commun. 275 108313   
[46] Lütjens H. and Luciani J.-F. 2010 J. Comput. Phys. 229 8130–43   
[47] Brochard G., Dumont R., Lütjens H. and Garbet X. 2020 Nucl. Fusion 60 086002   
[48] Brochard G. et al 2022 Nucl. Fusion 62 036021   
[49] Grierson B.A. et al 2018 Fusion Sci. Technol. 74 101–15   
[50] Bussac M.N., Pellat R., Edery D. and Soule J.L. 1975 Internal kink modes in toroidal plasmas with circular cross sections Phys. Rev. Lett. 35 1638–41   
[51] Moseev D. and Salewski M. 2019 Phys. Plasmas 26 020901   
[52] Hirvijoki E., Asunta O., Koskela T., Kurki-Suonio T., Miettunen J., Sipilä S., Snicker A. and Äkäslompolo S. 2014 Ascot: solving the kinetic equation of minority particle species in tokamak plasmas Comput. Phys. Commun. 185 1310–21   
[53] Schmidt B.S. et al 2023 4D and 5D phase-space tomography using slowing-down physics regularization Nucl. Fusion 63 076016   
[54] Bierwage A., Fitzgerald M., Lauber P., Salewski M., Kazakov Y. and Stancartancar Z.i.g.a. 2022 Representationˇ and modeling of charged particle distributions in tokamaks Comput. Phys. Commun. 275 108305   
[55] Pinches S.D. et al 2018 Progress in the ITER integrated modelling programme and the ITER scenario database IAEA Fusion Energy Conf. (Ahmedabad, India)   
[56] Fitzgerald M., Appel L.C. and Hole M.J. 2013 Efit tokamak equilibria with toroidal flow and anisotropic pressure using the two-temperature guiding-centre plasma Nucl. Fusion 53 113040   
[57] Qu Z.S., Fitzgerald M. and Hole M.J. 2014 Analysing the impact of anisotropy pressure on tokamak equilibria Plasma Phys. Control. Fusion 56 075007   
[58] Pereverzev G.V. and Yushmanov P.N. 2002 Astra auto mated system for transport analysis in a tokamak Max-Planck IPP Report vol 5/98   
[59] Polevoi A.R. et al 2019 Reassessment of steady state operation in ITER with NBI and EC heating and current drive 46th EPS Conf. on Plasma Physics   
[60] White R.B. 2006 The Theory of Toroidally Confined Plasmas: Revised 2nd edn (Published by Imperial College Press and Distributed by World Scientific Publishing Co.)   
[61] Porcelli F., Stankiewicz R., Kerner W. and Berk H.L. 1994 Solution of the drift-kinetic equation for global plasma modes and finite particle orbit widths Phys. Plasmas 1 470–80   
[62] Ohshima S. et al 2007 Zonal flow driven by energetic particle during magneto-hydro-dynamic burst in a toroidal plasma Plasma Phys. Control. Fusion 49 1945–52   
[63] Chen L. and Zonca F. 2012 Nonlinear excitations of zonal structures by toroidal Alfvén eigenmodes Phys. Rev. Lett. 109 145002   
[64] Chen L., Lin Z. and White R. 2000 Phys. Plasmas 7 3129–32   
[65] Zonca F., Chen L., Briguglio S., Fogaccia G., Milovanov A.V., Qiu Z., Vlad G. and Wang X. 2014 Energetic particles and

multi-scale dynamics in fusion plasmas Plasma Phys. Control. Fusion 57 014024   
[66] Liu P., Wei X., Lin Z., Heidbrink W.W., Brochard G., Choi G.J., Nicolau J.H. and Zhang W. 2024 Cross-scale interaction between microturbulence and meso-scale reversed shear Alfvén eigenmodes in DIII-D plasmas Nucl. Fusion 64 076007   
[67] Lütjens H., Bondeson A. and Sauter O. 1996 The chease code for toroidal MHD equilibria Comput. Phys. Commun. 97 219–60   
[68] Rosenbluth M.N. and Hinton F.L. 1996 Plasma rotation driven by alpha particles in a tokamak reactor Nucl. Fusion 36 55–67   
[69] Peeters A.G. 1998 Equations for the evolution of the radial electric field and poloidal rotation in toroidally symmetric geometry Phys. Plasmas 5 763–7   
[70] Xiao Y., Holod I., Wang Z., Lin Z. and Zhang T. 2015 Phys. Plasmas 22 022516   
[71] Fang K., Bao J. and Lin Z. 2019 Gyrokinetic simulations of nonlinear interactions between magnetic islands and microturbulence Plasma Sci. Technol. 21 115102   
[72] Valerio Falessi M., Chen L., Qiu Z. and Zonca F. 2023 Nonlinear equilibria and transport processes in burning plasmas New J. Phys. 25 123035   
[73] Valerio Falessi M. and Zonca F. 2019 Transport theory of phase space zonal structures Phys. Plasmas 26 022305   
[74] Cowley S. et al 1996 Phys. Plasmas 3 1848–52   
[75] Berk H.L., Breizman B.N., Candy J., Pekker M. and Petviashvili N.V. 1999 Spontaneous hole-clump pair creation Phys. Plasmas 6 3102–13   
[76] Guo Z. et al 2009 Phys. Rev. Lett. 103 055002   
[77] Teng S., Yifan W., Harada Y., Bortnik J., Zonca F., Chen L. and Tao X. 2023 Whistler-mode chorus waves at Mars Nat. Commun. 14 3142   
[78] Chen L. 1994 Theory of magnetohydrodynamic instabilities excited by energetic particles in tokamaks∗ Phys. Plasmas 1 1519–22   
[79] Zonca F. and Chen L. 2000 Destabilization of energetic particle modes by icrf induced fast minority ion tails on TFTR Proc. 6th IAEA TCM on Energetic Particles in Magnetic Confinement Systems, JAERI- Conf. 2000-004 p 52   
[80] Yu L.M. et al 2022 Experimental evidence of nonlinear avalanche dynamics of energetic particle modes Europhys. Lett. 138 54002   
[81] Zonca F., Chen L., Falessi M.V. and Qiu Z. 2023 On the nonlinear dynamics of fishbone and energetic particle modes Proc. 28th IAEA- Fusion Energy Conf. (FEC 2023)   
[82] White R.B., Goldston R.J., McGuire K., Boozer A.H., Monticello D.A. and Park W. 1983 Theory of mode-induced beam particle loss in tokamaks Phys. Fluids 26 2958–65   
[83] Biancalani A., Carlevaro N., Bottino A., Montani G. and Qiu Z. 2018 Nonlinear velocity redistribution caused by energetic-particle-driven geodesic acoustic modes, mapped with the beam-plasma system J. Plasma Phys. 84 725840602   
[84] Yang Y. et al 2017 Observation of internal transport barrier in ELMy H-mode plasmas on the EAST tokamak Plasma Phys. Control. Fusion 59 085003   
[85] Adam J.C., Tang W.M. and Rutherford P.H. 1976 Destabilization of the trapped-electron mode by magnetic curvature drift resonances Phys. Fluids 19 561–6   
[86] Wolf R.C. et al (the ASDEX Upgrade Team) 1999 Stationary advanced scenarios with internal transport barrier on ASDEX upgrade Plasma Phys. Control. Fusion 41 B93–B107   
[87] Zhang X. et al 2023 Investigation of key factors for ITB formation and maintenance in EAST high β discharges Phys. Lett. A 462 128646

[88] Wolf R.C. 2003 Plasma Phys. Control. Fusion 45 R1–R91   
[89] Lin Z. and Chen L. 2001 A fluid-kinetic hybrid electron model for electromagnetic simulations Phys. Plasmas 8 1447–50   
[90] Lütjens H. and Luciani J.-F. 2008 J. Comput. Phys. 227 6944–66   
[91] Ferraro N.M. and Jardin S.C. 2009 J. Comput. Phys. 228 7742–70   
[92] Liu C., Jardin S.C., Bao J., Gorelenkov N., Brennan D.P., Yang J. and Podesta M. 2022 Thermal ion kinetic effects and landau damping in fishbone modes J. Plasma Phys. 88 905880610

[93] Brizard A.J. and Hahm T.S. 2007 Foundations of nonlinear gyrokinetic theory Rev. Mod. Phys. 79 421–68   
[94] Li J. et al 2024 Effects of resonant magnetic perturbations on turbulence and flows in the edge of HL-2A plasmas Phys. Plasmas 31 042502   
[95] McClenaghan J., Lin Z., Holod I., Deng W. and Wang Z. 2014 Verification of gyrokinetic particle simulation of current-driven instability in fusion plasmas. I. Internal kink mode Phys. Plasmas 21 122519   
[96] Lin Z., Nishimura Y., Xiao Y., Holod I., Zhang W.L. and Chen L. 2007 Global gyrokinetic particle simulations with kinetic electrons Plasma Phys. Control. Fusion 49 B163–72