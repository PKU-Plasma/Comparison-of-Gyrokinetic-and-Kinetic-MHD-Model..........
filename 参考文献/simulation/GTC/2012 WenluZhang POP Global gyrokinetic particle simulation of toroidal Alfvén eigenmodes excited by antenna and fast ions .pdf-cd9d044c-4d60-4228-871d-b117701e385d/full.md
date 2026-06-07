RESEARCH ARTICLE | FEBRUARY 22 2012

# Global gyrokinetic particle simulation of toroidal Alfvén eigenmodes excited by antenna and fast ions 

Wenlu Zhang; Ihor Holod; Zhihong Lin; Yong Xiao

![](images/fb97a431f1e527f955b1a51662eb3b3f155f75e58c518abcf5ff44b615cba655.jpg)

Check for updates

Phys. Plasmas 19, 022507 (2012)

https://doi.org/10.1063/1.3685703

![](images/740dda89549036c2ce97991025243b3c75c070e6ef99d525b94580d5247b983f.jpg)  
View Online

![](images/a67a37b22ab98a6afdf794335adf4ba4d21e934cb256937f145c7b93929d09e1.jpg)  
Export Citation

# Articles You May Be Interested In

Comparison of toroidicity-induced Alfvén eigenmodes and energetic particle modes by gyrokinetic particle simulations

Phys. Plasmas (May 2013)

Gyrokinetic particle simulation of beta-induced Alfvén eigenmode

Phys. Plasmas (November 2010)

Properties of toroidal Alfvén eigenmode in DIII-D plasma

Phys. Plasmas (February 2015)

![](images/97413462671336fda8cfb55141aa10f1ec0e8794aef61433374d9c501bf6cf0e.jpg)

<details>
<summary>natural_image</summary>

Abstract digital artwork with flowing blue light streaks on black background, no text or symbols present
</details>

# AIP Advances

# Why Publish With Us?

![](images/52a27786b4a91da511d7583fecbb02b5b5fbfadf99bfd56530117e9814b33991.jpg)  
21DAYS average time to1st decision

![](images/f9afee5bc079dcf61ce426a50cbe9e4cc0a6dbb475f8a62bce783658f2b2b28f.jpg)  
OVER 4 MILLION views in the last year

![](images/cf70cbd1de39e3a23b346a469698efbd9a54193b9a003d10456d244f1837e138.jpg)  
INCLUSIVE scope

Learn More

![](images/72a3cd15e58acc09252691b8164e13ea77579683d4efdd35d55cafa988f870f7.jpg)  
AIP Publishing

# Global gyrokinetic particle simulation of toroidal Alfve´n eigenmodes excited by antenna and fast ions

Wenlu Zhang,1,2,a) Ihor Holod,2 Zhihong Lin,2,3 and Yong Xiao2,4

1 CAS Key Laboratory of Plasma Physics, University of Science and Technology of China,

Hefei, Anhui 230026, China

2 Department of Physics and Astronomy, University of California, Irvine, California 92697, USA

3 Fusion Simulation Center, Peking University, Beijing 100871, China

4 Institute for Fusion Theory and Simulation, Zhejiang University, HangZhou, Zhejiang 310058, China

(Received 14 September 2011; accepted 15 January 2012; published online 22 February 2012)

Linear properties of toroidal Alfve´n eigenmode (TAE) is studied in global gyrokinetic particle simulations using both fast ion and antenna excitations. A synthetic antenna provides a precise measurement of the Alfve´n continuum gap width and the TAE eigenmode frequency, damping rate, and mode structures. The measured gap width exhibits a linear dependence on the aspect ratio, in agreement to a local analytic theory. The TAE frequency and mode structure excited by fast ions show a significant radial symmetry breaking relative to the ideal magnetohydrodynamic theory due to the non-perturbative contributions from the fast ions. The electromagnetic capability of the global gyrokinetic toroidal code (GTC) is verified through these global gyrokinetic simulations of Alfve´n eigenmode in cylindrical and toroidal geometries. VC 2012 American Institute of Physics.

[doi:10.1063/1.3685703]

# I. INTRODUCTION

Energetic particles can be created in magnetically confined plasmas through fusion reactions (a-particles) and auxiliary heating such as neutral beam injection (NBI) or radio frequency (RF) heating. Generally, a-particles distributions are isotropic in velocity space, while the NBI mainly contributes to passing populations and a large portion of RF heated particles are deeply trapped particles. These energetic particles are subject to the interaction with magnetohydrodynamic (MHD) instabilities,1 microturbulence,2 stochastic magnetic field,3 and classical collisional and orbital effects.4 The interaction between energetic particle and background field could be twofold: the microturbulence could affect the confinement of the energetic particles; on the other hand, they may drive a new type of instabilities, for example, Alfve´n eigenmodes (AEs) and nonperturbative energetic particle modes (EPMs)5 etc. Fusion experimental4,6 and theoretical7 studies, especially recent large scale gyrokinetic particle simulations8,9 and NBI experiments on DIII-D,10,11 show that transport of high-energy a-particles by ion temperature gradient microturbulence driven by the thermal particles is negligible in burning plasmas. However, the toroidal nature of tokamak produces gaps in the continuous spectrum of Alfve´n waves, which are populated by discrete, undamped shear Alfve´n gap modes, for example, the toroidicity-induced Alfve´n eigenmode (TAE),1,12–18 the reversed shear Alfve´n eigenmode (RSAE),19,20 and the b-induced Alfve´n eigenmode (BAE).21–23 These modes could be readily destabilized by energetic particles in burning plasmas, which induce large cross-field transport of energetic particles through wave-particle interactions and, therefore, degrades the plasma confinement.

The global gyrokinetic toroidal code (GTC)24 has been successfully applied to simulate energetic particle transport by electrostatic turbulence8,9 and Alfve´n eigenmodes, RSAE20 and BAE.23 In this article, we will further demonstrate and verify its electromagnetic capability through a series of global gyrokinetic simulations of AEs in cylindrical and toroidal geometries. Such global gyrokinetic simulations take advantage over the MHD model that they can capture the full kinetic physics, which are essential for retaining the important background damping of various types such as collisional damping, Landau damping, continuum damping, radiative damping, etc. Recently, a number of gyrokinetic global code s13–18,25,26 have been developed to simulate the low-n TAEs. For example, Mishchenko et al.15,16 use df particle code GYGLES, Lang et al.17,18 extended GEM code for the TAE simulations, and Lauber et al.25,26 developed a gyrokinetic eigenvalue code, LIGKA.

This paper is organized as follows. The gyrokinetic simulation model with uniform thermal plasma is described in Sec. II, the Alfve´n wave simulation in cylindrical geometry is presented in Sec. III, the toroidal simulation results of TAE excitation by antenna and fast ions are presented in Sec. IV, and Sec. V summarizes this work.

# II. GYROKINETIC SIMULATION MODEL

In this section, the electromagnetic gyrokinetic model used by GTC is described first. Then, the ideal MHD theory is recovered in the long wave-length limit. Next, the TAE dispersion relation is derived from the reduced equations. Finally, the TAE excitation by antenna is explained.

# A. Formulation for gyrokinetic simulation

The gyrokinetic equation used to describe the plasma in toroidal systems is expressed in 5D phase space (gyrocenter position X, magnetic moment l, and parallel velocity vjj)

$$
\left[ \frac {\partial}{\partial t} + \dot {\mathbf {X}} \cdot \nabla + \dot {v} _ {| |} \frac {\partial}{\partial v _ {| |}} - \mathcal {C} _ {\alpha} \right] f _ {\alpha} = 0, \tag {1}
$$

$$
\dot {\mathbf {X}} = v _ {| |} \frac {\mathbf {B}}{B _ {0}} + \mathbf {v} _ {E} + \mathbf {v} _ {c} + \mathbf {v} _ {g}, \tag {2}
$$

$$
\dot {v} _ {| |} = - \frac {1}{m _ {\alpha}} \frac {\mathbf {B} ^ {*}}{B _ {0}} \cdot (\mu \nabla B _ {0} + Z _ {\alpha} \nabla \phi) - \frac {Z _ {\alpha}}{m _ {\alpha} c} \frac {\partial A _ {| |}}{\partial t}, \tag {3}
$$

where index $\alpha = e , i , f$ stands for particle species of electron, thermal ion, and fast ion, respectively, $Z _ { \alpha }$ is the particle charge, $m _ { \alpha }$ is the particle mass, $\phi$ and $A _ { \parallel }$ are the gyroaveraged perturbation of electrostatic and vector potentials, ${ \bf B } _ { 0 } \equiv B _ { 0 } \hat { { \bf b } } _ { 0 }$ is the equilibrium magnetic field, $\mathbf { B } = \mathbf { B } _ { 0 } + \delta \mathbf { B }$ , $\mathbf { B } ^ { * } = \mathbf { B } _ { 0 } ^ { * } + \delta \mathbf { B } , \mathbf { B } _ { 0 } ^ { * } = \mathbf { B } _ { 0 } + \left( B _ { 0 } v _ { | | } / \Omega _ { \alpha } \right) \nabla \times \mathbf { b } _ { 0 } , \delta \mathbf { B } = \nabla \times \left( A _ { | | } \hat { \mathbf { b } } _ { 0 } \right)$ . The E  B drift $\mathbf { V } _ { E } .$ , the curvature drift $v _ { c }$ , and the grad-B drift are given by

$$
\mathbf {v} _ {E} = \frac {c \hat {\mathbf {b}} _ {0} \times \nabla \phi}{B _ {0}},
$$

$$
\mathbf {v} _ {c} = \frac {v _ {| |} ^ {2}}{\Omega_ {\alpha}} \nabla \times \hat {\mathbf {b}} _ {0},
$$

$$
\mathbf {v} _ {g} = \frac {\mu}{m _ {\alpha} \Omega_ {\alpha}} \hat {\mathbf {b}} _ {0} \times \nabla B _ {0}.
$$

In order to describe the properties of electrons for the mesoscale turbulence, GTC adopts the fluid-kinetic hybrid electron model, which consist of a dominant adiabatic part and a high-order kinetic response. The lowest order adiabatic part is used in this work to simulate the AEs, which is obtained by integrating the electron gyrokinetic equation in the driftkinetic limit and gives the continuity equation of the electron density

$$
\begin{array}{l} \frac {\partial \delta n _ {e}}{\partial t} + \mathbf {B} _ {0} \cdot \nabla \left(\frac {n _ {e 0} \delta u _ {e | |}}{B _ {0}}\right) + B _ {0} \mathbf {v} _ {E} \cdot \nabla \left(\frac {n _ {e 0}}{B _ {0}}\right) \\ - n _ {e 0} (\mathbf {v} _ {e *} + \mathbf {v} _ {E}) \cdot \frac {\nabla B _ {0}}{B _ {0}} = 0, \tag {4} \\ \end{array}
$$

where $\begin{array} { r } { \mathbf { v } _ { e * } = \hat { \mathbf { b } } _ { 0 } \times \nabla \big ( \delta P _ { e \parallel } + \delta P _ { e \perp } \big ) / ( n _ { e 0 } m _ { e } \Omega _ { e } ) , ~ \delta P _ { | | } = \int } \end{array}$ dv $\begin{array} { r } { m v _ { | | } ^ { 2 } \delta f _ { e } , \delta P _ { e \perp } = \int d \mathbf { v } \mu B _ { 0 } \delta f _ { e } , n _ { e 0 } = \int d \mathbf { v } f _ { e 0 } } \end{array}$ . The electron parallel fluid velocity in the above equation can be calculated by using the parallel Ampe\`re’s law

$$
n _ {e 0} e \delta u _ {| | e} = \frac {c}{4 \pi} \nabla_ {\perp} ^ {2} \delta A _ {| |} + \sum_ {\alpha = i, f} n _ {\alpha 0} Z _ {\alpha} \delta u _ {\alpha | |}. \tag {5}
$$

Here, the vector potential is obtained using the Faraday’s law

$$
\frac {\partial \delta A _ {| |}}{\partial t} = \nabla_ {| |} (\phi_ {\mathrm{eff}} - \phi) \equiv \nabla_ {| |} \phi_ {\mathrm{ind}}. \tag {6}
$$

The effective potential $\phi _ { \mathrm { e f f } }$ is calculated by integrating the leading order terms of $\omega / ( k _ { | | } v _ { | | } )$ in the electron gyrokinetic equation assuming the uniform electron density,

$$
\frac {e \phi_ {\mathrm{eff}} ^ {(0)}}{T _ {e}} = \frac {\delta n _ {e}}{n _ {e 0}}. \tag {7}
$$

This system is closed with the gyrokinetic Poisson’s equation

$$
\frac {Z _ {i} ^ {2} n _ {i}}{T _ {i}} (\phi - \tilde {\phi}) = \sum_ {\alpha = i, e, f} Z _ {\alpha} \delta n _ {\alpha}, \tag {8}
$$

where $\tilde { \phi }$ is the second gyrophase-averaged potential.

A more complete formulation with non-uniform thermal plasmas can be found in Ref. 27.

# B. Reduction to ideal MHD theory

We now show that the gyrokinetic simulation model retains ideal MHD modes, for example, TAE, by reducing our equations in the long wavelength limit and no parallel electric field, $\phi _ { \mathrm { e f f } } = 0$ . For uniform thermal plasmas, the linearized continuity equation (4) can be written

$$
\frac {\partial}{\partial t} \left(\frac {\delta n _ {e}}{n _ {e 0}}\right) + \mathbf {B} _ {0} \cdot \nabla \left(\frac {\delta u _ {e | |}}{B _ {0}}\right) = 0. \tag {9}
$$

The Possion equation (8) becomes

$$
\frac {c ^ {2}}{4 \pi e} \nabla_ {\perp} \cdot \left(\frac {1}{v _ {A} ^ {2}} \nabla_ {\perp} \phi\right) = \delta n _ {e}, \tag {10}
$$

where $v _ { A } = B _ { 0 } / \sqrt { 4 \pi m _ { i } n _ { i } }$ is the Alfve´n velocity. Applying $\nabla _ { \perp } ^ { 2 }$ operator on Eq. (6) gives

$$
\frac {1}{c} \frac {\partial}{\partial t} \left(\nabla_ {\perp} ^ {2} A _ {| |}\right) = - \nabla_ {\perp} ^ {2} \left(\hat {\mathbf {b}} _ {0} \cdot \nabla \phi\right). \tag {11}
$$

The inverse Ampe\`re’s law Eq. (5) reads

$$
\delta u _ {e | |} = c \frac {e}{T _ {e}} \lambda_ {D} ^ {2} \big (\nabla_ {\perp} ^ {2} A _ {| |} \big). \tag {12}
$$

The ion density and ion parallel velocity have been ignored in Eqs. (10) and (12), since the ion parallel current is much smaller than the electron parallel current. Equations (9)–(12) can be combined into an eigenmode equation:

$$
\frac {\partial^ {2}}{\partial t ^ {2}} \left[ \nabla_ {\perp} \cdot \left(\frac {1}{v _ {A} ^ {2}} \nabla_ {\perp} \phi\right) \right] - \mathbf {B} _ {0} \cdot \nabla \left[ \frac {1}{B _ {0}} \nabla_ {\perp} ^ {2} (\hat {\mathbf {b}} _ {0} \cdot \nabla \phi) \right] = 0. \tag {13}
$$

Finally, applying the Fourier transforms in time to the above equation, we arrive at

$$
\omega^ {2} \nabla_ {\perp} \cdot \left(\frac {1}{v _ {A} ^ {2}} \nabla_ {\perp} \phi\right) = - \mathbf {B} _ {0} \cdot \nabla \left[ \frac {1}{B _ {0}} \nabla_ {\perp} ^ {2} (\hat {\mathbf {b}} _ {0} \cdot \nabla \phi) \right], \tag {14}
$$

which recovers the ideal MHD equations.20

# C. TAE dispersion relation

Now, we consider perturbations with high toroidal mode number n and use $\delta \equiv \epsilon / n \sim \mathcal { O } ( k _ { | | } / k _ { \perp } )$ with $\epsilon = r / a$ as an expansion parameter to develop an asymptotic solution of Eq. (14). Employing the high-n ballooning mode representation, the perturbed quantities can be expressed as

$$
\phi (\Psi , \theta , \zeta) = \sum_ {l = - \infty} ^ {\infty} \bar {\phi} (\Psi , \theta - 2 \pi l, \zeta),
$$

where the coordinate system ðW; h; fÞ is adopted, the h domain of $\bar { \phi }$ extends from 1 to 1, 2pW is the poloidal flux between the magnetic axis and a constant W surface. The equilibrium magnetic field ${ \bf B } _ { 0 } = \nabla \alpha \times \nabla \Psi$ , and $\alpha = \zeta - q ( \Psi ) \theta$ is the magnetic field line label in a toroidal system. h and f are the generalized poloidal and toroidal angles with a period of 2p, and q is the safety factor and is a function of W only. In this coordinate system, $\mathbf { B } _ { 0 } \cdot \nabla \theta = \left( \nabla \alpha \times \nabla \Psi \right) \cdot \nabla \theta = \mathcal { I } ^ { - 1 } , \mathbf { B } _ { 0 } \cdot \nabla = \mathcal { I } ^ { - 1 } \partial _ { \theta }$ , and $\mathcal { T } = q ( \Psi ) \dot { R ^ { 2 } } / ( B _ { \zeta } ^ { ( 0 ) } R _ { 0 } ^ { 2 } )$ is the Jacobian. It is clear that Eq. (14) is satisfied by the perturbed quantities over an infinite range in h with no periodicity constrain. Then, we express $\bar { \phi }$ by the WKB representation,

$$
\bar {\phi} = \Phi (\Psi , \theta , \delta) \exp [ i \chi (\alpha , \Psi) ],
$$

where $\chi$ describes the rapid cross field variations and U is the slow variations along the field lines on the equilibrium scale, so that $\mathbf { B } \cdot \nabla \chi = 0$ . For an axisymmetric toroidal system, v is separable and can be expressed as $\begin{array} { r } { \chi = n \big ( \alpha + \int \theta _ { k } ( \Psi ) \mathrm { d } q \big ) } \end{array}$ , where $\theta _ { k }$ is to be determined by a higher-order radial nonlocal analysis. In the lowest order in d, Eq. (14) then reduce to a single second-order differential equations in h for every W and $\theta _ { k }$ . The final equation is given by

$$
\mathcal {J} ^ {- 1} \frac {\partial}{\partial \theta} \left[ \frac {| \nabla \alpha | ^ {2}}{\mathcal {J} B ^ {2}} \frac {\partial}{\partial \theta} \Phi \right] + \frac {\omega^ {2}}{v _ {A} ^ {2}} | \nabla \alpha | ^ {2} \Phi = 0. \tag {15}
$$

For the purpose of analytical studies, we consider an axisymmetric, large aspect ratio, low-b toroidal plasma with concentric, circular magnetic surfaces, which is used as the analytic equilibrium geometry. The generalized radius, poloidal, and toroidal angles are related to the geometrical radius and angles $( \tilde { r } , \tilde { \theta } , \tilde { \zeta } )$ through $\tilde { r } = r , \tilde { \theta } = \theta + \epsilon$ sin h, and $\tilde { \zeta } = \zeta .$ . Thus, the lab coordinate can be expressed as $x = ( R _ { 0 }$ þ r\~cos \~hÞ cos $\tilde { \zeta } , y = - ( R _ { 0 } + \tilde { r } \cos \tilde { \theta } )$ sin $\tilde { \zeta } , z = \tilde { r } \sin \tilde { \theta } .$ . Therefore, we have $| \nabla \alpha | ^ { 2 } = ( q ^ { \prime } \theta ) ^ { 2 } + ( q ^ { \prime } / r d \theta / d \theta _ { r } ) ^ { 2 } = q ^ { 2 } ( 1 + s ^ { 2 } \theta ^ { 2 } ) /$ $[ r ^ { 2 } ( 1 + \epsilon \cos \theta ) ^ { 2 } ]$ , where magnetic shear $s = q ^ { \prime } r ( 1 + \epsilon \cos \theta ) / q$ . Then, the above equation can be rewritten as

$$
\begin{array}{l} \frac {\partial}{\partial \theta} \left[ \frac {1 + s ^ {2} \theta^ {2}}{(1 + \epsilon \cos \theta) ^ {2}} \frac {\partial}{\partial \theta} \Phi \right] + \Omega^ {2} (1 + 4 \epsilon \cos \theta) \\ \times \frac {(1 + s ^ {2} \theta^ {2})}{(1 + \epsilon \cos \theta) ^ {2}} \Phi = 0. \\ \end{array}
$$

If we prescribe $A = ( 1 + s ^ { 2 } \theta ^ { 2 } ) / ( 1 + \epsilon \mathrm { c o s } \theta ) ^ { 2 }$ and $\Phi { = } A ^ { - 1 / 2 } \varphi .$ , the high-n ballooning equation, Eq. (15), then reduces to

$$
\frac {\partial^ {2} \varphi}{\partial \theta^ {2}} + \Omega^ {2} (1 + 4 \epsilon \cos \theta) \varphi + \left(\frac {\partial^ {2} A / \partial \theta^ {2}}{4 A ^ {2}}\right) \varphi = 0, \tag {16}
$$

where $\Omega = \omega / \omega _ { A } , \omega _ { A } = v _ { A } ^ { ( 0 ) } / q R _ { 0 } , v _ { A } ^ { ( 0 ) } = v _ { A } | _ { r = 0 } .$ . The last term is the origin for the TAE eigenmode. Without this term, Eq. (16) is the standard Mathieu’s equation, which holds a frequency gap in the Alfve´n continuum and the gap width is proportional to $2 \epsilon$ .

# D. Basic theory of TAE excitation by antenna

In Sec. II C, the dispersion relation for TAE can be obtained from Eq. (16), which has been verified by TAE simulations excited by initial perturbations.13 Now, we are going to discuss the eigenmode excitation by antenna, which provides a way to accurately determine the eigenfrequency, damping rate, and mode structure for the damped modes in the linear and nonlinear initial value code. In GTC, the antenna is implemented through an extra synthetic potential $\phi _ { \mathrm { a n t } }$ added to inductive potential $\phi _ { \mathrm { i n d } }$

$$
\phi_ {\text { ind }} = \phi_ {\text { eff }} - \phi + \phi_ {\text { ant }}
$$

then Eq. (14) becomes

$$
\begin{array}{l} \frac {\partial^ {2}}{\partial t ^ {2}} \left[ \nabla_ {\perp} \cdot \left(\frac {1}{v _ {A} ^ {2}} \nabla_ {\perp} \phi\right) \right] - \mathbf {B} _ {0} \cdot \nabla \\ \left[ \frac {1}{B _ {0}} \nabla_ {\perp} ^ {2} (\hat {\mathbf {b}} _ {0} \cdot \nabla (\phi - \phi_ {\mathrm{ant}})) \right] = 0. \tag {17} \\ \end{array}
$$

Suppose that a standing sinusoidal signal is loaded on the antenna at time $t = 0$ ,

$$
\phi_ {\text { ant }} = \bar {\phi} _ {\text { ant }} (\Psi , \theta , \zeta) \cos (\omega_ {\text { ant }} t),
$$

and potential $\phi$ can be separated into spacial and temporal components $\phi = \phi _ { s } ( \Psi , \theta , \zeta ) \phi _ { t } ( t )$ . Here, the antenna drive frequency $\omega _ { \mathrm { a n t } }$ is chosen close to an particular eigenfrequency $\omega _ { E }$ of Eq. (17). Then, applying the Laplace transform to the above equation, we have

$$
\begin{array}{l} \Phi_ {t} = \frac {p \phi_ {t} (+ 0) + \phi_ {t ^ {\prime}} (+ 0)}{(p ^ {2} + \omega_ {E} ^ {2})} \\ + S (\Psi , \theta , \zeta) \frac {\omega_ {\mathrm{ant}}}{(p ^ {2} + \omega_ {\mathrm{ant}} ^ {2}) (p ^ {2} + \omega_ {E} ^ {2})}, \\ \end{array}
$$

where $\Phi _ { t }$ is the Laplace transform of $\phi _ { t } , S ( \Psi , \theta , \zeta )$ represents the spacial dependence. The inverse Laplace transform gives

$$
\phi_ {t} = \left\{ \begin{array}{c c} \phi_ {t} (+ 0) \cos (\omega_ {E} t) + \omega_ {E} ^ {- 1} \phi_ {t} ^ {\prime} (+ 0) \sin (\omega_ {E} t) + \frac {S (\Psi , \theta , \zeta)}{2 \omega_ {E} ^ {2}} (\sin (\omega_ {E} t) - \omega_ {E} t \cos (\omega_ {E} t)), & \omega_ {\text {ant}} = \omega_ {E} \\ \phi_ {t} (+ 0) \cos (\omega_ {E} t) + \omega_ {E} ^ {- 1} \phi_ {t} ^ {\prime} (+ 0) \sin (\omega_ {E} t) + \frac {S (\Psi , \theta , \zeta)}{\omega_ {E} ^ {2} - \omega_ {\text {ant}} ^ {2}} \left(\sin (\omega_ {\text {ant}} t) - \frac {\omega_ {\text {ant}}}{\omega_ {E}} \sin (\omega_ {E} t)\right), & \omega_ {\text {ant}} \neq \omega_ {E}. \end{array} \right. \tag {18}
$$

In the first scenario, the antenna drive frequency equals to the eigenfrequency, which corresponds to a linearly growing mode with respect to time, with a frequency $\omega _ { \mathrm { E } }$ . However, in the second scenario, the antenna frequency is different from the eigenfrequency, and the corresponding mode is purely oscillating waves, which contains both the drive frequency $\omega _ { \mathrm { a n t } }$ and the eigen-frequency $\omega _ { \mathrm { E } } .$ .

# III. ALFVE´ N EIGENMODE SIMULATIONS IN CYLINDRICAL GEOMETRY

The electromagnetic capability is first demonstrated by shear Alfve´n continuum spectrum in Fig. 1, where a initial perturbation is applied to the adiabatic electron density $\delta n _ { e }$ with a given mode number $m / n = 8 / 5$ . We uses a screw pinch in this simulation with a linear safety factor $q = 1 . 0 + r / a$ and a constant magnetic shear $s = 0 . 2$ in the cylindrical geometry. The stars in Fig. 1 are the Alfve´n frequency measured at different radial locations in the simulation, while the solid line is the theoretical prediction $\omega = | k _ { | | } v _ { A } | \propto | ( n$ $- m / q ) |$ , where the vertical axis is normalized with the local Alfve´n frequency $\omega _ { \mathrm { A } }$ at $r = 0 . 5 a$ .

# IV. TAE EXCITATIONS BY ANTENNA

The electromagnetic capability is further demonstrated in toroidal simulation by TAE excitations using an external synthetic antenna. The eigenmode frequency, mode structure, and TAE gap size can be precisely measured in our simulation.

To recover the basic fluid properties of TAE, kinetic effects of the background thermal ions and electrons have been suppressed in the simulations in this section.

For low toroidal mode number n, the TAE mode frequency is determined by the breaking of shear Alfve´n continuum spectra. Given a toroidal number n, the coupling between adjacent poloidal harmonics of Alfve\`n waves causes a frequency gap in the continuous spectra. The radial position r corresponding to a frequency gap is determined by the safety factor profile and toroidal/poloidal mode numbers. In our simulations, the inverse aspect ratio is 0.15 at $r = 0 . 5 \ a ,$ safety factor has a linear profile $q = 1 . 0 + r / a ,$ and the toroidal mode number is chosen as $n = 5 .$ . At $r = 0 . 5 a$ , $m = 7$ and $m = 8$ modes have the same $| k _ { | | } | = | n - m / q | / R$ and form the local TAE gap. The TAE eigenfrequency can be determined by the spectrum of vector potential, which is dominated by the antenna drive frequency, the upper accumulating frequency, the lower accumulating frequency, and the TAE frequency. The TAE frequency moves from right above the lower accumulating point up to the middle of the gap when magnetic shear increases. Therefore, depending on the magnetic shear, the TAE frequency and the lower accumulating point may not be well separated. In our simulation, the magnetic shear is s ¼ 0.2, so the TAE frequency and the lower accumulating frequency is too close to be distinguished.

![](images/8b9e01b382b44df0f351ac82c566d6378dd5c4a044fa24113dcf19ee5b06dcad.jpg)

<details>
<summary>line</summary>

| r/a  | ω/ωA |
| ---- | ---- |
| 0.3  | 3.5  |
| 0.4  | 2.2  |
| 0.5  | 1.1  |
| 0.6  | 0.0  |
| 0.7  | 0.9  |
| 0.8  | 1.8  |
</details>

FIG. 1. Shear Alfve´n frequency vs radial positions in cylindrical geometry in long wave-length limit. $\omega _ { A }$ is the local Alfve´n frequency at $r = 0 . 5 a$ .

The TAE is first excited by an antenna with a frequency right in the middle of the TAE gap, $\omega _ { \mathrm { a n t } } = \omega _ { \mathrm { A } } = v _ { A } / ( 2 q R )$ , see Fig. 2. The upper panel is the spectrum of the antenna, the middle is the spectrum of the response vector potential $A _ { \parallel } ,$ and the lower is the time history of $A _ { | | } .$ . In the response vector potential, two dominating frequencies other than the antenna frequency are the upper accumulating frequency, and the TAE frequency (lower accumulating point), respectively. This is held naturally by Eq. (11) for an ideal MHD case, where $E _ { | | } = 0$ and $A _ { | | } \propto \nabla _ { | | } \phi \propto \partial _ { \theta } \phi$ for a standing wave.

Next, the antenna’s frequency is set to the TAE frequency, $\omega _ { \mathrm { a n t } } = \omega _ { \mathrm { T A E } }$ . In this scenario, Fig. 3, the only dominate frequency in the response $A _ { \parallel }$ is the TAE eigenfrequency, and as predicted by the analytic theory, the time history of vector potential $A _ { \parallel }$ grows linearly with time because of the

![](images/eec621b7f6e568bf7abbc3c33444d16d0a2072d8b543b51ab18999e231ee8b81.jpg)  
FIG. 2. Spectra of Alfve´n waves excited by external drive: $\phi _ { \mathrm e x t }$ (upper panel), $A _ { \parallel }$ (middle), and time history of $A _ { \parallel }$ (lower).

![](images/d8fd616f5fd116336fc72ac4acae2ab6774e37794301812a25a098fef3b683da.jpg)  
FIG. 3. Spectrum of external drive (upper panel), response $A _ { \parallel }$ (middle), and time history of $A _ { \parallel }$ (lower), where $\omega _ { e x t } = \omega _ { T A E }$ .

weak damping. As shown in Eq. (18), the width of the peaks in Fig. 3 depends on the eigen-frequencies, the driving frequency, and the number of oscillations used to calculate the mode frequency in the simulation. If damping mechanism is included in the simulation, the damping rate of the system affects the peak width as well. The mode structure is shown in Fig. 4, where the upper panel is that of the vector potential $A _ { | | }$ and the lower is the electrostatic potential $\phi .$ It is evident that the electrostatic potential shows a ballooning structure, while the vector potential shows an anti-ballooning structure.

The dominant upper accumulating frequency and TAE eigenfrequency in Fig. 2 can be used to estimate the TAE gap size. Fig. 5 shows the gap size dependence on the local aspect ratio -, where the stars are simulation results for $\epsilon = 0 . 0 5$ , 0.1, 0.15, 0.2, respectively. The frequency has been normalized using the Alfve´n frequency $\omega _ { A E } = v _ { A } / ( 2 q R )$ . The upper and lower frequencies are fitted with solid and dotted lines, respectively, which shows a clear linear dependence to aspect ratio: $\omega / \omega _ { T A E } = 1 \pm 1 . 3 5 \epsilon$ . This gap size is slightly bigger than the theory predictions in Sec. II, where we employed a simplified model and the third term in Eq. (16) is committed.

# V. TAE EXCITATIONS BY FAST IONS

The MHD capability of gyrokinetic particle simulation is further established by the TAE excitations using fast ions.

In this section, the aspect ratio is chosen to be ${ a / R _ { 0 } }$ $= 0 . 3$ (a and $R _ { 0 }$ are the minor and major radius of tokamak, respectively). The fast ions are loaded with a Maxwellian distribution that holds the following on-axis parameters: $v _ { f } = v _ { A } , n _ { f 0 } / n _ { e 0 } = 0 . 0 7 , a = 8 0 \rho _ { f } , k _ { \theta } \rho _ { f } = 0 . 2 , \beta _ { e } = 4 \pi n _ { 0 } T _ { e } /$ $\dot { B } _ { 0 } ^ { 2 } = 0 . 1 \dot { 2 } 5 , T _ { f } = 1 6 T _ { e }$ , where $v _ { f }$ is the thermal velocity of the fast ions. The density gradient of fast ions peak at $r = 0 . 5 a$ and $q = 1 . 5$ surface such that two adjacent harmonics, $m = 7$ and $m = 8$ , dominate the $n = 5$ mode. In the following part, the m ¼ 8 TAE harmonics of the $n = 5$ mode is used as an example to investigate the linear TAE properties excited by fast ions.

![](images/721118f7911900c8445dbd3a25fa55bc9f394fba3aca58bc5eedb8ad84b06755.jpg)

<details>
<summary>contour</summary>

| x       | y       | value  |
| ------- | ------- | ------ |
| 0.85    | 0.05    | 0.85   |
| 0.87    | 0.03    | 0.87   |
| 0.89    | 0.01    | 0.89   |
| 0.91    | -0.01   | 0.91   |
| 0.93    | -0.03   | 0.93   |
| 0.95    | -0.05   | 0.95   |
| 0.97    | -0.07   | 0.97   |
| 0.99    | -0.09   | 0.99   |
| 1.01    | -0.11   | 1.01   |
| 1.03    | -0.13   | 1.03   |
| 1.05    | -0.15   | 1.05   |
| 1.07    | -0.17   | 1.07   |
| 1.09    | -0.19   | 1.09   |
| 1.11    | -0.21   | 1.11   |
| 1.13    | -0.23   | 1.13   |
| 1.15    | -0.25   | 1.15   |
| 1.17    | -0.27   | 1.17   |
| 1.19    | -0.29   | 1.19   |
| 1.21    | -0.31   | 1.21   |
| 1.23    | -0.33   | 1.23   |
| 1.25    | -0.35   | 1.25   |
| 1.27    | -0.37   | 1.27   |
| 1.29    | -0.39   | 1.29   |
| 1.31    | -0.41   | 1.31   |
| 1.33    | -0.43   | 1.33   |
| 1.35    | -0.45   | 1.35   |
| 1.37    | -0.47   | 1.37   |
| 1.39    | -0.49   | 1.39   |
| 1.41    | -0.51   | 1.41   |
| 1.43    | -0.53   | 1.43   |
| 1.45    | -0.55   | 1.45   |
| 1.47    | -0.57   | 1.47   |
| 1.49    | -0.59   | 1.49   |
| 1.51    | -0.61   | 1.51   |
| 1.53    | -0.63   | 1.53   |
| 1.55    | -0.65   | 1.55   |
| 1.57    | -0.67   | 1.57   |
| 1.59    | -0.69   | 1.59   |
| 1.61    | -0.71   | 1.61   |
| 1.63    | -0.73   | 1.63   |
| 1.65    | -0.75   | 1.65   |
| 1.67    | -0.77   | 1.67   |
| 1.69    | -0.79   | 1.69   |
| 1.71    | -0.81   | 1.71   |
| 1.73    | -0.83   | 1.73   |
| 1.75    | -0.85   | 1.75   |
| 1.77    | -0.87   | 1.77   |
| 1.79    | -0.89   | 1.79   |
| 1.81    | -0.91   | 1.81   |
| 1.83    | -0.93   | 1.83   |
| 1.85    | -0.95   | 1.85   |
| 1.87    | -0.97   | 1.87   |
| 1.89    | -0.99   | 1.89   |
| 1.91    | -0.98   | 1.88   |
| 1.93    | -0.96   | 1.86   |
| 1.95    | -0.94   | 1.84   |
| 1.97    | -0.92   | 1.82   |
| 1.99    | -0.90   | 1.80   |
| 2.01    | -0.88   | 1.78   |
| 2.03    | -0.86   | 1.76   |
| 2.05    | -0.84   | 1.74   |
| 2.07    | -0.82   | 1.72   |
| 2.09    | -0.80   | 1.70   |
| 2.11    | -0.78   | 1.68   |
| 2.13    | -0.76   | 1.66   |
| 2.15    | -0.74   | 1.64   |
| 2.17    | -0.72   | 1.62   |
| 2.19    | -0.70   | 1.60   |
| 2.21    | -0.68   | 1.58   |
| 2.23    | -0.66   | 1.56   |
| 2.25    | -0.64   | 1.54   |
| 2.27    | -0.62   | 1.52   |
| 2.29    | -0.60   | 1.50   |
| 2.31    | -0.58   | 1.48   |
| 2.33    | -0.56   | 1.46   |
| 2.35    | -0.54   | 1.44   |
| 2.37    | -0.52   | 1.42   |
| 2.39    | -0.50   | 1.40   |
| 2.41    | -0.48   | 1.38   |
| 2.43    | -0.46   | 1.36   |
| 2.45    | -0.44   | 1.34   |
| 2.47    | -0.42   | 1.32   |
| 2.49    | -0.40   | 1.30   |
| 2.51    | -0.38   | 1.28   |
| 2.53    | -0.36   | 1.26   |
| 2.55    | -0.34   | 1.24   |
| 2.57    | -0.32   | 1.22   |
| 2.59    | -0.30   | 1.20   |
| 2        | nan     | nan    |
The provided code generates a contour plot of the contour values based on the x and y axes in the provided table (e.g., 'x' = x^T / 'y') for each contour in the scatter plot (contour lines). The contour values are calculated using the formula `np(x)²` and the standard deviation of the contour lines.
</details>

![](images/6febae16e9911a030cfe7d510a143cc3ae16f26b5b7a475766304981e0c1e7b7.jpg)  
FIG. 4. (Color) Poloidal mode structure of vector potential $A _ { \parallel }$ (upper panel) and electrostatic potential / (lower), where $\omega _ { e x t } = \omega _ { T A E } .$ .

![](images/ae64d3d9fa7608497e7b44abb109a5bbba22fa0f26eed5c1e120f96ab395e815.jpg)

<details>
<summary>line</summary>

| ε    | ω/ωA (solid line) | ω/ωA (dotted line) |
| ---- | ----------------- | ------------------ |
| 0.05 | 1.05              | 0.95               |
| 0.10 | 1.15              | 0.88               |
| 0.15 | 1.25              | 0.80               |
| 0.20 | 1.35              | 0.75               |
</details>

FIG. 5. TAE gap with respect to local inverse aspect ratio -. The points are the pair of dominant TAE eigenfrequency and the upper accumulating frequency.

![](images/2c78059ad9fc8721fb23ebb083c442b0570015f876a6af37de329433cd2e4387.jpg)

<details>
<summary>line</summary>

| time | mode history | mode spectrum |
|------|--------------|---------------|
| 0    | 0.000        | 0.0           |
| 200  | 0.000        | 0.0           |
| 400  | 0.000        | 1.0e-5        |
| 600  | 0.002        | 0.0           |
| 800  | 0.007        | 0.0           |
| 1000 | 0.010        | 0.0           |
</details>

FIG. 6. (Color online) Time history of TAE mode amplitude of vector potential $A _ { | | }$ (upper panel) and spectrum of $A _ { \parallel }$ (lower panel), where the dominate frequency is the TAE frequency. Here, the mode number is m ¼ 8 and $n = 5 .$ .

As shown in Fig. 6, the fast ion excited TAE mode grows exponentially, with a growth rate of $\gamma / \omega _ { \mathrm { T A E } } \sim 6 \%$ , while the theory prediction12 gives a growth rate of $\gamma / \omega _ { \mathrm { A } }$ $= 8 \%$ . The imaginary part of the mode is $\pi / 2$ leading the real part in phase, which means that this wave is a traveling wave and propagates in the fast ion diamagnetic direction. The mode frequency is slightly lower than the antenna result in Sec. III due to the nonperturbative kinetic contributions from the fast ions. The mode structure, Figs. 7 and 8, of TAE excited by fast ions shows a clear radial symmetry breaking when comparing with that excited by antenna, which is due to the nonperturbative kinetic effects of fast ions. The radial structure of the ballooning mode is determined by the radial eigenmode equation. In the local 1D theory, the ballooning mode has no radial structure (i.e., $k _ { r } = 0$ at a poloidal angle $\boldsymbol { \theta } = \boldsymbol { \theta } _ { k } )$ because of the radial symmetry (Fig. 4). Any breaking of the radial symmetry, i.e., radial variations of pressure gradient and $E _ { r }$ etc., leads to the radial dependence of $\theta _ { k }$ (ballooning angle). Then, the radial mode structure can be twisted (Fig. 7) and a 2D global eigenmode theory28 is needed to solve the radial mode structure.

![](images/5480a1621dac811fb31e90b503a889b54b181e213a40dd59a964e8052b635f2e.jpg)

![](images/59802c3d18164babf2f2afae53c030eb17afcabeea0dcc230408f25b4362a704.jpg)  
FIG. 7. (Color) Poloidal mode structure of vector potential $A _ { \parallel }$ (upper panel), and electrostatic potential / (lower), where the TAE is excited by fast ions.

# VI. SUMMARY

In summary, the MHD capability of gyrokinetic particle simulation has been verified through the simulations for the shear Alfve´n eigenmodes in cylindrical and tokamak geometries by the GTC. A synthetic antenna is implemented in GTC to provide a way to precisely measure the eigenmode frequency, damping rate and mode structures. The Alfve´n eigenmode simulation in cylindrical geometry is verified, where the measured shear Alfve´n eigen-frequency dependence on the radial position agrees with the theoretical predictions. The antenna excitation provides the verifications of the TAE mode frequency, gap width, and mode structure. The measured gap size shows a linear dependence on the local aspect ratio. The TAE mode structure excited by fast ions shows a significant radial symmetry breaking relative to the antenna excitation due to the nonperturbative contributions from the fast ions. Through these verifications, we demonstrated that the shear Alfve´n modes can be treated accurately with the gyrokinetic PIC method.

![](images/40dc58e72cf266824dea3427fbcc9d060a458ef01d0cbd290fcf3e228622ac31.jpg)

<details>
<summary>line</summary>

| x    | m=6   | m=7   | m=8   | m=9   |
|------|-------|-------|-------|-------|
| 0.0  | 0.0   | 0.0   | 0.0   | 0.0   |
| 0.2  | -5.0  | -2.0  | 1.0   | 0.5   |
| 0.4  | -15.0 | 30.0  | 5.0   | 2.0   |
| 0.6  | -5.0  | -30.0 | -35.0 | 30.0  |
| 0.8  | 0.0   | 0.0   | 5.0   | 10.0  |
| 1.0  | 0.0   | 0.0   | 0.0   | 0.0   |
</details>

![](images/22e672e47619770d078e9d8554074665b4804ca24c9bf2f2860e8c26bf948ac5.jpg)

<details>
<summary>line</summary>

| r/a   | m=6  | m=7  | m=8  | m=9  |
|-------|------|------|------|------|
| 0.2   | 0    | 0    | 0    | 0    |
| 0.3   | 0    | 10   | 0    | 0    |
| 0.4   | 0    | 40   | 0    | 0    |
| 0.5   | 0    | 20   | 15   | 0    |
| 0.6   | 0    | 0    | 55   | 0    |
| 0.7   | 0    | 0    | 30   | 0    |
| 0.8   | 0    | 0    | 10   | 0    |
| 0.9   | 0    | 0    | 0    | 0    |
</details>

FIG. 8. (Color) Radial profiles of m-harmonics of vector potential $A _ { | | }$ (upper panel) and electrostatic potential / (lower), for the n ¼ 5 mode. Here, TAE is excited by fast ions.

# ACKNOWLEDGMENTS

We would like to thank L. Chen and Y. Nishimura for useful discussions. This work was supported by the US Department of Energy (DOE) SciDAC GSEP center, National Natural Science Foundation of China, National Basic Research Program of China, and Nation Special Research Program of China for ITER. Simulations used supercomputers at NERSC and ORNL.

1 C. Z. Cheng, L. Chen, and M. S. Chance, Ann. Phys. 161, 21 (1985).   
2 W. Horton, Rev. Mod. Phys. 71, 735 (1999).   
3 A. B. Rechester and M. N. Rosenbluth, Phys. Rev. Lett. 40, 38 (1978).   
4 W. W. Heidbrink and G. J. Sadler, Nucl. Fusion 34, 535 (1994).   
5 L. Chen, Phys. Plasmas 1, 1519 (1994).   
6 S. J. Zweben, R. V. Budny, D. S. Darrow, S. S. Medley, R. Nazikian, B. C. Stratton, E. J. Synakowski, and G. Taylor for the TFTR Group, Nucl. Fusion 40, 91 (2000).   
7 G. Manfredi and R. O. Dendy, Phys. Rev. Lett. 76, 4360 (1996).   
8 W. Zhang, Z. Lin, and L. Chen, Phys. Rev. Lett. 101, 095001 (2008).   
9 W. Zhang, V. Decyk, I. Holod, Y. Xiao, Z. Lin, and L. Chen, Phys. Plasmas 17, 055902 (2010).   
10W. W. Heidbrink, M. Murakami, J. M. Park, C. C. Petty, M. A. Van Zeeland, J. H. Yu, and G. R. McKee, Plasma Phys. Controlled Fusion 51, 32 (2009).   
11W. W. Heidbrink, J. M. Park, M. Murakami, C. C. Petty, C. Holcomb, and M. A. Van Zeeland, Phys. Rev. Lett. 103, 4 (2009).   
12G. Y. Fu and J. W. Van Dam, Phys. Fluids B 1, 1949 (1989).   
13Y. Nishimura, Z. Lin, and W. X. Wang, Phys. Plasmas 14, 042503 (2007).   
14Y. Nishimura, Phys. Plasmas 16, 030702 (2009).   
15A. Mishchenko, R. Hatzky, and A. Konies, Phys. Plasmas 15, 112106 (2008).   
16A. Mishchenko, A. Konies, and R. Hatzky, Phys. Plasmas 16, 082105 (2009).   
17J. Y. Lang, Y. Chen, S. E. Parker, and G. Y. Fu, Phys. Plasmas 16, 102101 (2009).   
18Y. Chen, S. E. Parker, J. Lang, and G. Y. Fu, Phys. Plasmas 17, 102101 (2010).   
19H. L. Berk, D. N. Borba, B. N. Breizman, S. D. Pinches, and S. E. Sharapov, Phys. Rev. Lett. 87, 4 (2001).   
20W. J. Deng, Z. H. Lin, I. Holod, X. Wang, Y. Xiao, and W. L. Zhang, Phys. Plasmas 17, 112504 (2010).   
21W. W. Heidbrink, E. J. Strait, M. S. Chu, and A. D. Turnbull, Phys. Rev. Lett. 71, 855 (1993).   
22W. W. Heidbrink, E. Ruskov, E. M. Carolipio, J. Fang, M. A. van Zeeland, and R. A. James, Phys. Plasmas 6, 1147 (1999).   
23H. S. Zhang, Z. Lin, I. Holod, X. Wang, Y. Xiao, and W. L. Zhang, Phys. Plasmas 17, 112505 (2010).   
24Z. Lin, T. S. Hahm, W. W. Lee, W. M. Tang, and R. B. White, Science 281, 1835 (1998).   
25P. Lauber, S. Gunter, and S. D. Pinches, Phys. Plasmas 12, 6 (2005).   
26P. Lauber, S. Gunter, A. Konies, and S. D. Pinches, J. Comput. Phys. 226, 447 (2007).   
27I. Holod, W. L. Zhang, Y. Xiao, and Z. Lin, Phys. Plasmas 16, 122307 (2009).   
28F. Romanelli and F. Zonca, Phys. Fluids B 5, 4081 (1993).