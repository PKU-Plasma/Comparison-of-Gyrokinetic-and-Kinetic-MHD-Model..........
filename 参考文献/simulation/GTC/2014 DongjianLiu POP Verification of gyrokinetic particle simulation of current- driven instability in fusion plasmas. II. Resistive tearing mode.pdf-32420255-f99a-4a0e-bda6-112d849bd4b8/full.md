RESEARCH ARTICLE | DECEMBER 30 2014

# Verification of gyrokinetic particle simulation of currentdriven instability in fusion plasmas. II. Resistive tearing mode 

Dongjian Liu; Wenlu Zhang; Joseph McClenaghan; Jiaqi Wang; Zhihong Lin

![](images/72677803634a65319a19779609b9b147c9a642d94a811087396b00391d31b993.jpg)

Check for updates

Phys. Plasmas 21, 122520 (2014)

https://doi.org/10.1063/1.4905074

![](images/9769bae9d433022a638ceef34930793b7e590a24f67555a477268901b02cd565.jpg)  
View Online

![](images/797c1d470c342f4e099284cd59f15076f9a9499e27d7948efe5fee10d3bcbeea.jpg)  
Export Citation

# Articles You May Be Interested In

Verification of gyrokinetic particle simulation of current-driven instability in fusion plasmas. III. Collisionless tearing mode

Phys. Plasmas (February 2016)

GTC simulation of linear stability of tearing mode and a model magnetic island stabilization by ECCD in toroidal plasma

Phys. Plasmas (April 2020)

A conservative scheme of drift kinetic electrons for gyrokinetic simulation of kinetic-MHD processes in toroidal plasmas

Phys. Plasmas (October 2017)

![](images/3e2ba6a6118c30324167b618eded0632d1316ec50ec9dcba6757801e6cf79e7e.jpg)

<details>
<summary>natural_image</summary>

Abstract digital artwork with flowing blue light streaks on black background, no text or symbols present
</details>

# AIP Advances

# Why Publish With Us?

![](images/48bf1ee1dbf19ad1e567b427cf4015e12fa40da36bbc24f72d75f5201e447548.jpg)  
21DAYS average time to1st decision

![](images/a02a0a566139455a8f4c8a8caa001d0eb222bb77246360df7f41455cc3d1a829.jpg)  
OVER 4 MILLION views in the last year

![](images/05a2a5ef6bf2804aa2cf2ca8b05c21387887646b7600003465a55b1549db96af.jpg)  
INCLUSIVE scope

Learn More

![](images/91b0aa9c323a5cac32a8cc8efc242d89d6e57b9a6f2dbdfeb9d6f88d0687f93a.jpg)  
AIP Publishing

# Verification of gyrokinetic particle simulation of current-driven instability in fusion plasmas. II. Resistive tearing mode

Dongjian Liu,1,2,3 Wenlu Zhang,4 Joseph McClenaghan,2 Jiaqi Wang,1 and Zhihong Lin2,5,a)

1 College of Physical Science and Technology, Sichuan University, Chengdu 610064,

People’s Republic of China

2 Department of Physics and Astronomy, University of California, Irvine, California 92697, USA   
3 Southwestern Institution of Physics, Chengdu 610041, People’s Republic of China   
4 Institute of Physics, Chinese Academy of Sciences, Beijing 100190, China   
5 Fusion Simulation Center, Peking University, Beijing 100871, China

(Received 28 September 2014; accepted 21 November 2014; published online 30 December 2014)

Global gyrokinetic particle simulation of resistive tearing modes has been developed and verified in the gyrokinetic toroidal code (GTC). GTC linear simulations in the fluid limit of the kink-tearing and resistive tearing modes in the cylindrical geometry agree well with the resistive magnetohydrodynamic eigenvalue and initial value codes. Ion kinetic effects are found to reduce the radial width of the tearing modes. GTC simulations of the resistive tearing modes in the toroidal geometry find that the toroidicity reduces the growth rates. VC 2014 AIP Publishing LLC.

[http://dx.doi.org/10.1063/1.4905074]

# I. BACKGROUND

Since the early 1960s, macroscopic tearing modes have drawn widespread attention from plasma physicists in both space and laboratory plasmas. In space plasmas, tearing mode is considered to be the underlying mechanism for the solar flare in the sun1 and the substorm in the earth magnetosphere.2,3 In laboratory plasmas, especially for magnetic fusion plasmas, macroscopic tearing mode may cause the sawtooth oscillations and induce disruptions in tokamak discharge.4 Tearing mode is driven by plasma current and will release the free energy of non-uniform magnetic field. In fusion experiments, one can usually control the equilibrium current profile to avoid the q ¼ 1 rational surface, where the parallel wave number $k _ { \parallel } = 0$ for (m ¼ 1, n ¼ 1) mode; here, q is the safety factor, m is the poloidal mode number, and n is the toroidal mode number. In this way, the most dangerous (1, 1) tearing mode can be avoided. However, other macroscopic tearing modes, for example, (2, 1) and (3, 2) modes, could remain unstable. Even if the classical tearing modes are stable, their neoclassical version, neoclassical tearing modes, could still be unstable and pose a severe threat to the plasma confinement. So the control of the tearing modes is crucial to the future fusion experiment in ITER5 and need to be carefully investigated.

The tearing mode has been studied in fusion plasmas for several decades.6,7 However, important physics such as kinetic effects on the tearing mode remains as an unsolved problem. The reason is that tearing mode is characterized with both multi-spatial scale, which spans from electron skin depth $D _ { e }$ to tokamak size, and multi-time scale, which varies from plasma Alfv-en time $\tau _ { A }$ to collisional dissipation time $1 / \nu _ { e i } .$ Because of the multiscale nature, it is difficult to make accurate theoretical analysis of the tearing mode. Theorists typically separate the problem into two regions, an ideal magnetohydrodynamic (MHD) region and an inner region, where the non-ideal effects, such as plasma resistivity and electron inertial,8,9 play the role as the releasing channel of free magnetic energy. By matching the inner and outer solutions, the method can provide an estimate of the dispersion relation of the tearing mode.6 Some of the simulation work of the tearing mode have been performed on large parallel simulation codes, such as M3D10 and NIMROD.11 In these codes, the background plasma is modeled as a resistive MHD, and the energetic particles are simulated as guiding centers. Indeed, using these codes, one can investigate the fluid behavior of the tearing mode and study the kinetic effects of energetic particles on the tearing mode.

In the high temperature tokamak discharge, kinetic effects, such as orbital effects of both thermal and energetic particles, will become important and affect the behavior of the tearing mode. The time and spatial scales of particle characteristic motion will give rise to more complexity in the tearing mode study.12,13 To accurately predict the behavior of the tearing mode in fusion plasmas, one needs to start from the more realistic first-principles physics model in the tokamak geometry, which is the motivation of this work. We utilize the Gyrokinetic Toroidal Code (GTC),14,15 which has been extensively applied to study neoclassical and turbulent transport,16,17 energetic particles,18 and Alfv-en eigenmodes.19,20 The implementation of the equilibrium current21 enables simulation of current-driven instabilities in the toroidal geometry with kinetic effects, such as the kink mode22 and the tearing mode in this paper.

To efficiently treat the electron dynamics in the simulation of the ion scale turbulence, a fluid-kinetic hybrid electron model has been implemented in GTC,23 by assuming x/ $k _ { | | } \nu _ { t e } \ll 1$ ; here, x is the mode frequency of interest, $k _ { \parallel }$ is the parallel wave number, and $\nu _ { t e }$ is the thermal speed of electrons. It can efficiently simulate the low frequency MHD modes in the lowest order massless fluid model, and calculate the wave-electron interaction in the higher orders by solving the drift kinetic equation. In order to recover the tearing mode, we need to resolve the singularity near the mode rational surface via some non-ideal MHD effects, such as the resistivity or finite electron inertia. In this paper, we will focus on the classical tearing mode excited by the resistivity. We first introduce a resistive electron fluid model that can recover the classical tearing mode in Sec. II. We then verify GTC simulation results of the classical tearing mode using an eigenvalue code in cylinder in Sec. III. Finally, we incorporate ion kinetic effects on the tearing mode and extend the simulation of the tearing mode to the realistic tokamak geometry in Sec. IV. GTC simulation of collisionless tearing mode driven by the electron inertia has also been verified and will be reported in a follow-up paper.

# II. PHYSICS MODEL AND GEOMETRY

In the resistive tearing mode, the width of the perturbed current layer increases with larger resistivity. In this work, we assume that the resistivity is sufficiently large such that the width of the current layer is much bigger than the electron gyroradius. The electron dynamics can, thus, be described by the drift kinetic equation. In guiding center coordinates $( R , \mu , \nu _ { \parallel } )$ , time evolution of electron distribution function $f _ { e }$ follows:

$$
\begin{array}{l} \frac {\mathrm{d}}{\mathrm{dt}} f _ {e} (R, \mu , v _ {| |}, t) = \left(\frac {\partial}{\partial t} + \dot {\boldsymbol {R}} \cdot \nabla + \dot {v} _ {| |} \frac {\partial}{\partial v _ {| |}}\right) f _ {e} \\ = \left(\frac {\partial}{\partial t} f _ {e}\right) _ {\text { collision }}, \tag {1} \\ \end{array}
$$

where R is the position of electron guiding center, $\mu$ and $\nu _ { \parallel }$ are the magnetic moment and velocity along the magnetic field of electron. Here, we will use the Krook collisional operator $\begin{array} { r } { \Big ( \frac { \partial } { \partial t } f _ { e } \Big ) _ { c o l l i s i o n } = - \nu _ { e i } ( f _ { e } - f _ { e 0 } ) } \end{array}$ in the following derivation, where $f _ { e 0 }$ is the equilibrium distribution function of electron. The drift velocity of electron guiding center, which includes the parallel, electric, magnetic gradient, and curvature drifts, reads

$$
\frac {d \boldsymbol {R}}{d t} = v _ {| |} \frac {\boldsymbol {B}}{B _ {0}} + \frac {c \boldsymbol {b} _ {0} \times \nabla \phi}{B _ {0}} + \frac {v _ {| |} ^ {2}}{\Omega_ {e}} \nabla \times \boldsymbol {b} _ {0} + \frac {\mu}{m _ {e} \Omega_ {e}} \boldsymbol {b} _ {0} \times \nabla B _ {0}. \tag {2}
$$

The parallel acceleration due to the mirror force and the electric field is

$$
\frac {\mathrm{d} v _ {| |}}{d t} = - \frac {1}{m _ {e}} \frac {\boldsymbol {B} ^ {*}}{B _ {0}} \cdot (\mu \nabla B _ {0} + q _ {e} \nabla \phi) - \frac {q _ {e}}{m _ {e} c} \frac {\partial A _ {| |}}{\partial t}, \tag {3}
$$

where

$$
\boldsymbol {B} ^ {*} = \boldsymbol {B} _ {0} + \frac {B _ {0}}{\Omega_ {e}} \nabla \times \boldsymbol {b} _ {0} + \delta \boldsymbol {B}. \tag {4}
$$

Here, $R , \nu _ { \parallel } , \mu , m _ { e } , q _ { e }$ , and $\Omega _ { e }$ denote guiding center position, the parallel velocity, the magnetic moment, the mass, the electric charge, and cyclotron frequency of the electron, and $\pmb { B } _ { 0 } , \delta \pmb { B } , \phi ;$ , and $A _ { \parallel }$ denote the equilibrium magnetic field, the perturbed magnetic field, the electrostatic potential, and parallel vector potential, respectively. $\begin{array} { r } { \pmb { b } _ { 0 } = \frac { \pmb { B } _ { 0 } ^ { - } } { B _ { 0 } } } \end{array}$ B0 is the unit vector B0 of equilibrium magnetic field, c and t denote the light speed and the time. Assuming there is no equilibrium electric field, $\phi$ and $A _ { \parallel }$ can be replaced by their perturbed part $\delta \phi$ and $\delta A _ { \parallel }$ , respectively, then dB can be written as $\delta \pmb { B } = \nabla \times \delta A _ { | | } \dot { b _ { 0 } }$ approximately. Assuming a shifted Maxwellian for the equilibrium electron distribution function that satisfies the 0th order electron drift kinetic equation, we can calculate the moments of the drift kinetic equation order by order, and derive the perturbed fluid continuity equation of electron21

$$
\begin{array}{l} \frac {\partial}{\partial t} \delta n _ {e} + \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {n _ {e 0} \delta u _ {| | e}}{B _ {0}}\right) + B _ {0} \delta \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {n _ {e 0}}{B _ {0}}\right) \\ - n _ {e 0} \left(\delta \boldsymbol {v} _ {* e} + \delta \boldsymbol {v} _ {E}\right) \cdot \frac {\nabla B _ {0}}{B _ {0}} + \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {e 0} u _ {| | e 0}}{B _ {0}}\right) \\ + \frac {c \nabla \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \cdot \left(- \frac {\nabla \delta p _ {e}}{e} + n _ {e 0} \nabla \delta \phi\right) \\ + \left\{\delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {e 0} \delta u _ {| | e}}{B _ {0}}\right) + B _ {0} \delta \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {\delta n _ {e}}{B _ {0}}\right) \right. \\ \left. + \frac {c \nabla \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \cdot \delta n _ {e} \nabla \delta \phi \right\} _ {N L} = 0 \tag {5} \\ \end{array}
$$

and the parallel momentum equation

$$
\begin{array}{l} n _ {e 0} m _ {e} \frac {\partial}{\partial t} \delta u _ {| | e} + n _ {e 0} m _ {e} \boldsymbol {u} _ {| | e 0} \cdot \nabla \delta u _ {| | e} \boldsymbol {b} _ {0} \\ = - n _ {e 0} e \left(- \nabla_ {| |} \delta \phi - \frac {1}{c} \frac {\partial \delta A _ {| |}}{\partial t}\right) \\ - \frac {\delta \boldsymbol {B}}{B _ {0}} \cdot \nabla p _ {e 0} - \nabla_ {| |} \delta p _ {e} - n _ {e 0} m _ {e} \nu_ {e i} \delta u _ {| | e}. \tag {6} \\ \end{array}
$$

Here, the total electron density $n _ { e } ,$ , parallel flow $\boldsymbol { u } _ { \parallel \boldsymbol { e } }$ , and pressure $p _ { e }$ are the sum of their equilibrium and perturbed parts, i.e., $\begin{array} { r } { n _ { e } = n _ { e 0 } + \delta n _ { e } , \ u _ { \parallel e } = u _ { \parallel e 0 } + \delta u _ { \parallel e } , } \end{array}$ , and $p _ { e } = p _ { e 0 } + \delta p _ { e }$ . In the ion frame, the current is carried by parallel electron flow. We ignore the ion flow in this work, i.e., the simulation is performed in the plasma frame ignoring the flow shear effects. Then, the equilibrium Ampe\`re law can be written approximately as

$$
n _ {e 0} q _ {e} u _ {| | e 0} \approx J _ {| | 0} = \frac {4 \pi}{c} (\nabla \times \boldsymbol {B} _ {0}) _ {| |}. \tag {7}
$$

To close the system of the fluid equation, we use the isothermal electron model, i.e., $T _ { e } = \mathrm { c o n s t a n t }$ , $p _ { e } = n _ { e } T _ { e }$ , then

$$
\delta p _ {e} = \delta n _ {e} T _ {e} + \delta \boldsymbol {r} \cdot \nabla (n _ {e 0} T _ {e}), \tag {8}
$$

where $\delta r$ is the displacement of the fluid elements. One can also apply a more rigorous energy equation for electron, but needs to calculate the higher order moment from the electron drift kinetic equation.15 Since we are focusing on resistive tearing mode in this work, we will neglect the electron inertial term, which will be discussed in the follow-up paper on collisionless tearing mode. Then, we can use the massless electron momentum equation to evolve the parallel vector potential as

$$
\begin{array}{l} \frac {\partial}{\partial t} \delta A _ {| |} = - c \boldsymbol {b} _ {0} \cdot \nabla \delta \phi + \frac {c}{n _ {e 0} e} \boldsymbol {b} _ {0} \cdot \nabla \delta p _ {e} \\ + \frac {c}{n _ {e 0} e} \frac {\delta \boldsymbol {B}}{B _ {0}} \cdot \nabla p _ {e 0} + \frac {m _ {e} c}{e} \nu_ {e i} \delta u _ {| | e}. \tag {9} \\ \end{array}
$$

The electrostatic potential is calculated from the gyrokinetic Poisson’s equation24

$$
\frac {4 \pi Z _ {i} ^ {2}}{T _ {i}} (\delta \phi - \delta \tilde {\phi}) = 4 \pi (Z _ {i} \delta n _ {i} - e \delta n _ {e}). \tag {10}
$$

Here, the left-hand-size of Eq. (10) represents the ion polarization density and $\delta \tilde { \phi }$ is the second gyrophase-averaged potential as defined in Ref. 24.

The electron flow is calculated from the parallel Ampe\`re’s Law

$$
\delta u _ {| | e} = \frac {c}{4 \pi e n _ {e 0}} \nabla_ {\perp} ^ {2} \delta A _ {| |} + \frac {Z _ {i} n _ {i 0}}{e n _ {e 0}} \delta u _ {| | i}. \tag {11}
$$

In these equations, the ion guiding center density $n _ { i }$ and current $u _ { \parallel i }$ can be calculated from the standard gyrokinetic model.25

The fluid electrons (5), (8), (9) and the gyrokinetic ions are coupled through the gyrokinetic Poisson’s equation (10) and Ampe\`re’s law (11). These equations form a closed system, which can simulate the low frequency electromagnetic MHD waves and the interactions between these modes and particles.

As the first step to investigate the tearing mode, we need to recover the MHD behavior of the tearing mode via the resistive fluid part of this model and verify the new capability of GTC. Then, we will study kinetic ion effects on tearing mode with the gyrokinetic ions. We will use magnetic flux coordinates (W, h, f) convenient for tokamak, where W is the poloidal magnetic flux, h and f are, respectively, poloidal and toroidal angles. Using this coordinate system, the equilibrium magnetic field26 can be represented as either covariant form

$$
\boldsymbol {B} _ {0} = \delta \nabla \Psi + I \nabla \theta + g \nabla \zeta \tag {12}
$$

or contravariant form

$$
\boldsymbol {B} _ {0} = q \nabla \Psi \times \nabla \theta - \nabla \Psi \times \nabla \zeta , \tag {13}
$$

and the Jacobian is

$$
J ^ {- 1} = \nabla \Psi \cdot (\nabla \theta \times \nabla \zeta) = \frac {B _ {0} ^ {2}}{g q + I}. \tag {14}
$$

# III. CYLINDRICAL GEOMETRY SIMULATION

# A. 1D model for kink mode and resistive tearing mode

The low-mode-number tearing modes, such as, (1, 1) and (2, 1) tearing modes are very dangerous macroscopic MHD instabilities in tokamak discharge. We will focus on these two modes in the following discussions. To verify the capability of GTC for tearing mode simulation, we have developed a simple 1D (in minor radius direction) initial value code and an eigenvalue code using resistive MHD in the cylindrical geometry.

Applying an initial perturbation: $\delta A _ { | | } = \delta \hat { \mathbf { A } } _ { | | } ( \Psi )$ cos $( m \theta - n \zeta )$ , and calculating the m and n harmonics of perturbed quantities, we can get a simplified one-dimensional model.21 Expending the $\tilde { \phi }$ with the modified Bessel function and neglecting the gyrokinetic ion contribution, the gyrokinetic Poisson’s equation (10) in the long wave length limit approximation $\rho _ { i } ^ { 2 } \nabla _ { \perp } ^ { 2 } \ll 1$ becomes

$$
\frac {\rho_ {s} ^ {2}}{\lambda_ {D e} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi = - 4 \pi \delta n _ {e} q _ {e}. \tag {15}
$$

Here, $\rho _ { s }$ is the ion gyroradius defined using ion sound wave speed and $\lambda _ { \mathrm { D e } }$ is the electron Debye length.

For simplicity, we will consider the uniform equilibrium pressure and keep the equilibrium current driven term for tearing mode. As electrons E  B drift cancels with that of ions, the electron continuity equation can be simplified to

$$
\frac {\partial \delta n _ {e}}{\partial t} + \mathbf {B} _ {0} \cdot \nabla \left(\frac {n _ {e 0} \delta u _ {| | e}}{B _ {0}}\right) + \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {e 0} u _ {| | e 0}}{B _ {0}}\right) = 0. \tag {16}
$$

Together with the massless electron parallel momentum equation

$$
\frac {\partial \delta A _ {| |}}{\partial t} = - c \boldsymbol {b} _ {0} \cdot \nabla \delta \phi + \frac {c}{n _ {e 0} e} \boldsymbol {b} _ {0} \cdot \nabla \delta p _ {e} + \frac {m _ {e} c}{e} \nu_ {e i} \delta u _ {| | e} \tag {17}
$$

and parallel Ampe\`re’s law

$$
\delta u _ {| | e} = \frac {c}{4 \pi e n _ {e 0}} \nabla_ {\perp} ^ {2} \delta A _ {| |}, \tag {18}
$$

where $\nabla _ { \perp } ^ { 2 } = 1 / r ( \partial ( r \partial / \partial r ) - m ^ { 2 } / r ^ { 2 } ) , ~ \nabla _ { \parallel } = ( n - m / q ) B _ { T } / ~$ $R B _ { 0 }$ , and $\delta \pmb { B } = \nabla \times \delta A _ { | | } \pmb { b } _ { 0 }$ . Using this 1D model, an initial value code and an eigenvalue code have been developed. Before the simulation of tearing mode, we reproduced (1, 1) kink mode in the cylindrical geometry, which has already been studied via gyrokinetic simulation.22,27,28

# B. GTC simulation in fluid limit

The (1, 1) tearing mode is also called the kink-tearing mode because of the strong coupling between the kink mode and the tearing mode. The resistivity can increases the growth rate of the $( 1 , 1 )$ ideal kink mode. We use a q profile, $q = 0 . 8 + 3 . 2 { ( r / R _ { 0 } ) } ^ { 2 }$ , where r is the minor radius. The other simulation parameters are: inverse aspect ratio $\varepsilon = a /$ $R _ { 0 } = 0 . 5$ , major radius $R _ { 0 } = 1 0 0 \mathrm { c m }$ , magnetic field $B _ { 0 } { = } 1 0 0 0 0 \mathrm { G }$ , equilibrium electron density on magnetic axis $n _ { e O } = 1 0 ^ { 1 4 } / \mathrm { c m } ^ { 3 }$ , and equilibrium electron beta $\beta _ { e } = p _ { e 0 } / ( 8 \pi B _ { 0 } ^ { 2 } ) = 0 . 0 0 4$ . Note that the position of $q = 1$ mode rational surface is $r = 0 . 2 5 \mathrm { R _ { 0 } }$ . For ideal MHD, in which $\partial \delta A _ { | | } / \partial t = - c \pmb { b } _ { 0 } \cdot \nabla \delta \phi$ , we get the ideal kink mode structures in Fig. 1.

![](images/9d776abc3a95064fad7dcbcba79cfd5b8624a0ddb4e0cefdf2f178618ca17e5f.jpg)

<details>
<summary>line</summary>

| r/R₀ | δ A_∥-eigen | δ φ-eigen | δ A_∥-gtc | δ φ-gtc |
|------|-------------|-----------|-----------|---------|
| 0.0  | 0.0         | 0.0       | 0.0       | 0.0     |
| 0.1  | 0.9         | 0.6       | 0.8       | 0.7     |
| 0.2  | 0.8         | 0.9       | 0.9       | 0.9     |
| 0.3  | 0.1         | 0.3       | 0.4       | 0.4     |
| 0.4  | 0.0         | 0.0       | 0.0       | 0.0     |
</details>

FIG. 1. Radial mode structures of (1, 1) kink mode from both GTC simulation and eigenvalue calculation in the cylindrical geometry. The position of the mode rational surface q ¼ 1 is at $\Gamma / \mathrm { R } _ { 0 } = 0 . 2 5 .$ .

![](images/2d21dd27f034f9839dda75e87020a3edae30fb7918ee0342ac1548732ea67cd5.jpg)

<details>
<summary>line</summary>

| r/R₀ | kink-gtc | tearing-eigen | tearing-1D | tearing-gtc |
|------|----------|---------------|------------|-------------|
| 0.0  | 0.0      | 0.0           | 0.0        | 0.0         |
| 0.1  | 0.9      | 0.9           | 0.9        | 0.9         |
| 0.2  | 0.6      | 0.6           | 0.6        | 0.6         |
| 0.3  | 0.1      | 0.1           | 0.1        | 0.1         |
| 0.4  | 0.0      | 0.0           | 0.0        | 0.0         |
</details>

![](images/56723ab13a3c503866cdce77ae1aa43aed89df2ed58bfc3202585406b6ecd996.jpg)

<details>
<summary>line</summary>

| r/R₀ | gtc-tearing | gtc-kink |
|------|-------------|----------|
| 0.0  | 0.0         | 0.0      |
| 0.1  | -0.5        | -0.4     |
| 0.2  | -0.8        | -0.7     |
| 0.25 | 0.8         | 2.0      |
| 0.3  | 0.2         | 0.1      |
| 0.4  | 0.0         | 0.0      |
</details>

FIG. 2. Comparison of the radial mode structures between (1, 1) ideal kink and kink-tearing mode from GTC simulation (-gtc represents GTC results), 1D eigenvalue (-eigen represents eigenvalue results), and initial value (- 1D represents initial value results) calculations in the cylindrical geometry with the mode rational surface of $q = 1$ at $r = 0 . 2 5 R _ { 0 }$ . Panel (a) is for parallel vector potential and panel (b) is for electron current perturbation.

![](images/1c36210908e12f9ee369957bdf3b20d417b199370d12c0b917068cf277f684b9.jpg)

<details>
<summary>heatmap</summary>

| r/R₀ | Z/R₀ | δA∥ |
|------|------|-----|
| 0.8  | -0.1 | Red |
| 0.9  | 0.0  | Red |
| 1.0  | 0.1  | Blue |
| 1.1  | 0.0  | Blue |
| 1.2  | -0.1 | Blue |
</details>

![](images/bd86e9852a05fa78c4798259064dcb8aef67d5bb94dbbbb8f4f18fb6db1f568d.jpg)

<details>
<summary>heatmap</summary>

| r/R₀ | Z/R₀ | δφ |
|------|------|----|
| 0.8  | 0.0  | 0.0 |
| 1.0  | 0.2  | 0.2 |
| 1.2  | 0.0  | 0.0 |
</details>

FIG. 3. Poloidal contour plots of $\delta A _ { | | }$ (panel (a)) and $\delta \phi$ (panel (b)) mode structure of (1, 1) kink-tearing mode from GTC simulation in the cylindrical geometry.

In Fig. 1, the red and blue curves are the radial mode structures of $\delta A _ { \parallel }$ and $\delta \phi .$ , respectively. The radius mode structures are measured at $\theta = 0$ and each of the curves is normalized to their maximum values, since the absolute values of the mode amplitudes are not important in the linear simulations. The growth rate of eigenvalue method $\gamma _ { \mathrm { e i g } }$ and growth rate of GTC $\gamma _ { \mathrm { g t c } }$ equal to $0 . 0 4 3 \omega _ { \mathrm { A } }$ and $0 . 0 3 8 \omega _ { \mathrm { A } }$ , respectively. Because of the ideal MHD approximation, the mode structure of $\delta A _ { \parallel }$ is always 0 and $\delta \phi$ is steep on the mode rational surface with $q = 1 \ \mathrm { ( i . e . , \ r / { R _ { 0 } } = 0 . 2 5 ) }$ , which are consistent with the typical mode structures of (1, 1) kink mode. 22,27

When the equilibrium current profile satisfies the criteria $\Delta ^ { \prime } > 0$ , the classical tearing mode is unstable. Here, $\Delta ^ { \prime }$ is defined as the logarithmic jump of the perturbed magnetic flux in the outer ideal MHD regio n.6,11

$\Delta ^ { \prime } = [ \partial \delta \psi ( r _ { s } + \delta r ) / \partial r - \partial \delta \psi ( r _ { s } + \delta r ) / \partial r ] / \delta \psi ( r _ { s } )$ ; here, $r _ { s }$ is the radius position of rational surface, and dr is the width of the inner resistive region. The (1, 1) ideal kink mode is a typical ideal MHD mode driven by equilibrium current. When the resistivity is considered in the electron parallel momentum equation, Eq. (9), (1, 1) kink mode will appear as the kink-tearing mode.

Due to the finite resistivity, there will be finite parallel electric field on the mode rational surface where $k _ { | | } ( r ) = 0$ . In contrast to the ideal MHD kink mode, the parallel inductive vector potential $\delta A _ { \parallel }$ is not zero on the mode rational surface, which can be seen in Fig. 2 for the $\nu _ { e i } = 0 . 0 2 \Omega _ { p }$ kink-tearing case. The finite $\delta A _ { \parallel }$ induces the finite $\delta B _ { r }$ on the rational surface, which reconnects the field line and tears the magnetic surface. Because the finite resistivity will resolve the singularity of ideal MHD, the mode structure of the tearing mode will be broader near the mode rational surface, which can also be seen in Fig. 2, compared with the mode structure of the ideal kink mode. The half width of the perturbed current for the tearing mode is about $0 . 1 R _ { 0 } .$ , which is much larger than the thermal ion gyroradius $0 . 0 0 2 2 R _ { 0 }$ for the above parameters. In Fig. 3, the left and right panels are the (1, 1) kink-tearing mode structures of $\delta A _ { | | }$ and $\delta \phi$ . They are typical (1, 1) kink-tearing mode structure and show poloidal symmetry in cylinder simulation. For the specific $\nu _ { e i } = 0 . 0 2 \Omega _ { p }$ case, the growth rate of tearing mode from eigen value, GTC and 1D initial value are $\gamma _ { \mathrm { e i g } } = 0 . 0 7 4 ~ \omega _ { \mathrm { A } }$ , $\gamma _ { \mathrm { g t c } } = 0 . 0 6 6 \omega _ { \mathrm { A } } .$ , and $\gamma _ { \mathrm { i n i t } } { = } 0 . 0 7 4 \omega _ { \mathrm { A } . }$ Although the growth rate of (1, 1) kink-tearing mode is larger than the pure kink mode, the growth rate of the (1, 1) tearing mode is still dominated by the kink mode.

![](images/f1424dd82b3856004c6730066c96430a90fb9c1a305956328ec8fb71bfab7cfd.jpg)

<details>
<summary>line</summary>

| r/R₀ | δ A∥-eigen | δ A∥-gtc | δφ-eigen | δφ-gtc |
|------|------------|----------|----------|--------|
| 0.0  | 0.0        | 0.0      | 0.0      | 0.0    |
| 0.2  | 0.8        | 0.9      | 0.2      | 0.3    |
| 0.3  | 0.95       | 0.95     | 0.6      | 0.7    |
| 0.4  | 0.7        | 0.7      | 0.2      | 0.3    |
| 0.5  | 0.3        | 0.3      | 0.0      | 0.1    |
| 0.6  | 0.0        | 0.0      | 0.0      | 0.0    |
</details>

![](images/036322608bed1039ddfe629aff6fc8aea387c627def2ea58d377eb7f5f691db2.jpg)

<details>
<summary>line</summary>

| r/R₀ | eigen | gtc |
|------|-------|-----|
| 0.0  | 0.0   | 0.0 |
| 0.1  | 0.2   | 0.2 |
| 0.2  | 0.5   | 0.5 |
| 0.3  | 1.0   | 1.0 |
| 0.4  | -0.8  | -0.8 |
| 0.5  | 0.0   | 0.0 |
| 0.6  | 0.0   | 0.0 |
</details>

FIG. 4. Comparison of the mode structures of (2, 1) tearing mode from GTC simulation and 1D eigenvalue calculation in the cylindrical geometry. The position of mode rational surface $q = 2$ is at $r / R _ { O } = 0 . 3 4 3$ .

![](images/099373ac915a36d2e47c8ae614c08805db4c1b919b2bc10cdfab83264bb87f79.jpg)  
FIG. 5. Poloidal contour plots of $\delta A _ { | | }$ (panel (a)) and d/ (panel (b)) mode structure of (2, 1) tearing mode from GTC simulation in the cylindrical geometry.

Furth et $a l . ^ { 6 }$ have predicted theoretically that the growth rate c depends on $\eta ^ { 3 / 5 }$ for a pure tearing mode. To verify the GTC capability of the tearing mode simulation, one needs to recover this prediction for the pure tearing mode. Since the (2, 1) kink mode is always stable when $\eta = 0 ,$ , we investigate the (2, 1) tearing mode behavior in the cylinder with $q = 1 . 6 1 5 5 - 0 . 3 2 7 r / R _ { 0 } + 4 . 2 3 2 ( r / R _ { 0 } ) ^ { 2 }$ , e ¼ 0.58, and all other simulation parameters same as those of the above (1, 1) mode simulation. For a specific $\nu _ { e i } = 0 . 0 0 1 \Omega _ { p }$ , the (2, 1) tearing mode structures are shown in Fig. 4.

In Fig. 4, the solid lines and dotted lines are the radial mode structures from eigenvalue calculation and GTC simulation, respectively. All these mode structures are typical (2, 1) tearing mode structure7,29,30 and the growth rate from GTC and eigenvalue method are $\gamma _ { \mathrm { e i g } } = 0 . 0 0 5 0 \omega _ { \mathrm { A } }$ and $\gamma _ { \mathrm { g t c } } = 0 . 0 0 4 3 \omega _ { \mathrm { A } } .$ respectively. In GTC simulation, the poloidal mode structures of both $\delta A _ { | | }$ and $\delta \phi$ are typical (2, 1) tearing mode structure as shown in Fig. 5.

In Figs. 4 and 5, the GTC simulations have accurately recovered the (2, 1) tearing mode structures. The growth rate dependence of (2, 1) tearing mode on resistivity agrees well with the theoretical prediction as in Fig. 6.

It can be seen that the simulation result is consistent with the theoretical prediction when the resistivity is small. Small resistivity indicates large time scale separation between the tearing mode growth time $1 / \gamma$ and the dissipation time $1 / \nu _ { e i }$ . With this time scale separation, theoretical prediction works properly. However, for the excessively lager resistivity, the modes will also gradually be damped by the collisional dissipation and the growth rate scaling deviates from the $\eta ^ { 3 / 5 }$ dependence.

![](images/5ce30126ce6c55cff39ec5245e299562c8da32ffe9521c7217798f7f8115a638.jpg)

<details>
<summary>line</summary>

| log(v_el/Ω_p) | gtc    | eigen  | 1D     |
| ------------- | ------ | ------ | ------ |
| -4.5          | -7.0   | -7.0   | -7.0   |
| -3.5          | -6.5   | -6.5   | -6.5   |
| -2.5          | -6.0   | -6.0   | -6.0   |
| -1.5          | -5.5   | -5.5   | -5.5   |
| -0.5          | -5.0   | -5.0   | -5.0   |
</details>

FIG. 6. The dependence of the (2, 1) tearing mode growth rate c on the resistivity g.

# C. Gyrokinetic simulations

One of the important issues for tearing modes, which has not been adequately addressed in fusion plasmas, is the thermal ions kinetic effects. Calculating the integral of perturbed distribution function of gyrokinetic ions, we can get the charge and current density of thermal ions. Then, substitute them into the Poisson’s equation and parallel Ampe\`re’s Law, we can study the thermal ion kinetic effects on the tearing mode. Using the same parameters as those in the fluid simulations with $T _ { i } { = } T _ { e } { = } 5 0 0 \mathrm { e v }$ and $\beta _ { e } = 0 . 0 0 4$ , but treating thermal ions as gyrokinetic or drift kinetic, we simulate the (1, 1) kink-tearing mode using $\nu _ { e i } = 0 . 0 2 \Omega _ { p }$ and (2, 1) tearing mode using $\nu _ { e i } = 0 . 0 0 1 \Omega _ { p }$ . The mode structures and growth rates are shown in Fig. 7 and Table I for the (1, 1) kink-tearing mode and in Fig. 8 and Table II for the (2, 1) tearing mode.

The growth rate of the tearing mode decreases for both drift kinetic and gyrokinetic ions. The finite Larmor radius (FLR) effects of thermal ions will not affect the growth rate of the tearing mode for these simulation parameters. When kinetic thermal ions are considered in the simulation, ion acoustic wave will be excited and carry parts of the total free energy away from the tearing mode. As a consequence, the drive of tearing mode is weakened.30 Moreover, the $\delta \phi$ mode structures of both (1, 1) and (2, 1) modes become narrower than those of the fluid simulations as shown in Figs. 7 and 8. The reduction of the mode width and the growth rate are consistent, and probably due to the interaction between ions and tearing mode since the wave-particle interaction could become important at the edge of the mode envelop, i.e., $r \leq 0 . 2 9 R _ { 0 }$ and $r \geq 0 . 4 R _ { 0 } ,$ where $\nu _ { t i } \ge \gamma / k _ { \parallel }$ . Nonetheless, the mechanisms for the reduction of the growth rate by the kinetic ion effects need to be studied further.

![](images/0ce6a7b5d21b40cce338d73f8c70d82ff47757742744610cb7c647bfafa205ce.jpg)

<details>
<summary>line</summary>

| r/R₀ | iMHD | DK ions | GK ions |
|---|---|---|---|
| 0.0 | 0.0 | 0.0 | 0.0 |
| 0.1 | 1.0 | 1.0 | 1.0 |
| 0.2 | 0.8 | 0.8 | 0.8 |
| 0.3 | 0.0 | 0.0 | 0.0 |
| 0.4 | 0.0 | 0.0 | 0.0 |
</details>

![](images/83637e82ed7af6f18c76279ce2292b4b0fd7f53bc7e3215c16e6629dad3f5565.jpg)

<details>
<summary>line</summary>

| r/R₀ | iMHD | DK ions | GK ions |
|------|------|---------|---------|
| 0.0  | 0.0  | 0.0     | 0.0     |
| 0.1  | 0.6  | 0.6     | 0.6     |
| 0.2  | 1.0  | 1.0     | 1.0     |
| 0.3  | 0.2  | 0.2     | 0.2     |
| 0.4  | 0.0  | 0.0     | 0.0     |
</details>

FIG. 7. The mode structures of (1, 1) kink-tearing mode in the cylindrical geometry from GTC simulations with different thermal ions: fluid ion (iMHD), drift kinetic ions (DKI), and gyrokinetic ions (GKI).

TABLE I. Growth rate of (1, 1) kink-tearing mode with different thermal ions from GTC simulations in the cylindrical geometry. 

<table><tr><td>Resistive MHD</td><td>Fluid ion</td><td>DKI</td><td>GKI</td></tr><tr><td> $0.060\omega_{A}$ </td><td> $0.061\omega_{A}$ </td><td> $0.0467\omega_{A}$ </td><td> $0.0467\omega_{A}$ </td></tr></table>

# IV. TOROIDAL GEOMETRY SIMULATION

GTC can simulate fusion plasmas in general tokamak geometry. Implementing our resistive fluid model in the tokamak geometry, we can investigate the behavior of tearing mode in the realistic tokamak geometry. As a verification of the code capability, we use the simplest concentric tokamak for the fluid simulation of the (2, 1) resistive tearing mode. Using the same parameter as those of the cylindrical geometry and keeping the toroidal magnetic field curvature and gradient, we obtain the mode structure of the (2, 1) tearing mode in Fig. 9 from the tokamak simulations.

The growth rate of the (2, 1) tearing mode is lower in the tokamak than that in the cylinder. For example, when $\nu _ { e i } = 0 . 0 0 1 \Omega _ { p } ,$ the growth rate of (2, 1) tearing mode is $0 . 0 0 2 8 \omega _ { A }$ in torus verse $0 . 0 0 3 6 5 \omega _ { A }$ in cylinder. The reduced growth rate in the toroidal geometry is probably due to the favorable average curvature,31 Fig. 10 shows that mode structure of (2, 1) tearing mode in the toroidal geometry has a typical in-out asymmetry, which is the result of the in-out asymmetry of the toroidal magnetic field line.

# V. DISCUSSION

Gyrokinetic simulation of resistive tearing modes has been developed and verified in the GTC. GTC linear simulations in the fluid limit of the kink-tearing and resistive tearing modes in the cylindrical geometry agree well with the one-dimensional resistive magnetohydrodynamic eigenvalue and initial value codes. Ion kinetic effects are found to reduce the radial width and growth rate of the tearing modes. GTC simulations of the resistive tearing modes in the toroidal geometry find that the toroidicity reduces the growth rates. In the future work, gyrokinetic simulation of the resistive tearing modes will be extended to the nonlinear regime. By treating the tearing mode physics, neoclassical transport, and microturbulence on the same footing, the global gyrokinetic capability developed in this work will be applied in the future work to first-principles simulations of neoclassical tearing modes, which limit the performance of the burning plasmas such as ITER experiments.

TABLE II. Growth rate of (2, 1) tearing mode with different thermal ions from GTC simulations in the cylindrical geometry. 

<table><tr><td>Resistive MHD</td><td>Fluid ion</td><td>DKI</td><td>GKI</td></tr><tr><td> $0.0086\omega_{A}$ </td><td> $0.0098\omega_{A}$ </td><td> $0.002\omega_{A}$ </td><td> $0.0022\omega_{A}$ </td></tr></table>

![](images/f1e18a01b50b480812110c97dae72466addf2b45020f38ceb21b159ba809de0a.jpg)

<details>
<summary>line</summary>

| r/R₀ | δ A_∥ cylinder | δ A_∥ Torus | δφ cylinder | δφ Torus |
|------|----------------|-------------|-------------|----------|
| 0.0  | 0.0            | 0.0         | 0.0         | 0.0      |
| 0.2  | ~0.8           | ~0.9        | ~0.4        | ~0.3     |
| 0.4  | ~0.2           | ~0.3        | ~0.1        | ~0.1     |
| 0.6  | 0.0            | 0.0         | 0.0         | 0.0      |
</details>

FIG. 9. Comparison of radial mode structure of $\delta A _ { | | }$ and d/ from GTC fluid simulations in cylindrical and toroidal geometry. The position of mode rational surface q ¼ 2 is at $\mathrm { r } / \mathrm { R } _ { 0 } { = } 0 . 3 4 3$ .

![](images/e7f328ce8eac2d71a20a1cd7783f5042555beabb9668f04d800a02dbffed4611.jpg)

<details>
<summary>heatmap</summary>

| r/R₀ | Z/R₀ | δA∥ |
|------|------|-----|
| 0.5  | -0.5 | 0   |
| 0.5  | 0    | 0   |
| 0.5  | 0.5  | 0   |
| 1.0  | -0.5 | 0   |
| 1.0  | 0    | 0   |
| 1.0  | 0.5  | 0   |
| 1.5  | -0.5 | 0   |
| 1.5  | 0    | 0   |
| 1.5  | 0.5  | 0   |
</details>

![](images/09ef756144cf0c1a44cee566aca3f66c0e32ac0fd546b8e6b38956942eb33416.jpg)

<details>
<summary>heatmap</summary>

| X(/R₀) | δφ    |
|--------|-------|
| 0.5    | -0.5  |
| 1.0    | 0.0   |
| 1.5    | 0.5   |
</details>

FIG. 10. Poloidal mode structures of $\delta A _ { | | }$ (panel (a)) and d/ (panel (b)) of (2, 1) tearing mode from GTC fluid simulation in tokamak geometry.

![](images/98723bf69a4d2ddf5f011eaacfa5d555621dbe8a0c7263f8c68c8e9975cdb883.jpg)

<details>
<summary>line</summary>

| r/R₀ | iMHD | DK ions | GK ions |
|------|------|---------|---------|
| 0.0  | 0.0  | 0.0     | 0.0     |
| 0.2  | 1.0  | 1.0     | 1.0     |
| 0.4  | 0.2  | 0.2     | 0.2     |
| 0.6  | 0.0  | 0.0     | 0.0     |
</details>

![](images/af993b3e6c9980ffdd987516a5cf8209f50a722f913bd4113f42f5126039ab16.jpg)

<details>
<summary>line</summary>

| r/R₀ | iMHD | DK ions | GK ions |
|------|------|---------|---------|
| 0.0  | 0.0  | 0.0     | 0.0     |
| 0.2  | 0.2  | 0.15    | 0.1     |
| 0.3  | 1.0  | 0.9     | 0.8     |
| 0.4  | 0.1  | 0.05    | 0.05    |
| 0.6  | 0.0  | 0.0     | 0.0     |
</details>

FIG. 8. The mode structures of (2, 1) tearing mode in the cylindrical geometry from GTC simulation with fluid, drift kinetic ions, and gyrokinetic ions.

# ACKNOWLEDGMENTS

The first author thanks helpful discussion with Dr. J. Bao, Z. X. Wang, and Professor Y. Q. Liu, and thanks H. S. Xie for the original eigenvalue code. This work was supported by U.S. DOE SciDAC GSEP Center and Grant No. DE-FG02-07ER54916, China National Magnetic Confinement Fusion Science Program (Grant Nos. 2013GB111000 and 2013GB112005), and National Natural Science Foundation of China (Grant No. 11205109). This research used resources of the Oak Ridge Leadership Computing Facility at Oak Ridge National Laboratory (DOE Contract No. DE-AC05-00OR22725) and the National Energy Research Scientific Computing Center (DOE Contract No. DE-AC02-05CH11231).

1 T. Gosling, R. M. Skoug, D. J. McComas, and C. W. Smith, J. Geophys. Res. 110, A01107, doi:10.1029/2004JA010809 (2005).   
2 H. U. Frey, T. D. Phan, S. A. Fuselier, and S. B. Mende, Nature 426, 533–537 (2003).   
3 M. Øieroset, P. E. Sandholt, W. F. Denig, and S. W. H. Cowley, J. Geophys. Res. 102, 11349–11362, doi:10.1029/97JA00559 (1997).   
4 F. C. Sch€uller, Plasma Phys. Controlled Fusion 37, A135 (1995).   
5 T. C. Hender, J. C. Wesley, J. Bialek, A. Bondeson, A. H. Boozer, R. J. Buttery, A. Garofalo, T. P. Goodman, R. S. Granetz, Y. Gribov, O. Gruber, M. Gryaznevich, G. Giruzzi, S. G€unter, N. Hayashi, P. Helander, C. C. Hegna, D. F. Howell, D. A. Humphreys, G. T. A. Huysmans, A. W. Hyatt, A. Isayama, S. C. Jardin, Y. Kawano, A. Kellman, C. Kessel, H. R. Koslowski, R. J. La Haye, E. Lazzaro, Y. Q. Liu, V. Lukash, J. Manickam, S. Medvedev, V. Mertens, S. V. Mirnov, Y. Nakamura, G. Navratil, M. Okabayashi, T. Ozeki, R. Paccagnella, G. Pautasso, F. Porcelli, V. D. Pustovitov, V. Riccardo, M. Sato, O. Sauter, M. J. Schaffer, M. Shimada, P. Sonato, E. J. Strait, M. Sugihara, M. Takechi, A. D. Turnbull, E. Westerhof, D. G. Whyte, R. Yoshino, H. Zohm, and the ITPA MHD, Disruption and Magnetic Control Topical Group. Nucl. Fusion 47, 6 (2007).

6 H. P. Furth, J. Killeen, and M. N. Rosenbluth, Phys. Fluids 6, 459 (1963).   
7 H. P. Furth, P. H. Rutherford, and H. Selberg, Phys. Fluids 16, 1054 (1973).   
8 D. Liu and L. Chen, Plasma Phys. Controlled Fusion 53, 062002 (2011).   
9 Z.-X. Wang, L. Wei, X. Wang, S. Zheng, and Y. Liu, Nucl. Fusion 51, 033003 (2011).   
  
11D. P. Brennan, C. C. Kim, and R. J. La Haye, Nucl. Fusion 52, 033004 (2012).   
12H. Cai, S. Wang, Y. Xu, J. Cao, and D. Li, Phys. Rev. Lett. 106, 075002 (2011).   
13Y. Liu, R. J. Hastie, and T. C. Hender, Phys. Plasmas 19, 092510 (2012).   
14Z. Lin, T. S. Hahm, W. W. Lee, W. M. Tang, and R. B. White, Science 281, 1835 (1998).   
15I. Holod, W. L. Zhang, Y. Xiao, and Z. Lin, Phys. Plasmas 16, 122307 (2009).   
16Z. Lin, I. Holod, L. Chen, P. H. Diamond, T. S. Hahm, and S. Ethier, Phys. Rev. Lett. 99, 265003 (2007).   
17Y. Xiao and Z. Lin, Phys. Rev. Lett. 103, 085004 (2009).   
18W. Zhang, Z. Lin, and L. Chen, Phys. Rev. Lett. 101, 095001 (2008).   
19H. S. Zhang, Z. Lin, and I. Holod, Phys. Rev. Lett. 109, 025001 (2012).   
20Z. Wang, Z. Lin, I. Holod, W. W. Heidbrink, and B. Tobias, Phys. Rev. Lett. 111, 145003 (2013).   
21W. Deng, Z. Lin, and I. Holod, Nucl. Fusion 52, 023005 (2012).   
22J. McClenaghan, Z. Lin, I. Holod, and W. Deng, Phys. Plasmas 21, 122519 (2014).   
23Z. Lin and L. Chen, Phys. Plasmas 8, 1447 (2001).   
24W. W. Lee, J. Comput. Phys. 72, 243 (1987).   
25A. J. Brizard and T. S. Hahm, Rev. Mod. Phys. 79, 421 (2007).   
26R. B. White and M. S. Chance, Phys. Fluids 27, 2455 (1984).   
27A. Mishchenko and A. Zocco, Phys. Plasmas 19, 122104 (2012).   
28H. Naitou, K. Tsuda, W. W. Lee, and R. D. Sydora, Phys. Plasmas 2, 4257 (1995).   
29Y. Nishimura, J. D. Callen, and C. C. Hegna, Phys. Plasmas 5, 4292 (1998).   
30M. N. Bussac, D. Edery, R. Pellat, and J. L. Soule, Phys. Rev. Lett. 40, 1500 (1978).   
31A. H. Glasser, J. M. Greene, and J. L. Johnson, Phys. Fluids 18, 875 (1975).