## Gyrokinetic and Kinetic-MHD Simulation Comparison with Diamagnetic Drift Effects for Internal Kink Mode and Fishbone

## Authors
Ziyu Wang$^1$, Chang Liu$^{1,\dagger}$, Jian Bao$^2$, Xishuo Wei$^3$, Guillaume Brochard$^4$, Haotian Chen$^1$, Meng Chit Ho$^1$, Yutian Ren$^1$, Ziheng Zhou$^1$, Jinhang Li$^1$,Yunfei Zhao$^1$,  Tieshuan Fan$^{1,5}$, Zhihong Lin$^3$, Baonian Wan$^{5,\dagger}$

$^1$ State Key Laboratory of Nuclear Physics and Technology, School of Physics, Peking University, Beijing 100871, China
$^2$ Institute of Physics, Chinese Academy of Sciences, Beijing 100190, China
$^3$ Department of Physics and Astronomy, University of California, Irvine, California 92697, USA
$^4$ Aix-Marseille University CNRS PIIM, UMR 7345, Marseille, France
$^5$ Institute of Plasma Physics, Chinese Academy of Sciences, Hefei 230031, China
$^\dagger$ Emails: changliu@pku.edu.cn, bnwan@ipp.ac.cn

## Abstract
Magnetohydrodynamic (MHD) modes affect plasma confinement, stability, and transport in tokamaks. They also interact nonlinearly with energetic particles (EPs). Understanding and controlling MHD modes is therefore key to achieving stable, high-performance plasma operation. The internal kink mode is a current-driven MHD instability. Depending on conditions, it can evolve into sawtooth oscillations or tearing modes. When the kink mode resonates with EPs, it excites the fishbone branch.

In experiments, the appearance of $m=1/n=1$ modes (kink or fishbone) often coincides with improved plasma confinement. A likely mechanism is that fishbone-driven zonal flows suppress turbulent transport, which helps form internal transport barriers (ITBs). These observations motivate theoretical and simulation studies of kink and fishbone modes for future devices such as BEST and CFEDR.

Accurate linear simulation of current-driven instabilities is a prerequisite for understanding their nonlinear behavior. Using the vorticity equations of M3D-C1-K and GTC as a common baseline, we derive drift-MHD correction terms and implement them in M3D-C1-K. We then perform systematic cross-code benchmarks for the DIII-D #141216 internal kink mode and a large-aspect-ratio circular case, combining kinetic-MHD hybrid (M3D-C1-K), gyrokinetic (GTC), and eigenvalue (MAS) simulations.

**Keywords:** Drift-MHD; Kinetic-MHD Hybrid Simulation; Gyrokinetic Simulation; Internal Kink Mode


## 1. Introduction

#### 1.1 Internal Kink Mode and Fishbone in Hybrid Scenarios

The hybrid advanced scenario aims for high-beta, high confinement, steady-state operation by controlling current and pressure profiles. It is a leading candidate for ITER and future reactors. Its defining feature is weak magnetic shear with a flat central safety factor near unity, which helps form an internal transport barrier (ITB) [1-5]. MHD instabilities localized in the core, such as the internal kink and fishbone, can prevent the central safety factor from dropping further, thereby sustaining improved core confinement [1] and enabling fully non-inductive steady-state operation [6].

The internal kink and fishbone are closely related. Both strongly interact with equilibrium profiles and play an important role in the hybrid scenario: they are potential threats that must be controlled, but under certain conditions they can promote high-performance confinement, including ITB formation. Understanding and controlling them is therefore important for hybrid scenario operation.

Experiments and simulations show that fishbone activity can generate shear flows and zonal flows, which suppress core turbulence and improve confinement [Matsumoto POP 2003, Matsumoto 1999 JPF, Brochard PRL 24, XuehaoMa PRL 26]. Together with long-lived modes, fishbone activity helps maintain a flat or weakly sheared central $q$-profile throughout the ITB phase, which is important for sustaining a steady-state ITB [7, WeiDeng22POP, Liu_2020, Wanling Ge 2023, Zhaoyang Liu 2023].

Conversely, this profile, together with plasma rotation and flows, strongly affects the stability, nonlinear saturation, and structural evolution of internal kink and fishbone modes [2006 POP Kinetic stability, Z. Li 2015, Weikang Cai 2026, Weichao Xie PRE 2022, Wahlberg 2000, Kerner 1980, BoHu 2006, XueBai NF 2024].

Experimental observations reveal that the internal kink mode and fishbone undergo coupled nonlinear feedback with the ITB in three stages: triggering, feedback suppression, and profile sustenance.
In JET discharges with low central magnetic shear, the internal kink mode near the $q=2$ or $q=3$ surface triggers the ITB through mode coupling, likely by enhancing the local $E \times B$ shearing rate.
In high-$\beta_N$ EAST discharges, the nonlinear fishbone redistributes fast ions radially, which triggers a localized radial electric field and a strong $E \times B$ zonal flow near $q=1$. This suppresses turbulent transport and helps form the ITB [1-3]. The ITB formation itself depends less directly on the fishbone; it relies mainly on the flat central $q$-profile and sufficient electron heating [4]. The steep local pressure gradient from the ITB drives an off-axis bootstrap current. This broadens the fast ion distribution and reduces the free energy driving the fishbone, so the fishbone spontaneously quenches after the ITB fully develops [1, 2].
Recent experiments show that at low toroidal field ($B_t \sim 1.6$ T) with strong NBI, large toroidal rotation can directly supply the $E \times B$ shear needed to suppress turbulence. The ITB then appears before the fishbone [5, 6]. In this regime, the fishbone acts as a "maintainer": by suppressing central current peaking, it clamps the core safety factor near $q \sim 1$, providing the magnetic topology for long-term ITB sustainment [4-6].

#### 1.2 Key Physical Effects and Open Challenges in Theory and Simulation

As tokamak parameters improve, internal kink and fishbone studies must go beyond ideal MHD singular layer theory to include multiscale kinetic effects, two-fluid effects, and turbulence coupling. In the singular layer, finite Larmor radius (FLR) and ion temperature gradient ($\nabla T_i$) broaden the layer and weaken diamagnetic stabilization, so the linear growth rate exceeds fluid predictions [Pegoraro et al., 1986, 1989]. The finite parallel electric field from two-fluid effects can also break the FLR-corrected MHD stability boundary, adding a destabilizing drive [Zheng & Tessarotto, 1994].

For future reactors like ITER, energetic $\alpha$-particles further complicate mode stability. Kinetic energy principle analysis shows that kinetic effects strongly influence mode inertia and perturbed potential energy: ion Landau damping can suppress the low-frequency MHD branch, while the high-frequency fishbone branch is destabilized as the fast-ion beta fraction and $q=1$ radius increase [Bo-Hu et al., 2006]. Connor et al. combined gyrokinetic ions with semi-collisional electrons to map the boundary between the kink and tearing regimes, providing a physical picture for the "fishbone-triggered sawtooth crash" [Cowley et al., 1986; Connor et al., 2012].

Despite mature linear and quasi-linear theories, a key challenge remains: self-consistently treating linear excitation, nonlinear saturation, phase-space zonal structure (PSZS) evolution, and long-term coupling with energetic particles and turbulence in low-$n$ MHD simulations. The nonlinear gyrokinetic vorticity equation of L. Chen et al. provides a theoretical foundation unifying nonlinear polarization, Maxwell stress, and Reynolds stress [Chen, 2016]. Extending this framework to low-$n$ MHD modes and their zonal flow coupling in 3D toroidal geometry is still an open problem. Key questions include: how zonal flows ($m/n=0/0$ mode) are generated, how they affect nonlinear saturation and phase-space evolution of internal kink and fishbone modes, and how they shape the resulting nonlinear transport and confinement of energetic particles. These coupled processes require high-fidelity numerical simulations. 

#### 1.3 Why Compare Kinetic-MHD and Gyrokinetic Models

Systematic cross-code benchmarks among kinetic-MHD hybrid (M3D-C1-K), global gyrokinetic (GTC), and eigenvalue (MAS) simulations are therefore needed. These benchmarks can identify numerical discrepancies and help build a predictive capability for core MHD behavior in ITER and future reactors.
Previous work by Brochard (2022) and Antlitz (2026) compared ideal MHD internal kink simulations across codes. They focused on macroscopic results but did not examine the underlying physical models in detail. To identify the physics differences between these frameworks, we derive the vorticity equations: from the linear electromagnetic gyrokinetic equations for GTC, and from the fluid MHD momentum equations for M3D-C1-K.
We find that during the linear growth phase, M3D-C1-K lacks the diamagnetic drift effects that come from finite Larmor radius terms in the gyrokinetic vorticity equation. We have therefore implemented drift-MHD corrections in M3D-C1-K, and we carry out systematic validation studies for the internal kink mode and fishbone.

#### 1.4 Paper Structure

Section 2 introduces the simulation codes and their physical models: GTC, M3D-C1-K, and MAS (Sec. 2.1). Section 2.2 compares these models in the linear phase and presents the drift-MHD corrections we implemented in M3D-C1-K. Section 3 applies the corrected codes to $m=1/n=1$ mode benchmarks for the DIII-D #141216 equilibrium and a large-aspect-ratio circular case. Section 4 gives conclusions and ongoing work.

# 2. Simulation Model Comparison

## 2.1 Simulation Model

### 2.1.1 GTC

The Gyrokinetic Toroidal Code (GTC) is a global, first-principles particle-in-cell (PIC) code that solves the nonlinear gyrokinetic Vlasov-Maxwell system in five-dimensional gyrocenter phase space for multiple particle species (Wei et al., *Phys. Plasmas* 33, 043901, 2026; Lin et al., *Science* 281, 1835, 1998). GTC employs both $\delta f$ and full-$f$ methods and operates in general toroidal geometry using Boozer coordinates with a global field-aligned mesh (Xiao et al., *Phys. Plasmas* 22, 022516, 2015). The code has been originally developed for microturbulence studies, subsequently extended to mesoscale Alfvén eigenmodes (Zhang et al., *Phys. Rev. Lett.* 109, 025001, 2012; Zhang et al., *Nucl. Fusion* 53, 123014, 2013,RSAE), and more recently validated for macroscopic kinetic-MHD instabilities including internal kink, tearing, and fishbone modes (McClenaghan et al., *Phys. Plasmas* 21, 122519, 2014; Brochard et al., *Nucl. Fusion* 62, 036021, 2022; Brochard et al., PRL 2024,*Nucl. Fusion* 65, 016052, 2025).

**Nonlinear gyrokinetic formulation.**

The distribution function $f_s(\mathbf{R}, v_\parallel, \mu, t)$ for each species $s$ evolves in five-dimensional gyrocenter phase space according to the nonlinear gyrokinetic Vlasov equation (Brizard & Hahm, *Rev. Mod. Phys.* 79, 421, 2007):

$$
L f_s \equiv \left(\frac{\partial}{\partial t} + \dot{\mathbf{R}} \cdot \nabla + \dot{v}_\parallel \frac{\partial}{\partial v_\parallel}\right) f_s(\mathbf{R}, \mu, v_\parallel) = 0. \tag{GTC.1}
$$

Here $\mathbf{R}$ is the gyrocenter position, $v_\parallel$ the parallel velocity, and $\mu$ the magnetic moment (an adiabatic invariant). The gyrocenter equations of motion, in the parallel-symplectic representation of modern gyrokinetic theory (Brizard & Hahm, *Rev. Mod. Phys.* 79, 421, 2007), are:

$$
\dot{\mathbf{R}} = v_\parallel \frac{\mathbf{B}^*}{B_\parallel^*} + \mathbf{v}_E + \mathbf{v}_g + \mathbf{v}_{b\parallel}, \tag{GTC.2}
$$

$$
\dot{v}_\parallel = - \frac{1}{m_s} \frac{\mathbf{B}^*}{B_\parallel^*} \cdot \left(\mu \nabla B_0 + Z_s \nabla \langle \phi \rangle - Z_s \nabla \langle \delta\mathbf{A}_\perp \cdot \mathbf{v}_\perp \rangle\right) - \frac{Z_s}{m_s} \frac{\partial \langle \delta A_\parallel \rangle}{\partial t}. \tag{GTC.3}
$$

The modified magnetic field $\mathbf{B}^* = \mathbf{B}_0^* + \delta\mathbf{B}_\perp$ incorporates the equilibrium field plus the FLR correction from the parallel velocity, where $\mathbf{B}_0^* = \mathbf{B}_0 + (m_s v_\parallel / Z_s) \nabla \times \mathbf{b}_0$, $B_\parallel^* = \mathbf{B}_0^* \cdot \mathbf{b}_0$, and $\mathbf{b}_0 = \mathbf{B}_0 / B_0$ is the unit vector along the equilibrium magnetic field. The three guiding-center drift velocities are:

$$
\mathbf{v}_E = \frac{\mathbf{b}_0 \times \nabla \langle \phi \rangle}{B_\parallel^*}, \quad
\mathbf{v}_g = \frac{\mu}{Z_s B_\parallel^*} \mathbf{b}_0 \times \nabla B_0, \quad
\mathbf{v}_{b\parallel} = - \frac{\mathbf{b}_0 \times \nabla \langle \delta\mathbf{A}_\perp \cdot \mathbf{v}_\perp \rangle}{B_\parallel^*}, \tag{GTC.4}
$$

representing respectively the $E \times B$ drift, the grad-B drift, and the drift arising from the compressional magnetic perturbation $\delta B_\parallel$. The curvature drift is embedded in the first term of Eq. (GTC.2) through the $\mathbf{B}^*$ field. The operator $\langle \cdots \rangle$ denotes gyro-averaging, which for an arbitrary field $a$ reads $\langle a \rangle(\mathbf{R}) = \frac{1}{2\pi} \oint d\zeta \int d\mathbf{x} \, a(\mathbf{x}) \, \delta(\mathbf{x} - \mathbf{R} - \boldsymbol{\rho})$, where $\boldsymbol{\rho} = m_s \mathbf{b}_0 \times \mathbf{v} / (Z_s B_0)$ is the gyroradius vector and $\zeta$ is the gyrophase angle. The perturbed mirror potential///////////// felt by the gyrocenter, $\langle \delta\mathbf{A}_\perp \cdot \mathbf{v}_\perp \rangle$, is computed directly from $\delta B_\parallel$ through a surface integral/////// over the gyro-orbit (Dong et al., *Phys. Plasmas* 24, 081205, 2017; Wei et al., *Phys. Plasmas* 33, 043901, 2026).

GTC utilizes the perturbative $\delta f$ scheme (Dimits & Lee, *J. Comput. Phys.* 107, 309, 1993), in which the total distribution is decomposed as $f_s = f_{0s} + \delta f_s$. The equilibrium distribution $f_{0s}$ satisfies the unperturbed Vlasov equation $L_0 f_{0s} = 0$, where $L_0$ contains only equilibrium fields. For thermal ions and electrons, $f_{0s}$ is typically taken as a local shifted Maxwellian. For energetic particles (EPs), a more realistic anisotropic slowing-down distribution is employed (Brochard et al., *Nucl. Fusion* 65, 016052, 2025):

$$
f_{0,EP} = c \frac{n_{0,EP} H(v_0 - v)}{v^3 + v_c^3} \exp\left[-\left(\frac{\Lambda - \Lambda_0}{\Delta\Lambda}\right)^2\right], \tag{GTC.5}
$$

where $v_c$ is the critical velocity, $v_0$ the birth velocity, $\Lambda = \mu B_a / E$ the pitch angle, $\Lambda_0$ and $\Delta\Lambda$ the peak and width of the pitch-angle distribution, and $H$ the Heaviside step function.

Defining the particle weight $w_s = \delta f_s / f_s$, the weight evolution equation derived from the nonlinear gyrokinetic Vlasov equation reads (Wei et al., *Phys. Plasmas* 33, 043901, 2026; Brochard et al., *Nucl. Fusion* 65, 016052, 2025):

$$
\begin{aligned}
\frac{d w_s}{d t} &= (1 - w_s) \times \left\{ - \left[ v_\parallel \frac{\delta\mathbf{B}_\perp}{B_\parallel^*} + \frac{\mathbf{b}_0 \times \nabla \left(\langle \phi \rangle_{pt} + \frac{\mu}{Z_s} \langle\langle \delta B_\parallel \rangle\rangle\right)}{B_\parallel^*} \right] \cdot \frac{\nabla F_{0s}|_{v_\perp}}{F_{0s}} \right. \\
&\quad \left. + \frac{1}{m_s} \left[ \frac{\mu \delta\mathbf{B}_\perp \cdot \nabla B_0}{B_\parallel^*} + \frac{\mathbf{B}^*}{B_\parallel^*} \cdot \nabla \left(Z_s \langle \phi \rangle_{pt} + \mu \langle\langle \delta B_\parallel \rangle\rangle\right) + Z_s \frac{\partial \langle \delta A_\parallel \rangle}{\partial t} \right] \frac{\partial F_{0s}}{\partial v_\parallel} \frac{1}{F_{0s}} \right\}. \tag{GTC.6}
\end{aligned}
$$

Here $\langle \phi \rangle_{pt} = \langle \phi \rangle - \langle \mathbf{v}_\perp \cdot \delta\mathbf{A}_\perp \rangle$ is the perturbed effective potential, and $\langle\langle \cdot \rangle\rangle$ denotes the double gyro-averaging operator. The full form of Eq. (GTC.6) including nonlinear ponderomotive contributions//////////, equilibrium flow shear, and FLR corrections can be found in Eqs. (A.7) and (B.9) of Brochard et al. (*Nucl. Fusion* 65, 016052, 2025) and Eqs. (6)-(8) of Wei et al. (*Phys. Plasmas* 33, 043901, 2026).

**Field equations.** The electromagnetic fields are obtained from the gyrokinetic Poisson equation and Ampère's law. The gyrokinetic Poisson equation (quasi-neutrality condition) in the long-wavelength limit $k_\perp \rho_e \ll 1$ is (Wei et al., *Phys. Plasmas* 33, 043901, 2026):

$$
\sum_{s \neq e} \frac{Z_s^2 n_s}{T_s} (\delta\phi - \delta\tilde{\phi}_s) - \frac{1}{B_0} \left(\sum_{s \neq e} Z_s n_{s0} \{\delta B_\parallel\}_s - e n_0 \{\delta B_\parallel\}_e\right) = \sum_{s \neq e} Z_s \delta\bar{n}_s - e \delta n_e, \tag{GTC.7}
$$

where $\delta\tilde{\phi}_s$ is the double gyro-averaged potential and $\{\delta B_\parallel\}_s$ its magnetic analog///////. The perpendicular Ampère's law determines $\delta B_\parallel$, which maintains perpendicular force balance in finite-$\beta$ plasmas (Dong et al., *Phys. Plasmas* 24, 081205, 2017). In the low-$\beta$ decoupled limit, the $\delta B_\parallel$ equation simplifies to:

$$
\frac{\delta B_\parallel}{B_0} = - \frac{\beta_e}{2 + \beta_e + 2\sum_{s\neq e}\beta_s} \left[ \frac{3}{2} \nabla_\perp^2 \delta\phi \sum_{s\neq e} \frac{\beta_s}{\beta_e} \frac{Z_s}{T_s} \rho_s^2 + \frac{1}{P_{\perp 0 e}} \left(\delta n_e^{(0)} T_e + n_{0e} \frac{\partial T_e}{\partial\psi} \delta\psi + \delta P_{\perp e}^{na} + \sum_{s\neq e} \delta P_{\perp s}\right) \right]. \tag{GTC.8}
$$

The parallel Ampère's law gives:

$$
\nabla_\perp^2 \delta A_\parallel = -\mu_0 \sum_s Z_s n_{0s} \delta u_{\parallel,s}. \tag{GTC.9}
$$

These equations, together with the Vlasov equation (GTC.1) and the weight equation (GTC.6), constitute the closed nonlinear gyrokinetic system solved by GTC. The numerical implementation uses Boozer coordinates $(\psi, \theta, \zeta)$ constructed from EFIT equilibria, with the equations of motion expressed in scalar form through the chain rule $\dot{\alpha} = \dot{\mathbf{R}} \cdot \nabla\alpha$ for $\alpha = (\psi, \theta, \zeta)$, as detailed in Appendix A of Wei et al. (*Phys. Plasmas* 33, 043901, 2026).

**Fluid-kinetic hybrid electron model.**

Directly solving the electron drift-kinetic equation (DKE) with a PIC $\delta f$ scheme is numerically challenging because of the small electron-to-ion mass ratio. This demands resolution of the short collisionless skin depth and introduces the well-known "cancellation problem" in electromagnetic simulations (Chen & Parker, *Phys. Plasmas* 8, 2095, 2001). GTC overcomes these difficulties with a fluid-kinetic hybrid electron formulation (Deng et al., *Nucl. Fusion* 52, 023005, 2012; Holod et al., *Phys. Plasmas* 16, 122307, 2009; Wei et al., *Phys. Plasmas* 33, 043901, 2026). It separates the electron response into an analytic fluid part and a non-analytic kinetic part: $\delta f_e = \delta f_e^{ad} + \delta h_e$.

The fluid component $\delta f_e^{ad}$ captures the adiabatic electron response, the equilibrium parallel current $J_{\parallel 0}$ (essential for current-driven kink and tearing modes), and the non-resonant parts of kinetic shear Alfvén wave and drift wave physics. The kinetic residue $\delta h_e$ is evolved via the DKE only when electron wave-particle resonances become important. In the conservative scheme (Bao et al., *Nucl. Fusion* 62, 066011, 2022; Liu et al., *Phys. Plasmas* 23, 022502, 2016), the analytic density is taken as the total non-zonal density, which guarantees exact preservation of the collisionless tearing parity.

For the low-frequency fishbone and kink instabilities studied in this work, the adiabatic electron response is employed; the effects of the kinetic electron response will be investigated in future work. In this limit, the effective potential $\phi_{\text{eff}}$ that governs $E_\parallel = -\mathbf{b}_0 \cdot \nabla \phi_{\text{eff}}$ follows from the adiabatic electron distribution (Brochard et al., *Nucl. Fusion* 65, 016052, 2025; Wei et al., *Phys. Plasmas* 33, 043901, 2026):

$$
\delta f_e^{ad} = \frac{e \phi_{\text{eff}}}{T_e} f_{0e} - \frac{\mu}{T_e} \delta B_\parallel f_{0e} + \left.\frac{\partial f_{0e}}{\partial \psi_0}\right|_{v_\perp} \delta\psi + \frac{\partial f_{0e}}{\partial \alpha_0} \delta\alpha - \frac{e}{T_e} \frac{\partial \phi_{eq}}{\partial \psi_0} f_{0e} \delta\psi, \tag{GTC.10}
$$

where $\delta\psi$ is the perturbed poloidal flux and $\delta\alpha$ the perturbed Clebsch angle, evolving via $\partial_t \delta\psi = -\partial_{\alpha_0} \phi_{\text{ind}}$ and $\partial_t \delta\alpha = \partial_{\psi_0} \phi_{\text{ind}}$, with $\phi_{\text{ind}} = \phi_{\text{eff}} - \delta\phi_{nz}$. Integrating Eq. (GTC.10) over velocity space yields the key relation:

$$
\frac{e \phi_{\text{eff}}}{T_e} = \frac{\delta n_e}{n_{0e}} + \frac{\delta B_\parallel}{B_0} - \frac{\partial \ln n_{0e}}{\partial \psi_0} \delta\psi - \frac{\partial \ln n_{0e}}{\partial \alpha_0} \delta\alpha + \frac{e}{T_e} \frac{\partial \phi_{eq}}{\partial \psi_0} \delta\psi. \tag{GTC.11}
$$

The electron continuity equation, obtained by integrating the DKE over velocity space, closes the fluid system////////// (Deng et al., *Nucl. Fusion* 52, 023005, 2012; Wei et al., *Phys. Plasmas* 33, 043901, 2026):

$$
\begin{aligned}
\frac{\partial \delta n_e}{\partial t} &+ \mathbf{B}_0 \cdot \nabla\left(\frac{n_{0e} \delta u_{\parallel e}}{B_0}\right) + B_0 \mathbf{v}_E \cdot \nabla\left(\frac{n_{0e}}{B_0}\right) - n_{0e} (\mathbf{v}_{*e} + \mathbf{v}_E) \cdot \frac{\nabla B_0}{B_0} \\
&+ \delta\mathbf{B}_\perp \cdot \nabla\left(\frac{n_{0e} u_{\parallel 0 e}}{B_0}\right) - \frac{\nabla\times\mathbf{B}_0}{e B_0^2} \cdot \left(\nabla \delta P_{\parallel e} + \frac{(\delta P_{\perp e} - \delta P_{\parallel e}) \nabla B_0}{B_0} - n_{0e} e \nabla \delta\phi\right) \\
&+ \delta\mathbf{B}_\perp \cdot \nabla\left(\frac{n_{0e} \delta u_{\parallel e}}{B_0}\right) + B_0 \mathbf{v}_E \cdot \nabla\left(\frac{\delta n_e}{B_0}\right) + \frac{\delta n_e}{B_0^2} (\mathbf{b}_0 \times \nabla B_0 + \nabla \times \mathbf{B}_0) \cdot \nabla\delta\phi \\
&- \frac{\mathbf{b}_0 \times \nabla\delta B_\parallel}{e} \cdot \nabla\left(\frac{P_{\perp 0 e} + \delta P_{\perp e}}{B_0^2}\right) - \frac{\nabla\times\mathbf{b}_0 \cdot \nabla\delta B_\parallel}{e B_0^2} (P_{\perp 0 e} + \delta P_{\perp e}) = 0, \tag{GTC.12}
\end{aligned}
$$

where the electron parallel flow $\delta u_{\parallel e}$ is obtained from Ampère's law (GTC.9), the electron diamagnetic flow is $\mathbf{v}_{*e} = \mathbf{b}_0 \times \nabla(\delta P_{\parallel e} + \delta P_{\perp e}) / (n_{0e} m_e \Omega_e)$, and $u_{\parallel 0 e} = -\nabla \times \mathbf{B}_0 / (e \mu_0) + \sum_{s\neq e} Z_s n_{0s} u_{\parallel 0 s} / e$ is the equilibrium electron parallel flow that carries the equilibrium current. The adiabatic perturbed pressures appearing in Eq. (GTC.12) are computed from Eq. (GTC.10) as:

$$
\delta P_{\perp e}^{ad} = e n_{0e} \phi_{\text{eff}} + \frac{\partial P_{\perp 0 e}}{\partial \psi_0} \delta\psi + \frac{\partial P_{\perp 0 e}}{\partial \alpha_0} \delta\alpha - 2\frac{\delta B_\parallel}{B_0} P_{\perp 0 e} - n_{0e} e \frac{\partial \phi_{eq}}{\partial \psi} \delta\psi, \tag{GTC.13}
$$

$$
\delta P_{\parallel e}^{ad} = e n_{0e} \phi_{\text{eff}} + \frac{\partial P_{\parallel 0 e}}{\partial \psi_0} \delta\psi + \frac{\partial P_{\parallel 0 e}}{\partial \alpha_0} \delta\alpha - \frac{\delta B_\parallel}{B_0} P_{\parallel 0 e} - n_{0e} e \frac{\partial \phi_{eq}}{\partial \psi} \delta\psi. \tag{GTC.14}
$$

Equations (GTC.7)–(GTC.14) together with the ion Vlasov equation constitute the fluid-kinetic hybrid electron model, which captures ideal and resistive MHD, kinetic shear Alfvén waves, ion acoustic waves, and drift waves even without evolving the electron kinetic response $\delta h_e$.

**Two-fluid model.**

In the long-wavelength limit where ion kinetic effects (FLR, wave-particle resonances) are not essential, as is the case for ideal MHD modes, the ion gyrokinetic Vlasov equation can be replaced by fluid moment equations from velocity-space integration. This gives a computationally efficient two-fluid model that retains essential two-fluid physics while reducing particle noise (Wei et al., *Phys. Plasmas* 33, 043901, 2026).

The ion continuity and parallel momentum equations, integrated directly from the ion Vlasov equation in the long-wavelength limit with low ion temperature ($u_{\parallel 0 i} = 0$, $\delta u_{\parallel i} \ll \delta u_{\parallel e}$), are:

$$
\frac{\partial \delta n_i}{\partial t} + \nabla \cdot \left[ (n_{0i} + \delta n_i) \mathbf{v}_E + n_{0i} \delta u_{\parallel i} \frac{\mathbf{B}_0 + \delta\mathbf{B}_\perp}{B_0} \right] = 0, \tag{GTC.15}
$$

$$
n_{0i} \frac{\partial \delta u_{\parallel i}}{\partial t} + \nabla \cdot (n_{0i} \delta u_{\parallel i} \mathbf{v}_E) + \frac{Z_i}{m_i} n_{0i} \mathbf{b}_0 \cdot \nabla \phi_{\text{eff}} = 0. \tag{GTC.16}
$$

In this model, $\phi_{\text{eff}}$ is finite (i.e., $E_\parallel \neq 0$), the ion equilibrium flow is neglected, and the electron equilibrium parallel flow is set from Ampère's law as $u_{\parallel 0 e} = -J_{\parallel 0} / (e n_{0e})$. The $\delta B_\parallel$ is dynamically evaluated//////////// through the perpendicular Ampère's law (GTC.8), unlike the single-fluid model where it is algebraically/////////// determined from perpendicular force balance. The finite parallel electric field introduces parallel compressibility///////////, whose stabilizing contribution to the potential energy can offset the interchange drive from unfavorable curvature, thereby reducing the growth rates of pressure-driven instabilities compared to single-fluid ideal MHD.

**Single-fluid model.**

For ideal MHD modes, a further simplification to a single-fluid model is possible by combining the ion and electron continuity equations and enforcing the ideal MHD constraint $E_\parallel = 0$ (i.e., $\phi_{\text{eff}} = 0$ everywhere)////////////. In this limit, GTC recovers the linear ideal MHD dispersion relation (Deng et al., *Nucl. Fusion* 52, 023005, 2012):

$$
0 = \frac{\omega^2}{v_A^2} \nabla_\perp^2 \delta\phi + i \mathbf{B}_0 \cdot \nabla\left(\frac{\nabla_\perp^2 (k_\parallel \phi)}{B_0}\right) + i \mathbf{b}_0 \times \nabla(k_\parallel \phi) \cdot \nabla\left(\frac{\mu_0 J_{\parallel 0}}{B_0}\right) - i\omega \mu_0 \frac{2\mathbf{b}_0 \times \boldsymbol{\kappa}}{B_0} \cdot \nabla \delta P. \tag{GTC.17}
$$

The four terms in Eq. (GTC.17) represent respectively: (i) the inertial (polarization current) term, (ii) the field-line bending term responsible for the shear Alfvén wave, (iii) the kink drive term proportional to the equilibrium current gradient, and (iv) the pressure-gradient drive (interchange/ballooning) term. The single-fluid model uses a simplified pressure closure, with the perpendicular and parallel perturbed pressures given by:

$$
\delta P_\perp = -2\frac{\delta B_\parallel}{B_0} P_{\perp 0} + \frac{\partial P_{\perp 0}}{\partial \psi_0} \delta\psi + \frac{\partial P_{\perp 0}}{\partial \alpha_0} \delta\alpha, \quad
\delta P_\parallel = -\frac{\delta B_\parallel}{B_0} P_{\parallel 0} + \frac{\partial P_{\parallel 0}}{\partial \psi_0} \delta\psi + \frac{\partial P_{\parallel 0}}{\partial \alpha_0} \delta\alpha, \tag{GTC.18}
$$

where $\delta B_\parallel / B_0 = -(\beta_e/2) \delta P / P_0$ is determined from perpendicular force balance. The single-fluid model also employs the electrostatic Poisson equation $(c^2 / v_A^2) \nabla_\perp^2 \phi = e \delta n / \epsilon_0$, the ideal Ohm's law $\partial_t A_\parallel = -\mathbf{b}_0 \cdot \nabla \phi$, and the parallel Ampère's law $\delta u_\parallel = (1 / \mu_0 e n_0) \nabla_\perp^2 A_\parallel$.

An important requirement for accurate GTC simulation of current-driven kink modes is the precise calculation of the equilibrium parallel current $J_{\parallel 0}$. In Boozer coordinates, the curl of the equilibrium magnetic field contains a radial covariant component $\delta(\psi,\theta)$ that introduces poloidal variation of the equilibrium current (Brochard et al., *Nucl. Fusion* 62, 036021, 2022):

$$
\nabla \times \mathbf{B}_0 = \frac{\partial g}{\partial \psi} \nabla\psi \times \nabla\zeta + \left(\frac{\partial I}{\partial \psi} - \frac{\partial \delta}{\partial \theta}\right) \nabla\psi \times \nabla\theta. \tag{GTC.19}
$$

The $\delta$ term, often neglected in earlier work, provides the toroidal correction needed for self-consistency between pressure and current drives. Suppressing this poloidal variation increases the internal kink growth rate by about a factor of 4//////////// (Brochard et al., *Nucl. Fusion* 62, 036021, 2022; Wei et al., *Phys. Plasmas* 33, 043901, 2026).

The compressional magnetic perturbation $\delta B_\parallel$ is also important. Although historically neglected in kink mode simulations at low $\beta$, $\delta B_\parallel$ destabilizes the internal kink by canceling the stabilizing "drift-reversal" effect of guiding-center grad-B drifts associated with the perpendicular diamagnetic current (Dong et al., *Phys. Plasmas* 24, 081205, 2017; Brochard et al., *Nucl. Fusion* 62, 036021, 2022). In GTC, $\delta B_\parallel$ is either solved self-consistently via the perpendicular Ampère's law (GTC.8) or, in the single-fluid limit, imposed implicitly by replacing $\nabla B_0 / B_0$ with the magnetic curvature $\boldsymbol{\kappa}$ in the particle drift (Antlitz et al., *Phys. Plasmas* 33, 042101, 2026). When $\delta B_\parallel$ is suppressed, the internal kink mode can be fully stabilized even at experimentally relevant $\beta$.

**Summary.** GTC is a global nonlinear gyrokinetic PIC code that solves the Vlasov-Maxwell system. It retains detailed microscopic physics: FLR effects, finite $\delta E_\parallel$, compressional $\delta B_\parallel$, wave-particle resonances (Landau damping, precession resonance), and self-generated zonal flows. The fluid-kinetic hybrid electron model handles the multiscale challenge of coupled electron-ion dynamics while preserving the equilibrium current drive needed for MHD modes. GTC provides three levels of physics: nonlinear gyrokinetic, two-fluid, and single-fluid. By comparing results across these levels, one can isolate which physics is responsible for a given effect. The fluid models are computationally cheap and allow fast parameter scans.

### 2.1.2 M3D-C1-K

M3D-C1-K [17, 35, 36, 44, 45] is a kinetic-MHD hybrid code for studying the interaction between MHD activity and energetic particle kinetic effects. It builds on the finite-element MHD code M3D-C1, which solves extended-MHD equations with high-order finite elements on an unstructured Cartesian mesh [35, 36]. The kinetic module treats both thermal and fast ions as PIC markers, while electrons are a massless fluid. A no-slip boundary condition is used for the MHD velocity at the edge and a Dirichlet condition for the magnetic field; no boundary condition is needed at the magnetic axis because of the Cartesian coordinate system.

**MHD equations with kinetic coupling.** The bulk plasma is governed by the extended-MHD equations with kinetic contributions from the ion pressure tensor. The perpendicular momentum equation is

$$
\rho \left[ \frac{\partial \mathbf{v}_{\perp}}{\partial t} + (\mathbf{v}_{\perp} + \mathbf{v}_{\parallel} \mathbf{b}) \cdot \nabla \mathbf{v}_{\perp} \right] = \mathbf{J} \times \mathbf{B} - \nabla_{\perp} p_{e} - \nabla_{\perp} \cdot \left[ P_{i \parallel} \mathbf{b b} + P_{i \perp} (\mathbf{I} - \mathbf{b b}) \right] - \nabla_{\perp} \cdot \left[ P_{f \parallel} \mathbf{b b} + P_{f \perp} (\mathbf{I} - \mathbf{b b}) \right] + \nu \nabla^{2} \mathbf{v}_{\perp}, \tag{2.5}
$$

where $\rho$ is the total ion mass density, $\mathbf{v}_{\parallel}$ and $\mathbf{v}_{\perp}$ the MHD velocity components, $\mathbf{J} = \mu_0^{-1} \nabla \times \mathbf{B}$ the plasma current density, and $\nu$ and $\eta$ the viscosity and resistivity coefficients. The subscripts $i$ and $f$ denote thermal and fast ions. The electromagnetic fields are advanced via Faraday's law $\partial_t \mathbf{B} = -\nabla \times \mathbf{E}$ and the resistive Ohm's law $\mathbf{E} = -\mathbf{v}_{\perp} \times \mathbf{B} + \eta \mathbf{J}$. The electron pressure $p_e = n_e T_e$ is evolved with

$$
\frac{\partial T_{e}}{\partial t} + (\mathbf{v}_{\perp} + \mathbf{v}_{\parallel} \mathbf{b}) \cdot \nabla T_{e} = -(\gamma_e - 1) T_{e} \nabla \cdot (\mathbf{v}_{\perp} + \mathbf{v}_{\parallel} \mathbf{b}) + \nabla \cdot \left[ \kappa_{\perp} \mathbf{I} + \kappa_{\parallel} \mathbf{b b} \right] \cdot \nabla T_{e}, \tag{2.6}
$$

with electron specific heat ratio $\gamma_e$ and parallel/perpendicular heat transport coefficients $\kappa_{\parallel}$, $\kappa_{\perp}$.

**Kinetic particle module.** Both thermal and fast ions are advanced as PIC markers. The code supports two integration methods for the particle orbits: a standard fourth-order Runge–Kutta (RK4) integration of the guiding-center equations, and a slow-manifold Boris algorithm [68] applied to the classical Pauli particle equations. In the Boris scheme, the mirror force $-\mu \nabla B$ is treated as an effective electric force $\mathbf{E}^{\dagger} = \mathbf{E} - \mu \nabla B$, and the particles are pushed via

$$
\frac{\mathbf{X}_l - \mathbf{X}_{l-1}}{\Delta t} = \mathbf{V}_{l-1/2}, \qquad
\frac{m}{q} \frac{\mathbf{V}_{l+1/2} - \mathbf{V}_{l-1/2}}{\Delta t} = \mathbf{E}^{\dagger}(\mathbf{X}_l) + \frac{\mathbf{V}_{l+1/2} + \mathbf{V}_{l-1/2}}{2} \times \mathbf{B}(\mathbf{X}_l). \tag{2.7}
$$

The Boris algorithm preserves toroidal angular momentum $P_{\phi} = q \psi + m V_{\parallel} R B_{\phi} / B$ and kinetic energy $\mathcal{E} = m V^2 / 2 + \mu B$ over long simulation times, whereas RK4 accumulates secular drift errors that cause particles to deviate from their drift surfaces, which is an important consideration for high-energy particles [44]. The Boris pusher also avoids the evaluation of second-order spatial derivatives of the polynomial basis functions needed for the magnetic curvature term in the guiding-center formulation, yielding a speedup in field evaluation on GPUs. The guiding-center equations of motion, used for RK4 integration and for initializing the Boris scheme, are

$$
\frac{d \mathbf{X}}{d t} = \frac{1}{B^{\star}} \left[ V_{\parallel} \mathbf{B}^{\star} - \mathbf{b} \times \left( \mathbf{E}^{\star} - \frac{\mu}{q} \nabla B \right) \right], \qquad m \frac{d V_{\parallel}}{d t} = \frac{1}{B^{\star}} \mathbf{B}^{\star} \cdot (q \mathbf{E}^{\star} - \mu \nabla B), \tag{2.8}
$$

The effective electric field $\mathbf{E}^{\star} = \mathbf{E} - (n_e e)^{-1} \nabla_{\parallel} p_e \mathbf{b}$ includes the parallel electron pressure gradient, obtained by neglecting the electron inertial term in the parallel electron momentum equation. This term captures the parallel electric field from electron-ion separation. This two-fluid effect is kept in the kinetic module even though it is omitted from the MHD Ohm's law, ensuring consistency for long-wavelength modes [45].

The perturbed distribution is evolved using the $\delta f$ method, which reduces particle noise compared to full-$f$ PIC. The particle weight $w = \delta f / f$ evolves as

$$
\frac{d w}{d t} = -(1 - w) \left[ \left( \frac{d \mathbf{X}}{d t} \right)_1 \cdot \nabla + \left( \frac{d \mathcal{E}}{d t} \right)_1 \frac{\partial}{\partial \mathcal{E}} + \left( \frac{d \xi}{d t} \right)_1 \frac{\partial}{\partial \xi} \right] \ln f_0, \tag{2.9}
$$

where $\mathcal{E} = m V^2 / 2$ and $\xi = V_{\parallel} / V$. For linear simulations, the particle trajectory is computed with equilibrium fields only and the factor $(1-w)$ is replaced by unity. The $(\ldots)_1$ terms represent the perturbed-field contributions. In the linear regime, they are expressed analytically as [44]

$$
\left( \frac{d \mathbf{X}}{d t} \right)_1 = \frac{\mathbf{E}_1 \times \mathbf{B}_0}{B_0^2} + V_{\parallel} \frac{\mathbf{B}_1}{B_0}, \qquad
\left( \frac{d \mathcal{E}}{d t} \right)_1 = q \mathbf{v} \cdot \mathbf{E}_1 + \mu \frac{\partial B_{1\parallel}}{\partial t}, \tag{2.10}
$$

where $\mathbf{E}_1$, $\mathbf{B}_1$ are the perturbed fields and $B_{1\parallel} = \mathbf{b}_0 \cdot \mathbf{B}_1$. For nonlinear simulations, the $(\ldots)_1$ terms are obtained by taking the difference between the full-field and equilibrium-only Boris pushes. When FLR effects are retained, both the field evaluation and moment deposition use a 4-point gyro-averaging scheme: $\langle \mathbf{E}_1 \rangle(\mathbf{X}) \approx \frac{1}{4} \sum_{j=1}^4 \mathbf{E}_1(\mathbf{X} + \boldsymbol{\rho}_{L,j})$, with the effective Larmor radius $\boldsymbol{\rho}_L / \sqrt{2}$ applied for the $B_{\parallel}$-related terms [44].

**Coupling scheme and particle moments.** M3D-C1-K supports both pressure coupling and current coupling, which are physically equivalent for the perpendicular dynamics [44]. In pressure coupling, the MHD momentum equation (2.5) describes the total momentum change of the bulk plasma and EPs; the kinetic stress tensor $\nabla \cdot \mathbf{P}_h$ directly enters the equation, while the EP inertial term $\partial \mathbf{K}_h / \partial t$ is neglected assuming $n_h \ll n$. In current coupling, only the bulk plasma momentum is evolved, and the EP contribution enters through the kinetic current $\mathbf{J}_h \times \mathbf{B}$. As shown in CPC 2022, the two schemes give identical results for all tested cases. In both schemes, the equilibrium force balance $\mathbf{J}_0 \times \mathbf{B}_0 = \nabla p_0 + \nabla p_{h0}$ is subtracted so that only the perturbed kinetic forces drive the MHD evolution. The perpendicular momentum equation can be interpreted as a decomposition of the plasma perpendicular current: the $\rho \, \partial \mathbf{v}_{\perp} / \partial t$ term represents the polarization current, the $\nabla \cdot \mathbf{P}_i$ term the ion drift and magnetization current, and $\nabla \cdot \mathbf{P}_f$ the fast-ion contribution [45].

The coupling is implemented through perturbed particle moments accumulated from markers via Galerkin projection onto the finite-element basis $\{\nu_i\}$:

$$
\begin{aligned}
\delta n_{i,f} &= \int \left( \delta f + \frac{\delta B_{\parallel}}{B_0^{\star}} f_0 \right) B_0^{\star} d^{3}\mathbf{v}, \qquad \delta n_e = Z_i \delta n_i + Z_f \delta n_f, \\
\delta P_{\parallel i,f} &= \int m_{i,f} V_{\parallel}^2 \left( \delta f + \frac{\delta B_{\parallel}}{B_0^{\star}} f_0 \right) B_0^{\star} d^{3}\mathbf{v}, \\
\delta P_{\perp i,f} &= \int \mu B_0 \left( \delta f + \frac{\delta B_{\parallel}}{B_0^{\star}} f_0 + \frac{\delta B_{\parallel}}{B_0} f_0 \right) B_0^{\star} d^{3}\mathbf{v}. \tag{2.11}
\end{aligned}
$$

The marker distribution $g$ is initialized following $f_0$ using Monte Carlo sampling, so that $g = B^{\star} f_0$ and the $f/g$ factor in the moment summation is unity, simplifying the deposition. The $\delta B_{\parallel}/B_0$ term in $\delta P_{\perp}$ accounts for the compressional magnetic perturbation; together with the Jacobian correction $B_1^{\star} / B^{\star}$, this ensures EPs behave with an effective perpendicular heat capacity ratio $\gamma = 2$. The particle shape function is a $\delta$-function for linear simulations; while this produces some noise with high-order polynomial test functions, it greatly simplifies the computation [44].

**Thermal ion treatment.** When thermal ions are treated kinetically, a synchronization scheme replaces the MHD density and parallel momentum equations to avoid double-counting. In earlier hybrid formalisms (e.g., Park et al. 1999), the thermal ion density and parallel velocity were computed from both the MHD fluid equations and the kinetic PIC module; the discrepancy accumulates over time, violating quasineutrality and exciting parasitic modes. M3D-C1-K avoids this by directly synchronizing the MHD density and parallel velocity with the kinetic moments (Eqs. 2.11), keeping only the perpendicular momentum equation (2.5) from the MHD system [45]. This approach is similar to that used in the MEGA code for LHD simulations.

The parallel velocity $\delta v_{\parallel}$ is computed from the charge-weighted kinetic moment,

$$
\delta v_{\parallel}(\mathbf{x}) = \frac{1}{n_{e0} + \delta n_e} \left[ \sum_{k_i} Z_i V_{\parallel, k_i} \tilde{w}_{k_i} S(\mathbf{x} - \mathbf{x}_k) - Z_i n_{i0} v_{\parallel i,0} + \sum_{k_f} Z_f V_{\parallel, k_f} \tilde{w}_{k_f} S(\mathbf{x} - \mathbf{x}_k) - Z_f n_{f0} v_{\parallel f,0} \right], \tag{2.12}
$$

where $\tilde{w}_k = w_k + \delta B_{\parallel} / B_0^{\star}$, and enters the electron pressure and temperature equations (2.6) assuming electrons and ions move together. The two-fluid correction to this assumption, of order $d_i / L$, is negligible for the long-wavelength modes considered here [45].

**GPU acceleration.** The kinetic module uses particle-based parallelization with OpenACC for GPUs and OpenMP for multi-core CPUs. Each GPU thread pushes one particle independently over several timesteps; the full electromagnetic field is duplicated across all GPU memories, eliminating inter-process communication during the particle push. Field data are collected from CPU MPI processes using MPI-3 shared memory within each node and uploaded to GPUs before each push cycle. The MHD equations are solved on CPUs using a semi-implicit method with timesteps not limited by the Courant condition; particle pushing occurs in subcycles between MHD timesteps. On the Summit cluster, GPU acceleration of the particle push achieves about 11× speedup over CPU-only execution for $1.6 \times 10^7$ particles [44]. This heterogeneous CPU+GPU architecture makes M3D-C1-K well-suited for long-time nonlinear simulations of EP-driven modes with frequency chirping and mode coupling.

**Code verification.** M3D-C1-K has been verified against established codes for several canonical problems. Linear fishbone simulations in a large-aspect-ratio circular tokamak reproduced the M3D-K and NIMROD benchmark results [2, 3], with the mode transitioning from an ideal kink ($\beta_h = 0$) to a fishbone with finite frequency as the EP pressure fraction increases, and pressure and current coupling giving identical growth rates and frequencies [44]. Toroidal Alfvén eigenmode (TAE) simulations for $n = 6$ agreed with the multi-code benchmark of Könies et al. (2018), including the FLR-induced reduction of growth rates at high EP temperatures. Reversed shear Alfvén eigenmode (RSAE) simulations for DIII-D shot #159243 reproduced the frequencies and growth rates obtained by the gyrokinetic and kinetic-MHD codes in the benchmark of Taimourzadeh et al. (2019). In the verification of Brochard et al. (2022) [48] for the DIII-D #141216 internal kink, M3D-C1-K used a 2D mesh with 16,000 elements with $4 \times 10^6$ kinetic particles and achieved excellent agreement with GTC, XTOR-K, and NOVA-K in the ideal MHD limit. More recently, thermal ion kinetic effects were validated through ion acoustic wave Landau damping simulations, where the measured damping rates agreed with the theoretical predictions across the range $0.1 < T_i / T_e < 1$ [45].

In summary, M3D-C1-K provides a flexible kinetic-MHD framework with verified linear physics for kink, fishbone, TAE, and RSAE modes. It balances speed and fidelity through GPU acceleration and a semi-implicit MHD solver. Unique features include a structure-preserving particle pusher, thermal ion kinetics with density/velocity synchronization, and the $\mathbf{E}^{\star}$ parallel electric field. Known limitations of the standard formulation are addressed by the corrections in Sec. 2.2.

### 2.1.3 MAS

The MAS (Multiscale Analysis for plasma Stabilities) code [Bao et al. 2023] is a global eigenvalue code for plasma stability in general tokamak geometry. It uses a five-field $(\delta \phi, \delta A_{\parallel}, \delta P_i, \delta u_{\parallel i}, \delta n_i)$ Landau-fluid description of thermal plasmas. Unlike perturbative approaches that start from ideal MHD and add kinetic effects via the energy principle ($\delta W_K$), MAS solves kinetic effects self-consistently and non-perturbatively while keeping high computational efficiency.

**Five-field Landau-fluid governing equations (Bao et al. 2023):**

The MAS Landau-fluid model consists of five dynamic equations for the evolving fields. The **vorticity equation** is:

$$
\begin{array}{l}
\frac{\partial}{\partial t} \frac{c}{V_A^{2}} \nabla_{\perp}^{2} \delta \phi
\underbrace{+ \frac{\partial}{\partial t} \left(0.75 \rho_i^{2} \nabla_{\perp}^{2}\right) \frac{c}{V_A^{2}} \nabla_{\perp}^{2} \delta \phi}_{\{\text{Ion-FLR}\}}
+ i \omega_{*p, i} \frac{c}{V_A^{2}} \nabla_{\perp}^{2} \delta \phi \\
+ \mathbf{B}_0 \cdot \nabla \left(\frac{1}{B_0} \nabla_{\perp}^{2} \delta A_{\parallel}\right)
- \frac{4\pi}{c} \boldsymbol{\delta B} \cdot \nabla \left(\frac{J_{\parallel 0}}{B_0}\right) \\
- 8\pi (\nabla \delta P_i + \nabla \delta P_e) \cdot \frac{\mathbf{b}_0 \times \boldsymbol{\kappa}}{B_0} = 0, \tag{MAS.1}
\end{array}
$$

where $J_{\parallel 0} = \frac{c}{4\pi} \mathbf{b}_0 \cdot \nabla \times \mathbf{B}_0$ is the parallel equilibrium current density, $\boldsymbol{\kappa} = \mathbf{b}_0 \cdot \nabla \mathbf{b}_0$ is the magnetic field curvature, $\rho_i = v_{\mathrm{thi}} / \Omega_{ci}$ is the ion Larmor radius, and $\omega_{*p, i} = \omega_{*n, i} + \omega_{*T, i}$ is the ion diamagnetic frequency. The leading $\delta B_{\parallel}$ effect (drift reversal cancellation) is imposed implicitly by replacing $\nabla B_0 / B_0$ with $\boldsymbol{\kappa}$ in the interchange term, which is important for the accuracy of internal kink mode simulations.

The **parallel Ohm's law** is:

$$
\begin{array}{l}
\frac{\partial \delta A_{\parallel}}{\partial t} = - c \mathbf{b}_0 \cdot \nabla \delta \phi
\underbrace{+ \frac{c T_{e0}}{e n_{e0}} \mathbf{b}_0 \cdot \nabla \delta n_e + \frac{c T_{e0}}{e n_{e0} B_0} \boldsymbol{\delta B} \cdot \nabla n_{e0}}_{\{\text{Drift}\}} \\
\underbrace{+ \frac{c m_e}{e} \sqrt{\frac{\pi}{2}} v_{\text{the}} |k_{\parallel}| \delta u_{\parallel e}}_{\{\text{Electron-Landau}\}}
\underbrace{+ \frac{c^{2}}{4\pi} \eta_{\parallel} \nabla_{\perp}^{2} \delta A_{\parallel}}_{\{\text{Resistivity}\}}, \tag{MAS.2}
\end{array}
$$

The **ion pressure equation** is:

$$
\begin{array}{l}
\frac{\partial \delta P_i}{\partial t} + \frac{c \mathbf{b}_0 \times \nabla \delta \phi}{B_0} \cdot \nabla P_{i0}
+ 2 \Gamma_{i\perp} P_{i0} c \nabla \delta \phi \cdot \frac{\mathbf{b}_0 \times \boldsymbol{\kappa}}{B_0} \\
+ \Gamma_{i\parallel} P_{i0} \mathbf{B}_0 \cdot \nabla \left(\frac{\delta u_{\parallel i}}{B_0}\right)
\underbrace{- i \Gamma_{i\perp} \omega_{*p, i} Z_i n_{i0} \rho_i^{2} \nabla_{\perp}^{2} \delta \phi}_{\{\text{Ion-FLR}\}} \\
\underbrace{+ 2 \Gamma_{i\perp} P_{i0} \frac{c}{Z_i} \nabla \delta T_i \cdot \frac{\mathbf{b}_0 \times \boldsymbol{\kappa}}{B_0}
+ 2 \Gamma_{i\perp} T_{i0} \frac{c}{Z_i} \nabla \delta P_i \cdot \frac{\mathbf{b}_0 \times \boldsymbol{\kappa}}{B_0}}_{\{\text{Drift}\}} \\
\underbrace{+ n_{i0} \frac{2}{\sqrt{\pi}} \sqrt{2} v_{thi} |k_{\parallel}| \delta T_i}_{\{\text{Ion-Landau}\}} = 0, \tag{MAS.3}
\end{array}
$$

The **parallel momentum equation** is:

$$
\begin{array}{l}
m_i n_{i0} \frac{\partial \delta u_{\parallel i}}{\partial t} =
- \mathbf{b}_0 \cdot \nabla \delta P_e - \frac{1}{B_0} \boldsymbol{\delta B} \cdot \nabla P_{e0}
- \mathbf{b}_0 \cdot \nabla \delta P_i - \frac{1}{B_0} \boldsymbol{\delta B} \cdot \nabla P_{i0} \\
\underbrace{- Z_i n_{i0} \frac{m_e}{e} \sqrt{\frac{\pi}{2}} v_{\text{the}} |k_{\parallel}| \delta u_{e\parallel}}_{\{\text{Electron-Landau}\}}
\underbrace{- Z_i n_{i0} \eta_{\parallel} \frac{c}{4\pi} \nabla_{\perp}^{2} \delta A_{\parallel}}_{\{\text{Resistivity}\}}, \tag{MAS.4}
\end{array}
$$

The **ion continuity equation** is:

$$
\begin{array}{l}
\frac{\partial \delta n_i}{\partial t} + \frac{c \mathbf{b}_0 \times \nabla \delta \phi}{B_0} \cdot \nabla n_{i0}
+ 2 c n_{i0} \nabla \delta \phi \cdot \frac{\mathbf{b}_0 \times \boldsymbol{\kappa}}{B_0} \\
+ n_{i0} \mathbf{B}_0 \cdot \nabla \left(\frac{\delta u_{\parallel i}}{B_0}\right)
\underbrace{- i \omega_{*p, i} \frac{Z_i n_{i0}}{T_{i0}} \rho_i^{2} \nabla_{\perp}^{2} \delta \phi}_{\{\text{Ion-FLR}\}}
\underbrace{+ \frac{2 c}{Z_i} \nabla \delta P_i \cdot \frac{\mathbf{b}_0 \times \boldsymbol{\kappa}}{B_0}}_{\{\text{Drift}\}} = 0. \tag{MAS.5}
\end{array}
$$

**Closure relations (Eqs. MAS.6–MAS.10):**

The electron perturbed pressure is $\delta P_e = \delta n_e T_{e0} + n_{e0} \delta T_e$, with the isothermal condition $\mathbf{b}_0 \cdot \nabla \delta T_e + \frac{1}{B_0} \delta \mathbf{B} \cdot \nabla T_{e0} = 0$. The electron perturbed density is obtained from the quasi-neutrality condition:

$$
e \delta n_e = Z_i \delta n_i \underbrace{+ \frac{c^{2}}{4\pi V_A^{2}} \nabla_{\perp}^{2} \delta \phi}_{\{\text{Drift}\}}. \tag{MAS.8}
$$

The electron parallel velocity is obtained by inverting Ampère's law:

$$
e n_{e0} \delta u_{\parallel e} = Z_i n_{i0} \delta u_{\parallel i} \underbrace{+ \frac{c}{4\pi} \nabla_{\perp}^{2} \delta A_{\parallel}}_{\{\text{Drift}\}}, \tag{MAS.9}
$$

and the thermal ion perturbed temperature is $\delta T_i = \frac{1}{n_{i0}} (\delta P_i - \delta n_i T_{i0})$.

**Key features.** The five-field Landau-fluid formulation captures key kinetic effects in an efficient eigenvalue framework. (1) Ion and electron diamagnetic drifts are treated on equal footing with the $E \times B$ drift, capturing finite frequency shifts and diamagnetic stabilization. (2) Ion FLR effects enter through higher-order perpendicular Laplacian terms in the vorticity, pressure, and continuity equations, broadening the singular layer and modifying mode stability. (3) Ion and electron Landau damping uses Hammett–Perkins type closures ($|k_{\parallel}|$ terms) that reproduce the kinetic Landau resonance response in the electron adiabatic regime ($\xi_e \ll 1$) and ion inertia regime ($\xi_i \gg 1$). (4) Finite $\delta E_{\parallel}$ is self-consistently kept through the non-ideal Ohm's law (MAS.2), enabling mode conversion to kinetic Alfvén waves and drift-wave physics. (5) The effective $\delta B_{\parallel}$ (drift reversal cancellation) is imposed implicitly by replacing $\nabla B_0 / B_0$ with $\boldsymbol{\kappa}$ in the interchange term, capturing the compressional magnetic perturbation for internal kink and low-frequency Alfvén modes without spectral pollution from the fast wave branch. (6) General geometry uses Boozer coordinates from EFIT equilibria, with Fourier decomposition in $(m, n)$ and finite-difference radial discretization; the eigenvalue problem $\mathbb{A} \mathbf{X} = \omega \mathbb{B} \mathbf{X}$ is solved via MATLAB's `eigs`.


**Summary.** MAS provides high-precision stability analysis by solving the kinetic eigenvalue problem self-consistently. It is fast (typically ~3 minutes for an RSAE simulation with 513 radial grids and 17 poloidal harmonics on a laptop) and free of PIC noise, making it ideal for parameter scans of linear stability boundaries. Unlike perturbative codes (e.g., MARS-K, NOVA-K), MAS directly solves the non-perturbative kinetic response without the $\delta W_K$ approximation. As a linear eigenvalue code, MAS does not model nonlinear saturation, profile relaxation, or phase-space particle redistribution. Energetic particle ion kinetics is a planned future extension.

## 2.2 Simulation Model Comparison


### 2.2.1 Kinetic Equation

Before presenting the corrections, we first compare the kinetic equations of motion in GTC and M3D-C1-K. This identifies which physics is captured and which is missing.

In GTC, the gyrocenter distribution evolves by the nonlinear gyrokinetic Vlasov equation with the parallel-symplectic representation. The equations of motion include $\mathbf{B}^*$ (with FLR corrections from parallel velocity), $E \times B$ drift, grad-B drift, and the drift from $\delta B_\parallel$. Curvature drift is embedded in $\mathbf{B}^*$. Fields are closed via the gyrokinetic Poisson equation and Ampère's law, with electrons treated by the fluid-kinetic hybrid model.

In M3D-C1-K, energetic and thermal ions are evolved as PIC markers with guiding-center equations analogous to those in GTC. The weight evolution follows $\delta f$, and perturbed densities and pressures are fed back into the MHD momentum equation via pressure coupling. The bulk plasma follows extended-MHD equations, with fields advanced by the MHD Ohm's law and Faraday's law.

**Key conclusion:** Apart from nonlinear terms in GTC (e.g., $\psi_{\mathrm{NL}}$) and differences in field closure, the GTC gyrokinetic equations of motion and the M3D-C1-K kinetic push equations are identical in the linear phase. Differences in linear simulations come from the fluid moment closure, specifically the parallel and perpendicular momentum equations, which are the focus of the two corrections below. Complete equations and detailed comparison are in Appendix A.1.

### 2.2.2 Parallel Momentum Equation

A direct comparison of the parallel momentum equations from GTC, ideal MHD (Park 1999), and M3D-C1-K shows that the ideal MHD implementations lack kinetic components present in GTC.

**GTC parallel momentum equation.** Through systematic velocity-space integration of the GTC gyrokinetic Vlasov equation (the complete term-by-term derivation is provided in Appendix A.2), the parallel momentum equation reads:

$$
\begin{array}{l} 0 = \frac {\partial}{\partial t} (m n _ {0} \delta u _ {\parallel}) + \nabla \cdot \left[ m n _ {0} u _ {\parallel} (\mathbf {V} _ {E} + \mathbf {V} _ {g}) + m n _ {0} (u _ {\parallel 0} + \delta u _ {\parallel}) (\mathbf {V} _ {E} + \mathbf {V} _ {b \parallel}) \right] \\ + \nabla \cdot \left[ \delta P _ {\perp} \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} + (P _ {\parallel 0} + \delta P _ {\parallel}) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \right] + \delta P _ {\perp} \mathbf {b} _ {0} \cdot \frac {\nabla B _ {0}}{B _ {0}} + (P _ {\perp 0} + \delta P _ {\perp}) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \frac {\nabla B _ {0}}{B _ {0}} \\ + Z (n _ {0} + \delta n) \mathbf {b} _ {0} \cdot \nabla \phi + Z (n _ {0} + \delta n) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \nabla \phi \\ + (P _ {\perp 0} + \delta P _ {\perp}) \mathbf {b} _ {0} \cdot \frac {\nabla \delta B _ {\parallel}}{B _ {0}} + (P _ {\perp 0} + \delta P _ {\perp}) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \frac {\nabla \delta B _ {\parallel}}{B _ {0}} + (n q \delta n) \frac {\partial A _ {\parallel}}{\partial t} \tag {15} \\ \end{array}
$$

**Ideal MHD parallel momentum equation (Park 1999):**
$$
\rho [ \frac{\partial v_\parallel}{\partial t} + ( v_\perp + v_\parallel b ) \cdot \nabla v_\parallel ] = - \nabla_\parallel \cdot [ P_{i \parallel} b b + P_{i \perp} (I - b b) ] - \nabla_\parallel \cdot [ P_{f \parallel} b b + P_{f \perp} (I - b b) ] - \nabla_\parallel p_e
$$

**M3D-C1-K parallel momentum equation:**
$$
\frac{d X}{d t} = \frac{1}{B^\star} [ V_\parallel B^\star - b \times ( E - \frac{\mu}{q} \nabla B ) ]
$$
$$
m \frac{d V_\parallel}{d t} = \frac{1}{B^*} B^* \cdot ( q E - \mu \nabla B )
$$
To correctly couple the kinetic energetic particles and thermal ions back to the fluid via moments, the perturbed parallel velocity and perturbed parallel pressure are evaluated as:

$$
\delta v_\parallel(x) = \frac{1}{n_{e 0} + \delta n_e} \big[ \sum_{k_i} Z_i V_{\parallel, k_i} ( w_{k_i} + \frac{\delta B_\parallel}{B_0^*} ) S(x - x_k) - Z_i n_{i 0} v_{\parallel i, 0} + \sum_{k_f} Z_f V_{\parallel, k_f} ( w_{k_f} + \frac{\delta B_\parallel}{B_0^*} ) S(x - x_k) - Z_f n_{f 0} v_{\parallel f, 0} \big]
$$

$$
\delta P_{\parallel i, f}(x) = \sum_{k_{i, f}} m_{i, f} V_{\parallel, k_{i, f}}^2 ( w_{k_{i, f}} + \frac{\delta B_\parallel}{B_0^\star} ) S( x - x_{k_{i, f}} )
$$

Comparing the three schemes (GTC, Park 1999, M3D-C1-K) reveals several key differences. Park (1999) and M3D-C1-K are equivalent in the ideal MHD limit, and Park (1999) is identical to GTC when correction and nonlinear terms are excluded. For physics components: GTC includes drift, perpendicular magnetic pressure, and $E_\parallel$; M3D-C1-K includes drift and $E_\parallel$; Park (1999) includes none of these. The key correction is that adding perpendicular magnetic field pressure coupling brings M3D-C1-K into linear agreement with GTC, while Park (1999) remains incomplete.

The corrected perturbed perpendicular pressure is evaluated as:
$$
\delta P_{\perp i, f}(x) = \sum_{k_{i, f}} \mu_{k_{i, f}} B_0 ( w_{k_{i, f}} + \frac{\delta B_\parallel}{B_0^*} + \frac{\delta B_\parallel}{B_0} ) S( x - x_{k_{i, f}} )
$$
This integrates into the moment equations to ensure M3D-C1-K accurately injects kinetic pressure gradients back into the bulk plasma simulation. The M3D-C1-K full perpendicular momentum equation and Boris-like PIC push scheme details are provided in Appendix A.2.

### 2.2.3 Vorticity Equation

The perpendicular momentum dynamics govern the vorticity evolution. We present the key results here; the full gyrokinetic derivation is in Appendix A.3.

**GTC linear vorticity equation.** Starting from the linearized electromagnetic gyrokinetic equations (Eqs. (1)-(8) in Appendix A.3.1), the perturbed gyrocenter distribution is decomposed into adiabatic and nonadiabatic parts as $\delta f_s = \delta f_s^A + \delta K_s$. Velocity-space integration of the linearized Vlasov equation and application of the gyrokinetic Poisson equation yields the GTC linear vorticity equation (see Appendix A.3.2 for the complete term-by-term derivation):

$$
\frac {\partial \langle \delta n _ {s} \rangle}{\partial t} \underbrace {+ \boldsymbol {B _ {0}} \cdot \nabla \left(\frac {1}{Z _ {s}} \frac {\langle J _ {| | s} \rangle}{B _ {0}}\right)} _ {\text {Fieldline bending}} \underbrace {- 2 \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \frac {\omega_ {* p s}}{\omega}} _ {\text {Interchange}} + \underbrace {\frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi [ 2 \Gamma_ {0} + b _ {s} (\Gamma_ {1} - \Gamma_ {0}) ]} _ {\text {Interchange(high order)}}
$$

$$
\underbrace {- \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \left\{\frac {\omega_ {* n s}}{\omega} \left[ 2 \left(\Gamma_ {0} - 1\right) + b _ {s} \left(\Gamma_ {1} - \Gamma_ {0}\right) \right] + \frac {\omega_ {* T s}}{\omega} \left[ 2 \left(b _ {s} - 1\right) ^ {2} \Gamma_ {0} - 2 + b _ {s} \Gamma_ {1} \left(3 - 2 b _ {s}\right) \right] \right\}} _ {\text {Interchange(high order)}}
$$

$$
\underbrace {- i \frac {Z _ {s} \phi}{T _ {s 0}} n _ {s 0} \omega_ {* n s} \Gamma_ {0} + i \frac {Z _ {s} \phi}{T _ {s 0}} n _ {s 0} \omega_ {* T s} \left[ b _ {s} \Gamma_ {0} - b _ {s} \Gamma_ {1} \right]} _ {\text {Diamagnetic drift}} \underbrace {+ \delta \boldsymbol {B} \cdot \nabla \left(\frac {1}{Z _ {s}} \frac {\langle J _ {| | s 0} \rangle}{B _ {0}}\right)} _ {\text {Kink}}
$$

$$
\underbrace {+ \left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \delta K _ {s} \right\rangle_ {v}} _ {\text {Nonadiabatic response}} = 0. \tag{20}
$$

**M3D-C1-K linear vorticity equation.** The corresponding vorticity equation from the M3D-C1-K framework is derived from the perpendicular momentum equation (Chang Liu et al., 2022, Eq. (2.1)) [6]:

$$
\rho \left( \frac{\partial \mathbf{v}}{\partial t} + \mathbf{v} \cdot \nabla \mathbf{v} \right) = \mathbf{J} \times \mathbf{B} - \nabla \cdot \mathbf{P}_{tot}. \tag{M3D.1}
$$

Linearizing ($\mathbf{v} = \mathbf{v}_0 + \mathbf{v}_1$, $\mathbf{B} = \mathbf{B}_0 + \mathbf{B}_1$, $\mathbf{J} = \mathbf{J}_0 + \mathbf{J}_1$, $\mathbf{P}_{tot} = \mathbf{P}_0 + \mathbf{P}_1$) and applying the vorticity projection operator $\nabla \cdot \left( \frac{\mathbf{B}_0}{B_0^2} \times [\cdots] \right)$ yields the linearized M3D-C1-K vorticity equation (the complete term-by-term evaluation, including detailed equilibrium propagator definitions, is provided in Appendix A.3.3):

$$
\begin{aligned}
&\underbrace{\nabla \cdot \left[ \frac{\rho_0}{B_0^2} \left( \frac{\partial}{\partial t} + \mathbf{v}_0 \cdot \nabla \right) \nabla_\perp \phi \right]}_{\text{1. Inertia + Doppler}} + \underbrace{\nabla \cdot \left[ \frac{\rho_0}{B_0^2} \mathbf{B}_0 \times (\mathbf{v}_E \cdot \nabla \mathbf{v}_0) \right]}_{\text{2. Shear Flow (KH)}} \\
&+ \underbrace{\mathbf{B}_0 \cdot \nabla \left( \frac{J_{\parallel 1}}{B_0} \right)}_{\text{3. Field Line Bending}} + \underbrace{\nabla \cdot \left[ \frac{\mathbf{B}_0}{B_0^2} \times (\mathbf{J}_0 \times \mathbf{B}_1) \right]}_{\text{4. Kink Drive}} + \underbrace{\nabla \cdot \left[ \frac{\mathbf{B}_0 \times \nabla \cdot \mathbf{P}_{tot,1}}{B_0^2} \right]}_{\text{5. Pressure / Kinetic}} = 0. \tag{M3D.12}
\end{aligned}
$$

**Diamagnetic drift correction.** Comparing Eq. (M3D.12) with the GTC vorticity equation (Eq. 20), a clear omission is identified: the M3D-C1-K formulation lacks the ion diamagnetic drift term. Incorporating this correction into the inertia term:

$$
\nabla \cdot \left[ \frac{\rho_0}{B_0^2} \left( \frac{\partial}{\partial t} + \mathbf{v}_{*p} \cdot \nabla \right) \nabla_\perp \phi \right], \quad \mathbf{v}_{*p} = \frac{c}{Z_i B_0} \mathbf{b}_0 \times \frac{\nabla P_{i0}}{n_{i0}}. \tag{M3D.13}
$$

The corrected M3D-C1-K Drift-MHD vorticity equation thus becomes:

$$
\begin{aligned}
&\underbrace{\nabla \cdot \left[ \frac{\rho_0}{B_0^2} \left( \frac{\partial}{\partial t} + \mathbf{v}_{*p} \cdot \nabla \right) \nabla_\perp \phi \right]}_{\text{Inertia + Diamagnetic}} + \underbrace{\mathbf{B}_0 \cdot \nabla \left( \frac{J_{\parallel 1}}{B_0} \right)}_{\text{Field-line bending}} \\
&+ \underbrace{\nabla \cdot \left[ \frac{\mathbf{B}_0}{B_0^2} \times (\mathbf{J}_0 \times \mathbf{B}_1) \right]}_{\text{Kink drive}} + \underbrace{\nabla \cdot \left[ \frac{\mathbf{B}_0 \times \nabla \cdot \mathbf{P}_{tot,1}}{B_0^2} \right]}_{\text{Pressure / Kinetic}} = 0. \tag{M3D.14}
\end{aligned}
$$

The complete term-by-term gyrokinetic derivation (equilibrium and perturbed propagators, shifted Maxwellian distribution, adiabatic/nonadiabatic decomposition, interchange term evaluation, and the full vorticity equation Eqs. (1)–(28)) is provided in Appendix A.3.1–A.3.2.

#### Comparison between GTC and M3D-C1-K

A systematic comparison of the GTC and M3D-C1-K linear vorticity equations shows:

1. The field line bending terms are identical.
2. With the $\delta B_\parallel$ correction, the kink drive terms become identical.
3. In the inertia term, GTC includes a fully kinetic polarization current with FLR corrections, while M3D-C1-K uses the fluid-limit polarization current. This difference has minor impact during the linear phase.
4. The interchange terms are identical at leading order; higher-order FLR effects require comparing kinetic pressure corrections in M3D-C1-K, again with minor linear-phase impact.
5. GTC does not include equilibrium flow and its evolution, while M3D-C1-K can incorporate Doppler shift and shear flow (Kelvin-Helmholtz and parallel velocity gradient) effects from equilibrium flow, enabling treatment of plasma rotation.
6. Most critically, the GTC linear vorticity equation contains a diamagnetic drift term. Most kinetic-MHD hybrid codes, including M3D-C1-K in its standard form, have not included the diamagnetic drift correction $\boldsymbol{v}_{*p} \cdot \nabla$ in the MHD perpendicular momentum equation. After adding this correction, the residual difference from GTC reduces to the FLR correction of the temperature gradient, which has minor effect on linear-phase analyses. This explains the discrepancies in internal kink growth rates among GTC, M3D-C1-K, and XTOR-K reported by Brochard et al. (2022) [1].

**Conclusion:** After applying both corrections, the residual differences between the two models' linear vorticity equations reduce to high-order FLR effects of the temperature gradient, eliminating the theoretical discrepancy in linear growth rates.

#### GFLDR analysis of diamagnetic drift effects on kink and fishbone modes

Within the GFLDR framework, the kink/fishbone branch is described by:

$$
i |s| \left[ \frac{\omega (\omega - \omega_{*pi})}{\omega_A^2} (1 + \Delta) \right]^{1/2} \bigg|_{r = r_s} = \delta \hat{W}_f + \delta \hat{W}_k \tag{2.1}
$$

where $\delta \hat{W}_f$ and $\delta \hat{W}_k$ are fluid and kinetic contributions to the potential energy, $\omega_A = V_A / R_0$ is the Alfvén frequency, $\omega_{*pi}$ is the ion diamagnetic frequency, $s$ is the magnetic shear at the $q=1$ surface, and $\Delta$ encapsulates toroidal coupling.

In the ideal MHD limit ($\omega_{*pi} = 0$, $\delta \hat{W}_k = 0$), Eq. (2.1) reduces to the internal kink dispersion relation $\gamma_{\mathrm{MHD}} = (\omega_A / |s|) |\delta \hat{W}_f|$. When the ion diamagnetic drift is retained, the inertial term acquires the $\omega(\omega - \omega_{*pi})$ structure, leading to the modified growth rate:

$$
\gamma = \sqrt{ \gamma_{\mathrm{MHD}}^2 - \frac{\omega_{*pi}^2}{4} }, \qquad \omega_r = \frac{\omega_{*pi}}{2}, \tag{2.2}
$$

which exhibits both diamagnetic stabilization ($\gamma < \gamma_{\mathrm{MHD}}$) and a finite real frequency. The significance of this effect is governed by the ratio $\omega_{*pi} / (2\gamma_{\mathrm{MHD}})$; a value approaching unity indicates strong stabilization.

**DIII-D #141216 internal kink.** We estimate this ratio for DIII-D discharge #141216 [Brochard et al. 2022]. At the $q=1$ surface ($\rho \approx 0.26$): $B_0 = 2.0$ T, $R_0 = 1.67$ m, $n_{i0} = 4.9 \times 10^{19}$ m$^{-3}$, and $T_{i0} = 5.0$ keV (experimental) or $T_{i0} = 2.8$ keV (simulation scan). The ion diamagnetic frequency is

$$
\omega_{*pi} = \frac{c}{Z_i e B_0} \frac{1}{n_{i0}} \frac{d P_{i0}}{d r} \approx \frac{k_\theta c T_{i0}}{e B_0 L_n} (1 + \eta_i), \tag{2.3}
$$

with poloidal wavenumber $k_\theta = m/r$, density scale length $L_n = -(\partial_r n_{i0} / n_{i0})^{-1}$, and $\eta_i = \partial_r \ln T_{i0} / \partial_r \ln n_{i0}$. For #141216, the $q=1$ surface is at minor radius $r_{q=1} \approx a \rho_{q=1} \approx 0.17$ m (with $a \approx 0.67$ m), yielding $k_\theta \approx 5.9$ m$^{-1}$. The density scale length is $L_n \approx 0.3$ m. Taking $\eta_i \sim 1$ and substituting the numerical values into Eq. (2.3) gives $\omega_{*pi} \approx 4.3 \times 10^4$ rad/s for the experimental $T_{i0} = 5.0$ keV, consistent with the GTC result $\omega_{*i} = 2.41 \times 10^4$ rad/s reported for the $T_{i0} = 2.8$ keV case (which scales proportionally with $T_{i0}$).

The ideal MHD growth rate at the experimental $\beta_{\mathrm{axis}} \approx 5\%$ is $\gamma_{\mathrm{MHD}} \tau_A \approx 0.02$–$0.03$ (from the $\beta$-scan benchmark in Brochard et al. 2022, Fig. 3). The Alfvén speed is $V_A = B_0 / \sqrt{\mu_0 n_{i0} m_i}$; with $m_i = 3.34 \times 10^{-27}$ kg (deuterium), $V_A \approx 4.4 \times 10^6$ m/s. The Alfvén time $\tau_A = R_0 / V_A \approx 3.8 \times 10^{-7}$ s then gives $\gamma_{\mathrm{MHD}} \approx 5.3 \times 10^4$–$7.9 \times 10^4$ rad/s. The ratio is therefore

$$
\frac{\omega_{*pi}}{2\gamma_{\mathrm{MHD}}} \approx 0.27 \text{--} 0.41, \tag{2.4}
$$

yielding a stabilization factor $\gamma / \gamma_{\mathrm{MHD}} = \sqrt{1 - (\omega_{*pi} / 2\gamma_{\mathrm{MHD}})^2} \approx 0.91$–$0.96$, or a 4%–9% reduction of the growth rate. This modest effect is consistent with the assessment of Brochard et al. (2022) that "diamagnetic effects from thermal ions only contribute weakly to the stabilization, as $\omega_{*i}^2 / 4 \ll \gamma_{\mathrm{MHD}}^2$."

The correction is nonetheless important. The diamagnetic drift introduces a finite real frequency $\omega_r \approx 2 \times 10^4$ rad/s that was absent in pre-correction M3D-C1-K simulations. In regimes with lower magnetic shear or higher ion temperature (e.g., ITER hybrid scenarios with $T_i \gtrsim 10$ keV), the ratio $\omega_{*pi} / (2\gamma_{\mathrm{MHD}})$ can approach unity, where the correction becomes essential. Furthermore, GTC gyrokinetic simulations show that the ion temperature gradient ($\eta_i$) provides an additional destabilizing drive that partially offsets the diamagnetic stabilization. Capturing this net kinetic effect requires both the diamagnetic drift correction in the vorticity equation (Eq. M3D.13) and the kinetic pressure coupling in the parallel momentum equation (Eq. 15).

**DIII-D #178631 fishbone.** The analysis is extended to the fishbone instability in DIII-D discharge #178631, an L-mode plasma with near-circular cross-section used for validation of EP transport predictions for the ITER pre-fusion baseline scenario [Brochard et al. 2025]. Unlike the current-driven kink in #141216, this is an EP-driven mode, requiring the kinetic contribution $\delta \hat{W}_k$ in Eq. (2.1).

The experimental parameters at $t = 1580$ ms are: $R_0 = 1.74$ m, $a = 0.64$ m, $B_0 = 2.0$ T, $I_p = 0.88$ MA, line-averaged density $\bar{n}_e = 2.0 \times 10^{19}$ m$^{-3}$, $\beta_N = 1.3$, and $T_e/T_i = 1.34$, with $q_{\mathrm{min}} = 1.09$. The plasma is heated by 3.8 MW of 81 keV deuterium beams and 1.0 MW of ECH, giving a fast-ion beta fraction $\beta_f / \beta_{\mathrm{tot}} = 54\%$. The mode is driven by precessional and drift-transit resonances of co-passing beam ions. The thermal ion temperature is estimated from the thermal pressure: with $\beta_{\mathrm{tot}} = \beta_N I_p / (a B_0) \approx 0.9\%$ and $\beta_{\mathrm{th}} \approx 0.4\%$, the on-axis thermal pressure is $p_{\mathrm{th}} \approx 6.4 \times 10^3$ Pa, giving $T_{i0} \approx 0.85$ keV. At the $q_{\mathrm{min}} = 1.09$ surface ($\rho \approx 0.18$, $r_{q_{\mathrm{min}}} \approx 0.12$ m), we have $k_\theta \approx 8.7$ m$^{-1}$ and $L_n \approx 0.25$ m; with $\eta_i \sim 1$, Eq. (2.3) gives $\omega_{*pi} \approx 3.0 \times 10^4$ rad/s.

The fishbone linear growth rate from GTC gyrokinetic simulations is $\gamma_{\mathrm{GTC}} = 8.5 \times 10^4$ s$^{-1}$, with mode frequency $\omega/2\pi = 17$ kHz. The kinetic-MHD codes give lower growth rates: $\gamma_{\mathrm{M3D-C1-K}} = 2.4 \times 10^4$ s$^{-1}$ and $\gamma_{\mathrm{XTOR-K}} = 6.7 \times 10^4$ s$^{-1}$ [Brochard et al. 2025]. The factor of $\sim 3.5$ between GTC and M3D-C1-K is substantially larger than the $\sim 20\%$ spread for the #141216 kink in the ideal MHD limit, indicating that kinetic effects beyond the fluid backbone dominate the fishbone dynamics.

For the fishbone, the diamagnetic stabilization acts on the fluid component of the growth rate. Taking $\gamma_{\mathrm{MHD}}$ as the effective fluid drive (represented by the M3D-C1-K result of $2.4 \times 10^4$ s$^{-1}$), the ratio is

$$
\frac{\omega_{*pi}}{2\gamma_{\mathrm{MHD}}} \approx 0.63, \tag{2.5}
$$

giving $\gamma / \gamma_{\mathrm{MHD}} \approx 0.78$, a $\sim 22\%$ reduction of the fluid growth rate. Although this is larger than for #141216 because the fluid drive is weaker, the total growth rate remains dominated by the EP kinetic contribution $\delta \hat{W}_k$. The GTC result ($8.5 \times 10^4$ s$^{-1}$) includes additional kinetic drives, such as the ion temperature gradient, finite $E_\parallel$, and drift-wave physics, which are absent in standard kinetic-MHD. The factor-of-3.5 discrepancy therefore cannot be attributed to the diamagnetic drift alone; it underscores the need to combine the diamagnetic correction and perpendicular magnetic pressure coupling with a full two-fluid treatment of the thermal ion response in kinetic-MHD codes.

In summary, for #141216 the diamagnetic stabilization of the kink is 4%–9%, while for #178631 the corresponding effect on the fishbone fluid backbone is $\sim 22\%$ (though the total fishbone growth rate is EP-dominated). The two corrections we implemented in M3D-C1-K (Secs. 2.2.2 and 2.2.3) provide the necessary fluid-level foundation. Extending kinetic-MHD to capture the full gyrokinetic physics also requires ion temperature gradient effects and finite parallel electric field.

# 3. Benchmark of Kinetic-MHD and Gyrokinetic Simulations for Internal Kink Mode

### 3.1 D3D#141216 Kink ideal MHD simulation

GTC4.3master

GTC4.7fluidmodel

MAS

![](images/f78478f723937a7b509e80ab7e37334565c5c768173393dccf93d2a26c27a886.jpg)
![](images/f210fb381440e48b0ff4e710fb3ad1b4a683e9724495b4ac21002783282979b7.jpg)
![](images/4dd151380d5114402e50dead98dd8bbc8b05e99b1f63374abfdf1619f583d64c.jpg)

M3D-C1-K

![](images/be08b497d1ac7860a4153adda2b7d2245e696f8c22987172249e486df2b16cf4.jpg)
![](images/16d4c828a74cc8ef4a3b8b0a0f37ced483c7b07486cc94ca1179bb1e7d303fd0.jpg)
![](images/ee090c42f021d7a2be78be84651ce1852c4cd11451b588fb25dc78e342f14e1d.jpg)
![](images/4f8fe79e034ef4c7e82a6817e35503cf6f4ed625d37abd19d7bdd95967f0d490.jpg)
![](images/3c33234cdc321e44c268d03dfa03e87b2f4e61a54ce450d9e53c072ab8f23846.jpg)

The kink mode growth rate from GTC 4.7 fluidmodel is higher than those from other codes. Resolving this discrepancy requires simultaneously including geometric effects (e.g., delta current) and physics corrections in GTC's ideal MHD model. We are working on this issue; due to scope constraints, it is not discussed in detail here.

### 3.2 Large-aspect-ratio circular cross-section Kink ideal MHD simulation

GTC4.7fluidmodel

MAS

![](images/eb54ef06d488d6cb046f1949252d38442004cef75b33c5a014ca445f0d1dd6ec.jpg)
![](images/fb43b5aa8a1c375b222c5ddd6c63ac3de81ffa9ae285d77c798a674f7acad771.jpg)
![](images/f4450848a0699d777b5c9987a0ada578e439b910c31e10fe5825eda819558fc3.jpg)
![](images/cb3075a0f291a3265515a23058536902ad780af18e2a7c3b28cebabce6d824f9.jpg)

M3D-C1-K

GTC 4.3 master branch fails to correctly simulate the kink mode for this case. GTC 4.7 fluid model has already incorporated geometric corrections, and physics corrections are being implemented. Once completed, the simulated growth rate is expected to be about twice that of the full-MHD results. We are also conducting GTC kinetic simulations for both kink and fishbone modes, with plans to explore zonal flow effects. These efforts are steadily progressing.

# 4. Conclusion and Ongoing Work

By comparing the gyrokinetic equations in GTC with the kinetic-fluid equations in M3D-C1-K, we identified and corrected two omissions: the perpendicular magnetic field pressure coupling in the parallel momentum equation, and the ion diamagnetic drift in the perpendicular momentum (vorticity) equation. These corrections bring the kinetic-MHD and gyrokinetic models into close agreement for global internal kink simulations.

**Ongoing work.** Several directions are being pursued. We are tuning the geometric constraints in GTC 4.7 to eliminate lingering aspect-ratio anomalies. The validated M3D-C1-K framework is being pushed into nonlinear kinetic regimes to simulate fishbone-driven zonal flow generation. We are also assessing high-parameter burning plasma predictions for configurations relevant to EAST, DIII-D, and BEST.

# Appendix A: Detailed Derivations of the Model Comparison

This appendix contains the complete term-by-term derivations for the kinetic equation comparison (Appendix A.1), the parallel momentum equation (Appendix A.2), and the vorticity equation (Appendix A.3) that have been summarized in the main text (Sec. 2.2).

## A.1 Detailed Kinetic Equation Comparison

### A.1.1 GTC gyrokinetic equations of motion

In GTC, the five-dimensional gyrocenter phase-space distribution function $f_s = f_s(X, v_\parallel, \mu, t)$ evolves according to the gyrokinetic Vlasov equation:
$$
\frac{d}{dt} f_s(X, \mu, v_\parallel, t) = \left[ \frac{\partial}{\partial t} + \dot{X} \cdot \nabla + \dot{v}_\parallel \frac{\partial}{\partial v_\parallel} \right] f_s = 0
$$
where $s$ denotes particle species ($i$ for ions, $e$ for electrons), $X$ is the gyrocenter position, $\mu$ is the magnetic moment, and $v_\parallel$ is the parallel velocity. The equations of motion, expressed in the parallel-symplectic representation of modern gyrokinetic theory, are:
$$
\dot{X} = v_\parallel \frac{B_0^* + \langle \delta B_\perp \rangle}{B_\parallel^*} + \frac{b_0}{B_\parallel^*} \times \left[ \frac{\mu \nabla B_0}{Z_s} + \nabla \left( \langle \phi \rangle - \langle A_\perp \cdot v_\perp \rangle + \psi_{NL} \right) \right]
$$
$$
\dot{v}_\parallel = - \frac{Z_s}{m_s} \left[ \frac{B_0^* + \langle \delta B_\perp \rangle}{B_\parallel^*} \cdot \left[ \frac{\mu \nabla B_0}{Z_s} + \nabla \left( \langle \phi \rangle - \langle A_\perp \cdot v_\perp \rangle + \psi_{NL} \right) \right] + \frac{\partial \langle A_\parallel \rangle}{\partial t} \right]
$$
with the modified magnetic field definitions:
$$
B_0^* = B_0 + \frac{m_s v_\parallel}{Z_s} \nabla \times b_0, \quad B_\parallel^* = b_0 \cdot B_0^* = B_0 + \frac{m_s v_\parallel}{Z_s} b_0 \cdot (\nabla \times b_0)
$$
where $\langle \delta B_\perp \rangle = \nabla \times (\langle A_\parallel \rangle b_0)$, and $\langle \phi \rangle(x, t) = \frac{1}{2\pi} \oint d\theta \int dx' \, \phi(x', t) \, \delta(x' + \rho - x)$ denotes gyroaveraging.

The three guiding-center drift velocities are:
$$
\mathbf{v}_E = \frac{\mathbf{b}_0 \times \nabla \langle \phi \rangle}{B_\parallel^*}, \quad
\mathbf{v}_g = \frac{\mu}{Z_s B_\parallel^*} \mathbf{b}_0 \times \nabla B_0, \quad
\mathbf{v}_{b\parallel} = - \frac{\mathbf{b}_0 \times \nabla \langle \delta\mathbf{A}_\perp \cdot \mathbf{v}_\perp \rangle}{B_\parallel^*}
$$
representing the $E \times B$ drift, grad-B drift, and compressional magnetic perturbation drift, respectively. The curvature drift is embedded in the first term through the $\mathbf{B}^*$ field. The fields in GTC are closed through the gyrokinetic Poisson equation and Ampère's law.

### A.1.2 M3D-C1-K kinetic equations of motion

In the M3D-C1-K kinetic-MHD hybrid framework, energetic and thermal ions are evolved as PIC markers with guiding-center equations of motion:
$$
\frac{d X}{d t} = \frac{1}{B^\star} \left[ V_\parallel B^\star - b \times \left( E - \frac{\mu}{q} \nabla B \right) \right]
$$
$$
m \frac{d V_\parallel}{d t} = \frac{1}{B^*} B^* \cdot \left( q E - \mu \nabla B \right)
$$
with the analogous modified field:
$$
B^\star = B + \frac{m V_\parallel}{q} \nabla \times b, \quad B^\star = B^\star \cdot b
$$
where $X$ is the particle guiding center location, $V_\parallel$ the particle parallel velocity, $m$ the ion mass, $\mu = m V_\perp^2 / 2B$ the magnetic moment, and $b = B / B$. The effective electric field incorporates the electron parallel pressure gradient: $E^\star = E - \frac{1}{n_e e} \nabla_\parallel p_e$.

The marker weight evolution follows the $\delta f$ scheme:
$$
\frac{d w}{d t} = - \alpha \left[ \left( \frac{d X}{d t} \right)_1 \cdot \nabla + \left( \frac{d \mathcal{E}}{d t} \right)_1 \frac{\partial}{\partial \mathcal{E}} + \left( \frac{d \xi}{d t} \right)_1 \frac{\partial}{\partial \xi} \right] \ln f_0
$$
where $\mathcal{E} = (1/2) m V^2$ is the particle kinetic energy, $\xi = V_\parallel / V$ is the velocity pitch angle, and $(\ldots)_1$ represents the perturbed-field contribution. The perturbed densities are accumulated from markers:
$$
\delta n_{i, f}(x) = \sum_{k_{i, f}} \left( w_{k_{i, f}} + \frac{\delta B_\parallel}{B_0^\star} \right) S( x - x_{k_{i, f}} )
$$
with quasi-neutrality providing $\delta n_e = Z_i \delta n_i + Z_f \delta n_f$, $\delta \rho = m_i \delta n_i + m_f \delta n_f$.

**Key conclusion:** Excluding the nonlinear terms in GTC (e.g., $\psi_{\mathrm{NL}}$) and differences in the field closure schemes, the GTC gyrokinetic equations of motion and the M3D-C1-K kinetic push equations are **strictly identical in the linear phase**.

### A.1.3 GTC electron fluid model

In GTC, electrons are treated with a drift-kinetic fluid model. The perturbed electron distribution function is:
$$
\delta f_e = \frac{e \phi_{\rm eff}}{T_e} F_{0,e} - \frac{\mu}{T_e} \delta B_\parallel F_{0,e} + \left. \frac{\partial F_{0,e}}{\partial \psi_0} \right|_{v_\perp} \delta \psi
$$
with the effective potential defined through:
$$
\frac{e n_{0,e}}{T_e} \phi_{\rm eff} = \delta n_e + \frac{n_{e,0} \delta B_{||}}{B_0} - \delta \psi \frac{\partial n_{0,e}}{\partial \psi_0}
$$
The electron continuity equation, after pull-back and velocity-space integration, yields:
$$
\delta P_{e, \perp} = e n_{0,e} \phi_{\rm eff} + \frac{\partial (n_{e,0} T_{0,e})}{\partial \psi_0} \delta \psi - 2 \frac{\delta B_\parallel}{B_0} n_{0,e} T_{0,e}
$$
$$
\delta P_{e, \parallel} = e n_{0,e} \phi_{\rm eff} + \frac{\partial (n_{0,e} T_{0,e})}{\partial \psi_0} \delta \psi - \frac{\delta B_\parallel}{B_0} n_{0,e} T_{0,e}
$$
The poloidal flux and parallel vector potential are advanced as:
$$
\frac{\partial \delta \psi}{\partial t} = - \frac{\partial}{\partial \alpha_0} (\phi_{\rm eff} - \delta \phi), \quad \frac{\partial \delta A_\parallel}{\partial t} = b_0 \cdot \nabla (\phi_{\rm eff} - \delta \phi)
$$
with the gyrokinetic Poisson equation:
$$
\frac{Z_i^2 n_i}{T_i} (\delta \phi - \delta \tilde{\phi}_i) = e ( \sum_{s \neq e} Z_s \langle \delta n_s \rangle - \delta n_e )
$$

### A.1.4 M3D-C1-K field equations

The electromagnetic fields in M3D-C1-K are advanced via the MHD Ohm's law and Faraday's law:
$$
\frac{\partial B}{\partial t} = - \nabla \times E, \quad E = - v_\perp \times B + \eta J
$$
where the effective electric field incorporating the electron parallel pressure gradient is $E^\star = E - \frac{1}{n_e e} \nabla_\parallel p_e$. The M3D-C1-K full perpendicular momentum equation with kinetic stress contributions is: $\rho \frac{\partial V}{\partial t} + \rho (V \cdot \nabla V) + \frac{\partial K_h}{\partial t} = J \times B - \nabla p - \nabla \cdot P_h$, where $K_h$ and $P_h$ are the kinetic stress and pressure tensors of energetic particles.

## A.2 Detailed Parallel Momentum Equation Derivation

### A.2.1 GTC parallel momentum equation: term-by-term derivation

We start from the GTC gyrokinetic Vlasov equation for species $s$,

$$
\frac{d}{dt} f_s(\mathbf{X}, \mu, v_\parallel, t) \equiv \left[ \frac{\partial}{\partial t} + \dot{\mathbf{X}} \cdot \nabla + \dot{v}_\parallel \frac{\partial}{\partial v_\parallel} \right] f_s = 0,
$$

with the gyrocenter equations of motion in the parallel-symplectic representation:

$$
\dot{\mathbf{X}} = v_\parallel \frac{\mathbf{B}_0^{*} + \langle \delta \mathbf{B}_{\perp} \rangle}{B_{\parallel}^{*}} + \frac{\mathbf{b}_0}{B_{\parallel}^{*}} \times \left[ \frac{\mu \nabla B_0}{Z_s} + \nabla \left( \langle \phi \rangle - \langle A_{\parallel} \cdot v_{\perp} \rangle + \psi_{NL} \right) \right], \tag{A.1}
$$

$$
\dot{v}_\parallel = - \frac{Z_s}{m_s} \left[ \frac{\mathbf{B}_0^{*} + \langle \delta \mathbf{B}_{\perp} \rangle}{B_{\parallel}^{*}} \cdot \left[ \frac{\mu \nabla B_0}{Z_s} + \nabla \left( \langle \phi \rangle - \langle A_{\parallel} \cdot v_{\perp} \rangle + \psi_{NL} \right) \right] + \frac{\partial \langle A_{\parallel} \rangle}{\partial t} \right]. \tag{A.2}
$$

The modified magnetic field and related quantities are defined as

$$
\mathbf{B}_0^{*} \equiv \mathbf{B}_0 + \frac{m_s v_\parallel}{Z_s} \nabla \times \mathbf{b}_0, \qquad B_{\parallel}^{*} = \mathbf{b}_0 \cdot \mathbf{B}_0^{*} = B_0 + \frac{m_s v_\parallel}{Z_s} \mathbf{b}_0 \cdot (\nabla \times \mathbf{b}_0), \tag{A.3}
$$

$$
\langle \delta \mathbf{B}_{\perp} \rangle = \nabla \times (\langle A_{\parallel} \rangle \mathbf{b}_0), \qquad \langle \phi \rangle(\mathbf{x}, t) \equiv \frac{1}{2\pi} \oint d\theta \int d\mathbf{x}' \, \phi(\mathbf{x}', t) \, \delta(\mathbf{x}' + \rho - \mathbf{x}), \tag{A.4}
$$

$$
\delta B_{\parallel} = \mathbf{b}_0 \cdot \nabla \times \mathbf{A}_{\perp}, \qquad \langle \delta \mathbf{B} \rangle = \nabla \times (\langle \delta A_{\parallel} \rangle \mathbf{b}_0). \tag{A.5}
$$

**Momentum equation setup.** Taking the $v_\parallel$-weighted velocity-space integral of the gyrokinetic Vlasov equation multiplied by the phase-space Jacobian $B_{\parallel}^{*}$:

$$
\int v_\parallel \left[ \frac{\partial}{\partial t} (B_{\parallel}^{*} f) + \nabla \cdot (\dot{\mathbf{X}} B_{\parallel}^{*} f) + \frac{\partial}{\partial v_\parallel} (\dot{v}_\parallel B_{\parallel}^{*} f) \right] d\mu dv_\parallel = 0. \tag{A.6}
$$

**Term 1: Time derivative.** The time derivative gives the rate of change of parallel momentum:

$$
\int v_\parallel \frac{\partial}{\partial t} (B_{\parallel}^{*} f) d\mu dv_\parallel = \frac{\partial}{\partial t} \int B_{\parallel}^{*} v_\parallel f d\mu dv_\parallel = \frac{\partial}{\partial t} \left[ m n_0 (u_{\parallel 0} + \delta u_\parallel) \right]. \tag{A.7}
$$

**Term 2: Divergence (convective flux).** For the divergence term, substituting $\dot{\mathbf{X}}$ from Eq. (A.1) and separating the parallel and perpendicular contributions:

$$
\begin{aligned}
\int v_\parallel \nabla \cdot (\dot{\mathbf{X}} B_{\parallel}^{*} f) d\mu dv_\parallel
&= \nabla \cdot \int v_\parallel \dot{\mathbf{X}} B_{\parallel}^{*} f d\mu dv_\parallel \\
&= \nabla \cdot \int \left[ v_\parallel^2 \left( \mathbf{B}_0^{*} + \delta \mathbf{B}_{\perp} \right) + \frac{v_\parallel \mathbf{b}_0}{Z_s} \times \left[ \mu \nabla B_0 + Z_s \nabla (\phi - A_{\parallel} v_{\perp}) \right] \right] f \, d\mu dv_\parallel.
\end{aligned}
$$

The velocity-space moments give

$$
\begin{aligned}
\int v_\parallel^2 (\mathbf{B}_0^{*} + \delta \mathbf{B}_{\perp}) f d\mu dv_\parallel &= (P_{\parallel 0} + \delta P_{\parallel}) (\mathbf{b}_0 + \frac{\delta \mathbf{B}_{\perp}}{B_0}), \\
\int v_\parallel \frac{\mathbf{b}_0}{Z_s} \times \left[ \mu \nabla B_0 + Z_s \nabla (\phi - A_{\parallel} v_{\perp}) \right] f d\mu dv_\parallel &= m n_0 (u_{\parallel 0} + \delta u_\parallel) (\mathbf{V}_c + \mathbf{V}_g + \mathbf{V}_E + \mathbf{V}_{b\parallel}).
\end{aligned}
$$

Thus, Term 2 becomes

$$
\nabla \cdot \left[ (P_{\parallel 0} + \delta P_{\parallel}) (\mathbf{b}_0 + \frac{\delta \mathbf{B}_{\perp}}{B_0}) + m n_0 (u_{\parallel 0} + \delta u_\parallel) (\mathbf{V}_c + \mathbf{V}_g + \mathbf{V}_E + \mathbf{V}_{b\parallel}) \right]. \tag{A.8}
$$

**Term 3: Parallel acceleration (integration by parts).** Integrating by parts in $v_\parallel$:

$$
\begin{aligned}
\int v_\parallel \frac{\partial}{\partial v_\parallel} (\dot{v}_\parallel B_{\parallel}^{*} f) d\mu dv_\parallel
&= - \int \dot{v}_\parallel B_{\parallel}^{*} f d\mu dv_\parallel \\
&= \int \frac{f}{m_s} \left[ \left( \mathbf{B}_0^{*} + \delta \mathbf{B}_{\perp} \right) \cdot \left( \mu \nabla B_0 + Z_s \nabla \phi - Z_s \nabla (A_{\parallel} v_{\perp}) \right) + Z_s B_{\parallel}^{*} \frac{\partial A_{\parallel}}{\partial t} \right] d\mu dv_\parallel. \tag{A.9}
\end{aligned}
$$

**Grouping the $\nabla\phi$ terms.** The electrostatic potential terms in Eq. (A.9) are grouped by separating the contributions parallel and perpendicular to $\mathbf{B}_0$. Using the leading-order approximation $\mathbf{B}_0^{*} \simeq \mathbf{b}_0 B_{\parallel}^{*}$ in the numerator of the $\nabla\phi$ term:

$$
\begin{aligned}
\int \frac{f}{m_s} \mathbf{B}_0^{*} \cdot Z_s \nabla \phi \, d\mu dv_\parallel &\simeq \mathbf{b}_0 \cdot Z_s \nabla \phi \int \frac{B_{\parallel}^{*}}{m_s} (f_0 + \delta f) d\mu dv_\parallel \\
&= Z_s (n_0 + \delta n) \, \mathbf{b}_0 \cdot \nabla \phi.
\end{aligned}
\tag{A.10}
$$

Similarly, the $\delta\mathbf{B}_{\perp}$ contribution to the $\nabla\phi$ force is

$$
\begin{aligned}
\int \frac{f}{m_s} \delta \mathbf{B}_{\perp} \cdot Z_s \nabla \phi \, d\mu dv_\parallel &\simeq \frac{\delta \mathbf{B}_{\perp}}{B_{\parallel}^{*}} \cdot Z_s \nabla \phi \int \frac{B_{\parallel}^{*}}{m_s} (f_0 + \delta f) d\mu dv_\parallel \\
&= Z_s (n_0 + \delta n) \, \frac{\delta \mathbf{B}_{\perp}}{B_{\parallel}^{*}} \cdot \nabla \phi.
\end{aligned}
\tag{A.11}
$$

**Using the perpendicular pressure relation.** The term involving $\mu \nabla B_0$ is expressed through the perpendicular pressure. Noting that $\mu B_0 = m_s v_\perp^2 / 2$, the moment of $\mu$ yields $P_{\perp} / B_0$. The relevant contribution from Eq. (A.9) is

$$
\begin{aligned}
\int \frac{f}{m_s} (\mathbf{B}_0^{*} + \delta \mathbf{B}_{\perp}) \cdot \mu \nabla B_0 \, d\mu dv_\parallel
\simeq (P_{\perp 0} + \delta P_{\perp}) \, \mathbf{b}_0 \cdot \frac{\nabla B_0}{B_0}
+ (P_{\perp 0} + \delta P_{\perp}) \, \frac{\delta \mathbf{B}_{\perp}}{B_0} \cdot \frac{\nabla B_0}{B_0}.
\end{aligned}
\tag{A.12}
$$

**Drift velocity definitions.** The four drift velocities appearing in the convective flux (Term 2, Eq. A.8) are:

$$
\mathbf{V}_c = \frac{v_\parallel^2}{\Omega_s} \mathbf{b}_0 \times (\mathbf{b}_0 \cdot \nabla \mathbf{b}_0), \quad
\mathbf{V}_g = \frac{\mu}{Z_s B_{\parallel}^{*}} \mathbf{b}_0 \times \nabla B_0, \quad
\mathbf{V}_E = \frac{\mathbf{b}_0 \times \nabla \langle \phi \rangle}{B_{\parallel}^{*}}, \quad
\mathbf{V}_{b\parallel} = \frac{\mu}{Z_s B_{\parallel}^{*}} \mathbf{b}_0 \times \nabla \langle \delta B_{\parallel} \rangle, \tag{A.13}
$$

representing the curvature drift, grad-B drift, $E \times B$ drift, and the compressional magnetic perturbation drift.

**Assembling the complete parallel momentum equation.** Summing Eqs. (A.7)–(A.9) with the grouped terms (A.10)–(A.12) and the $\delta B_\parallel$ and $\partial_t A_\parallel$ contributions from Eq. (A.9) gives the GTC parallel momentum equation:

$$
\begin{aligned}
0 = &\frac{\partial}{\partial t} (m n_0 \delta u_\parallel) \\
&+ \nabla \cdot \left[ m n_0 u_\parallel (\mathbf{V}_E + \mathbf{V}_g) + m n_0 (u_{\parallel 0} + \delta u_\parallel) (\mathbf{V}_E + \mathbf{V}_{b\parallel}) \right] \\
&+ \nabla \cdot \left[ \delta P_{\perp} \frac{\delta \mathbf{B}_{\perp}}{B_0} + (P_{\parallel 0} + \delta P_{\parallel}) \frac{\delta \mathbf{B}_{\perp}}{B_0} \right] \\
&+ \delta P_{\perp} \mathbf{b}_0 \cdot \frac{\nabla B_0}{B_0} + (P_{\perp 0} + \delta P_{\perp}) \frac{\delta \mathbf{B}_{\perp}}{B_0} \cdot \frac{\nabla B_0}{B_0} \\
&+ Z (n_0 + \delta n) \mathbf{b}_0 \cdot \nabla \phi + Z (n_0 + \delta n) \frac{\delta \mathbf{B}_{\perp}}{B_0} \cdot \nabla \phi \\
&+ (P_{\perp 0} + \delta P_{\perp}) \mathbf{b}_0 \cdot \frac{\nabla \delta B_\parallel}{B_0} + (P_{\perp 0} + \delta P_{\perp}) \frac{\delta \mathbf{B}_{\perp}}{B_0} \cdot \frac{\nabla \delta B_\parallel}{B_0} \\
&+ Z_s (n_0 + \delta n) \frac{\partial A_\parallel}{\partial t} = 0. \tag{A.14}
\end{aligned}
$$

This is Eq. (15) of the main text. Line by line, Eq. (A.14) contains: inertial and convective parallel transport (first line); perpendicular and parallel pressure coupling to the perturbed magnetic field (second line); the parallel and perpendicular components of the $\nabla\phi$ electric force (third and fourth lines); and the mirror-force coupling through $\delta B_\parallel$ together with the inductive parallel electric field (fifth line).

### A.2.2 M3D-C1-K full perpendicular momentum equation and Boris push scheme

M3D-C1-K evolves the bulk plasma via the full MHD momentum equation augmented with kinetic stress contributions from energetic particles [Liu et al. 2022, Brochard et al. 2025]:

$$
\rho \frac{\partial \mathbf{v}}{\partial t} + \rho (\mathbf{v} \cdot \nabla \mathbf{v}) + \frac{\partial \mathbf{K}_h}{\partial t} = \mathbf{J} \times \mathbf{B} - \nabla p - \nabla \cdot \mathbf{P}_h, \tag{A.15}
$$

where $\mathbf{K}_h$ and $\mathbf{P}_h$ are the kinetic stress tensor and pressure tensor of energetic particles. In the $\delta f$ PIC scheme, the particle weight evolution follows

$$
\frac{d w}{d t} = - \alpha \left[ \left( \frac{d \mathbf{X}}{d t} \right)_1 \cdot \nabla + \left( \frac{d \mathcal{E}}{d t} \right)_1 \frac{\partial}{\partial \mathcal{E}} + \left( \frac{d \xi}{d t} \right)_1 \frac{\partial}{\partial \xi} \right] \ln f_0, \tag{A.16}
$$

where $\mathcal{E} = m V^2 / 2$ is the kinetic energy, $\xi = V_\parallel / V$ is the pitch angle, and $(\ldots)_1$ denotes the perturbed-field contribution. The perturbed particle moments (density, parallel velocity, parallel and perpendicular pressure) are accumulated from markers as

$$
\begin{aligned}
\delta n_{i,f} &= \int \left( \delta f + \frac{\delta B_\parallel}{B_0^{\star}} f_0 \right) B_0^{\star} d^3\mathbf{v}, \\
\delta v_\parallel &= \frac{1}{n_e} \left[ \sum_{k_i} Z_i V_{\parallel, k_i} \left( w_{k_i} + \frac{\delta B_\parallel}{B_0^{*}} \right) S(\mathbf{x} - \mathbf{x}_k) - Z_i n_{i0} v_{\parallel i,0} \right. \\
&\quad \left. + \sum_{k_f} Z_f V_{\parallel, k_f} \left( w_{k_f} + \frac{\delta B_\parallel}{B_0^{*}} \right) S(\mathbf{x} - \mathbf{x}_k) - Z_f n_{f0} v_{\parallel f,0} \right], \\
\delta P_{\parallel i,f} &= \sum_{k_{i,f}} m_{i,f} V_{\parallel, k_{i,f}}^2 \left( w_{k_{i,f}} + \frac{\delta B_\parallel}{B_0^{\star}} \right) S(\mathbf{x} - \mathbf{x}_{k_{i,f}}), \\
\delta P_{\perp i,f} &= \sum_{k_{i,f}} \mu_{k_{i,f}} B_0 \left( w_{k_{i,f}} + \frac{\delta B_\parallel}{B_0^{*}} + \frac{\delta B_\parallel}{B_0} \right) S(\mathbf{x} - \mathbf{x}_{k_{i,f}}). \tag{A.17}
\end{aligned}
$$

These moments are fed back into the MHD perpendicular momentum equation (A.15) to close the kinetic-MHD coupling. The PIC time-splitting scheme for marker push follows a Boris-like algorithm:

$$
\frac{\mathbf{X}_l - \mathbf{X}_{l-1}}{\Delta t} = \mathbf{V}_{l-1/2}, \qquad
\frac{m}{q} \frac{\mathbf{V}_{l+1/2} - \mathbf{V}_{l-1/2}}{\Delta t} = \mathbf{E}^{\dagger}(\mathbf{X}_l) + \frac{\mathbf{V}_{l+1/2} + \mathbf{V}_{l-1/2}}{2} \times \mathbf{B}(\mathbf{X}_l), \tag{A.18}
$$

where the effective electric field incorporates the electron parallel pressure gradient: $\mathbf{E}^{\star} = \mathbf{E} - (n_e e)^{-1} \nabla_\parallel p_e \mathbf{b}$. This scheme ensures that the kinetic corrections from $\delta P_{\perp}$ and $\delta P_\parallel$ are consistently fed back into the MHD fluid evolution.

This appendix provides the complete term-by-term derivation of the GTC gyrokinetic vorticity equation following J. Bao et al. (2022), and the corresponding M3D-C1-K vorticity equation derived from the perpendicular momentum equation.

### A.3.1 Linear gyrokinetic model (GTC)

The gyrokinetic Vlasov equation in 5-dimensional phase space $(\mathbf{X}, \mu, v_\parallel)$ is

$$
L f(\mathbf{R}, \mu, v_\parallel, t) = 0 \tag{A.1}
$$

We split the propagator and distribution into equilibrium and perturbed parts as $L = L_0 + \delta L^L$, $f = f_0(\mathbf{R}, \mu, v_\parallel) + \delta f(\mathbf{R}, \mu, v_\parallel, t)$. $\mathbf{R}, \mu, v_\parallel$ are the gyrocenter position, magnetic moment, and gyrocenter parallel velocity.

The equilibrium and perturbed propagators are:

$$
L_0 = \frac{\partial}{\partial t} + (v_\parallel \mathbf{b}_0 + \mathbf{v}_d) \cdot \nabla - \frac{\mu}{m_s B_0} \mathbf{B}_0^{*} \cdot \nabla B_0 \frac{\partial}{\partial v_\parallel}, \tag{A.2}
$$

$$
\delta L^L = \left(v_\parallel \frac{\langle \delta\mathbf{B} \rangle}{B_0} + \langle \mathbf{v}_E \rangle\right) \cdot \nabla - \left[ \frac{\mu}{m_s B_0} \langle \delta\mathbf{B} \rangle \cdot \nabla B_0 + \frac{Z_s}{m_s} \left(\frac{\mathbf{B}_0^{*}}{B_0} \cdot \nabla \langle \phi \rangle + \frac{1}{c} \frac{\partial \langle \delta A_\parallel \rangle}{\partial t}\right) \right] \frac{\partial}{\partial v_\parallel}, \tag{A.3}
$$

where $\Omega_s = Z_s B_0 / (c m_s)$, and the subscript $s$ represents particle species. $\langle \delta B \rangle = \nabla \times (\langle \delta A_\parallel \rangle \mathbf{b}_0)$, and $B_0^{*} = B_0 + \frac{B_0 v_\parallel}{\Omega_s} \nabla \times \mathbf{b}_0$. $\langle \cdots \rangle = (1/2\pi) \int d\mathbf{x} d\xi (\cdots) \delta(\mathbf{R} + \boldsymbol{\rho}_s - \mathbf{x})$ represents the gyrophase average, $\xi$ is the gyrophase angle, and $\rho_s = b_0 \times v_\perp / \Omega_s$. The drift velocities are:

$$
\mathbf{v}_d = \frac{\mu}{m_s \Omega_s} \mathbf{b}_0 \times \nabla B_0 + \frac{v_\parallel^2}{\Omega_s} \mathbf{b}_0 \times (\mathbf{b}_0 \cdot \nabla \mathbf{b}_0), \tag{A.4}
$$

$$
\langle \mathbf{v}_E \rangle = \frac{c \mathbf{b}_0 \times \nabla \langle \phi \rangle}{B_0}. \tag{A.5}
$$

Note that $\delta L^L$ represents the linear propagator; the second-order nonlinear propagator associated with nonlinear ponderomotive potential and force $\delta L^{NL} = \langle \mathbf{v}_{NL} \rangle \cdot \nabla - \frac{Z_s}{m_s B_0} \langle \delta\mathbf{B} \rangle \cdot \nabla \langle \phi \rangle \frac{\partial}{\partial v_\parallel} - \frac{Z_s}{m_s} \frac{\mathbf{B}_0^{*}}{B_0} \cdot \nabla \langle \psi_{NL} \rangle \frac{\partial}{\partial v_\parallel}$ is omitted, where $Z_s \psi_{NL} = \frac{\mu}{2B_0} |\delta B|^2 - \frac{m_s}{2} |\mathbf{v}_E + v_\parallel \frac{\delta\mathbf{B}}{B_0}|^2$, and $\mathbf{v}_{NL} = \frac{c \mathbf{b}_0 \times \nabla \psi_{NL}}{B_0}$.

The linearized gyrokinetic Vlasov equation for species $s$ is:

$$
L_0 \delta f_s + \delta L^L f_{s0} = 0. \tag{A.6}
$$

The gyrokinetic Poisson equation is:

$$
\sum_s \frac{Z_s^2 n_{s0}}{T_{s0}} (\phi - \widetilde{\phi}_s) = \sum_s Z_s \langle \delta n_s \rangle, \tag{A.7}
$$

where $n_{s0} = \int f_{s0} dv$, $\int d\mathbf{v} = (2\pi B_0 / m_s) \int dv_\parallel d\mu$. $\widetilde{\phi}_s$ and $\delta n_s$ represent the double gyrophase average and gyrocenter density in particle coordinates:

$$
\widetilde{\phi}_s(\mathbf{x}, t) = \frac{1}{n_{s0}} \int f_{s0}(\mathbf{R}, \mu, v_\parallel) \langle \phi(\mathbf{x}, t) \rangle d\mathbf{v} d\mathbf{R} d\xi \, \delta(\mathbf{R} + \boldsymbol{\rho}_s - \mathbf{x}) / (2\pi), \tag{A.8}
$$

$$
\langle \delta n_s(\mathbf{x}, t) \rangle = \int \delta f_s(\mathbf{R}, \mu, v_\parallel, t) d\mathbf{v} d\mathbf{R} d\xi \, \delta(\mathbf{R} + \boldsymbol{\rho}_s - \mathbf{x}) / (2\pi). \tag{A.9}
$$

The parallel Ampère's law is:

$$
\nabla_\perp^2 A_\parallel = - \frac{4\pi}{c} \sum_s \langle J_{\parallel s} \rangle, \tag{A.10}
$$

where $\langle J_{\parallel s} \rangle$ is the parallel current for species $s$:

$$
\langle J_{\parallel s}(\mathbf{x}, t) \rangle = Z_s \int v_\parallel \delta f_s(\mathbf{R}, \mu, v_\parallel, t) d\mathbf{v} d\mathbf{R} d\xi \, \delta(\mathbf{R} + \boldsymbol{\rho}_s - \mathbf{x}) / (2\pi). \tag{A.11}
$$

Equations (A.6), (A.7) and (A.10) constitute a closed linear gyrokinetic system for drift-Alfvénic mode calculations.

### A.3.2 GTC vorticity equation: complete derivation

In this section, we derive the vorticity equation using Eqs. (A.6), (A.7) and (A.10), following J. Bao et al. (2022).

**Shifted Maxwellian distribution.** For a shifted Maxwellian distribution:

$$
F_{s0} = n_{s0} \left(\frac{m_s}{2\pi T_{s0}}\right)^{3/2} \exp\left(- \frac{m_s (v_\parallel - u_{s\parallel 0})^2 + 2\mu B_0}{2 T_{s0}}\right), \tag{A.12}
$$

where $u_{\parallel s 0} \ll v_{th,s} = \sqrt{T_s / m_s}$. Applying $\mu$ and $v_\parallel$ as independent variables, the space derivative at constant $\mu$ is:

$$
\begin{aligned}
\left. \nabla F_{s0} \right|_{\mu} = &\frac{\nabla n_{s0}}{n_{s0}} F_{s0} + \left(\frac{m v_\parallel^2 + 2\mu B_0}{2 T_{s0}} - \frac{3}{2}\right) \frac{\nabla T_{s0}}{T_{s0}} F_{s0} \\
&- \frac{\mu \nabla B_0}{T_{s0}} F_{s0} + \frac{m_s (v_\parallel - u_{\parallel s 0}) \nabla u_{\parallel s 0}}{T_s} F_{s0}. \tag{A.13}
\end{aligned}
$$

**Linearized Vlasov equation.** Writing Eq. (A.6) explicitly:

$$
\frac{\partial \delta f_s}{\partial t} + (v_\parallel \mathbf{b}_0 + \mathbf{v}_d) \cdot \nabla \delta f_s + \left(\mathbf{v}_E + \frac{v_\parallel}{B_0} \delta\mathbf{B}\right) \cdot \nabla F_{s0} + \left\langle \dot{v}_\parallel \frac{\partial (F_{s0} + \delta f_s)}{\partial v_\parallel} \right\rangle_v = 0, \tag{A.14}
$$

where

$$
\begin{aligned}
\left\langle \dot{v}_\parallel \frac{\partial (F_{s0} + \delta f_s)}{\partial v_\parallel} \right\rangle_v = &- \frac{1}{m_s B_0} \left(\mathbf{B}_0 + \frac{B_0 v_\parallel}{\Omega_s} \nabla \times \mathbf{b}_0\right) \cdot \mu \nabla B_0 \frac{\partial \delta f_s}{\partial v_\parallel} \\
&- \frac{1}{m_s} \left[ \frac{\mu}{B_0} \delta\mathbf{B} \cdot \nabla B_0 + \frac{Z_s}{B_0} \left(\mathbf{B}_0 + \frac{B_0 v_\parallel}{\Omega_s} \nabla \times \mathbf{b}_0\right) \cdot \nabla \phi + \frac{Z_s}{c} \frac{\partial \delta A_\parallel}{\partial t} \right] \frac{\partial F_{s0}}{\partial v_\parallel}. \tag{A.15}
\end{aligned}
$$

**Transverse potential.** We define the transverse potential $\delta\psi$ to represent $\delta A_\parallel$ as:

$$
\frac{\partial \delta A_\parallel}{\partial t} = - c \mathbf{b}_0 \cdot \nabla \delta\psi. \tag{A.16}
$$

**Perturbed gyrocenter distribution.** The perturbed distribution consists of an adiabatic (potential) part and a kinetic part: $\delta f_s = \delta f_s^A + \delta K_s$, where

$$
\begin{aligned}
\delta f_s^A = &-\frac{Z_s}{T_{s0}} (\phi - \delta\psi) J_0(k_\perp \rho_s) F_{s0} \\
&- \frac{1}{\omega} \frac{Z_s \delta\psi}{m_s \Omega_s} J_0(k_\perp \rho_s) \mathbf{k} \times \mathbf{b}_0 \cdot \left(\nabla F_{s0}|_{\mu} + \frac{\mu \nabla B_0}{T_{s0}} F_{s0}\right) + \delta K_s \\
= &-\frac{Z_s}{T_{s0}} (\phi - \delta\psi) J_0(k_\perp \rho_s) F_{s0} \\
&- \frac{Z_s}{T_{s0}} \delta\psi J_0(k_\perp \rho_s) \frac{\omega_{*ns}}{\omega} \left[ 1 + \eta_s \left(\frac{m v_\parallel^2 + 2\mu B_0}{2 T_{s0}} - \frac{3}{2}\right) \right] F_{s0} + \delta K_s, \tag{A.17}
\end{aligned}
$$

where the diamagnetic frequencies are:

$$
\omega_{*ns} = \frac{c T_{s0}}{Z_s B_0} \mathbf{k} \times \mathbf{b}_0 \cdot \frac{\nabla n_{s0}}{n_{s0}}, \tag{A.18}
$$

$$
\omega_{*Ts} = \frac{c T_{s0}}{Z_s B_0} \mathbf{k} \times \mathbf{b}_0 \cdot \frac{\nabla T_{s0}}{T_{s0}}, \tag{A.19}
$$

and $\eta_s = (\nabla T_{s0} / T_{s0}) / (\nabla n_{s0} / n_{s0})$. The convective effect is isolated to the wave together with the adiabatic response in $\delta f_s^A$, and $\delta K_s$ represents the kinetic response.

**Velocity-space integration (continuity equation).** Integrating the linearized Vlasov equation Eq. (A.14) over velocity space to zeroth order, term by term:

$$
\frac{\partial \langle \delta f_s \rangle_v}{\partial t} = \frac{\partial \langle \delta n_s \rangle}{\partial t}, \tag{A.20}
$$

where $\langle \cdots \rangle_v = \int \cdots dv dR d\xi \, \delta(R + \rho_s - x) / (2\pi)$ is the pull-back operation plus integration.

**Field-line bending term:**
$$
\langle v_\parallel \mathbf{b}_0 \cdot \nabla \delta f_s \rangle_v = \mathbf{B}_0 \cdot \nabla \left(\frac{1}{Z_s} \frac{\langle J_{\parallel s} \rangle}{B_0}\right). \tag{A.21}
$$

**Interchange term from adiabatic response.** The magnetic drift acting on the adiabatic gyrocenter distribution:

$$
\begin{aligned}
\langle \mathbf{v}_d \cdot \nabla \delta f_s^A \rangle_v = &\left\langle \mathbf{v}_d \cdot \nabla \left[ - \frac{Z_s \phi}{T_{s0}} J_0(k_\perp \rho_s) F_{s0} \right] \right\rangle_v \\
&+ \underbrace{\left\langle \mathbf{v}_d \cdot \nabla \left[ \frac{Z_s \delta\psi}{T_{s0}} J_0(k_\perp \rho_s) F_{s0} \right] \right\rangle_v}_{I}
+ \underbrace{\left\langle \mathbf{v}_d \cdot \nabla \left[ - \frac{Z_s \delta\psi}{T_{s0}} J_0(k_\perp \rho_s) \frac{\omega_{*ns}}{\omega} F_{s0} \right] \right\rangle_v}_{II} \\
&+ \underbrace{\left\langle \mathbf{v}_d \cdot \nabla \left[ \frac{Z_s \delta\psi}{T_{s0}} J_0(k_\perp \rho_s) \frac{3}{2} \frac{\omega_{*Ts}}{\omega} F_{s0} \right] \right\rangle_v}_{III} \\
&+ \underbrace{\left\langle \mathbf{v}_d \cdot \nabla \left[ - \frac{Z_s \delta\psi}{T_{s0}} J_0(k_\perp \rho_s) \frac{m_s v_\parallel^2 + 2\mu B_0}{2 T_{s0}} \frac{\omega_{*Ts}}{\omega} F_{s0} \right] \right\rangle_v}_{IV}. \tag{A.22}
\end{aligned}
$$

Evaluating the four terms using Bessel function identities (see Appendix A.5):

$$
\text{Term I} = - \frac{Z_s n_{s0}}{m_s \Omega_s} \frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla \delta\psi \left[ - \Gamma_0(b_s) - (1 - b_s) \Gamma_0(b_s) - b_s \Gamma_1(b_s) \right], \tag{A.23}
$$

$$
\text{Term II} = - \frac{Z_s n_{s0}}{m_s \Omega_s} \frac{\omega_{*ns}}{\omega} \frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla \delta\psi \left[ \Gamma_0(b_s) + (1 - b_s) \Gamma_0(b_s) + b_s \Gamma_1(b_s) \right], \tag{A.24}
$$

$$
\text{Term III} = - \frac{Z_s n_{s0}}{m_s \Omega_s} \frac{\omega_{*Ts}}{\omega} \frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla \delta\psi \left[ - \frac{3}{2} \Gamma_0(b_s) - \frac{3}{2} (1 - b_s) \Gamma_0(b_s) - \frac{3}{2} b_s \Gamma_1(b_s) \right], \tag{A.25}
$$

$$
\text{Term IV} = - \frac{Z_s n_{s0}}{m_s \Omega_s} \frac{\omega_{*Ts}}{\omega} \frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla \delta\psi \left[ 5 \Gamma_0(b_s) - \frac{11}{2} b_s \Gamma_0(b_s) + \frac{9}{2} b_s \Gamma_1(b_s) + 2 b_s^2 (\Gamma_0(b_s) - \Gamma_1(b_s)) \right], \tag{A.26}
$$

where $b_s = k_\perp^2 \rho_{th,s}^2$ and $\rho_{th,s} = \sqrt{T_{s0} / m_s} / \Omega_s$.

Assembling all four terms, the interchange term due to adiabatic gyrocenter response is:

$$
\begin{aligned}
\langle \mathbf{v}_d \cdot \nabla \delta f_s^A \rangle_v = &\left\langle \mathbf{v}_d \cdot \nabla \left[ - \frac{Z_s \phi}{T_{s0}} J_0(k_\perp \rho_s) F_{s0} \right] \right\rangle_v \\
&\underbrace{- 2 \frac{Z_s n_{s0}}{m_s \Omega_s} \frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla \delta\psi \frac{\omega_{*ps}}{\omega}}_{\text{Interchange}} \\
&+ \frac{Z_s n_{s0}}{m_s \Omega_s} \frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla \delta\psi \left[ 2 \Gamma_0 + b_s (\Gamma_1 - \Gamma_0) \right] \\
&- \frac{Z_s n_{s0}}{m_s \Omega_s} \frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla \delta\psi \Bigg\{\frac{\omega_{*ns}}{\omega} \left[ 2 (\Gamma_0 - 1) + b_s (\Gamma_1 - \Gamma_0) \right] \\
&\quad + \frac{\omega_{*Ts}}{\omega} \left[ 2 (b_s - 1)^2 \Gamma_0 - 2 + b_s \Gamma_1 (3 - 2 b_s) \right] \Bigg\}, \tag{A.27}
\end{aligned}
$$

where $\omega_{*ps} = \omega_{*ns} + \omega_{*Ts}$, and $\Gamma_{0,1}$ denotes $\Gamma_{0,1}(b_s)$.

**$E \times B$ drift contribution (diamagnetic drift):**

$$
\begin{aligned}
\left. \langle \mathbf{v}_E \rangle \cdot \nabla F_{0} \right|_{\mu} = &\frac{i c \mathbf{b}_0 \times \mathbf{k} \langle \phi \rangle}{B_0} \cdot \left[ \frac{\nabla n_{s0}}{n_{s0}} + \left(\frac{m v_\parallel^2 + 2\mu B_0}{2 T_{s0}} - \frac{3}{2}\right) \frac{\nabla T_{s0}}{T_{s0}} - \frac{\mu \nabla B_0}{T_{s0}} \right] F_{s0} \\
= &- i \frac{Z_s \phi}{T_{s0}} J_0(k_\perp \rho_s) \omega_{*ns} \left[ 1 + \eta_s \left(\frac{m v_\parallel^2 + 2\mu B_0}{2 T_{s0}} - \frac{3}{2}\right) \right] F_{s0} \\
&+ i \frac{Z_s \phi}{T_{s0}} J_0(k_\perp \rho_s) \frac{\mu \mathbf{b}_0 \times \nabla B_0}{m_s \Omega_s} \cdot \mathbf{k} F_{s0}. \tag{A.28}
\end{aligned}
$$

After velocity-space integration:

$$
\langle \mathbf{v}_E \cdot \nabla F_{s0}|_{\mu} \rangle_v = - i \frac{Z_s \phi}{T_{s0}} n_{s0} \omega_{*ns} \Gamma_0(b_s) + i \frac{Z_s \phi}{T_{s0}} n_{s0} \omega_{*Ts} \left[ b_s \Gamma_0(b_s) - b_s \Gamma_1(b_s) \right]. \tag{A.29}
$$

**Kink drive term ($\delta\mathbf{B}$ convection):**

$$
\left\langle v_\parallel \frac{\delta\mathbf{B}}{B_0} \cdot \nabla F_{s0}|_{\mu} \right\rangle_v = \delta\mathbf{B} \cdot \nabla \left(\frac{1}{Z_s} \frac{\langle J_{\parallel s 0} \rangle}{B_0}\right). \tag{A.30}
$$

**$\dot{v}_\parallel$ term:**

$$
\left\langle \dot{v}_\parallel \frac{\partial (F_{s0} + \delta f_s)}{\partial v_\parallel} \right\rangle_v = - \left\langle (F_{s0} + \delta f_s) \frac{\partial \dot{v}_\parallel}{\partial v_\parallel} \right\rangle_v = \left\langle F_{s0} \frac{Z_s}{m_s} \frac{\nabla \times \mathbf{b}_0}{\Omega_s} \cdot \nabla \phi \, J_0(k_\perp \rho_s) \right\rangle_v. \tag{A.31}
$$

**GTC continuity equation.** Assembling all terms, the continuity equation for species $s$ reads:

$$
\begin{aligned}
\frac{\partial \langle \delta n_s \rangle}{\partial t} &+ \underbrace{\mathbf{B}_0 \cdot \nabla \left(\frac{1}{Z_s} \frac{\langle J_{\parallel s} \rangle}{B_0}\right)}_{\text{Fieldline bending}}
\underbrace{- 2 \frac{Z_s n_{s0}}{m_s \Omega_s} \frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla \delta\psi \frac{\omega_{*ps}}{\omega}}_{\text{Interchange}} \\
&+ \underbrace{\frac{Z_s n_{s0}}{m_s \Omega_s} \frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla \delta\psi \left[ 2 \Gamma_0 + b_s (\Gamma_1 - \Gamma_0) \right]}_{\text{Interchange (high order)}} \\
&\underbrace{- \frac{Z_s n_{s0}}{m_s \Omega_s} \frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla \delta\psi \left\{\frac{\omega_{*ns}}{\omega} [ 2 (\Gamma_0 - 1) + b_s (\Gamma_1 - \Gamma_0) ] + \frac{\omega_{*Ts}}{\omega} [ 2 (b_s - 1)^2 \Gamma_0 - 2 + b_s \Gamma_1 (3 - 2 b_s) ] \right\}}_{\text{Interchange (high order)}} \\
&\underbrace{- i \frac{Z_s \phi}{T_{s0}} n_{s0} \omega_{*ns} \Gamma_0 + i \frac{Z_s \phi}{T_{s0}} n_{s0} \omega_{*Ts} \left[ b_s \Gamma_0 - b_s \Gamma_1 \right]}_{\text{Diamagnetic drift}}
\underbrace{+ \delta\mathbf{B} \cdot \nabla \left(\frac{1}{Z_s} \frac{\langle J_{\parallel s 0} \rangle}{B_0}\right)}_{\text{Kink}} \\
&\underbrace{+ \langle \mathbf{v}_d \cdot \nabla \delta K_s \rangle_v}_{\text{Nonadiabatic response}} = 0. \tag{A.32}
\end{aligned}
$$

**Useful identities.** The following relations are used to rewrite Eq. (A.32):

$$
\frac{Z_s n_{s0}}{m_s \Omega_s} \frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla \delta\psi \frac{\omega_{*ps}}{\omega} = \frac{c^2 n_{s0} T_{s0}}{Z_s B_0^3 \omega} \mathbf{b}_0 \times \nabla B_0 \cdot \nabla \delta\psi \left[ \mathbf{k} \times \mathbf{b}_0 \cdot \left(\frac{\nabla n_{s0}}{n_{s0}} + \frac{\nabla T_{s0}}{T_{s0}}\right) \right],
$$

$$
\frac{Z_s n_{s0}}{m_s \Omega_s} \frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla \delta\psi \frac{\omega_{*ns}}{\omega} = \frac{c^2 n_{s0} T_{s0}}{Z_s B_0^3 \omega} \mathbf{b}_0 \times \nabla B_0 \cdot \nabla \delta\psi \left[ \mathbf{k} \times \mathbf{b}_0 \cdot \frac{\nabla n_{s0}}{n_{s0}} \right],
$$

$$
\frac{Z_s n_{s0}}{m_s \Omega_s} \frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla \delta\psi \frac{\omega_{*Ts}}{\omega} = \frac{c^2 n_{s0} T_{s0}}{Z_s B_0^3 \omega} \mathbf{b}_0 \times \nabla B_0 \cdot \nabla \delta\psi \left[ \mathbf{k} \times \mathbf{b}_0 \cdot \frac{\nabla T_{s0}}{T_{s0}} \right],
$$

$$
\frac{Z_s n_{s0}}{m_s \Omega_s} \frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla \delta\psi = \frac{c n_{s0}}{B_0^2} \mathbf{b}_0 \times \nabla B_0 \cdot \nabla \delta\psi.
$$

**Rewritten continuity equation.** Eq. (A.32) can be rewritten as:

$$
\begin{aligned}
\frac{\partial \langle \delta n_s \rangle}{\partial t} &+ \underbrace{\mathbf{B}_0 \cdot \nabla \left(\frac{1}{Z_s} \frac{\langle J_{\parallel s} \rangle}{B_0}\right)}_{\text{Fieldline bending}}
\underbrace{- 2 \frac{c^2 n_{s0} T_{s0}}{Z_s B_0^3 \omega} \mathbf{b}_0 \times \nabla B_0 \cdot \nabla \delta\psi \left[ \mathbf{k} \times \mathbf{b}_0 \cdot \left(\frac{\nabla n_{s0}}{n_{s0}} + \frac{\nabla T_{s0}}{T_{s0}}\right) \right]}_{\text{Interchange}} \\
&+ \underbrace{\frac{c n_{s0}}{B_0^2} \mathbf{b}_0 \times \nabla B_0 \cdot \nabla \delta\psi \left[ 2 \Gamma_0 + b_s (\Gamma_1 - \Gamma_0) \right]}_{\text{Interchange (high order)}} \\
&- \underbrace{\frac{c^2 n_{s0} T_{s0}}{Z_s B_0^3 \omega} \mathbf{b}_0 \times \nabla B_0 \cdot \nabla \delta\psi (\mathbf{k} \times \mathbf{b}_0) \cdot \left\{\frac{\nabla n_{s0}}{n_{s0}} [ 2 (\Gamma_0 - 1) + b_s (\Gamma_1 - \Gamma_0) ] + \frac{\nabla T_{s0}}{T_{s0}} [ 2 (b_s - 1)^2 \Gamma_0 - 2 + b_s \Gamma_1 (3 - 2 b_s) ] \right\}}_{\text{Interchange (high order)}} \\
&\underbrace{- i \frac{Z_s \phi}{T_{s0}} n_{s0} \omega_{*ns} \Gamma_0 + i \frac{Z_s \phi}{T_{s0}} n_{s0} \omega_{*Ts} \left[ b_s \Gamma_0 - b_s \Gamma_1 \right]}_{\text{Diamagnetic drift}}
\underbrace{+ \delta\mathbf{B} \cdot \nabla \left(\frac{1}{Z_s} \frac{\langle J_{\parallel s 0} \rangle}{B_0}\right)}_{\text{Kink}} \\
&\underbrace{+ \langle \mathbf{v}_d \cdot \nabla \delta K_s \rangle_v}_{\text{Nonadiabatic response}} = 0. \tag{A.33}
\end{aligned}
$$

**Parallel current relation.** From Eqs. (A.10) and (A.16):

$$
\sum_s \frac{\langle J_{\parallel s} \rangle}{B_0} = i \frac{c^2}{4\pi \omega} \frac{1}{B_0} \nabla_\perp^2 (\mathbf{b}_0 \cdot \nabla \delta\psi). \tag{A.34}
$$

**Complete gyrokinetic vorticity equation.** Eqs. (A.7), (A.33) and (A.34) yield the vorticity equation:

$$
\begin{aligned}
&\underbrace{\mathbf{B}_0 \cdot \nabla \left[ \frac{1}{B_0} \nabla_\perp^2 (\mathbf{b}_0 \cdot \nabla \delta\psi) \right]}_{\text{Fieldline bending}}
\underbrace{- \frac{\omega^2}{V_A^2} \left[ \frac{1}{\rho_{thi}^2} \frac{n_{i0}}{n_0} (1 - \Gamma_0(b_i)) + \frac{1}{\rho_{thf}^2} \frac{m_f}{m_i} \frac{n_{f0}}{n_0} (1 - \Gamma_0(b_f)) \right] \phi}_{\text{Inertia}} \\
&\underbrace{- \frac{\omega^2}{V_A^2} \left[ \frac{1}{\rho_{thi}^2} \frac{n_{i0}}{n_0} \frac{\omega_{*ni}}{\omega} \Gamma_0(b_i) - \frac{1}{\rho_{thi}^2} \frac{n_{i0}}{n_0} \frac{\omega_{*Ti}}{\omega} (b_i \Gamma_0(b_i) - b_i \Gamma_1(b_i)) \right] \phi}_{\text{Thermal ion diamagnetic drift}} \\
&\underbrace{- \frac{\omega^2}{V_A^2} \frac{1}{\rho_s^2} \frac{m_p}{m_i} \frac{\omega_{*ne}}{\omega} \phi}_{\text{Electron diamagnetic drift}} \\
&\underbrace{- \frac{\omega^2}{V_A^2} \left[ \frac{1}{\rho_{thf}^2} \frac{m_f}{m_i} \frac{n_{f0}}{n_0} \frac{\omega_{*nf}}{\omega} \Gamma_0(b_f) - \frac{1}{\rho_{thf}^2} \frac{m_f}{m_i} \frac{n_{f0}}{n_0} \frac{\omega_{*Tf}}{\omega} (b_f \Gamma_0(b_f) - b_f \Gamma_1(b_f)) \right] \phi}_{\text{EP diamagnetic drift}} \\
&\underbrace{- \frac{4\pi i \omega}{c B_0} \mathbf{b}_0 \times \boldsymbol{\kappa} \cdot \nabla \delta\psi \left\{ Z_i n_{i0} [ 2 \Gamma_0(b_i) + b_i (\Gamma_1(b_i) - \Gamma_0(b_i)) ] + Z_f n_{f0} [ 2 \Gamma_0(b_f) + b_f (\Gamma_1(b_f) - \Gamma_0(b_f)) ] - 2 e n_0 \right\}}_{\text{Interchange with adiabatic pressure (only FLR effect)}} \\
&\underbrace{+ \frac{8\pi}{B_0^2} \mathbf{b}_0 \times \boldsymbol{\kappa} \cdot \nabla (\nabla \delta\psi \times \mathbf{b}_0 \cdot \nabla \mathbb{P}_0)}_{\text{Interchange}}
\underbrace{- \frac{4\pi}{c} \nabla (\mathbf{b}_0 \cdot \nabla \delta\psi) \times \mathbf{b}_0 \cdot \nabla \left(\frac{J_{\parallel 0}}{B_0}\right)}_{\text{Kink}} \\
&\underbrace{- \frac{4\pi i \omega}{c^2} \sum_s Z_s \langle J_0 \mathbf{v}_d \cdot \nabla \delta K_s \rangle_v}_{\text{Nonadiabatic effect}} = 0, \tag{A.35}
\end{aligned}
$$

where $\rho_{thi} = \sqrt{T_i / m_i} / (Z_i B_0 / c m_i)$ and $\rho_{thf} = \sqrt{T_f / m_f} / (Z_f B_0 / c m_f)$ are the thermal ion and EP thermal cyclotron radii, and $\rho_s = \sqrt{T_e / m_p} / (e B_0 / c m_p)$ is the proton cyclotron radius.

Considering the quasi-neutrality condition $Z_i n_{i0} + Z_f n_{f0} - e n_0 = 0$, the electron drift term cancels with part of thermal ion and EP drifts. Thus Eq. (A.35) simplifies to:

$$
\begin{aligned}
&\underbrace{\mathbf{B}_0 \cdot \nabla \left[ \frac{1}{B_0} \nabla_\perp^2 (\mathbf{b}_0 \cdot \nabla \delta\psi) \right]}_{\text{Fieldline bending}}
\underbrace{- \frac{\omega^2}{V_A^2} \left[ \frac{1}{\rho_{thi}^2} \frac{n_{i0}}{n_0} (1 - \Gamma_0(b_i)) + \frac{1}{\rho_{thf}^2} \frac{m_f}{m_i} \frac{n_{f0}}{n_0} (1 - \Gamma_0(b_f)) \right] \phi}_{\text{Inertia}} \\
&\underbrace{- \frac{\omega^2}{V_A^2} \left[ \frac{1}{\rho_{thi}^2} \frac{n_{i0}}{n_0} \frac{\omega_{*ni}}{\omega} (\Gamma_0(b_i) - 1) - \frac{1}{\rho_{thi}^2} \frac{n_{i0}}{n_0} \frac{\omega_{*Ti}}{\omega} (b_i \Gamma_0(b_i) - b_i \Gamma_1(b_i)) \right] \phi}_{\text{Thermal ion diamagnetic drift (only FLR effect)}} \\
&\underbrace{- \frac{\omega^2}{V_A^2} \left[ \frac{1}{\rho_{thf}^2} \frac{m_f}{m_i} \frac{n_{f0}}{n_0} \frac{\omega_{*nf}}{\omega} (\Gamma_0(b_f) - 1) - \frac{1}{\rho_{thf}^2} \frac{m_f}{m_i} \frac{n_{f0}}{n_0} \frac{\omega_{*Tf}}{\omega} (b_f \Gamma_0(b_f) - b_f \Gamma_1(b_f)) \right] \phi}_{\text{EP diamagnetic drift (only FLR effect)}} \\
&\underbrace{- \frac{4\pi i \omega}{c B_0} \mathbf{b}_0 \times \boldsymbol{\kappa} \cdot \nabla \delta\psi \left\{ Z_i n_{i0} [ 2 (\Gamma_0(b_i) - 1) + b_i (\Gamma_1(b_i) - \Gamma_0(b_i)) ] + Z_f n_{f0} [ 2 (\Gamma_0(b_f) - 1) + b_f (\Gamma_1(b_f) - \Gamma_0(b_f)) ] \right\}}_{\text{Interchange with adiabatic pressure (only FLR effect)}} \\
&\underbrace{+ \frac{8\pi}{B_0^2} \mathbf{b}_0 \times \boldsymbol{\kappa} \cdot \nabla (\nabla \delta\psi \times \mathbf{b}_0 \cdot \nabla \mathbb{P}_0)}_{\text{Interchange with convective pressure}}
\underbrace{- \frac{4\pi}{c} \nabla (\mathbf{b}_0 \cdot \nabla \delta\psi) \times \mathbf{b}_0 \cdot \nabla \left(\frac{J_{\parallel 0}}{B_0}\right)}_{\text{Kink}} \\
&\underbrace{- \frac{4\pi i \omega}{c^2} \sum_s Z_s \langle J_0 \mathbf{v}_d \cdot \nabla \delta K_s \rangle_v}_{\text{Nonadiabatic effect}} = 0, \tag{A.36}
\end{aligned}
$$

where the generalized equilibrium pressure in the GK framework is:

$$
\begin{aligned}
\nabla \mathbb{P}_0 = &\nabla P_{i0} + T_{i0} \nabla n_{i0} \left[ (\Gamma_0(b_i) - 1) + \frac{1}{2} b_i (\Gamma_1(b_i) - \Gamma_0(b_i)) \right] \\
&+ n_{i0} \nabla T_{i0} \left[ (b_i - 1)^2 \Gamma_0(b_i) - 1 + \frac{1}{2} b_i \Gamma_1(b_i) (3 - 2 b_i) \right] \\
&+ \nabla P_{f0} + T_{f0} \nabla n_{f0} \left[ (\Gamma_0(b_f) - 1) + \frac{b_f}{2} (\Gamma_1(b_f) - \Gamma_0(b_f)) \right] \\
&+ n_{f0} \nabla T_{f0} \left[ (b_f - 1)^2 \Gamma_0(b_f) - 1 + \frac{b_f}{2} \Gamma_1(b_f) (3 - 2 b_f) \right] \\
&+ \nabla P_{e0}. \tag{A.37}
\end{aligned}
$$

**Non-adiabatic kinetic response.** The gyrokinetic equation for the non-adiabatic distribution function $\delta K_s$ is:

$$
\begin{aligned}
\frac{\partial \delta K_s}{\partial t} + (v_\parallel \mathbf{b}_0 + \mathbf{v}_d) \cdot \nabla \delta K_s = &- i \frac{Z_s}{T_s} \omega (\delta\phi - \delta\psi) J_0 F_0 + i \frac{Z_s}{T_s} \omega_{*ps} (\delta\phi - \delta\psi) J_0 F_0 \\
&- \frac{Z_s}{T_s} \mathbf{v}_d \cdot \nabla \delta\psi J_0 F_0 + \frac{Z_s}{T_s} \frac{\omega_{*ps}}{\omega} \mathbf{v}_d \cdot \nabla \delta\psi J_0 F_0. \tag{A.38}
\end{aligned}
$$

The formal solution is:

$$
\delta K_s = \frac{1}{\omega - k_\parallel v_\parallel - \omega_d} \Bigg[ \frac{Z_s}{T_s} \omega (\delta\phi - \delta\psi) J_0 F_0 - \frac{Z_s}{T_s} \omega_{*ps} (\delta\phi - \delta\psi) J_0 F_0 - i \frac{Z_s}{T_s} \mathbf{v}_d \cdot \nabla \delta\psi J_0 F_0 + i \frac{Z_s}{T_s} \frac{\omega_{*ps}}{\omega} \mathbf{v}_d \cdot \nabla \delta\psi J_0 F_0 \Bigg]. \tag{A.39}
$$

The kinetic particle compression (KPC) term in Eq. (A.36) is approximated as:

$$
-\frac{4\pi i \omega}{c^2} \sum_s Z_s \langle \mathbf{v}_d \cdot \nabla \delta K_s \rangle_v \approx 4 \frac{v_{ts}^2}{V_A^2} \frac{n_s}{n_0} \frac{m_s}{m_i} \delta\psi \left(\frac{\mathbf{b}_0 \times \nabla B_0}{B_0} \cdot \nabla\right)^2 \left[ \left(1 - \frac{\omega_{*ns}}{\omega}\right) F - \frac{\omega_{*Ts}}{\omega} G \right], \tag{A.40}
$$

where $v_{ts} = \sqrt{T_s / m_s}$, and $F$ and $G$ are functions of $\xi = \omega / (|k_\parallel| v_{ts})$:

$$
F = \xi^2 \left(\xi^2 + \frac{3}{2}\right) + \xi \left(\xi^4 + \xi^2 + \frac{1}{2}\right) Z(\xi), \quad G = \xi^2 \left(\xi^4 + \xi^2 + 2\right) + \xi \left(\xi^6 + \frac{1}{2} \xi^4 + \xi^2 + \frac{3}{4}\right) Z(\xi),
$$

with $Z(\xi)$ being the plasma dispersion function. For thermal ions, $\xi_i \gg 1$, then $F \approx -7/4$ and $G \approx -7/2$.

### A.3.3 Simplified GTC vorticity equation (small-$b$ expansion)

Using Taylor expansion for small parameter $b < 1$:

$$
\Gamma_0(b) = I_0(b) e^{-b} \approx 1 - b + \frac{3}{4} b^2, \quad \Gamma_1(b) = I_1(b) e^{-b} \approx \frac{b}{2} - \frac{b^2}{2}. \tag{A.41}
$$

Eq. (A.36) simplifies to:

$$
\begin{aligned}
&\underbrace{\frac{\omega^2}{V_A^2} \left\{\frac{n_{i0}}{n_0} \left[ 1 - \frac{\omega_{*pi}}{\omega} + \frac{3}{4} b_i \left(-1 + \frac{\omega_{*pi}}{\omega} + \frac{\omega_{*Ti}}{\omega}\right) \right] + \frac{m_f}{m_i} \frac{n_{f0}}{n_0} \left[ 1 - \frac{\omega_{*pf}}{\omega} + \frac{3}{4} b_f \left(-1 + \frac{\omega_{*pf}}{\omega} + \frac{\omega_{*Tf}}{\omega}\right) \right] \right\} \nabla_\perp^2 \phi}_{\text{Inertia}} \\
&+ \underbrace{\mathbf{B}_0 \cdot \nabla \left[ \frac{1}{B_0} \nabla_\perp^2 (\mathbf{b}_0 \cdot \nabla \delta\psi) \right]}_{\text{Fieldline bending}}
\underbrace{+ \frac{8\pi}{B_0^2} \mathbf{b}_0 \times \boldsymbol{\kappa} \cdot \nabla (\nabla \delta\psi \times \mathbf{b}_0 \cdot \nabla \mathbb{P}_0)}_{\text{Interchange with convective pressure}} \\
&\underbrace{- \frac{4\pi}{c} \nabla (\mathbf{b}_0 \cdot \nabla \delta\psi) \times \mathbf{b}_0 \cdot \nabla \left(\frac{J_{\parallel 0}}{B_0}\right)}_{\text{Kink}}
\underbrace{+ \frac{8\pi i \omega}{c B_0} \mathbf{b}_0 \times \boldsymbol{\kappa} \cdot \nabla \delta\psi \left(\frac{3}{2} b_i Z_i n_{i0} + \frac{3}{2} b_f Z_f n_{f0}\right)}_{\text{Interchange with adiabatic pressure (only FLR effect)}} = 0, \tag{A.42}
\end{aligned}
$$

where the simplified generalized equilibrium pressure is:

$$
\nabla \mathbb{P}_0 = \nabla P_{i0} + \nabla P_{f0} + \nabla P_{e0} - \frac{3}{2} b_i (\nabla P_{i0} + n_{i0} \nabla T_{i0}) - \frac{3}{2} b_f (\nabla P_{f0} + n_{f0} \nabla T_{f0}). \tag{A.43}
$$

The complete vorticity equation including the compressible kinetic effect is:

$$
\begin{aligned}
&\underbrace{\frac{\omega^2}{V_A^2} \left\{\frac{n_{i0}}{n_0} \left[ 1 - \frac{\omega_{*pi}}{\omega} + \frac{3}{4} b_i \left(-1 + \frac{\omega_{*pi}}{\omega} + \frac{\omega_{*Ti}}{\omega}\right) \right] + \frac{m_f}{m_i} \frac{n_{f0}}{n_0} \left[ 1 - \frac{\omega_{*pf}}{\omega} + \frac{3}{4} b_f \left(-1 + \frac{\omega_{*pf}}{\omega} + \frac{\omega_{*Tf}}{\omega}\right) \right] \right\} \nabla_\perp^2 \phi}_{\text{Inertia}} \\
&+ \underbrace{\mathbf{B}_0 \cdot \nabla \left[ \frac{1}{B_0} \nabla_\perp^2 (\mathbf{b}_0 \cdot \nabla \delta\psi) \right]}_{\text{Fieldline bending}}
\underbrace{- \frac{4\pi}{c} \nabla (\mathbf{b}_0 \cdot \nabla \delta\psi) \times \mathbf{b}_0 \cdot \nabla \left(\frac{J_{\parallel 0}}{B_0}\right)}_{\text{Kink}} \\
&\underbrace{+ \frac{8\pi}{B_0^2} \mathbf{b}_0 \times \boldsymbol{\kappa} \cdot \nabla (\nabla \delta\psi \times \mathbf{b}_0 \cdot \nabla \mathbb{P}_0)}_{\text{Interchange with convective pressure}}
\underbrace{- \frac{4\pi i \omega}{c^2} \sum_s Z_s \langle J_0 \mathbf{v}_d \cdot \nabla \delta K_s \rangle_v}_{\text{Compressible kinetic effect}} = 0. \tag{A.44}
\end{aligned}
$$

### A.3.4 M3D-C1-K vorticity equation: complete term-by-term derivation

The starting point is the M3D-C1-K perpendicular momentum equation (Chang Liu et al., *J. Plasma Phys.* 88, 905880610, 2022, Eq. 2.1):

$$
\rho \left( \frac{\partial \mathbf{v}}{\partial t} + \mathbf{v} \cdot \nabla \mathbf{v} \right) = \mathbf{J} \times \mathbf{B} - \nabla \cdot \mathbf{P}_{tot}. \tag{A.45}
$$

Here $\rho$ is the total ion mass density, $\mathbf{v}$ the MHD fluid velocity, $\mathbf{J}$ the plasma current density, $\mathbf{B}$ the magnetic field, and $\mathbf{P}_{tot} = \mathbf{P}_i + \mathbf{P}_f + \mathbf{P}_e$ the total pressure tensor. In the kinetic-MHD hybrid formulation, $\mathbf{P}_i$ and $\mathbf{P}_f$ are obtained from PIC marker moments (Eqs. A.29–A.34), while $p_e$ is a scalar fluid quantity.

**Linearization.** Linearizing about a static equilibrium, with $\mathbf{v} = \mathbf{v}_0 + \mathbf{v}_1$, $\mathbf{B} = \mathbf{B}_0 + \mathbf{B}_1$, $\mathbf{J} = \mathbf{J}_0 + \mathbf{J}_1$, $\mathbf{P}_{tot} = \mathbf{P}_0 + \mathbf{P}_1$, and retaining first-order terms:

$$
\rho_0 \frac{\partial \mathbf{v}_1}{\partial t} + \rho_0 (\mathbf{v}_0 \cdot \nabla \mathbf{v}_1) + \rho_0 (\mathbf{v}_1 \cdot \nabla \mathbf{v}_0) \approx \mathbf{J}_1 \times \mathbf{B}_0 + \mathbf{J}_0 \times \mathbf{B}_1 - \nabla \cdot \mathbf{P}_1. \tag{A.46}
$$

**Vorticity projection.** The vorticity projection operator $\nabla \cdot \left( \frac{\mathbf{B}_0}{B_0^2} \times [\cdots] \right)$ applied to Eq. (A.46), together with the drift approximation $\mathbf{v}_1 \approx \mathbf{v}_E = -\nabla_\perp \phi \times \mathbf{B}_0 / B_0^2$, yields five contributions:

$$
\begin{aligned}
&\underbrace{\nabla \cdot \left[ \frac{\rho_0}{B_0^2} \left( \frac{\partial}{\partial t} + \mathbf{v}_0 \cdot \nabla \right) \nabla_\perp \phi \right]}_{\text{1. Inertia + Doppler}}
+ \underbrace{\nabla \cdot \left[ \frac{\rho_0}{B_0^2} \mathbf{B}_0 \times (\mathbf{v}_E \cdot \nabla \mathbf{v}_0) \right]}_{\text{2. Shear Flow (KH)}} \\
&+ \underbrace{\mathbf{B}_0 \cdot \nabla \left( \frac{J_{\parallel 1}}{B_0} \right)}_{\text{3. Field Line Bending}}
+ \underbrace{\nabla \cdot \left[ \frac{\mathbf{B}_0}{B_0^2} \times (\mathbf{J}_0 \times \mathbf{B}_1) \right]}_{\text{4. Kink Drive}}
+ \underbrace{\nabla \cdot \left[ \frac{\mathbf{B}_0 \times \nabla \cdot \mathbf{P}_{tot,1}}{B_0^2} \right]}_{\text{5. Pressure / Kinetic}} = 0. \tag{A.47}
\end{aligned}
$$

**Individual term evaluations.** For a static equilibrium ($\mathbf{v}_0 = 0$), the inertia term (M3D.4) reduces to $\mathcal{T}_{\text{inert}} = \nabla \cdot ( \frac{\mathbf{B}_0}{B_0^2} \times \rho_0 \frac{\partial \mathbf{v}_1}{\partial t} ) = - \nabla \cdot ( \frac{\rho_0}{B_0^2} \frac{\partial \nabla_\perp \phi}{\partial t} )$. When equilibrium rotation is retained, this acquires the Doppler shift $\mathcal{T}_{\text{Doppler}} = - \nabla \cdot ( \frac{\rho_0}{B_0^2} \mathbf{v}_0 \cdot \nabla (\nabla_\perp \phi) )$ and the Kelvin-Helmholtz drive $\mathcal{T}_{\text{KH}} = \nabla \cdot [ \frac{\rho_0}{B_0^2} \mathbf{B}_0 \times ( ( - \frac{\nabla_\perp \phi \times \mathbf{B}_0}{B_0^2} ) \cdot \nabla \mathbf{v}_0 ) ]$.

The field-line bending term (M3D.7) follows from $\nabla \cdot \mathbf{J}_1 = 0$, which implies $\nabla \cdot \mathbf{J}_{\perp 1} = -\mathbf{B}_0 \cdot \nabla (J_{\parallel 1} / B_0)$, giving $\mathcal{T}_{\text{bend}} = \nabla \cdot \mathbf{J}_{\perp 1} = - \mathbf{B}_0 \cdot \nabla ( J_{\parallel 1} / B_0 )$. This term is identical in structure to the GTC counterpart.

The kink drive (M3D.8)–(M3D.9) is $\mathcal{T}_{\text{kink}} = \nabla \cdot ( \frac{\mathbf{B}_0}{B_0^2} \times (\mathbf{J}_0 \times \mathbf{B}_1) ) = \nabla \cdot \frac{\mathbf{J}_0 [\mathbf{B}_0 \cdot \mathbf{B}_1] - \mathbf{B}_1 [\mathbf{B}_0 \cdot \mathbf{J}_0]}{B_0^2}$. In the reduced-MHD limit ($\delta B_\parallel = 0$), this simplifies to $\delta\mathbf{B}_\perp \cdot \nabla (J_{\parallel 0} / B_0)$, proportional to the radial gradient of the equilibrium parallel current.

The pressure/kinetic force (M3D.10)–(M3D.11) is evaluated by expanding the pressure tensor in CGL form $\mathbf{P}_1 = P_{\perp 1} \mathbf{I} + (P_{\parallel 1} - P_{\perp 1}) \mathbf{b}_0 \mathbf{b}_0$:

$$
\mathcal{T}_{\text{press}} = -\nabla \cdot \left( \frac{\mathbf{B}_0}{B_0^2} \times (\nabla \cdot \mathbf{P}_1) \right) = \nabla \cdot \left( \frac{\mathbf{b}_0 \times \nabla B_0}{B_0^2} \cdot \nabla (\delta P_{\perp 1} + \delta P_{\parallel 1}) \right) + \nabla \cdot \left( \frac{\nabla \times \mathbf{B}_0}{B_0^2} \cdot \nabla \delta P_{\parallel 1} \right) + \cdots.
$$

In the isotropic limit ($\delta P_{\perp 1} = \delta P_{\parallel 1} = \delta p_1$), this reduces to the familiar interchange drive $\propto \nabla p_1 \cdot (\mathbf{b}_0 \times \boldsymbol{\kappa}) / B_0$.

**Assembled M3D-C1-K vorticity equation (static equilibrium):**

$$
\nabla \cdot \left[ \frac{\rho_0}{B_0^2} \frac{\partial}{\partial t} \nabla_\perp \phi \right] + \mathbf{B}_0 \cdot \nabla \left( \frac{J_{\parallel 1}}{B_0} \right) + \nabla \cdot \left[ \frac{\mathbf{B}_0}{B_0^2} \times (\mathbf{J}_0 \times \mathbf{B}_1) \right] + \nabla \cdot \left[ \frac{\mathbf{B}_0 \times \nabla \cdot \mathbf{P}_{tot,1}}{B_0^2} \right] = 0. \tag{A.48}
$$

**Diamagnetic drift correction.** With the ion diamagnetic drift $\mathbf{v}_{*p} = \frac{c}{Z_i B_0} \mathbf{b}_0 \times \nabla P_{i0} / n_{i0}$, the corrected M3D-C1-K Drift-MHD vorticity equation is:

$$
\begin{aligned}
&\underbrace{\nabla \cdot \left[ \frac{\rho_0}{B_0^2} \left( \frac{\partial}{\partial t} + \mathbf{v}_{*p} \cdot \nabla \right) \nabla_\perp \phi \right]}_{\text{Inertia + Diamagnetic}} + \underbrace{\mathbf{B}_0 \cdot \nabla \left( \frac{J_{\parallel 1}}{B_0} \right)}_{\text{Field-line bending}} \\
&+ \underbrace{\nabla \cdot \left[ \frac{\mathbf{B}_0}{B_0^2} \times (\mathbf{J}_0 \times \mathbf{B}_1) \right]}_{\text{Kink drive}} + \underbrace{\nabla \cdot \left[ \frac{\mathbf{B}_0 \times \nabla \cdot \mathbf{P}_{tot,1}}{B_0^2} \right]}_{\text{Pressure / Kinetic}} = 0. \tag{A.49}
\end{aligned}
$$

### A.3.5 Summary of comparison between GTC and M3D-C1-K vorticity equations

Comparing the GTC gyrokinetic vorticity equation (A.36) with the M3D-C1-K vorticity equation (A.47)–(A.49), the following systematic correspondences are established. The field line bending terms are strictly identical between both formulations. With the $\delta B_\parallel$ correction applied to GTC, the kink drive terms are also strictly identical. In the inertia term, GTC includes a fully kinetic polarization current with FLR corrections whereas M3D-C1-K uses the fluid polarization current, a difference that has minor impact during the linear phase. The interchange terms are strictly identical at leading order; higher-order FLR terms in GTC correspond to kinetic pressure corrections in M3D-C1-K, with similarly minor impact on the linear phase. Regarding equilibrium flow, the GTC linear vorticity equation does not include equilibrium flow effects, while M3D-C1-K naturally incorporates Doppler shift and shear flow (Kelvin-Helmholtz and PVG) effects, enabling the treatment of plasma rotation. Finally, GTC intrinsically contains the diamagnetic drift term whereas M3D-C1-K lacks it in its standard formulation; after adding the $\mathbf{v}_{*p} \cdot \nabla$ correction (Eq. A.49), the residual difference is merely the FLR correction of the temperature gradient.


### A.3.6 Useful Bessel function identities

The following identities are used throughout the derivation (see J. Bao et al. 2022):

$$
\int_0^{\infty} x e^{-x^2/2} J_p^2(\sqrt{b_s} x) dx = e^{-b_s} I_p(b_s) = \Gamma_p(b_s), \tag{A.50}
$$

$$
\int_0^{\infty} x^3 e^{-x^2/2} J_p^2(\sqrt{b_s} x) dx = 2 e^{-b_s} \left[ (1 - b_s + p) I_p(b_s) + b_s I_{p+1}(b_s) \right] \equiv G_p(b_s), \tag{A.51}
$$

$$
\begin{aligned}
\int_0^{\infty} x^5 e^{-x^2/2} J_p^2(\sqrt{b_s} x) dx = &\, 4 G_p(b_s) + 2p G_p(b_s) - 4 b_s [\Gamma_p(b_s) - \Gamma_{p+1}(b_s)] \\
&+ 2 b_s [G_{p+1}(b_s) - G_p(b_s)]. \tag{A.52}
\end{aligned}
$$

# References
[1] Z.X. Liu, W.L. Ge, F. Wang, et al., Nucl. Fusion, 60 (2020) 122001.
[2] W. Ge, Z.X. Wang, F. Wang, et al., Nucl. Fusion, 63 (2023) 016007.
[3] X. Zhang, M.Q. Wu, G. Li, et al., Phys. Lett. A, 462 (2023) 128646.
[4] Y.Q. Chu, H.Q. Liu, S.B. Zhang, et al., Plasma Phys. Control. Fusion, 63 (2021) 105003.
[5] L. Yu, G.S. Li, M.Q. Wu, et al., Plasma Phys. Control. Fusion, 66 (2024) 115006.
[6] X.X. He, L.W. Yan, D.L. Yu, et al., Plasma Phys. Control. Fusion, 64 (2022) 015007.
[7] W. Deng, Y. Liu, W.L. Ge, et al., Phys. Plasmas, 29 (2022) 102106.
[8] X.T. Ding, W. Chen, Plasma Sci. Technol., 20 (2018) 094008.
[9] P.W. Shi, W. Chen, X.R. Duan, Chin. Phys. Lett., 38 (2021) 035202.
[10] K. McGuire et al., Phys. Rev. Lett., 50 (1983) 891.
[11] L. Chen, R.B. White, M.N. Rosenbluth, Phys. Rev. Lett., 52 (1984) 1122.
[12] R. Nazikian et al., Phys. Plasmas, 3 (1996) 593-605.
[13] P. Buratti et al., Nucl. Fusion, 52 (2012) 023006.
[14] G. Matsunaga et al., Phys. Rev. Lett., 103 (2009) 045001.
[15] W.W. Heidbrink, G. Sager, Nucl. Fusion, 30 (1990) 1015.
[16] W. Lee et al., Phys. Plasmas, 30 (2023) 022502.
[17] S. Günter et al., Nucl. Fusion, 41 (2001) 1283.
[18] T. Matsumoto et al., Phys. Plasmas, 10 (2003) 195.
[19] T. Matsumoto, J. Plasma Fusion Res., 75 (1999).
[20] G. Brochard et al., Phys. Rev. Lett., 132 (2024) 075101.
[21] Z. Li, X. Wang, X. Wang, Chin. Phys. B, 25 (2015) 015203.
[22] C. Wahlberg et al., Phys. Plasmas, 7 (2000) 2226.
[23] W. Kerner et al., Phys. Rev. Lett., 44 (1980) 536.
[24] B. Hu et al., Phys. Plasmas, 13 (2006) 112508.
[25] X. Bai et al., Nucl. Fusion, 64 (2024) 046011.
[26] E. Joffrin et al., Plasma Phys. Control. Fusion, 44 (2002) 1739.
[27] F. Pegoraro et al., Phys. Fluids B, 2 (1989) 927.
[28] L.J. Zheng, M. Tessarotto, Phys. Plasmas, 1 (1994) 1798.
[29] S.C. Cowley et al., Phys. Fluids, 29 (1986) 3230.
[30] J.W. Connor et al., Nucl. Fusion, 52 (2012) 103004.
[31] L. Chen, F. Zonca, Rev. Mod. Phys., 88 (2016) 015008.
