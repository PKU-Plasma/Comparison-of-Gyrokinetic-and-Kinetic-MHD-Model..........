PAPER

# Verification of gyrokinetic particle simulations of neoclassical tearing modes in fusion plasmas

To cite this article: Kaijie Wang  2023  65 105005

View the article online for updates and enhancements.

# You may also like

Temperature Gradient, Toroidal and Ion-FLR Effects on Drift-Tearing Modes Hao Shi, , Wenlu Zhang et al.

Kinetic calculation of the polarizationcurrent in the presence of a neoclassical tearing mode E. Poli, A. Bergmann, A.G. Peeters et al.

Simulation studies of the radiation-driventearing mode in tokamaks Hai-Wen Xu, Hao-Wei Zhang, Yuan-Hong Song et al.

# Verification of gyrokinetic particle simulations of neoclassical tearing modes in fusion plasmas

Kaijie Wang1,9, Shuying Sun1,2,3,9 , Wenlu Zhang4 ,5,6,∗, Zhihong Lin2,∗, Xishuo Wei , Pengfei Liu2, Hongying Feng4,5,6,7, Xiaogang Wang8 and Ding Li4,5,6

1 Fusion Simulation Center, Peking University, Beijing 100871, People’s Republic of China   
2 Department of Physics and Astronomy, University of California, Irvine, CA 92697, United States of America   
3 China Academy of Aerospace Science and Technology Innovation, Beijing 100176, People’s Republic of China   
4 Beijing National Laboratory for Condensed Matter Physics and CAS Key Laboratory of Soft Matter Physics, Institute of Physics, Chinese Academy of Sciences, Beijing 100190, People’s Republic of China   
5 University of Chinese Academy of Sciences, Beijing 100049, People’s Republic of China   
6 Department of Modern Physics, University of Science and Technology of China, Hefei, Anhui 230026, People’s Republic of China   
7 College of Mechanical and Power Engineering, China Three Gorges University, Yichang, Hubei 443002, People’s Republic of China   
8 Laboratory for Space Environment and Physics Sciences, Harbin Institute of Technology, Harbin 150001, People’s Republic of China

E-mail: wzhang@iphy.ac.cn and zhihongl@uci.edu

Received 10 March 2023, revised 6 July 2023

Accepted for publication 28 July 2023

Published 29 August 2023

![](images/f8282337c8d49c3b385d2844d424c2dc0881adab5930476ff5b11d27390def42.jpg)  
CrossMark

# Abstract

The ability to simulate neoclassical tearing modes (NTMs) in the gyrokinetic toroidal code (GTC) has been developed and verified, in which ions are treated with a gyrokinetic model and electrons are treated as a resistive fluid. The simulation results demonstrate that the neoclassical bootstrap current effect can destabilize an otherwise stable classical tearing mode. In the cylindrical geometry, GTC simulations in the magnetohydrodynamic limit show quantitative agreement with the modified Rutherford theory, both in terms of the scaling law in the small island limit and in terms of the saturation level and pressure flattening effect in the large island limit. The toroidal effects are slightly destabilizing for the NTM, while the kinetic effects of thermal ions are stabilizing for the NTM and increase its excitation threshold.

Keywords: neoclassical tearing modes (NTM), gyrokinetic simulation, ion kinetic effects

(Some figures may appear in colour only in the online journal)

# 1. Introduction

In tokamak experiments, current-driven tearing mode (TM) due to finite resistivity can tear the magnetic surface and form islands around a rational flux surface. This TM instability is

determined by the classical tearing stability index ∆′ [1, 2]. However, the pressure profile can be flattened inside the island. As a result, the bootstrap current inside the island vanishes, leading to further growth of the island [3, 4]. This instability is called the neoclassical TM (NTM). NTM islands can limit achievable normalized plasma pressure, degrade plasma confinement and damp plasma rotation. Most importantly, NTMs are considered the most likely instabilities leading to disruption in many tokamak experiments [5, 6]. Thus, gaining a comprehensive understanding of NTM physics remains an important objective for tokamak research [7].

NTMs have been studied in fusion plasmas for several decades. The modified Rutherford equation (MRE) [2, 8, 9] including the perturbed bootstrap current term is a theory most commonly used to describe the behavior of the NTMs. This equation predicts that a magnetic island of finite width is needed to excite an NTM and that the magnetic island can naturally saturate at a certain width. Some NTM simulations have been performed in the magnetichydrodynamic (MHD) framework, including simulations using TM8 [10], XTOR [11], NIMROD [12] and MDC [13], which agree well with the theoretical prediction. These MHD codes incorporate the effect of the bootstrap current by means of an additional pressure diffusion equation. However, the kinetic effects of thermal ions can be significant for the evolution of NTM islands. On one hand, the bootstrap current intrinsically comes from the kinetic effects. On the other hand, the finite orbit width may reduce the bootstrap current drive by partially maintaining the pressure gradient across a small island. Thus, the simplified models in these MHD codes limit their accuracy and reliability, which calls for first-principle gyrokinetic simulations.

Furthermore, in high-temperature tokamak discharges, energetic particles from auxiliary heating and fusion products could be significant components of plasma pressures and influence the dynamics of NTM islands. Several experiments [14– 16] have demonstrated that magnetic islands can impact the transport of fast ions, which could affect plasma heating and heat loading on the first wall. The destabilization or stabilization of an NTM by the redistribution of fast ions has also been reported [17]. Despite the progress made to several aforementioned MHD codes to incorporate the kinetic effects of energetic particles and reproduce experimental observations [18], the interaction between fast particles and NTM islands has not been well understood. Therefore, a self-consistent study of the interaction between NTMs and energetic particles also requires gyrokinetic simulations.

For the above reasons, we have further developed the gyrokinetic toroidal code (GTC) [19] for first-principle simulations of NTMs. GTC has been extensively applied to study neoclassical and turbulent transport [20, 21], energetic particles [22] and Alfven eigenmodes [23–25]. In previous work, the implementation of equilibrium current [26] enables simulations of current-driven instabilities in the toroidal geometry with kinetic effects, including the kink modes [27, 28], resistive TMs [29], collisionless TMs [30] and drift TMs [31].

As the first step attempting to simulate the NTM via a first-principle approach, we will not attempt to cover all neoclassical effects in this study, but instead focus on the most important one, i.e. the bootstrap current effect with finite parallel thermal diffusivity. To capture this effect, we have extended the GTC formulations [26, 32] to simulate NTMs in fusion plasmas by adding the bootstrap current effect in Ohm’s law via standard neoclassical model and an additional pressure evolution equation based on a diffusion model. This NTM simulation model is first verified in cylindrical geometry simulations in the MHD limit. Our results demonstrate that, the neoclassical bootstrap current effect can destabilize an otherwise stable classical TM. Simulations in the small island limit show a linear increase in the NTM growth rate with poloidal beta, in quantitative agreement with the modified Rutherford theory. Nonlinear simulations of the NTM evolution also show good agreement with the MRE in terms of saturation level and maximum growth. We have also performed simulations in a toroidal geometry and found that toroidal geometry can have a destabilizing effect on NTMs. Gyrokinetic simulations in the toroidal geometry show that the kinetic effects of thermal ions can significantly reduce the NTM growth rate for the small island width, despite the destabilizing effect of the toroidicity. These findings suggest that the kinetic effects of thermal ions play a vital role in determining the threshold for the NTM excitation [9, 33, 34].

This paper is organized as follows. In section 2, the NTM simulation model is formulated. We first derive our NTM simulation model with gyrokinetic ions and fluid electrons and then simplify it to a reduced MHD description. In section 3, the NTM simulations in the MHD limit are described and verified against the MRE. The toroidal effects and thermal ion kinetic effects on the NTM stability are discussed in sections 4 and 5, respectively. Finally, the summary and conclusions are presented in section 6.

# 2. Gyrokinetic model for NTM simulation

Prior research [26, 29, 31, 35] has established a gyrokinetic model suitable for classical TMs. This model treats ions with gyrokinetics, while electrons are modeled as a massless fluid. For the present work on NTM simulations, we have extended this model by incorporating the bootstrap current effect into Ohm’s law and using an additional pressure transport equation. By combining this with Ampere’s law and the Poisson equation, we have established a comprehensive electromagnetic system that is well-suited for NTM simulations.

# 2.1. Gyrokinetic model for ions

We begin with the collisionless gyrokinetic equations with an inhomogeneous magnetic field [36]:

$$
\frac {\mathrm{d}}{\mathrm{d} t} f _ {\alpha} (\boldsymbol {R}, \mu , v _ {\parallel}, t) = \left(\frac {\partial}{\partial t} + \dot {\boldsymbol {R}} \cdot \nabla + \dot {v} _ {\parallel} \frac {\partial}{\partial v _ {\parallel}}\right) f _ {\alpha} = 0, \tag {1}
$$

$$
\dot {\boldsymbol {R}} = v _ {\parallel} \boldsymbol {b} _ {0} + v _ {\parallel} \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {\parallel} ^ {*}} + \nu_ {E} + \nu_ {g} + \nu_ {c}, \tag {2}
$$

$$
\dot {v} _ {\parallel} = - \frac {1}{m _ {\alpha}} \frac {\boldsymbol {B} ^ {*}}{B _ {\parallel} ^ {*}} \cdot (\mu \nabla B _ {0} + q _ {\alpha} \nabla \phi) - \frac {q _ {\alpha}}{m _ {\alpha} c} \frac {\partial A _ {\parallel}}{\partial t}, \tag {3}
$$

where

$$
\boldsymbol {B} ^ {*} = \boldsymbol {B} _ {0} + \frac {B _ {0} v _ {\parallel}}{\Omega_ {\alpha}} \nabla \times \boldsymbol {b} _ {0} + \delta \boldsymbol {B} _ {\perp}, B _ {\parallel} ^ {*} = B _ {0} + \frac {B _ {0} v _ {\parallel}}{\Omega_ {\alpha}} \boldsymbol {b} _ {0} \cdot \nabla \times \boldsymbol {b} _ {0}. \tag {4}
$$

The index α indicates different particle species (i for ions or e for electrons). $. f _ { \alpha }$ is the distribution function for species α. $R , \mu , \nu _ { \parallel } , m _ { \alpha } , q _ { \alpha }$ and $\Omega _ { \alpha } = q _ { \alpha } B _ { 0 } / m _ { \alpha } c$ are the particle guiding center, magnetic moment, parallel particle velocity, particle mass, particle charge, and cyclotron frequency, respectively. ${ \pmb b } _ { 0 } = { \pmb B } _ { 0 } / B _ { 0 }$ is the unit vector in the magnetic direction. The drift velocities include the electric drift velocity $\nu _ { E } ,$ , magnetic gradient drift velocity $\nu _ { g } .$ , and curvature drift velocity $\nu _ { c } .$ ,

$$
\boldsymbol {v} _ {\boldsymbol {E}} = c \boldsymbol {b} _ {0} \times \nabla \phi / B _ {\parallel} ^ {*},
$$

$$
\boldsymbol {v} _ {\mathbf {g}} = \mu \boldsymbol {b} _ {0} \times \nabla B _ {0} / (m _ {\alpha} \Omega_ {\alpha}),
$$

$$
\boldsymbol {v} _ {\boldsymbol {c}} = v _ {\parallel} ^ {2} \nabla \times \boldsymbol {b} _ {0} / \Omega_ {\alpha}.
$$

The force in the parallel direction includes the mirror force and the electric field force. The compressional component of the perturbed magnetic field is neglected in this work and will be included in future study. Assuming that there is no equilibrium electric field, ϕ and $A _ { \parallel }$ can be replaced by their perturbed parts $\delta \phi$ and $\delta A _ { | | } .$ , respectively, then $\delta \pmb { B } _ { \bot }$ can be written as $\delta \pmb { B } _ { \perp } = \nabla \times \delta A _ { \parallel } \pmb { b } _ { 0 }$ . We will use the magnetic flux coordinates $( \psi , \theta , \zeta )$ for convenient of toroidal geometry simulations, where ψ is the poloidal flux, θ and ζ are poloidal and toroidal angles, respectively. Using this coordinates, the equilibrium magnetic field can be represented in the covariant and contravariant form as

$$
\boldsymbol {B} _ {0} = \delta \nabla \psi + I \nabla \theta + g \nabla \zeta \tag {5}
$$

$$
= q \nabla \psi \times \nabla \theta - \nabla \psi \times \nabla \zeta . \tag {6}
$$

For noise suppression, we choose the δf method [37] in our model. Equation (1) can be rewritten for the perturbed ion distribution as follows:

$$
* 2 0 c \frac {\mathrm{d} w _ {\mathrm{i}}}{\mathrm{d} t} = (1 - w _ {\mathrm{i}}) \left[ - \left(v _ {\parallel} \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {\parallel} ^ {*}} + \nu_ {E}\right) \cdot \frac {\nabla f _ {0 \mathrm{i}}}{f _ {0 \mathrm{i}}} \right.
$$

$$
\left. + \left(\mu \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {| |} ^ {*}} \cdot \nabla B _ {0} + q _ {\mathrm{i}} \frac {\boldsymbol {B} ^ {*}}{B _ {| |} ^ {*}} \cdot \nabla \delta \phi + \frac {q _ {\mathrm{i}}}{c} \frac {\partial \delta A _ {| |}}{\partial t}\right) \frac {1}{m _ {\mathrm{i}}} \frac {1}{f _ {\mathrm{i}}} \frac {\partial f _ {0 \mathrm{i}}}{\partial v _ {| |}} \right] \tag {7}
$$

where ${ w _ { \mathrm { i } } \equiv \delta f _ { \mathrm { i } } / f _ { \mathrm { i } } }$ is the particle weight for ions and $f _ { \mathrm { 0 i } }$ is the equilibrium distribution function for ions. Equations $( 2 ) - ( 7 )$ form the gyrokinetic model for ions.

# 2.2. Fluid model for electrons

In order to properly account for electron behavior at the MHD scale, we integrate equations (1)–(3) for electrons in velocity space to obtain the fluid equations for an NTM in the MHD limit. In the electron fluid limit, we retain the adiabatic part of the perturbed electron distribution. Assuming no equilibrium electric field and an equilibrium distribution function f described by a shifted Maxwellian, we obtain the perturbed fluid continuity equation for electrons,

$$
\begin{array}{l} \frac {\partial \delta n _ {\mathrm{e}}}{\partial t} + \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}} \delta u _ {\parallel \mathrm{e}}}{B _ {\parallel} ^ {*}}\right) + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}}}{B _ {\parallel} ^ {*}}\right) \\ - n _ {0 \mathrm{e}} \left(\delta \boldsymbol {v} _ {* e} + \boldsymbol {v} _ {E}\right) \cdot \frac {\nabla B _ {0}}{B _ {\parallel} ^ {*}} + \delta \boldsymbol {B} _ {\perp} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}} u _ {\parallel 0 \mathrm{e}}}{B _ {\parallel} ^ {*}}\right) \\ + \frac {c \nabla \times \boldsymbol {B} _ {0}}{B _ {\parallel} ^ {* 2}} \cdot \left(- \frac {\nabla \delta p _ {\mathrm{e}}}{\mathrm{e}} + n _ {0 \mathrm{e}} \nabla \delta \phi\right) \\ + \left[ \delta \boldsymbol {B} _ {\perp} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}} \delta u _ {\parallel \mathrm{e}}}{B _ {\parallel} ^ {*}}\right) + B _ {0} \boldsymbol {v} _ {\boldsymbol {E}} \cdot \nabla \left(\frac {\delta n _ {\mathrm{e}}}{B _ {\parallel} ^ {*}}\right) \right. \\ \left. + c \frac {\delta n _ {\mathrm{e}}}{B _ {\parallel} ^ {* 2}} \boldsymbol {b} _ {0} \times \nabla B _ {0} \cdot \nabla \delta \phi + \frac {c \delta n _ {\mathrm{e}}}{B _ {\parallel} ^ {* 2}} \nabla \times \boldsymbol {B} _ {0} \cdot \nabla \delta \phi \right] _ {\mathrm{NL}} = 0. \tag {8} \\ \end{array}
$$

The parallel vector potential equation can be derived from electron parallel force balance,

$$
\frac {\partial \delta A _ {\parallel}}{\partial t} = - c \boldsymbol {b _ {0}} \cdot \nabla \delta \phi + \frac {c}{n _ {0 e} e} \boldsymbol {b _ {0}} \cdot \nabla \delta p _ {e} + \frac {c}{n _ {0 e} e} \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {\parallel} ^ {*}} \cdot \nabla p _ {e 0}
$$

$$
- \frac {\nu_ {\mathrm{ei}} m _ {\mathrm{e}} c}{n _ {0 \mathrm{e}} \mathrm{e} ^ {2}} \left(n _ {0 \mathrm{i}} q _ {\mathrm{i}} \delta u _ {\parallel \mathrm{i}} - n _ {0 \mathrm{e}} \mathrm{e} \delta u _ {\parallel \mathrm{e}}\right), \tag {9}
$$

where $n _ { \mathrm { 0 e } }$ and $\delta n _ { \mathrm { e } } .$ , are the equilibrium and perturbed electron density, respectively. $\delta u _ { \parallel \mathrm { i } }$ and $\delta u _ { \parallel \mathrm { e } }$ are the perturbed parallel fluid velocity of ion and electron, respectively. $\delta \nu _ { * e }$ is the perturbed diamagnetic drift velocity for the electrons,

$$
\delta \boldsymbol {v} _ {* e} = - \frac {c}{n _ {0 \mathrm{e}} \mathrm{e} B _ {\parallel} ^ {*}} \boldsymbol {b} _ {0} \times \nabla \left(\delta p _ {\perp \mathrm{e}} + \delta p _ {\parallel \mathrm{e}}\right),
$$

where $\delta p _ { \mathrm { \perp e } }$ and $\delta p _ { \| \mathrm { e } }$ are the perturbed electron pressure in the direction of perpendicular and parallel to equilibrium magnetic field, respectively. In equation (8), the first six terms are linear terms, and the fourth and sixth terms are geometry related. The terms with subscript ‘NL’ in equation (8) are nonlinear terms. When deriving equation (9), the electron inertial terms have been neglected and the collisional operators has been applied to the right-hand side of equation (1) with $\nu _ { \mathrm { e i } }$ the electron–ion collision frequency [29]. Thus the resistivity obeys the relation $\eta = \nu _ { \mathrm { e i } } m _ { \mathrm { e } } / \left( n _ { 0 \mathrm { e } } \mathrm { e } ^ { 2 } \right)$ .

The perturbed electron parallel velocity $\delta u _ { \parallel \mathrm { e } }$ is calculated using the Ampere’s law,

$$
\delta u _ {\parallel \mathrm{e}} = \frac {1}{n _ {0 \mathrm{e}} \mathrm{e}} \left(n _ {0 \mathrm{i}} q _ {\mathrm{i}} \delta u _ {\parallel \mathrm{i}} + \frac {c}{4 \pi} \nabla_ {\perp} ^ {2} \delta A _ {\parallel} + \delta j _ {\mathrm{bs}}\right), \tag {10}
$$

where the perturbed ion parallel velocity can be obtained from the ion perturbed distribution function,

$$
\delta u _ {\parallel \mathrm{i}} = \frac {1}{n _ {0 \mathrm{i}}} \int v _ {\parallel} \delta f _ {\mathrm{i}} d \boldsymbol {v}.
$$

Here we use equilibrium ion mass flow as the reference frame so the bootstrap current is carried by electrons. The $\delta u _ { \parallel \mathrm { e } }$ represents the resistive (Ohmic) current part of the electron fluid velocity. The last term in equation (10) represents the crucial neoclassical effects coming from the bootstrap current, which is implemented using the conventional formula [38],

$$
\delta j _ {\mathrm{bs}} = - 1. 4 6 \frac {\sqrt {\in}}{B _ {\theta}} \frac {\partial \delta p}{\partial r} \quad . \tag {11}
$$

Here, $B _ { \theta }$ is the poloidal magnetic field, $\in = r / R _ { 0 }$ is the local inverse aspect ratio, with r the local minor radius, $R _ { 0 }$ the major radius. Without this term, the model reduces to classical TM model, which has previously been implemented and verified in the GTC [29]. In our simulations, this term can be switched on and off to study the bootstrap current effect. To recover the pressure flattening effect inside the island, a pressure diffusion equation is included as follows:

$$
\begin{array}{l} \frac {\partial \delta p}{\partial t} = \chi_ {\parallel} \nabla_ {\parallel} ^ {2} \delta p + \chi_ {\parallel} \nabla_ {\parallel} \left(\frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}} \cdot \nabla p _ {0}\right) + \chi_ {\perp} \nabla_ {\perp} ^ {2} \delta p \\ + \chi_ {\parallel} \left[ \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}} \cdot \nabla \left(\nabla_ {\parallel} \delta p + \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}} \cdot \nabla \delta p + \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}} \cdot \nabla p _ {0}\right) \right. \\ \left. + \nabla_ {\parallel} \left(\frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}} \cdot \nabla \delta p\right) \right] _ {\mathrm{NL}}, \tag {12} \\ \end{array}
$$

where $\nabla _ { \parallel }$ and $\nabla _ { \perp }$ are the gradient operators defined along the equilibrium magnetic field, and $\chi _ { \perp }$ and $\chi _ { \parallel }$ are the perpendicular and parallel thermal diffusivity, respectively. Again the last four terms with subscript ‘NL’ are the nonlinear terms. Equations (11) and (12) constitute a rough model of the neoclassical bootstrap current effect, and are not self-consistently coupled with other equations. In principle, both electron and ion contributions to the perturbed bootstrap current can be included in equation (11), $\delta p = \delta p _ { \mathrm { i } } + \delta p _ { \mathrm { e } }$ . However, we neglect the ion contribution to the perturbed bootstrap current in the current simulations for verification with the MHD theory and the simulations of other MHD codes. A self-consistent calculation of the perturbed pressure has been implemented in GTC [39], which will be utilized in the future simulations. The self-consistent calculations of the perturbed bootstrap current [40] will be implemented in future study.

Poisson’s equation, which includes gyrokinetic ions and fluid electrons, takes the form

$$
\left(1 + \frac {\omega_ {\mathrm{pi}} ^ {2}}{\Omega_ {\mathrm{i}} ^ {2}}\right) \nabla_ {\perp} ^ {2} \delta \phi = 4 \pi \left(q _ {\mathrm{i}} \delta n _ {\mathrm{i}} - \mathrm{e} \delta n _ {\mathrm{e}}\right), \tag {13}
$$

where $\omega _ { \mathrm { p i } } = 4 \pi n _ { 0 \mathrm { i } } q _ { \mathrm { i } } ^ { 2 } / m _ { \mathrm { i } }$ is the ion plasma frequency, and $\delta n _ { \mathrm { i } }$ is the gyro-averaged perturbed ion gyrocenter density [41, 42],

$$
\delta n _ {\mathrm{i}} = \int \delta f _ {\mathrm{i}} d \boldsymbol {v}.
$$

Finally, equations (2)–(13) form a closed electromagnetic system for NTM simulations that includes the kinetic effects of ions.

# 2.3. Reduction to MHD limit

As the first step in verifying our NTM simulation model we show that our gyrokinetic model in the long-wavelength limit recovers the reduced MHD model. By integrating equation (7) in velocity space, we obtain the following continuity equation for ions:

$$
\begin{array}{l} \frac {\partial \delta n _ {i}}{\partial t} + \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {n _ {0 i} \delta u _ {\parallel i}}{B _ {\parallel} ^ {*}}\right) + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {n _ {0 i}}{B _ {\parallel} ^ {*}}\right) \\ + \delta \boldsymbol {B} _ {\perp} \cdot \nabla \left(\frac {n _ {0 i} u _ {\parallel 0 i}}{B _ {\parallel} ^ {*}}\right) + \frac {c \nabla \times \boldsymbol {b} _ {0}}{q _ {i}} \cdot \nabla \left(\frac {\delta p _ {i}}{B _ {\parallel} ^ {*}}\right) \\ + \frac {c \boldsymbol {b} _ {0} \times \nabla B _ {0}}{q _ {i}} \cdot \nabla \left(\frac {\delta p _ {i}}{B _ {\parallel} ^ {* 2}}\right) + \frac {c \nabla \times \boldsymbol {b} _ {0} \cdot \nabla B _ {0}}{q _ {i} B _ {\parallel} ^ {* 2}} \delta p _ {i} \\ + \frac {c \nabla \times \boldsymbol {b} _ {0}}{\boldsymbol {B} _ {\parallel} ^ {*}} \cdot n _ {0 i} \nabla \delta \phi + \delta \boldsymbol {B} _ {\perp} \cdot \nabla \left(\frac {n _ {0 i} \delta u _ {\parallel i}}{\boldsymbol {B} _ {\parallel} ^ {*}}\right) = 0. \tag {14} \\ \end{array}
$$

Next, we assume the ions and electrons have the same charge, $q _ { \mathrm { i } } = - q _ { \mathrm { e } } = { \bf e } ,$ , and the equilibrium quasineutrality is enforced, $n _ { \mathrm { 0 i } } = n _ { \mathrm { 0 e } } = n _ { 0 }$ . We also define the perturbed charge density, perturbed Ohmic current and the perturbed fluid pressure as $\delta \rho \equiv { \sf e } \left( \delta n _ { \mathrm { i } } - \delta n _ { \mathrm { e } } \right)$ , $\delta j _ { \parallel \mathrm { o h m } } \equiv n _ { 0 } { \bf e } \left( \delta u _ { \parallel \mathrm { i } } - \delta u _ { \parallel \mathrm { e } } \right)$ and $\delta p = \delta p _ { \mathrm { i } } + \delta p _ { \mathrm { e } }$ , respectively. Combining equations (8) and (14), we obtain

$$
\begin{array}{l} \frac {\partial \delta \rho}{\partial t} + B _ {0} \cdot \nabla \left(\frac {\delta j _ {\parallel \mathrm{ohm}}}{B _ {\parallel} ^ {*}}\right) + \delta \boldsymbol {B} _ {\perp} \cdot \nabla \left(\frac {j _ {\parallel \mathrm{ohm0}}}{B _ {\parallel} ^ {*}}\right) \\ + c \nabla \times \boldsymbol {b} _ {0} \cdot \nabla \left(\frac {\delta p}{B _ {\parallel} ^ {*}}\right) + c \boldsymbol {b} _ {0} \times \nabla B _ {0} \cdot \nabla \left(\frac {\delta p}{B _ {\parallel} ^ {* 2}}\right) \\ + \frac {c \nabla \times \boldsymbol {b} _ {0} \cdot \nabla B _ {0}}{B _ {\parallel} ^ {* 2}} \delta p + \left[ \delta \boldsymbol {B} _ {\perp} \cdot \nabla \left(\frac {\delta j _ {\parallel \mathrm{ohm}}}{B _ {\parallel} ^ {* 2}}\right) \right] _ {\mathrm{NL}} = 0. \tag {15} \\ \end{array}
$$

Again the last term with subscript ‘NL’ is the nonlinear term. We ignore the ion flow in the MHD limit, i.e. this model is performed in the plasma frame ignoring the flow shear effects. In the MHD limit, the parallel vector potential equation is simplified to

$$
\begin{array}{l} \frac {\partial \delta A _ {\parallel}}{\partial t} = - c \boldsymbol {b} _ {0} \cdot \nabla \delta \phi + \frac {c}{n _ {0} \mathrm{e}} \boldsymbol {b} _ {0} \cdot \nabla \delta p _ {\mathrm{e}} + \frac {c}{n _ {0} \mathrm{e}} \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {\parallel} ^ {*}} \cdot \nabla p _ {\mathrm{e} 0} \\ - c \eta \delta j _ {\parallel \mathrm{ohm}}. \tag {16} \\ \end{array}
$$

The Ampere’s law can be simplified as

$$
\delta j _ {\parallel \mathrm{ohm}} = - \frac {c}{4 \pi} \nabla_ {\perp} ^ {2} \delta A _ {\parallel} - \delta j _ {\mathrm{bs}}. \tag {17}
$$

The Poisson equation in the long-wavelength limit takes the following form,

$$
\frac {\omega_ {\mathrm{pi}} ^ {2}}{\Omega_ {\mathrm{i}} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi = - 4 \pi \delta \rho . \tag {18}
$$

Finally, equations (15)–(18) with (11) and (12) form a close system for MHD simulations of NTMs.

# 3. MHD simulations in a cylindrical geometry

# 3.1. Equilibrium settings

In tokamak discharges, the $m / n = ( 2 , 1 )$ and (3, 2) TMs are often the most dangerous macroscopic MHD instabilities, where m and n are the poloidal and toroidal harmonics, respectively. To validate the ability of GTC to simulate NTMs, we choose the HL-2A discharge #11727, which is heated by electron cyclotron resonance wave. As reported in [43], this discharge experiences successive sawtooth crashes starting from 740 ms, with $m / n = ( 1 , 1 )$ precursors coupling to small scale $m / n = ( 2 , 1 )$ modes. This produces a seed island for the NTM, which then nonlinearly saturates at a high level. The magnetic surface of the HL-2A is nearly circular, so we use this case to verify our model in a cylindrical geometry with a circular cross-section and with an imposed neoclassical bootstrap current defined by equation (11). Future studies will incorporate self-consistent neoclassical effects.

Figure 1 displays the equilibrium profiles of safety factor $q$ and the normalized pressure, obtained from EFIT reconstruction, for the selected HL-2A discharge. The basic parameters of this discharge include an on-axis toroidal magnetic field of $B _ { 0 } = 1 . 2 7 \ : \mathrm { T }$ , major radius $R _ { 0 } = 1 . 6 5 \mathrm { m }$ , minor radius $a = 0 . 4 \mathrm { m }$ , the position of the $q _ { \mathrm { s } } = 2$ surface at $r _ { \mathrm { s } } = 0 . 1 4 R _ { 0 }$ , and an on-axis electron density and temperature of $n _ { \mathrm { e } q } \left( 0 \right) =$ $1 . 1 \times 1 0 ^ { 1 9 } \mathrm { m } ^ { - 3 }$ and $T _ { \mathrm { e } , \mathrm { e } q } \left( 0 \right) = 0 . 9 \mathrm { k e V }$ , respectively, resulting an on-axis pressure ratio $\beta = 0 . 0 0 2 5$ and a local poloidal beta at $r _ { \mathrm { s } }$ of $\beta _ { \mathrm { p } } \equiv 8 \pi ^ { 2 } p / B _ { \mathrm { p s } } ^ { 2 } = 0 . 1 7 2$ . In the MHD simulations, the cold ions is employed, i.e. $T _ { \mathrm { i } , \mathrm e q } \to 0$ . The growth rates of TMs or NTMs is closely related to resistivity, and for high-temperature tokamak experiment, the resistivity η is typically less than $1 0 ^ { - 7 } \Omega \cdot \mathrm { m }$ . As for this equilibrium, the classical Spitzer resistivity is $\eta _ { \mathrm { S p } } \sim 3 \times 1 0 ^ { - 8 } \Omega \cdot \mathrm { m }$ . However, η is set to $9 \times 1 0 ^ { - 6 } \Omega$ · m in this work to reduce computational costs. Thermal diffusivity measurements for the current HL-2A discharge are not available. Theoretical calculations yield classical parallel thermal diffusivity $\chi _ { \parallel } = 5 . 0 \times$ $1 0 ^ { 9 } \mathrm { m } ^ { \dot { 2 } } \mathrm { s } ^ { - 1 }$ and neoclassical perpendicular thermal diffusivity $\chi _ { \perp } = 5 . 5 \times 1 0 ^ { - 2 } \mathrm { m } ^ { 2 } \mathrm { s } ^ { - 1 }$ . However, the perpendicular diffusivity measured in experiments is often dominated by turbulent transport, which is much higher than the neoclassical transport. Notably, recent high-temperature experiments conducted on JT-60U [44] and DIII-D [45] tokamaks have shown a reduction of 1–2 orders in perpendicular thermal diffusivity inside a magnetic island compared to the background plasma transport. As a result, a perpendicular thermal conductivity $\chi _ { \perp } \sim 1 \times 1 0 ^ { - 1 } \mathrm { m } ^ { 2 } \mathrm { s } ^ { - 1 }$ has been observed. While a large thermal diffusivity ratio of $\chi _ { \parallel } / \chi _ { \perp } > 1 0 ^ { 1 0 }$ may seem appropriate, it can lead to numerical issues during simulations. Consequently, we have opted for a more conservative ratio of $\chi _ { \parallel } / \chi _ { \perp } \leqslant 1 0 ^ { 8 }$ in our current study, which may not be consistent with the measurements of HL-2A but would be reasonable for Ohmically heated plasmas [46]. In future study, these transport coefficients will be self-consistently calculated in gyrokinetic simulations.

![](images/facefb6e2551566781d32fa1a7e4112a9686a491063829a2fef5c2990cbea618.jpg)

<details>
<summary>line</summary>

| r/a  | q    | p/p(0) |
| ---- | ---- | ------ |
| 0.0  | 0.9  | 1.0    |
| 0.2  | 1.0  | 0.8    |
| 0.4  | 1.3  | 0.6    |
| 0.6  | 1.8  | 0.4    |
| 0.8  | 2.5  | 0.2    |
| 1.0  | 4.2  | 0.0    |
</details>

Figure 1. Radial profiles of the equilibrium safety factor q and normalized pressure. Also shown is the $q = 2$ flux surface position.

According to eigenvalue analysis [31], the classical TM stability index for this equilibrium profile,

$$
r _ {\mathrm{s}} \Delta^ {\prime} \equiv \frac {1}{\delta \psi} \left. \frac {\partial \delta \psi}{\partial r} \right| _ {r _ {\mathrm{s} -}} ^ {r _ {\mathrm{s} +}} \approx - 0. 5 4. \tag {19}
$$

The effect of the second radial derivative of the current density at the resonant surface was also included for improving its accuracy [47]. The cylindrical geometry was employed to compute $\Delta ^ { \prime } ,$ so the toroidicity effect was neglected in view of the large aspect ratio of the equilibrium under study [48]. The negative value of $\Delta ^ { \prime }$ indicates the intrinsically stable nature of the classical (2, 1) TM for this equilibrium, resulting in a theoretical growth rate of $\tau _ { \mathrm { R } } \mathrm { d } { } \ln \boldsymbol { w } / \mathrm { d } t = - 4 4 . 3$ . Here w is the island width, and $\tau _ { \mathrm { R } } = 4 \pi r _ { \mathrm { s } } ^ { 2 } / \eta$ is the resistive diffusion time.

# 3.2. Verification against MRE in the small island limit

We first verify the MHD model, i.e. equations (15)–(18) with (11) and (12) by switching off and on the bootstrap current term in our simulations. The perpendicular thermal transport coefficient $\chi _ { \perp }$ is set to $\mathrm { 1 m ^ { 2 } s ^ { - 1 } }$ , and the parallel thermal transport coefficient $\chi _ { \parallel }$ is set to $1 \times 1 0 ^ { 8 } \mathrm { m } ^ { 2 } \mathrm { s } ^ { - 1 }$ , resulting the scale island width [46], $w _ { \mathrm { d } } = 0 . 1 2 8 r _ { \mathrm { s } }$ . In GTC simulations, we do not directly simulate the evolution of the island width w. Rather, it is reflected by the perturbed parallel vector potential $\delta A _ { \parallel }$ , which can be related to the island width,

$$
w = 4 \sqrt {\frac {R _ {0} q _ {\mathrm{s}}}{B _ {0} s _ {\mathrm{s}}} \left| \delta A _ {| |} \right|}, \tag {20}
$$

with $s _ { \mathrm { s } } = r _ { \mathrm { s } } ( q ^ { \prime } / q ) _ { \mathrm { s } }$ the local magnetic shear on the rational flux surface. We perform simulations by applying a small perturbation to $\delta A _ { \parallel }$ , resulting in a small island width of $w =$ $0 . 0 1 r _ { \mathrm { s } } \ll w _ { \mathrm { d } }$ . The growth rate of the island width is measured once a stable mode structure is obtained. We retain only the lowest 5 harmonics $( m = 0 , 1 , 2 , 3 , 4 ; n = 0 , 2 , 4 , 6 , 8 )$ in our simulations, as higher harmonics have been found to have smaller amplitudes. When the bootstrap current is not included, the simulated classical TM growth rates is

![](images/9e750280f0eb0db1ea0955598d6b9aa38930a2fee9f5b1a5a01f60a064571719.jpg)

![](images/a4d4fff2e0ed961c34746c7ded5d68755e3d5b23f57e583a1f5d60b3f2109dc1.jpg)

<details>
<summary>radar</summary>

| r/R₀   | z/R₀   |
|--------|--------|
| -0.2   | 0.00   |
| -0.1   | 0.05   |
| 0.0    | 0.10   |
| 0.1    | 0.05   |
| 0.2    | 0.00   |
</details>

![](images/95c5aca595702f0b2d1fe1e37f4ece7c0c7fd96f00a5114196d21f1ba394f894.jpg)

<details>
<summary>heatmap</summary>

| r/R₀   | z/R₀   |
|--------|--------|
| -0.2   | 0.20   |
| -0.1   | 0.15   |
| 0.0    | 0.00   |
| 0.1    | -0.15  |
| 0.2    | -0.20  |
</details>

Figure 2. Snapshots of (a) $\delta A _ { \parallel }$ , (b) δϕ, and (c) δp mode structures of an NTM from the GTC MHD simulation, with the dashed line marking $q = 2$ surface position.

$$
\tau_ {\mathrm{R}} \mathrm{d} \ln w / \mathrm{d} t = - 4 5. 8,
$$

in excellent agreement with the theoretical result of 44.3. In contrast, when the bootstrap current is included in the simulation, the growth rate is

$$
\tau_ {\mathrm{R}} \mathrm{d} \ln w / \mathrm{d} t = 1 5. 0.
$$

This positive growth rate indicates that the presence of the bootstrap current effect renders the mode unstable. To the best of the author’s knowledge, this is the first reported simulation in which an inherently stable TM is used to verify the NTM model. Figure 2 displays the simulated NTM poloidal mode structure of $\delta A _ { \parallel } , \delta \phi$ , and δp, revealing a distinct $m = 2$ mode structure.

Next we verify the simulation model against the modified Rutherford theory in the small island limit. The growth of the NTM island width w is described by MRE, expressed as [46]

$$
I _ {1} \frac {\tau_ {\mathrm{R}}}{r _ {\mathrm{s}}} \frac {\mathrm{d} w}{\mathrm{d} t} = r _ {\mathrm{s}} \Delta^ {\prime} (w) + 4. 6 3 \sqrt {\in_ {\mathrm{s}}} \beta_ {\mathrm{p}} \frac {L _ {q}}{L _ {\mathrm{p}}} \frac {r _ {\mathrm{s}} w}{w ^ {2} + w _ {\mathrm{d}} ^ {2}}, \tag {21}
$$

where the first term represents the classical TM contribution, the second term describes the neoclassical bootstrap current drive, $I _ { 1 } = 0 . 8 2 2 7$ is a constant, and $L _ { q }$ and $L _ { \mathrm { p } }$ denote the gradient scale lengths of the q profile and pressure profile, respectively. $w _ { \mathrm { d } } \propto \left( \chi _ { \perp } / \chi _ { \parallel } \right) ^ { 1 / 4 }$ is anti-proportional to the degree of pressure flattening inside the island. This MRE model is simplified, as several contributions from curvature effects, polarization current effects, and finite Larmor radius (FLR) effects have been neglected. The curvature effects [48–50] arising from toroidicity are neglected here because the aspect ratio is sufficiently large, and we aim to verify the model’s accuracy for MRE in the cylindrical geometry. Furthermore, the polarization current effects and FLR effects [51–53] are ignored since we are assessing our simulation results using the MHD model. In small island limit of $w \ll w _ { \mathrm { d } }$ , equation (21) reduces to [46, 54]

$$
I _ {1} \frac {\tau_ {\mathrm{R}}}{r _ {\mathrm{s}}} \frac {\mathrm{d} w}{\mathrm{d} t} = r _ {\mathrm{s}} \Delta^ {\prime} \frac {w}{\delta} + 4. 6 3 \sqrt {\epsilon_ {\mathrm{s}}} \beta_ {\mathrm{p}} \frac {L _ {q}}{L _ {\mathrm{p}}} \frac {r _ {\mathrm{s}} w}{w _ {\mathrm{d}} ^ {2}}, \tag {22}
$$

![](images/bcfc19fe995ca6286d4325b649c74dd9052628b6b8695746d84eb1bdf8608580.jpg)

<details>
<summary>line</summary>

| β_p  | Theory | Simulation |
|------|--------|----------|
| 0.2  | 25     | 15       |
| 0.35 | 50     | 60       |
| 0.5  | 75     | 95       |
| 0.7  | 100    | 125      |
| 0.85 | 125    | 150      |
</details>

Figure 3. Dependence of the NTM growth rate in the small island limit on $\beta _ { \mathrm { p } }$ . The black lines are calculated using equation (22).

where $\delta \propto \eta ^ { 2 / 5 }$ . Substituting this scaling of δ into equation (22) gives the scaling of the dispersion relation $\tau _ { \mathrm { R } } \mathrm { d } \ln w / \mathrm { d } t \propto \left( c _ { 1 } \eta ^ { 3 / 5 } + c _ { 2 } \beta _ { \mathrm { p } } \eta \right)$ , where $c _ { 1 }$ and $c _ { 2 }$ are constants depending only on the equilibrium quantities. The classical (2, 1) TM growth rate has been verified to scale as $\eta ^ { 3 / 5 }$ in previous studies [29, 31]. The growth rate of NTM island τ dlnw/dt should be proportional to $\beta _ { \mathrm { p } } ,$ which determines the ratio of the bootstrap current to the total current. As the bootstrap current increases, the $q \mathrm { . }$ -profile may change. However, considering a fixed q-profile is reasonable in order to understand the stability of an NTM against $\beta _ { \mathfrak { p } }$ and to benchmark the results of GTC with the theory. This linear dependence of the growth rate τ dlnw/dt on $\beta _ { \mathfrak { p } }$ is valid as long as the profile of the safety factor q and the normalized profile of the pressure remain unchanged.

The theoretical scaling and simulation results are presented in figure 3. The $\beta _ { \mathfrak { p } }$ is increased by folding the central electron density $n _ { \mathrm e q } \left( 0 \right)$ while keeping the radial profiles of $q , n / n _ { \mathrm e q } \left( 0 \right)$ and $T _ { \mathrm { e } } / T _ { \mathrm { e } q } ( 0 )$ fixed in these cases. The theoretical lines are obtained from equation (22) using the $\Delta \prime$ from equation (19), and all growth rates are normalized with respect to $\tau _ { \mathrm { R } } ^ { - 1 }$ . The GTC results reproduce the scaling between τRdln w/dt and $\beta _ { \mathfrak { p } }$ in the small $\beta _ { \mathfrak { p } }$ limit, demonstrating a quantitative agreement between the simulations and the modified Rutherford theory. However, as $\beta _ { \mathfrak { p } }$ increases, the simulation results yield a smaller growth rate than that predicted by the MRE. The discrepancy between the simulations and the theoretical predictions at large $\beta _ { \mathfrak { p } }$ arises because the stabilizing effect of field line curvature from cylindrical geometry becomes non-negligible as $\beta _ { \mathfrak { p } }$ increases from 0.172 to 0.860 [55]. For the case of $\beta _ { \mathsf { p } } =$ 0.172, the plasma pressure ratio $\beta = 0 . 0 0 2 5$ . The simulated island growth rate is measured at $w / r _ { \mathrm { s } } = 0 . 0 1 \gg \beta .$ , where the stabilizing effect of field line curvature of cylindrical geometry is negligible. On the other hand, for the case of $\beta _ { \mathsf { p } } = 0 . 8 6 0$ the plasma pressure ratio $\beta = 0 . 0 1 2 5$ . The simulated island growth rate is also measured at $w / r _ { \mathrm { s } } = 0 . 0 1 \sim \beta$ , where the stabilizing effect of field line curvature of cylindrical geometry becomes non-negligible. However, we use a value of $\Delta ^ { \prime }$ from equation (19) that accounts for the curvature effect of field line from cylindrical geometry for all $\beta _ { \mathfrak { p } }$ cases when plotting the theoretical scaling law according to equation (22).

![](images/3c25182b5396e81b465eefe8b6c3425045528057a02e55572f60e2cead6d417f.jpg)

<details>
<summary>line</summary>

| r/R₀ | δA∥ (a.u.) for βₚ = 0.172 | δA∥ (a.u.) for βₚ = 0.344 | δA∥ (a.u.) for βₚ = 0.516 | δA∥ (a.u.) for βₚ = 0.688 | δA∥ (a.u.) for βₚ = 0.860 |
|------|---------------------------|----------------------------|----------------------------|----------------------------|----------------------------|
| 0.00 | 0.0                       | 0.0                        | 0.0                        | 0.0                        | 0.0                        |
| 0.05 | -0.4                      | -0.4                       | -0.4                       | -0.4                       | -0.4                       |
| 0.10 | -0.9                      | -0.9                       | -0.9                       | -0.9                       | -0.9                       |
| 0.15 | -1.0                      | -1.0                       | -1.0                       | -1.0                       | -1.0                       |
| 0.20 | -0.4                      | -0.4                       | -0.4                       | -0.4                       | -0.4                       |
| 0.25 | 0.0                       | 0.0                        | 0.0                        | 0.0                        | 0.0                        |
</details>

![](images/b829c26b62bb39951fcdd7ec07c1f5b0aab99afb689a8f57386df8f84db55069.jpg)

<details>
<summary>line</summary>

| r/R₀   | βₚ = 0.172 | βₚ = 0.344 | βₚ = 0.516 | βₚ = 0.688 | βₚ = 0.860 |
|--------|------------|------------|------------|------------|------------|
| 0.00   | 0.0        | 0.0        | 0.0        | 0.0        | 0.0        |
| 0.05   | ~0.0       | ~0.0       | ~0.0       | ~0.0       | ~0.0       |
| 0.10   | ~0.2       | ~0.3       | ~0.4       | ~0.5       | ~0.6       |
| 0.15   | ~1.0       | ~1.0       | ~1.0       | ~1.0       | ~1.0       |
| 0.20   | ~-0.2      | ~-0.1      | ~-0.1      | ~-0.1      | ~-0.1      |
| 0.25   | ~0.0       | ~0.0       | ~0.0       | ~0.0       | ~0.0       |
</details>

![](images/b3ea95554e7c2f118f4e35c4cb0fd95f7bfa73aea13fbf35e4ce45d465a48adb.jpg)

<details>
<summary>line</summary>

| r/R₀   | βₚ = 0.172 | βₚ = 0.344 | βₚ = 0.516 | βₚ = 0.688 | βₚ = 0.860 |
|--------|------------|------------|------------|------------|------------|
| 0.00   | 0.0        | 0.0        | 0.0        | 0.0        | 0.0        |
| 0.05   | -0.4       | -0.4       | -0.4       | -0.4       | -0.4       |
| 0.10   | -0.6       | -0.6       | -0.6       | -0.6       | -0.6       |
| 0.15   | -1.0       | -1.0       | -1.0       | -1.0       | -1.0       |
| 0.20   | 0.4        | 0.4        | 0.4        | 0.4        | 0.4        |
| 0.25   | 0.0        | 0.0        | 0.0        | 0.0        | 0.0        |
</details>

Figure 4. Radial mode structures of (a) $\delta A _ { \parallel }$ , (b) $\delta \phi$ , and (c) δp for different $\beta _ { \mathfrak { p } }$ from GTC simulations of NTM for various plasma pressures.

![](images/d24f9c522bd6be22b3210047e3e3a8e9eab9d5160e422710fdbce0a58270e409.jpg)

<details>
<summary>line</summary>

| time t/τ_R | GTC, χ₁/χ_L = 1 × 10^8 | GTC, χ₁/χ_L = 3 × 10^7 |
| ---------- | ---------------------- | ---------------------- |
| 0.00       | 0.00                   | 0.00                   |
| 0.02       | 0.10                   | 0.02                   |
| 0.04       | 0.30                   | 0.06                   |
| 0.06       | 0.25                   | 0.15                   |
| 0.08       | 0.24                   | 0.24                   |
| 0.10       | 0.23                   | 0.23                   |
</details>

![](images/ee8ea410cd968b09d5b493db77f50519502058ce9d60a97978fe5168d910c0a3.jpg)

<details>
<summary>line</summary>

| island width w/rs | Theory, χ₁/χ⊥ = 1 × 10⁸ | Theory, χ₁/χ⊥ = 3 × 10⁷ | GTC, χ∥/χ⊥ = 1 × 10⁸ | GTC, χ∥/χ⊥ = 3 × 10⁷ |
| ----------------- | ------------------------ | ------------------------ | --------------------- | --------------------- |
| 0.00              | 0.0                      | 0.0                      | 0.0                   | 0.0                   |
| 0.05              | ~8.0                     | ~4.0                     | ~12.0                 | ~6.0                  |
| 0.10              | ~9.0                     | ~5.0                     | ~18.0                 | ~7.0                  |
| 0.15              | ~8.5                     | ~5.5                     | ~20.0                 | ~7.5                  |
| 0.20              | ~7.5                     | ~5.0                     | ~18.0                 | ~7.0                  |
| 0.25              | ~6.0                     | ~4.0                     | ~12.0                 | ~5.0                  |
| 0.30              | ~4.0                     | ~2.0                     | ~5.0                  | ~2.0                  |
| 0.35              | 0.0                      | 0.0                      | 0.0                   | 0.0                   |
</details>

Figure 5. (a) Island width w grows history during the whole nonlinear simulation; (b) nonlinear growth dw/dt versus the island width for $\chi _ { \parallel } / \chi _ { \perp } = 1 \times 1 0 ^ { 8 } , 3 \times 1 0 ^ { 7 }$ , respectively. The theoretical results from equation (21) are also shown in solid lines.

Figure 4 shows the radial mode structures of $\delta A _ { | | } , \delta \phi$ and δp in small island limits for these different $\beta _ { \mathfrak { p } }$ cases. Every curve in figure 4 is measured at an island width of $w \approx 0 . 0 1 r _ { \mathrm { s } }$ and is normalized to its maximum value. As shown in figures 4(a) and (c), the radial mode structures of the parallel vector potential $\delta A _ { \parallel }$ and pressure perturbation δp change very little as $\beta _ { \mathfrak { p } }$ increases. However, in figure 4(b), the radial mode structure of the electrostatic potential δϕ changes significantly. First, the mode structure becomes broader as $\beta _ { \mathfrak { p } }$ increases. Second, the peak of the δϕ profile gradually moves inward. In addition, δϕ tends to be more negative outside the rational surface for a higher poloidal beta $\beta _ { \mathfrak { p } }$ . These features coincide with those reported by Sato and Wakatani [56].

# 3.3. Nonlinear evolution of NTM islands

As shown in equation (21), the destabilizing effect of bootstrap current term initially increases with island width, reaching a maximum value at $w \cong w _ { \mathrm { d } }$ , and then starts to decrease. Additionally, the classical term has a quasilinear dependence on the island width given by $\Delta ^ { \prime } \left( w \right) = \Delta ^ { \prime } - \alpha w$ , where α is a parameter determined by the mode number and the equilibrium current density profile [57]. These two effects together lead to a finite saturated width of the NTM island. To save computational costs, we choose the case with $\beta _ { \mathfrak { p } } =$ 0.860 as an example, which has the largest growth rate in the small island limit. Figure 5(a) shows the evolution of island width w during the entire nonlinear simulation for two cases, $\chi _ { \parallel } / \chi _ { \perp } = 1 \times 1 0 ^ { 8 }$ and $3 \times 1 0 ^ { 7 }$ , respectively. The NTM island grows to a saturation level of $0 . 3 r _ { \mathrm { s } }$ and $0 . 2 4 r _ { \mathrm { s } }$ , respectively. The dependence of the island growth, dw/dt, on the island size w for these two cases is shown in figure 5(b). The theoretical result from equation (21) is also plotted for comparison with the quasilinear dependence of $\Delta ^ { \prime }$ on the island width, $\Delta ^ { \prime } \left( w \right) = \Delta ^ { \prime } - \alpha w \left[ 5 7 \right]$ . Although the maximum island growth of our result is almost twice of the MRE prediction for the $\chi _ { \parallel } / \chi _ { \perp } = 1 \times 1 0 ^ { 8 }$ case, the final saturated island width between GTC and MRE agrees well. For the $\chi _ { \parallel } / \chi _ { \perp } = 3 \times$ $1 0 ^ { 7 }$ case, a good agreement between GTC and MRE can be found for both the maximum growth and saturation level.

![](images/cdbf10a33b4b12072bdfd22fda185a6807ce5721e4d81a5aa89c0e7032bb7604.jpg)

![](images/d4bd2d0d80505274ca12042a9a5a05dfc076b35cd9e1b4e5cb91cbf9326848a5.jpg)

<details>
<summary>heatmap</summary>

| r/R₀   | z/R₀   | p/p_eq(0) |
|--------|--------|-----------|
| -0.2   | 0.0    | 0.01      |
| -0.1   | 0.05   | 0.01      |
| 0.0    | 0.1    | 0.01      |
| 0.1    | 0.05   | 0.01      |
| 0.2    | 0.0    | 0.01      |
</details>

![](images/b30607f667347e2a79d80d7b759169de384158befcd9042e72f1ac883fc0e6f0.jpg)

<details>
<summary>heatmap</summary>

| r/R₀    | z/R₀    | δj_bs/j_bs,eq |
|---------|---------|---------------|
| -0.2    | -0.20   | -0.75         |
| -0.1    | -0.15   | -0.60         |
| 0.0     | 0.00    | -0.30         |
| 0.1     | 0.15    | 0.15          |
| 0.2     | 0.20    | 0.45          |
</details>

![](images/763442267b820d4c6039d97450cb3b5190ac9045793c093b8d1fa5d94d0bd90e.jpg)

<details>
<summary>line</summary>

| r/R₀   | equilibrium ψhe @ θ = 0 | perturbed ψhe @ θ = 0 | perturbed ψhe @ θ = π/2 |
|--------|--------------------------|------------------------|--------------------------|
| 0.00   | 0.0                      | 0.0                    | 0.0                      |
| 0.05   | ~1.2                     | ~1.2                   | ~1.2                     |
| 0.10   | ~2.2                     | ~2.2                   | ~2.2                     |
| 0.15   | ~2.3                     | ~2.3                   | ~2.3                     |
| 0.20   | ~1.8                     | ~1.8                   | ~1.8                     |
| 0.25   | ~0.5                     | ~0.5                   | ~0.5                     |
</details>

![](images/4d0c410e73915549579b9af5037d5e965c1fc10ba9b136fab5c6453da37afff1.jpg)

<details>
<summary>line</summary>

| r/R₀   | equilibrium p @ θ = 0 | perturbed p @ θ = 0 | perturbed p @ θ = π/2 |
| ------ | --------------------- | ------------------- | --------------------- |
| 0.00   | 1.0                   | 1.0                 | 1.0                   |
| 0.05   | ~0.8                  | ~0.8                | ~0.8                  |
| 0.10   | ~0.6                  | ~0.6                | ~0.6                  |
| 0.15   | ~0.4                  | ~0.4                | ~0.4                  |
| 0.20   | ~0.2                  | ~0.2                | ~0.2                  |
</details>

![](images/1ed7e5f20d6e9a6e3a96b75a56c2f0add3c84cd498bc3c013749bf90cbbf37e3.jpg)

<details>
<summary>line</summary>

| r/R₀   | perturbed j_bs @ θ = 0 | perturbed j_bs @ θ = π/2 |
| ------ | ---------------------- | ------------------------ |
| 0.00   | 0.00                   | 0.00                     |
| 0.05   | 0.25                   | -0.10                    |
| 0.10   | 0.25                   | -0.10                    |
| 0.15   | -0.75                  | 0.25                     |
| 0.20   | 0.00                   | 0.00                     |
</details>

Figure 6. Contours at $\zeta = 0$ poloidal plane (a)–(c) and radial profiles at low field side (d)–(f) of the helical flux, normalized pressure, and perturbed bootstrap current when $w = 0 . 2 5 r _ { \mathrm { s } }$ for the $\chi _ { \parallel } / \chi _ { \perp } = 1 \times 1 0 ^ { 8 }$ case. (a) $\psi _ { \mathrm { h e } ; \mathbf { \xi } } ( \mathbf { b } )$ normalized pressure $p / p _ { \mathrm e q } ( 0 ) ;$ ; (c) normalized perturbed bootstrap current $\delta j _ { \mathrm { b s } } / j _ { \mathrm { b s , e q } } ; ( \mathrm { d } )$ radial profile of the equilibrium and perturbed $\psi _ { \mathrm { h e } } ;$ (e) radial profile of the normalized pressure $p / p _ { \mathrm { e q } } \left( 0 \right) ; \left( \mathrm { f } \right)$ radial profile of the perturbed part of bootstrap current $\delta j _ { \mathrm { b s } } / j _ { \mathrm { b s , e q } } .$ . The thin black dashed line represents $q = 2$ surface for all panels. The shadowed region bounded by red dashed lines shows the island separatrix for panels (d)–(f).

Now we show the pressure gradient flattening effects at large island. Figure 6 shows the contours at $\zeta = 0$ poloidal plane and radial profiles at low field side of the helical flux surfaces, normalized pressure and perturbed bootstrap current when the island width reaches $w = 0 . 2 5 r _ { \mathrm { s } }$ for the $\chi _ { \parallel } / \chi _ { \perp } = 1 \times 1 0 ^ { 8 }$ case. The helical flux surfaces are calculated as follows,

$$
\psi_ {\mathrm{he}} = \psi - \frac {\psi_ {\mathrm{t}}}{q _ {\mathrm{s}}} - g \delta A _ {\parallel},
$$

with $\psi$ and $\psi _ { \mathrm { t } }$ the poloidal and toroidal flux, respectively. In figure $6 ( \mathrm { a } )$ , we observe a clear (2, 1) island from the contours of $\psi _ { \mathrm { h e } }$ at the poloidal plan ζ = 0. The island separatrix is identified based on the radial profiles passing through the O point $( \theta = 0 )$ and X point $( \theta = \pi / 2 )$ and is depicted as a shadowed region in figures $6 ( \mathrm { d } ) { - } ( \mathrm { f } )$ . The contours and radial profiles of normalized pressure $p / p _ { \mathrm e q } \left( 0 \right)$ are shown in figures 6(b) and (e). As anticipated, the pressure profile near the $q = 2$ surface is flattened inside the island, with a significantly flattening observed across the O point while remaining present across the X point. This pressure flattening effects also lead to the vanishing of bootstrap current within the island and its accumulation along the separatrix, which can be seen in figures 6(c) and (f).

# 4. Toroidal geometry simulations in the small island limit using MHD model

Implementing the MHD model in the toroidal geometry, we can investigate the behavior of NTM in the realistic tokamak geometry. As a verification of the code capability, we consider the simplest concentric tokamak for the MHD simulation of the (2, 1) NTM. By using the same parameters as those in the cylindrical geometry and keeping the toroidal magnetic field curvature and gradient, we obtain the mode structure of the (2,1) NTM in figure 7 from the tokamak simulation. A comparison with the counterpart in the cylindrical geometry shown in figure 2 reveals that the mode structures of perturbed $\delta A _ { | | } , \delta \phi , \delta p$ in tokamak geometry exhibit a slight ‘squeezing’ towards the high-field-side (left side). The small breaking of left-right symmetry can be attributed to the relative large aspect ratio in our case, $R _ { 0 } / r _ { \mathrm { s } } = 7 . 1 8$ .

In order to investigate the influence of toroidal effects on the growth rate of NTM at different pressure ratios, we resimulated the cases shown in figure 3 under tokamak configuration using the same MHD model. The results in tokamak geometry are shown in figure 8. These growth rates are measured at an island width of $w \approx 0 . 0 1 r _ { \mathrm { s } }$ . The growth rate in tokamak geometry is slightly higher that in the cylindrical geometry, indicating a destabilizing effect of the toroidal geometry on the NTM. This appears to contradict the well-known GGJ effect [48, 49, 58]. This is probably because of the geometric modification of equilibrium magnetic field strength. The second order correction term of the magnetic field in the toroidal geometry is retained in our simulations:

![](images/67f2e0aaddd761a0f272558299031b88ec0b6d8601fcc625f42b2874b032ea58.jpg)

<details>
<summary>heatmap</summary>

| r/R₀   | z/R₀   | Value |
|--------|--------|-------|
| -0.2   | 0.0    | 0.0   |
| -0.1   | 0.0    | 0.15  |
| 0.0    | 0.0    | 0.0   |
| 0.1    | 0.0    | -0.15 |
| 0.2    | 0.0    | -0.2  |
</details>

![](images/9727f7215957f6a75be199430e36360497e331358a79b0e1c9730edd19bbe001.jpg)

<details>
<summary>radar</summary>

| r/R₀   | z/R₀   |
|--------|--------|
| -0.2   | 0.0    |
| -0.1   | 0.15   |
| 0.0    | 0.0    |
| 0.1    | -0.15  |
| 0.2    | -0.2   |
</details>

![](images/f888bae09777f98f8bc10d3508aa870ff80109a48011a74ce5bf98b23899711b.jpg)

<details>
<summary>heatmap</summary>

| r/R₀   | z/R₀   |
|--------|--------|
| -0.2   | 0.15   |
| -0.1   | 0.10   |
| 0.0    | 0.00   |
| 0.1    | -0.10  |
| 0.2    | -0.15  |
</details>

Figure 7. Snapshots of (a) δA , (b) δϕ, and (c) δp mode structures of an NTM from the GTC fluid simulation in a tokamak geometry, with the dashed line marking $q = 2$ surface position.

![](images/39856c452dbe0cfa41e88fff23f7991981c09a994e5a8d4c3f38618d8c8fea19.jpg)

<details>
<summary>line</summary>

| βp   | MHD, Cylindrical | MHD, Tokamak | GKi+Fluid e, Tokamak |
|------|------------------|--------------|----------------------|
| 0.2  | 15               | 20           | 5                    |
| 0.35 | 60               | 70           | 45                   |
| 0.5  | 95               | 105          | 80                   |
| 0.7  | 125              | 135          | 110                  |
| 0.85 | 150              | 160          | 135                  |
</details>

Figure 8. Comparison of the dependence of the NTM growth rate in the small island limit on $\beta _ { \mathrm { p } }$ between cylindrical and tokamak geometry.

$$
B _ {\zeta} = \left[ 1 - \frac {r}{R _ {0}} \cos \theta + \left(\frac {r}{R _ {0}}\right) ^ {2} \cos^ {2} \theta \right] B _ {\zeta 0}. \tag {23}
$$

This correction would lead to an increase of the radial derivative of equilibrium poloidal field $B _ { \mathfrak { p } } .$ , and therefore an increase of the free energy for driving the classical TMs.

# 5. Gyrokinetic simulations in a toroidal geometry

The impact of thermal ion kinetic effects on the NTM stability threshold is well-established. Firstly, the FLR effect of thermal ions sets the length scale where the polarization current becomes relevant. When the island width w is comparable to the ion Larmor radius, $\rho _ { \mathrm { L i } }$ , the different responses of ions and electrons to the rotating island give rise to an electrostatic potential, which could induce a polarization current contributing to the island evolution through the MRE [52,53]. Secondly, the finite banana-orbit width of trapped ions in toroidal geometry would also contribute to a net current, i.e. the neoclassical polarization current [59–61], that can affect the evolution of island when w is comparable to the ion banana width $\rho _ { \mathrm { b i } }$ . Recently, Imada et al demonstrated that the pressure gradient can be maintained across the NTM island when w is comparable to the ion poloidal Larmor radius $\rho _ { \theta \mathrm { i } }$ , suppressing the bootstrap current drive for the NTM growth [33, 62].

A global gyrokinetic particle simulation approach for NTMs has been implemented in the GTC. By incorporating the perturbed distribution function of the kinetic ions, we can obtain the charge and current densities that arise due to thermal ions, which are then coupled into the Poisson equation and Ampere’s law. Thus the thermal ion kinetic effects are incorporated into our NTM simulation model, as described by equations (2)–(13).

In order to quantify the kinetic effects of thermal ions, we perform gyrokinetic simulations using the same equilibrium parameters as in the MHD cases, while keeping the total pressure unchanged by setting the electron and ion temperature to $T _ { \mathrm { e } , \mathrm { e } q } \left( 0 \right) = 8 5 0 \mathrm { e V } , T _ { \mathrm { i } , \mathrm { e } q } \left( 0 \right) = 5 0 \mathrm { e V } .$ . The more realistic ion temperature will be simulated in the future study. These simulations are performed in the small island limit of the toroidal geometry, as well. Figure 8 also displays the growth rates obtained from these simulations, which are measured at an island width of $w \approx 0 . 0 1 r _ { \mathrm { s } }$ . The results demonstrates that the kinetic effects of thermal ions significantly reduce the NTM growth rates, indicating a stabilizing effect on the NTM stability. In fact, this effect is much stronger than the destabilizing effect of the toroidicity. For instance, in the case of $\beta _ { \mathsf { p } } = 0 . 1 7 2$ , the NTM changes from unstable to marginally stable due to the thermal ion kinetic effects. This suggests that these effects can increase the beta threshold for NTM excitation, thus improving the stability of tokamak plasmas. The main reason for the reduction of NTM growth rates is additional damping due to thermal ion kinetic effects including radiative damping and ion Landau damping arising from the finite parallel electric field. The decrease of the equilibrium electron pressure, which reduces the pressure gradient drive in equation (12), also partially contribute to the reduction of NTM growth rates. Although the large banana orbit width of thermal ions, $\rho _ { \mathrm { { b i } } } .$ , could contribute to a neoclassical polarization current when $\rho _ { \mathrm { b i } } \gtrsim w ,$ , especially for these cases $\rho _ { \mathrm { b i } } = 0 . 0 2 7 r _ { \mathrm { s } }$ , this effect does not dominate the stabilizing regime because the ion parallel streaming frequency around the island is about $\omega \cong 8 . 4 \times 1 0 ^ { 4 } \mathrm { r a d s } ^ { - 1 }$ , much larger than the island rotation frequency. Moreover, the FLR effect of thermal ions does not contribute significantly to the stabilization of NTMs, since the ion Larmor radius $\rho _ { \mathrm { L i } } \ll w$ at such small $T _ { \mathrm { i } } ,$ , as confirmed by our drift-kinetic ion simulation, although these results are not presented here.

The mode structures exhibit no significant change between the resistive MHD and the gyrokinetic simulations, except for a rotation in the ion diamagnetic direction in the gyrokinetic cases. However, it should be noted thatquantitative comparison between the simulated and experimental rotation frequencies is not meaningful due to the parameters (like the resistivity, the temperature and thermal diffusivities) used in the simulations for computational convenience, which may not accurately reflect the experimental conditions. Additionally, the application of a ECRH system in the HL-2A discharge may also contribute to mode rotation. Thus, we did not compare the simulated rotation frequency with experimental data. Further investigation is needed to fully understand the impact of kinetic effects of thermal ions on the NTM island evolution dynamics and saturation level. In earlier GTC simulations [63], we have observed turbulence reduction at the O-point for static magnetic islands. However, the interaction between turbulence and NTM islands is beyond the scope of this work.

# 6. Summary and conclusions

In this work, we have developed a gyrokinetic simulation model within the GTC framework that incorporates gyrokinetic ions and fluid electrons for the study of NTMs in a toroidal geometry. The neoclassical bootstrap current is introduced via a standard neoclassical model, and the pressure transport equation based on a diffusion model is included to close the system. We have verified our NTM simulation model by performing cylindrical geometry simulations in the MHD limit. Our results reveal that the neoclassical bootstrap current effect can destabilize an otherwise stable classical TM. Moreover, we have demonstrated that the NTM growth rate linearly increases with the poloidal beta $\beta _ { p }$ in the small island limit, in agreement with the modified Rutherford theory. Additionally, we observed good agreement with the modified Rutherford theory in terms of the saturation level and the maximum growth of the NTM island width during the nonlinear evolution dynamics. We also performed simulations in a toroidal geometry and found that toroidal effects can have a destabilizing effect on NTMs. Gyrokinetic simulations of NTMs in toroidal geometry show that the ions’ kinetic effects can effectively reduce the NTM growth rate even with the destabilizing effect of toroidicity, underscoring the importance of thermal ions’ kinetic effects in determining the threshold for NTM excitation.

This study presents an initial progress towards the first-principle kinetic simulations of NTMs in tokamaks. Nevertheless, the current model is limited by the absence of self-consistent treatment of certain neoclassical effects, as well as some key parameters such as turbulent thermal diffusivities, which may limit the generalizability of the results to tokamak discharges. To address these limitations, future research will aim to enhance the capabilities of the GTC code by implementing a comprehensive electron model, such as the conservative nonlinear electromagnetic simulation model [64, 65], to achieve self-consistent computation of the neoclassical bootstrap current and diffusivities driven by microturbulence, and thereby enable more accurate determination of the NTM threshold.

# Data availability statement

All data that support the findings of this study are included within the article (and any supplementary files).

# Acknowledgments

The authors gratefully acknowledge useful discussions with Dr Xiaoquan Ji, Dr Jian Bao, Dr Chao Dong and Dr Hao Shi. This work is supported by the National MCF Energy R&D Program under Grant Nos. 2018YFE0304100, 2018YFE0311300 and 2017YFE0301300; the National Natural Science Foundation of China under Grant Nos. 11675256, 11675257, 11835016, 11875067, 11905109, 11947238, 11705275 and 11847131; the Strategic Priority Research Program of the Chinese Academy of Sciences under Grant No. XDB16010300; the Key Research Program of Frontier Science of the Chinese Academy of Sciences under Grant No. QYZDJ-SSW-SYS016; the External Cooperation Program of the Chinese Academy of Sciences under Grant No. 112111KYSB20160039; the China Scholarship Council under Grant No. 202206010201, and by US DOE SciDAC ISEP Center. Resources from the National Supercomputer Center in Tianjin (NSCC-TJ), the Oak Ridge Leadership Computing Facility at Oak Ridge National Laboratory (OLCF) and the National Energy Research Scientific Computing Center (NERSC) were used in this research.

# ORCID iDs

Shuying Sun  https://orcid.org/0000-0002-3991-872X

Wenlu Zhang  https://orcid.org/0000-0002-7136-2119

Zhihong Lin  https://orcid.org/0000-0003-2007-8983

Xishuo Wei  https://orcid.org/0000-0001-7486-0407

Pengfei Liu  https://orcid.org/0000-0002-6739-3684

# References

[1] Furth H P, Killeen J and Rosenbluth M N 1963 Phys. Fluids 6 459–84   
[2] Rutherford P H 1973 Phys. Fluids 16 1903   
[3] Qu W X and Callen J D 1985 University of Wisconsin Report No. UWPR85 5   
[4] Carrera R, Hazeltine R D and Kotschenreuther M 1986 Phys. Fluids 29 899   
[5] Chang Z, Callen J D, Fredrickson E D, Budny R V, Hegna C C, McGuire K M and Zarnstorff M C (TFTR group) 1995 Phys. Rev. Lett. 74 4663–6

[6] de Vries P C, Johnson M F, Alper B, Buratti P, Hender T C, Koslowski H R and Riccardo V 2011 Nucl. Fusion 51 053018   
[7] Buttery R J et al 2000 Plasma Phys. Control. Fusion 42 B61–73   
[8] La Haye R J 2006 Phys. Plasmas 13 055501   
[9] Wilson H R 2006 Fusion Sci. Technol. 49 155–63   
[10] Yu Q and Günter S 1998 Phys. Plasmas 5 3924–8   
[11] Lütjens H, Luciani J F and Garbet X 2001 Plasma Phys. Control. Fusion 43 A339–48   
[12] Gianakon T A, Kruger S E and Hegna C C 2002 Phys. Plasmas 9 536–47   
[13] Wei L and Wang Z-X 2014 Nucl. Fusion 54 043015   
[14] Stratton B C et al 1999 Nucl. Fusion 39 1309–19   
[15] Poli E, García-Mu˜noz M, Fahrbach H-U and Günter S (ASDEX Upgrade Team) 2008 Phys. Plasmas 15 032501   
[16] García-M˜uoz M et al 2009 Nucl. Fusion 49 085014   
[17] Li E et al 2016 Plasma Phys. Control. Fusion 58 045012   
[18] Takahashi R, Brennan D P and Kim C C 2009 Phys. Rev. Lett. 102 135001   
[19] Lin Z, Hahm T S, Lee W W, Tang W M and White R B 1998 Science 281 1835–7   
[20] Lin Z, Tang W M and Lee W W 1997 Phys. Rev. Lett. 78 456–9   
[21] Lin Z, Holod I, Chen L, Diamond P H, Hahm T S and Ethier S 2007 Phys. Rev. Lett. 99 265003   
[22] Zhang W, Lin Z and Chen L 2008 Phys. Rev. Lett. 101 095001   
[23] Zhang H S, Lin Z and Holod I 2012 Phys. Rev. Lett. 109 025001   
[24] Wang Z, Lin Z, Holod I, Heidbrink W W, Tobias B, Van Zeeland M and Austin M E 2013 Phys. Rev. Lett. 111 145003   
[25] Liu P, Wei X, Lin Z, Brochard G, Choi G J, Heidbrink W W, Nicolau J H and McKee G R 2022 Phys. Rev. Lett. 128 185001   
[26] Deng W, Lin Z and Holod I 2012 Nucl. Fusion 52 023005   
[27] McClenaghan J, Lin Z, Holod I, Deng W and Wang Z 2014 Phys. Plasmas 21 122519   
[28] Brochard G et al 2022 Nucl. Fusion 62 036021   
[29] Liu D, Zhang W, McClenaghan J, Wang J and Lin Z 2014 Phys. Plasmas 21 122520   
[30] Liu D, Bao J, Han T, Wang J and Lin Z 2016 Phys. Plasmas 23 022502   
[31] Shi H, Zhang W, Feng H, Lin Z, Dong C, Bao J and Li D 2019 Phys. Plasmas 26 092512   
[32] Holod I, Zhang W L, Xiao Y and Lin Z 2009 Phys. Plasmas 16 122307   
[33] Imada K, Wilson H R, Connor J W, Dudkovskaia A V and Hill P 2018 Phys. Rev. Lett. 121 175001   
[34] Dudkovskaia A V, Bardoczi L, Connor J W, Dickinson D, Hill P, Imada K, Leigh S, Richner N, Shi T and Wilson H R 2023 Nucl. Fusion 63 016020   
[35] Feng H, Zhang W, Dong C, Cao J and Li D 2017 Phys. Plasmas 24102125

[36] Brizard A J and Hahm T S 2007 Rev. Mod. Phys. 79 421–68   
[37] Parker S E and Lee W W 1993 Phys. Fluids B: Plasma Phys. 5 77–86   
[38] Hinton F L and Hazeltine R D 1976 Rev. Mod. Phys. 48 239–308   
[39] Liu P, Wei X, Lin Z, Brochard G, Choi G J and Nicolau J H 2023 Rev. Mod. Plasma Phys. 7 15   
[40] Dong G and Lin Z 2017 Nucl. Fusion 57 036009   
[41] Lee W W 1987 J. Comput. Phys. 72 243–69   
[42] Xiao Y, Holod I, Wang Z, Lin Z and Zhang T 2015 Phys. Plasmas 22 022516   
[43] Ji X-Q, Yang Q-W, Liu Y, Zhou J, Feng B-B and Yuan B-S 2010 Chin. Phys. Lett. 27 065202   
[44] Ida K, Kamiya K, Isayama A and Sakamoto Y 2012 Phys. Rev. Lett. 109 065001   
[45] Bardóczi L, Rhodes T L, Carter T A, Crocker N A, Peebles W A and Grierson B A 2016 Phys. Plasmas 23 052507   
[46] Fitzpatrick R 1995 Phys. Plasmas 2 825–38   
[47] Militello F and Porcelli F 2004 Phys. Plasmas 11 L13–16   
[48] Kotschenreuther M, Hazeltine R D and Morrison P J 1985 Phys. Fluids 28 294–302   
[49] Glasser A H, Greene J M and Johnson J L 1975 Phys. Fluids 18 875   
[50] Lütjens H, Luciani J-F and Garbet X 2001 Phys. Plasmas 8 4267–70   
[51] Smolyakov A I 1989 Sov. J. Plasma Phys. 15 667   
[52] Waelbroeck F L, Connor J W and Wilson H R 2001 Phys. Rev. Lett. 87 215003   
[53] Connor J W, Waelbroeck F L and Wilson H R 2001 Phys. Plasmas 8 2835–48   
[54] Lütjens H and Luciani J-F 2002 Phys. Plasmas 9 4837–40   
[55] Biskamp D 1997 Nonlinear Magnetohydrodynamics (Cambridge University Press)   
[56] Sato M and Wakatani M 2005 Nucl. Fusion 45 143–9   
[57] White R B, Monticello D A, Rosenbluth M N and Waddell B V 1977 Phys. Fluids 20 800–5   
[58] Glasser A H, Greene J M and Johnson J L 1976 Phys. Fluids 19 567   
[59] Poli E, Bergmann A and Peeters A G 2005 Phys. Rev. Lett. 94 205001   
[60] Poli E, Bottino A, Hornsby W A, Peeters A G, Ribeiro T, Scott B D and Siccinio M 2010 Plasma Phys. Control. Fusion 52 124021   
[61] Hornsby W A, Migliano P, Buchholz R, Kroenert L, Weikl A, Peeters A G, Zarzoso D, Poli E and Casson F J 2015 Phys. Plasmas 22 022118   
[62] Imada K, Wilson H R, Connor J W, Dudkovskaia A V and Hill P 2019 Nucl. Fusion 59 046016   
[63] Fang K S and Lin Z 2019 Phys. Plasmas 26 052510   
[64] Bao J, Liu D and Lin Z 2017 Phys. Plasmas 24 102516   
[65] Bao J, Lin Z and Lu Z X 2018 Phys. Plasmas 25 022515