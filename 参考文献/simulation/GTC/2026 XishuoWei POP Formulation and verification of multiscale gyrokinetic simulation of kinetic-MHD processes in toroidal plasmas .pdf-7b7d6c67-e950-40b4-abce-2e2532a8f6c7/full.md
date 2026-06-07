RESEARCH ARTICLE | APRIL 06 2026

# Formulation and verification of multiscale gyrokinetic simulation of kinetic-MHD processes in toroidal plasmas

![](images/f660b50ad26683896b513bc65f167d2aaa35ffae59b43bb8d7632ccf86df3407.jpg)

Xishuo Wei  ; Pengfei Liu ; Gyungjin Choi ; Guillaume Brochard ; Jian Bao ; Javier H. Nicolau ; Yuehao Ma ; Haotian Chen ; Handi Huang ; Shuying Sun ; Yangyang Yu ; Ethan Green ; Fernando Eizaguirre ; Zhihong Lin

![](images/887f60e2eb874577a4ae9f83dd98a4c90adc73d99f75690879655c73352bdfd4.jpg)

Check for updates

Phys. Plasmas 33, 043901 (2026)

https://doi.org/10.1063/5.0313923

![](images/7a5e029e800699d12e8f2d45a4a4723ec2b74b4ba98aa7d93dd703d4523411d9.jpg)  
View Online

![](images/317acb9461610259106aa5d29a14c50e925fcb36a23c263b8d46297eeeef1add.jpg)  
Export Citation

# Articles You May Be Interested In

Active control of electron cyclotron emission radiometer channel frequencies for improved electron temperature measurements

Rev. Sci. Instrum. (March 2021)

Gyrokinetic simulations of turbulence-driven magnetic islands in toroidal geometry

Phys. Plasmas (May 2026)

Large-database cross-verification and validation of tokamak transport models using baselines for comparison

Phys. Plasmas (April 2024)

![](images/8bb34d2e2ed1abbedd8129aa3bafc3944e827fbee263be85dd4f00da7d1ac6ba.jpg)

<details>
<summary>natural_image</summary>

Abstract digital artwork with flowing blue light streaks on black background, no text or symbols present
</details>

# AIP Advances

Why Publish With Us?

![](images/8fcb16ca2d4de750a091afa7adcf09df797d73b2fb6dc6b84e2e63ed5bb383ff.jpg)  
21DAYS average time to1st decision

![](images/c6db779f69b95647f90e904f2a3ca69083fadb2269bbd664d5572703b658714e.jpg)  
OVER 4 MILLION views in the last year

![](images/572bfbaad706dbd9b38c2a0fbf8c098d2e221d002045a9beebda7740291479a2.jpg)  
INCLUSIVE scope

Learn More

![](images/892e79e89b8092d91c1b32a46f38ae5dad0954853c01a1bf76c522022e546405.jpg)  
AIP Publishing

# Formulation and verification of multiscale gyrokinetic simulation of kinetic-MHD processes in toroidal plasmas

Cite as: Phys. Plasmas 33, 043901 (2026); doi: 10.1063/5.0313923

Submitted: 25 November 2025 . Accepted: 13 March 2026 .

Published Online: 6 April 2026

![](images/0094423806673008aa3f85f41577e39109119a3dba2e86ff330587e555cc99ea.jpg)

![](images/881d66eb9f9113ebb644afec795bef9f210307b55dfff74f73971e9376b3fe59.jpg)  
Export Citation

![](images/9941ffedb1a7507cca54823d72531a71162c8934d2f92aea425b2ae3a28602f5.jpg)

Xishuo Wei,1,a) Pengfei Liu,2 Gyungjin Choi,3 Guillaume Brochard,4 Jian Bao,2 Javier H. Nicolau,5 Yuehao Ma,6 Haotian Chen,7 Handi Huang,1 Shuying Sun,7 Yangyang Yu,1 Ethan Green,1 Fernando Eizaguirre,1 and Zhihong Lin1,b)

# AFFILIATIONS

1 Department of Physics and Astronomy, UC Irvine, Irvine, California 92697, USA   
2 Institute of Physics, Chinese Academy of Sciences, Beijing 100190, China   
3 Department of Nuclear and Quantum Engineering, KAIST, Daejeon 34141, Republic of Korea   
4 Aix-Marseille Université, CNRS PIIM, UMR 7345, Marseille, France   
5 San Diego Supercomputer Center, University of California, San Diego, California 92093, USA   
6 School of Nuclear Sciences and Technology, University of Science and Technology of China, Hefei 230026, China   
7 Fusion Simulation Center, Peking University, Beijing 100871, China

a)Author to whom correspondence should be addressed: xishuow@uci.edu

b)Electronic mail: zhihongl@uci.edu

# ABSTRACT

A comprehensive gyrokinetic simulation model has been implemented in the global toroidal gyrokinetic code and verified for studying low-frequency waves and turbulence in magnetic fusion plasmas by treating all kinetic-MHD processes on an equal footing. A theoretical framework has been formulated to unify various methods for efficiently solving the electron drift kinetic equation in multiscale simulations by separating electron responses into analytic and non-analytic parts based on the smallness parameter of electron-to-ion mass ratio. The model can be reduced to the ideal MHD model with both the linear dispersion relation and the nonlinear ponderomotive force in theory and simulation. The model is used for the verification and validation of simulating internal kink modes in the DIII-D tokamak with accurate calculations of equilibrium parallel current and compressible magnetic perturbation. A large simulation database has been generated to train a surrogate model to predict the kink instability. Statistical analysis shows that the radial location of safety factor q  1 flux surface, the ¼pressure gradient, the minimum q value, and the plasma beta inside the q  1 surface are the most important parameters for predicting the kink instability.

VC 2026 Author(s). All article content, except where otherwise noted, is licensed under a Creative Commons Attribution (CC BY) license (https:// creativecommons.org/licenses/by/4.0/). https://doi.org/10.1063/5.0313923

# I. INTRODUCTION

Gyrokinetic particle simulation model1,2 was first developed as a comprehensive and efficient tool for realistic simulations of lowfrequency (below cyclotron frequency) microscopic driftwave turbulence3,4 in magnetized plasmas. With the development of low-noise perturbative (df ) simulation method5,6 and the introduction of massively parallel computing to fusion simulation,7 gyrokinetic simulations have significantly advanced the fundamental understanding of microturbulence that leads to the paradigm of the turbulence self-regulation by zonal flows.7,8 Validated for quantitative prediction of turbulent transport in fusion plasmas,9 gyrokinetic simulation is an indispensable tool for studying turbulent transport in magnetic fusion plasmas using many particle codes including toroidal gyrokinetic code (GTC),10 GEM,11 XGC,12 Orb5,13 Euterpe,14 and NLT;15 continuum codes including GYRO,16 CGYRO,17 GENE,18 GT5D,19 GKV,20 GKW,21 and GKNET,22 GS2,23 stella,24 and semi-Lagrangian code GYSELA.25

In addition to turbulent transport that determines thermal plasma confinement, the confinement of energetic particles (EPs)26 is also a critical physics issue in burning plasmas. These EPs need to be well-confined to heat the thermal plasmas to sustain ignition and avoid damage to the reactor wall. However, they can excite low-frequency meso-scale Alfvén eigenmodes (AE) and macroscopic MHD instabilities that induce the loss of EPs.27 Cross-scale interactions among microturbulence, AE, and MHD can be mediated by self-generated zonal flows28–30 and phase-space zonal structures,31 EPs’ scatterings by microturbulence,32 a nd mode couplings.33 These cross-scale interactions ultimately determine the overall performance of the fusion reactors34 and require multiscale simulation models that treat all kinetic-MHD processes on an equal footing based on the nonlinear gyrokinetic formulation.35 Such multiscale, multiphysics gyrokinetic simulations are computational grand challenges because of the immense ranges of spatial and temporal scales due to the small electron-to-ion mass ratio. Thanks to the interdisciplinary collaborations, multiscale gyrokinetic simulation has now been developed in the global GTC code by incorporating physical effects typically neglected in the simulations of microturbulence but which are important for the simulations of AEs and MHD instabilities including electron drift kinetic equation (DKE) with equilibrium currents36–39 and compressible magnetic perturbations,40 by implementing efficient numerical methods such as global field-aligned mesh41,42 in realistic toroidal geometry,10 and by efficiently utilizing exascale computers.43

These multiscale gyrokinetic simulations have been rigorously verified and validated using GTC29,30,44–46 and other gyrokinetic codes,47–50 which provide a powerful tool for the prediction and optimization of the burning plasma experiments such as ITER.51 Recently, GTC has been used to simulate the MHD modes, including internal kink46 driven by the equilibrium current and fishbone30 excited by the EPs in the DIII-D tokamak, and compared with the hybrid-MHD codes GAM-solver,52 M3D-C1,53 NOVA,54 and XTOR-K.55 Simulations from all codes agree well in the long wavelength limit and agree reasonably with experimental measurements. Building on these verification and validation, GTC has been extensively utilized to study instability, turbulence, and transport using realistic geometry and parameters with real electron mass in magnetic fusion experiments including DIII-D,56 NSTX-U,57 ITER,58 JET,59 EAST,60 KSTAR,61 HL-2A,62 MAST,63 ADITYA-U,64 and ST4065 tokamaks, W7-X66 and LHD67,68 stellarators, and C2 field-reversed configuration.69

In this paper, we describe the comprehensive physics model implemented in the GTC for multiscale simulations of low-frequency kinetic-MHD processes in magnetized plasmas in a general 3D geometry. We present a single framework with various methods for solving the electron drift kinetic equation (DKE) developed in Refs. 37, 39, 70, and 71. The electron fluid continuity equation, parallel Ampere’s law, and the parallel electron momentum equation are used to solve electron density, electron parallel flow velocity, and the parallel vector potential. The electron kinetic effect only appears in the pressure tensor in the momentum equation. Different definitions of the analytic part of electron responses can lead to the hybrid scheme37 and the conservative scheme.39 In this work, we also found that the accurate calculation of the equilibrium parallel current $J _ { \parallel 0 }$ and $\delta B _ { \parallel }$ is required for k kthe correct simulation results for kink modes. The GTC electromagnetic model with the parallel current was first considered in Ref. 38, but now we find that the radial component of the parallel current in Boozer coordinates is critical for the current-driven MHD instability. We have developed a method to accurately calculate the parallel current in the axisymmetric equilibrium. Furthermore, the compressible magnetic perturbation $\delta B _ { \parallel }$ has been thought to be unimportant in kthe low-b regime. However, in the GTC simulations of kinetic ballooning mode (KBM),40 low-frequency Alfvénic modes,72 and the internal kink and fishbone modes,30,46 the compressible magnetic perturbation $\delta B _ { \parallel }$ has important effects on the linear instability and nonlinear kdynamics. In the kink simulation, $\delta B _ { \parallel }$ has a significant effect on the kkink growth rate and a magnitude comparable to the shear magnetic perturbation $\delta B _ { \perp } .$ . Notably, the importance of $\delta B _ { \parallel }$ in the gyrokinetic ? ksimulations has been recently pointed out in other works as well.73–75 Utilizing these physics capabilities, we have simulated more than 5000 DIII-D experiments with kink instability to build a database. The data analysis shows that the $\mathsf q = 1$ surface location, minimum q value, pressure gradient at $\mathsf q = 1$ ¼ surface, and the thermal energy stored inside the ¼q 1 surface have strong correlations to the instability. We have used ¼this database to train a surrogate model to predict the linear kink drive using experimental parameters, the results of which are presented in a separate paper.76 The successful applications of the comprehensive model on the kink mode and the large amount of kink mode simulations demonstrate the capability of this gyrokinetic model for kinetic-MHD simulations.

This paper is organized as follows. In Sec. II, the model equations are given, in which the gyrokinetic ion model, the drift kinetic electron models, and the gyrokinetic Maxwell equations are presented. In the long wavelength limit, this model reduces to the ideal MHD model with both the linear ideal MHD dispersion relation (the vorticity equation) and the nonlinear ponderomotive force. In Sec. III, we describe the simulation results from the kink mode benchmark and the results from over 5000 simulations of kink instability. The conclusion is given in Sec. IV. Some detailed formulations and numerical implementations are given in Appendices. The expressions of the equation of particle motion and field equations in Boozer coordinates are given in Appendix A. The method to construct Boozer coordinates is given in Appendix B. A complete form of the perpendicular Laplacian operator is given in Appendix C. In Appendix D, we show the gyrokinetic energy conservation and the way to calculate the transfer between kinetic and field energy. The electron parallel momentum equation is used in our model, and the detailed expression of each term is listed in Appendix E. The model to simulate neoclassical tearing mode (NTM) is shown in Appendix F. Finally, the numerical methods to calculate the equilibrium parallel current, which is essential to drive the internal kink mode, are shown in Appendix G.

# II. SIMULATION MODEL

The formulation of GTC simulation model is introduced in this section. We start from the gyrokinetic Vlasov equation, followed by the perturbative df simulation method to evolve the perturbed distribution function in Subsec. II A 1. In Subsec. II A 2, the gyrokinetic form of Maxwell equations is introduced, which connects the distribution function in guiding-center space and the electromagnetic fields in particle space. The Sec. II B presents a unified formulation to efficiently solve the electron drift kinetic equation, which separates electron responses into an analytic part described by the continuity equation and a non-analytic part described by the drift kinetic equation. This electron model incorporates the equilibrium parallel current, reduces electron particle noise, and avoids the so-called “cancelation problem” in electromagnetic simulation. In Sec. II C, it is demonstrated that this set of gyrokinetic equations in the limit of long wavelength and small electron-to-ion mass ratio can be reduced to the ideal MHD model, including both linear dispersion relation and nonlinear ponderomotive force. The formulations in this section have been derived independently with somewhat simplified forms in several earlier GTC papers. This section serves as a review that presents a complete model with comprehensive formulas, unified notations, and detailed implementations. There are also three novel features compared to previous papers: (1) The two electron models are unified in a single fluid-kinetic framework, with the different definition of a term $\delta \phi _ { i n d }$ (see Secs. II B 3 and II B 4); (2) the reduction from gyrokinetic models to MHD dispersion relation in the presence of $\delta B _ { \parallel }$ has been shown (see Sec. II C and kAppendix H); and (3) the accurate implementation of $J _ { \parallel 0 }$ in Boozer coordinates, especially the $m = 1$ k component caused by ^d term, is ¼found to be very important for the current-driven kink mode (see Appendix G and the results in Sec. III.)

# A. Gyrokinetic simulation model

# 1. Gyrokinetic Vlasov equation

The gyrokinetic Vlasov equation $^ { 1 , 3 5 }$ is used to describe the evolution of distribution function for each species in five-dimensional gyrocenter phase space $f = f ( \mathbf { R } , v _ { \parallel } , \mu , t )$ ,

$$
L f \equiv \left(\frac {\partial}{\partial t} + \dot {\mathbf {R}} \cdot \nabla + \dot {v} _ {\parallel} \frac {\partial}{\partial v _ {\parallel}} - \mathcal {C}\right) f (\mathbf {R}, \mu , v _ {\parallel}) = 0, \tag {1}
$$

where R is the gyrocenter position, $v _ { \parallel }$ is the gyrocenter parallel velocity along field line, $\mu$ kis the magnetic moment. stands for the collision operator. Note that the operator  means $\partial / \partial \mathbf { R }$ while keeping l and rv constant. The time evolution of R and $v _ { \parallel }$ are given by

$$
\dot {\mathbf {R}} = v _ {\parallel} \frac {\mathbf {B} ^ {*}}{B _ {\parallel} ^ {*}} + \mathbf {v} _ {E} + \mathbf {v} _ {g} + \mathbf {v} _ {b \parallel}, \tag {2}
$$

$$
\dot {v} _ {\parallel} = - \frac {1}{m _ {s}} \frac {\mathbf {B} ^ {*}}{B _ {\parallel} ^ {*}} \cdot (\mu \nabla B _ {0} + Z \nabla \langle \phi \rangle - Z \nabla \langle \delta \mathbf {A} _ {\perp} \cdot \mathbf {v} _ {\perp} \rangle),
$$

$$
- \frac {Z}{m} \frac {\partial \langle \delta A _ {\parallel} \rangle}{\partial t}. \tag {3}
$$

Here, we have utilized the parallel-symplectic representation of the modern gyrokinetic formula, $^ { 3 5 , 7 7 }$ where Z and m are the particle charge and mass, respectively. B0 is the amplitude of equilibrium magnetic field, $\begin{array} { r } { { \bf B } ^ { * } = { \bf B } _ { 0 } ^ { * } + \delta { \bf B } _ { \perp } , ~ { \bf B } _ { 0 } ^ { * } = { \bf B } _ { 0 } + \frac { m v _ { \parallel } } { \cal Z } \nabla \times { \bf b } _ { 0 } , ~ { \bf b } _ { 0 } = { \bf B } _ { 0 } / B _ { 0 } } \end{array}$ is ¼ þ ? ¼ þ r  ¼the unit vector along the equilibrium magnetic field line, and $B _ { \| } ^ { * } = \mathbf { B } _ { 0 } ^ { * } \cdot \mathbf { b } _ { 0 } .$ / is the electrostatic potential, while $\delta \mathbf { A } _ { \perp }$ and $\delta A _ { \parallel }$ stand kfor the perpendicular and parallel components of the vector potential, and $\delta \hat { B _ { \parallel } } = \mathbf { \dot { b } } _ { 0 } \cdot ( \nabla \times \delta \mathbf { A } _ { \perp } ) , \delta \mathbf { B } _ { \perp } = \hat { \nabla } \times ( \delta A _ { \parallel } \mathbf { b } _ { 0 } )$ . The E  B velock ¼  ðr  ?Þ ? ¼ r  ð k Þity, the grad-B drift velocity, and the drift velocity from $\delta B _ { \parallel }$ are

$$
\mathbf {v} _ {E} = \frac {\mathbf {b} _ {0} \times \nabla \langle \phi \rangle}{B _ {\parallel} ^ {*}}, \quad \mathbf {v} _ {g} = \frac {\mu}{Z B _ {\parallel} ^ {*}} \mathbf {b} _ {0} \times \nabla B _ {0}, \tag {4}
$$

$$
v _ {\mathbf {b} \parallel} = - \frac {\mathbf {b} _ {0} \times \nabla \left\langle \delta \mathbf {A} _ {\perp} \cdot \mathbf {v} _ {\perp} \right\rangle}{B _ {\parallel} ^ {*}}.
$$

Note that the curvature drift velocity $\mathbf { v } _ { c }$ appears in the first term of the right-hand side in Eq. (2). In the above expressions, the operator $\langle \cdots \rangle$ denotes gyro-averaging, $\begin{array} { r } { \langle a \rangle ( \mathbf { R } ) = \frac { 1 } { 2 \pi } \oint d \zeta \int d \mathbf { x } a ( \mathbf { x } ) \delta ( \mathbf { x } - \mathbf { R } - \pmb { \rho } ) } \end{array}$ h  i, with $\zeta$ being the phase angle and $\pmb { \rho } = m \mathbf { b } _ { 0 } \times \mathbf { v } / ( Z B _ { 0 } )$ being the gyro radius. Note that $\phi$ ¼  ð Þconsists of the perturbed electrostatic potential d/ and the time-static equilibrium potential $\phi _ { e q } .$ However, $\delta A _ { \parallel }$ and $\delta \mathbf { A } _ { \perp }$ k ?only stand for the time varying part of the vector potential. All equilibrium fields, including the RMP (resonant magnetic perturbation) field,78 are contained in ${ \bf { B } } _ { 0 }$ .

The df scheme6 is used for GTC simulation, in which we split the distribution function to an equilibrium part and a perturbed part, $f = f _ { 0 } + \delta f$ . The equilibrium part $f _ { 0 }$ is the solution of the unperturbed ¼ þVlasov equation

$$
L _ {0} f _ {0} \equiv \frac {\partial f _ {0}}{\partial t} + \left(v _ {\parallel} \frac {\mathbf {B} _ {0} ^ {*}}{B _ {\parallel} ^ {*}} + \mathbf {v} _ {E, e q} + \mathbf {v} _ {g}\right) \cdot \nabla f _ {0} - \frac {\mu}{m} \frac {\mathbf {B} _ {0} ^ {*}}{B _ {\parallel} ^ {*}}
$$

$$
\cdot \nabla B _ {0} \frac {\partial f _ {0}}{\partial v _ {| |}} - \frac {\mathbf {B} _ {0} ^ {*}}{B _ {| |} ^ {*}} \cdot \nabla \left\langle \phi_ {e q} \right\rangle \frac {Z}{m} \frac {\partial f _ {0}}{\partial v _ {| |}} - \mathcal {C} f _ {0} = 0. \tag {5}
$$

The governing equation of df is given by

$$
\begin{array}{l} L \delta f = - \delta L f _ {0} = - (L - L _ {0}) f _ {0} = - \left(v _ {\parallel} \frac {\delta \mathbf {B} _ {\perp}}{B _ {\parallel} ^ {*}} + \delta \mathbf {v} _ {E} + \mathbf {v} _ {b \parallel}\right) \cdot \nabla f _ {0} \\ + \frac {1}{m} \left[ \frac {\mu \delta \mathbf {B} _ {\perp} \cdot \nabla B _ {0}}{B _ {\parallel} ^ {*}} + \frac {\mathbf {B} _ {0} ^ {*}}{B _ {\parallel} ^ {*}} \cdot (Z \nabla \langle \delta \phi \rangle - Z \nabla \langle \delta \mathbf {A} _ {\perp} \cdot \mathbf {v} _ {\perp} \rangle) \right. \\ \left. + \frac {\delta \mathbf {B} _ {\perp}}{B _ {\parallel} ^ {*}} \cdot (Z \nabla \langle \phi \rangle - Z \nabla \langle \delta \mathbf {A} _ {\perp} \cdot \mathbf {v} _ {\perp} \rangle) + Z \frac {\partial \langle \delta A _ {\parallel} \rangle}{\partial t} \right] \frac {\partial}{\partial v _ {\parallel}} f _ {0}. \tag {6} \\ \end{array}
$$

L involves time derivatives of the phase-space coordinates $( \dot { \bf R } , \dot { v _ { \parallel } } )$ ð k Þgiven in Eqs. (2) and (3) solved from the Euler–Lagrange equation in gyrocenter space.35 Instead of using the vector form equations, Eqs. (2) and (3), the implementation in GTC uses $( \dot { \psi } , \dot { \theta } , \dot { \zeta } , \dot { \rho _ { \parallel } } )$ to update the ð kparticle coordinate in gyrocenter phase space. Here, $( \psi , \theta , \bar { \zeta } )$ is the Boozer coordinates, and $\rho _ { \| } = m v _ { \| } / ( Z B _ { 0 } )$ ð Þ. The scalar form equations k ¼ k ð Þcan be obtained directly from the chain rule

$$
\dot {\alpha} = \dot {\mathbf {R}} \cdot \nabla \alpha , \quad \alpha = (\psi , \theta , \zeta),
$$

$$
\dot {\rho} _ {\parallel} = \frac {m}{Z B _ {0}} \dot {v} _ {\parallel} - \frac {m v _ {\parallel}}{Z B _ {0}} \frac {\nabla B _ {0}}{B _ {0}} \cdot \dot {\mathbf {R}}. \tag {7}
$$

The reason to use Boozer coordinates is originally to follow the Hamiltonian equations of motion in Boozer coordinates derived by White and Chance.79 However, we can prove that after a transformation, the scalar form equations shown in Eq. (7) are identical to the Hamiltonian equations of motion. The detailed implementation can be seen in Appendix A, where the relation between Eq. (7) and the Hamiltonian equations of motion79 in the Boozer coordinate system is also explained. Using Boozer coordinates has other conveniences, for example, the concept and method for optimizing stellarator geometry relies on the Boozer coordinates.80

Define the particle weight as $w = \delta f / f$ , then the evolution of w is given by

$$
\frac {d w}{d t} = - (1 - w) \frac {1}{f _ {0}} (L - L _ {0}) f _ {0}. \tag {8}
$$

The detailed formula of the w equation can be found in Appendix A. This standard formulation of the gyrokinetic simulation model can be applied to all species in the GTC. For the drift-Alfvénic turbulence with $k _ { \perp } \rho _ { e } \ll 1$ , the electron equations can be simplified to the drift ? kinetic equation (DKE) by neglecting gyro-averaging.

In the presence of magnetic islands, the form of $f _ { 0 s }$ is difficult to write out. $\mathrm { S o } ,$ we further split equilibrium magnetic field to ${ \bf B } _ { 0 } + { \bf B } _ { I S }$ , where $\mathbf { B } _ { I S }$ þis the magnetic field contribution from the islands, split the equilibrium distribution function to $f _ { 0 } + f _ { I S } ,$ and split the original $L _ { 0 }$ operator to $L _ { 0 } + L _ { I S }$ . The new $L _ { 0 }$ þoperator, magnetic field, and distriþbution function in the previous equations should be replaced accordingly. $L _ { 0 }$ and $L _ { I S }$ are given by

$$
\begin{array}{l} L _ {0} \equiv \frac {\partial}{\partial t} + \left(v _ {\parallel} \frac {\mathbf {B} _ {0} ^ {*}}{B _ {\parallel} ^ {*}} + \mathbf {v} _ {E, e q} + \mathbf {v} _ {g}\right) \cdot \nabla \\ - \frac {\mu}{m} \frac {\mathbf {B} _ {0} ^ {*}}{B _ {\parallel} ^ {*}} \cdot \nabla B _ {0} \frac {\partial}{\partial v _ {\parallel}} - \frac {\mathbf {B} _ {0} ^ {*}}{B _ {\parallel} ^ {*}} \cdot \nabla \left\langle \phi_ {e q} \right\rangle \frac {Z}{m} \frac {\partial}{\partial v _ {\parallel}} - \mathcal {C}, \\ L _ {I S} = \left(\frac {B _ {\parallel} ^ {*}}{\left(B _ {0} + B _ {I S}\right) _ {\parallel} ^ {*}} - 1\right) L _ {0, e q} + v _ {\parallel} \frac {\mathbf {B} _ {I S}}{\left(B _ {0} + B _ {I S}\right) _ {\parallel} ^ {*}} \cdot \nabla \\ + \frac {\mu}{m} \frac {\mathbf {B} _ {I S}}{\left(B _ {0} + B _ {I S}\right) _ {\parallel} ^ {*}} \cdot \frac {\partial}{\partial v _ {\parallel}} - \frac {\mathbf {B} _ {I S}}{\left(B _ {0} + B _ {I S}\right) _ {\parallel} ^ {*}} \cdot \langle \phi_ {e q} \rangle \frac {Z}{m} \frac {\partial}{\partial v _ {\parallel}}, \tag {9} \\ \end{array}
$$

where

$$
\left(\mathbf {B} _ {0} + \mathbf {B} _ {I S}\right) ^ {*} = \left(\mathbf {B} _ {0} + \mathbf {B} _ {I S}\right) + \frac {m}{Z} v _ {\parallel} \nabla \times \left[ \left(\mathbf {B} _ {0} + \mathbf {B} _ {I S}\right) / \left| \left(\mathbf {B} _ {0} + \mathbf {B} _ {I S}\right) \right| \right],
$$

$( B _ { 0 } + B _ { I S } ) _ { \parallel } ^ { \ast } = ( { \bf B } _ { 0 } + { \bf B } _ { I S } ) ^ { \ast } \cdot [ ( { \bf B } _ { 0 } + { \bf B } _ { I S } ) / | ( { \bf B } _ { 0 } + { \bf B } _ { I S } ) | ]$ . In Eq. (9), the term $\begin{array} { r } { \big ( \frac { B _ { \parallel } ^ { * } } { ( B _ { 0 } + B _ { I S } ) _ { \parallel } ^ { * } } - 1 \big ) ( \partial _ { t } - \mathcal { C } ) } \end{array}$ is assumed to $^ { 0 , }$ and $\left( { \bf B } _ { 0 } + { \bf B } _ { I S } \right) ^ { * }$ is kapproximated to $\mathbf { B } _ { 0 } ^ { * } + \mathbf { B } _ { I S }$ in the second equation.

þSimilar to the original $\delta f$ method, by defining $f _ { 0 }$ which satisfying $L _ { 0 } f _ { 0 } = 0 _ { : }$ , we can obtain the equilibrium distribution function by ¼solving

$$
L _ {0} f _ {0} = 0, \quad (L _ {0} + L _ {I S}) f _ {I S} = - L _ {I S} f _ {0}. \tag {10}
$$

The argument of these approximations and the electrostatic turbulence simulation with magnetic island can be seen in Refs. 61 and 81.

From Eqs. (6) and (10), we can also alternatively solve

$$
L _ {0} f _ {0} = 0, \quad (L _ {0} + L _ {I S} + \delta L) (\delta f + f _ {I S}) = - (\delta L + L _ {I S}) f _ {0}. \tag {11}
$$

Using the Fokker–Planck collision operator for ${ \mathcal { C } } ,$ we can find that the solution of $L _ { 0 } f _ { 0 } = 0$ C is the neoclassical distribution function $f _ { 0 } = f _ { n c } .$ . ¼ ¼The numerical way to find the neoclassical solution can be found in Ref. 82. In the collisionless limit, the equilibrium distribution $f _ { 0 }$ should be a function of constants of motion. However, when simulating the turbulent dominant cases, we will usually use the local shifted Maxwellian $f _ { M }$ to approximate the real equilibrium distribution function when calculating the perturbed distribution function, and ignore the difference between $( \delta L + L _ { I S } ) f _ { M }$ and $( \delta L + L _ { I S } ) f _ { n c } , \mathrm { i } . e .$ .,

$$
f _ {0} \approx f _ {M} = \frac {n _ {0}}{(2 \pi T / m) ^ {3 / 2}} \mathrm{exp} \left(- \frac {m (v _ {\parallel} - u _ {\parallel 0}) ^ {2}}{2 T} - \frac {\mu B _ {0}}{T}\right).
$$

u 0 is the equilibrium parallel flow velocity, $n _ { 0 } = n _ { e q 0 } *$ $\exp ( - q \phi _ { e q } / T )$ is the equilibrium density, and $n _ { e q 0 }$ ¼ is the equilibrium ðdensity when $\phi _ { e q } = 0 .$ Note that the RHS of the second equation of Eq. (11) is actual $\dot { \mathrm { l y } } - L _ { 0 } f _ { 0 } - ( \delta L + L _ { I S } ) f _ { 0 }$ , the approximation of replac-$\operatorname { i n g } f _ { n c }$ with $f _ { M }$   ð þ Þis in the second term, while the first term is using the exact f (or f ) since $L _ { 0 } f _ { 0 }$ is explicitly set to 0. So, this approximation is at a higher order since $f _ { n c } / f _ { M } - 1 \sim L _ { o r b i t } / L _ { p } ,$ where $L _ { o r b i t }$ is the drift orbit width, and $L _ { p }$  
is the pressure scale length. The approximation is valid with the parameters of interest.

In practice, the analytical form of $f _ { I S } + f _ { 0 }$ is unknown, and the evolution o $\mathrm { : } f _ { I S , i } , f _ { I S , e } ,$ , and $\delta f$ þall have different time scales. To study the turbulence in the presence of islands, we will use the second equation in Eq. (10) to get a steady-state $f _ { I S }$ for ions, and set the position, energy and $\mu$ of electrons to be identical to ions, $( { \bf R } , { \bf \mu } , \mathcal { E } ) _ { m , e } = ( { \bf R } , \mu , \mathcal { E } ) _ { m , i } ,$ for $m = 1 , . . . , M ,$ ð EÞ ¼ ð EÞ, where M is the total numerical marker number for ¼ions and electrons. The energy and $\mu$ of the electrons are scaled from those of the ions according to the temperature ratio. Therefore, the quasi-neutrality is satisfied, and $f _ { I S , i }$ and $f _ { I S , e }$ do not evolve significantly due to the large electrostatic field. Then, we can turn to solve the second equation of Eq. (11) to get the evolution of $\delta f$ and the associated turbulence behaviors. This procedure also guarantees the quasineutrality during the turbulence simulation.

For energetic particles, we need to consider the particle source term in the unperturbed Vlasov equation, and the steady-state slowing-down distribution can be chosen to model $f _ { 0 E P ; }$ ,58,83,84

$$
f _ {0 E P} \approx f _ {S D} = c \frac {n _ {0 E P} H (v _ {0} - v)}{v ^ {3} + v _ {c} ^ {3}} \exp \left[ - \left(\frac {\Lambda - \Lambda_ {0}}{\Delta \Lambda}\right) ^ {2} \right]. \tag {12}
$$

Here $v _ { c }$ is the critical velocity, $v _ { 0 }$ is the birth velocity, H is the Heaviside step function, and c is the normalization factor. $\Lambda = \mu B _ { a } / E$ is the pitch angle, ${ \cal E } = \mu B _ { 0 } + m v _ { \parallel } ^ { 2 } / 2$ is the kinetic energy, $B _ { a }$ is the ¼ þon-axis magnetic field strength. $\Lambda _ { 0 } ^ { " }$ is the peak of the pitch angle, and $\Delta \Lambda$ is the width of the pitch angle distribution.

# 2. Maxwell equations

The particle distribution function is solved in gyrocenter space. To solve the Maxwell equations in real space, we need to transform the distribution function for each species $f _ { s }$ from gyrocenter space to particle space. The transformation up to the first order is given $\mathrm { b y } ^ { 3 5 , 7 7 }$

$$
\begin{array}{l} \delta F _ {s} (\mathbf {x}, v _ {\parallel}, \mu , t) = \int d \mathbf {R} \left[ \delta f _ {s} (\mathbf {R}, v _ {\parallel}, \mu , t) \right. \\ + \left(\mathbf {G} _ {1} ^ {R} \cdot \frac {\partial}{\partial \mathbf {R}} + G _ {1} ^ {v _ {\parallel}} \frac {\partial}{\partial v _ {\parallel}} + G _ {1} ^ {\mu} \frac {\partial}{\partial \mu}\right) f _ {s} \\ \left. \times (\mathbf {R}, v _ {\parallel}, \mu , t) \right] \delta (\mathbf {x} - \mathbf {R} - \boldsymbol {\rho}), \tag {13} \\ \end{array}
$$

where $\delta F _ { s } ( \mathbf { x } , v _ { \parallel } , \mu , t )$ is the perturbed distribution function in particle ð kspace, the subscript $^ { \alpha } { \mathfrak { s } } ^ { \gamma }$ stands for a certain particle species, and $\delta f _ { s }$ and $f _ { s }$ are the perturbed and total distribution function in gyrocenter space of species ${ \bf { \bar { \alpha } } } _ { { \bf S } . } { \bf { \alpha } } ^ { \prime \prime } G _ { 1 } ^ { \alpha }$ is the first-order generating vector along the a direction in the Lie transformation method, where a can be $\mathbf { R } , v _ { \parallel } ,$ , and $\mu .$ kThe generating vectors are the components of the pull-back operator that transforms the distribution function from gyrocenter space to guiding-center space, and the operator $\begin{array} { r } { \int d \mathbf { R } \cdot \delta ( \mathbf { x } - \mathbf { R } - \pmb { \rho } ) } \end{array}$ further  ð   Þtransforms the distribution to particle space. The detailed expression of the generating vectors can be found in Ref. 35. x is the particle position in real space. With $\delta F _ { s } .$ , we can obtain the particle density, flow, pressure, etc. The velocity moments of the particle distribution function consist of the gyro-averaged guiding-center part and the polarization part

$$
\delta \mathcal {M} _ {s} (\mathbf {x}) = \delta \bar {\mathcal {M}} _ {s} (\mathbf {x}) + \delta \mathcal {M} _ {p o l, s} (\mathbf {x}), \tag {14}
$$

where

$$
\begin{array}{l} \delta \bar {\mathcal {M}} _ {s} = \int d \mathbf {v} \int d \mathbf {R V} \delta f _ {s} (\mathbf {R}, v _ {\parallel}, \mu , t) \delta (\mathbf {x} - \mathbf {R} - \boldsymbol {\rho}), \\ \delta \mathcal {M} _ {p o l, s} = \int d \mathbf {v} \int d \mathbf {R V} \left(\mathbf {G} _ {1} ^ {\mathbf {R}} \cdot \frac {\partial}{\partial \mathbf {R}} + G _ {1} ^ {v _ {\parallel}} \frac {\partial}{\partial v _ {\parallel}} + G _ {1} ^ {\mu} \frac {\partial}{\partial \mu}\right) f _ {s} \\ \times (\mathbf {R}, v _ {\parallel}, \mu , t) \delta (\mathbf {x} - \mathbf {R} - \boldsymbol {\rho}), \tag {15} \\ \end{array}
$$

where  is a function of v. When $\mathcal { V } = 1 , \delta \mathcal { M }$ is the perturbed density $\delta n _ { s }$ V. When $\begin{array} { r } { \mathbf { \boldsymbol { \mathcal { V } } } = \mathbf { v } _ { \perp } , } \end{array}$ V ¼ M, the gyrocenter perpendicular flow $\delta \bar { \mathcal { M } } _ { s } = 0 ,$ , and V ¼ ?the perpendicular flow in particle space $n _ { 0 } \delta \mathbf { u } _ { \perp , s }$ M ¼is given from the polarization term $\delta \mathcal { M } _ { \mathit { p o l } , s }$ . When $\begin{array} { r } { \mathcal { V } = v _ { \parallel } , } \end{array}$ ? the parallel flow $n _ { 0 } \delta u _ { \parallel , s }$ in M V ¼ kparticle space is approximately given by the gyrocenter term $\delta \bar { \mathcal { M } } _ { s }$ , while the polarization term $\delta \mathcal { M } _ { p o l , s }$ Monly gives high-order correction. MThe detailed expressions of generating vectors ${ \bf \bar { \it G } } _ { 1 } ^ { \alpha }$ can be found in Ref. 35.

The field equations in GTC include the parallel Ampere’s law, perpendicular Ampere’s law, and the gyrokinetic Poisson equation. The parallel Ampere’s law reads

$$
\nabla_ {\perp} ^ {2} \delta A _ {\parallel} = - \mu_ {0} \sum_ {s} Z _ {s} n _ {0 s} \delta u _ {\parallel , s}, \tag {16}
$$

where $\mu _ { 0 }$ is the vacuum permeability. The coupled equations of electrostatic potential $\phi$ and $\delta B _ { \parallel }$ are given by the gyrokinetic Poisson kequation (quasi-neutrality condition) and the perpendicular Ampere’s law

$$
0 = \sum_ {s} Z _ {s} \delta n _ {p o l, s} + \sum_ {s} Z _ {s} \delta \bar {n} _ {s}, \quad \nabla \delta B _ {\parallel} \times \mathbf {b} _ {0} = \mu_ {0} \sum_ {s} Z _ {s} \delta \mathbf {u} _ {\perp p o l, s}. \tag {17}
$$

In the fusion-related parameter region, the most important mechanism to cause large transport is often the ion-scale turbulence or meso-scale and macro-scale coherent modes. These modes satisfy the condition $1 / ( k _ { \perp } L _ { p } ) \ll 1$ and $k _ { \perp } \rho _ { e } \ll 1$ . The electron equations ð ? Þ  ? reduce to the drift kinetic equation without gyro-averaging, and thus, the polarization and magnetization terms reduce to simpler forms. The two equations for $\delta \phi$ and $\delta B _ { \parallel }$ are given $\mathrm { b y } ^ { 4 0 }$

$$
\begin{array}{l} \sum_ {s \neq e} \frac {Z _ {s} ^ {2} n _ {s}}{T _ {s}} \left(\delta \phi - \delta \tilde {\phi} _ {s}\right) - \frac {1}{B _ {0}} \left(\sum_ {s \neq e} Z _ {s} n _ {s 0} \left\{\delta B _ {\parallel} \right\} _ {s} - e n _ {0} \left\{\delta B _ {\parallel} \right\} _ {e}\right) \\ = \sum_ {s \neq e} Z _ {s} \delta \bar {n} _ {s} - e \delta n _ {e}, \tag {18} \\ \end{array}
$$

$$
\begin{array}{l} \frac {1}{\mu_ {0}} \delta B _ {\parallel} B _ {0} + 2 \pi \Omega_ {e} ^ {2} \int d \mu d v _ {\parallel} \\ \times \left[ B _ {0} \left\langle \int_ {0} ^ {\rho_ {e}} \delta f _ {e} r d r \right\rangle + \frac {f _ {0 e}}{\rho_ {e} ^ {2}} \left\langle \int_ {0} ^ {\rho_ {e}} \left\langle \int_ {0} ^ {\rho_ {e}} \delta B _ {\parallel} r ^ {\prime} d r ^ {\prime} \right\rangle r d r \right\rangle \right] \\ = - \sum_ {s \neq e} 2 \pi \Omega_ {s} ^ {2} \int d \mu d v _ {\parallel} \left[ B _ {0} \left\langle \int_ {0} ^ {\rho_ {s}} \left(\delta f _ {s} + \frac {Z _ {s} \langle \delta \phi \rangle - Z _ {s} \delta \phi}{T _ {s}} f _ {0 s}\right) r d r \right\rangle \right. \\ \left. + \frac {f _ {0 s}}{\rho_ {s} ^ {2}} \left\langle \int_ {0} ^ {\rho_ {s}} \left\langle \int_ {0} ^ {\rho_ {s}} \delta B _ {\parallel} r ^ {\prime} d r ^ {\prime} \right\rangle r d r \right\rangle \right], \tag {19} \\ \end{array}
$$

where $\delta \tilde { \phi } _ { s }$ is the double gyro-averaged potential,2,85

$$
\delta \tilde {\phi} _ {s} (\mathbf {x}) = \int d \mathbf {v} \int d \mathbf {R} \langle \delta \phi \rangle (\mathbf {R}) f _ {0 s} (\mathbf {R}) \delta (\mathbf {x} - \mathbf {R} - \boldsymbol {\rho}). \tag {20}
$$

$\left\{ \delta B _ { \parallel } \right\} _ { . }$ denotes the double-gyro-averaged $\delta B _ { \parallel } ,$

$$
\begin{array}{l} \left\{\delta B _ {\parallel} \right\} _ {s} (\mathbf {x}) = \frac {m \Omega_ {s} ^ {2}}{2 \pi n _ {0 s} T _ {s}} \int d \mathbf {v} \int d \mathbf {R} \int_ {0} ^ {\rho} r ^ {\prime} d r ^ {\prime} \int_ {0} ^ {2 \pi} d \zeta^ {\prime} \int d \mathbf {x} ^ {\prime} \delta B _ {\parallel} \left(\mathbf {x} ^ {\prime}\right) \\ \times \delta (\mathbf {x} ^ {\prime} - \mathbf {R} - \mathbf {r} ^ {\prime}) f _ {0 s} \delta (\mathbf {x} - \mathbf {R} - \boldsymbol {\rho}). \tag {21} \\ \end{array}
$$

The term $\langle \delta \mathbf { A } _ { \perp } \cdot \mathbf { v } \rangle$ in Eq. (6) stands for the “perturbed mirror potenh ?  itial” felt by the particle gyrocenter and can be calculated from $\delta B _ { \parallel }$ , 40,86

$$
\left\langle \delta \mathbf {A} _ {\perp} \cdot \mathbf {v} _ {\perp} \right\rangle = - \frac {\mu}{Z _ {s}} \left\langle \left\langle \delta B _ {\parallel} \right\rangle \right\rangle = - \frac {\mu}{Z _ {s}} \frac {1}{\pi} \int_ {0} ^ {1} \xi d \xi \int_ {0} ^ {2 \pi} \delta B _ {\parallel} (\mathbf {R} + \xi \boldsymbol {\rho}) d \zeta ,
$$

where the integral is performed on the plane surface enclosed by the gyro-orbit around the gyrocenter R. f is the gyro phase angle, and $\mathbf { R } + \boldsymbol { \xi } \mathbf { \rho } $ indicates a position between the gyrocenter and the gyro-orbit þon the surface. When $\xi = 0 , \delta B _ { \parallel }$ takes the value on the gyrocenter position, and when $\xi = 1 , \delta B _ { \parallel }$ ktakes the value at the point on the ¼ kgyro-orbit with gyrophase f. The numerical implementation to calculate these integrals can be found in Ref. 86.

The two equations can be decoupled in the low $- \beta \operatorname { l i m i t } , ^ { 4 0 }$ and the gyrokinetic Poisson equation becomes

$$
\sum_ {s \neq e} \frac {Z _ {s} ^ {2} n _ {s}}{T _ {s}} (\delta \phi - \delta \tilde {\phi} _ {s}) = \sum_ {s \neq e} Z _ {s} \delta \bar {n} _ {s} - e \delta n _ {e}. \tag {22}
$$

The $\delta B _ { \parallel }$ equation can be further simplified via an expansion in terms kof k qs, $k _ { \perp } \rho _ { s }$

$$
\begin{array}{l} \frac {\delta B _ {\parallel}}{B _ {0}} = - \frac {\beta_ {e}}{2 + \beta_ {e} + 2 \sum_ {s \neq e} \beta_ {s}} \\ \times \left[ \frac {3}{2} \nabla_ {\perp} ^ {2} \delta \phi \sum_ {s \neq e} \frac {\beta_ {s}}{\beta_ {e}} \frac {Z _ {s}}{T _ {s}} \rho_ {s} ^ {2} + \frac {5}{4} \nabla_ {\perp} ^ {4} \delta \phi \sum_ {s \neq e} \frac {\beta_ {s}}{\beta_ {e}} \frac {Z _ {s}}{T _ {s}} \rho_ {s} ^ {4} + \frac {1}{P _ {\perp 0 e}} \right. \\ \left. \times \left(\delta P _ {\perp e} + \sum_ {s \neq e} \delta \tilde {P} _ {\perp s}\right) \right], \tag {23} \\ \end{array}
$$

where $\beta _ { s } = ( 2 \mu _ { 0 } n _ { 0 s } T _ { s } ) / B _ { 0 } ^ { 2 } , \quad P _ { \perp 0 e } = n _ { 0 e } T _ { e } , \quad \rho _ { s } = \sqrt { m _ { s } T _ { s } } / ( Z _ { s } B _ { 0 } )$ , $\begin{array} { r } { \delta \tilde { P } _ { \perp s } = 2 \pi \Omega _ { i } ^ { 2 } \int d \mu d v _ { \parallel } B _ { 0 } \langle \int _ { 0 } ^ { \rho _ { s } } \delta f _ { s } r d r \rangle } \end{array}$ ¼ ¼ ð Þ. The electron polarization density ? ¼  khas been neglected since $k _ { \perp } \rho _ { e } \ll 1$ i1 for the parameters of interest.

? In GTC, the Vlasov equation and Maxwell equations are solved in Boozer coordinates. A toolkit to construct Boozer coordinates from EFIT GEQDSK data file is developed as explained in Appendix B. In the Poisson equation and Ampere’s law, the perpendicular Laplacian operator is used. The numerical implementation of solving this type of equation is introduced in Ref. 10. Here, we give a more complete form of the perpendicular Laplacian operator in Boozer coordinates in Appendix C. The gyrokinetic energy conservation and energy transfer between kinetic and field energy are explained in Appendix D, following the derivations in Refs. 35 and 87.

# B. Simulation models for solving electron DKE

Solving the electron DKE accurately together with gyrokinetic ions in multiscale electromagnetic simulations is numerically challenging due to the small electron-to-ion mass ratio. One effect of the small electron mass is the short collisionless skin depth, which shields out the parallel electric field $E _ { \parallel }$ and leads to the ideal Alfvénic state with $E _ { \parallel } = 0$ k in the long wavelength limit and uniform plasmas. k ¼In the standard gyrokinetic formulation, $E _ { \parallel }$ is calculated from both kelectrostatic potential d/ using Poisson equation and parallel vector potential $\delta A _ { \parallel }$ using Ampere’s law, which cancel out with each other in kthe ideal Alfvénic state. Small errors in calculating d/ and $\delta A _ { \parallel }$ due to kinconsistency between electron density and flow perturbations39 can lead to a large error in $E _ { \parallel } .$ leading to the “cancelation problem” exacerkbated by the choice of using canonical momentum as an independent variable to avoid taking explicit time derivative of $\delta A _ { \parallel } . ^ { 1 1 }$ To circumkvent this difficulty, most gyrokinetic continuum simulations of drift-Alfvénic turbulence numerically resolve the cancelation problem arising from $\displaystyle { \mathit { P } _ { \parallel } }$ formulation by using the exact same discretization for the kperturbed electron current and the skin current.16,88

Another effect of the small electron mass is that its thermal velocity is much larger than the electron parallel flow velocity that carries the equilibrium parallel current, making it difficult to incorporate the equilibrium current in the electron distribution function. Consequently, nearly all gyrokinetic codes in the toroidal geometry neglect the equilibrium current and therefore cannot simulate currentdriven instabilities such as kink and resistive tearing modes.

The kinetic manifestation of the small electron mass is that electron response to drift-Alfvénic turbulence is mostly adiabatic, which motivates the development of the “split-weight” scheme89 that solves only the non-adiabatic responses, thereby reducing electron particle noise by using an analytic solution for the adiabatic response. However, this scheme does not address the issue of the equilibrium current.

These two problems are overcome using the new formulation in $\mathrm { G T C } ^ { 3 6 - 3 9 , 7 1 }$ where the $E _ { \parallel }$ is directly calculated from the electron paralklel force balance to avoid the “cancelation problem.” The $E _ { \parallel }$ is subsequently used for calculating the $\delta A _ { \parallel }$ k. The electron flow perturbation is kcalculated from Ampere’s law and used in the continuity equation to calculate the electron density perturbation, ensuring consistency between density and flow perturbations. The density perturbation is then used to define an analytic part of the electron fluid response, and the non-analytic part of the perturbed distribution function is dynamically solved by the DKE. The fluid response already contains the equilibrium current and non-resonant part of the perturbed parallel current, incorporating kinetic shear Alfvén wave, ion acoustic wave, and drift wave, even without the need to solve the kinetic response of the non-analytic part of the perturbed distribution function. Two versions of this electron formulation have been implemented in GTC: In the fluid–kinetic hybrid electron model,36–38 the fluid response is defined as electron adiabatic response, and the kinetic response can be calculated using an expansion of the DKE by removing the collisionless tearing mode (the expansion is based on small $\omega / k _ { \parallel } v _ { \parallel }$ , and only finite $k _ { \parallel }$ k kis kept in the linear response).36 Meanwhile, in the conservative kscheme,39 the fluid response is defined for the total density perturbation and the kinetic response is calculated from the exact DKE that preserves the collisionless tearing mode. The two methods are identical in the simulations that only keep the fluid response, including the kink and resistive tearing modes. This new GTC formulation enables multiscale gyrokinetic simulations for cross-scale coupling between microturbulence, AE, and MHD modes.29,90

The idea36–38 $\mathrm { i d e a } ^ { 3 6 - 3 8 }$ of calculating $E _ { \parallel }$ directly from electron fluid kresponse and using it to calculate the fluid (MHD) part of the $\delta A _ { \parallel }$ has kinspired the development of the mixed-variable algorithm.91 However, the electron fluid response in this algorithm only contains the ideal shear Alfvén wave (i.e., when $E _ { \parallel } = 0 )$ , which is efficient for simulating k ¼macroscopic MHD modes but still needs to address the cancelation problem when simulating drift-Alfvénic turbulence.91 A similar approach, “re-splitting method,” is developed and used in GEM.92

In this subsection, we present a unified GTC formulation solving the electron DKE starting from the fluid response, followed by the kinetic response using both the fluid–kinetic hybrid electron model and the conservative scheme, and finally reduced to the electrostatic limit. Finally, a model to simulate neoclassical tearing mode (NTM) is also implemented in GTC and presented in Appendix F, where the pressure perturbation dP is calculated from a diffusion equation with given diffusivity.

# 1. Electron fluid equation

We start from the electron continuity equation40 by integrating nonlinear the DKE,

$$
\begin{array}{l} \frac {\partial \delta n _ {e}}{\partial t} + \mathbf {B} _ {0} \cdot \nabla \left(\frac {n _ {0 e} \delta u _ {\parallel e}}{B _ {0}}\right) + B _ {0} \delta \mathbf {v} _ {E} \cdot \nabla \left(\frac {n _ {0 e}}{B _ {0}}\right) \\ - n _ {0} \left(\delta \mathbf {v} _ {*} + \delta \mathbf {v} _ {E}\right) \cdot \frac {\nabla B _ {0}}{B _ {0}} + \delta \mathbf {B} _ {\perp} \cdot \nabla \left(\frac {n _ {0 e} u _ {\parallel 0 e}}{B _ {0}}\right) \\ - \frac {\nabla \times \mathbf {B _ {0}}}{e B _ {0} ^ {2}} \cdot \left(\nabla \delta P _ {\parallel e} + \frac {\left(\delta P _ {\perp e} - \delta P _ {\parallel e}\right) \nabla B _ {0}}{B _ {0}} - n _ {0 e} e \nabla \delta \phi\right) \\ + \nabla \cdot \left(\frac {\delta P _ {\parallel e} \mathbf {b} _ {0} \nabla \times \mathbf {b} _ {0} \cdot \mathbf {b} _ {0}}{e B _ {0}}\right) \\ + \delta \mathbf {B} _ {\perp} \cdot \nabla \left(\frac {n _ {0 e} \delta u _ {\parallel e}}{B _ {0}}\right) + B _ {0} \mathbf {v} _ {E} \cdot \nabla \left(\frac {\delta n _ {e}}{B _ {0}}\right) + \frac {\delta n _ {e}}{B _ {0} ^ {2}} \mathbf {b} _ {0} \\ \times \nabla B _ {0} \cdot \nabla \phi + \frac {\delta n _ {e}}{B _ {0} ^ {2}} \nabla \times B _ {0} \cdot \nabla \phi \\ - \frac {\mathbf {b} _ {0} \times \nabla \delta B _ {\parallel}}{e} \cdot \nabla \left(\frac {\delta P _ {\perp e} + P _ {\perp 0 e}}{B _ {0} ^ {2}}\right) \\ - \frac {\nabla \times \mathbf {b} _ {0} \cdot \nabla \delta B _ {\parallel}}{e B _ {0} ^ {2}} (\delta P _ {\perp e} + P _ {\perp 0 e}) = 0, \tag {24} \\ \end{array}
$$

with $\delta \mathbf { v } _ { * } = \mathbf { b } _ { 0 } \times \nabla ( \delta P _ { \parallel e } + \delta P _ { \perp e } ) / ( n _ { 0 e } m _ { 0 e } \Omega _ { e } )$ , and $n _ { 0 e } u _ { \parallel 0 e } = - \nabla$ $\times \textstyle \mathbf { B } _ { 0 } / ( e \mu _ { 0 } ) + \sum _ { s \neq e } Z _ { s } n _ { 0 s } ^ { \bar { } } u _ { \parallel 0 s } / e$ ? Þ ð Þ k ¼ rdenotes the electron equilibrium par- ð Þ þ ¼6 kallel flow. It should be pointed out that the continuity equation directly integrated from the electron DKE is in gyrocenter space, and $\delta n _ { e }$ is the gyrocenter density instead of the electron particle density in the MHD equations. The difference between these two densities, i.e., the polarization density, includes two parts. The first part is caused by electrostatic potential and has the order of $k _ { \perp } ^ { 2 } \rho _ { e } ^ { 2 } .$ , which is usually negligible, while ?the second part is approximately n0 ${ , \delta \boldsymbol { B } _ { \parallel } } / B _ { 0 }$ and cannot be neglected. The electron parallel flow velocity $\delta u _ { \parallel e }$ kused in the continuity equation kis solved from Ampere’s law, Eq. (16),

$$
e n _ {0 e} \delta u _ {\parallel e} = \frac {1}{\mu_ {0}} \nabla_ {\perp} ^ {2} \delta A _ {\parallel} + \sum_ {s \neq e} Z _ {s} n _ {0 s} \delta u _ {\parallel s}. \tag {25}
$$

The d/ solved from Poisson equation, Eq. (18), and the $\delta B _ { \parallel }$ solved kfrom Eq. (19) are also used in the continuity equation. The ion density and parallel flow velocity in these equations are solved from the ion Vlasov equation. $\delta A _ { \parallel }$ is solved from the electron parallel momentum kequation by using Eq. (25)

$$
\begin{array}{l} e n _ {0 e} \frac {\partial}{\partial t} \left[ \left(- \frac {c ^ {2}}{\omega_ {p e} ^ {2}} \nabla_ {\perp} ^ {2} + \frac {n _ {0 e} + \delta n _ {e}}{n _ {0 e}}\right) \delta A _ {\parallel} - \sum_ {s \neq e} \frac {m _ {e} Z _ {s}}{e ^ {2} n _ {0 e}} n _ {0 s} \delta u _ {\parallel s} \right] \\ = \nabla \cdot \delta \mathbb {P} + \delta \Xi , \tag {26} \\ \end{array}
$$

where $\delta \mathbb { P }$ is the electron pressure tensor, and $- \delta \Xi + e ( n _ { 0 } +$ $\delta n _ { e } ) \partial _ { t } \delta A _ { \parallel }$  þ ð þis the parallel electromagnetic force acting on the electron Þ kfluid element, which includes the magnetic mirror force, the force from $\delta E _ { \parallel } ,$ , and the nonlinear ponderomotive force $\delta \mathbf { B } _ { \perp } \cdot \nabla \delta \phi$ due to deviak ?  rtion from the Alfvénic state. The ponderomotive force is responsible for the generation of convective cells and zonal currents (i.e., the “dynamo” effect). The detailed expression of these two terms can be found in Appendix E. Note that if we have the expression for pressure terms (including the pressure terms in $\delta \mathbb { P }$ and dN), the system of Eqs. (18), (19), (24), (25), and (26) is closed. For example, if the isothermal condition is used for electron $\delta P _ { \perp e } = \delta P _ { \parallel e } = \delta n _ { e } T _ { e }$ , the electron kinetic ? ¼ k ¼effects are neglected from the system. Next, we show how the fluid and kinetic electron responses are included in the GTC simulation model.

# 2. Electron drift kinetic equation

We separate the electron distribution function into an analytic part and a non-analytic part, $\delta f _ { e } = \delta f _ { e } ^ { a } + \delta h _ { \epsilon }$ . Correspondingly, we separate the $\delta A _ { \parallel }$ ¼into an analytic part $\delta A _ { \parallel } ^ { a }$ þand a non-analytic part $\delta A _ { \parallel } ^ { n a }$ , while dAa is the leading-order portion of $\delta A _ { \parallel }$ with $k _ { \parallel } \neq 0 .$ k In addition, any perkturbed field can be separated into a flux surface-averaged zonal part and the remaining non-zonal part, $\delta U ( \psi , \theta , \zeta ) = \delta U _ { 0 0 } ( \psi \bar { { } } ) + \delta U _ { n z } ( \psi , \theta , \zeta )$ . $\delta A _ { \parallel } ^ { a }$ ðcan be linked to a inductive potential,

$$
\frac {\partial}{\partial t} \delta A _ {\parallel} ^ {a} = \mathbf {b} _ {0} \cdot \nabla \delta \phi_ {i n d}. \tag {27}
$$

The remaining $\delta A _ { \parallel } ^ { n a }$ can be calculated using momentum equation, Eq. (26),

$$
\begin{array}{l} e n _ {0 e} \frac {\partial}{\partial t} \left[ \left(- \frac {c ^ {2}}{\omega_ {p e} ^ {2}} \nabla_ {\perp} ^ {2} + \frac {n _ {0 e} + \delta n _ {e}}{n _ {0 e}}\right) \delta A _ {\parallel} ^ {n a} - \sum_ {s \neq e} \frac {m _ {e} Z _ {s}}{e ^ {2} n _ {0 e}} n _ {0 s} \delta u _ {\parallel s} \right] \\ = \nabla \cdot \mathbb {P} ^ {n a} + \delta \Xi^ {n a} + \frac {e n _ {0 e} c ^ {2}}{\omega_ {p e} ^ {2}} \nabla_ {\perp} ^ {2} (\mathbf {b} _ {0} \cdot \nabla \delta \phi_ {i n d}), \tag {28} \\ \end{array}
$$

where the expressions of $\delta \mathbb { P } ^ { n a }$ and $\delta \Xi ^ { n a }$ can be found in Appendix E. In practice, the Laplacian terms and ion parallel flow terms in the lefthand side can be neglected due to small electron mass, and Eq. (28) becomes the electron parallel force balance equation.

We can now use the $\delta A _ { \parallel } ^ { a }$ to define $\delta f _ { e } ^ { a }$ from the leading-order k terms of the electron drift kinetic equation

$$
\begin{array}{l} \frac {v _ {\parallel} \mathbf {B} _ {0} \cdot \nabla \delta f _ {e} ^ {a}}{B _ {0}} \equiv - v _ {\parallel} \frac {\delta \mathbf {B} _ {\perp} ^ {a}}{B _ {0}} \cdot \nabla f _ {0 e} - \frac {\mu v _ {\parallel}}{B _ {0} T _ {e}} \delta \mathbf {B} _ {\perp} ^ {a} \cdot \nabla B _ {0} f _ {0 e} \\ + \frac {e v _ {\parallel}}{T _ {e}} \mathbf {b} _ {0} \cdot \nabla \phi_ {e f f} f _ {0 e} - \frac {\mu v _ {\parallel}}{T _ {e}} \mathbf {b} _ {0} \cdot \nabla \delta B _ {\parallel} f _ {0 e} \\ + e \frac {\delta \mathbf {B} _ {\perp} ^ {a}}{B _ {0}} \cdot \nabla \phi_ {e q} \frac {v _ {\parallel}}{T _ {e}} f _ {0 e}, \tag {29} \\ \end{array}
$$

where we have assumed Maxwellian for the electron equilibrium distribution function, and the difference between $B _ { 0 }$ and $B _ { \parallel } ^ { * }$ has been dropped for the electron since $m _ { e } v _ { \parallel } \nabla \times \mathbf { b } _ { 0 } / ( e B _ { 0 } ) \ll 1$ . $\delta \mathbf { B } _ { \perp } ^ { a } \equiv \mathbf { b } _ { 0 } \times \nabla \delta A _ { \parallel } ^ { a } , \phi _ { e f f } \equiv \delta \phi _ { i n d } + \delta \phi _ { n z }$ kr. The name $\phi _ { e f f }$ ð Þ comes from ?the relation $E _ { \parallel } = - \mathbf { b } _ { 0 } \cdot \nabla \phi _ { e f f } - \partial _ { t } \delta A _ { \parallel } ^ { n a }$ , so $\phi _ { e f f }$ acts as an effective kanalytic potential. The solution of Eq. (29) is

$$
\begin{array}{l} \delta f _ {e} ^ {a} = \frac {e \phi_ {\text { eff }}}{T _ {e}} f _ {0 e} - \frac {\mu}{T _ {e}} \delta B _ {\parallel , n z} f _ {0 e} + \frac {\partial f _ {0 e}}{\partial \psi_ {0}} \delta \psi^ {a} + \frac {\partial f _ {0 e}}{\partial \alpha_ {0}} \delta \alpha^ {a} \\ - \frac {e}{T _ {e}} \frac {\partial \phi_ {e q}}{\partial \psi_ {0}} f _ {0 e} \delta \psi^ {a}, \tag {30} \\ \end{array}
$$

where $\delta \psi ^ { a }$ and $\delta \mathsf { \alpha } ^ { a }$ are defined through $\mathbf { B } _ { 0 } \cdot \nabla \delta \psi ^ { a } = - \delta \mathbf { B } _ { \perp } ^ { a } \cdot \nabla \psi _ { 0 } ,$ ${ \bf B } _ { 0 } \cdot \nabla \alpha ^ { a } = - \delta { \bf B } _ { 1 } ^ { a } \cdot \nabla \alpha _ { 0 } .$ , and $\psi _ { 0 }$ and $\mathtt { \Omega } \mathtt { \backslash } \mathtt { q } _ { 0 }$  r ¼  ?  rcomes from the Clebsch rep- r ¼resentation $\mathbf { B } _ { 0 } = \overline { { \nabla } } \psi _ { 0 } \times \nabla \alpha _ { 0 } . \ \delta \psi ^ { a }$ and $\delta \mathsf { \alpha } ^ { a }$ can be solved from $\partial _ { t } \delta \psi ^ { a } = - \partial _ { x _ { 0 } } \delta \phi _ { i n d } , \bar { \partial _ { t } } \delta \alpha ^ { a } = \partial _ { \psi _ { 0 } } \delta \phi _ { i n d }$ once $\delta \phi _ { i n d }$ is determined.

¼  ¼By integrating the above equation in velocity space, we can obtain $\delta \phi _ { i n d } ,$ ,

$$
\begin{array}{l} \frac {e \delta \phi_ {i n d}}{T _ {e}} = \frac {\delta n _ {e} ^ {a}}{n _ {0 e}} - \frac {e \delta \phi_ {n z}}{T _ {e}} + \frac {\delta B _ {\parallel , n z}}{B _ {0}} - \frac {\partial \ln n _ {0 e}}{\partial \psi_ {0}} \delta \psi^ {a} - \frac {\partial \ln n _ {0 e}}{\partial \alpha_ {0}} \delta \alpha^ {a} \\ + \frac {e}{T _ {e}} \frac {\partial \phi_ {e q}}{\partial \psi_ {0}} \delta \psi^ {a}, \tag {31} \\ \end{array}
$$

where $\delta n _ { e } ^ { a } = \int d \mathbf { v } \delta f _ { e } ^ { a }$ is the analytic electron density. In the case where ¼electron kinetic effects are not important, $\delta h _ { e } = 0$ can be assumed, and $\delta n _ { e } ^ { a }$ can be directly approximated by $\delta n _ { e , n z } .$ The pressure terms can also be calculated from $\begin{array} { r } { \delta f _ { e } , \delta P _ { \perp e } = \delta P _ { \perp e } ^ { a } = \int d \mathbf { v } \mu B _ { 0 } \delta f _ { e } } \end{array}$ , and $\begin{array} { r } { \delta P _ { \parallel e } = \delta P _ { \parallel e } ^ { a } = \int d \mathbf { v } m v _ { \parallel } ^ { 2 } \delta f _ { e } ^ { a } } \end{array}$ ? ¼ ? ¼. Therefore, the system is closed, and no k ¼ k ¼ k kinetic electron effect is included in the system.

To incorporate the kinetic response, $\delta h _ { e }$ needs to be evaluated. The governing equation of $\delta h _ { e }$ can be obtained by subtracting $\delta f _ { e } ^ { a }$ from the original DKE equation

$$
L \delta h _ {e} = - \delta L f _ {0 e} - L \delta f _ {e} ^ {a}.
$$

Defining electron particle weight $w _ { e } = \delta h _ { e } / f _ { e } ,$ , we can get the equation for $w _ { e } ,$

$$
\begin{array}{l} \frac {d w _ {e}}{d t} = L \frac {\delta h _ {e}}{f _ {e}} = - \left(1 - \frac {\delta f _ {e} ^ {a}}{f _ {0 e}} - w _ {e}\right) \left(\frac {1 + \delta f _ {e} ^ {a} / f _ {0 e}}{f _ {0 e}} \delta L f _ {0 e} + L \frac {\delta f _ {e} ^ {a}}{f _ {0 e}}\right) \\ = - \left(1 - \frac {\delta f _ {e} ^ {a}}{f _ {0 e}} - w _ {e}\right) \frac {1 + \delta f _ {e} ^ {a} / f _ {0 e}}{f _ {0 e}} \times \left\{\left(v _ {| |} \frac {\delta \mathbf {B} _ {\perp}}{B _ {| |} ^ {*}} + \delta \mathbf {v} _ {E} + \mathbf {v} _ {b | |}\right) \cdot \nabla | _ {\mu} f _ {0 e} \right. \\ - \frac {1}{m _ {e}} \left[ \frac {\mu \delta \mathbf {B} _ {\perp} \cdot \nabla \left(B _ {0} - \frac {e}{\mu} \phi_ {e q}\right)}{B _ {| |} ^ {*}} - e \frac {\mathbf {B} ^ {*}}{B _ {| |} ^ {*}} \cdot \nabla \left(\delta \phi - \frac {\mu}{e} \delta B _ {| |}\right) - e \frac {\partial \delta A _ {| |}}{\partial t} \right] \\ \left. \times \frac {\partial}{\partial v _ {\parallel}} f _ {0 e} \right\} - \left(1 - \frac {\delta f _ {e} ^ {a}}{f _ {0 e}} - w _ {e}\right) \left(\frac {\partial}{\partial t} \frac {\delta f _ {e} ^ {a}}{f _ {0 e}} + \dot {\mathbf {R}} \cdot \nabla | _ {\mu} \frac {\delta f _ {e} ^ {a}}{f _ {0 e}} + \dot {v} _ {\parallel} \frac {\partial}{\partial v _ {\parallel}} \frac {\delta f _ {e} ^ {a}}{f _ {0 e}}\right). \tag {32} \\ \end{array}
$$

After solving $\delta h _ { e } ,$ the non-analytic part of the pressure terms is calculated following $\begin{array} { r } { \delta P _ { \perp . e } ^ { n a } = \int d \mathbf { v } \mu \dot { B } _ { 0 } \delta \bar { h } _ { e } } \end{array}$ and $\begin{array} { r } { \delta P _ { \parallel , e } ^ { \acute { n } a } = \int d \mathbf { v } m v _ { \parallel } ^ { 2 } \delta h _ { \epsilon } } \end{array}$ . The ? ¼ k ¼integration can be done numerically in velocity space.

Note that to include the kinetic response, one needs to calculate dnae in Eq. (31), $\delta n _ { e } ^ { a } = \delta n _ { e } - \int d \mathbf { v } \delta h _ { e }$ . So, the equations of $\delta h _ { e }$ and $\delta \phi _ { i n d }$ are coupled. In addition, $\delta \phi _ { i n d }$ is not formally defined. By properly choosing the definition of $\delta \phi _ { i n d }$ or $\delta A _ { | | } ^ { a } ,$ , we can solve the kinetic response. In Secs. II B 3 and $\mathrm { I I B 4 , }$ k we introduce two schemes that are implemented in GTC, which correspond to two ways to define $\delta \phi _ { i n d }$ or $\delta A _ { \parallel } ^ { a }$ .

# 3. Conservative scheme

The conservative scheme was developed in Ref. 39, where the exact DKE is solved to preserve the full electron dynamics, including the collisionless tearing mode. Note that the superscrip $\vec { \mathbf { \nabla } } _ { \mathbf { \lambda } } ^ { \alpha } \vec { \mathbf { a } } ^ { \gamma }$ in the conservative scheme means analytic. In the conservative scheme, $\delta \phi _ { i n d }$ is chosen such that the analytic density is exactly the non-zonal density,

$$
\int \delta f _ {e} ^ {a} d \mathbf {v} = \delta n _ {e, n z} \equiv \delta n _ {e} ^ {a}. \tag {33}
$$

From Eq. (31), we obtain the expression of $\delta \phi _ { i n d } ,$

$$
\begin{array}{l} \frac {e \delta \phi_ {i n d}}{T _ {e}} = \frac {\delta n _ {e , n z}}{n _ {0 e}} - \frac {e \delta \phi_ {n z}}{T _ {e}} + \frac {\delta B _ {\parallel , n z}}{B _ {0}} - \frac {\partial \ln n _ {0 e}}{\partial \psi_ {0}} \delta \psi^ {a} \\ - \frac {\partial \ln n _ {0 e}}{\partial \alpha_ {0}} \delta \alpha^ {a} + \frac {e}{T _ {e}} \frac {\partial \phi_ {e q}}{\partial \psi_ {0}} \delta \psi^ {a}. \tag {34} \\ \end{array}
$$

We can solve the time derivative of $\delta f _ { e } ^ { a }$ in Eq. (32) by using

$$
\begin{array}{l} \frac {\partial \delta f _ {e} ^ {a}}{f _ {0 e} \partial t} = \frac {1}{n _ {0 e}} \left(\frac {\partial \delta n _ {e}}{\partial t} - \frac {\partial \delta n _ {e , 0 0}}{\partial t}\right) + \frac {1}{B _ {0}} \left(1 - \frac {\mu B _ {0}}{T _ {e}}\right) \frac {\partial \delta B _ {\parallel , n z}}{\partial t} \\ + \left[ \frac {1}{f _ {0 e}} \frac {\partial f _ {0 e}}{\partial T _ {e}} \frac {\partial T _ {e}}{\partial \psi_ {0}} + \frac {1}{f _ {0 e}} \frac {\partial f _ {0 e}}{\partial u _ {| | 0 e}} \frac {\partial u _ {| | 0 e}}{\partial \psi_ {0}} \right] \frac {\partial \delta \psi^ {a}}{\partial t} \\ + \left[ \frac {1}{f _ {0 e}} \frac {\partial f _ {0 e}}{\partial T _ {e}} \frac {\partial T _ {e}}{\partial \alpha_ {0}} + \frac {1}{f _ {0 e}} \frac {\partial f _ {0 e}}{\partial u _ {| | 0 e}} \frac {\partial u _ {| | 0 e}}{\partial \alpha_ {0}} \right] \frac {\partial \delta \alpha^ {a}}{\partial t}. \tag {35} \\ \end{array}
$$

The terms in the first bracket can be evaluated from the continuity equation, $\partial _ { t } \delta \alpha ^ { a }$ and $\partial _ { t } \delta \psi ^ { a }$ , can be replaced by $\partial _ { \psi _ { 0 } } \delta \phi _ { i n d }$ and $- \partial _ { \alpha _ { 0 } } \delta \phi _ { i n d } .$ The $\partial _ { t } \delta n _ { e , 0 0 }$ term can be easily evaluated after calculating $\partial _ { t } \delta n _ { \epsilon }$ when solving the continuity equation. The detailed implementation to solve $w _ { e }$ can be seen in Appendix A. Note that the $\delta \mathbf { B } _ { \perp }$ in Eqs. (24), (28), and (32) is the total magnetic perturbation.

The non-zonal density in Eq. (34) includes the contribution from wave–particle resonance, so the superscript $\ddot { \textbf { a } }$ in the conservative model actually represents an analytic contribution instead of the adiabatic one.

# 4. Fluid–kinetic hybrid electron model

The fluid–kinetic hybrid scheme has been developed36–38,40 by expanding the electron DKE using the small electron-to-ion mass ratio to reduce the particle noise and to overcome the electron Courant condition. Note that in the hybrid scheme, all superscript $\ddot { \textbf { a } }$ means adiabatic, which will be explained later. Here, we separate $\delta A _ { \parallel }$ according to the $k _ { \parallel }$ component, $\delta A _ { \parallel } = \delta A _ { \parallel } ^ { a } + \delta A _ { \parallel } ^ { n a }$ , where the $\delta A _ { \parallel } ^ { a }$ is defined k kthrough Eq. (26) by only keeping the linear terms with $k _ { \parallel } \neq 0$ while taking the limit $m _ { e } = 0 ,$ , and the $\delta A _ { \parallel } ^ { n a }$ k ¼6includes all remaining nonlinear terms, terms with $k _ { \parallel } = 0 ;$ k and the kinetic terms caused by finite $m _ { e } .$ . In turn, $\delta \phi _ { i n d }$ k ¼is defined though b0 $\cdot \nabla \phi _ { i n d } = \partial _ { t } \delta A _ { \parallel } ^ { a }$ .

Since we have defined $\delta A _ { \parallel } ^ { a } ,$ there is no freedom to adjust the definition of $\delta \phi _ { i n d : }$ k, and we only have the relation Eq. (31). We can notice that, unlike the conservative scheme, here we have $\delta f _ { e } = \delta f _ { e } ^ { a } + \delta h _ { e }$ , and $\delta n _ { e } ^ { a } = \int \delta f _ { e } ^ { a }$ only contains the adiabatic part and has no contribu-¼tion from wave–particle resonance. So, the superscript $^ { \ast } a ^ { \ast }$ means adiabatic in the hybrid scheme. All perturbed quantities in Eq. (31) have no $k _ { \parallel } = 0$ components. Because the equations of $\delta h _ { e }$ and $\delta \phi _ { i n d }$ are smallness parameter of k ¼coupled, the equations must be solved order by order based on a $\sqrt { m _ { e } / ( m _ { i } \beta _ { e } ) } . ^ { 3 6 }$ We expand $\delta \phi _ { i n d } ^ { ( 0 ) }$ to $\delta \phi _ { i n d } ^ { ( 0 ) } + \delta \phi _ { i n d } ^ { ( 1 ) } + \cdot \cdot \cdot$ ð Þ . For kth order, a corresponding adiabatic þ þresponse df a;ðkÞ e $\delta f _ { e } ^ { a , ( k ) }$ can be defined to satisfy Eq. (30).

In the 0th order, $\delta h _ { e } ^ { ( 0 ) }$ is assumed to be 0, we can solve the 0th order $\delta \phi _ { i n d } ^ { ( 0 ) }$ ,

$$
\begin{array}{l} \frac {e \delta \phi_ {i n d} ^ {(0)}}{T _ {e}} = \frac {\delta n _ {e , n z}}{n _ {0 e}} - \frac {e \delta \phi_ {n z}}{T _ {e}} + \frac {\delta B _ {\parallel , n z}}{B _ {0}} - \frac {\partial \ln n _ {0 e}}{\partial \psi_ {0}} \delta \psi^ {a} - \frac {\partial \ln n _ {0 e}}{\partial \alpha_ {0}} \delta \alpha^ {a} \\ + \frac {e}{T _ {e}} \frac {\partial \phi_ {e q}}{\partial \psi_ {0}} \delta \psi^ {a}. \\ \end{array}
$$

Then, $\delta h _ { e } ^ { ( 0 ) }$ and $\delta \phi _ { i n d } ^ { ( 0 ) }$ are used in the governing equations for $\delta \psi ^ { a }$ and $\delta \mathsf { \alpha } ^ { a }$ and the pressure terms in the continuity equation. The adiabatic parallel potential is solved from $\partial _ { t } \delta A _ { \parallel } ^ { a } =  { \mathbf { b } } _ { 0 } \cdot \nabla \delta \phi _ { i n d } ^ { ( 0 ) }$ . Note that even in the zeroth order, $\delta A _ { \parallel } ^ { n a }$ kis finite due to nonlinear effects. The imporktant non-resonant parallel flow led by the ponderomotive force is included, $\partial _ { t } \delta A _ { \parallel } ^ { n a } \stackrel { - } { \sim } \left\{ \delta { \bf B } _ { \perp } \cdot \nabla [ \delta \phi _ { i n d } - T _ { e } \delta B _ { \parallel } ^ { - } / ( e B _ { 0 } ) ] / B _ { 0 } \right\} _ { k _ { \parallel } = 0 } .$ . The exact $\delta A _ { \parallel } ^ { n a }$ should be solved from $\operatorname { E q . }$ k¼(28). In the hybrid scheme, the klinear part of $\delta A _ { \parallel }$ with $k _ { \parallel } = 0$ is intentionally dropped, thus removing k k ¼the linear parallel acceleration from $E _ { \parallel }$ with $k _ { \parallel } = 0$ component. k k ¼Therefore, the hybrid scheme does not include the tearing parity, and the linear tearing mode is excluded from the system. While the passive tearing component in $\delta A _ { \parallel }$ can be observed due to nonlinear interacktion.93 At the 0th order, the definition of $\delta \phi _ { i n d }$ in the conservative scheme is the same as $\delta \phi _ { i n d } ^ { ( 0 ) }$ ind in the hybrid scheme, and the two schemes are identical.

In Ref. 36, the linear dispersion relation is discussed, and the nonlinear $\delta A _ { \parallel } ^ { n a }$ does not appear in the linear model. In Ref. 37, the zonal kpart of Ampere’s law is calculated, but the nonlinear non-resonance parallel flow associated with $\begin{array} { r } { \delta \mathbf { B } _ { \perp } \cdot \nabla \Big ( \delta \phi - \frac { T _ { e } } { e } \delta B _ { \parallel } / B _ { 0 } \Big ) / B _ { 0 } } \end{array}$ term in $\delta A _ { \parallel } ^ { n a }$ is attributed to $\delta h _ { e }$ . As a result, the nonlinear non-resonance parkallel flow can only be retained after calculating $\delta h _ { e }$ , leading to the inconsistency between the fluid electron model in GTC and the common MHD theory. In Ref. 93, several important nonlinear terms are retained in $\delta A _ { | | } ^ { n a }$ . The complete $\delta A _ { \parallel } ^ { n a }$ presented in this paper [solved k kfrom Eq. (28)] has incorporated higher-order nonlinear terms compared to previous works.

Next, we show how to include the higher-order kinetic corrections $\delta h _ { e } .$ . The higher-order $\delta \phi _ { i n d }$ and $\delta f _ { e } ^ { a }$ are needed before being inserted into any other equations. $\delta \phi _ { i n d } ^ { ( 0 ) }$ and the corresponding $\delta f _ { e } ^ { a , ( 0 ) }$ are used in the electron weight equation Eq. (32) to calculate the firstorder electron kinetic response $\delta h _ { e } ^ { ( 1 ) }$ . In Eq. (32), the nonlinear ponderomotive force term and the non-adiabatic $\partial _ { t } A _ { \parallel } ^ { n a }$ term are removed ktogether, since the parallel acceleration from ponderomotive force are mostly balanced with the nonlinear $\delta A _ { \parallel } ^ { n a } , \quad [ \delta \mathbf { B } _ { \perp } / B _ { 0 }$ $\begin{array} { r } { \cdot \nabla \big ( \delta \phi _ { i n d } - \frac { \mu } { e } \delta B _ { \parallel } \big ) \big ] _ { k _ { \parallel } = 0 } + \partial _ { t } \delta A _ { \parallel } ^ { n a } \approx 0 . } \end{array}$ .

Then, $\delta h _ { e } ^ { ( 1 ) }$ k  k¼ þ k 	is used in Eq. (31) to calculate $\delta \phi _ { i n d } ^ { ( 1 ) } .$ /ð1Þind and accordingly, , $\delta f _ { e } ^ { a , ( 1 ) }$ can be obtained. This procedure can be repeated until the desired accuracy is obtained. A tricky part is the $\partial _ { t } \delta f _ { e } ^ { a } / f _ { 0 e }$ term in Eq. (32). Due to the different definition of $\delta \phi _ { i n d }$ than that in the conservative scheme, the time derivative of $\delta f _ { e } ^ { a }$ in the hybrid scheme can be written as

$$
\begin{array}{l} \frac {\partial \delta f _ {e} ^ {a}}{f _ {0 e} \partial t} = \frac {1}{n _ {0 e}} \frac {\partial \delta n _ {e , n z} ^ {a}}{\partial t} + \frac {1}{B _ {0}} \left(1 - \frac {\mu B _ {0}}{T _ {e}}\right) \frac {\partial \delta B _ {\parallel , n z}}{\partial t} \\ + \left[ \frac {1}{f _ {0 e}} \frac {\partial f _ {0 e}}{\partial T _ {e}} \frac {\partial T _ {e}}{\partial \psi_ {0}} + \frac {1}{f _ {0 e}} \frac {\partial f _ {0 e}}{\partial u _ {| | 0 e}} \frac {\partial u _ {| | 0 e}}{\partial \psi_ {0}} \right] \frac {\partial \delta \psi^ {a}}{\partial t} \\ + \left[ \frac {1}{f _ {0 e}} \frac {\partial f _ {0 e}}{\partial T _ {e}} \frac {\partial T _ {e}}{\partial \alpha_ {0}} + \frac {1}{f _ {0 e}} \frac {\partial f _ {0 e}}{\partial u _ {\parallel 0 e}} \frac {\partial u _ {\parallel 0 e}}{\partial \alpha_ {0}} \right] \frac {\partial \delta x ^ {a}}{\partial t}. \tag {36} \\ \end{array}
$$

To simplify the numerical operation, we choose to use the final value of $\partial _ { t } n _ { e , n z } ^ { a } , \partial _ { \boldsymbol { \alpha } _ { 0 } } \delta \phi _ { i n d } , \partial _ { \boldsymbol { \psi } _ { 0 } } \delta \phi _ { i n d }$ instead of using the kth order values. To calculate $\partial _ { t } \delta n _ { e , n z } ^ { a }$ and $\delta B _ { \parallel , n z } ,$ we need to store the $\delta n _ { e , n z } ^ { a }$ and $\delta B _ { \parallel , n z }$ valk kues for current step and previous step, and directly take the time derivative. However, this will cause a time step mismatch between $d h _ { e } / d t$ and $\partial _ { t } \delta f _ { e } ^ { a } .$ . The simulation time step must be small enough to overcome the numerical error due to this operation. The time step size can usually be set through a convergence study. After the iterations, the complete $\delta \phi _ { i n d }$ and $\delta h _ { e }$ can be used for the next step equations.

# 5. Reduction to electrostatic simulation model

The fluid–kinetic hybrid electron model for electromagnetic scenario is not valid when $\beta _ { e } < m _ { e } / m _ { i } .$ , where the shear-Alfvén wave phase velocity is faster than the electron thermal velocity. In this low-$\beta _ { e }$ regime, the electrostatic perturbations dominate the turbulence dynamics, so the hybrid model can be reduced to the electrostatic model. This scheme was developed in Ref. 71. Similar to the splitweight algorithm, we also separate the electron response into adiabatic and non-adiabatic responses. However, using the iterative hybrid algorithm, we can overcome the electron Courant condition. In the electrostatic simulation, the analytic part of the electron response is defined as the adiabatic response

$$
\delta f _ {e} ^ {a} \equiv \frac {e \delta \phi_ {n z}}{T _ {e}} f _ {0 e}. \tag {37}
$$

The governing equation of the electron weight equation becomes

$$
\begin{array}{l} \frac {d w _ {e}}{d t} = - \left(1 - \frac {e \delta \phi_ {n z}}{T _ {e}} - \delta h _ {e}\right) \frac {1 + e \delta \phi_ {n z} / T _ {e}}{f _ {0 e}} \\ \times \left(\delta \mathbf {v} _ {E} \cdot \nabla | _ {\mu} f _ {0 e} + \frac {e}{m _ {e}} \frac {\mathbf {B} ^ {*}}{B _ {| |} ^ {*}} \cdot \nabla \delta \phi \frac {\partial}{\partial v _ {| |}} f _ {0 e}\right) \\ - \left(1 - \frac {e \delta \phi_ {n z}}{T _ {e}} - \delta h _ {e}\right) \left(\frac {\partial}{\partial t} \frac {e \delta \phi_ {n z}}{T _ {e}} + \dot {\mathbf {R}} \cdot \nabla | _ {\mu} \frac {e \delta \phi_ {n z}}{T _ {e}}\right). \tag {38} \\ \end{array}
$$

In the leading order, we assume $\delta h _ { e } ^ { ( 0 ) } = 0 ,$ so $\delta n _ { e , n z } ^ { ( 0 ) } = n _ { 0 e } e \delta \phi _ { n z } ^ { ( 0 ) } / T _ { e } ,$ ¼ ¼and the Poisson equation can be solved. Note that this leading-order assumption is only for the non-zonal component of electrons, so only the non-zonal potential is solved

$$
\sum_ {s \neq e} \frac {Z _ {s} n _ {0 s}}{T _ {s}} \left(\delta \phi_ {n z} ^ {(0)} - \delta \tilde {\phi} _ {s} ^ {(0)}\right) + \frac {e ^ {2} \delta \phi_ {n z} ^ {(0)}}{T _ {e}} n _ {0 e} = \sum_ {s \neq e} Z _ {s} \delta \bar {n} _ {n z, s}. \tag {39}
$$

Then, this $\phi _ { n z } ^ { ( 0 ) }$ is substituted in Eqs. (37) and (38) to solve $\delta f _ { e } ^ { a , ( 1 ) }$ and $\delta h _ { e } ^ { ( 1 ) }$ . The non-adiabatic density can be added to Eq. (39) to solve the next-order potential

$$
\begin{array}{l} \sum_ {s \neq e} \frac {Z _ {s} n _ {0 s}}{T _ {s}} \left(\delta \phi_ {n z} ^ {(1)} - \delta \tilde {\phi} _ {s} ^ {(1)}\right) + \frac {e ^ {2} \delta \phi_ {n z} ^ {(1)}}{T _ {e}} n _ {0 e} \\ = \sum_ {s \neq e} Z _ {s} \delta \bar {n} _ {n z, s} - e \left(\int d \mathbf {v} \delta h _ {e} ^ {(1)}\right) _ {n z}. \tag {40} \\ \end{array}
$$

This iteration process can be repeated until the desired accuracy is reached. Then, the zonal component potential can be solved using the flux-averaged Poisson equation

$$
\sum_ {s \neq e} \frac {Z _ {s} n _ {0 s}}{T _ {e}} \left(\delta \phi_ {0 0} - \delta \tilde {\phi} _ {0 0, s}\right) = \sum_ {s \neq e} Z _ {s} \delta \bar {n} _ {0 0, s} - e \left(\int d \mathbf {v} \delta h _ {e}\right) _ {0 0}. \tag {41}
$$

In addition to the iterative hybrid algorithm, the direct drift kinetic electron equation solver is implemented in GTC. The electron equation will be the same as the ion equations, except that all gyroaveraging is ignored. This model has been used for the simulations with static magnetic islands.81 Another different regime is the short wavelength limit $k _ { \perp } \rho _ { i } \gg 1$ , where ions can be regarded as adiabatic, $\delta n _ { i } = - n _ { 0 i } Z _ { i } \phi / T _ { e }$ ? , and only the electron equations are solved using ¼ the complete gyrokinetic equation. This model has been used for the simulations of the electron temperature gradient (ETG) mode.71

# C. Reduction to fluid models

The idea of separating the spatial–temporal scales of gyromotion to obtain the MHD equations can trace back to early work of Chew et $a l . , ^ { 9 4 }$ followed by the work of Frieman et $a l . ^ { 9 5 }$ and Kulsrud.96 Lee97,98 $\mathrm { L e e } ^ { 9 7 , 9 8 }$ has also derived the MHD equations based on the gyrokinetic equations. To demonstrate that the GTC gyrokinetic model contains the MHD physics and to delineate various fluid and kinetic physics in the gyrokinetic simulation, we reduce the GTC formulation to the two-fluid model first and then to the single-fluid MHD model in the limit of long wavelength and when the thermal ion kinetic effect can be neglected. To simplify the fluid model in GTC, we take a limit of low ion temperature, where the ion continuity equation and ion parallel momentum equations become

$$
\frac {\partial \delta n _ {i}}{\partial t} + \nabla \cdot \left[ \left(n _ {0 i} + \delta n _ {i}\right) \mathbf {v} _ {E} + n _ {0 i} \delta u _ {| | i} \frac {\mathbf {B} _ {0} + \delta \mathbf {B} _ {\perp}}{B _ {0}} \right] = 0, \tag {42}
$$

$$
n _ {0 i} \frac {\partial \delta u _ {\parallel i}}{\partial t} + \nabla \cdot (n _ {0 i} \delta u _ {\parallel i} \mathbf {v} _ {E}) + \frac {Z _ {i}}{m _ {i}} n _ {0 i} \mathbf {b} _ {0} \cdot \nabla \phi_ {e f f} = 0,
$$

where we have transformed to the ion frame such that $u _ { \parallel 0 i } = 0 ,$ , $u _ { \parallel 0 e } = - J _ { \parallel 0 } / ( e n _ { 0 e } ) . \partial _ { t } \delta u _ { \parallel i } \ll \partial _ { t } \delta u _ { \parallel e }$ k ¼is assumed due to the large mass k ¼  k ð Þ k  kratio. So, we can merely use Eq. (42) to replace the ion Vlasov equation to calculate dn and $\delta \boldsymbol { u } _ { \parallel { i } }$ . Note that the parallel acceleration from the kelectric field in (42) is essential to the ion acoustic wave. The closed two-fluid model is then formed by Eqs. (42), (16), (18), (19), (29), (31) or (34), (24), (E8a), (E8b), (16), and (28), assuming $\delta h _ { e } = 0 .$ . Note that ¼here we need to assign all the pressure to the electron pressure to keep the equilibrium force balance. The ion pressure gradient terms are neglected in the ion model to avoid the need for an ion equation of state and to derive the single-fluid ideal MHD equation. Note that GTC does not intend to implement a comprehensive two-fluid model. A more comprehensive ion fluid equation can be found in Ref. 38.

The two-fluid simulation model can be further simplified to a single-fluid ideal MHD model by assuming that $E _ { \parallel }$ and, accordingly, $\phi _ { e f f }$ can be neglected. By defining $\begin{array} { r } { \delta n = \delta n _ { e } - \sum _ { s \neq e } ^ { } Z _ { s } \delta n _ { s } / e , } \end{array}$ we get ¼  ¼6the continuity equation for the gyrocenter charge density,

$$
\begin{array}{l} \frac {\partial \delta n}{\partial t} + \mathbf {B} _ {0} \cdot \nabla \left(\frac {n _ {0} \delta u _ {\parallel}}{B _ {0}}\right) - n _ {0} \delta \mathbf {v} _ {*} \cdot \frac {\nabla B _ {0}}{B _ {0}} + \delta \mathbf {B} _ {\perp} \cdot \nabla \left(\frac {n _ {0} u _ {\parallel 0}}{B _ {0}}\right) \\ - \frac {\nabla \times \mathbf {B _ {0}}}{e B _ {0} ^ {2}} \cdot \left(\nabla \delta P _ {\parallel} + \frac {\left(\delta P _ {\perp} - \delta P _ {\parallel}\right) \nabla B _ {0}}{B _ {0}}\right) + \nabla \cdot \left(\frac {\delta P _ {\parallel} \mathbf {b} _ {0} \nabla \times \mathbf {b} _ {0} \cdot \mathbf {b} _ {0}}{e B _ {0}}\right) \\ + \delta \mathbf {B} _ {\perp} \cdot \nabla \left(\frac {n _ {0} \delta u _ {\parallel}}{B _ {0}}\right) - \frac {\mathbf {b} _ {0} \times \nabla \delta B _ {\parallel}}{e} \cdot \nabla \left(\frac {\delta P _ {\perp} + P _ {\perp 0}}{B _ {0} ^ {2}}\right) \\ - \frac {\nabla \times \mathbf {b} _ {0} \cdot \nabla \delta B _ {\parallel}}{e B _ {0} ^ {2}} (\delta P _ {\perp} + P _ {\perp 0}) = 0, \tag {43} \\ \end{array}
$$

where $\delta P = \delta P _ { e } , P _ { 0 } = P _ { 0 e }$ , $n _ { 0 } = n _ { 0 e } ,$ and $e \delta u _ { \parallel } = e \delta u _ { \parallel e }$ $\begin{array} { r } { - \sum _ { s \neq e } n _ { 0 s } Z _ { s } \delta u _ { \parallel s } / n _ { 0 e } , e u _ { \parallel 0 } = e u _ { \parallel 0 e } - \sum _ { s \neq e } n _ { 0 s } Z _ { s } u _ { \parallel 0 s } / n _ { 0 e } . \ \delta u _ { \parallel } } \end{array}$ kis still  ¼6 k k ¼solved from parallel Ampere’s law

$$
\delta u _ {\parallel} = \frac {1}{\mu_ {0} e n _ {0 e}} \nabla_ {\perp} ^ {2} \delta A _ {\parallel}. \tag {44}
$$

$\phi _ { i n d } = - \phi$ is used when calculating $\delta A _ { \parallel } ^ { a }$ and $\delta A _ { \parallel } ^ { n a }$ , assuming $\delta E _ { \parallel } = 0$ ¼ in the ideal MHD limit.

The quasi-neutrality condition effectively reduces to

$$
\frac {c ^ {2}}{v _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \phi = \frac {e \delta n}{\epsilon_ {0}}, \tag {45}
$$

in the low ion temperature limit, where c is the speed of light, $v _ { A }$ is the Alfvén velocity, and $\epsilon _ { 0 }$ is the dielectric constant of vacuum. In the ideal MHD limit, Eq. (23) is given passively by the perpendicular force balance

$$
\frac {\delta B _ {\parallel}}{B _ {0}} = - \frac {\beta_ {e}}{2} \frac {\delta P _ {\perp}}{P _ {\perp 0}} = - \frac {\beta_ {e}}{2} \frac {\partial P _ {\perp 0}}{\partial \psi_ {0}} \frac {\delta \psi}{P _ {\perp 0}}. \tag {46}
$$

The single-fluid simulation model is composed of Eqs. (43), (44), (45), (46), (29), (31) or (34), (E8a), (E8b), and (28), assuming dh 0. We should note that $\phi _ { e f f }$ ¼in these equations should be explicitly set to 0, and the perturbed electron pressure in Eqs. (E8a) and (E8b) stands for the total perturbed pressure.

We can recover the linear ideal MHD dispersion relation from this single-fluid simulation model. Combining the quasi-neutrality condition in long wavelength limit, Eq. (45); the Ampere’s law, Eq. (44); the single-fluid continuity equation, Eq. (43); the $B _ { \parallel }$ equation, Eq. (46);

TABLE I. Verification of two-fluid model (TF) and single-fluid (SF) model using gyrokinetic ion model with $T _ { i } \approx 0 .$ . 

<table><tr><td>Simulation model</td><td>Real frequency (kHz)</td><td>Growth rate ( $\times 10^{3}$ /s)</td></tr><tr><td>GK-ion</td><td>43.90</td><td>29.49</td></tr><tr><td>Two fluid</td><td>44.00</td><td>29.58</td></tr><tr><td>Single fluid</td><td>44.03</td><td>29.82</td></tr></table>

and by further assuming $k _ { \parallel } \ll k _ { \perp } , k _ { \perp } L _ { B } \gg 1$ , the commonly used k  ? ? ideal MHD dispersion relation52,99 can be found as follows:

$$
\begin{array}{l} 0 = \frac {\omega^ {2}}{v _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi + i \mathbf {B} _ {0} \cdot \nabla \left(\frac {\nabla_ {\perp} ^ {2} (k _ {\parallel} \phi)}{B _ {0}}\right) + i \mathbf {b} _ {0} \\ \times \nabla (k _ {\parallel} \phi) \cdot \nabla \left(\frac {\mu_ {0} J _ {\parallel 0}}{B _ {0}}\right) \\ - i \omega \mu_ {0} \frac {2 \mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}} \cdot \nabla \delta P. \\ \end{array}
$$

A brief derivation is presented in Appendix H. Note that the kinetic effect from the ion diamagnetic frequency $\omega _ { P i } ^ { * }$ does not appear in the dispersion relation, since we have dropped the ion pressure terms in the ion fluid equation.

In the ideal MHD simulation, we have shown that the incorporation of $\cdot \delta B _ { \parallel }$ component in the continuity equation is critical to the kink kinstability calculation. This important effect of $\delta B _ { \parallel }$ is also found for other instabilities.40,100,101 kAnother important parameter for kink modes is the equilibrium parallel current. In particular, we show that the poloidal variation o $: J _ { \parallel 0 } ,$ which is normally ignored in other gyrokiknetic simulations, needs to be calculated accurately. In Appendix G we present the numerical method used in GTC for $J _ { \parallel 0 }$ calculation.

kThe fluid simulation model is verified by the simulation of reversed-shear Alfvén eigenmode (RSAE). For this verification, we reduce the thermal ion temperature to $T _ { i } = T _ { e } / .$ 10000 0. Both the ¼ 	thermal ions and electrons can be well described by the fluid model. We carried out three simulations, the first of which used the gyrokinetic thermal ion model and fluid electron model, the second one used the fluid thermal ion model and fluid electron model, and the third one used the single-fluid model for thermal ions and electrons. The energetic particles are described by the gyrokinetic model in all three simulations. Table I shows that the three simulations agree well on the real frequency and growth rate. We have also carried out simulations on other modes, like the internal kink mode and NTM, to verify the implementation of the fluid model.

![](images/9b93f7925264413dbf38756a932be8e26efb946ca766f142bd878fc7cf492b09.jpg)

<details>
<summary>heatmap</summary>

| R    | N     | Value  |
|------|-------|--------|
| 0.8  | 0.4   | -0.6   |
| 0.8  | 0.2   | -0.4   |
| 0.8  | 0.0   | -0.2   |
| 0.8  | -0.2  | 0.0    |
| 0.8  | -0.4  | 0.2    |
| 1.0  | 0.4   | -0.6   |
| 1.0  | 0.2   | -0.4   |
| 1.0  | 0.0   | -0.2   |
| 1.0  | -0.2  | 0.0    |
| 1.0  | -0.4  | 0.2    |
| 1.2  | 0.4   | -0.6   |
| 1.2  | 0.2   | -0.4   |
| 1.2  | 0.0   | -0.2   |
| 1.2  | -0.2  | 0.0    |
| 1.2  | -0.4  | 0.2    |
</details>

FIG. 1. ^d current. Normalized by $1 / R _ { 0 } ,$ where $R _ { 0 }$ is the major radius.

![](images/eeec02d1f33eb8f4c7f4a0b2d683048ae2324d23f933331b62f5526f1f801191.jpg)

<details>
<summary>heatmap</summary>

| R    | N     | Value |
|------|-------|-------|
| 0.6  | -0.4  | 0.25  |
| 0.6  | -0.2  | 0.50  |
| 0.6  | 0.0   | 1.00  |
| 0.6  | 0.2   | 1.50  |
| 0.6  | 0.4   | 2.00  |
| 0.8  | -0.4  | 0.25  |
| 0.8  | -0.2  | 0.50  |
| 0.8  | 0.0   | 1.00  |
| 0.8  | 0.2   | 1.50  |
| 0.8  | 0.4   | 2.00  |
| 1.0  | -0.4  | 0.25  |
| 1.0  | -0.2  | 0.50  |
| 1.0  | 0.0   | 1.00  |
| 1.0  | 0.2   | 1.50  |
| 1.0  | 0.4   | 2.00  |
| 1.2  | -0.4  | 0.25  |
| 1.2  | -0.2  | 0.50  |
| 1.2  | 0.0   | 1.00  |
| 1.2  | 0.2   | 1.50  |
| 1.2  | 0.4   | 2.00  |
</details>

(a） m = 0 component

![](images/82a915e9396456f91d27809dece3eda1ff43529e48d1c7d6b021390b746ff40a.jpg)

<details>
<summary>heatmap</summary>

| R    | N     | Value  |
|------|-------|--------|
| 0.6  | -0.4  | -0.3   |
| 0.6  | -0.2  | -0.2   |
| 0.6  | 0.0   | -0.1   |
| 0.6  | 0.2   | 0.0    |
| 0.6  | 0.4   | 0.1    |
| 0.8  | -0.4  | -0.2   |
| 0.8  | -0.2  | -0.1   |
| 0.8  | 0.0   | 0.0    |
| 0.8  | 0.2   | 0.1    |
| 0.8  | 0.4   | 0.2    |
| 1.0  | -0.4  | -0.1   |
| 1.0  | -0.2  | 0.0    |
| 1.0  | 0.0   | 0.1    |
| 1.0  | 0.2   | 0.2    |
| 1.0  | 0.4   | 0.3    |
| 1.2  | -0.4  | 0.2    |
| 1.2  | -0.2  | 0.3    |
| 1.2  | 0.0   | 0.4    |
| 1.2  | 0.2   | 0.5    |
| 1.2  | 0.4   | 0.4    |
</details>

(b) m ≠ 0 component   
FIG. 2. Parallel current term $\mu _ { 0 } J _ { \parallel 0 } / B _ { 0 } .$ . Normalized by $1 / R _ { 0 } .$

# III. INTERNAL KINK MODE SIMULATION

The verifications of the simulation models described in Sec. II have been performed for many physics previously, e.g., in Refs. 45 and 102. While the successful verification and validation of the currentdriven MHD modes have been carried out for the first time recently.46 The DIII-D experimental shot #141216 is selected, which exhibits the characteristics of kink instability. Using the equilibrium constructed from the experiments, several codes including GTC, GAM-solver, M3D-C1, NOVA-K, and XTOR-K have been benchmarked on the kink instability with and without kinetic effects. Then, GTC is used to conduct more than 5000 simulations, in which the equilibria are constructed from DIII-D shots. The simulation data are used to build a database and train a surrogate model based on deep learning methods.76 In this section, we show the important physical parameters for simulating kink modes and the physical insights on the excitation of kink modes we have learned from the simulations.

Since kink instability is driven primarily by parallel current and pressure gradient, it is necessary to evaluate $J _ { \parallel 0 }$ accurately. In the kBoozer coordinate system, the equilibrium magnetic field and the equilibrium parallel current can be expressed as follows:

$$
B _ {0} = \hat {\delta} \nabla \psi + I \nabla \theta + g \nabla \zeta ,
$$

$$
J _ {\parallel 0} = \frac {1}{\mu_ {0}} \frac {1}{\mathcal {J} B _ {0}} \left[ (I ^ {\prime} - \partial_ {\theta} \hat {\delta}) g - g ^ {\prime} I \right], \tag {47}
$$

where $\mathcal { I } = ( g q + I ) / B _ { 0 } ^ { 2 }$ is the Jacobian of Boozer coordinates, and $\hat { \boldsymbol \delta }$ J ¼ ð þ Þrepresents the non-orthogonality of the basis vectors of Boozer coordinates

$$
\hat {\delta} = - \frac {I \nabla \psi \cdot \nabla \theta + g \nabla \psi \cdot \nabla \zeta}{\nabla \psi \cdot \nabla \psi}.
$$

The $\hat { \boldsymbol \delta } .$ -current in the benchmark case is shown in Fig. 1 for DIII-D #141216. It can be seen that ^d is small near the magnetic axis and has a large $\mathrm { m } = 1$ component when e is large. The current components from $g ^ { \prime }$ and $I ^ { \prime }$ do not vary along the flux surface, since g, I, and q are functions of w only. In previous simulations using Boozer coordinates, ^d is often neglected for simplicity. However, our simulation benchmark for DIII-D equilibrium shows that the neglect of $\hat { \boldsymbol \delta }$ will lead the growth rate of kink instabilities to increase from $4 . 2 \times 1 0 ^ { 4 } \bar { \mathrm { s } ^ { - 1 } }$ to $2 2 \times 1 0 ^ { 4 } s ^ { - 1 } . ^ { 4 6 }$ The result shows the current contribution from ^d must be considered. Figure 2 shows the equilibrium parallel current on the poloidal cross section. The poloidally varying part in Fig. 2(b) comes from $\partial _ { \theta } \hat { \delta }$ . The poloidally varying parallel current can be in the same order as or even larger than the $\mathrm { m } = 0$ component, especially when e is ¼large. In Fig. 3, we show that given the benchmark equilibrium, the parallel current term calculated from different numerical methods matches very well. Meanwhile, the kink instability is extremely sensitive to the parallel current. We have implemented three different numerical methods to calculate $J _ { \parallel 0 }$ in Boozer coordinates. The first one is directly using b0 $\nabla \times \mathbf { B } _ { 0 } / \mu _ { 0 }$ in the cylindrical coordinates to get $J _ { \parallel 0 } ( R , Z )$  r and use the relation $R ( \psi , \theta )$ and $Z ( \psi , \theta )$ to map $J _ { \parallel 0 }$ to k ð Þ ð Þ ð Þ kBoozer coordinates. The second method is to use Eq. (47), which requires calculating the higher-order terms ^d and $\left( \phi - \zeta \right)$ accurately. ð  ÞThe third method makes use of the force balance in the axisymmetric geometry to express $J _ { \parallel 0 }$ using $p ( \psi )$ and $g ( \psi )$ , which requires the least k ð Þ ð Þcomputations and gives high accuracy easily. The equilibrium currents from these three methods are shown in Fig. 3 and are labeled as “ B (Cylinder),” “Direct Boozer,” and “From force balance,” r respectively. The second and third methods are described in Appendix G. The simulations show that even using the three current profiles, which are very close to each other, would cause about a 20% difference in the linear growth rate of the kink mode.

In Sec. II C, we have discussed the physical effect of compressional magnetic perturbation $\delta B _ { \parallel }$ in the ideal MHD dispersion relaktion. In the simulation, significant effects from $\delta B _ { \parallel }$ are also observed. $\delta B _ { \parallel }$ kappears in the equations of motion, the expressions of adiabatic kpressures, and explicitly in the continuity equation. The simulations show that removing explicit $\delta B _ { \parallel }$ terms in the continuity equation changes the growth rate from $4 . 2 \times 1 0 ^ { 4 } \mathrm { s } ^ { - 1 }$ to 0 (full stabilization), while the $\delta B _ { \parallel }$ effect in the equation of motion and the expression of kadiabatic pressure is negligible. On the other hand, the ratio of $\delta B _ { \parallel }$ to $\delta B _ { \perp }$ kis significant, as shown in Fig. 4. For the kink eigenmode struc-?ture, $\delta B _ { \parallel } / \delta B _ { \perp }$ can be as large as 0.35, which also indicates that $\delta B _ { \parallel }$ k ?cannot be simply neglected.

In order to build a surrogate GTC simulation model for future real-time plasma control systems, we used GTC to simulate 5758 equilibria selected from DIII-D experiments, generating a database. The simulated time slices are selected randomly from shot #139520 to shot #180844. From the measurements of Mironov coils and the safety factor profile from EFIT, the $\mathrm { n } = 1$ signal is present and $q _ { m i n } < 1$ at ¼the time slice of interest. In the simulation, about half of the cases show kink instability. GTC has the capability to carry out a large number of MHD single-fluid simulations very efficiently. These simulations have been performed in 12 GTC runs, each of which simulates 500 experiments in 30 min using 2000 nodes of the Summit supercomputer (which has about 4700 nodes in total). The efficient singlefluid model and the optimization for GPUs and I/O in GTC make the code suitable for producing a large database from ideal MHD simulations. Meanwhile, the simulation model can be easily extended to include the kinetic effects, and this database serves as a foundation for a future database of kinetic simulations of MHD modes. All the simulations are using 100 radial grids and 24 parallel grids, while the poloidal grid number depends on the specific flux surface shape (typically around 200). The time step size is $0 . 0 1 R _ { 0 } / C _ { s }$ , where $\dot { C } _ { s }$ is the ion acoustic wave speed. The convergence study is done on the benchmark case, which has similar physical parameters to the whole dataset. The single-fluid simulation model is used, and there are no numerical particles used in the simulations. More detailed data analysis can be seen in Ref. $^ { 7 6 . }$ Thanks to the database, we are able to investigate the kink stability dependence on different physical parameters for realistic experimental equilibria. In Fig. 5, we show the spider plots of kink instability. The line colors correspond to the simulated linear growth rates of these cases. All the cases show strong $n = 1$ signals on experi-¼ments, but it is difficult to know whether the measured signals are kink modes, since the poloidal mode structure is unknown. In the simulation, 1972 of those cases are unstable and show typical kink mode structures. The other cases could be tearing modes or saw-teeth signals. Six important physical parameters are shown in the spider plots, including the minimum value of q-profile $( q _ { m i n } )$ , the minor radius of $\dot { \mathbf { \eta } } q = 1$ surface normalized to $R _ { 0 } [ r ( q = 1 ) ]$ , pressure gradient at $q = 1$ ¼ surface $\left( \partial _ { r } p \right)$ ð ¼ Þ, the magnetic shear at q  1 surface $[ \hat { s } ( q = 1 ) ]$ ], the $\beta$ value on magnetic axis $( \beta _ { 0 } )$ , and $\delta \beta _ { p }$ at $q = 1$ ð ¼ Þ surface, which is defined by $\begin{array} { r } { \delta \beta _ { p } ( q = 1 ) = - 2 R _ { 0 } ^ { 2 } \int _ { 0 } ^ { r _ { 1 } } \partial _ { r } p r ^ { 2 } d r / ( B _ { 0 } ^ { 2 } r _ { 1 } ^ { 4 } ) } \end{array}$ , where $r _ { 1 }$ represents $r ( q = 1 ) , \ \delta \beta _ { p }$ can be regarded as the thermal energy stored inside the $\mathsf q = 1$ surface. Figures 5(a) and 5(b) correspond to different sets of equilibrium, constructed by EFIT01 and EFIT02, respectively. The q-profile of EFIT02 data are generally more accurate since the motional Stark effect (MSE) diagnostics information is considered. The Pearson correlation coefficients between these parameters and the linear growth rate are calculated to show the importance of these parameters. It turns out that for the EFIT01 data, the stabilities (“sta-$\mathrm { \bar { b } l e } ^ { \mathfrak { n } }$ or “unstable”) are most sensitive to $q _ { m i n }$ values (corr  0:40), while the linear growth rates are most sensitive to $\partial _ { r } p$ at $q = 1$  surface ¼(corr 0:30). For the EFIT02 data, the stabilities are most sensitive to $r ( q = 1 )$ (corr  0:28), while the growth rates are most sensitive to $\delta \beta _ { p }$ ð ¼ Þ ¼(corr  0:37). These dependencies are qualitatively consistent with the ideal MHD theory. The differences between the two datasets may be attributed to the inaccurate reconstruction of the EFIT01 data and the fact that the EFIT01 data only show normal shear. In contrast, the EFIT02 data include more reversed-shear cases. The low correlation coefficients suggest that prediction based on several physical parameters can be inaccurate, and a more complicated machine learning model76 is needed.

![](images/17857544e56fc247b189ae09fa6b48633d0f277b7a3b93ac6905b0ad2dc1998e.jpg)

<details>
<summary>line</summary>

| √ψt | Direct Boozer | From force balance | ∇ × B (Cylinder) |
| --- | --- | --- | --- |
| 0.0 | 2.15 | 2.15 | 2.15 |
| 0.2 | 2.18 | 2.17 | 2.17 |
| 0.4 | 2.25 | 2.23 | 2.23 |
| 0.6 | 1.05 | 1.03 | 1.03 |
| 0.8 | 0.45 | 0.43 | 0.43 |
| 1.0 | 0.15 | 0.13 | 0.13 |
</details>

FIG. 3. Parallel current term from different methods implemented for Boozer coordinate (see Appendix G). The reference value shown is calculated from $\nabla \times$ B in cylindrical coordinates. The poloidal angle $\theta = 0 .$ r  The value is normalized by $1 / R _ { 0 } .$

![](images/39f5961c74400fc4505986a5cecbfd4aa0e52c920203d3a629992fe469c9e080.jpg)

<details>
<summary>line</summary>

| ρ = (ψ_T / ψ_T,edge)^{1/2} | m=0    | m=1    | m=2    | m=3    | m=4    |
| -------------------------- | ------ | ------ | ------ | ------ | ------ |
| 0.0                        | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 |
| 0.2                        | 0.0000 | 0.3500 | 0.0800 | 0.0200 | 0.0100 |
| 0.4                        | 0.0000 | 0.1500 | 0.0600 | 0.0300 | 0.0200 |
| 0.6                        | 0.0000 | 0.0500 | 0.0300 | 0.0200 | 0.0150 |
| 0.8                        | 0.0000 | 0.0100 | 0.0150 | 0.0150 | 0.0100 |
| 1.0                        | 0.0000 | 0.0050 | 0.0100 | 0.0100 | 0.0150 |
</details>

(a) Relative amplitude of $\delta B _ { \parallel }$

![](images/f33a511585b75a8b8e146d89d3bd5763d23f4263157e71f772554ed28e9c443c.jpg)

<details>
<summary>line</summary>

| ρ = (ψ_T / ψ_T,edge)^{1/2} | m=0   | m=1   | m=2   | m=3   | m=4   |
| -------------------------- | ----- | ----- | ----- | ----- | ----- |
| 0.0                        | 0.35  | 0.10  | 0.05  | 0.02  | 0.01  |
| 0.1                        | 0.45  | 0.25  | 0.15  | 0.08  | 0.03  |
| 0.2                        | 0.55  | 0.35  | 0.25  | 0.15  | 0.05  |
| 0.3                        | 1.00  | 0.50  | 0.40  | 0.25  | 0.10  |
| 0.4                        | 0.40  | 0.20  | 0.10  | 0.05  | 0.02  |
| 0.5                        | 0.35  | 0.15  | 0.08  | 0.03  | 0.01  |
| 0.6                        | 0.38  | 0.12  | 0.07  | 0.02  | 0.01  |
| 0.7                        | 0.25  | 0.10  | 0.05  | 0.01  | 0.01  |
| 0.8                        | 0.15  | 0.08  | 0.03  | 0.01  | 0.01  |
| 0.9                        | 0.10  | 0.05  | 0.02  | 0.01  | 0.01  |
| 1.0                        | 0.05  | 0.02  | 0.01  | 0.01  | 0.01  |
</details>

(b) Relative amplitude of $\delta B _ { \perp }$   
FIG. 4. Poloidal harmonics of $\delta B _ { \parallel }$ and d for 1 kink mode.

![](images/39f4f312a6dcc82634bb9df13495a45cb812144668fc6ed86cc84d665d540121.jpg)

<details>
<summary>radar</summary>

| Parameter | Value |
| --------- | ----- |
| q_min [0,1] | 1.0 |
| r(q = 1) [0,0.18] | 0.8 |
| ŝ(q = 1) [0,1.4] | 0.6 |
| β(r = 0) [0,0.15] | 0.4 |
| δβ_p(q = 1) [-0.05,0.65] | 0.2 |
| ∂_r p(q = 1) [-8×10⁵,0] Pa/m | 0.4 |
</details>

![](images/681a49edae4dc1efd8d30f2bbba60bcaa1fcbc4538a1c369a9da534b4ce46f9c.jpg)

<details>
<summary>radar</summary>

| Parameter | Value |
| --------- | ----- |
| q_min [0,1] | 1.0 |
| ŝ(q = 1) [0,1.8] | 0.8 |
| β(r = 0) [0,0.15] | 0.6 |
| δβ_p(q = 1) [-1,2] | 0.4 |
| ∂_r p(q = 1) [-11,2] ×10^5Pa/m | 0.2 |
| r(q = 1) [0,0.18] | 0.1 |
</details>

FIG. 5. Spider plots of kink mode instability from GTC simulations with (a) EFIT01 equilibria and (b) EFIT02 equilibria.

# IV. CONCLUSION

In this paper, we formulate the comprehensive nonlinear electromagnetic gyrokinetic model in GTC. We showed that the hybrid scheme and the conservative can be unified, with a different definition of $\delta \phi _ { i n d } .$ In the long wavelength limit, the gyrokinetic equations reduce to the two-fluid model. If $E _ { \parallel }$ is neglected, the model further reduces to kthe single-fluid MHD model, from which the ideal MHD dispersion relation is recovered. The implementation of this simulation model in the general 3D geometry is presented, including the numerical methods to calculate the parallel equilibrium current and the method to construct Boozer coordinates. In the benchmark between GTC and other kinetic-MHD codes, it is found that incorporating accurate perturbed magnetic compression and equilibrium parallel current is important to recover the linear and nonlinear properties of kink modes. A large number of kink cases chosen from DIII-D experiments have been successfully simulated to build a database for machine learning. The q 1 surface location, $q _ { m i n } ,$ pressure gradient at $\mathsf q = 1$ surface, and $\delta \beta _ { p } ( q = 1 )$ are found ¼to be related to the linear instability of kink modes.

# ACKNOWLEDGMENTS

This work is supported by the U.S. Department of Energy (DOE) SciDAC project ISEP and INCITE project and used resources of the Oak Ridge Leadership Computing Facility at Oak Ridge National Laboratory (DOE Contract No. DE-AC05- 00OR22725) and the National Energy Research Scientific Computing Center (DOE Contract No. DE-AC02-05CH11231). The work reported in this paper was completed before July 1, 2025. This report was prepared as an account of work sponsored by an agency of the United States Government. Neither the United States Government nor any agency thereof, nor any of their employees, makes any warranty, express or implied, or assumes any legal liability or responsibility for the accuracy, completeness, or usefulness of any information, apparatus, product, or process disclosed, or represents that its use would not infringe privately owned rights. Reference herein to any specific commercial product, process, or service by trade name, trademark, manufacturer, or otherwise does not necessarily constitute or imply its endorsement, recommendation, or favoring by the United States Government or any agency thereof. The views and opinions of authors expressed herein do not necessarily state or reflect those of the United States Government or any agency thereof.

# AUTHOR DECLARATIONS

# Conflict of Interest

The authors have no conflicts to disclose.

# Author Contributions

Xishuo Wei: Formal analysis (lead); Writing – original draft (lead). Pengfei Liu: Formal analysis (equal); Writing – original draft (supporting). Gyungjin Choi: Formal analysis (equal); Writing – original draft (supporting). Guillaume Brochard: Formal analysis (equal); Writing – original draft (supporting). Jian Bao: Formal analysis (supporting). Javier H. Nicolau: Formal analysis (supporting); Writing – original draft (supporting). Yuehao Ma: Formal analysis (supporting). Haotian Chen: Formal analysis (supporting). Handi Huang: Formal analysis (supporting). Shuying Sun: Formal analysis (supporting). Yangyang Yu: Formal analysis (supporting). Ethan Green: Formal analysis (supporting). Fernando Eizaguirre: Formal analysis (supporting). Zhihong Lin: Conceptualization (lead); Formal analysis (equal); Writing – original draft (equal); Writing – review & editing (lead).

# DATA AVAILABILITY

The data that support the findings of this study are available from the corresponding author upon reasonable request.

# APPENDIX A: NUMERICAL IMPLEMENTATIONSIN BOOZER COORDINATE SYSTEM

The covariant and contravariant forms of the magnetic field in the Boozer coordinate system are given by

$$
\begin{array}{l} \mathbf {B} _ {0} = q (\psi) \nabla \psi \times \nabla \theta - \nabla \psi \times \nabla \zeta \\ = \hat {\delta} (\psi , \theta , \zeta) \nabla \psi + I (\psi) \nabla \theta + g (\psi) \nabla \zeta , \tag {A1} \\ \end{array}
$$

which are frequently used in deriving the following equations. In Eq. (A1), q is the safety factor, I the toroidal current, g the poloidal current. In this section, w; h; f stand for the flux coordinate in the equilibrium B field. ^d current comes from the non-orthogonality of the coordinate system. In GTC we use w\_ , \_h, \_f and $\dot { \rho } _ { \parallel } =$ $d / d t ( m v _ { \parallel } / ( Z B _ { 0 } ) )$ k ¼to update the gyrocenter location in phase space,

$$
\begin{array}{l} \dot {\zeta} = \rho_ {\parallel} B _ {0} ^ {2} \frac {Z}{m} \frac {q}{D} + \frac {\rho_ {\parallel} B _ {0} ^ {2}}{D} \frac {Z}{m} (\rho_ {\parallel} + \lambda) (I ^ {\prime} - \partial_ {\theta} \hat {\delta}) \\ + \rho_ {\parallel} \frac {B _ {0} ^ {2}}{D} \frac {Z}{m} \left(- \hat {\delta} \frac {\partial \lambda}{\partial \theta} + I \frac {\partial \lambda}{\partial \psi}\right) + \frac {1}{D} \frac {1}{Z} \frac {\partial \varepsilon}{\partial B _ {0}} \left(\hat {\delta} \frac {\partial B _ {0}}{\partial \theta} - I \frac {\partial B _ {0}}{\partial \psi}\right) \\ + \frac {1}{D} \left(\hat {\delta} \partial_ {\theta} \phi_ {b | |} - I \partial_ {\psi} \phi_ {b | |}\right), \tag {A2} \\ \end{array}
$$

$$
\dot {\psi} = \frac {1}{Z} \frac {\partial \varepsilon}{\partial B _ {0}} \frac {1}{D} \left(I \frac {\partial B _ {0}}{\partial \zeta} - g \frac {\partial B _ {0}}{\partial \theta}\right) + \frac {1}{D} \left[ I \partial_ {\zeta} \phi_ {b | |} - g \partial_ {\theta} \phi_ {b | |} \right]
$$

$$
+ \frac {\rho_ {\parallel} B _ {0} ^ {2}}{D} \frac {Z}{m} \left(g \frac {\partial \lambda}{\partial \theta} - I \frac {\partial \lambda}{\partial \zeta}\right), \tag {A3}
$$

$$
\begin{array}{l} \dot {\theta} = \rho_ {\parallel} B _ {0} ^ {2} \frac {Z}{m} \frac {1}{D} - \frac {\rho_ {\parallel} B _ {0} ^ {2}}{D} \frac {Z}{m} \left(g ^ {\prime} - \partial_ {\zeta} \hat {\delta}\right) (\rho_ {\parallel} + \lambda) \\ + \frac {1}{D} \frac {1}{Z} \frac {\partial \varepsilon}{\partial B _ {0}} \left(g \frac {\partial B _ {0}}{\partial \psi} - \hat {\delta} \frac {\partial B _ {0}}{\partial \zeta}\right) \\ + \frac {1}{D} \left(g \partial_ {\psi} \phi_ {b _ {| |}} - \hat {\delta} \partial_ {\zeta} \phi_ {b _ {| |}}\right) + \frac {\rho_ {| |} B _ {0} ^ {2}}{D} \frac {Z}{m} \left(\hat {\delta} \frac {\partial \lambda}{\partial \zeta} - g \frac {\partial \lambda}{\partial \psi}\right), \tag {A4} \\ \end{array}
$$

$$
\dot {\rho} _ {\parallel} = \frac {1}{D} \left(- 1 + \left(\rho_ {\parallel} + \lambda\right) \left(g ^ {\prime} - \partial_ {\zeta} \hat {\delta}\right) - \left(\hat {\delta} \frac {\partial \lambda}{\partial \zeta} - g \frac {\partial \lambda}{\partial \psi}\right)\right)
$$

$$
\times \left(\frac {1}{Z} \frac {\partial \varepsilon}{\partial B _ {0}} \frac {\partial B _ {0}}{\partial \theta} + \partial_ {\theta} \phi_ {b \|}\right) - \frac {1}{D} (q + (\rho_ {\|} + \lambda) (I ^ {\prime} - \partial_ {\theta} \hat {\delta})
$$

$$
\left. + \left(I \frac {\partial \lambda}{\partial \psi} - \hat {\delta} \frac {\partial \lambda}{\partial \theta}\right)\right) \left(\frac {1}{Z} \frac {\partial \varepsilon}{\partial B _ {0}} \frac {\partial B _ {0}}{\partial \zeta} + \partial_ {\zeta} \phi_ {b | |}\right)
$$

$$
- \frac {1}{D} \left(g \frac {\partial \lambda}{\partial \theta} - I \frac {\partial \lambda}{\partial \zeta}\right) \left(\frac {1}{Z} \frac {\partial \varepsilon}{\partial B _ {0}} \frac {\partial B _ {0}}{\partial \psi} + \partial_ {\psi} \phi_ {b | |}\right) - \frac {\partial \lambda}{\partial t}, \tag {A5}
$$

where I0  @wI, $g ^ { \prime } = \partial _ { \psi } g $ , $\lambda = \langle \delta A _ { \parallel } ^ { L } + \delta A _ { \parallel } ^ { N L } \rangle / B _ { 0 } .$ , $D = g q + I$ $+ \rho _ { \parallel } [ ( I ^ { \prime } - \partial _ { \theta } \hat { \delta } ) g - I ( g ^ { \prime } - \partial _ { \zeta } \hat { \delta } ) ]$ , @e=@B0 l  q2 X , $\phi _ { b \parallel } = \langle \phi \rangle$ $+ \frac { \mu } { Z } \left. \left. \delta B _ { \parallel } \right. \right.$ k k. In the simulation with the static RMP island field, the kequilibrium B field should include both the original magnetic field and the RMP field. But for simplicity, we treat the RMP island field $\delta \mathbf { B } _ { e q }$ as part of the perturbation, such that the definition of $B _ { 0 } , \psi , \theta ,$ , $\zeta , \ \rho _ { \parallel }$ keep the original definition. In this way, the k should be kreplaced to include an island term $\lambda ^ { \prime } = \lambda + \lambda _ { e q } = \langle \delta A _ { \parallel } ^ { L } + \delta A _ { \parallel } ^ { N L } +$ $\delta A _ { \parallel e q } \rangle / B _ { 0 }$ in Eqs. (A2)–(A5).

iWe should notice that in Eq. (A5), the zonal potential should be removed from / in the simulations. Although we should define h ithe zonal part such that there is no parallel acceleration from $\nabla \langle \phi \rangle _ { 0 0 } ,$ in the simulation, we often use the averaged value along the rh iunperturbed flux surface to act as the zonal fields for simplicity. This approximation, however, introduces the unphysical acceleration $\delta \bar { \mathbf { B } } _ { \perp } \cdot \nabla \langle \phi \rangle _ { 0 0 }$ in Eq. (A5). Therefore, we need to subtract the ?  rherror explicitly.

Sometimes, the nonlinearity caused by parallel acceleration from the perturbed potential in $\dot { \rho } _ { \parallel }$ is not important and often indukces numerical noise. We can choose to neglect these nonlinearities from Eq. (A5)

$$
\begin{array}{l} \dot {\rho} _ {\parallel} = \frac {1}{D} \left(- 1 + \rho_ {\parallel} \left(g ^ {\prime} - \partial_ {\zeta} \hat {\delta}\right)\right) \left(\frac {1}{Z} \frac {\partial \varepsilon}{\partial B _ {0}} \frac {\partial B _ {0}}{\partial \theta}\right) \\ + \frac {1}{D} \left(- q - \rho_ {\parallel} \left(I ^ {\prime} - \partial_ {\theta} \hat {\delta}\right)\right) \left(\frac {1}{Z} \frac {\partial \varepsilon}{\partial B _ {0}} \frac {\partial B _ {0}}{\partial \zeta}\right) \\ + \frac {\rho_ {\parallel} ^ {2} B _ {0}}{D} \frac {Z}{m} \left[ g ^ {\prime} \lambda + g \partial_ {\psi} \lambda - \lambda \partial_ {\zeta} \hat {\delta} - \hat {\delta} \partial_ {\zeta} \lambda \right] \partial_ {\theta} B _ {0} \\ - \frac {\rho_ {\parallel} ^ {2} B _ {0}}{D} \frac {Z}{m} \left[ I ^ {\prime} \lambda + I \partial_ {\psi} \lambda - \lambda \partial_ {\theta} \hat {\delta} - \hat {\delta} \partial_ {\theta} \lambda \right] \partial_ {\zeta} B _ {0} \\ + \frac {\rho_ {\parallel} ^ {2} B _ {0}}{D} \frac {Z}{m} (I \partial_ {\zeta} \lambda - g \partial_ {\theta} \lambda) \partial_ {\psi} B _ {0} \\ + \frac {\rho_ {\parallel}}{B _ {0}} \frac {1}{D} \left[ \left(\hat {\delta} \frac {\partial B _ {0}}{\partial \theta} - I \frac {\partial B _ {0}}{\partial \psi}\right) \frac {\partial \langle \delta \phi \rangle_ {n z}}{\partial \zeta} + \left(I \frac {\partial B _ {0}}{\partial \zeta} - g \frac {\partial B _ {0}}{\partial \theta}\right) \right. \\ \left. \times \frac {\partial \langle \delta \phi \rangle_ {n z}}{\partial \psi} + \left(g \frac {\partial B _ {0}}{\partial \psi} - \hat {\delta} \frac {\partial B _ {0}}{\partial \zeta}\right) \frac {\partial \langle \delta \phi \rangle_ {n z}}{\partial \theta} \right]. \tag {A6} \\ \end{array}
$$

Equations (A2)–(A5) are derived from the Euler–Lagrangian equation in gyrokinetic phase space. White and Chance79 made an additional transformation to the parallel gyrocenter velocity to get rid of ^d term, and derived the equation of motion from the Hamiltonian method. In fact, by dropping all ^d terms in Eqs. (A2)–(A5), one obtains the identical equations of motion derived in Ref. 79 formally, although the definition of the parallel coordinate is different by a distance $\sim \rho _ { \parallel } .$ We choose not to do the transformation here in korder to keep the Maxwell equations as the standard gyrokinetic form. In practice, dropping ^d while not doing the transformation will cause an error of $\mathcal { O } ( k _ { \parallel } \rho _ { \parallel } )$ in the particle motion, which is negli-Oð k kÞgible in the gyrokinetic framework.

In the delta-f simulation, we define the ion particle weight $\begin{array} { r } { w _ { s } \equiv \delta f _ { s } / f _ { s } } \end{array}$ . The ion weight equation, Eq. (6) can be expressed as -follows:

$$
\begin{array}{l} \frac {d w _ {s}}{d t} = (1 - w _ {s}) \times \left\{- \left[ v _ {\parallel} \frac {- \mathbf {b} _ {0} \times \nabla \langle \delta A _ {\parallel} \rangle}{B _ {\parallel} ^ {*}} + \frac {\delta \mathbf {B} _ {e q}}{B _ {\parallel} ^ {*}} + \frac {(\mathbf {b} _ {0} + \delta \mathbf {B} _ {e q} / B _ {0}) \times \nabla \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right)}{B _ {\parallel} ^ {*}} \right] \cdot \nabla | _ {v \perp} F _ {0} \frac {1}{F _ {0}} \right. \\ - \frac {\mu (\langle \delta \mathbf {B} _ {\perp} \rangle + \delta \mathbf {B} _ {e q}) \cdot \nabla B _ {0}}{B _ {\parallel} ^ {*}} v _ {\parallel} \frac {1}{F _ {0}} \left(\frac {\partial F _ {0}}{\partial (\mu B _ {0})} - \frac {1}{m _ {s} v _ {\parallel}} \frac {\partial F _ {0}}{\partial v _ {\parallel}}\right) + \frac {\mu (\mathbf {b} _ {0} + \delta \mathbf {B} _ {e q} / B _ {0}) \times \nabla B _ {0}}{B _ {\parallel} ^ {*}} \cdot \nabla \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) \frac {1}{F _ {0}} \left(\frac {\partial F _ {0}}{\partial (\mu B _ {0})} - \frac {1}{m _ {s} v _ {\parallel}} \frac {\partial F _ {0}}{\partial v _ {\parallel}}\right) \\ + \frac {\mu (\mathbf {b} _ {0} + \delta \mathbf {B} _ {e q} / B _ {0}) \times \nabla B _ {0}}{B _ {\parallel} ^ {*}} \cdot \nabla \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) \frac {1}{m _ {s} v _ {\parallel}} \frac {\partial F _ {0}}{F _ {0} \partial v _ {\parallel}} + \left(- Z _ {s} \langle E _ {\parallel} \rangle + \frac {\mu \mathbf {B} _ {0}}{B _ {\parallel} ^ {*}} \cdot \nabla \langle \langle \delta B _ {\parallel} \rangle \rangle\right) \frac {1}{m _ {s}} \frac {\partial F _ {0}}{F _ {0} \partial v _ {\parallel}} \\ + \left[ Z _ {s} \frac {m v _ {\parallel}}{Z _ {s} B _ {\parallel} ^ {*}} \nabla \times \left(\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {e q}}{B _ {0}}\right) \cdot \nabla \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) \right] \frac {1}{m _ {s}} \frac {\partial F _ {0}}{F _ {0} \partial v _ {\parallel}} \\ + \left[ Z _ {s} \frac {\left(\langle \delta \mathbf {B} _ {\perp} \rangle + \delta \mathbf {B} _ {e q}\right)}{B _ {\parallel} ^ {*}} \cdot \nabla \left(\left(\langle \phi \rangle_ {n z} + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) + \langle \phi \rangle_ {e q}\right) \right] \frac {1}{m _ {s}} \frac {\partial F _ {0}}{F _ {0} \partial v _ {\parallel}} - Z _ {s} \frac {\delta \mathbf {B} _ {e q}}{B _ {\parallel} ^ {*}} \cdot \nabla \langle \phi \rangle_ {e q} \frac {1}{m _ {s}} \frac {\partial F _ {0}}{F _ {0} \partial v _ {\parallel}} \Bigg \}, \tag {A7} \\ \end{array}
$$

where $\langle E _ { \parallel } \rangle = - \mathbf { b } _ { 0 } \cdot \nabla \langle \phi \rangle _ { e f f } ,$ the symbol $\nabla \vert _ { v _ { 1 } } f _ { 0 }$ means the derivative keeping $v _ { \perp }$ constant, $\nabla | _ { v _ { \mathrm { } } } f _ { 0 } = \nabla | _ { \mu } f _ { 0 } + \mu \nabla B _ { 0 } f _ { 0 } / T .$ The last five rows stand h ki ¼   rh i rj ? ? rj ? ¼ rj þ rfor the contribution of time-static perturbations like the RMP field. Note that in the 5th line and the last line, the zonal potential is artificially removed for the same reason as explained in Eq. (A5). And we can write out the expressions in Boozer coordinates of some terms above,

$$
\begin{array}{l} - \left(v _ {\parallel} \frac {- \mathbf {b} _ {0} \times \nabla \langle \delta A _ {\parallel} \rangle}{B _ {\parallel} ^ {*}} + v _ {\parallel} \frac {\delta \mathbf {B} _ {e q}}{B _ {\parallel} ^ {*}} + \frac {(\mathbf {b} _ {0} + \delta \mathbf {B} _ {e q} / B _ {0}) \times \nabla \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right)}{B _ {\parallel} ^ {*}}\right) \cdot \nabla | _ {v \perp} F _ {0}   \frac {1}{F _ {0}} \\ = \frac {v _ {\parallel} B _ {0}}{D} \left[ g \partial_ {\theta} \lambda^ {\prime} - I \partial_ {\zeta} \lambda^ {\prime} \right] \kappa_ {s} + \frac {1}{D} \left[ (I + \delta \mathbf {B} _ {e q, \theta}) \partial_ {\zeta} \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) - (g + \delta \mathbf {B} _ {e q, \zeta}) \partial_ {\theta} \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) \right] \kappa_ {s}, \\ \end{array}
$$

where $\lambda ^ { \prime } = \lambda + \lambda _ { e q } .$

$$
\begin{array}{l} - \frac {\mu (\langle \delta \mathbf {B} _ {\perp} \rangle + \delta \mathbf {B} _ {e q}) \cdot \nabla B _ {0}}{B _ {| |} ^ {*}} = - \mu \frac {B _ {0}}{D} \left(\partial_ {\psi} \lambda^ {\prime} (I \partial_ {\zeta} B _ {0} - g \partial_ {\theta} B _ {0}) + \partial_ {\theta} \lambda^ {\prime} (g \partial_ {\psi} B _ {0} - \delta \partial_ {\zeta} B _ {0}) + \partial_ {\zeta} \lambda^ {\prime} (\delta \partial_ {\theta} B _ {0} - I \partial_ {\psi} B _ {0})\right) \\ - \frac {\mu B _ {0}}{D} \lambda^ {\prime} \mathcal {J} \left[ (\nabla \times \mathbf {B} _ {0}) ^ {\theta} \partial_ {\theta} B _ {0} + (\nabla \times \mathbf {B} _ {0}) ^ {\zeta} \partial_ {\zeta} B _ {0} \right], \\ \end{array}
$$

$$
\frac {\mu \left(\mathbf {b} _ {0} + \delta \mathbf {B} _ {e q} / B _ {0}\right) \times \nabla B _ {0}}{B _ {\parallel} ^ {*}} \cdot \nabla \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right)
$$

$$
= \frac {\mu}{D} \left[ (\hat {\delta} + \delta \mathbf {B} _ {e q, \psi}) \left(\partial_ {\zeta} \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) \partial_ {\theta} B _ {0} - \partial_ {\theta} \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) \partial_ {\zeta} B _ {0}\right) + (I + \delta \mathbf {B} _ {e q, \theta}) \left(\partial_ {\psi} \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) \partial_ {\zeta} B _ {0} \right. \right.
$$

$$
\left. - \partial_ {\zeta} \bigg (\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle \bigg) \partial_ {\psi} B _ {0}\right) + (g + \delta \mathbf {B} _ {e q, \zeta}) \bigg (\partial_ {\theta} \bigg (\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle \bigg) \partial_ {\psi} B _ {0} - \partial_ {\psi} \bigg (\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle \bigg) \partial_ {\theta} B _ {0} \bigg) \bigg ],
$$

$$
- Z _ {s} E _ {\parallel} + \frac {\mu \mathbf {B} _ {0}}{B _ {\parallel} ^ {*}} \cdot \nabla \delta B _ {\parallel} = Z _ {s} \frac {B _ {0}}{g q + I} \big (\partial_ {\theta} \phi_ {e f f} + q \partial_ {\zeta} \phi_ {e f f} \big) + \frac {\mu B _ {0}}{D} \big (q \partial_ {\zeta} \delta B _ {\parallel} + \partial_ {\theta} \delta B _ {\parallel} \big),
$$

$$
Z _ {s} \frac {m _ {s} v _ {\parallel}}{Z _ {s} B _ {\parallel} ^ {*}} \nabla \times (\mathbf {b} _ {0} + \delta \mathbf {B} _ {e q} / B _ {0}) \cdot \nabla \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right)
$$

$$
= \frac {m v _ {\parallel}}{B _ {0} D} \left\{\partial_ {\psi} \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) \left[ (I - \delta \mathbf {B} _ {e q, \psi}) \partial_ {\zeta} B _ {0} - (g - \delta \mathbf {B} _ {e q, \zeta}) \partial_ {\theta} B _ {0} \right] + \partial_ {\theta} \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) \right.
$$

$$
\times \left[ (g + \delta \mathbf {B} _ {e q, \zeta}) \partial_ {\psi} B _ {0} - (\hat {\delta} + \delta \mathbf {B} _ {e q, \psi}) \partial_ {\zeta} B _ {0} \right] + \partial_ {\zeta} \biggl (\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {| |} \rangle \rangle \biggr) \biggl [ (\hat {\delta} + \delta \mathbf {B} _ {e q, \psi}) \partial_ {\theta} B _ {0} - (I + \delta \mathbf {B} _ {e q, \theta}) \partial_ {\psi} B _ {0} \biggr ] \Biggr \}
$$

$$
\left. + \frac {m v _ {\parallel}}{D} \mathcal {J} \left[ (\nabla \times \mathbf {B} _ {0}) ^ {\theta} \cdot \partial_ {\theta} \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) \right] + (\nabla \times \mathbf {B} _ {0}) ^ {\zeta} \partial_ {\zeta} \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) \right]
$$

$$
+ \frac {m v _ {\parallel}}{D} \left[ (\partial_ {\theta} \delta \mathbf {B} _ {e q, \zeta} - \partial_ {\zeta} \delta \mathbf {B} _ {e q, \theta}) \partial_ {\psi} \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) + (\partial_ {\zeta} \delta \mathbf {B} _ {e q, \psi} - \partial_ {\psi} \delta \mathbf {B} _ {e q, \zeta}) \partial_ {\theta} \left(\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) \right.
$$

$$
\left. + (\partial_ {\psi} \delta \mathbf {B} _ {e q, \theta} - \partial_ {\theta} \delta \mathbf {B} _ {e q, \psi}) \partial_ {\zeta} \bigg (\langle \delta \phi \rangle + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {| |} \rangle \rangle \bigg) \right],
$$

$$
Z _ {s} \frac {\left(\left\langle \delta \mathbf {B} _ {\perp} \right\rangle + \delta \mathbf {B} _ {e q} / B _ {0}\right)}{B _ {| |} ^ {*}} \cdot \nabla \left(\left(\left\langle \phi \right\rangle_ {n z} + \frac {\mu}{Z _ {s}} \left\langle \left\langle \delta B _ {| |} \right\rangle \right\rangle\right) + \left\langle \phi \right\rangle_ {e q}\right)
$$

$$
= Z _ {s} \frac {B _ {0}}{D} \left[ \partial_ {\psi} \lambda^ {\prime} \left(I \partial_ {\zeta} \left(\langle \phi \rangle_ {n z} + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) - g \partial_ {\theta} \left(\langle \phi \rangle_ {n z} + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right)\right) + \partial_ {\theta} \lambda^ {\prime} \left(g \partial_ {\psi} \left(\langle \phi \rangle_ {n z} + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) - \hat {\delta} \partial_ {\zeta} \left(\langle \phi \rangle_ {n z} + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right)\right) \right.
$$

$$
\left. \right.\left. + \partial_ {\zeta} \lambda^ {\prime} \left(\hat {\delta} \partial_ {\theta} \left(\langle \phi \rangle_ {n z} + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right) - I \partial_ {\psi} \left(\langle \phi \rangle_ {n z} + \frac {\mu}{Z _ {s}} \langle \langle \delta B _ {\parallel} \rangle \rangle\right)\right)\right]
$$

$$
+ Z _ {s} \frac {B _ {0}}{D} \partial_ {\psi} \langle \phi_ {e q} \rangle (g \partial_ {\theta} \lambda^ {\prime} - I \partial_ {\zeta} \lambda^ {\prime}) + \frac {Z _ {s} B _ {0}}{D} \lambda^ {\prime} \mathcal {J} \bigg [ (\nabla \times \mathbf {B} _ {0}) ^ {\zeta} \partial_ {\zeta} \bigg (\phi_ {n z} + \frac {\mu}{Z _ {s}} \delta B _ {\parallel} \bigg) - (\nabla \times \mathbf {B} _ {0}) ^ {\theta} \partial_ {\theta} \bigg (\phi_ {n z} + \frac {\mu}{Z _ {s}} \delta B _ {\parallel} \bigg) \bigg ],
$$

where

$$
\delta \mathbf {B} _ {e q, \psi} = \sum_ {i = 1} ^ {3} \left(\partial_ {\alpha_ {i}} \lambda_ {e q} \left(\mathrm{g} ^ {\alpha_ {i} \zeta} - q \mathrm{g} ^ {\alpha_ {i} \theta}\right)\right) + \lambda_ {e q} (\nabla \times \mathbf {B} _ {0}) _ {\psi}, \quad \delta \mathbf {B} _ {e q, \theta} = - \sum_ {i = 1} ^ {3} \left(\partial_ {\alpha_ {i}} \lambda_ {e q} \mathrm{g} ^ {\alpha_ {i} \psi}\right) + \lambda_ {e q} (\nabla \times \mathbf {B} _ {0}) _ {\theta}, \quad \delta \mathbf {B} _ {e q, \zeta} = q \sum_ {i = 1} ^ {3} \left(\partial_ {\alpha_ {i}} \lambda_ {e q} \mathrm{g} ^ {\alpha_ {i} \psi}\right) + \lambda_ {e q} (\nabla \times \mathbf {B} _ {0}) _ {\zeta}, \tag {A8}
$$

where $( \alpha _ { 1 } , \alpha _ { 2 } , \alpha _ { 3 } ) = ( \psi , \theta , \zeta )$

$$
\left(\nabla \times \mathbf {B} _ {0}\right) ^ {\psi} = 0, \quad \left(\nabla \times \mathbf {B} _ {0}\right) ^ {\theta} = \frac {1}{\mathcal {J}} \left(\partial_ {\zeta} \hat {\delta} - \partial_ {\psi} g\right), \quad \left(\nabla \times \mathbf {B} _ {0}\right) ^ {\zeta} = \frac {1}{\mathcal {J}} \left(\partial_ {\psi} I - \partial_ {\theta} \hat {\delta}\right), \quad \left(\nabla \times \mathbf {B} _ {0}\right) _ {\alpha_ {i}} = \sum_ {j = 1} ^ {3} \left(\nabla \times \mathbf {B} _ {0}\right) ^ {\alpha_ {j}} \mathrm{g} _ {\alpha_ {i} \alpha_ {j}}. \tag {A9}
$$

For the shifted Maxwellian distribution function, we have

$$
\frac {1}{F _ {0}} \left(\frac {\partial F _ {0}}{\partial (\mu B _ {0})} - \frac {1}{m _ {s} v _ {\parallel}} \frac {\partial F _ {0}}{\partial v _ {\parallel}}\right) = - \frac {1}{T _ {s}} \frac {u _ {\parallel 0 , s}}{v _ {\parallel}}, \quad \frac {1}{m _ {s} F _ {0}} \frac {\partial F _ {0}}{\partial v _ {\parallel}} = - \frac {1}{T} (v _ {\parallel} - u _ {\parallel 0}).
$$

For slowing-down distribution as expressed in Eq. (12), we have

$$
\frac {1}{F _ {0}} \left(\frac {\partial F _ {0}}{\partial (\mu B _ {0})} - \frac {1}{m _ {s} v _ {\parallel}} \frac {\partial F _ {0}}{\partial v _ {\parallel}}\right) = \frac {4}{m _ {s} v ^ {2}} \frac {- (\Lambda - \Lambda_ {0}) (B _ {a} / B _ {0} - 2 \Lambda)}{\Delta \Lambda^ {2}}, \quad \frac {1}{m _ {s} F _ {0}} \frac {\partial F _ {0}}{\partial v _ {\parallel}} = - \frac {1}{m _ {s}} \frac {3 v v _ {\parallel}}{v ^ {3} + v _ {c} ^ {3}} - \frac {4 v _ {\parallel}}{m _ {s} v ^ {2}} \frac {(\Lambda - \Lambda_ {0}) \Lambda}{\Delta \Lambda^ {2}}.
$$

In the above terms, $\begin{array} { r } { \kappa _ { s } = - \partial _ { \psi } \ln f _ { 0 s } = \kappa _ { 0 s } + \kappa _ { v , s } , \kappa _ { 0 s } = - \partial _ { \psi } \ln n _ { 0 s } - \partial _ { \psi } \ln T _ { s } \frac { [ m _ { * } ( v _ { 1 } - u _ { | | s | } ) ^ { 2 } } { 2 T _ { s } } + \frac { \mu B _ { 0 } } { T _ { s } } - 1 . 5 ] , \kappa _ { v , s } = - \frac { m _ { * } ( v _ { 1 } - u _ { | | s | } ) } { T _ { s } } \partial _ { \psi } u _ { | 0 s } } \end{array}$ msðvkuk0sÞT @wu 0s. The ion equi-¼  ¼ þ ¼   ½ s þ s librium parallel flow is assumed as a function of w. For the slowing-down distribution function, $\kappa _ { v }$ ¼  s is assumed to be $0 . \ \phi _ { n z }$ and $\phi _ { 0 0 }$ are the non-zonal and zonal parts of the perturbed electrostatic potential, respectively.

Define the electron particle weight as $w _ { e } = \delta h _ { e } / f _ { e }$ . If we take the local Maxwellian distribution as the equilibrium electron distribution, the electron weight equation is given by

$$
\begin{array}{l} \frac {d w _ {e}}{d t} = - \left(1 - \frac {\delta f _ {e} ^ {a d}}{f _ {e}} - w _ {e}\right) \left(\frac {1}{f _ {0 e}} \delta L f _ {0 e} + L \frac {\delta f _ {e} ^ {a d}}{f _ {0 e}} + \frac {\delta f _ {e} ^ {a d} / f _ {0 e}}{f _ {0 e}} \delta L f _ {0 e}\right) \\ = \left(1 - \frac {\delta f _ {e} ^ {a d}}{f _ {e}} - w _ {e}\right) \left\{- \frac {1}{f _ {0 e}} \left(\delta \mathbf {v} _ {E} + \mathbf {v} _ {b \|}\right) \cdot \nabla | _ {v \perp} f _ {0 e} - \frac {\partial}{\partial t} \frac {\delta f _ {e} ^ {a d}}{f _ {0 e}} + \frac {1}{f _ {0 e}} \frac {e}{m _ {e}} \frac {\delta \mathbf {B} _ {\perp}}{B _ {\parallel} ^ {*}} \cdot \nabla \left(\delta \phi - \frac {\mu}{e} \delta B _ {\parallel}\right) \frac {\partial f _ {0 e}}{\partial v _ {\parallel}} + v _ {\parallel} \frac {\delta \mathbf {B} _ {\perp}}{B _ {\parallel} ^ {*}} \cdot \nabla | _ {\mu} \frac {\delta f _ {0 e} ^ {a d}}{f _ {0 e}} \right. \\ - \frac {1}{f _ {0 e}} \left(\delta \mathbf {v} _ {E} + \mathbf {v} _ {b \parallel}\right) \cdot \mu \nabla B _ {0} \frac {\partial f _ {0 e}}{\partial (\mu B _ {0})} - \left(- v _ {\parallel} \frac {m v _ {\parallel} \nabla \times \mathbf {b} _ {0}}{e B} + \mathbf {v} _ {g}\right) \cdot \nabla \frac {\delta f _ {e} ^ {a d}}{f _ {0 e}} + \frac {1}{f _ {0 e}} \frac {v _ {\parallel} \nabla \times \mathbf {b} _ {0}}{B _ {\parallel} ^ {*}} \nabla \left(\delta \phi - \frac {\mu}{e} \delta B _ {\parallel}\right) \frac {\partial f _ {0}}{\partial v _ {\parallel}} \\ - \left(\mathbf {v} _ {E} + \mathbf {v} _ {b \parallel}\right) \cdot \nabla \frac {\delta f _ {e} ^ {a d}}{f _ {0}} + \frac {1}{m _ {e}} \frac {\mathbf {B} ^ {*}}{B _ {\parallel}} \cdot \left(\mu \nabla B _ {0} - e \nabla \phi + \mu \nabla \delta B _ {\parallel}\right) \frac {\partial}{\partial v _ {\parallel}} \left(\frac {\partial \ln f _ {0}}{\partial \psi_ {0}} \delta \psi + \frac {\partial \ln f _ {0}}{\partial \alpha} \delta \alpha\right) - \frac {\delta f _ {e} ^ {a d}}{f _ {0}} \frac {1}{f _ {0 e}} \delta L f _ {0 e} \\ = \left(1 - \frac {\delta f _ {e} ^ {a d}}{f _ {e}} - w _ {e}\right) \times (w _ {d r i v e} + w _ {p a r a} + w _ {d r i f t, i n d} + w _ {d r i f t} + w _ {d v} + w _ {h i g h o r d e r}), \tag {A10} \\ \end{array}
$$

where the nonlinear part dLdf ade has been neglected, vd  lZsB0 b0  B0  msv2kZsB2 $\delta L \delta f _ { e } ^ { a d }$ $\begin{array} { r } { \mathbf { v } _ { d } = \frac { \mu } { Z _ { \ast } B _ { 0 } } \mathbf { b } _ { 0 } \times \nabla B _ { 0 } + \frac { m _ { s } v _ { \parallel } ^ { 2 } } { Z _ { \ast } B _ { s } ^ { 2 } } \nabla \times \mathbf { b } _ { 0 } , \delta \phi _ { i n d } ^ { a d } = \phi _ { e f f } ^ { a d } - \phi } \end{array}$ is the adiabatic part of inductive ¼  r þ 0 r  ¼ potential. In the Boozer coordinate system, the detailed implementation can be separated into several parts.

The terms in the last line of Eq. (A10) are defined as

$$
w _ {d r i v e} = \frac {\mathbf {b} _ {0} \times \nabla \left(\delta \phi - \frac {\mu}{e} \delta B _ {\parallel}\right)}{B _ {\parallel} ^ {*}} \cdot \nabla \psi \frac {\partial \ln f _ {0 e}}{\partial \psi_ {0}} \Big | _ {v \perp} = \frac {1}{D} \left[ I \partial_ {\zeta} \left(\delta \phi - \frac {\mu}{e} \delta B _ {\parallel}\right) - g \partial_ {\theta} \left(\delta \phi - \frac {\mu}{e} \delta B _ {\parallel}\right) \right] \kappa_ {e},
$$

$$
\begin{array}{l} w _ {p a r a} = - \frac {\partial}{\partial t} \frac {\delta f _ {e} ^ {a d}}{f _ {0 e}} - \frac {1}{f _ {0 e}} \frac {e}{m} \frac {\delta \mathbf {B} _ {\perp}}{B _ {\parallel} ^ {*}} \cdot \nabla \left(\delta \phi - \frac {\mu}{e} \delta B _ {\parallel}\right) \frac {\partial f _ {0 e}}{\partial v _ {\parallel}} - v _ {\parallel} \frac {\delta \mathbf {B} _ {\perp}}{B _ {\parallel} ^ {*}} \cdot \nabla \frac {\delta f _ {e} ^ {a d}}{f _ {0 e}} = - \frac {\partial}{\partial t} \frac {\delta f _ {e} ^ {a d}}{f _ {0 e}} - \left(1 - \frac {\mu B _ {0}}{T _ {e}}\right) \frac {\partial_ {t} \delta B _ {\parallel}}{B _ {0}} - \frac {1}{q} \frac {\partial \phi_ {i n d} ^ {a d}}{\partial \theta} (\kappa_ {e} - \kappa_ {n, e}) \\ - \frac {e u _ {\parallel 0 e}}{T _ {e}} \frac {B _ {0}}{D} \left[ \partial_ {\psi} \lambda \left(I \partial_ {\zeta} (\phi_ {n z} - \frac {\mu}{e} \delta B _ {\parallel}) - g \partial_ {\theta} (\phi_ {n z} - \frac {\mu}{e} \delta B _ {\parallel})\right) + \partial_ {\theta} \lambda \left(g \partial_ {\psi} (\phi_ {n z} - \frac {\mu}{e} \delta B _ {\parallel}) - \hat {\delta} \partial_ {\zeta} (\phi_ {n z} - \frac {\mu}{e} \delta B _ {\parallel})\right) \right. \\ \left. + \partial_ {\zeta} \lambda \bigg (\hat {\delta} \partial_ {\theta} (\phi_ {n z} - \frac {\mu}{e} \delta B _ {\parallel}) - I \partial_ {\psi} (\phi_ {n z} - \frac {\mu}{e} \delta B _ {\parallel}) \bigg) \right] - \frac {e u _ {\parallel 0 e}}{T _ {e}} \frac {\lambda \mathcal {J} B _ {0}}{D} \sum_ {j = 1} ^ {3} (\nabla \times \mathbf {B} _ {0}) ^ {\alpha_ {j}} \cdot \partial_ {\alpha_ {j}} \bigg (\delta \phi_ {n z} - \frac {\mu}{e} \delta B _ {\parallel} \bigg) - \frac {e v _ {\parallel}}{T _ {e}} \frac {B _ {0}}{D} \\ \times \left[ \partial_ {\psi} \lambda (I \partial_ {\zeta} \delta \phi_ {i n d} - g \partial_ {\theta} \delta \phi_ {i n d}) + \partial_ {\theta} \lambda \Big (g \partial_ {\psi} \delta \phi_ {i n d} - \hat {\delta} \partial_ {\zeta} \delta \phi_ {i n d} \Big) + \partial_ {\zeta} \lambda \Big (\hat {\delta} \partial_ {\theta} \delta \phi_ {i n d} - I \partial_ {\psi} \delta \phi_ {i n d} \Big) \right] - \frac {e v _ {\parallel}}{T _ {e}} \frac {\lambda \mathcal {J} B _ {0}}{D} \sum_ {j = 1} ^ {3} (\nabla \times \mathbf {B} _ {0}) ^ {\alpha_ {j}} \cdot \partial_ {\alpha_ {j}} \delta \phi_ {i n d} \\ - \frac {v _ {\parallel} B _ {0}}{D} \left[ (g \partial_ {\theta} \lambda - I \partial_ {\zeta} \lambda) \mathcal {R} _ {\psi} ^ {a d} + (\hat {\delta} \partial_ {\zeta} \lambda - g \partial_ {\psi} \lambda) \mathcal {R} _ {\theta} ^ {a d} + (I \partial_ {\psi} \lambda - \hat {\delta} \partial_ {\theta} \lambda) \partial_ {\zeta} \mathcal {R} _ {\zeta} ^ {a d} \right] - \frac {v _ {\parallel} \mathcal {J} B _ {0}}{D} \lambda \sum_ {j = 1} ^ {3} (\nabla \times \mathbf {B} _ {0}) ^ {\alpha_ {j}} \mathcal {R} _ {\alpha_ {j}} ^ {a d}, \\ \end{array}
$$

where we have used the governing equation for $\delta \psi ^ { a }$ and $\delta \alpha ^ { a } ,$ only the a derivative of $f _ { 0 e }$ and ${ u _ { \parallel 0 e } }$ are assumed to be 0. The time derivative of $\delta f _ { e } ^ { a d } / f _ { 0 e }$ can be obtained from Eq. (35) or (36). The expression of ${ \bf { \dot { \mathcal { R } } } } ^ { a d }$ in the direction of $\alpha _ { j }$ kis given by

$$
\mathcal {R} _ {\alpha_ {j}} ^ {a d} = \left(e \phi_ {e f f} + \mu \delta B _ {\parallel}\right) \frac {\partial}{\partial \alpha_ {j}} \frac {1}{T _ {e}} - \frac {\partial}{\partial \alpha_ {j}} (\kappa_ {e} \delta \psi) + \frac {\partial}{\partial \alpha_ {j}} \left(\frac {e}{T _ {e}} \frac {\partial \phi_ {e q}}{\partial \psi} \delta \psi\right),
$$

$$
w _ {d r i f t, i n d} = - \frac {1}{f _ {0 e}} \left(\delta \mathbf {v} _ {E} + \mathbf {v} _ {b \|}\right) \cdot \mu \nabla B _ {0} \frac {\partial f _ {0}}{\partial (\mu B _ {0})} - \left(v _ {\|} \frac {\frac {m v _ {\|}}{Z _ {e}} \nabla \times \mathbf {b} _ {0}}{B} + \mathbf {v} _ {g}\right) \cdot \nabla \frac {\delta f _ {e} ^ {a d}}{f _ {0}}
$$

$$
- \frac {1}{f _ {0 e}} \frac {e}{m} \frac {m v _ {\parallel} / Z _ {e} \nabla \times \mathbf {b} _ {0}}{B _ {\parallel} ^ {*}} \nabla \left(\delta \phi - \frac {\mu}{e} \delta B _ {\parallel}\right) \frac {\partial f _ {0}}{\partial v _ {\parallel}}
$$

$$
= \frac {1}{T _ {e}} \frac {1}{D} \frac {\partial \mathcal {E} _ {0}}{\partial B} \left[ (g \partial_ {\theta} B _ {0} - I \partial_ {\zeta} B _ {0}) \partial_ {\psi} \left(\delta \phi - \frac {\mu}{e} \delta B _ {| |}\right) + \left(\hat {\delta} \partial_ {\zeta} B _ {0} - g \partial_ {\psi} B _ {0}\right) \partial_ {\theta} \left(\delta \phi - \frac {\mu}{e} \delta B _ {| |}\right) + \left(I \partial_ {\psi} B _ {0} - \hat {\delta} \partial_ {\theta} B _ {0}\right) \partial_ {\zeta} \left(\delta \phi - \frac {\mu}{e} \delta B _ {| |}\right) \right]
$$

$$
+ \frac {m _ {e} v _ {\parallel} u _ {\parallel 0}}{T _ {e}} \frac {\mathcal {J}}{D} \sum_ {j = 1} ^ {3} (\nabla \times \mathbf {B} _ {0}) ^ {\alpha_ {j}} \partial_ {\alpha_ {j}} \left(\delta \phi - \frac {\mu}{e} \delta B _ {\parallel}\right) - \frac {1}{T _ {e}} \frac {1}{D} \frac {\partial \mathcal {E}}{\partial B} \Big [ (g \partial_ {\theta} B _ {0} - I \partial_ {\zeta} B _ {0}) \partial_ {\psi} \phi_ {i n d} + \Big (\hat {\delta} \partial_ {\zeta} B _ {0} - g \partial_ {\psi} B _ {0} \Big) \partial_ {\theta} \phi_ {i n d} + \Big (I \partial_ {\psi} B _ {0} - \hat {\delta} \partial_ {\theta} B _ {0} \Big) \partial_ {\zeta} \phi_ {i n d} \Big ]
$$

$$
+ \frac {m _ {e} v _ {\parallel} ^ {2}}{T _ {e}} \frac {\mathcal {J}}{D} \sum_ {j = 1} ^ {3} (\nabla \times \mathbf {B} _ {0}) ^ {\alpha_ {j}} \partial_ {\alpha_ {j}} \phi_ {i n d} - \frac {1}{T _ {e}} \frac {1}{D} \frac {\partial \mathcal {E}}{\partial B} \left[ (g \partial_ {\theta} B _ {0} - I \partial_ {\zeta} B _ {0}) \mathcal {R} _ {\psi} ^ {a d} + (\hat {\delta} \partial_ {\zeta} B _ {0} - g \partial_ {\psi} B _ {0}) \mathcal {R} _ {\theta} ^ {a d} + (I \partial_ {\psi} B _ {0} - \hat {\delta} \partial_ {\theta} B _ {0}) \mathcal {R} _ {\zeta} ^ {a d} \right]
$$

$$
+ \frac {m v _ {\parallel} ^ {2}}{T _ {e}} \frac {\mathcal {J}}{D} \sum_ {j = 1} ^ {3} (\nabla \times \mathbf {B} _ {0}) ^ {\alpha_ {j}} \mathcal {R} _ {\alpha_ {j}} ^ {a d}, \tag {A11}
$$

where we have kept the terms of the order $O ( 1 / k _ { \perp } L _ { p } )$ and dropped the terms of the order $O ( 1 / k _ { \perp } L _ { B } )$

$$
w _ {d r i f t} = - \left(\mathbf {v} _ {E} + \mathbf {v} _ {b \parallel}\right) \cdot \nabla \frac {\delta f _ {e} ^ {a d}}{f _ {0 e}}
$$

$$
= \frac {1}{D} \left[ \left(I \partial_ {\zeta} \left(\phi - \frac {\mu}{e} \delta B _ {\parallel}\right) - g \partial_ {\theta} \left(\phi - \frac {\mu}{e} \delta B _ {\parallel}\right)\right) \partial_ {\psi} \frac {\delta f _ {e} ^ {a d}}{f _ {0 e}} + \left(g \partial_ {\psi} \left(\phi - \frac {\mu}{e} \delta B _ {\parallel}\right) - \hat {\delta} \partial_ {\zeta} \left(\phi - \frac {\mu}{e} \delta B _ {\parallel}\right)\right) \partial_ {\theta} \frac {\delta f _ {e} ^ {a d}}{f _ {0 e}} \right.
$$

$$
\left. + \left(\hat {\delta} \partial_ {\theta} \left(\phi - \frac {\mu}{e} \delta B _ {| |}\right) - I \partial_ {\psi} \left(\phi - \frac {\mu}{e} \delta B _ {| |}\right)\right) \partial_ {\zeta} \frac {\delta f _ {e} ^ {a d}}{f _ {0 e}} \right].
$$

Note that $\phi = \delta \phi + \phi _ { e q }$

$$
w _ {d v} = \frac {1}{m _ {e}} \frac {\mathbf {B} ^ {*}}{B _ {\parallel}} \cdot \left(\mu \nabla B _ {0} - e \nabla \phi + \mu \nabla \delta B _ {\parallel}\right) \frac {\partial}{\partial v _ {\parallel}} \frac {\delta f _ {e} ^ {a d}}{f _ {e 0}} = \left[ \frac {1}{m _ {e}} \frac {B _ {0}}{D} (q \partial_ {\zeta} \mathcal {F} + \partial_ {\theta} \mathcal {F}) - \frac {v _ {\parallel}}{e} \frac {1}{D} \left((I ^ {\prime} - \partial_ {\theta} \hat {\delta}) \partial_ {\zeta} \mathcal {F} - (g ^ {\prime} - \partial_ {\zeta} \hat {\delta}) \partial_ {\theta} \mathcal {F}\right) \right.
$$

$$
- \frac {v _ {\parallel}}{e B _ {0} D} \Big ((I \partial_ {\zeta} B _ {0} - g \partial_ {\theta} B _ {0}) \partial_ {\psi} \mathcal {F} + (g \partial_ {\psi} B _ {0} - \hat {\delta} \partial_ {\zeta} B _ {0}) \partial_ {\theta} \mathcal {F} (\hat {\delta} \partial_ {\theta} B _ {0} - I \partial_ {\psi} B _ {0}) \Big) \partial_ {\zeta} \mathcal {F} ] \delta \psi \Bigg (\partial_ {\psi} \ln T _ {e} \frac {m _ {e} (v _ {\parallel} - u _ {\parallel 0 e})}{T _ {e}} + \partial_ {\psi} u _ {\parallel 0 e} \frac {m _ {e}}{T _ {e}} \Bigg),
$$

where $\mathcal { F }$ is defined as $\mu B _ { 0 } + \mu \delta B _ { \parallel } - e \phi .$

$$
w _ {h i g h o r d e r} = - \frac {\delta f _ {e} ^ {a d}}{f _ {0}} \frac {1}{f _ {0 e}} \delta L f _ {0 e},
$$

and the expression of $( \delta L f _ { 0 e } ) / f _ { 0 e }$ can be found by dividing Eq. (A7) by $- ( 1 - w )$ .

ðWe need to store $\delta B _ { \parallel }$ Þ ð  Þand dne from the last time step to take the time-centered derivative for a better numerical property. In deriving kthe weight equation, we assume the equilibrium distribution is shifted Maxwellian and the spatial variation of $n _ { 0 } , T ,$ and $P _ { 0 }$ is only in $\psi$ direction

The electron continuity equation is given by

$$
\frac {\partial \delta n _ {e}}{\partial t} = - (w _ {| |} + w _ {d r i v e} + w _ {d r i f t} + w _ {e q c} + w _ {*} + w _ {b | |} + w _ {\perp n l} + w _ {* n l}), \tag {A12}
$$

where the w terms represent the contribution from various flows. $w _ { \parallel }$ denotes the parallel perturbed flow

$$
w _ {\parallel} = \mathbf {B} _ {0} \cdot \nabla \left(\frac {n _ {0 e} \delta u _ {\parallel e}}{B _ {0}}\right) = \frac {n _ {0 e}}{\mathcal {J} B _ {0}} \left(q \partial_ {\zeta} \delta u _ {e \parallel} + \partial_ {\theta} \delta u _ {e \parallel}\right), \tag {A13}
$$

where $\mathcal { I }$ is the Jacobian for Boozer coordinates $\mathcal { I } = ( g q + I ) / B ^ { 2 }$ .

$w _ { d r i v e }$ denotes the diamagnetic flow

$$
w _ {\text { drive }} = - n _ {0} \mathbf {v} _ {*} \cdot \frac {\nabla B _ {0}}{B _ {0}} = \frac {1}{\mathcal {J} e B _ {0} ^ {3}} \left[ \frac {\partial B}{\partial \psi} (I \partial_ {\zeta} \delta P _ {e} - g \partial_ {\theta} \delta P _ {e}) + \frac {\partial B}{\partial \theta} (g \partial_ {\psi} \delta P _ {e} - \hat {\delta} \partial_ {\zeta} \delta P _ {e}) + \frac {\partial B}{\partial \zeta} (\hat {\delta} \partial_ {\theta} \delta P _ {e} - I \partial_ {\psi} \delta P _ {e}) \right], \tag {A14}
$$

where $\delta P _ { e }$ is the total perturbed electron pressure.

$$
\delta P _ {e} = \delta P _ {\perp e} ^ {a d} + \delta P _ {\parallel e} ^ {a d} + \delta P _ {\perp e} ^ {n a} + \delta P _ {\parallel e} ^ {n a}. \tag {A15}
$$

wdrift , w , w nl , wdrift0, and web0 denotes the flow due to $E \times B$ drift velocity

$$
\begin{array}{l} w _ {*} + w _ {d r i f t} + w _ {* n l} + w _ {d r i f t 0} + w _ {e b 0} \\ = B _ {0} \mathbf {v} _ {E} \cdot \nabla \left(\frac {n _ {0 e} + \delta n _ {e}}{B _ {0}}\right) - (n _ {0 e} + \delta n _ {e}) \mathbf {v} _ {E} \cdot \frac {\nabla B _ {0}}{B _ {0}} \\ = \frac {1}{\mathcal {J} B _ {0} ^ {2}} \frac {\partial n _ {0 e}}{\partial \psi} \left(I \partial_ {\zeta} \phi_ {p t} - g \partial_ {\theta} \phi_ {p t}\right) + \frac {2 (n _ {0 e} + \delta n _ {e})}{\mathcal {J} B _ {0} ^ {3}} \left[ \frac {\partial B}{\partial \psi} \left(g \partial_ {\theta} \phi_ {p t} - I \partial_ {\zeta} \phi_ {p t}\right) + \frac {\partial B}{\partial \theta} \left(\hat {\delta} \partial_ {\zeta} \phi_ {p t} - g \partial_ {\psi} \phi_ {p t}\right) + \frac {\partial B}{\partial \zeta} \left(I \partial_ {\psi} \phi_ {p t} - \hat {\delta} \partial_ {\theta} \phi_ {p t}\right) \right] \\ + \frac {1}{\mathcal {J} B _ {0} ^ {2}} \left[ \frac {\partial \delta n _ {e}}{\partial \psi} \left(I \partial_ {\zeta} \phi_ {p t} - g \partial_ {\theta} \phi_ {p t}\right) + \frac {\partial \delta n _ {e}}{\partial \theta} \left(g \partial_ {\psi} \phi_ {p t} - \hat {\delta} \partial_ {\zeta} \phi_ {p t}\right) + \frac {\partial \delta n _ {e}}{\partial \zeta} \left(\hat {\delta} \partial_ {\theta} \phi_ {p t} - I \partial_ {\psi} \phi_ {p t}\right) \right] \\ + \frac {2 \delta n _ {e}}{\mathcal {J} B _ {0} ^ {3}} \left(I \frac {\partial B _ {0}}{\partial \zeta} - g \frac {\partial B _ {0}}{\partial \theta}\right) \partial_ {\psi} \phi_ {e q} + \frac {1}{\mathcal {J} B _ {0} ^ {2}} \left(g \frac {\partial \delta n _ {e}}{\partial \theta} - I \frac {\partial \delta n _ {e}}{\partial \zeta}\right) \partial_ {\psi} \phi_ {e q}. \tag {A16} \\ \end{array}
$$

${ w _ { e q c } }$ denotes the equilibrium flow,

$$
\begin{array}{l} w _ {e q c} = \delta \mathbf {B} _ {\perp} \cdot \nabla \left(\frac {n _ {0 e} u _ {\parallel 0 e}}{B _ {0}}\right) - \frac {\nabla \times \mathbf {B} _ {0}}{e B _ {0} ^ {2}} \cdot \left(\nabla \delta P _ {\parallel e} + \frac {\left(\delta P _ {\perp e} - \delta P _ {\parallel e}\right) \nabla B _ {0}}{B _ {0}} - n _ {0 e} e \nabla \phi\right) + \frac {\delta n _ {e}}{B _ {0} ^ {2}} \nabla \times \mathbf {B} _ {0} \cdot \nabla \phi \\ = - \frac {1}{e \mu_ {0} \mathcal {J}} \left[ (\partial_ {\theta} \lambda g - \partial_ {\zeta} \lambda I) \partial_ {\psi} S + \left(\partial_ {\zeta} \lambda \hat {\delta} - \partial_ {\psi} \lambda g\right) \partial_ {\theta} S + \left(\partial_ {\psi} \lambda I - \partial_ {\theta} \lambda \hat {\delta}\right) \partial_ {\zeta} S \right] \\ + \frac {1}{\mathcal {J} e B _ {0}} \left(\partial_ {\theta} \lambda g - \partial_ {\zeta} \lambda I\right) \sum_ {s \neq e} n _ {0 s} Z _ {s} \partial_ {\psi} u _ {\| 0} \\ - \frac {1}{\mathcal {J} e B _ {0} ^ {2}} \left[ (\partial_ {\theta} \lambda g - \partial_ {\zeta} \lambda I) \partial_ {\psi} B _ {0} + \left(\partial_ {\zeta} \lambda \hat {\delta} - \partial_ {\psi} \lambda g\right) \partial_ {\theta} B _ {0} + \left(\partial_ {\psi} \lambda I - \partial_ {\theta} \lambda \hat {\delta}\right) \partial_ {\zeta} B _ {0} \right] \sum_ {s \neq e} n _ {0 s} Z _ {s} u _ {| | 0} \\ \left. + \frac {1}{e B _ {0} ^ {2} \mathcal {J}} \left(g ^ {\prime} - \frac {\partial \hat {\delta}}{\partial \zeta}\right) \left[ \frac {B _ {0} ^ {2}}{\mu_ {0}} \lambda \partial_ {\theta} S + \lambda \partial_ {\theta} B _ {0} \sum_ {s \neq e} n _ {0} Z _ {s} u _ {| | 0} + \partial_ {\theta} \delta P _ {| | e} + \frac {1}{B _ {0}} \partial_ {\theta} B _ {0} \left(\delta P _ {\perp e} - \delta P _ {| | e}\right) - \left(n _ {0 e} + \delta n _ {e}\right) e \partial_ {\theta} \phi_ {p t} \right] \right. \\ + \frac {1}{e B _ {0} ^ {2} \mathcal {J}} \left(\frac {\partial \hat {\delta}}{\partial \theta} - I ^ {\prime}\right) \left[ \frac {B _ {0} ^ {2}}{\mu_ {0}} \lambda \partial_ {\zeta} S + \lambda \partial_ {\zeta} B _ {0} \sum_ {s \neq e} n _ {0} Z _ {s} u _ {| | 0} + \partial_ {\zeta} \delta P _ {| | e} + \frac {1}{B _ {0}} \partial_ {\zeta} B _ {0} (\delta P _ {\perp e} - \delta P _ {| | e}) - (n _ {0 e} + \delta n _ {e}) e \partial_ {\zeta} \phi_ {p t} \right], \tag {A17} \\ \end{array}
$$

$\delta P _ { ( \perp , \parallel ) e } = \delta P _ { ( \perp , \parallel ) e } ^ { a d } + \delta P _ { ( \perp , \parallel ) e } ^ { n a }$ can be obtained from Eqs. (E8a) and (E8b). In the limcies are assumed to have the same parallel flow velocity portional to the parallel current. ecting , and $u _ { \parallel e 0 } , \delta P _ { \perp e } - \delta P _ { \parallel e } = \delta P _ { \perp e } ^ { n a } - \delta P _ { \parallel e } ^ { n a } -$ $\delta B _ { \parallel } P _ { \perp 0 e } / \dot { B } _ { 0 }$ $u _ { \parallel 0 } ( \psi )$ $\begin{array} { r } { S = \frac { \mu _ { 0 } J _ { \parallel 0 } } { B _ { 0 } } } \end{array}$

¼ wb denotes the flow from the magnetic compressional perturbation

$$
\begin{array}{l} w _ {b \parallel} = - \frac {\mathbf {b} _ {0} \times \nabla \delta B _ {\parallel}}{e} \cdot \nabla \left(\frac {\delta P _ {\perp e} + P _ {\perp 0 e}}{B _ {0} ^ {2}}\right) - \frac {\nabla \times \mathbf {b} _ {0} \cdot \nabla \delta B _ {\parallel}}{e B _ {0} ^ {2}} (\delta P _ {\perp e} + P _ {\perp 0 e}) \\ = \frac {3 P _ {\perp e} ^ {t o t}}{\mathcal {J} B _ {0} ^ {4} e} \left[ \frac {\partial \delta B _ {\parallel}}{\partial \psi} \left(g \frac {\partial B _ {0}}{\partial \theta} - I \frac {\partial B _ {0}}{\partial \zeta}\right) + \frac {\partial \delta B _ {\parallel}}{\partial \theta} \left(\hat {\delta} \frac {\partial B _ {0}}{\partial \zeta} - g \frac {\partial B _ {0}}{\partial \psi}\right) + \frac {\partial \delta B _ {\parallel}}{\partial \zeta} \left(I \frac {\partial B _ {0}}{\partial \psi} - \hat {\delta} \frac {\partial B _ {0}}{\partial \theta}\right) \right] \\ \left. \right. - \frac {1}{e \mathcal {J} B _ {0} ^ {3}} \left[ \hat {\delta} \left(\partial_ {\theta} \delta B _ {\parallel} \partial_ {\zeta} \delta P _ {\perp e} - \partial_ {\zeta} \delta B _ {\parallel} \partial_ {\theta} \delta P _ {\perp e}\right) I \left(\partial_ {\zeta} \delta B _ {\parallel} \partial_ {\psi} P _ {\perp e} ^ {t o t} - \partial_ {\psi} \delta B _ {\parallel} \partial_ {\zeta} \delta P _ {\perp e}\right) + g \left(\partial_ {\psi} \delta B _ {\parallel} \partial_ {\theta} \delta P _ {\perp e} - \partial_ {\theta} \delta B _ {\parallel} \partial_ {\psi} P _ {\perp e} ^ {t o t}\right)\right] \\ + \frac {P _ {\perp e} ^ {t o t}}{e B _ {0} ^ {3} \mathcal {J}} \left[ \left(g ^ {\prime} - \partial_ {\zeta} \hat {\delta}\right) \partial_ {\theta} \delta B _ {\parallel} - \left(I ^ {\prime} - \partial_ {\theta} \hat {\delta}\right) \partial_ {\zeta} \delta B _ {\parallel} \right]. \tag {A18} \\ \end{array}
$$

Here, $P _ { \perp e } ^ { t o t } = P _ { \perp 0 e } + \delta P _ { \perp e }$ is the total perpendicular electron pressure, $P _ { \perp e } ^ { t o t } = n _ { 0 e } T _ { e } + \delta P _ { \perp e } ^ { n a } + ( \delta n _ { e } - \int \delta h _ { e } d { \bf v } ) T _ { e } + n _ { 0 e } \partial _ { \psi } T _ { e } \delta \psi - n _ { 0 e } T _ { e } \delta B _ { \parallel } / B _ { 0 } .$ .

$w _ { \perp } ^ { n l }$ ¼ ? þ ?represents the nonlinear magnetic flutter flow

$$
\begin{array}{l} w _ {\perp n l} = \delta \mathbf {B} _ {\perp} \cdot \nabla \left(\frac {n _ {0 e} \delta u _ {\parallel e}}{B _ {0}}\right) \\ = \frac {1}{\mathcal {J}} \left[ \hat {\delta} \left(\partial_ {\zeta} \lambda \partial_ {\theta} \delta S - \partial_ {\theta} \lambda \partial_ {\zeta} \delta S\right) + I \left(\partial_ {\psi} \lambda \partial_ {\zeta} \delta S - \partial_ {\zeta} \lambda \partial_ {\psi} \delta S\right) \right. \\ \left. + g \left(\partial_ {\theta} \lambda \partial_ {\psi} \delta S - \partial_ {\psi} \lambda \partial_ {\theta} \delta S\right) \right], \tag {A19} \\ \end{array}
$$

where dS is the perturbed electron parallel flow, $\begin{array} { r } { \delta S = n _ { 0 e } \delta u _ { \parallel e } / B _ { 0 } . } \end{array}$ . ¼ kIn the continuity equation, we have dropped the terms at order higher than $O ( k _ { \perp } L _ { B } )$ , but we keep the second-order derivative of ð ? Þthe equilibrium magnetic field S, since it is the driving term for kink instability.

# APPENDIX B: THE CONSTRUCTION OF THE BOOZERCOORDINATE SYSTEM IN THE AXISYMMETRIC SYSTEM

In the benchmark of the internal kink modes, it is proven that the self-consistent equilibrium, especially the consistency between the magnetic field and the parallel current, is important for the simulation accuracy. Here, we describe a numerical algorithm to use the GEQDSK file to construct the Boozer coordinate system in the axisymmetric system. This algorithm is implemented using the Python language and is used to generate the equilibrium data file for GTC simulations for the benchmark. The information from the GEQDSK file used to construct the Boozer coordinate system contains $\psi ( R , Z ) , g ( \psi ) , q ( \psi )$ , the last closed flux surface as a function of $( R , Z )$ Þ ð Þ ð Þ, and the position of the magnetic axis $\left( R _ { 0 } , Z _ { 0 } \right)$ . An openð Þ ð Þsource GEQDSK file parser using Python language can be found at Ref. 103.

First of all, we can use the $\psi ( R , Z )$ data to get the function $R ( \psi , \theta _ { 0 } )$ and $Z ( \psi , \theta _ { 0 } )$ on $( \psi , \theta _ { 0 } )$ ð Þgrids. Here $\theta _ { 0 }$ is the geometrical poloidal angle, cos $\theta _ { 0 } = ( R - R _ { 0 } ) / \sqrt { \left( R - R _ { 0 } \right) ^ { 2 } + \left( Z - Z _ { 0 } \right) ^ { 2 } }$ , where $\left( R _ { 0 } , Z _ { 0 } \right)$ denotes the position of magnetic axis. This can be done ð Þusing the RBF (radial basis functions) inverse interpolation capability in the SciPy module.104 Then, the poloidal magnetic field can be calculated from

$$
B _ {R} (\psi , \theta_ {0}) = - \frac {1}{R} \frac {\partial \psi}{\partial Z}, \quad B _ {Z} (\psi , \theta_ {0}) = \frac {1}{R} \frac {\partial \psi}{\partial R}. \tag {B1}
$$

The toroidal magnetic field can simply be written as $B _ { t } ( \psi , \theta _ { 0 } ) = g / R$ .

![](images/ad5491f51d0e80f848cc6862cbe397291f7a716f395d187c0072dcc3b6fc6983.jpg)

<details>
<summary>radar</summary>

| R[m] | Z[m] |
|------|------|
| 1.0  | 0.0  |
| 1.5  | 0.5  |
| 2.0  | 0.0  |
| 2.5  | -0.5 |
| 3.0  | -1.0 |
</details>

![](images/7cd3241b81bc880b2cef4836f8abf426d04658a28b91c6f5791e243948ffccf7.jpg)

<details>
<summary>line</summary>

| ψ_p | B · e_θ | f    |
|-----|---------|------|
| 0.0 | 0.0     | 0.0  |
| 0.1 | 0.1     | 0.1  |
| 0.2 | 0.15    | 0.15 |
| 0.3 | 0.18    | 0.18 |
</details>

![](images/64f2d2370b680a73984c08a0f30764c90732d5ef3729355d863e8ab1dad82d24.jpg)

<details>
<summary>line</summary>

| ψ_p | B · ∇ζ / B · ∇θ | q |
| --- | --- | --- |
| 0.0 | 1.1 | 1.1 |
| 0.1 | 1.3 | 1.3 |
| 0.2 | 2.5 | 2.5 |
| 0.25 | 3.5 | 3.5 |
| 0.28 | 4.2 | 4.2 |
</details>

![](images/239fc4cb77efaf02193acf7844730a52ce0ed25275e1bfcb1819cb846d2ab1a6.jpg)

<details>
<summary>line</summary>

| ψp   | J * B² | g * q + I |
|------|--------|-----------|
| 0.00 | 4.5    | 4.0       |
| 0.05 | 4.2    | 3.8       |
| 0.10 | 4.8    | 4.5       |
| 0.15 | 6.0    | 5.8       |
| 0.20 | 8.0    | 7.8       |
| 0.25 | 10.5   | 10.3      |
| 0.28 | 12.0   | 11.8      |
| 0.29 | 13.5   | 13.3      |
| 0.30 | 14.5   | 14.3      |
</details>

FIG. 6. The generated Boozer coordinate of DIII-D shot#178631. (a) Boozer coordinates on the poloidal plane. (b) The consistency check between w and B $\nabla \zeta / \mathbf { B } \cdot \nabla \theta .$ (c) The consistency check between w and B $\cdot \mathbf { e } _ { \theta } . ( \mathsf { d } )$ The consistency check between ew eh ef and $( g q \dot { + } \dot { I } ) / B ^ { 2 }$ .

The next step is to transform $\theta _ { 0 }$ to a new $\theta ^ { \prime }$ angle to get the straight field line coordinate $( \theta ^ { \prime } , \phi )$ for a given $\psi .$ . A relation between $\theta _ { 0 }$ and $\phi$ ð Þon a field line is needed for this purpose. Without losing the generality, we choose to trace the magnetic field line that crosses $( \theta _ { 0 } = 0 , \phi = 0 )$ , using the expressions of $\left( { B _ { R } , B _ { Z } , B _ { t } } \right)$ . For ð ¼ ¼ Þ ð Þeach flux surface, we can integrate numerically to get the relation between $\theta _ { 0 }$ and the toroidal angle $\phi ,$

$$
\theta_ {0} = \int_ {0} d \phi \frac {R B _ {p}}{r B _ {t}} \frac {B _ {Z} \cos \vartheta - B _ {R} \sin \vartheta}{B _ {p}}, \tag {B2}
$$

where $B _ { p } = \sqrt { B _ { R } ^ { 2 } + B _ { Z } ^ { 2 } } , r = \sqrt { \left( R - R _ { 0 } \right) ^ { 2 } + \left( Z - Z _ { 0 } \right) ^ { 2 } }$ , and $\vartheta$ is the local $\theta _ { 0 }$ ¼ þ  ¼ ð  Þ þ ð  Þvalue during the integration. Note that the integration is done following the field line, so the integration kernel depends on $\phi .$ We have the freedom to choose $\theta ^ { \prime } = \theta _ { 0 } ^ { \phantom { \dagger } }$ at the point $\theta _ { 0 } = 0 ,$ and the integration is done from $\theta _ { 0 } = 0$ to $\theta = 2 \pi$ ¼. Now we have the function of $\dot { \theta } _ { 0 } ( \phi )$ ¼for arbitrary w. The $q$ ¼value is also obtained, $\begin{array} { r } { q = \frac { \phi ( \theta _ { 0 } = 2 \pi ) } { 2 \pi } . } \end{array}$ . (q is ð Þ ¼also given in the GEQDSK file, which should be consistent with the field line tracing result.) Following the definition of straight field line coordinate, $\theta ^ { \prime }$ should be proportional to $\phi$ on a certain field line. On the field line we just have traced, $\theta ^ { \prime } = \phi / q$ . Using this relation, it’s easy to get the function of $\theta _ { 0 } ( \theta ^ { \prime } )$ ¼on this field line, and for every other field ð Þline due to toroidal axisymmetry. Accordingly, the functions $R ( \psi , \theta ^ { \prime } ) , Z ( \psi , \theta ^ { \prime } ) , B _ { R } ( \psi , \theta ^ { \prime } ) , \dot { B } _ { Z } ( \psi , \dot { \theta ^ { \prime } } )$ , and $B _ { t } ( \psi , \bar { \theta ^ { \prime } } )$ can be obtained.

Þ ð Þ ð Þ ð Þ ð ÞNow the magnetic field satisfies the contravariant form of the straight field line coordinates representation, ${ \bf B } = q ( \psi ) \nabla \psi$ $\times \nabla \tilde { \theta } ^ { \prime } - \nabla \psi \times \nabla \zeta _ { 0 } ,$ where $\zeta _ { 0 } = - \phi$ ¼ ð Þr. We can also express the mag-r  r  r ¼ netic field following the covariant form $\begin{array} { r } { \mathbf { B } = \delta ^ { \prime } \nabla \psi + I ^ { \prime } \nabla \theta ^ { \prime } + g ^ { \prime } \nabla \zeta _ { 0 } . } \end{array}$ . ¼It is proven that B can be written as $\mathbf { B } = \delta ^ { \prime } \nabla \psi + I ( \psi ) \nabla \theta ^ { \prime }$ $+ g ( \psi ) \nabla \zeta _ { 0 } + \nabla H ( \psi , \theta ^ { \prime } )$ , where $I ( \psi )$ and $g ( \psi )$ ¼ r þ ð Þris exactly the covariþ ð Þr þ r ð Þ ð Þ ð Þant component of B in Boozer coordinates.80 This transformation will be performed on $\theta ^ { \prime }$ and $\zeta _ { 0 }$ simultaneously, it can starts with getting $I ( \psi )$ from $I ^ { \prime } .$ From the covariant form, we have

$$
I ^ {\prime} = \mathbf {B} \cdot \frac {\partial \mathbf {x}}{\partial \theta^ {\prime}} = B _ {R} \frac {\partial R}{\partial \theta^ {\prime}} + B _ {Z} \frac {\partial Z}{\partial \theta^ {\prime}}, \tag {B3}
$$

and by flux averaging, we have $I = \oint I ^ { \prime } d \theta ^ { \prime }$ , and $\begin{array} { r } { H = \int ( I ^ { \prime } - I ) d \theta ^ { \prime } } \end{array}$ . The ¼ ¼transform on poloidal and toroidal angles will be $\bar { \theta } _ { b } = \theta ^ { \prime } + \nu ,$ and $\zeta = \zeta _ { 0 } + q \nu ,$ where $\nu = H / ( g q + I )$ ¼. The three coordinates $( \psi , \theta _ { b } , \zeta )$ ¼ þ ¼ ð þ Þ ð Þare the Boozer coordinates. And we can get the equilibrium field quantities as functions of $\left( \psi , \theta _ { b } \right)$ since we know the relation $\theta ^ { \prime } ( \theta _ { b } )$ . We can demonstrate that $\mathbf { B } = q \nabla \psi \times \nabla \theta _ { b } - \nabla \psi \times \nabla \zeta$ ð, and $\mathbf { B } = \hat { \delta } \nabla \psi$ $+ I \nabla \theta _ { b } + g \nabla \zeta ,$ , where $\hat { \delta }$ r  r r  rcan be simply calculated from

$$
\hat {\delta} = B _ {R} \frac {\partial R}{\partial \psi} + B _ {Z} \frac {\partial Z}{\partial \psi}.
$$

An example of a constructed Boozer coordinate system is shown in Fig. 6. The blue error bars in subplots $( \mathrm { b } ) \mathrm { - } ( \mathrm { d } )$ of Fig. 6 show the variation of quantities on one flux surface. These three subplots show the consistency between the covariant and contravariant form of B field and also the invariance of g; q; I on flux surfaces. So the requirements of Boozer coordinate are satisfied.

# APPENDIX C: THE IMPLEMENTATION OF LAPLACIANOPERATOR

In a general curvilinear coordinate system, the Laplacian operator is expressed as in

$$
\nabla^ {2} f = \sum_ {\alpha = 1, 2, 3} \sum_ {\beta = 1, 2, 3} \frac {1}{\mathcal {J}} \frac {\partial}{\partial \xi^ {\alpha}} \left(\mathcal {J} \nabla \xi^ {\alpha} \cdot \nabla \xi^ {\beta} \frac {\partial}{\partial \xi^ {\beta}} f\right), \tag {C1}
$$

where $( \xi ^ { 1 } , \xi ^ { 2 } , \xi ^ { 3 } ) = ( \psi , \theta , \zeta ) , \mathcal { T }$ is the Jacobian, and f is a perturbed ð Þ ¼ ð Þ Jfield. Then, for the Boozer coordinate system, we have

$$
\begin{array}{l} \nabla^ {2} f = \mathrm{g} ^ {\psi \psi} \frac {\partial^ {2} f}{\partial \psi^ {2}} + \frac {1}{\mathcal {J}} \frac {\partial f}{\partial \psi} \left(\frac {\partial \mathcal {J} \mathrm{g} ^ {\psi \psi}}{\partial \psi} + \frac {\partial \mathcal {J} \mathrm{g} ^ {\psi \theta}}{\partial \theta} + \frac {\partial \mathcal {J} \mathrm{g} ^ {\psi \zeta}}{\partial \zeta}\right) \\ + \mathbf {g} ^ {\theta \theta} \frac {\partial^ {2} f}{\partial \theta^ {2}} + \frac {1}{\mathcal {J}} \frac {\partial f}{\partial \theta} \left(\frac {\partial \mathcal {J} \mathbf {g} ^ {\psi \theta}}{\partial \psi} + \frac {\partial \mathcal {J} \mathbf {g} ^ {\theta \theta}}{\partial \theta} + \frac {\partial \mathcal {J} \mathbf {g} ^ {\theta \zeta}}{\partial \zeta}\right) \\ + \mathbf {g} ^ {\zeta \zeta} \frac {\partial^ {2} f}{\partial \zeta^ {2}} + \frac {1}{\mathcal {J}} \frac {\partial f}{\partial \zeta} \left(\frac {\partial \mathcal {J} \mathbf {g} ^ {\psi \zeta}}{\partial \psi} + \frac {\partial \mathcal {J} \mathbf {g} ^ {\theta \zeta}}{\partial \theta} + \frac {\partial \mathcal {J} \mathbf {g} ^ {\zeta \zeta}}{\partial \zeta}\right) \\ + 2 \mathrm{g} ^ {\psi \theta} \frac {\partial^ {2} f}{\partial \psi \partial \theta} + 2 \mathrm{g} ^ {\theta \zeta} \frac {\partial^ {2} f}{\partial \theta \partial \zeta} + 2 \mathrm{g} ^ {\psi \zeta} \frac {\partial^ {2} f}{\partial \psi \partial \zeta}. \tag {C2} \\ \end{array}
$$

Now we define the flux-aligned coordinate $\left( \psi , \theta _ { 0 } , \zeta _ { 0 } \right)$ , with $\theta _ { 0 } = \theta - \zeta / q , \zeta _ { 0 } = \zeta .$ ð Þ. The expression of the Laplacian operator in ¼  ¼the flux-aligned coordinates is given by

$$
\begin{array}{l} \nabla^ {2} f = \mathbf {g} ^ {\psi \psi} \frac {\partial^ {2} f}{\partial \psi^ {2}} + \frac {1}{\mathcal {J}} \frac {\partial f}{\partial \psi} \left[ \frac {\partial \mathcal {J} \mathbf {g} ^ {\psi \psi}}{\partial \psi} + \frac {\partial \mathcal {J} \mathbf {g} ^ {\psi \theta}}{\partial \theta_ {0}} + \left(\frac {\partial}{\partial \zeta_ {0}} - \frac {1}{q} \frac {\partial}{\partial \theta_ {0}}\right) (\mathcal {J} \mathbf {g} ^ {\psi \zeta}) \right] \\ + \mathrm{g} ^ {\theta \theta} \frac {\partial^ {2} f}{\partial \theta_ {0} ^ {2}} + \frac {1}{\mathcal {J}} \frac {\partial f}{\partial \theta_ {0}} \left[ \frac {\partial \mathcal {J} \mathrm{g} ^ {\psi \theta}}{\partial \psi} + \frac {\partial \mathcal {J} \mathrm{g} ^ {\theta \theta}}{\partial \theta_ {0}} + \left(\frac {\partial}{\partial \zeta_ {0}} - \frac {1}{q} \frac {\partial}{\partial \theta_ {0}}\right) (\mathcal {J} \mathrm{g} ^ {\theta \zeta}) \right] \\ + \mathrm{g} ^ {\zeta \zeta} \left(\frac {\partial}{\partial \zeta_ {0}} - \frac {1}{q} \frac {\partial}{\partial \theta_ {0}}\right) ^ {2} f + \frac {1}{\mathcal {J}} \left(\frac {\partial}{\partial \zeta_ {0}} - \frac {1}{q} \frac {\partial}{\partial \theta_ {0}}\right) f \\ \times \left[ \frac {\partial \mathcal {J} \mathrm{g} ^ {\psi \zeta}}{\partial \psi} + \frac {\partial \mathcal {J} \mathrm{g} ^ {\theta \zeta}}{\partial \theta_ {0}} + \left(\frac {\partial}{\partial \zeta_ {0}} - \frac {1}{q} \frac {\partial}{\partial \theta_ {0}}\right) (\mathcal {J} \mathrm{g} ^ {\zeta \zeta}) \right] \\ + 2 \mathrm{g} ^ {\psi \theta} \frac {\partial^ {2} f}{\partial \psi \partial \theta_ {0}} + 2 \mathrm{g} ^ {\theta \zeta} \left(\frac {\partial}{\partial \zeta_ {0}} - \frac {1}{q} \frac {\partial}{\partial \theta_ {0}}\right) \frac {\partial f}{\partial \theta_ {0}} \\ + 2 \mathrm{g} ^ {\psi \zeta} \left(\frac {\partial}{\partial \zeta_ {0}} - \frac {1}{q} \frac {\partial}{\partial \theta_ {0}}\right) \frac {\partial f}{\partial \psi}. \tag {C3} \\ \end{array}
$$

On the other hand,

$$
\begin{array}{l} \nabla_ {\perp} ^ {2} f = (\nabla - \mathbf {b} _ {0} \mathbf {b} _ {0} \cdot \nabla) \cdot (\nabla - \mathbf {b} _ {0} \mathbf {b} _ {0} \cdot \nabla) f \\ = \nabla^ {2} f - \mathbf {b} _ {0} \mathbf {b} _ {0}: \nabla \nabla f + \frac {\mathbf {b} _ {0}}{B _ {0}} \cdot [ \mathbf {b} _ {0} \cdot \nabla \mathbf {B} _ {0} ] (\mathbf {b} _ {0} \cdot \nabla) f. \tag {C4} \\ \end{array}
$$

It turns out $\nabla _ { \perp } ^ { 2 } = \nabla ^ { 2 } + \mathcal { O } ( \epsilon ^ { 2 } )$ , where $\epsilon \sim r / R \sim k _ { \parallel } / k _ { \perp } \sim \mathbf { g } ^ { \psi \zeta } \partial _ { \zeta } \partial _ { \psi } /$ $k _ { \perp } ^ { 2 } \sim \mathbf { g } ^ { \theta \zeta } \partial _ { \zeta } \partial _ { \theta } / k _ { \perp } ^ { \bar { 2 } }$ ¼ r þ Oð Þ 
 
 k ? 
. Here, we only solve the gyrokinetic Poisson equa-? 
 ?tion to the first order, and the perpendicular Laplacian operator can be approximately obtained from the full Laplacian operator by dropping all the second-order terms,

$$
\nabla_ {\perp} ^ {2} f = \mathrm{g} ^ {\psi \psi} \frac {\partial^ {2} f}{\partial \psi^ {2}} + \frac {1}{\mathcal {J}} \frac {\partial f}{\partial \psi} \left[ \frac {\partial \mathcal {J} \mathrm{g} ^ {\psi \psi}}{\partial \psi} + \frac {\partial \mathcal {J} \mathrm{g} ^ {\psi \theta}}{\partial \theta_ {0}} - \frac {1}{q} \frac {\partial}{\partial \theta_ {0}} (\mathcal {J} \mathrm{g} ^ {\psi \zeta}) \right]
$$

$$
+ \left(\mathrm{g} ^ {\theta \theta} + \mathrm{g} ^ {\zeta \zeta} \frac {1}{q ^ {2}}\right) \frac {\partial^ {2} f}{\partial \theta_ {0} ^ {2}} + \frac {1}{\mathcal {J}} \frac {\partial f}{\partial \theta_ {0}}
$$

$$
\times \left[ \frac {\partial \mathcal {J} \mathrm{g} ^ {\psi \theta}}{\partial \psi} + \frac {\partial \mathcal {J} \mathrm{g} ^ {\theta \theta}}{\partial \theta_ {0}} - \frac {1}{q} \frac {\partial}{\partial \theta_ {0}} \left(\mathcal {J} \mathrm{g} ^ {\theta \zeta}\right) \right]
$$

$$
- \frac {1}{J} \frac {1}{q} \frac {\partial f}{\partial \theta_ {0}} \times \left[ \frac {\partial \mathcal {J} \mathrm{g} ^ {\psi \zeta}}{\partial \psi} + \frac {\partial \mathcal {J} \mathrm{g} ^ {\theta \zeta}}{\partial \theta_ {0}} - \frac {1}{q} \frac {\partial}{\partial \theta_ {0}} \left(\mathcal {J} \mathrm{g} ^ {\zeta \zeta}\right) \right]
$$

$$
+ 2 \mathrm{g} ^ {\psi \theta} \frac {\partial^ {2} f}{\partial \psi \partial \theta_ {0}} - 2 \mathrm{g} ^ {\theta \zeta} \frac {1}{q} \frac {\partial}{\partial \theta_ {0}} \frac {\partial f}{\partial \theta_ {0}} - 2 \mathrm{g} ^ {\psi \zeta} \frac {1}{q} \frac {\partial}{\partial \theta_ {0}} \frac {\partial f}{\partial \psi}. \tag {C5}
$$

# APPENDIX D: ENERGY CONSERVATION AND ENERGY TRANSFERRING RATE

Following,87 we can write out the nonlinear gyrokinetic electromagnetic energy invariant in the parallel-symplectic representation,

$$
\mathcal {E} _ {G Y} = \int d \mathbf {x} \int d \mathbf {v} f _ {s} H _ {G Y} + \int d \mathbf {x} \left[ - \frac {\epsilon_ {0}}{2} | \nabla \phi | ^ {2} + \frac {1}{2 \mu_ {0}} | \mathbf {B} _ {0} + \delta \mathbf {A} | ^ {2} \right], \tag {D1}
$$

where $H _ { G Y }$ is the gyrokinetic Hamiltonian expanded to the second order of $e \delta \phi / T _ { e } ,$ ,

$$
\begin{array}{l} H _ {G Y} = \mu B _ {0} + \frac {1}{2} m v _ {\parallel} ^ {2} + Z _ {s} \langle \phi \rangle - Z _ {s} \langle \delta \mathbf {A} _ {\perp} \cdot \mathbf {v} _ {\perp} \rangle \\ + \frac {Z _ {s} ^ {2}}{2 m _ {s}} \left(\langle | \delta \mathbf {A} _ {\perp} | ^ {2} \rangle + \langle \delta \tilde {A} _ {\parallel} ^ {2} \rangle\right) - \frac {1}{2} \langle \left\{S _ {1}, Z _ {s} \tilde {\psi} \right\} \rangle . \tag {D2} \\ \end{array}
$$

; is the unperturbed Poisson bracket in the guiding-center space, $^ { \{ \cdot \} } _ { \mathrm { a n d } }$

$$
S _ {1} \approx \frac {q _ {s}}{\Omega_ {s}} \int \tilde {\psi} d \alpha \equiv \frac {q _ {s}}{\Omega_ {s}} \tilde {\Psi},
$$

$$
\psi \equiv \phi - v _ {\parallel} \delta A _ {\parallel} - \delta \mathbf {A} _ {\perp} \cdot \mathbf {v} _ {\perp}, \tag {D3}
$$

$$
\tilde {\psi} \equiv \psi - \langle \psi \rangle ,
$$

$$
\delta \tilde {A} _ {\parallel} \equiv \delta A _ {\parallel} - \left\langle \delta A _ {\parallel} \right\rangle .
$$

The approximate definition of $S _ { 1 }$ stays valid as long as $\omega / \Omega _ { c } \ll 1$ The Poisson bracket $\langle \{ S _ { 1 } , Z _ { s } \tilde { \psi } \} \rangle$ can be written as

$$
\begin{array}{l} \langle \left\{S _ {1}, Z _ {s} \tilde {\psi} \right\} \rangle = \frac {Z _ {s} ^ {2}}{\Omega_ {s}} \langle \left\{\tilde {\Psi}, \partial_ {\alpha} \tilde {\Psi} \right\} \rangle \\ = \frac {Z _ {s} ^ {3}}{m _ {s} \Omega_ {s}} \left\langle \frac {\partial \tilde {\Psi}}{\partial \alpha} \frac {\partial^ {2} \tilde {\Psi}}{\partial \alpha \partial \mu} - \frac {\partial \tilde {\Psi}}{\partial \mu} \frac {\partial^ {2} \tilde {\Psi}}{\partial \alpha^ {2}} \right\rangle \\ = \frac {Z _ {s} ^ {2}}{B _ {0}} \frac {\partial}{\partial \mu} \left\langle \tilde {\psi} ^ {2} \right\rangle . \tag {D4} \\ \end{array}
$$

In the GTC simulation, we define kinetic energy and field energy as

$$
\begin{array}{l} \mathcal {E} _ {k, s} = \int d \mathbf {x} \int d \mathbf {v} f _ {s} \left(\mu B _ {0} + \frac {1}{2} m _ {s} v _ {\parallel} ^ {2}\right), \\ \mathcal {E} _ {f} = \int d \mathbf {x} \biggl [ - \frac {\epsilon_ {0}}{2} | \nabla \phi | ^ {2} + \frac {1}{2 \mu_ {0}} | \mathbf {B} _ {0} + \delta \mathbf {A} | ^ {2} \biggr ] \\ + \sum_ {s} \int d \mathbf {x} \int d \mathbf {v} f _ {s} \left[ Z _ {s} \left(\langle \phi \rangle - \langle \delta \mathbf {A} _ {\perp} \cdot \mathbf {v} _ {\perp} \rangle\right) + \frac {Z _ {s}}{2 m _ {s} ^ {2}} \right. \\ \times \left(\langle | \delta \mathbf {A} _ {\perp} | ^ {2} \rangle + \langle \delta \tilde {A} _ {\parallel} ^ {2} \rangle\right) - \frac {1}{2} \frac {Z _ {s} ^ {2}}{B _ {0}} \frac {\partial}{\partial \mu} \langle \tilde {\psi} ^ {2} \rangle ]. \tag {D5} \\ \end{array}
$$

The last term in $\mathcal { E } _ { f }$ can be approximately calculated using the fea-Eture of the equilibrium distribution function

$$
- \frac {1}{2} \int d \mathbf {x} \int d \mathbf {v} f _ {s} \frac {Z _ {s} ^ {2}}{B _ {0}} \frac {\partial}{\partial \mu} \langle \tilde {\psi} ^ {2} \rangle \approx \frac {1}{2} \int d \mathbf {x} \int d \mathbf {v} \frac {Z _ {s} ^ {2}}{B _ {0}} \frac {\partial f _ {0 s}}{\partial \mu} \langle \tilde {\psi} ^ {2} \rangle . \tag {D6}
$$

For the Maxwellian distribution,

$$
\frac {\partial f _ {0 s}}{\partial \mu} = - \frac {B _ {0}}{T _ {s}} f _ {0 s},
$$

and for anisotropic slowing-down distribution,

$$
\frac {\partial f _ {0 s}}{\partial \mu} = - \left(\frac {3 v}{v ^ {3} + v _ {c} ^ {3}} \frac {B _ {0}}{m _ {s}} + 4 \frac {B _ {a}}{m _ {s} v ^ {2}} \frac {\left(\Lambda - \Lambda_ {0}\right) \left(1 - B _ {0} \Lambda / B _ {a}\right)}{\Delta \Lambda^ {2}}\right) f _ {0 s}.
$$

The energy conservation of the system can be verified by checking that $\textstyle \sum _ { s } { \bar { \mathcal { E } } } _ { k , s } + \mathcal { E } _ { f } =$ const. When the particle moves in the phase Espace from $( { \bf R } , \dot { \mu } , v _ { \parallel } )$ to $( \mathbf { R } ^ { \prime } , \mu , v _ { \parallel } ^ { \prime } )$ in a short time period $\Delta t ,$ we can ð kÞ ð kÞwrite the change of the kinetic energy as

$$
\begin{array}{l} \Delta \mathcal {E} _ {k, s} = \int d \mathbf {x} \int d \mathbf {v} f _ {s} (\mathbf {R} ^ {\prime}, \mu , v _ {\parallel} ^ {\prime}, t + \Delta t) \times \left(\mu B _ {0} (\mathbf {R} ^ {\prime}) + \frac {1}{2} m _ {s} v _ {\parallel} ^ {\prime 2}\right) \\ - \int d \mathbf {x} \int d \mathbf {v} f _ {s} (\mathbf {R}, \mu , v _ {\parallel}, t) \times \left(\mu B _ {0} (\mathbf {R}) + \frac {1}{2} m _ {s} v _ {\parallel} ^ {2}\right). \tag {D7} \\ \end{array}
$$

Since the evolution of particle distribution function conserves phase shape density and volume, we have dxdvfs $( \mathbf { R } ^ { \prime } , \mu , v _ { \parallel } ^ { \prime } , t + \Delta t )$ $\mathbf { \tau } = \bar { d } \mathbf { x } d \mathbf { v } f _ { s } ( \mathbf { R } , \dot { \mu } , v _ { \parallel } , t ) .$ , and

$$
\begin{array}{l} \Delta \mathcal {E} _ {k, s} = \int d \mathbf {x} \int d \mathbf {v} f _ {s} (\mathbf {R}, \mu , v _ {\parallel}, t) \\ \times \left[ \mu B _ {0} (\mathbf {R} ^ {\prime}) + \frac {1}{2} m _ {s} v _ {\parallel} ^ {\prime 2} - \mu B _ {0} (\mathbf {R}) + \frac {1}{2} m _ {s} v _ {\parallel} ^ {2} \right]. \tag {D8} \\ \end{array}
$$

The time derivation of $\mathcal { E } _ { k }$ is

$$
\begin{array}{l} \frac {d \mathcal {E} _ {k , s}}{d t} = \int d \mathbf {x} \int d \mathbf {v} f _ {s} \times \left[ \mu \nabla B _ {0} \cdot \frac {d \mathbf {R}}{d t} + m _ {s} v _ {\parallel} \frac {d v _ {\parallel}}{d t} \right] \\ = \int d \mathbf {x} \int d \mathbf {v} f _ {s} \times \left[ \frac {d \mathbf {R}}{d t} | _ {B \perp} \cdot Z _ {s} (- \nabla \langle \phi \rangle + \nabla \langle \delta \mathbf {A} _ {\perp} \cdot \mathbf {v} _ {\perp} \rangle) \right. \\ \left. - v _ {\parallel} Z _ {s} \frac {\partial \langle \delta A _ {\parallel} \rangle}{\partial t} \right]. \tag {D9} \\ \end{array}
$$

We have used the Hamiltonian to the first order in Eq. (D9). And $\begin{array} { r } { \frac { d \mathbf { R } } { d t } \left| _ { B \perp } \right. } \end{array}$ is defined as the summation of the linear gyrocenter velocity j ? and the magnetic fluttering velocity,

$$
\left. \frac {d \mathbf {R}}{d t} \right| _ {B \perp} = v _ {\parallel} \frac {\mathbf {B} ^ {*}}{B _ {\parallel} ^ {*}} + \frac {\mu}{Z _ {s}} \frac {\mathbf {b} _ {0} \times \nabla B _ {0}}{B _ {\parallel} ^ {*}}.
$$

This time derivative of kinetic energy describes the energy transferring rate from wave to particles, and we can verify the energy conservation by checking

$$
\sum_ {s} \frac {1}{\mathcal {E} _ {f}} \frac {d \mathcal {E} _ {k , s}}{d t} = - \frac {1}{\mathcal {E} _ {f}} \frac {d \mathcal {E} _ {f}}{d t}. \tag {D10}
$$

# APPENDIX E: TERMS IN ELECTRON MOMENTUM EQUATION

$$
\delta \mathbb {P} = \delta P _ {\parallel e} \left(\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}}\right) + P _ {\parallel 0 e} \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} + m _ {e} n _ {0} \delta u _ {\parallel e} \left(\mathbf {v} _ {E} + \mathbf {v} _ {b \parallel}\right) + m _ {e} n _ {0 e} u _ {e \parallel 0} \left(\delta \mathbf {v} _ {E} + \mathbf {v} _ {b \parallel}\right) + \delta \Pi_ {c} + \delta \Pi_ {g}, \tag {E1}
$$

$$
\begin{array}{l} \delta \boldsymbol {\Pi} _ {c} / m _ {e} \equiv - \int d \mathbf {v} v _ {\parallel} \frac {m _ {e} v _ {\parallel} ^ {2}}{e B _ {\parallel} ^ {*}} \mathbf {b} _ {0} \times (\nabla \times \mathbf {b} _ {0}) \times \hat {b} _ {0} \delta f _ {e} \\ = - \frac {m _ {e} n _ {0 e} u _ {\parallel 0 e}}{e B _ {0}} \mathbf {b} _ {0} \times (\nabla \times \mathbf {b} _ {0}) \times \mathbf {b} _ {0} \left\{\left(\frac {e \phi_ {e f f}}{T _ {e}} - \frac {\delta B _ {\parallel}}{B _ {0}} - \frac {e}{T _ {e}} \frac {\partial \phi_ {e q}}{\partial \psi_ {0}} \delta \psi\right) \left(u _ {\parallel 0 e} ^ {2} + 3 v _ {t h, e} ^ {2}\right) + \left(u _ {\parallel 0 e} ^ {2} + 3 v _ {t h, e} ^ {2}\right) \left(\frac {\partial \ln n _ {0 e}}{\partial \psi_ {0}} \delta \psi + \frac {\partial \ln n _ {0 e}}{\partial \alpha_ {0}} \delta \alpha\right) \right. \\ \left. + 3 v _ {t h, e} ^ {2} \left(\frac {\partial \ln T _ {e}}{\partial \psi_ {0}} \delta \psi + \frac {\partial \ln T _ {e}}{\partial \alpha_ {0}} \delta \alpha\right) + 3 \left(v _ {t h, e} ^ {2} + u _ {\| 0 e} ^ {2}\right) \left(\frac {\partial \ln u _ {\| 0 e}}{\partial \psi_ {0}} \delta \psi + \frac {\partial \ln u _ {\| 0 e}}{\partial \alpha_ {0}} \delta \alpha\right) \right\} - \frac {m _ {e}}{e B _ {0}} \mathbf {b} _ {0} \times (\nabla \times \mathbf {b} _ {0}) \times \mathbf {b} _ {0} \int d ^ {3} v v _ {\parallel} ^ {3} \delta h _ {e}, \tag {E2} \\ \end{array}
$$

where $v _ { t h } \equiv \sqrt { T _ { e } / m _ { e } } .$

$$
\delta \boldsymbol {\Pi} _ {g} / m _ {e} \equiv - \int d \mathbf {v} \frac {\mu v _ {\parallel}}{e B _ {\parallel} ^ {*}} \mathbf {b} _ {0} \times \nabla B _ {0} \delta f _ {e} = - \frac {m _ {e}}{e B _ {0} ^ {2}} n _ {0 e} u _ {\parallel 0 e} v _ {t h, e} ^ {2} \mathbf {b} _ {0} \times \nabla B _ {0} \left(\frac {e \phi_ {e f f}}{T _ {e}} - 2 \frac {\delta B _ {\parallel}}{B _ {0}} - \frac {e}{T _ {e}} \frac {\partial \phi_ {e q}}{\partial \psi_ {0}} \delta \psi\right)
$$

$$
\left. \right. - \frac {m _ {e} n _ {0 e} u _ {\parallel 0 e} v _ {t h , e} ^ {2}}{e B _ {0} ^ {2}} \mathbf {b} _ {0} \times \nabla B _ {0} \left[\left(\frac {\partial \ln n _ {0 e}}{\partial \psi_ {0}} \delta \psi + \frac {\partial \ln n _ {0 e}}{\partial \alpha_ {0}} \delta \alpha\right) + \left(\frac {\partial \ln T _ {e}}{\partial \psi_ {0}} \delta \psi + \frac {\partial \ln T _ {e}}{\partial \alpha_ {0}} \delta \alpha\right) + \left(\frac {\partial \ln u _ {\parallel 0 e}}{\partial \psi_ {0}} \delta \psi + \frac {\partial \ln u _ {\parallel 0 e}}{\partial \alpha_ {0}} \delta \alpha\right)\right] \tag {E3}
$$

$$
- \frac {1}{e B _ {0}} \mathbf {b} _ {0} \times \nabla B _ {0} \int d ^ {3} v \mu v _ {\parallel} \delta h _ {e},
$$

$$
\delta \Xi = \left[ P _ {\perp 0 e} \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} + \delta P _ {\perp e} \left(\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}}\right) \right] \cdot \frac {\nabla B _ {0}}{B _ {0}} - e \left[ n _ {0 e} \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} + \delta n _ {e} \left(\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}}\right) \right] \cdot \nabla \phi_ {e q}
$$

$$
- \left(n _ {0 e} + \delta n _ {e}\right) \left(\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}}\right) \cdot e \nabla \delta \phi + \left(\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}}\right) \cdot \frac {\nabla \delta B _ {\parallel}}{B _ {0}} (P _ {\perp 0 e} + \delta P _ {\perp e}) + e \nabla \times \mathbf {b} _ {0} \cdot \nabla \phi \frac {m _ {e}}{B _ {0}} n _ {0} \delta u _ {\parallel e}
$$

$$
+ e \frac {\delta \Pi_ {g} / m _ {e}}{\mathbf {b} _ {0} \times \nabla B _ {0}} \left[ \nabla \times \mathbf {b} _ {0} \cdot \nabla \left(B _ {0} + \delta B _ {\parallel}\right) \right]. \tag {E4}
$$

The expression of $\delta \mathbb { P } ^ { n a }$ and $\delta \Xi ^ { n a }$ in the equation of $\delta A _ { \parallel } ^ { n a }$ is

$$
\delta \mathbb {P} ^ {n a} = \delta P _ {\parallel e} ^ {n a} \left(\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}}\right) + P _ {\parallel 0 e} \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} + m _ {e} n _ {0} \delta u _ {\parallel e} \left(\mathbf {v} _ {E} + \mathbf {v} _ {b \parallel}\right) + m _ {e} n _ {0 e} u _ {e \parallel 0} \left(\delta \mathbf {v} _ {E} + \mathbf {v} _ {b \parallel}\right)
$$

$$
+ \delta \boldsymbol {\Pi} _ {c} + \delta \boldsymbol {\Pi} _ {g} + \left(\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}}\right) \left(\delta P _ {\parallel} ^ {a d} - \frac {e \phi_ {e f f}}{T _ {e}} P _ {\parallel 0 e} + \frac {e \phi_ {e f f}}{T _ {e}} n _ {0 e} T _ {e} \frac {u _ {\parallel 0 e} ^ {2}}{v _ {t h e} ^ {2}}\right), \tag {E5}
$$

$$
\delta \Xi^ {n a} = \left[ P _ {\perp 0 e} \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} + \delta P _ {\perp e} \left(\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}}\right) \right] \cdot \frac {\nabla B _ {0}}{B _ {0}} - e \left[ n _ {0 e} \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} + \delta n _ {e} \left(\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}}\right) \right] \cdot \nabla \phi_ {e q} + \left(\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {\perp}}{B _ {\parallel} ^ {*}}\right) \cdot \frac {\nabla \delta B _ {\parallel}}{B _ {0}} (P _ {\perp 0 e} + \delta P _ {\perp e})
$$

$$
+ e n _ {0 e} \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \nabla \delta \phi_ {i n d} + e n _ {0 e} \phi_ {e f f} \nabla \cdot \left(\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}}\right) + e \phi_ {e f f} \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \nabla n _ {0 e} - e \delta n _ {e} \mathbf {b} _ {0} \cdot \nabla \delta \phi_ {f f} - e \delta n _ {e} \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \nabla \delta \phi + e \nabla
$$

$$
\times \mathbf {b} _ {0} \cdot \nabla \phi \frac {m _ {e}}{B _ {0}} n _ {0} \delta u _ {\parallel e} + e \frac {\delta \boldsymbol {\Pi} _ {g}}{\mathbf {b} _ {0} \times \nabla B _ {0}} [ \nabla \times \mathbf {b} _ {0} \cdot \nabla (B _ {0} + \delta B _ {\parallel}) ] - (n _ {0 e} + \delta n _ {e}) (\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}}) \cdot e \nabla \delta \phi_ {0 0}. \tag {E6}
$$

Note that the last term of $\delta \Xi ^ { n a }$ is non-zero if we define the “zonal” potential as the flux-averaged value along the unperturbed flux surface. In the massless electron limit, we still need to calculate dAna , and this term persists. However, it is impossible to have a parallel

acceleration from the zonal potential in the massless limit. The tricky part is that, if we strictly follow the definition of “zonal” part following the non-perturbative flux surface, then even in the massless limit, $\delta h _ { e }$ is not zero. An exact opposite term in $\delta h _ { e }$ will cancel this term in $\delta A _ { | | } ^ { n a }$ . This mismatch between the massless electron klimit and the non-zero $\delta h _ { e }$ is inconvenient and sometimes causes confusion. In practice, we will drop the last term of Eq. (E6) and directly set $\delta h _ { e }$ to 0 for the adiabatic electron response. The exact form of $\delta \Xi ^ { n a }$ and dhe will be retained for the kinetic electron response.

The equilibrium pressure terms in the equation are defined as follows:

$$
P _ {\perp 0 e} \equiv \int d \mathbf {v} \mu B _ {0} f _ {0 e} = n _ {0 e} T _ {e},
$$

$$
P _ {\parallel 0 e} \equiv \int d \mathbf {v} m v _ {\parallel} ^ {2} f _ {0 e} = n _ {0 e} T _ {e} \left(1 + \frac {u _ {\parallel 0 e} ^ {2}}{v _ {t h , e} ^ {2}}\right), \tag {E7}
$$

and the perturbed pressure terms are defined as follows:

$$
\delta P _ {\perp e} \equiv \int d \mathbf {v} \mu B _ {0} \delta f _ {e} ^ {a d} + \int d \mathbf {v} \mu B _ {0} \delta h _ {e}, \tag {E8a}
$$

$$
\delta P _ {\parallel e} \equiv \int d \mathbf {v} m _ {e} v _ {\parallel} ^ {2} \delta f _ {e} ^ {a d} + \int d \mathbf {v} m _ {e} v _ {\parallel} ^ {2} \delta h _ {e}. \tag {E8b}
$$

Where the adiabatic/analytic part of the pressure terms is

$$
\begin{array}{l} \delta P _ {\perp e} ^ {a d} \equiv \int d \mathbf {v} \mu B _ {0} \delta f _ {e} ^ {a d} \\ = e n _ {0 e} \phi_ {e f f} - 2 P _ {\perp 0 e} \frac {\delta B _ {\parallel}}{B _ {0}} + \frac {\partial P _ {\perp 0 e}}{\partial \psi_ {0}} \delta \psi^ {a d} + \frac {\partial P _ {\perp 0 e}}{\partial \alpha_ {0}} \delta \alpha^ {a d} \\ - e n _ {0 e} \frac {\partial \phi_ {e q}}{\partial \psi_ {0}} \delta \psi^ {a d}, \\ \end{array}
$$

$$
\begin{array}{l} \delta P _ {\parallel e} ^ {a d} \equiv \int d \mathbf {v} m _ {e} v _ {\parallel} ^ {2} \delta f _ {e} ^ {a d} \\ = \frac {e \phi_ {e f f}}{T _ {e}} P _ {\parallel 0 e} - P _ {\parallel 0 e} \frac {\delta B _ {\parallel}}{B _ {0}} - \frac {e}{T _ {e}} P _ {\parallel 0 e} \frac {\partial \phi_ {e q}}{\partial \psi_ {0}} \delta \psi^ {a d} \\ + \left[ \frac {\partial \left(n _ {0 e} T _ {e}\right)}{\partial \psi_ {0}} \delta \psi^ {a d} + \frac {\partial \left(n _ {0 e} T _ {e}\right)}{\partial \alpha_ {0}} \delta \alpha^ {a d} \right] \left(1 + \frac {u _ {\parallel 0 e} ^ {2}}{v _ {t h} ^ {2}}\right) \\ - n _ {0 e} \left(\frac {\partial T _ {e}}{\partial \psi_ {0}} \delta \psi^ {a d} + \frac {\partial T _ {e}}{\partial \alpha_ {0}} \delta \alpha^ {a d}\right) \frac {u _ {\parallel 0 e} ^ {2}}{v _ {t h} ^ {2}} \\ + 2 m _ {e} n _ {0 e} u _ {\parallel 0 e} \left(\frac {\partial u _ {\parallel 0 e}}{\partial \psi_ {0}} \delta \psi^ {a d} + \frac {\partial u _ {\parallel 0 e}}{\partial \alpha_ {0}} \delta \alpha^ {a d}\right). \tag {E9} \\ \end{array}
$$

# APPENDIX F: NEOCLASSICAL TEARING MODE SIMULATIONS

For simulations of resistive MHD modes like neoclassical tearing mode (NTM), we can add the drag force term in $\dot { v } _ { \parallel e }$ to model the resistivity from ion–electron collisions. $\dot { v } _ { \parallel e , r e s } = \nu _ { e i } ( \mathbf { u } _ { \parallel e } - \mathbf { u } _ { \parallel i } )$ , where $\nu _ { e i }$ k ¼ ð k  k Þis the collision frequency. This will induce an additional resistivity term in $\phi _ { e f f }$ , and the momentum equation becomes

$$
\begin{array}{l} e n _ {0 e} \frac {\partial}{\partial t} \left[ - \frac {c ^ {2}}{\omega_ {p e} ^ {2}} \nabla_ {\perp} ^ {2} + \frac {n _ {0 e} + \delta n _ {e}}{n _ {0 e}} \right] \delta A _ {\parallel} \\ = \nabla \cdot \delta \mathbb {P} + \delta \Xi + \frac {m _ {e}}{e} \sum_ {s \neq e} Z _ {s} n _ {0 s} \frac {\partial \delta u _ {\parallel s}}{\partial t} \\ - \frac {\nu_ {e i} m _ {e}}{e} \left(\sum_ {s \neq e} Z _ {s} n _ {0 s} \delta u _ {\parallel , s} - e n _ {0 e} \delta u _ {\parallel , e}\right). \tag {F1} \\ \end{array}
$$

In GTC simulation, the resistivity term in Eq. (F1) is directly calculated by $\begin{array} { r } { \eta _ { \parallel } \left( \frac { 1 } { \mu _ { 0 } } \nabla _ { \perp } ^ { 2 } \delta A _ { \parallel } + \delta j _ { \parallel , b s } \right) } \end{array}$ , where the parallel resistivity $\eta _ { \parallel } =$ $\nu _ { e i } m _ { e } / ( n _ { 0 e } e ^ { 2 } )$ can be evaluated by Spitzer formulation. In the code, ð Þthis term appears in the $\delta \phi _ { i n d }$ and $\phi _ { e f f }$ calculations and is considered as part of $\cdot \delta A _ { \parallel } ^ { a d }$ .

kFor the same reason, Ampere’s law can include the resistivityinduced current, e.g., the bootstrap current, and Eq. (25) becomes

$$
e n _ {e} \delta u _ {\parallel e} = \frac {1}{\mu_ {0}} \nabla_ {\perp} ^ {2} \delta A _ {\parallel} + \sum_ {s \neq e} Z _ {s} n _ {s} \delta u _ {\parallel s} + \delta j _ {\parallel , b s}. \tag {F2}
$$

In addition, in the simulations of NTM, we use a diffusive model to calculate the perturbed pressure to replace the perturbed pressure in the continuity equation and the momentum equation105

$$
\begin{array}{l} \frac {\partial \delta p}{\partial t} = \chi_ {\parallel} \nabla_ {\parallel} ^ {2} \delta p + \chi_ {\parallel} \nabla_ {\parallel} \left(\frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \nabla p _ {0}\right) + \chi_ {\perp} \nabla_ {\perp} ^ {2} \delta p \\ + \chi_ {\parallel} \left[ \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \nabla \left(\nabla_ {\parallel} \delta p + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \nabla \delta p + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \nabla p _ {0}\right) \right. \\ \left. + \nabla_ {\parallel} \left(\frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \nabla \delta p\right) \right] _ {N L}, \tag {F3} \\ \end{array}
$$

where $\chi _ { \parallel }$ and $\chi _ { \perp }$ are the parallel and perpendicular diffusion coeffikcients for $\delta p ,$ ?, and $\begin{array} { r } { \delta p = \bar { \sum } _ { s \neq e } \delta p _ { s } + \delta \bar { p } _ { e } } \end{array}$ is the total pressure. In Ref. 105, $\chi _ { \parallel }$ and $\chi _ { \perp }$ ¼ 6¼ þare given as known parameters.

# APPENDIX G: CALCULATION OF EQUILIBRIUMPARALLEL CURRENT

In the GTC ideal MHD simulations in tokamaks, the kink mode can be driven by parallel current and pressure gradient, and the parallel current can be calculated numerically in several ways.

# 1. Calculating current directly in Boozer coordinate system

We directly calculate $J _ { \parallel 0 }$ from Eq. (47). The $\hat { \boldsymbol \delta } .$ -current is given by

$$
\hat {\delta} = - \frac {I g ^ {\psi \theta} + g g ^ {\psi \zeta}}{g ^ {\psi \psi}}, \tag {G1}
$$

where $\mathbf { g } ^ { \alpha \beta } = \nabla \alpha \cdot \nabla \beta$ is the element of the contravariant metric ten-¼ r  rsor. One can note that $\mathbf { g } ^ { \psi \zeta } / \mathbf { g } ^ { \psi \theta } \sim O ( \epsilon ^ { 2 } )$ . However, in the calculation of $\hat { \delta } , { \bf g } ^ { \psi \zeta }$ ð Þcannot be simply neglected because $I / g \sim O ( \epsilon ^ { 2 } )$ , and the ð Þtwo terms are comparable in Eq. (G1). Axisymmetry exists for 2D equilibria, and the toroidal direction $\nabla \phi$ is perpendicular to $\nabla \psi$ and $\nabla \theta .$ However, a transformation has been applied to $\phi$ to conrstruct the Boozer toroidal angle f. For 2d equilibrium, the difference between f and / is given $\boldsymbol { \mathrm { b y } } ^ { 1 0 6 }$

$$
\nu = \phi - \zeta = \int \left(\frac {g \mathcal {J}}{R ^ {2}} - q\right) \mathrm{d} \theta . \tag {G2}
$$

There is one degree of freedom to fully determine  function, and we can simply choose $\nu ( \theta = 0 ) = 0 .$ . Now from $\phi ( \psi , \theta ) = \zeta + \nu ,$ we can obtain $\partial _ { \psi } \dot { \phi } = \partial _ { \psi } \nu , \partial _ { \theta } \phi = \partial _ { \theta } \nu ,$ and $\partial _ { \zeta } \phi = 1$ ¼ þ. Together with $R ( \psi , \theta )$ and $\dot { Z } ( \psi , \theta )$ ¼, the covariant metric ¼tensor is constructed

$$
\mathrm{g} _ {\alpha \beta} = \frac {\partial R}{\partial \alpha} \frac {\partial R}{\partial \beta} + R ^ {2} \frac {\partial \phi}{\partial \alpha} \frac {\partial \phi}{\partial \beta} + \frac {\partial Z}{\partial \alpha} \frac {\partial Z}{\partial \beta}, \tag {G3}
$$

and accordingly, the contravariant metric tensor is constructed from the covariant one,

$$
\begin{array}{l} \left( \begin{array}{c} \mathbf {g} ^ {\psi \psi} \mathbf {g} ^ {\psi \theta} \mathbf {g} ^ {\psi \zeta} \\ \mathbf {g} ^ {\theta \psi} \mathbf {g} ^ {\theta \theta} \mathbf {g} ^ {\theta \zeta} \\ \mathbf {g} ^ {\zeta \psi} \mathbf {g} ^ {\zeta \theta} \mathbf {g} ^ {\zeta \zeta} \end{array} \right) \\ = \frac {1}{\Delta} \left( \begin{array}{c c c} \mathrm{g} _ {\theta \theta} \mathrm{g} _ {\zeta \zeta} - \mathrm{g} _ {\theta \zeta} \mathrm{g} _ {\theta \zeta} & \mathrm{g} _ {\psi \zeta} \mathrm{g} _ {\theta \zeta} - \mathrm{g} _ {\psi \theta} \mathrm{g} _ {\zeta \zeta} & \mathrm{g} _ {\psi \theta} \mathrm{g} _ {\theta \zeta} - \mathrm{g} _ {\theta \theta} \mathrm{g} _ {\psi \zeta} \\ \mathrm{g} _ {\psi \zeta} \mathrm{g} _ {\theta \zeta} - \mathrm{g} _ {\psi \theta} \mathrm{g} _ {\zeta \zeta} & \mathrm{g} _ {\psi \psi} \mathrm{g} _ {\zeta \zeta} - \mathrm{g} _ {\psi \zeta} \mathrm{g} _ {\psi \zeta} & \mathrm{g} _ {\psi \theta} \mathrm{g} _ {\psi \zeta} - \mathrm{g} _ {\psi \psi} \mathrm{g} _ {\zeta \zeta} \\ \mathrm{g} _ {\psi \theta} \mathrm{g} _ {\theta \zeta} - \mathrm{g} _ {\theta \theta} \mathrm{g} _ {\psi \zeta} & \mathrm{g} _ {\psi \theta} \mathrm{g} _ {\psi \zeta} - \mathrm{g} _ {\psi \psi} \mathrm{g} _ {\zeta \zeta} & \mathrm{g} _ {\psi \psi} \mathrm{g} _ {\theta \theta} - \mathrm{g} _ {\psi \theta} \mathrm{g} _ {\psi \theta} \end{array} \right), \tag {G4} \\ \end{array}
$$

where D is the determinant of the covariant metric tensor, $\begin{array} { r } { \Delta = { \bf g } _ { \psi \psi } { \bf g } _ { \theta \theta } { \bf g } _ { \zeta \zeta } - { \bf g } _ { \psi \theta } { \bf g } _ { \psi \theta } { \bf g } _ { \zeta \zeta } - { \bf g } _ { \theta \zeta } { \bf g } _ { \theta \zeta } - { \bf g } _ { \psi \zeta } { \bf g } _ { \psi \zeta } + 2 { \bf g } _ { \psi \theta } { \bf g } _ { \theta \zeta } { \bf g } _ { \psi \zeta } . } \end{array}$ Note ¼    þthat both the covariant and the contravariant metric tensor are symmetric, $\begin{array} { r } { \mathbf { g } _ { \alpha \beta } = \mathbf { g } _ { \beta \alpha } , } \end{array}$ and $\begin{array} { r } { \mathbf { g } ^ { \alpha \beta } = \mathbf { g } ^ { \beta \alpha } } \end{array}$ . The disadvantage of this method ¼ ¼is that  itself is a higher-order term compared to $\phi \ \mathrm { o r } \ \zeta ,$ and often has large numerical errors near the separatrix. The numerical errors in ^d term and therefore the error in the parallel current are amplified through Eqs. (G3), (G4), and (G1).

# 2. Calculating current using force balance

The total equilibrium current can be expressed as follows:

$$
\mu_ {0} \mathbf {J} _ {0} = \mu_ {0} j ^ {\zeta} \hat {\mathbf {e}} _ {\zeta} + \mu_ {0} j ^ {\theta} \hat {\mathbf {e}} _ {\theta}, \tag {G5}
$$

where $\hat { \mathbf { e } } _ { \alpha } = \partial \mathbf { r } / \partial \alpha$ is the covariant basis vector. Comparing it with ¼the expression of $\nabla \times \mathbf { B } _ { 0 }$ in Boozer coordinate, we have $\mu _ { 0 } j ^ { \theta } = - g ^ { \prime } ( \psi ) / \mathcal { T } ;$ r , then along with the equilibrium force balance ¼ equation ${ \bf J } _ { 0 } \times { \bf B } _ { 0 } = \nabla p .$ we have

$$
j ^ {\theta} q - j ^ {\zeta} = \frac {d p}{d \psi}, \tag {G6}
$$

that is,

$$
j ^ {\zeta} = - \frac {d p}{d \psi} - \frac {q}{\mu_ {0} \mathcal {J}} \frac {d g}{d \psi}, \tag {G7}
$$

and the parallel current can be written as

$$
\frac {\mu_ {0} J _ {\parallel 0}}{B _ {0}} = \frac {\mu_ {0}}{B _ {0} ^ {2}} \left(g j ^ {\zeta} + I j ^ {\theta}\right) = - \frac {d g}{d \psi} - \frac {\mu_ {0} g}{B _ {0} ^ {2}} \frac {d p}{d \psi}. \tag {G8}
$$

This method is much more straightforward and numerically friendlier than the first one. It only requires the two 1-dimensional derivatives and does not need the calculation of high-order terms like $\hat { \boldsymbol \delta }$ or $\nu .$ However, it requires a fully consistent pressure profile with other field quantities like g and B fields.

# APPENDIX H: DERIVATION OF MHD DISPERSION RELATION

Combining Eqs. (45) and (44), and using the condition $\phi _ { i n d } =$ $- \phi$ taking $\delta E _ { \parallel } = 0 ,$ we can get the following equation:38

$$
\frac {\omega^ {2}}{v _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi + i \mathbf {B} _ {0} \cdot \nabla \left(\frac {\nabla_ {\perp} ^ {2} (k _ {\parallel} \phi)}{B _ {0}}\right) + i \omega \mu_ {0} (i \omega e \delta n + \nabla \cdot \delta \mathbf {J} _ {\parallel}) = 0.
$$

Substituting the linear terms of $\operatorname { E q . }$ (43) in the above equation, we obtain the dispersion relation for the system

$$
\begin{array}{l} 0 = \frac {\omega^ {2}}{v _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi + i \mathbf {B} _ {0} \cdot \nabla \left(\frac {\nabla_ {\perp} ^ {2} (k _ {\parallel} \phi)}{B _ {0}}\right) \\ + i \omega \mu_ {0} \left[ \frac {\mathbf {b} _ {0} \times \nabla (\delta P _ {\parallel} + \delta P _ {\perp})}{B _ {0}} \cdot \frac {\nabla B _ {0}}{B _ {0}} - \delta \mathbf {B} _ {\perp} \cdot \nabla \left(\frac {J _ {\parallel 0}}{B _ {0}}\right) \right. \\ - \frac {\nabla \times \mathbf {B _ {0}}}{B _ {0} ^ {2}} \cdot \left(\nabla \delta P _ {\parallel} + \frac {\left(\delta P _ {\perp} - \delta P _ {\parallel}\right) \nabla B _ {0}}{B _ {0}}\right) \\ + \nabla \cdot \left(\frac {\delta P _ {\parallel} \mathbf {b} _ {0} \nabla \times \mathbf {b} _ {0} \cdot \mathbf {b} _ {0}}{B _ {0}}\right) - \mathbf {b} _ {0} \times \nabla \delta B _ {\parallel} \cdot \nabla \left(\frac {P _ {\perp 0}}{B _ {0} ^ {2}}\right) \\ \left. - \frac {\nabla \times \mathbf {b} _ {0} \cdot \nabla \delta B _ {\parallel}}{B _ {0} ^ {2}} P _ {\perp 0} + \nabla \cdot \left(\frac {\delta P _ {\parallel} \mathbf {b} _ {0} \nabla \times \mathbf {b} _ {0} \cdot \mathbf {b} _ {0}}{B _ {0}}\right) \right]. \\ \end{array}
$$

In the long wavelength limit, we can keep the terms up to the order of $O ( \epsilon ^ { 2 } )$ and get the simplified dispersion relation

$$
\begin{array}{l} 0 = \frac {\omega^ {2}}{v _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi + i \mathbf {B} _ {0} \cdot \nabla \left(\frac {\nabla_ {\perp} ^ {2} (k _ {\parallel} \phi)}{B _ {0}}\right) + i \mathbf {b} _ {0} \times \nabla (k _ {\parallel} \phi) \cdot \nabla \left(\frac {\mu_ {0} J _ {\parallel 0}}{B _ {0}}\right) \\ - i \omega \mu_ {0} \left[ \frac {\nabla \times \mathbf {b} _ {0}}{B _ {0}} \cdot \nabla \delta P _ {\parallel} + \frac {\mathbf {b} _ {0} \times \nabla B _ {0}}{B _ {0} ^ {2}} \cdot \nabla \delta P _ {\perp} \right. \\ \left. - \frac {\mathbf {b} _ {0} \times \nabla P _ {\perp 0}}{B _ {0} ^ {2}} \cdot \nabla \delta B _ {\parallel} - \frac {(\nabla \times \mathbf {b} _ {0}) _ {\parallel}}{B _ {0}} \mathbf {b} _ {0} \cdot \nabla \delta P _ {\parallel} \right]. \\ \end{array}
$$

Equation (46) shows that the compressional magnetic perturbation $\delta B _ { \parallel } / B _ { 0 }$ is much smaller than the pressure perturbation $\delta P / P _ { 0 }$ kbecause $\beta _ { e } \ll 1$ . However, the $\delta B _ { \parallel }$ drive can correct the $\delta P _ { \perp }$  k ?drive by canceling out the “drift-reversal” effects from the grad-B drift associated with the perpendicular diamagnetic current.100,101 We can use the perpendicular force balance relation given in Eq. (46) to rewrite the $\delta B _ { \parallel }$ drive in the above equation

$$
\frac {\mathbf {b} _ {0} \times \nabla P _ {\perp 0}}{e B _ {0} ^ {2}} \cdot \nabla \delta B _ {\parallel} = - \frac {\mu_ {0} \mathbf {J} _ {\perp 0}}{e B _ {0} ^ {2}} \cdot \nabla \delta P _ {\perp},
$$

where $\begin{array} { r } { { \bf J } _ { \perp 0 } = \frac { { \bf b } _ { 0 } \times \nabla P _ { \perp 0 } } { B _ { 0 } } } \end{array}$ b0rP?0 is the perpendicular diamagnetic current.

? ¼ B0 The dispersion relation becomes

$$
\begin{array}{l} 0 = \frac {\omega^ {2}}{v _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi + i \mathbf {B} _ {0} \cdot \nabla \left(\frac {\nabla_ {\perp} ^ {2} (k _ {\parallel} \phi)}{B _ {0}}\right) + i \mathbf {b} _ {0} \times \nabla (k _ {\parallel} \phi) \cdot \nabla \left(\frac {\mu_ {0} J _ {\parallel 0}}{B _ {0}}\right) \\ - i \omega \mu_ {0} \left[ 2 \frac {\mu_ {0} J _ {\parallel 0}}{B _ {0} ^ {2}} \nabla_ {\parallel} \delta P _ {\parallel} + \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}} \cdot \nabla (\delta P _ {\perp} + \delta P _ {\parallel}) \right]. \tag {H1} \\ \end{array}
$$

In the low-beta limit, the perturbed pressure is isotropic $\delta P _ { \perp } = \delta P _ { \| } .$ . By further assuming $k _ { \parallel } \ll k _ { \perp }$ , the equation reduces to ? ¼ k k  ?the commonly used ideal MHD dispersion relation,52,99

$$
0 = \frac {\omega^ {2}}{v _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi + i \mathbf {B} _ {0} \cdot \nabla \left(\frac {\nabla_ {\perp} ^ {2} (k _ {\parallel} \phi)}{B _ {0}}\right) + i \mathbf {b} _ {0}
$$

$$
\times \nabla (k _ {\parallel} \phi) \cdot \nabla \left(\frac {\mu_ {0} J _ {\parallel 0}}{B _ {0}}\right) - i \omega \mu_ {0} \frac {2 \mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}} \cdot \nabla \delta P.
$$

# REFERENCES

1 W. W. Lee, “Gyrokinetic approach in particle simulation,” Phys. Fluids 26(2), 556–562 (1983).   
2 W. W. Lee, “Gyrokinetic particle simulation model,” J. Comput. Phys. 72(1), 243–269 (1987).   
3 W. M. Tang, “Microinstability theory in tokamaks,” Nucl. Fusion 18(8), 1089 (1978).   
4 W. Horton, “Drift waves and transport,” Rev. Mod. Phys. 71, 735–778 (1999).   
5 A. M. Dimits and W. W. Lee, “Partially linearized algorithms in gyrokinetic particle simulation,” J. Comput. Phys. 107(2), 309–323 (1993).   
6 S. E. Parker and W. W. Lee, “A fully nonlinear characteristic method for gyrokinetic simulation,” Phys. Fluids B 5(1), 77–86 (1993).   
7 Z. Lin, T. S. Hahm, W. W. Lee, W. M. Tang, and R. B. White, “Turbulent transport reduction by zonal flows: Massively parallel simulations,” Science 281(5384), 1835–1837 (1998).   
8 P. H. Diamond, S.-I. Itoh, K. Itoh, and T. S. Hahm, “Zonal flows in plasma— A review,” Plasma Phys. Controlled Fusion 47(5), R35 (2005).   
9 X. Garbet, Y. Idomura, L. Villard, and T. H. Watanabe, “Gyrokinetic simulations of turbulent transport,” Nucl. Fusion 50(4), 043002 (2010).   
10Y. Xiao, I. Holod, Z. Wang, Z. Lin, and T. Zhang, “Gyrokinetic particle simulation of microturbulence for general magnetic geometry and experimental profiles,” Phys. Plasmas 22(2), 022516 (2015).   
11Y. Chen and S. E. Parker, “Electromagnetic gyrokinetic df particle-in-cell turbulence simulation with realistic equilibrium profiles and geometry,” J. Comput. Phys. 220(2), 839–855 (2007).   
12C. S. Chang and S. Ku, Phys. Plasmas 15, 062510 (2008); C. S. Chang, S. Ku, P. Diamond, Z. Lin, S. Parker, T. S. Hahm, and N. Samatova, Phys. Plasmas 16, 056108 (2009).   
13S. Jolliet, A. Bottino, P. Angelino, R. Hatzky, T. M. Tran, B. F. Mcmillan, O. Sauter, K. Appert, Y. Idomura, and L. Villard, “A global collisionless PIC code in magnetic coordinates,” Comput. Phys. Commun. 177(5), 409–425 (2007).   
14R. Kleiber, M. Borchardt, R. Hatzky, A. K€onies, H. Leyh, A. Mishchenko, J. Riemann, C. Slaby, J. M. García-Regana, E. S\~ anchez, and M. Cole, “EUTERPE: A global gyrokinetic code for stellarator geometry,” Comput. Phys. Commun. 295, 109013 (2024).   
15S. Wang, Z. Wang, and T. Wu, “Self-organized evolution of the internal transport barrier in ion-temperature-gradient driven gyrokinetic turbulence,” Phys. Rev. Lett. 132, 065106 (2024).   
16J. Candy and R. E. Waltz, “An Eulerian gyrokinetic-Maxwell solver,” J. Comput. Phys. 186(2), 545–581 (2003).   
17J. Candy, E. A. Belli, and R. V. Bravenec, “A high-accuracy Eulerian gyrokinetic solver for collisional plasmas,” J. Comput. Phys. 324, 73–93 (2016).   
18F. Jenko, W. Dorland, M. Kotschenreuther, and B. N. Rogers, “Electron temperature gradient driven turbulence,” Phys. Plasmas 7(5), 1904–1910 (2000).

19Y. Idomura, M. Ida, T. Kano, N. Aiba, and S. Tokuda, “Conservative global gyrokinetic toroidal full-f five-dimensional Vlasov simulation,” Comput. Phys. Commun. 179(6), 391–403 (2008).   
20T.-H. Watanabe and H. Sugama, “Velocity–space structures of distribution function in toroidal ion temperature gradient turbulence,” Nucl. Fusion 46(1), 24 (2005).   
21A. G. Peeters, Y. Camenen, F. J. Casson, W. A. Hornsby, A. P. Snodin, D. Strintzi, and G. Szepesi, “The nonlinear gyro-kinetic flux tube code GKW,” Comput. Phys. Commun. 180(12), 2650–2672 (2009).   
22K. Obrejan, K. Imadera, J. Li, and Y. Kishimoto, “Development of a new zonal flow equation solver by diagonalisation and its application in non-circular cross-section tokamak plasmas,” Comput. Phys. Commun. 216, 8–17 (2017).   
23M. Kotschenreuther, G. Rewoldt, and W. M. Tang, “Comparison of initial value and eigenvalue codes for kinetic toroidal plasma instabilities,” Comput. Phys. Commun. 88(2), 128–140 (1995).   
24M. Barnes, F. I. Parra, and M. Landreman, “stella: An operator-split, implicit– explicit df-gyrokinetic code for general magnetic field configurations,” J. Comput. Phys. 391, 365–380 (2019).   
25V. Grandgirard, M. Brunetti, P. Bertrand, N. Besse, X. Garbet, P. Ghendrih, G. Manfredi, Y. Sarazin, O. Sauter, E. Sonnendrucker, J. Vaclavik, and L. Villard,€ “A drift-kinetic semi-Lagrangian 4D code for ion turbulence simulation,” J. Comput. Phys. 217(2), 395–423 (2006).   
26M. Salewski, D. A. Spong, P. Aleynikov, R. Bilato, B. N. Breizman, S. Briguglio, H. Cai, L. Chen, W. Chen, V. N. Duarte, R. J. Dumont, M. V. Falessi, M. Fitzgerald, E. D. Fredrickson, M. García-Munoz, N. N.\~ Gorelenkov, T. Hayward-Schneider, W. W. Heidbrink, M. J. Hole, Y. Kazakov, V. G. Kiptily, A. K€onies, T. Kurki-Suonio, P. Lauber, S. A. Lazerson, Z. Lin, A. Mishchenko, D. Moseev, C. M. Muscatello, M. Nocente, M. Podesta, A. Polevoi, M. Schneider, S. E. Sharapov, A. Snicker, Y. Todo, Z. Qiu, G. Vlad, X. Wang, D. Zarzoso, M. A. Van Zeeland, F. Zonca, and S. D. Pinches, “Energetic particle physics: Chapter 7 of the special issue: On the path to tokamak burning plasma operation,” Nucl. Fusion 65(4), 043002 (2025).   
27L. Chen and F. Zonca, “Physics of Alfvén waves and energetic particles in burning plasmas,” Rev. Mod. Phys. 88, 015008 (2016).   
28E. M. Bass and R. E. Waltz, “Gyrokinetic simulations of mesoscale energetic particle-driven Alfvénic turbulent transport embedded in microturbulence,” Phys. Plasmas 17(11), 112319 (2010).   
29P. Liu, X. Wei, Z. Lin, G. Brochard, G. J. Choi, W. W. Heidbrink, J. H. Nicolau, and G. R. McKee, “Regulation of Alfvén eigenmodes by microturbulence in fusion plasmas,” Phys. Rev. Lett. 128, 185001 (2022).   
30G. Brochard, C. Liu, X. Wei, W. Heidbrink, Z. Lin, N. Gorelenkov, C. Chrystal, X. Du, J. Bao, A. R. Polevoi, M. Schneider, S. H. Kim, S. D. Pinches, P. Liu, J. H. Nicolau, and H. Lutjens, € “Saturation of fishbone instability by self-generated zonal flows in tokamak plasmas,” Phys. Rev. Lett. 132, 075101 (2024).   
31F. Zonca, L. Chen, S. Briguglio, G. Fogaccia, G. Vlad, and X. Wang, “Nonlinear dynamics of phase space zonal structures and energetic particle physics in fusion plasmas,” New J. Phys. 17(1), 013052 (2015).   
32W. Zhang, Z. Lin, and L. Chen, “Transport of energetic particles by microturbulence in magnetized plasmas,” Phys. Rev. Lett. 101, 095001 (2008).   
33L. Chen, Z. Qiu, and F. Zonca, “On nonlinear scattering of drift wave by toroidal Alfvén eigenmode in tokamak plasmas,” Nucl. Fusion 63(10), 106016 (2023).   
34Y.-S. Na, T. S. Hahm, P. H. Diamond, A. Di Siena, J. Garcia, and Z. Lin, “How fast ions mitigate turbulence and enhance confinement in tokamak fusion plasmas,” Nat. Rev. Phys. 7(4), 190–202 (2025).   
35A. J. Brizard and T. S. Hahm, “Foundations of nonlinear gyrokinetic theory,” Rev. Mod. Phys. 79, 421–468 (2007).   
36Z. Lin and L. Chen, “A fluid–kinetic hybrid electron model for electromagnetic simulations,” Phys. Plasmas 8(5), 1447–1450 (2001).   
37I. Holod, W. L. Zhang, Y. Xiao, and Z. Lin, “Electromagnetic formulation of global gyrokinetic particle simulation in toroidal geometry,” Phys. Plasmas 16(12), 122307 (2009).   
38W. Deng, Z. Lin, and I. Holod, “Gyrokinetic simulation model for kinetic magnetohydrodynamic processes in magnetized plasmas,” Nucl. Fusion 52(2), 023005 (2012).

39J. Bao, D. Liu, and Z. Lin, “A conservative scheme of drift kinetic electrons for gyrokinetic simulation of kinetic-MHD processes in toroidal plasmas,” Phys. Plasmas 24(10), 102516 (2017).   
40G. Dong, J. Bao, A. Bhattacharjee, A. Brizard, Z. Lin, and P. Porazik, “Gyrokinetic particle simulations of the effects of compressional magnetic perturbations on drift-alfvenic instabilities in tokamaks,” Phys. Plasmas 24(8), 081205 (2017).   
41Z. Lin, S. Ethier, T. S. Hahm, and W. M. Tang, “Size scaling of turbulent transport in magnetically confined plasmas,” Phys. Rev. Lett. 88, 195004 (2002).   
42S. Ethier, W. M. Tang, and Z. Lin, “Gyrokinetic particle-in-cell simulations of plasma microturbulence on advanced computing platforms,” J. Phys.: Conf. Ser. 16(1), 1 (2005).   
43W. Zhang, W. Joubert, P. Wang, B. Wang, W. Tang, M. Niemerg, L. Shi, S. Taimourzadeh, J. Bao, and Z. Lin, “Heterogeneous programming and optimization of gyrokinetic toroidal code using directives,” in Accelerator Programming Using Directives, edited by S. Chandrasekaran, G. Juckeland, and S. Wienke (Springer International Publishing, Cham, 2019), pp. 3–21.   
44Z. Wang, Z. Lin, I. Holod, W. W. Heidbrink, B. Tobias, M. Van Zeeland, and M. E. Austin, “Radial localization of toroidicity-induced Alfvén eigenmodes,” Phys. Rev. Lett. 111, 145003 (2013).   
45S. Taimourzadeh, E. M. Bass, Y. Chen, C. Collins, N. N. Gorelenkov, A. K€onies, Z. X. Lu, D. A. Spong, Y. Todo, M. E. Austin, J. Bao, A. Biancalani, M. Borchardt, A. Bottino, W. W. Heidbrink, R. Kleiber, Z. Lin, A. Mishchenko, L. Shi, J. Varela, R. E. Waltz, G. Yu, W. L. Zhang, and Y. Zhu, “Verification and validation of integrated simulation of energetic particles in fusion plasmas,” Nucl. Fusion 59(6), 066006 (2019).   
46G. Brochard, J. Bao, C. Liu, N. Gorelenkov, G. Choi, G. Dong, P. Liu, J. McClenaghan, J. H. Nicolau, F. Wang, W. H. Wang, X. Wei, W. L. Zhang, W. Heidbrink, J. P. Graves, Z. Lin, and H. Lutjens, € “Verification and validation of linear gyrokinetic and kinetic-MHD simulations for internal kink instability in DIII-D tokamak,” Nucl. Fusion 62(3), 036021 (2022).   
47C. Nuhrenberg, R. Kleiber, A. Mishchenko, A. K € €onies, M. Borchardt, and R. Hatzky, “Gyrokinetic simulations of magnetohydrodynamic modes in stellarator plasmas,” J. Plasma Phys. 91(4), E93 (2025).   
48A. Mishchenko, A. Bottino, A. Biancalani, R. Hatzky, T. Hayward-Schneider, N. Ohana, E. Lanti, S. Brunner, L. Villard, M. Borchardt, R. Kleiber, and A. K€onies, “Pullback scheme implementation in ORB5,” Comput. Phys. Commun. 238, 194–202 (2019).   
49E. A. Startsev, W. Wang, M.-G. Yoo, J. Chen, and S. Ethier, “Verification of electromagnetic simulation capabilities in global gyrokinetic particle-in-cell code GTS,” Phys. Plasmas 31(11), 113902–113911 (2024).   
50T. Jitsuk, M. J. Pueschel, P. W. Terry, and A. Di Siena, “Turbulent multiscale interactions between tearing modes, trapped-electron modes, and zonal flows,” Phys. Rev. Lett. 136, 015101 (2026).   
51Z. Lin, E. Bass, G. Brochard, Y. Ghai, N. Gorelenkov, M. Idouakass, C. Liu, P. Liu, M. Podesta, D. Spong, X. Wei, W. Heidbrink, G. McKee, R. E. Waltz, J. Bao, B. Cornille, V. N. Duarte, R. Falgout, M. Gorelenkova, T. Hayward-Schneider, S. H. Kim, W. Joubert, S. Klasky, I. Lyngaas, K. Mehta, J. H. Nicolau, S. D. Pinches, A. R. Polevoi, M. Schneider, W. Tang, P. Wang, and S. Williams, “Prediction of energetic particle confinement in ITER operation scenarios,” in Proceedings of the 29th International Conference on Plasma Physics and Controlled Nuclear Fusion Research (International Atomic Energy Agency, London, 2023).   
52J. Bao, W. L. Zhang, D. Li, and Z. Lin, “Effects of plasma diamagnetic drift on Alfvén continua and discrete eigenmodes in tokamaks,” J. Fusion Energy 39, 382–389 (2020).   
53S. C. Jardin, “A triangular finite element with first-derivative continuity applied to fusion MHD applications,” J. Comput. Phys. 200(1), 133–152 (2004).   
54N. N. Gorelenkov, C. Z. Cheng, and G. Y. Fu, “Fast particle finite orbit width and Larmor radius effects on low-n toroidicity induced Alfvén eigenmode excitation,” Phys. Plasmas 6(7), 2802–2807 (1999).   
55H. Lutjens and J.-F. Luciani, € “The XTOR code for nonlinear 3D simulations of MHD instabilities in tokamak plasmas,” J. Comput. Phys. 227(14), 6944– 6966 (2008).   
56P. Liu, X. Wei, Z. Lin, W. W. Heidbrink, G. Brochard, G. J. Choi, J. H. Nicolau, and W. Zhang, “Cross-scale interaction between microturbulence

and meso-scale reversed shear Alfvén eigenmodes in DIII-D plasmas,” Nucl. Fusion 64(7), 076007 (2024).   
57T. Singh, T. Rafiq, E. Schuster, Z. Lin, and A. Kuley, “Global gyrokinetic simulations of kinetic ballooning mode in NSTX-U plasmas,” Nucl. Fusion 65(10), 106039 (2025).   
58G. Brochard, C. Liu, X. Wei, W. Heidbrink, Z. Lin, M. V. Falessi, F. Zonca, Z. Qiu, N. Gorelenkov, C. Chrystal, X. Du, J. Bao, A. R. Polevoi, M. Schneider, S. H. Kim, S. D. Pinches, P. Liu, J. H. Nicolau, H. Lutjens, and the ISEP Group, € “Saturation of fishbone instability through zonal flows driven by energetic particle transport in tokamak plasmas,” Nucl. Fusion 65(1), 016052 (2024).   
59N. Fil, S. E. Sharapov, M. Fitzgerald, G. J. Choi, Z. Lin, R. A. Tinguely, H. J. C. Oliver, K. G. McClements, P. G. Puglia, R. J. Dumont, M. Porkolab, J. Mailloux, E. Joffrin, and JET Contributors, “Interpretation of electromagnetic modes in the sub-TAE frequency range in JET plasmas with elevated monotonic q-profiles,” Phys. Plasmas 28(10), 102511 (2021).   
60Y. Ma, B. Zhang, J. Bao, Z. Lin, W. Zhang, H. Cai, and D. Li, “Electrostatic turbulence in east plasmas with internal transport barrier,” Nucl. Fusion 63(5), 056014 (2023).   
61X. Wei, J. H. Nicolau, G. Choi, Z. Lin, S.-M. Yang, S. Kim, W. Lee, C. Zhao, T. Cote, J. Park, and D. Orlov, “Gyrokinetic simulations of the effects of magnetic islands on microturbulence in KSTAR,” Nucl. Fusion 65(2), 026026 (2025).   
62J. Li, Z. Lin, J. Cheng, Z. X. Wu, J. Xu, Y. He, Z. H. Huang, A. S. Liang, T. F. Sun, J. Q. Dong, Z. B. Shi, W. Zhong, M. Xu, and HL-2A Team, “Effects of resonant magnetic perturbations on turbulence and flows in the edge of HL-2A plasmas,” Phys. Plasmas 31(4), 042502 (2024).   
63H. H. Wong, H. Huang, P. Liu, Y. Yu, X. Wei, G. Brochard, N. Fil, Z. Lin, M. Podesta, P. J. Bonofiglo, K. G. McClements, C. A. Michael, N. A. Crocker, L. Garzotti, and T. A. Carter, “Linear gyrokinetic simulations of toroidal Alfvén eigenmodes in the Mega-Amp spherical tokamak,” Phys. Plasmas 31(11), 112508 (2024).   
64T. Singh, K. Shah, D. Sharma, J. Ghosh, K. A. Jadeja, R. L. Tanna, M. B. Chowdhuri, Z. Lin, A. Sen, S. Sharma, and A. Kuley, “Gyrokinetic simulations of electrostatic microturbulence in ADITYA-U tokamak with argon impurity,” Nucl. Fusion 64(8), 086038 (2024).   
65H. Huang, N. Gorelenkov, X. Wei, Z. Lin, V. Duarte, S. Kaye, and M. Romanelli, “Verification of global gyrokinetic simulation of low frequency mode excited by thermal plasma in spherical tokamak,” Nucl. Fusion 66, 036050 (2026).   
66J. H. Nicolau, X. Wei, P. Liu, G. Choi, and Z. Lin, “Trapped electron mode in a quasi-isodynamic stellarator,” Nucl. Fusion 65(8), 086049 (2025).   
67H. Y. Wang, I. Holod, Z. Lin, J. Bao, J. Y. Fu, P. F. Liu, J. H. Nicolau, D. Spong, and Y. Xiao, “Global gyrokinetic particle simulations of microturbulence in W7-X and LHD stellarators,” Phys. Plasmas 27(8), 082305 (2020).   
68T. Singh, J. H. Nicolau, Z. Lin, S. Sharma, A. Sen, and A. Kuley, “Global gyrokinetic simulations of electrostatic microturbulent transport using kinetic electrons in LHD stellarator,” Nucl. Fusion 62(12), 126006 (2022).   
69W. H. Wang, X. S. Wei, Z. Lin, C. Lau, S. Dettrick, and T. Tajima, “A gyrokinetic simulation model for 2d equilibrium potential in the scrape-off layer of a field-reversed configuration,” Phys. Plasmas 31(7), 072507 (2024).   
70L. Chen, Z. Lin, R. B. White, and F. Zonca, “Non-linear zonal dynamics of drift and drift-Alfven turbulence in tokamak plasmas,” Nucl. Fusion 41(6), 747 (2001).   
71Z. Lin, Y. Nishimura, Y. Xiao, I. Holod, W. L. Zhang, and L. Chen, “Global gyrokinetic particle simulations with kinetic electrons,” Plasma Phys. Controlled Fusion 49(12B), B163–B172 (2007).   
72G. J. Choi, P. Liu, X. S. Wei, J. H. Nicolau, G. Dong, W. L. Zhang, Z. Lin, W. W. Heidbrink, and T. S. Hahm, “Gyrokinetic simulation of low-frequency Alfvénic modes in DIII-D tokamak,” Nucl. Fusion 61(6), 066007 (2021).   
73D. Kennedy, C. M. Roach, M. Giacomin, P. G. Ivanov, T. Adkins, F. Sheffield, T. G€orler, A. Bokshi, D. Dickinson, H. G. Dudding, and B. S. Patel, “On the importance of parallel magnetic-field fluctuations for electromagnetic instabilities in step,” Nucl. Fusion 64(8), 086049 (2024).   
74F. Sheffield, T. G€orler, F. Wilms, G. Merlo, and F. Jenko, “Implementation of a long-wavelength model for parallel magnetic fluctuations in the global gene code,” Plasma Phys. Controlled Fusion 67(1), 015028 (2024).   
75P.-Y. Li, D. R. Hatch, J. F. Parisi, M. Lampert, E. A. Belli, M. Kotschenreuther, and S. M. Mahajan, “Importance of d B on ETG stability, turbulence, and jjtransport in NSTX,” Nucl. Fusion 65(10), 106040 (2025).

76G. Dong, X. Wei, J. Bao, G. Brochard, Z. Lin, and W. Tang, “Deep learning based surrogate models for first-principles global simulations of fusion plasmas,” Nucl. Fusion 61(12), 126061 (2021).   
77A. Brizard, “Nonlinear gyrofluid description of turbulent magnetized plasmas,” Phys. Fluids B 4(5), 1213–1228 (1992).   
78T. E. Evans, R. A. Moyer, J. G. Watkins, T. H. Osborne, P. R. Thomas, M. Becoulet, J. A. Boedo, E. J. Doyle, M. E. Fenstermacher, K. H. Finken, R. J. Groebner, M. Groth, J. H. Harris, G. L. Jackson, R. J. La Haye, C. J. Lasnier, S. Masuzaki, N. Ohyabu, D. G. Pretty, H. Reimerdes, T. L. Rhodes, D. L. Rudakov, M. J. Schaffer, M. R. Wade, G. Wang, W. P. West, and L. Zeng, “Suppression of large edge localized modes with edge resonant magnetic fields in high confinement DIII-D plasmas,” Nucl. Fusion 45(7), 595 (2005).   
79R. B. White and M. S. Chance, “Hamiltonian guiding center drift orbit calculation for plasmas of arbitrary cross section,” Phys. Fluids 27(10), 2455–2467 (1984).   
80P. Helander, “Theory of plasma confinement in non-axisymmetric magnetic fields,” Rep. Prog. Phys. 77(8), 087001 (2014).   
81K. Fang and Z. Lin, “Global gyrokinetic simulation of microturbulence with kinetic electrons in the presence of magnetic island in tokamak,” Phys. Plasmas 26, 052510 (2019).   
82Z. Lin, W. M. Tang, and W. W. Lee, “Gyrokinetic particle simulation of neoclassical transport,” Phys. Plasmas 2(8), 2975–2988 (1995).   
83Y. Chen, W. Zhang, J. Bao, Z. Lin, C. Dong, J. Cao, and D. Li, “Verification of energetic-particle-induced geodesic acoustic mode in gyrokinetic particle simulations,” Chin. Phys. Lett. 37(9), 095201 (2020).   
84J. D. Gaffey, “Energetic ion distribution resulting from neutral beam injection in tokamaks,” J. Plasma Phys. 16(2), 149–169 (1976).   
85Z. Lin and W. W. Lee, “Method for solving the gyrokinetic Poisson equation in general geometry,” Phys. Rev. E 52, 5646–5652 (1995).   
86P. Porazik and Z. Lin, “Gyrokinetic simulation of magnetic compressional modes in general geometry,” Commun. Comput. Phys. 10(4), 899–911 (2011).   
87A. J. Brizard, “Variational principle for the parallel-symplectic representation of electromagnetic gyrokinetic theory,” Phys. Plasmas 24, 081201 (2017).   
88T. G€orler, X. Lapillonne, S. Brunner, T. Dannert, F. Jenko, F. Merz, and D. Told, “The global version of the gyrokinetic turbulence code gene,” J. Comput. Phys. 230(18), 7053–7071 (2011).   
89I. Manuilskiy and W. W. Lee, “The split-weight particle simulation scheme for plasmas,” Phys. Plasmas 7(5), 1381–1385 (2000).   
90Y. Ma, P. Liu, J. Bao, Z. Lin, and H. Cai, “Electromagnetic turbulence in east plasmas with internal transport barrier,” Nucl. Fusion 66, 036007 (2026).   
91A. Mishchenko, A. K€onies, R. Kleiber, and M. Cole, “Pullback transformation in gyrokinetic electromagnetic simulations,” Phys. Plasmas 21(9), 092110 (2014).

92L. Ye and Y. Chen, “Re-splitting df method for electro-magnetic gyrokinetic particle-in-cell (PIC) simulation of tokamak plasmas,” Comput. Phys. Commun. 250, 107050 (2020).   
93G. Dong, J. Bao, A. Bhattacharjee, and Z. Lin, “Nonlinear saturation of kinetic ballooning modes by zonal fields in toroidal plasmas,” Phys. Plasmas 26, 010701 (2019).   
94G. F. Chew, M. L. Goldberger, and F. E. Low, “The Boltzmann equation and the one-fluid hydromagnetic equations in the absence of particle collisions,” Proc. R. Soc. London, Ser. A 236(1204), 112–118 (1956).   
95E. Frieman, R. Davidson, and B. Langdon, “Higher-order corrections to the Chew-Goldberger-Low theory,” Phys. Fluids 9(8), 1475–1482 (1966).   
96R. M. Kulsrud, “MHD description of plasma: Handbook of plasma physics,” Technical report (Plasma Physics Laboratory, Princeton University, NJ, 1980).   
97W. W. Lee and H. Qin, “Alfvén waves in gyrokinetic plasmas,” Phys. Plasmas 10(8), 3196–3203 (2003).   
98W. W. Lee, “Magnetohydrodynamics for collisionless plasmas from the gyrokinetic perspective,” Phys. Plasmas 23(7), 070705 (2016).   
99G. Y. Fu and H. L. Berk, “Effects of pressure gradient on existence of Alfvén cascade modes in reversed shear tokamak plasmas,” Phys. Plasmas 13(5), 052502 (2006).   
100H. L. Berk and R. R. Dominguez, “Variational method for electromagnetic waves in a magneto-plasma,” J. Plasma Phys. 18(1), 31–48 (1977).   
101W. M. Tang, J. W. Connor, and R. J. Hastie, “Kinetic-ballooning-mode theory in general geometry,” Nucl. Fusion 20(11), 1439–1453 (1980).   
102G. Rewoldt, Z. Lin, and Y. Idomura, “Linear comparison of gyrokinetic codes with trapped electrons,” Comput. Phys. Commun. 177(10), 775–780 (2007).   
103See https://github.com/bendudson/pytokamak/blob/master/tokamak/formats/ geqdsk.py for “Ben Dudson/Pytokamak.”   
104P. Virtanen, R. Gommers, T. E. Oliphant, M. Haberland, T. Reddy, D. Cournapeau, E. Burovski, P. Peterson, W. Weckesser, J. Bright, S. J. van der Walt, M. Brett, J. Wilson, K. J. Millman, N. Mayorov, A. R. J. Nelson, E. Jones, R. Kern, E. Larson, C. J. Carey, \_I. Polat, Y. Feng, E. W. Moore, J. VanderPlas, D. Laxalde, J. Perktold, R. Cimrman, I. Henriksen, E. A. Quintero, C. R. Harris, A. M. Archibald, A. H. Ribeiro, F. Pedregosa, P. van Mulbregt, and SciPy 1.0 Contributors, “SciPy 1.0: Fundamental algorithms for scientific computing in Python,” Nat. Methods 17, 261–272 (2020).   
105K. Wang, S. Sun, W. Zhang, Z. Lin, X. Wei, P. Liu, H. Feng, X. Wang, and D. Li, “Verification of gyrokinetic particle simulations of neoclassical tearing modes in fusion plasmas,” Plasma Phys. Controlled Fusion 65(10), 105005 (2023).   
106R. B. White, Theory of Toroidally Confined Plasmas, 3rd ed. (Imperial College Press, 2013).