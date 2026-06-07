# Gyrokinetic simulation model for kinetic magnetohydrodynamic processes in magnetized plasmas

To cite this article: W. Deng  2012  52 023005

View the article online for updates and enhancements.

# You may also like

Quantifying the role of higher orderneoclassical corrections to gyrokinetics in tokamak plasmas A V Dudkovskaia, J W Connor, D Dickinson et al.

Dynamics of reversed shear Alfvéneigenmode and energetic particles during current ramp-up Tao Wang, Zhiyong Qiu, Fulvio Zonca et al.

Computation of turbulence in magneticallyconfined plasmas Bruce D Scott

# Gyrokinetic simulation model for kinetic magnetohydrodynamic processes in magnetized plasmas

W. Deng1, Z. Lin1,2,a and I. Holod1

1 Department of Physics and Astronomy, University of California, Irvine, CA 92697, USA   
2 Fusion Simulation Center, Peking University, Beijing 100871, People’s Republic of China

E-mail: zhihongl@uci.edu

Received 17 October 2011, accepted for publication 16 December 2011

Published 12 January 2012

Online at stacks.iop.org/NF/52/023005

# Abstract

A nonlinear gyrokinetic simulation model incorporating equilibrium current has been formulated for studying kinetic magnetohydrodynamic processes in magnetized plasmas. This complete formulation enables gyrokinetic simulation of both pressure-gradient-driven and current-driven instabilities as well as their nonlinear interactions in multiscale simulations. The gyrokinetic simulation model recovers the ideal magnetohydrodynamic theory in the linear long wavelength regime including ideal and kinetic ballooning modes, kink modes and shear Alfven waves. The ´ implementation of this model in the global gyrokinetic particle code has been verified for the simulation of the effects of equilibrium current on the reversed shear Alfven eigenmode in tokamaks. ´

# 1. Introduction

Gyrokinetic simulation is useful for studying drift wave instabilities and kinetic magnetohydrodynamic (MHD) modes, such as interchange modes, kink modes and shear Alfven´ waves excited by energetic particles, where kinetic effects are important. With a recent electromagnetic upgrade [1], the global gyrokinetic toroidal code (GTC) [2] has been successfully applied to the simulations of various Alfven eigenmodes in tokamaks including toroidal Alfv ´ en´ eigenmodes (TAEs) [3], reversed shear Alfven eigenmodes ´ (RSAEs) [4] and beta-induced Alfven eigenmodes (BAEs) ´ [5]. Previous gyrokinetic simulations treat only pressuredriven instabilities. In this work we further extend the formulation of the gyrokinetic simulation model in GTC to include equilibrium current, which affects the existence condition of RSAE [4, 6] and excites current-driven modes such as the kink mode [7]. Nonlinear electron effects are also added in the electron continuity equation [1], which enables fully nonlinear electromagnetic simulations. In the linear and long wavelength limit, this gyrokinetic formulation is shown to reduce to the ideal MHD theory. The implementation of the equilibrium current is verified in RSAE simulations by comparing with the analytic theory.

This paper first presents the nonlinear gyrokinetic formulation with equilibrium current in section 2. Then the

formulation in the linear long wavelength limit is shown to reduce to the ideal MHD theory in section 3. The verification of the implementation of the equilibrium current in RSAE simulations is shown in section 4. The conclusions are given in section 5.

# 2. Nonlinear gyrokinetic formulation with equilibrium current

In this gyrokinetic formulation used in GTC, the ions are described by the gyrokinetic equation [8]. Although GTC can do both δf and full-f simulations, in this work only δf simulation is considered. With quantities decomposed into equilibrium and perturbed components, and the parallel perturbed magnetic field δB ignored for low-β plasmas, the gyrokinetic equation reads

$$
\left(\partial_ {t} + \dot {\boldsymbol {X}} \cdot \nabla + \dot {v} _ {\parallel} \partial_ {v _ {\parallel}}\right) \left[ f _ {0} (\boldsymbol {X}, \mu , v _ {\parallel}) + \delta f (\boldsymbol {X}, \mu , v _ {\parallel}, t) \right] = 0, \tag {1}
$$

$$
\dot {\boldsymbol {X}} = v _ {\parallel} \frac {\boldsymbol {B} _ {0} + \langle \delta \boldsymbol {B} \rangle_ {\mathrm{c}}}{B _ {0}} + \underbrace {\frac {c \boldsymbol {b} _ {0} \times \nabla \langle \phi \rangle_ {\mathrm{c}}}{B _ {0}}} _ {\langle \boldsymbol {v} _ {E} \rangle_ {\mathrm{c}}} + \underbrace {\frac {v _ {\parallel} ^ {2}}{\Omega} \nabla \times \boldsymbol {b} _ {0}} _ {\boldsymbol {v} _ {\mathrm{c}}}
$$

$$
+ \underbrace {\frac {\mu}{m \Omega} \boldsymbol {b} _ {0} \times \nabla B _ {0}} _ {v _ {\mathrm{g}}}, \tag {2}
$$

$$
\begin{array}{l} \dot {v} _ {\parallel} = - \frac {1}{m} \frac {\boldsymbol {B} _ {0} + \frac {B _ {0} v _ {\parallel}}{\Omega} \nabla \times \boldsymbol {b} _ {0} + \langle \delta \boldsymbol {B} \rangle_ {\mathrm{c}}}{B _ {0}} \cdot (\mu \nabla B _ {0} + Z \nabla \langle \phi \rangle_ {\mathrm{c}}) \\ - \frac {Z}{m c} \partial_ {t} \langle A _ {\parallel} \rangle_ {c}, \tag {3} \\ \end{array}
$$

where $f _ { 0 }$ and $\delta f$ denote the equilibrium and the perturbed distribution function, respectively; X, v, µ, m, Z and  denote the gyro-centre position, the parallel velocity, the magnetic moment, the mass, the electric charge and the cyclotron angular frequency, respectively; $B _ { 0 } ,$ , δB, $\phi$ and $A _ { \parallel }$ denote the equilibrium and the perturbed magnetic field, the electrostatic potential and the parallel vector potential, respectively; $b _ { 0 } \equiv B _ { 0 } / B _ { 0 } ; v _ { E } , v _ { c }$ and $v _ { \mathrm { g } }$ denote the $\mathbfcal { E } \times \mathbfcal { B }$ drift velocity, the curvature drift velocity and the grad-B drift velocity, respectively; c and t denote the light speed and the time, respectively;

$$
\langle \cdot \rangle_ {\mathrm{c}} \equiv \int \frac {\mathrm{d} \vartheta_ {\mathrm{c}}}{2 \pi} \mathrm{d} x \delta (X + \rho - x) \tag {4}
$$

denotes gyro-averaging with $\vartheta _ { \mathrm { c } }$ , x and $\rho$ being the gyro-phase angle, the particle position and the gyro-radius vector. Here zero equilibrium electric field $( \phi _ { 0 } = 0 )$ ) and time-independent equilibrium magnetic field $( \partial _ { t } A _ { \parallel 0 } = 0 )$ are assumed, so φ and $A _ { \parallel }$ are used to denote the perturbed potentials including the zonal and nonzonal components:

$$
\phi = \phi_ {0 0} + \delta \phi , \quad A _ {\parallel} = A _ {\parallel 0 0} + \delta A _ {\parallel}, \tag {5}
$$

where φ00 and $\scriptstyle A _ { \parallel 0 0 }$ are zonal components, and δφ and $\delta A _ { \parallel }$ are nonzonal components.

The electromagnetic field is described by the gyrokinetic Poisson equation [9] and Ampere’s law [ \` 1]:

$$
\frac {Z _ {\mathrm{i}} ^ {2} n _ {\mathrm{i}}}{T _ {\mathrm{i}}} (\phi - \tilde {\phi}) = \sum_ {\alpha = \mathrm{i}, \mathrm{e}} Z _ {\alpha}   \delta n _ {\alpha}, \tag {6}
$$

$$
- \frac {c}{4 \pi} \nabla_ {\perp} ^ {2} A _ {\parallel} = \sum_ {\alpha = \mathrm{i}, \mathrm{e}} \delta J _ {\parallel \alpha}, \tag {7}
$$

where for the ion species [10],

$$
\delta \tilde {\phi} (\boldsymbol {x}, t) = \frac {1}{n _ {\mathrm{i}}} \int_ {\boldsymbol {X} \rightarrow \boldsymbol {x}} \mathrm{d} \boldsymbol {v} f _ {\mathrm{i}} (\boldsymbol {X}, \mu , v _ {\parallel}, t) \langle \delta \phi \rangle_ {\mathrm{c}} (\boldsymbol {X}, t), \tag {8}
$$

$$
\delta n _ {\mathrm{i}} (\boldsymbol {x}, t) = \int_ {X \rightarrow x} \mathrm{d} \boldsymbol {v} \delta f _ {\mathrm{i}} (X, \mu , v _ {\parallel}, t), \tag {9}
$$

$$
\delta J _ {\parallel \mathrm{i}} (\boldsymbol {x}, t) = \int_ {\boldsymbol {X} \rightarrow \boldsymbol {x}} \mathrm{d} \boldsymbol {v} Z _ {\mathrm{i}} v _ {\parallel} \delta f _ {\mathrm{i}} (\boldsymbol {X}, \mu , v _ {\parallel}, t). \tag {10}
$$

Here the integral symbol represents the integral over the gyrocentre velocity space and the transformation between the gyrocentre and the particle coordinates:

$$
\int_ {X \rightarrow x} \mathrm{d} v \equiv \int \frac {2 \pi B _ {0}}{m} \mathrm{d} \mu \mathrm{d} v _ {\parallel} \int \frac {\mathrm{d} \vartheta_ {\mathrm{c}}}{2 \pi} \mathrm{d} X \delta (X + \rho - x). \tag {11}
$$

For electrons, the particle position and the gyro-centre position are not distinguished because of their small gyro-radii $( k _ { \perp } \rho _ { \mathrm { e } } \ll 1$ , where $k _ { \perp } = | \nabla _ { \perp } | )$ in the drift-kinetic limit, so their density and current are simply just $( Z _ { \mathrm { e } } = - e ) \colon$

$$
\delta n _ {\mathrm{e}} = \int_ {\mathrm{GC}} \mathrm{d} v \delta f _ {\mathrm{e}}, \tag {12}
$$

$$
\delta J _ {\parallel \mathrm{e}} = - e \int_ {\mathrm{GC}} \mathrm{d} v v _ {\parallel} \delta f _ {\mathrm{e}}, \tag {13}
$$

where

$$
\int_ {\mathrm{GC}} \mathrm{d} v \equiv \int \frac {2 \pi B _ {0}}{m} \mathrm{d} \mu \mathrm{d} v _ {\parallel}. \tag {14}
$$

To obtain good numerical properties in ion scale simulations, the electrons are simulated using a fluid-kinetic hybrid model [1, 11] in GTC. In section 2.1, the electron continuity equation is extended to include the equilibrium current and nonlinear effects.

GTC solves the ion gyrokinetic equation and the kinetic part of the electron hybrid model using the particle-in-cell method. The perturbed distribution function is carried by the marker particle weight w. For ions, $w _ { \mathrm { i } } \equiv \delta f _ { \mathrm { i } } / f _ { \mathrm { i } }$ . For electrons, $w _ { \mathrm { e } } \equiv \delta h _ { \mathrm { e } } / f _ { \mathrm { e } }$ , where $\delta h _ { \mathrm { e } }$ is the nonadiabatic part of the electron perturbed distribution function. In section 2.2, the weight evolution equations are extended to include the equilibrium current.

# 2.1. Electron continuity equation

Since electron’s gyro-radius is much smaller than ion’s, we take the drift-kinetic limit of (1) for electrons by removing the gyro-averaging operator $\langle \cdot \rangle _ { \mathrm { c } } .$ . Integrating (1) in the driftkinetic limit over the guiding centre velocity space $\textstyle \int _ { \mathrm { G C } } \mathrm { d } \boldsymbol { v }$ , we get an equilibrium equation and a perturbed equation. The equilibrium continuity equation writes:

$$
\begin{array}{l} \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {n _ {0} u _ {\parallel 0}}{B _ {0}}\right) + \frac {c \nabla \times \boldsymbol {b} _ {0}}{Z} \cdot \nabla \left(\frac {P _ {\parallel 0}}{B _ {0}}\right) \\ + \frac {c \boldsymbol {b} _ {0} \times \nabla B _ {0}}{Z} \cdot \nabla \left(\frac {P _ {\perp 0}}{B _ {0} ^ {2}}\right) + \frac {c \nabla \times \boldsymbol {b} _ {0} \cdot \nabla B _ {0}}{Z B _ {0} ^ {2}} P _ {\perp 0} = 0, \tag {15} \\ \end{array}
$$

where

$$
n _ {0} = \int_ {\mathrm{GC}} \mathrm{d} \boldsymbol {v} f _ {0}, \tag {16}
$$

$$
u _ {\parallel 0} = \frac {1}{n _ {0}} \int_ {\mathrm{GC}} \mathrm{d} v v _ {\parallel} f _ {0}, \tag {17}
$$

$$
P _ {\parallel 0} = \int_ {\mathrm{GC}} \mathrm{d} v m v _ {\parallel} ^ {2} f _ {0}, \tag {18}
$$

$$
P _ {\perp 0} = \int_ {\mathrm{GC}} \mathrm{d} v \mu B _ {0} f _ {0}. \tag {19}
$$

The neoclassical equilibrium flow $u _ { \parallel 0 }$ in (15) is determined by the neoclassical theory [12]. The perturbed continuity equation is

$$
0 = \partial_ {t} \delta n + \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {0} u _ {\parallel 0}}{B _ {0}}\right) + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {n _ {0}}{B _ {0}}\right)
$$

$$
+ \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {n _ {0} \delta u _ {\parallel}}{B _ {0}}\right) + \frac {c \nabla \times \boldsymbol {b} _ {0}}{Z} \cdot \nabla \left(\frac {\delta P _ {\parallel}}{B _ {0}}\right)
$$

$$
+ \frac {c \boldsymbol {b} _ {0} \times \nabla B _ {0}}{Z} \cdot \nabla \left(\frac {\delta P _ {\perp}}{B _ {0} ^ {2}}\right) + \frac {c \nabla \times \boldsymbol {b} _ {0} \cdot \nabla B _ {0}}{Z B _ {0} ^ {2}} \delta P _ {\perp}
$$

$$
+ \frac {c \nabla \times \boldsymbol {b} _ {0}}{B _ {0}} \cdot n _ {0} \nabla \phi + \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {0} \delta u _ {\parallel}}{B _ {0}}\right)
$$

$$
+ B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {\delta n}{B _ {0}}\right) + \frac {c \delta n}{B _ {0} ^ {2}} \boldsymbol {b} _ {0} \times \nabla B _ {0} \cdot \nabla \phi
$$

$$
+ \frac {c \delta n}{B _ {0} ^ {2}} \nabla \times \boldsymbol {B} _ {0} \cdot \nabla \phi , \tag {20}
$$

$$
\begin{array}{l} 0 = \partial_ {t} \delta n + \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {0} u _ {\parallel 0}}{B _ {0}}\right) + \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {n _ {0} \delta u _ {\parallel}}{B _ {0}}\right) \\ + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {n _ {0}}{B _ {0}}\right) - n _ {0} (\delta \boldsymbol {v} _ {*} + \boldsymbol {v} _ {E}) \cdot \frac {\nabla B _ {0}}{B _ {0}} \\ + \frac {c \nabla \times \boldsymbol {B} _ {0}}{Z B _ {0} ^ {2}} \cdot \nabla \delta P _ {\parallel} + \frac {c \nabla \times \boldsymbol {B} _ {0} \cdot \nabla B _ {0}}{Z B _ {0} ^ {3}} (\delta P _ {\perp} - \delta P _ {\parallel}) \\ + n _ {0} \frac {c \nabla \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \cdot \nabla \phi + \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {0} \delta u _ {\parallel}}{B _ {0}}\right) \\ + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {\delta n}{B _ {0}}\right) + \frac {c \delta n}{B _ {0} ^ {2}} \boldsymbol {b} _ {0} \times \nabla B _ {0} \cdot \nabla \phi \\ + \frac {c \delta n}{B _ {0} ^ {2}} \nabla \times \boldsymbol {B} _ {0} \cdot \nabla \phi , \tag {21} \\ \end{array}
$$

where

$$
\delta n = \int_ {\mathrm{GC}} \mathrm{d} v \delta f, \tag {22}
$$

$$
\delta u _ {\parallel} = \frac {1}{n _ {0}} \int_ {\mathrm{GC}} \mathrm{d} \boldsymbol {v} v _ {\parallel} \delta f, \tag {23}
$$

$$
\delta P _ {\parallel} = \int_ {\mathrm{GC}} \mathrm{d} v m v _ {\parallel} ^ {2} \delta f, \tag {24}
$$

$$
\delta P _ {\perp} = \int_ {\mathrm{GC}} \mathrm{d} v \mu B _ {0} \delta f, \tag {25}
$$

and

$$
\delta \boldsymbol {v} _ {*} = \frac {c}{n _ {0} Z B _ {0}} \boldsymbol {b} _ {0} \times \nabla (\delta P _ {\perp} + \delta P _ {\parallel}) \tag {26}
$$

is the perturbed diamagnetic drift velocity. Apply (20) and (21) to the electrons $( Z _ { \mathrm { e } } = - e ) \colon$

$$
0 = \partial_ {t} \delta n _ {\mathrm{e}} + \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}} u _ {\parallel 0 \mathrm{e}}}{B _ {0}}\right) + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}}}{B _ {0}}\right)
$$

$$
+ \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {n _ {\mathrm{0e}} \delta u _ {\parallel \mathrm{e}}}{B _ {0}}\right) - \frac {c \nabla \times \boldsymbol {b} _ {0}}{e} \cdot \nabla \left(\frac {\delta P _ {\parallel \mathrm{e}}}{B _ {0}}\right)
$$

$$
- \frac {c \boldsymbol {b} _ {0} \times \nabla B _ {0}}{e} \cdot \nabla \left(\frac {\delta P _ {\perp \mathrm{e}}}{B _ {0} ^ {2}}\right) - \frac {c \nabla \times \boldsymbol {b} _ {0} \cdot \nabla B _ {0}}{e B _ {0} ^ {2}} \delta P _ {\perp \mathrm{e}}
$$

$$
+ \frac {c \nabla \times \boldsymbol {b} _ {0}}{B _ {0}} \cdot n _ {\mathrm{0e}} \nabla \phi + \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {\mathrm{0e}} \delta u _ {\parallel \mathrm{e}}}{B _ {0}}\right)
$$

$$
+ B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {\delta n _ {\mathrm{e}}}{B _ {0}}\right) + \frac {c \delta n _ {\mathrm{e}}}{B _ {0} ^ {2}} \boldsymbol {b} _ {0} \times \nabla B _ {0} \cdot \nabla \phi
$$

$$
+ \frac {c \delta n _ {\mathrm{e}}}{B _ {0} ^ {2}} \nabla \times \boldsymbol {B} _ {0} \cdot \nabla \phi , \tag {27}
$$

$$
0 = \partial_ {t} \delta n _ {\mathrm{e}} + \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}} \delta u _ {\parallel \mathrm{e}}}{B _ {0}}\right) + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}}}{B _ {0}}\right)
$$

$$
- n _ {0 \mathrm{e}} \left(\delta \boldsymbol {v} _ {* \mathrm{e}} + \boldsymbol {v} _ {E}\right) \cdot \frac {\nabla B _ {0}}{B _ {0}} + \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}} u _ {\| 0 \mathrm{e}}}{B _ {0}}\right)
$$

$$
+ \frac {c \nabla \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \cdot \left[ - \frac {\nabla \delta P _ {\parallel \mathrm{e}}}{e} - \frac {(\delta P _ {\perp \mathrm{e}} - \delta P _ {\parallel \mathrm{e}}) \nabla B _ {0}}{e B _ {0}} + n _ {0 \mathrm{e}} \nabla \phi \right]
$$

$$
+ \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}} \delta u _ {\parallel \mathrm{e}}}{B _ {0}}\right) + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {\delta n _ {\mathrm{e}}}{B _ {0}}\right)
$$

$$
+ \frac {c \delta n _ {\mathrm{e}}}{B _ {0} ^ {2}} \boldsymbol {b} _ {0} \times \nabla B _ {0} \cdot \nabla \phi + \frac {c \delta n _ {\mathrm{e}}}{B _ {0} ^ {2}} \nabla \times \boldsymbol {B} _ {0} \cdot \nabla \phi . \tag {28}
$$

The first four terms in (28) are identical to the electron continuity equation (10) in [1]. The fifth and the sixth terms are introduced by the parallel equilibrium flow $u _ { \parallel 0 e }$ and finite $\nabla \times B _ { 0 } .$ . The last four terms are nonlinear terms. The parallel equilibrium flow and current terms are verified in RSAE simulations shown in section 4. The nonlinear terms will be verified in future nonlinear Alfven eigenmode simulations. ´

# 2.2. Particle weight evolution equations

We assume that the equilibrium distribution is a shifted Maxwellian for all particle species:

$$
f _ {0 \alpha} = \frac {n _ {0 \alpha}}{(2 \pi v _ {\mathrm{th} , \alpha} ^ {2}) ^ {3 / 2}} \exp \left[ \frac {- (v _ {\parallel} - u _ {\parallel 0 \alpha}) ^ {2} - \frac {2 \mu B _ {0}}{m _ {\alpha}}}{2 v _ {\mathrm{th} , \alpha} ^ {2}} \right]
$$

$$
\alpha = \mathrm{i}, \mathrm{e}, \tag {29}
$$

where $u _ { \parallel 0 \alpha }$ is the parallel equilibrium flow velocity, and $v _ { \mathrm { t h } , \alpha } = \sqrt { T _ { \alpha } / m _ { \alpha } }$ is the thermal velocity. The weight evolution equation for ions reads [1]:

$$
\frac {\mathrm{d} w _ {\mathrm{i}}}{\mathrm{d} t} = \left(1 - w _ {\mathrm{i}}\right) \left\{- \left(v _ {\parallel} \frac {\delta \boldsymbol {B}}{B _ {0}} + \boldsymbol {v} _ {E}\right) \cdot \kappa_ {\mathrm{i}} + \frac {u _ {\parallel 0 \mathrm{i}} \mu}{T _ {\mathrm{i}}} \frac {\delta \boldsymbol {B}}{B _ {0}} \cdot \nabla B _ {0} \right.
$$

$$
- \frac {Z _ {\mathrm{i}}}{T _ {\mathrm{i}}} (v _ {\parallel} - u _ {\parallel 0 \mathrm{i}}) \left(\boldsymbol {b} _ {0} \cdot \nabla \phi + \frac {1}{c} \partial_ {t} A _ {\parallel}\right)
$$

$$
\left. - \frac {Z _ {\mathrm{i}}}{T _ {\mathrm{i}}} \left[ v _ {\mathrm{g}} + \left(1 - \frac {u _ {\parallel 0 \mathrm{i}}}{v _ {\parallel}}\right) v _ {\mathrm{c}} \right] \cdot \nabla \phi \right\}. \tag {30}
$$

The weight evolution equation for electrons reads [1]

$$
\frac {\mathrm{d} w _ {\mathrm{e}}}{\mathrm{d} t} = \left(1 + \frac {\delta f _ {\mathrm{e}} ^ {(0)}}{f _ {0 \mathrm{e}}} + w _ {\mathrm{e}}\right) \left\{- \boldsymbol {v} _ {\mathrm{E}} \cdot \boldsymbol {\kappa} _ {\mathrm{e}} - \partial_ {t} \frac {\delta f _ {\mathrm{e}} ^ {(0)}}{f _ {0 \mathrm{e}}} \right.
$$

$$
- \left(\boldsymbol {v} _ {\mathrm{g}} + \boldsymbol {v} _ {\mathrm{c}}\right) \cdot \nabla \frac {\delta f _ {\mathrm{e}} ^ {(0)}}{f _ {0 \mathrm{e}}} + \frac {e}{T _ {\mathrm{e}}} \left[ \boldsymbol {v} _ {\mathrm{g}} + \boldsymbol {v} _ {\mathrm{c}} \left(1 - \frac {u _ {\parallel 0 \mathrm{e}}}{v _ {\parallel}}\right) \right] \cdot \nabla \phi
$$

$$
- \frac {c \boldsymbol {b} _ {0} \times \nabla \phi_ {0 0}}{B _ {0}} \cdot \nabla \frac {\delta f _ {\mathrm{e}} ^ {(0)}}{f _ {0 \mathrm{e}}} + (v _ {\parallel} - u _ {\parallel 0 \mathrm{e}}) \frac {e}{c T _ {\mathrm{e}}} \partial_ {t} A _ {\parallel 0 0}
$$

$$
\left. - \frac {e}{T _ {\mathrm{e}}} u _ {\| 0 \mathrm{e}} \delta E _ {\|} + u _ {\| 0 \mathrm{e}} \frac {\mu}{T _ {\mathrm{e}}} \frac {\delta B}{B _ {0}} \cdot \nabla B _ {0} \right\}, \tag {31}
$$

where $\delta f _ { \mathrm { e } } ^ { ( 0 ) }$ is the adiabatic component of the electron perturbed distribution function, $\delta E _ { \parallel }$ is the nonzonal component of the parallel electric field. In (30) and (31), $\kappa _ { \alpha }$ is given by

$$
\kappa_ {\alpha} = \frac {\nabla n _ {0 \alpha}}{n _ {0 \alpha}} + \left[ \frac {\mu B _ {0}}{T _ {\alpha}} + \frac {m _ {\alpha} (v _ {\parallel} - u _ {\parallel 0 \alpha}) ^ {2}}{2 T _ {\alpha}} - \frac {3}{2} \right] \frac {\nabla T _ {\alpha}}{T _ {\alpha}}
$$

$$
+ \frac {m (v _ {\parallel} - u _ {\parallel 0 \alpha}) \nabla u _ {\parallel 0 \alpha}}{T _ {\alpha}}. \tag {32}
$$

The curvature drift operator in (30) and (31) reads

$$
\boldsymbol {v} _ {\mathrm{c}} \cdot \nabla = \frac {m _ {\alpha} c v _ {\parallel} ^ {2}}{Z _ {\alpha} B _ {0} ^ {3}} \boldsymbol {B} _ {0} \times \nabla B _ {0} \cdot \nabla + \frac {m _ {\alpha} c v _ {\parallel} ^ {2}}{Z _ {\alpha} B _ {0} ^ {2}} \nabla \times \boldsymbol {B} _ {0} \cdot \nabla . \tag {33}
$$

In previous implementation, the second term on the righthand side in (33) is dropped because it is on the order of $k _ { \parallel } / k _ { \perp }$ compared with the first term. Here this term is retained for consistency as all the $\nabla \times B _ { 0 }$ terms are retained in this formulation. Also implemented is the parallel Ampere law\`

$$
Z _ {\mathrm{i}} n _ {0 \mathrm{i}} u _ {\parallel 0 \mathrm{i}} - e n _ {0 \mathrm{e}} u _ {\parallel 0 \mathrm{e}} = \frac {c}{4 \pi} \boldsymbol {b} _ {0} \cdot \nabla \times \boldsymbol {B} _ {0} \tag {34}
$$

being enforced on the equilibrium flows of all species for a given $\scriptstyle { B _ { 0 } }$ from equilibrium solver such as EFIT.

# 3. Reduction of gyrokinetic formulation to linear ideal MHD

In this section, we prove that in the linear and long wavelength limit, the gyrokinetic formulation described in section 2 reduces to the ideal MHD eigenmode equation (A.9) in appendix A.

# 3.1. Reduction of gyrokinetic Poisson’s equation and Ampere’s law \`

The integral $\scriptstyle \int _ { X \to x }$ dv in (8) has two parts as can be seen in (11). The first part, which is over the gyro-centre velocity space, is the same as $\scriptstyle \int _ { \mathrm { G C } }$ dv defined in (14). The second part of the integral, which is the transformation between the gyrocentre coordinates and the particle coordinates, gives rise to an operator $\Im _ { 0 } ( k _ { \perp } \rho )$ , where J () is the Bessel function. In GTC, this $\Im _ { 0 } ( k _ { \perp } \rho )$ is implemented accurately in the charge scattering from each particle’s gyro-centre to its gyro-orbit when collecting charges from the particles [9]. Note that the gyro-averaging on the perturbed field quantities also gives rise to an operator $\Im _ { 0 } ( k _ { \perp } \rho ) [ 1 3 ]$ :

$$
\langle \delta \phi \rangle_ {\mathrm{c}} = \mathfrak {J} _ {0} (k _ {\perp} \rho)   \delta \phi . \tag {35}
$$

In the long wavelength limit of $k _ { \perp } \rho _ { \mathrm { i } } < 1$ , for comparison with ideal MHD theory, we can expand the $\Im _ { 0 } ^ { 2 }$ operator and keep terms up to $O ( k _ { \perp } ^ { 2 } \rho ^ { 2 } )$ :

$$
\begin{array}{l} \mathfrak {J} _ {0} ^ {2} (k _ {\perp} \rho_ {\mathrm{i}}) = \mathfrak {J} _ {0} ^ {2} \left(k _ {\perp} \frac {\sqrt {2 \mu B _ {0} / m _ {\mathrm{i}}}}{\Omega_ {\mathrm{i}}}\right) \\ \approx 1 - \frac {\mu m _ {\mathrm{i}} c ^ {2}}{Z _ {\mathrm{i}} ^ {2} B _ {0}} k _ {\perp} ^ {2} \\ = 1 + \frac {\mu m _ {\mathrm{i}} c ^ {2}}{Z _ {\mathrm{i}} ^ {2} B _ {0}} \nabla_ {\perp} ^ {2}. \tag {36} \\ \end{array}
$$

Then $\delta \tilde { \phi } _ { \mathrm { i } }$ becomes [9]

$$
\delta \tilde {\phi} \approx \delta \phi + \frac {m _ {\mathrm{i}} c ^ {2} T _ {\mathrm{i}}}{Z _ {\mathrm{i}} ^ {2} B _ {0} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi . \tag {37}
$$

Equation (6) reduces to

$$
\begin{array}{l} \sum_ {\alpha = \mathrm{i}, \mathrm{e}} Z _ {\alpha} \delta n _ {\alpha} = \frac {Z _ {\mathrm{i}} ^ {2} n _ {\mathrm{i}}}{T _ {\mathrm{i}}} (\delta \phi - \delta \tilde {\phi}) \\ \approx - \frac {n _ {\mathrm{0i}} m _ {\mathrm{i}} c ^ {2}}{B _ {0} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi \\ = - \frac {c ^ {2}}{4 \pi v _ {\mathrm{A}} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi , \tag {38} \\ \end{array}
$$

where

$$
v _ {\mathrm{A}} ^ {2} = \frac {B _ {0} ^ {2}}{4 \pi n _ {0 \mathrm{i}} m _ {\mathrm{i}}}. \tag {39}
$$

In the ideal MHD limit, the parallel electric field is zero, $\delta E _ { \parallel } = 0$ , and as a result:

$$
\partial_ {t} \delta A _ {\parallel} = - c \boldsymbol {b} _ {0} \cdot \nabla \delta \phi . \tag {40}
$$

We combine (38), (7) and (40), and take the linear normal mode theory substitutions $\partial _ { t }  -$ iω and $b _ { 0 } \cdot \nabla \to \mathrm { i } k _ { \| }$ to get a reduced equation:

$$
\begin{array}{l} \frac {\omega^ {2}}{v _ {\mathrm{A}} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi + \mathrm{i} B _ {0} \cdot \nabla \left[ \frac {\nabla_ {\perp} ^ {2} (k _ {\parallel} \delta \phi)}{B _ {0}} \right] \\ + \mathrm{i} \omega \frac {4 \pi}{c ^ {2}} \sum_ {\alpha} (- \mathrm{i} \omega Z _ {\alpha}   \delta n _ {\alpha} + \nabla \cdot \delta J _ {\parallel \alpha}) = 0. \tag {41} \\ \end{array}
$$

# 3.2. Reduction of ion gyrokinetic equation

To obtain an equation describing $\delta n _ { \mathrm { i } }$ and $\delta J _ { \parallel \mathrm { i } }$ for the ion species, we operate $\scriptstyle \int _ { X \to x }$ dv on the gyrokinetic equation (1). Similar to (35), the gyro-averaging gives rise to a $\Im _ { 0 } ( k _ { \perp } \rho _ { \mathrm { i } } )$ operator:

$$
\langle \delta B \rangle_ {\mathrm{c}} = \mathfrak {J} _ {0} (k _ {\perp} \rho_ {\mathrm{i}})   \delta B, \tag {42}
$$

$$
\langle A _ {\parallel} \rangle_ {c} = \mathfrak {J} _ {0} (k _ {\perp} \rho_ {i}) A _ {\parallel}. \tag {43}
$$

We integrate the gyrokinetic equation in the linear limit,

$$
\begin{array}{l} 0 = \int_ {\boldsymbol {X} \rightarrow \boldsymbol {x}} \mathrm{d} \boldsymbol {v} \left(\partial_ {t} + \dot {\boldsymbol {X}} \cdot \nabla + \dot {v} _ {\parallel} \partial_ {v _ {\parallel}}\right)\left(f _ {0 \mathrm{i}} + \delta f _ {\mathrm{i}}\right) \\ = B _ {0} \cdot \nabla \left(\frac {n _ {\mathrm{0i}} u _ {\parallel 0 \mathrm{i}}}{B _ {0}}\right) + \frac {c \nabla \times b _ {0}}{Z _ {\mathrm{i}}} \cdot \nabla \left(\frac {P _ {\parallel 0 \mathrm{i}}}{B _ {0}}\right) \\ + \frac {c \boldsymbol {b} _ {0} \times \nabla B _ {0}}{Z _ {\mathrm{i}}} \cdot \nabla \left(\frac {P _ {\perp 0 \mathrm{i}}}{B _ {0} ^ {2}}\right) + \frac {c \nabla \times \boldsymbol {b} _ {0} \cdot \nabla B _ {0}}{Z _ {\mathrm{i}} B _ {0} ^ {2}} P _ {\perp 0 \mathrm{i}} \\ + \partial_ {t} \delta n _ {\mathrm{i}} + \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {0 \mathrm{i}} u _ {\parallel 0 \mathrm{i}}}{B _ {0}}\right) + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {n _ {0 \mathrm{i}}}{B _ {0}}\right) \\ + B _ {0} \cdot \nabla \left(\frac {n _ {0 \mathrm{i}} \delta u _ {\parallel \mathrm{i}}}{B _ {0}}\right) + \frac {c \nabla \times \boldsymbol {b} _ {0}}{Z _ {\mathrm{i}}} \cdot \nabla \left(\frac {\delta P _ {\parallel \mathrm{i}}}{B _ {0}}\right) \\ + \frac {c \boldsymbol {b} _ {0} \times \nabla B _ {0}}{Z _ {\mathrm{i}}} \cdot \nabla \left(\frac {\delta P _ {\perp \mathrm{i}}}{B _ {0} ^ {2}}\right) + \frac {c \nabla \times \boldsymbol {b} _ {0} \cdot \nabla B _ {0}}{Z _ {\mathrm{i}} B _ {0} ^ {2}} \delta P _ {\perp \mathrm{i}} \\ + \frac {c \nabla \times \boldsymbol {b} _ {0}}{B _ {0}} \cdot n _ {0 \mathrm{i}} \nabla \delta \phi + \frac {m _ {\mathrm{i}} c ^ {2}}{Z _ {\mathrm{i}} ^ {2} B _ {0}} (\nabla_ {\perp} ^ {2} \delta \boldsymbol {B}) \cdot \nabla \left(\frac {P _ {0 \mathrm{i}} u _ {\parallel 0 \mathrm{i}}}{B _ {0} ^ {2}}\right) \\ - \frac {m _ {\mathrm{i}} c ^ {3} \boldsymbol {b} _ {0} \times \nabla P _ {0 \mathrm{i}}}{Z _ {\mathrm{i}} ^ {2} B _ {0} ^ {2}} \cdot \nabla \frac {\nabla_ {\perp} ^ {2} \delta \phi}{B _ {0}} \\ + \frac {m _ {\mathrm{i}} c ^ {3} P _ {0 \mathrm{i}} (3 \boldsymbol {b} _ {0} \times \nabla B _ {0} + \nabla \times \boldsymbol {B} _ {0})}{Z _ {\mathrm{i}} ^ {2} B _ {0} ^ {3}} \cdot \nabla \frac {\nabla_ {\perp} ^ {2} \delta \phi}{B _ {0}}. \tag {44} \\ \end{array}
$$

This equation can be separated into the equilibrium continuity equation:

$$
\begin{array}{l} \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {n _ {0 \mathrm{i}} u _ {\parallel 0 \mathrm{i}}}{B _ {0}}\right) + \frac {c \nabla \times \boldsymbol {b} _ {0}}{Z _ {\mathrm{i}}} \cdot \nabla \left(\frac {P _ {\parallel 0 \mathrm{i}}}{B _ {0}}\right) \\ + \frac {c \boldsymbol {b} _ {0} \times \nabla B _ {0}}{Z _ {\mathrm{i}}} \cdot \nabla \left(\frac {P _ {\perp 0 \mathrm{i}}}{B _ {0} ^ {2}}\right) + \frac {c \nabla \times \boldsymbol {b} _ {0} \cdot \nabla B _ {0}}{Z _ {\mathrm{i}} B _ {0} ^ {2}} P _ {\perp 0 \mathrm{i}} = 0, \tag {45} \\ \end{array}
$$

and the linear continuity equation:

$$
0 = \partial_ {t} \delta n _ {\mathrm{i}} + \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {0 \mathrm{i}} u _ {\parallel 0 \mathrm{i}}}{B _ {0}}\right) + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {n _ {0 \mathrm{i}}}{B _ {0}}\right)
$$

$$
+ \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {n _ {\mathrm{0i}} \delta u _ {\parallel \mathrm{i}}}{B _ {0}}\right) + \frac {c \nabla \times \boldsymbol {b} _ {0}}{Z _ {\mathrm{i}}} \cdot \nabla \left(\frac {\delta P _ {\parallel \mathrm{i}}}{B _ {0}}\right)
$$

$$
+ \frac {c \boldsymbol {b} _ {0} \times \nabla B _ {0}}{Z _ {\mathrm{i}}} \cdot \nabla \left(\frac {\delta P _ {\perp \mathrm{i}}}{B _ {0} ^ {2}}\right) + \frac {c \nabla \times \boldsymbol {b} _ {0} \cdot \nabla B _ {0}}{Z _ {\mathrm{i}} B _ {0} ^ {2}} \delta P _ {\perp \mathrm{i}}
$$

$$
+ \frac {c \nabla \times \boldsymbol {b} _ {0}}{B _ {0}} \cdot n _ {0 \mathrm{i}} \nabla \delta \phi \underbrace {+ \frac {m _ {\mathrm{i}} c ^ {2}}{Z _ {\mathrm{i}} ^ {2} B _ {0}} (\nabla_ {\perp} ^ {2} \delta \boldsymbol {B}) \cdot \nabla \left(\frac {P _ {0 \mathrm{i}} u _ {\parallel 0 \mathrm{i}}}{B _ {0} ^ {2}}\right)} _ {\{\mathrm{i} \}}
$$

$$
\underbrace {- \frac {m _ {\mathrm{i}} c ^ {3} \boldsymbol {b} _ {0} \times \nabla P _ {0 \mathrm{i}}}{Z _ {\mathrm{i}} ^ {2} B _ {0} ^ {2}} \cdot \nabla \frac {\nabla_ {\perp} ^ {2} \delta \phi}{B _ {0}}} _ {\{\text {ii} \}}
$$

$$
\underbrace {+ \frac {m _ {\mathrm{i}} c ^ {3} P _ {0 \mathrm{i}} (3 b _ {0} \times \nabla B _ {0} + \nabla \times B _ {0})}{Z _ {\mathrm{i}} ^ {2} B _ {0} ^ {3}} \cdot \nabla \frac {\nabla_ {\perp} ^ {2} \delta \phi}{B _ {0}}} _ {\{\text { iii } \}}. \tag {46}
$$

These two equations are the same as those of the electrons (15) and (20) in the linear limit except for the last three terms in (46), which are introduced by the ion finite Larmor radius (FLR) effects. In the $k _ { \perp } L _ { B _ { 0 } } \sim k _ { \perp } R _ { 0 } \gg 1$ limit (but still $k _ { \perp } \rho _ { \mathrm { i } } \ll 1 )$ , the term {ii} becomes:

$$
\begin{array}{l} \mathrm {\{ii\}} \approx - \frac {m _ {\mathrm{i}} c ^ {2} n _ {0 \mathrm{i}}}{Z _ {\mathrm{i}} B _ {0} ^ {2}} \frac {c b _ {0} \times \nabla P _ {0 \mathrm{i}}}{Z _ {\mathrm{i}} B _ {0} n _ {0 \mathrm{i}}} \cdot \nabla \nabla_ {\perp} ^ {2} \delta \phi \\ = - \frac {m _ {\mathrm{i}} c ^ {2} n _ {0 \mathrm{i}}}{Z _ {\mathrm{i}} B _ {0} ^ {2}} \boldsymbol {v} _ {* \mathrm{i}} \cdot \nabla \nabla_ {\perp} ^ {2} \delta \phi , \tag {47} \\ \end{array}
$$

where

$$
\boldsymbol {v} _ {* \mathrm{i}} = \frac {c \boldsymbol {b} _ {0} \times \nabla P _ {0 \mathrm{i}}}{Z _ {\mathrm{i}} B _ {0} n _ {0 \mathrm{i}}}. \tag {48}
$$

This term is responsible for producing the kinetic ballooning mode [14]. We compare the ordering of this term with the other two FLR terms:

$$
O \left(\frac {\{\mathrm{iii} \}}{\{\mathrm{ii} \}}\right) \sim \frac {L _ {P _ {0 \mathrm{i}}}}{L _ {B _ {0}}}, \tag {49}
$$

$$
O \left(\frac {\{\mathrm{i} \}}{\{\mathrm{ii} \}}\right) \sim \frac {k _ {\parallel} u _ {\parallel 0 \mathrm{i}}}{\omega} \left(1 + \frac {L _ {P _ {0 \mathrm{i}}}}{L _ {u _ {\parallel 0 \mathrm{i}}}} - 2 \frac {L _ {P _ {0 \mathrm{i}}}}{L _ {B _ {0}}}\right), \tag {50}
$$

where $L _ { \mathrm { ( \cdot ) } } \equiv 1 / | \nabla \ln ( \cdot ) |$ denotes the characteristic gradient length. In the case of $L _ { P _ { \mathrm { 0 i } } } < L _ { B _ { 0 } } , L _ { P _ { \mathrm { 0 i } } } \lesssim L _ { u _ { \parallel } \mathrm { 0 i } }$ and $k _ { \parallel } u _ { \parallel 0 \mathrm { i } } \ll \omega ,$ the terms {i} and {iii} are not important and can be dropped. For typical tokamak scalings, $L _ { B _ { 0 } } \sim R _ { 0 } , L _ { P _ { 0 i } } \sim a , L _ { u _ { \parallel 0 i } } \gtrsim a$ and $u _ { \parallel 0 \mathrm { i } } \ll v _ { A } \sim \omega / k _ { \parallel } , \mathrm { s o } \ L _ { P _ { 0 \mathrm { i } } } \ < \ L _ { B _ { 0 } } , L _ { P _ { 0 \mathrm { i } } } \lesssim L _ { u _ { \parallel 0 \mathrm { i } } }$ and $k _ { \parallel } u _ { \parallel 0 \mathrm { i } } \ll$ ω are usually satisfied. Keeping term {ii} as the only FLR effect, the ion continuity equation becomes

$$
\begin{array}{l} Z _ {\mathrm{i}} \partial_ {t} \delta n _ {\mathrm{i}} + B _ {0} \cdot \nabla \left(\frac {Z _ {\mathrm{i}} n _ {0 \mathrm{i}} \delta u _ {\parallel \mathrm{i}}}{B _ {0}}\right) = - \mathrm{i} \omega Z _ {\mathrm{i}} \delta n _ {\mathrm{i}} + \nabla \cdot \delta J _ {\parallel \mathrm{i}} \\ \approx - \delta \boldsymbol {B} \cdot \nabla \left(\frac {J _ {\parallel 0 \mathrm{i}}}{B _ {0}}\right) - B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {Z _ {\mathrm{i}} n _ {0 \mathrm{i}}}{B _ {0}}\right) \\ + \frac {m _ {\mathrm{i}} c ^ {2} n _ {0 \mathrm{i}}}{B _ {0} ^ {2}} \boldsymbol {v} _ {* \mathrm{i}} \cdot \nabla \nabla_ {\perp} ^ {2} \delta \phi - c \nabla \times \boldsymbol {b} _ {0} \cdot \nabla \left(\frac {\delta P _ {\parallel \mathrm{i}}}{B _ {0}}\right) \\ - c \boldsymbol {b} _ {0} \times \nabla B _ {0} \cdot \nabla \left(\frac {\delta P _ {\perp \mathrm{i}}}{B _ {0} ^ {2}}\right) - \frac {c \nabla \times \boldsymbol {b} _ {0} \cdot \nabla B _ {0}}{B _ {0} ^ {2}} \delta P _ {\perp \mathrm{i}} \\ - \frac {c \nabla \times \boldsymbol {b} _ {0}}{B _ {0}} \cdot Z _ {\mathrm{i}} n _ {0 \mathrm{i}} \nabla \delta \phi . \tag {51} \\ \end{array}
$$

# 3.3. Reduction to linear ideal MHD

The electron continuity equation (27) in the linear limit is

$$
\begin{array}{l} - e \partial_ {t} \delta n _ {\mathrm{e}} - \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {e n _ {0 \mathrm{e}} \delta u _ {\parallel \mathrm{e}}}{B _ {0}}\right) = \mathrm{i} \omega e \delta n _ {\mathrm{e}} + \nabla \cdot \delta \boldsymbol {J} _ {\parallel \mathrm{e}} \\ = - \delta \boldsymbol {B} \cdot \nabla \left(\frac {J _ {\parallel 0 \mathrm{e}}}{B _ {0}}\right) + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {e n _ {0 \mathrm{e}}}{B _ {0}}\right) \\ - c \nabla \times \boldsymbol {b} _ {0} \cdot \nabla \left(\frac {\delta P _ {\parallel \mathrm{e}}}{B _ {0}}\right) - c \boldsymbol {b} _ {0} \times \nabla B _ {0} \cdot \nabla \left(\frac {\delta P _ {\perp \mathrm{e}}}{B _ {0} ^ {2}}\right) \\ - \frac {c \nabla \times \boldsymbol {b} _ {0} \cdot \nabla B _ {0}}{B _ {0} ^ {2}} \delta P _ {\perp \mathrm{e}} + \frac {c \nabla \times \boldsymbol {b} _ {0}}{B _ {0}} \cdot e n _ {0 \mathrm{e}} \nabla \delta \phi . \tag {52} \\ \end{array}
$$

Plugging (52) and (51) into (41), and considering (39), quasineutrality $\begin{array} { r } { \sum _ { \alpha } Z _ { \alpha } n _ { 0 \alpha } = 0 } \end{array}$ and Ampere’s law for equilibrium \` $\begin{array} { r } { \sum _ { \alpha } J _ { \parallel 0 \alpha } = \frac { c } { 4 \pi } \boldsymbol { b } _ { 0 } \cdot \nabla \times \boldsymbol { B } _ { 0 } , } \end{array}$ we obtain:

$$
0 = \frac {\omega (\omega - \omega_ {* \mathrm{P}})}{v _ {\mathrm{A}} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi + \mathrm{i} B _ {0} \cdot \nabla \left[ \frac {\nabla_ {\perp} ^ {2} (k _ {\parallel} \delta \phi)}{B _ {0}} \right]
$$

$$
- \mathrm{i} \nabla (k _ {\parallel} \delta \phi) \times \boldsymbol {b} _ {0} \cdot \nabla \left(\frac {\boldsymbol {b} _ {0} \cdot \nabla \times \boldsymbol {B} _ {0}}{B _ {0}}\right)
$$

$$
- \mathrm{i} \omega \frac {4 \pi}{c} \left[ \nabla \times \boldsymbol {b} _ {0} \cdot \nabla \left(\frac {\delta P _ {\parallel}}{B _ {0}}\right) + \boldsymbol {b} _ {0} \times \nabla B _ {0} \cdot \nabla \left(\frac {\delta P _ {\perp}}{B _ {0} ^ {2}}\right) \right.
$$

$$
\left. + \frac {\nabla \times \boldsymbol {b} _ {0} \cdot \nabla B _ {0}}{B _ {0} ^ {2}} \delta P _ {\perp} \right], \tag {53}
$$

where $\begin{array} { r } { \delta P _ { \parallel } = \sum _ { \alpha } \delta P _ { \parallel \alpha } , \delta P _ { \perp } = \sum _ { \alpha } \delta P _ { \perp \alpha } . } \end{array}$ , and

$$
\omega_ {* \mathrm{P}} = - \mathrm{i} \boldsymbol {v} _ {* \mathrm{i}} \cdot \nabla \tag {54}
$$

is the ion diamagnetic frequency. Note that $\omega _ { * \mathrm { P } }$ only operates on perturbed quantities.

Now the first three terms of (53) match those of the ideal MHD eigenmode equation (A.9) in appendix A. The last term of (53), i.e. the pressure term, looks different from the corresponding term of (A.9). In appendices B and C, we show that the difference is negligible. Therefore, the gyrokinetic formulation reduces to the ideal MHD theory in the linear and long wavelength limit.

The first term in (53) is the inertial term, with the $\omega _ { * \mathrm { P } }$ term responsible for the kinetic ballooning mode. The second term is the field line bending term responsible for the shear Alfven wave. The third term is the current ´ driving term. Most previous gyrokinetic simulations drop this current driving term. Retaining this term in this formulation gives the capability to simulate current-driven modes such as the kink mode. The last term is the pressure gradient term responsible for pressure-driven instabilities such as the interchange instability and the ideal ballooning mode. Equation (53) shows that gyrokinetic simulation can be used to study kinetic MHD modes including interchange modes, kink modes and shear Alfven waves excited by energetic particles, ´ where kinetic effects are important.

# 4. Parallel equilibrium current effects on RSAE

The gyrokinetic simulation model with equilibrium current and nonlinear terms has been implemented in GTC. The implementation details are given in appendices D and E. In this section, we verify the simulation model by demonstrating the effects of equilibrium current on RSAE as predicted by theory.

# 4.1. Analytic calculation

In a reversed shear tokamak with concentric-circular flux surfaces, in a uniform plasma and zero-β limit, (53) for one n and m harmonic $\delta \phi ( r , \theta , \zeta ) = \delta \hat { \phi } ( r ) \exp [ \mathrm { i } ( n \zeta - m \theta ) ]$ near the $q _ { \mathrm { m i n } }$ surface becomes [4]

$$
\frac {1}{r} \frac {\mathrm{d}}{\mathrm{d} r} \left(r \Lambda \frac {\mathrm{d}}{\mathrm{d} r} \delta \hat {\phi}\right) - \frac {m ^ {2}}{r ^ {2}} \Lambda   \delta \hat {\phi} - \frac {D}{r} \delta \hat {\phi} = 0, \tag {55}
$$

![](images/f3f2a06e12d6f59e5f6ce6f801e8d58c7bbb9c4b51985207b3faffa089edac02.jpg)

<details>
<summary>line</summary>

| x    | y     |
| ---- | ----- |
| min  | 1.69  |
</details>

![](images/fdbc732008ff1775bd50298bf6a7dc8ea78d1356ffd98b000f723fb221032279.jpg)

<details>
<summary>line</summary>

| r/a  | ωA/(vA/R0) for m=6 | ωA/(vA/R0) for m=7 |
|------|---------------------|---------------------|
| 0.0  | 0.8                 | 0.2                 |
| 0.1  | 0.7                 | 0.15                |
| 0.2  | 0.6                 | 0.1                 |
| 0.3  | 0.5                 | 0.05                |
| 0.4  | 0.45                | 0.0                 |
| 0.5  | 0.4                 | 0.1                 |
| 0.6  | 0.45                | 0.15                |
| 0.7  | 0.5                 | 0.2                 |
| 0.8  | 0.6                 | 0.3                 |
| 0.9  | 0.7                 | 0.4                 |
| 1.0  | 0.8                 | 0.5                 |
</details>

Figure 1. (a) Safety factor q-profile. (b) Alfven continua of ´ $n = 4 , m = 6$ and $n = 4 , m = 7$ in the ideal MHD limit and without linear toroidal coupling; RSAE∗: frequency of m = 6 RSAE without equilibrium current (0.448 $v _ { \mathrm { A 0 } } / R _ { 0 } )$ .

where

$$
\Lambda = \frac {\omega^ {2}}{v _ {\mathrm{A}} ^ {2}} - k _ {\parallel} ^ {2}, \tag {56}
$$

and D represents contributions from fast ion pressure [6], background plasma pressure gradient [15], toroidal coupling [16], magnetic shear, etc. The first two terms of (55) give the Alfven continuum. The last term determines whether an´ eigenmode exists near the Alfven continuum extremum. Here´ we only consider the magnetic shear effect to examine the effects of the parallel equilibrium current $\boldsymbol { b } _ { 0 } \cdot \nabla \times \boldsymbol { B } _ { 0 }$ . When the parallel equilibrium current is ignored,

$$
D = k _ {\parallel} k _ {\parallel} ^ {\prime} + r k _ {\parallel} k _ {\parallel} ^ {\prime \prime}. \tag {57}
$$

The prime symbol ( ) in this section denotes the derivative with respect to r . At the $q _ { \mathrm { m i n } }$ surface, noting that $k _ { \parallel } ^ { \prime } = 0$ and $k _ { \parallel } ^ { \prime \prime } \neq 0 , D$ is nonzero and an RSAE exists as can be shown by numerically solving (55). With the inclusion of parallel equilibrium current [6],

$$
D = - 2 k _ {\parallel} k _ {\parallel} ^ {\prime}, \tag {58}
$$

which is zero at the $q _ { \mathrm { m i n } }$ surface and thus eigenmode does not exist. Note that other effects contributing to D mentioned above can also form an eigenmode.

# 4.2. Verification in simulation

To verify the implementation of the equilibrium current, we simulate a tokamak case with concentric-circular flux surfaces. The parameters are taken from [4]. The q-profile is shown in figure 1(a), whose corresponding Alfven continua of ´ n = $4 , m = 6$ and $n = 4 , m = 7$ without linear toroidal coupling are shown in figure 1(b). The $n = 4 , m = 6$ mode is studied here to avoid complication by the toroidal coupling effect, because the toroidal coupling effect cannot make an RSAE below the continuum minimum [16]. In the ideal MHD limit, RSAE exists when the equilibrium current is not taken into account.

The differences between the simulations without and with the equilibrium current can be seen in the contour plots of δφ in the radial-time space in figure 2. Figure 2(a) corresponds to the case without the equilibrium current. An eigenmode exists and the mode structures are horizontal, indicating that δφ at different radial locations oscillates at the same eigenmode frequency. For the case with the equilibrium current shown in figure 2(b), where no eigenmode exists, δφ at every radial location oscillates at the local continuum frequency, leading to the bending of the mode structures or the so-called phase mixing. The fast damping of the mode amplitude due to the phase mixing in figure 2(b) also indicates that there is no eigenmode in this case. Therefore, the simulation results are consistent with the analytic calculation in section 4.1.

# 5. Conclusion

A nonlinear gyrokinetic simulation model incorporating equilibrium current has been formulated for studying kinetic magnetohydrodynamic processes in magnetized plasmas. This complete formulation enables gyrokinetic simulation of both pressure-gradient-driven and current-driven instabilities as well as their nonlinear interactions in multi-scale simulations. The gyrokinetic simulation model recovers the ideal magnetohydrodynamic theory in the linear long wavelength regime including ideal and kinetic ballooning modes, kink modes and shear Alfven waves. The implementation of this ´ model in the global gyrokinetic particle code has been verified for the simulation of the effects of equilibrium current on the reversed shear Alfven eigenmode in tokamaks.´

# Acknowledgments

The authors acknowledge useful discussions with L. Chen, P. Porazik, Z. Wang, Y. Xiao and H. Zhang. This work was supported by the US Department of Energy (DOE) SciDAC GSEP center and, in part, by the NSF. Simulations were performed using supercomputers at NERSC and ORNL.

# Appendix A. Linear ideal MHD theory with equilibrium current

We begin with the single-fluid linearized momentum equation of the ideal MHD theory [17].

$$
n _ {0 \mathrm{i}} m _ {\mathrm{i}} (\partial_ {t} + \boldsymbol {v} _ {0} \cdot \nabla) \delta \boldsymbol {v} + \nabla \cdot \delta \mathbb {P} = \frac {1}{c} (\delta \boldsymbol {J} _ {\perp} \times \boldsymbol {B} _ {0} + \boldsymbol {J} _ {0} \times \delta \boldsymbol {B}), (A. 1)
$$

where the leading order of the equilibrium velocity is the ion diamagnetic velocity:

$$
\boldsymbol {v} _ {0} = \boldsymbol {v} _ {*}, \tag {A.2}
$$

with $\pmb { v } _ { \ast \mathrm { i } }$ defined in (48). The leading order of the perturbed velocity is the $\mathbfcal { E } \times \mathbfcal { B }$ drift:

$$
\delta \boldsymbol {v} _ {\perp} = \frac {c \boldsymbol {b} _ {0} \times \nabla \delta \phi}{B _ {0}}. \tag {A.3}
$$

![](images/28456d509a35e4f18e7a5890b43676a9ebd36302f1febd653b48b15afbdf3264.jpg)

<details>
<summary>heatmap</summary>

| r/a   | u(R₀/v_A0) |
|-------|------------|
| 0.3   | 0          |
| 0.4   | 50         |
| 0.5   | 100        |
| 0.6   | 150        |
| 0.7   | 200        |
</details>

![](images/6359558f18913f4f6b2374ab0c4d98828f70d67ac11361f22206e30ae55e4969.jpg)

<details>
<summary>heatmap</summary>

| r/a   | Value |
|-------|-------|
| 0.3   | Low   |
| 0.4   | Medium|
| 0.5   | High  |
| 0.6   | Medium|
| 0.7   | Low   |
</details>

Figure 2. Contour plots of $\sqrt { \langle \delta \phi ^ { 2 } \rangle _ { \mathrm { f s } } }$ in the radial-time space in RSAE simulations, where $\langle \cdot \rangle _ { \mathrm { f s } }$ indicates flux surface averaging: (a) without equilibrium current; (b) with the inclusion of equilibrium current. The time is normalized to $R _ { 0 } / v _ { \mathrm { A 0 } } .$ , where $v _ { \mathrm { A 0 } }$ is the on-axis Alfven´ velocity.

In (A.1), the δv $\nabla \ b { v } _ { 0 }$ term is dropped due to being higher order compared with $\pmb { v } _ { 0 } \cdot \nabla \delta \pmb { v }$ .

In the following derivation, linear normal mode substitutions $( \partial _ { t }  - \mathrm { i } \omega , b _ { 0 } \cdot \nabla  \mathrm { i } k _ { \parallel } )$ will be applied. By taking $B _ { 0 } \times \left( \mathrm { A . 1 } \right)$ and considering (A.3), we obtain:

$$
\begin{array}{l} \delta \boldsymbol {J} _ {\perp} = \frac {\mathrm{i} (\omega - \omega_ {* \mathrm{P}}) c ^ {2}}{4 \pi v _ {\mathrm{A}} ^ {2}} \nabla_ {\perp} \delta \phi + \frac {c \boldsymbol {b} _ {0}}{B _ {0}} \times \nabla \cdot \delta \mathbb {P} \\ - \frac {\boldsymbol {b} _ {0}}{B _ {0}} \times (J _ {\parallel 0} \boldsymbol {b} _ {0} \times \delta \boldsymbol {B} _ {\perp}) \\ = \frac {\mathrm{i} (\omega - \omega_ {* \mathrm{P}}) c ^ {2}}{4 \pi v _ {\mathrm{A}} ^ {2}} \nabla_ {\perp} \delta \phi + \frac {c b _ {0}}{B _ {0}} \times \nabla \cdot \delta \mathbb {P} + \frac {J _ {\parallel 0}}{B _ {0}} \delta B _ {\perp}. \tag {A.4} \\ \end{array}
$$

In the $\delta E _ { \parallel } = 0$ and $\delta B _ { \parallel } = 0$ limit, we have (40) and

$$
\delta \boldsymbol {B} _ {\perp} = \nabla \times (\delta A _ {\parallel} \boldsymbol {b} _ {0}) \simeq \nabla \delta A _ {\parallel} \times \boldsymbol {b} _ {0}. \tag {A.5}
$$

By plugging the parallel Ampere law: \`

$$
\delta J _ {\parallel} = \frac {c}{4 \pi} \boldsymbol {b} _ {0} \cdot \nabla \times \delta \boldsymbol {B} _ {\perp}, \tag {A.6}
$$

$$
J _ {\parallel 0} = \frac {c}{4 \pi} \boldsymbol {b} _ {0} \cdot \nabla \times \boldsymbol {B} _ {0}, \tag {A.7}
$$

and (A.4) into the quasi-neutrality and charge conservation equation, we obtain:

$$
\begin{array}{l} 0 = \nabla \cdot \delta \boldsymbol {J} = \nabla \cdot \delta \boldsymbol {J} _ {\perp} + \nabla \cdot \delta \boldsymbol {J} _ {\parallel} \\ = \frac {\mathrm{i} (\omega - \omega_ {* \mathrm{P}}) c ^ {2}}{4 \pi} \nabla \cdot \left(\frac {1}{v _ {\mathrm{A}} ^ {2}} \nabla_ {\perp} \delta \phi\right) + c \nabla \cdot \left(\frac {\boldsymbol {b} _ {0}}{B _ {0}} \times \nabla \cdot \delta \mathbb {P}\right) \\ + \nabla \cdot \left(\frac {J _ {\parallel 0}}{B _ {0}} \delta B _ {\perp}\right) + \nabla \cdot \left(\frac {\delta J _ {\parallel}}{B _ {0}} B _ {0}\right) \\ = \frac {\mathrm{i} (\omega - \omega_ {* \mathrm{P}}) c ^ {2}}{4 \pi} \nabla \cdot \left(\frac {1}{v _ {\mathrm{A}} ^ {2}} \nabla_ {\perp} \delta \phi\right) + c \nabla \cdot \left(\frac {\boldsymbol {b} _ {0}}{B _ {0}} \times \nabla \cdot \delta \mathbb {P}\right) \\ + \delta B _ {\perp} \cdot \nabla \left(\frac {J _ {\parallel 0}}{B _ {0}}\right) + \frac {J _ {\parallel 0}}{B _ {0}} \nabla \cdot \delta B _ {\perp} \\ + \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {\delta J _ {\parallel}}{B _ {0}}\right) + \frac {\delta J _ {\parallel}}{B _ {0}} \nabla \cdot \boldsymbol {B} _ {0} \\ \end{array}
$$

$$
\begin{array}{l} = \frac {\mathrm{i} (\omega - \omega_ {* \mathrm{P}}) c ^ {2}}{4 \pi} \nabla \cdot \left(\frac {1}{v _ {\mathrm{A}} ^ {2}} \nabla_ {\perp} \delta \phi\right) + c \nabla \cdot \left(\frac {\boldsymbol {b} _ {0}}{B _ {0}} \times \nabla \cdot \delta \mathbb {P}\right) \\ + \frac {c ^ {2}}{4 \pi \omega} \nabla (k _ {\parallel} \delta \phi) \times \boldsymbol {b} _ {0} \cdot \nabla \left(\frac {\boldsymbol {b} _ {0} \cdot \nabla \times \boldsymbol {B} _ {0}}{B _ {0}}\right) \\ - \frac {c ^ {2}}{4 \pi \omega} \boldsymbol {B} _ {0} \cdot \nabla \left[ \frac {\nabla_ {\perp} ^ {2} (k _ {\parallel} \delta \phi)}{B _ {0}} \right]. \tag {A.8} \\ \end{array}
$$

In the $L _ { v _ { \mathrm { A } } } \gg L _ { \delta \phi }$ limit, rewrite (A.8) to get the ideal MHD equation with equilibrium current:

$$
\begin{array}{l} \frac {\omega (\omega - \omega_ {* \mathrm{P}})}{v _ {\mathrm{A}} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi + \mathrm{i} B _ {0} \cdot \nabla \left[ \frac {\nabla_ {\perp} ^ {2} (k _ {\parallel} \delta \phi)}{B _ {0}} \right] \\ - \mathrm{i} \nabla (k _ {\parallel} \delta \phi) \times \boldsymbol {b} _ {0} \cdot \nabla \left(\frac {\boldsymbol {b} _ {0} \cdot \nabla \times \boldsymbol {B} _ {0}}{B _ {0}}\right) \\ - \mathrm{i} \omega \frac {4 \pi}{c} \nabla \cdot \left(\frac {\boldsymbol {b} _ {0}}{B _ {0}} \times \nabla \cdot \delta \mathbb {P}\right) = 0. \tag {A.9} \\ \end{array}
$$

In section 3, we showed that in the long wavelength limit, the gyrokinetic formulation used in GTC reduces to this equation.

# Appendix B. The pressure term mismatch between gyrokinetic and MHD theory is negligible

For comparison, we write down the pressure terms (with the −iω4π/c coefficients removed) from the two different approaches of MHD and gyrokinetic:

$$
\mathrm{PT} _ {\mathrm{MHD}} = \nabla \cdot \left(\frac {\boldsymbol {b} _ {0}}{B _ {0}} \times \nabla \cdot \delta \mathbb {P}\right), \tag {B.1}
$$

$$
\mathrm{PT} _ {\mathrm{GK}} = \nabla \times \boldsymbol {b} _ {0} \cdot \nabla \left(\frac {\delta P _ {\parallel}}{B _ {0}}\right) + \boldsymbol {b} _ {0} \times \nabla B _ {0} \cdot \nabla \left(\frac {\delta P _ {\perp}}{B _ {0} ^ {2}}\right)
$$

$$
+ \frac {\nabla \times \boldsymbol {b} _ {0} \cdot \nabla B _ {0}}{B _ {0} ^ {2}} \delta P _ {\perp}
$$

$$
= \frac {\boldsymbol {b} _ {0} \times \nabla B _ {0}}{B _ {0} ^ {2}} \cdot \nabla (\delta P _ {\perp} + \delta P _ {\parallel}) + \frac {\nabla \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \cdot \nabla \delta P _ {\parallel}
$$

$$
+ \frac {\nabla \times \boldsymbol {B} _ {0} \cdot \nabla B _ {0}}{B _ {0} ^ {3}} (\delta P _ {\perp} - \delta P _ {\parallel}). \tag {B.2}
$$

Assuming δP is diagonal, which can be justified in the long wavelength limit $( k _ { \perp } \rho _ { \mathrm { i } } \ll 1 )$ :

$$
\begin{array}{l} \delta \mathbb {P} = \delta P _ {\parallel} \boldsymbol {b} _ {0} \boldsymbol {b} _ {0} + \delta P _ {\perp} (\mathbb {I} - \boldsymbol {b} _ {0} \boldsymbol {b} _ {0}) \\ = \delta P _ {\perp} \mathbb {I} + (\delta P _ {\parallel} - \delta P _ {\perp}) \boldsymbol {b} _ {0} \boldsymbol {b} _ {0}, \tag {B.3} \\ \end{array}
$$

we have:

$$
\begin{array}{l} \mathrm{PT} _ {\mathrm{MHD}} = \frac {\nabla \times \boldsymbol {B} _ {0} + \boldsymbol {b} _ {0} \times \nabla B _ {0}}{B _ {0} ^ {2}} \cdot \nabla \delta P _ {\perp} + \frac {\boldsymbol {b} _ {0} \times \nabla B _ {0}}{B _ {0} ^ {2}} \cdot \nabla \delta P _ {\parallel} \\ + \frac {(\nabla \times \boldsymbol {B} _ {0}) _ {\perp}}{B _ {0}} \cdot \nabla \left(\frac {\delta P _ {\parallel} - \delta P _ {\perp}}{B _ {0}}\right) \\ + \frac {\delta P _ {\parallel} - \delta P _ {\perp}}{B _ {0}} \left\{\nabla \cdot \left[ \frac {(\nabla \times \boldsymbol {B} _ {0}) _ {\perp}}{B _ {0}} \right] - \frac {\nabla \times \boldsymbol {B} _ {0} \cdot \nabla B _ {0}}{B _ {0} ^ {2}} \right\}. \tag {B.4} \\ \end{array}
$$

From a first glance, (B.4) seems to differ from (B.2). We calculate the mismatch:

$$
\begin{array}{l} \mathrm{PT} _ {\mathrm{MHD}} - \mathrm{PT} _ {\mathrm{GK}} = \nabla \cdot \left(\frac {b _ {0}}{B _ {0}} \times \nabla \cdot \delta \mathbb {P}\right) \\ - \left[ \underbrace {\frac {\boldsymbol {b} _ {0} \times \nabla B _ {0}}{B _ {0} ^ {2}} \cdot \nabla (\delta P _ {\perp} + \delta P _ {\parallel})} _ {\{1 \}} \right. \\ \underbrace {+ \frac {\nabla \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \cdot \nabla \delta P _ {\parallel}} _ {\{2 \}} \underbrace {+ \frac {\nabla \times \boldsymbol {B} _ {0} \cdot \nabla B _ {0}}{B _ {0} ^ {3}} (\delta P _ {\perp} - \delta P _ {\parallel})} _ {\{3 \}} \Bigg ] \\ = \frac {\nabla \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \cdot \nabla \delta P _ {\perp} - \frac {(\nabla \times \boldsymbol {B} _ {0}) _ {\parallel}}{B _ {0}} \cdot \nabla \left(\frac {\delta P _ {\parallel}}{B _ {0}}\right) \\ - \frac {(\nabla \times \boldsymbol {B} _ {0}) _ {\perp}}{B _ {0}} \cdot \nabla \left(\frac {\delta P _ {\perp}}{B _ {0}}\right) \\ + \frac {\delta P _ {\parallel}}{B _ {0}} \left\{\nabla \cdot \left[ \frac {(\nabla \times \boldsymbol {B} _ {0}) _ {\perp}}{B _ {0}} \right] - \frac {\nabla \times \boldsymbol {B} _ {0} \cdot \nabla B _ {0}}{B _ {0} ^ {2}} \right\} \\ - \frac {\delta P _ {\perp}}{B _ {0}} \nabla \cdot \frac {(\nabla \times \boldsymbol {B} _ {0}) _ {\perp}}{B _ {0}} \\ = \underbrace {\frac {(\nabla \times \boldsymbol {B} _ {0}) _ {\parallel}}{B _ {0} ^ {2}} \cdot \nabla (\delta P _ {\perp} - \delta P _ {\parallel})} _ {\{4 \}} \\ \underbrace {+ 2 \frac {(\nabla \times \boldsymbol {B} _ {0}) _ {\perp} \cdot \nabla B _ {0}}{B _ {0} ^ {3}} (\delta P _ {\perp} - \delta P _ {\parallel})} _ {\{5 \}} \\ \underbrace {+ \frac {\nabla \cdot [ (\nabla \times \boldsymbol {B} _ {0}) _ {\perp} ]}{B _ {0} ^ {2}} (\delta P _ {\parallel} - \delta P _ {\perp})} _ {\{6 \}}. \tag {B.5} \\ \end{array}
$$

It can be immediately seen that if $\delta P _ { \perp } = \delta P _ { \| }$ , e.g. in the isotropic or adiabatic limit, the mismatch vanishes. In the case of $\delta P _ { \perp } \ne \delta P _ { \| }$ , assuming ${ \cal O } ( \delta P _ { \perp } ) \sim { \cal O } ( \delta P _ { \| } ) \sim { \cal O } ( \delta P _ { \perp } \pm$ $\delta P _ { \| } )$ , the mismatch is shown below to be small compared with the pressure term as follows.

Here we use the scalings of ${ \cal O } ( k _ { \parallel } / k _ { \perp } ) \sim { \cal O } [ 1 / ( k _ { \perp } R _ { 0 } ) ] \sim$ $O ( a / R _ { 0 } ) \sim O ( \epsilon ) , O ( \beta R _ { 0 } / L _ { P _ { 0 } } ) \sim 1$ and $O [ ( 2 - s ) / q ] \sim 1 .$ . We first estimate the order of the terms of {1}, {2} and {3} to find out the leading order of the pressure term.

$$
O (\{1 \}) \sim \frac {k _ {\perp}}{R _ {0}} \frac {\delta P _ {\perp , \parallel}}{B _ {0}}, \tag {B.6}
$$

$$
O (\{2 \}) \sim \left(\frac {\beta k _ {\perp}}{2 L _ {P _ {0}}} + \frac {2 - s}{q} \frac {k _ {\parallel}}{R _ {0}}\right) \frac {\delta P _ {\perp , \parallel}}{B _ {0}}, \tag {B.7}
$$

$$
O (\{3 \}) \sim \frac {\beta}{2 L _ {P _ {0}} R _ {0}} \frac {\delta P _ {\perp , \parallel}}{B _ {0}}, \tag {B.8}
$$

$$
O \left(\frac {\{2 \}}{\{1 \}}\right) \sim \frac {\beta R _ {0}}{2 L _ {P _ {0}}} + \frac {2 - s}{q} \frac {k _ {\parallel}}{k _ {\perp}} \sim 1, \tag {B.9}
$$

$$
O \left(\frac {\{3 \}}{\{1 \}}\right) \sim \frac {\beta R _ {0}}{2 L _ {P _ {0}}} \frac {1}{k _ {\perp} R _ {0}} \sim O (\epsilon). \tag {B.10}
$$

The terms {1} and {2} are the leading order terms. Next we only need to compare the mismatch with one of the leading order terms {1}. Using (C.5) and (C.6) in appendix C, we obtain

$$
O (\{4 \}) \sim \frac {2 - s}{q B _ {0} R _ {0}} k _ {\parallel} \delta P _ {\perp , \parallel}, \tag {B.11}
$$

$$
O (\{5 \}) \sim O (\{6 \}) \sim \frac {\beta}{L _ {P _ {0}} R _ {0}} \frac {\delta P _ {\perp , \parallel}}{B _ {0}} \tag {B.12}
$$

$$
O \left(\frac {\{4 \}}{\{1 \}}\right) \sim \frac {2 - s}{q} \frac {k _ {\parallel}}{k _ {\perp}} \sim O (\epsilon), \tag {B.13}
$$

$$
O \left(\frac {\{5 \}}{\{1 \}}\right) \sim O \left(\frac {\{6 \}}{\{1 \}}\right) \sim \frac {\beta R _ {0} / L _ {P _ {0}}}{k _ {\perp} R _ {0}} \sim O (\epsilon). \tag {B.14}
$$

Hence, the mismatch is not important even in the presence of anisotropic perturbed pressure. Therefore, the gyrokinetic model reduces to the ideal MHD model in the long wavelength and linear limit.

# Appendix C. Estimation of some magnetic field parameters in a tokamak

This appendix is to provide the derivation of the estimation of some quantities used in appendix B.

Noting that the safety factor q $\approx r B _ { \zeta } / ( R _ { 0 } B _ { \theta } ) = \epsilon B _ { \zeta } / B _ { \theta }$ where $\epsilon = r / R _ { 0 }$ , the equilibrium magnetic field reads

$$
\boldsymbol {B} _ {0} = B _ {\theta} \hat {\boldsymbol {\theta}} + B _ {\zeta} \hat {\boldsymbol {\zeta}}
$$

$$
= B _ {\zeta} \left(\frac {\epsilon}{q} \hat {\boldsymbol {\theta}} + \hat {\boldsymbol {\zeta}}\right),
$$

where $B _ { \theta }$ and $B _ { \zeta }$ are the poloidal and toroidal components, respectively, while $\hat { \pmb { \theta } }$ and $\hat { \boldsymbol { \zeta } }$ are the unit vectors in the poloidal and toroidal directions, respectively. The toroidal vacuum field writes

$$
B _ {\zeta} = \frac {B _ {\mathrm{a}} R _ {0}}{R} = \frac {B _ {\mathrm{a}}}{1 + \epsilon \cos \theta}. \tag {C.1}
$$

This can be used to estimate the parallel component of $\nabla \times \mathbf { } B _ { 0 }$

$$
(\nabla \times \boldsymbol {B} _ {0}) _ {\parallel} \approx \frac {\hat {\zeta}}{r} \left[ \partial_ {r} \left(r \frac {\epsilon}{q} B _ {\zeta}\right) \right]
$$

$$
\approx \hat {\zeta} \frac {B _ {0}}{q R _ {0}} (2 - s), \tag {C.2}
$$

where

$$
s = \frac {r}{q} \frac {\mathrm{d} q}{\mathrm{d} r} \tag {C.3}
$$

is the magnetic shear. For the perpendicular component of $\nabla \times \boldsymbol { B } _ { 0 }$ , the force balance equation is used:

$$
\nabla P _ {0} = \frac {1}{c} \boldsymbol {J} _ {0} \times \boldsymbol {B} _ {0}
$$

$$
= \frac {1}{4 \pi} (\nabla \times \boldsymbol {B} _ {0}) \times \boldsymbol {B} _ {0}. \tag {C.4}
$$

Take $b _ { 0 } \times ( \mathrm { C . 4 } )$ to obtain:

$$
(\nabla \times \boldsymbol {B} _ {0}) _ {\perp} = \frac {4 \pi}{B _ {0}} \boldsymbol {b} _ {0} \times \nabla P _ {0}. \tag {C.5}
$$

Meanwhile,

$$
\nabla \cdot [ (\nabla \times \boldsymbol {B} _ {0}) _ {\perp} ] = 4 \pi \nabla \cdot \left(\frac {\boldsymbol {b} _ {0}}{B _ {0}} \times \nabla P _ {0}\right)
$$

$$
= \frac {4 \pi}{B _ {0} ^ {2}} (\nabla \times \boldsymbol {B} _ {0} + 2 \boldsymbol {b} _ {0} \times \nabla B _ {0}) \cdot \nabla P _ {0}. \tag {C.6}
$$

It is also straightforward to estimate these quantities:

$$
\nabla B _ {0} \approx - \frac {B _ {\mathrm{a}} R _ {0}}{R ^ {2}} \hat {\boldsymbol {R}} \approx - \frac {B _ {\mathrm{a}} R _ {0}}{R ^ {2}} (\hat {\boldsymbol {r}} \cos \theta - \hat {\boldsymbol {\theta}} \sin \theta), \tag {C.7}
$$

$$
\boldsymbol {b} _ {0} \times \nabla B _ {0} \approx \frac {B _ {\mathrm{a}} R _ {0}}{R ^ {2}} \left[ - \hat {\boldsymbol {r}} \sin \theta - \hat {\boldsymbol {\theta}} \cos \theta + \hat {\zeta} \frac {\epsilon}{q} \cos \theta \right] \tag {C.8}
$$

# Appendix D. Implementation of the equilibrium current terms

In this appendix, we first apply the parallel Ampere law \` constraint to the electron parallel equilibrium flow, then write the equilibrium current terms in magnetic coordinates, and finally normalize them so that they can be straightforwardly implemented into GTC.

# D.1. Electron equilibrium flow constrained by Ampere’s law \`

Using the parallel Ampere law ( \` 34), (28) becomes:

$$
0 = \partial_ {t} \delta n _ {\mathrm{e}} + \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}} \delta u _ {\parallel \mathrm{e}}}{B _ {0}}\right) + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}}}{B _ {0}}\right)
$$

$$
- n _ {0 \mathrm{e}} (\delta \boldsymbol {v} _ {* \mathrm{e}} + \boldsymbol {v} _ {E}) \cdot \frac {\nabla B _ {0}}{B _ {0}}
$$

$$
+ \delta \boldsymbol {B} \cdot \nabla \left(\sum_ {\alpha \neq \mathrm{e}} \frac {Z _ {\alpha} n _ {0 \alpha} u _ {\parallel 0 \alpha}}{e B _ {0}} - \frac {c}{4 \pi e B _ {0}} \boldsymbol {b} _ {0} \cdot \nabla \times \boldsymbol {B} _ {0}\right)
$$

$$
+ \frac {c \nabla \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \cdot \left[ \underbrace {- \frac {\nabla \delta P _ {\parallel \mathrm{e}}}{e}} _ {\{\mathrm{I} \}} \underbrace {- \frac {(\delta P _ {\perp \mathrm{e}} - \delta P _ {\parallel \mathrm{e}}) \nabla B _ {0}}{e B _ {0}}} _ {\{\mathrm{II} \}} + n _ {0 \mathrm{e}} \nabla \phi \right]
$$

$$
+ \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}} \delta u _ {\parallel \mathrm{e}}}{B _ {0}}\right) + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {\delta n _ {\mathrm{e}}}{B _ {0}}\right)
$$

$$
+ \frac {c \delta n _ {\mathrm{e}}}{B _ {0} ^ {2}} \boldsymbol {b} _ {0} \times \nabla B _ {0} \cdot \nabla \phi + \frac {c \delta n _ {\mathrm{e}}}{B _ {0} ^ {2}} \nabla \times \boldsymbol {B} _ {0} \cdot \nabla \phi . \tag {D.1}
$$

Term {II} compared with term {I} is of order $1 / ( k _ { \perp } R _ { 0 } ) \ll 1 _ { : }$ , so it can be dropped.

# D.2. Equilibrium current terms in magnetic coordinates

The magnetic coordinates [1, 18] are used in GTC, so the equilibrium magnetic field is expressed as

$$
\boldsymbol {B} _ {0} = g (\psi) \nabla \zeta + I (\psi) \nabla \theta + \delta (\psi , \theta) \nabla \psi \tag {D.2}
$$

$$
= q \nabla \psi \times \nabla \theta - \nabla \psi \times \nabla \zeta . \tag {D.3}
$$

The Jacobian is

$$
\mathcal {J} ^ {- 1} = \nabla \psi \cdot \nabla \theta \times \nabla \zeta = \frac {B _ {0} ^ {2}}{g q + I}. \qquad \mathrm{(D.4)}
$$

The curl of the magnetic field then reads

$$
\nabla \times \boldsymbol {B} _ {0} = g ^ {\prime} \nabla \psi \times \nabla \zeta + (I ^ {\prime} - \partial_ {\theta} \delta) \nabla \psi \times \nabla \theta , \tag {D.5}
$$

where the prime symbol ( ) denotes the derivative with respect to $\psi .$ . The parallel component writes

$$
\boldsymbol {b} _ {0} \cdot \nabla \times \boldsymbol {B} _ {0} = B _ {0} \frac {g (I ^ {\prime} - \partial_ {\theta} \delta) - I g ^ {\prime}}{g q + I}. \tag {D.6}
$$

The fifth term of (D.1) can be expanded into two components:

$$
\begin{array}{l} \frac {Z _ {\alpha}}{e} \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {0 \alpha} u _ {\parallel 0 \alpha}}{B _ {0}}\right) \\ \approx \frac {Z _ {\alpha}}{e} \nabla \delta A _ {\parallel} \times \boldsymbol {b} _ {0} \cdot \nabla \left(\frac {n _ {0 \alpha} u _ {\parallel 0 \alpha}}{B _ {0}}\right) \\ = \frac {\mathcal {J} ^ {- 1}}{B _ {0}} \bigg [ (g \partial_ {\theta} \delta A _ {\parallel} - I \partial_ {\zeta} \delta A _ {\parallel}) \partial_ {\psi} \left(\frac {n _ {0 \alpha} u _ {\parallel 0 \alpha}}{B _ {0}}\right) \\ + (\delta \partial_ {\zeta} \delta A _ {\parallel} - g \partial_ {\psi} \delta A _ {\parallel}) \partial_ {\theta} \left(\frac {n _ {0 \alpha} u _ {\parallel 0 \alpha}}{B _ {0}}\right) \\ \left. + \left(I \partial_ {\psi} \delta A _ {\parallel} - \delta \partial_ {\theta} \delta A _ {\parallel}\right) \partial_ {\zeta} \left(\frac {n _ {0 \alpha} u _ {\parallel 0 \alpha}}{B _ {0}}\right) \right], \tag {D.7} \\ \end{array}
$$

$$
\begin{array}{l} - \frac {c}{4 \pi e} \delta \boldsymbol {B} \cdot \nabla \left(\frac {\boldsymbol {b} _ {0} \cdot \nabla \times \boldsymbol {B} _ {0}}{B _ {0}}\right) \\ \approx - \frac {c}{4 \pi e} \nabla \delta A _ {\parallel} \times \boldsymbol {b} _ {0} \cdot \nabla \left[ \frac {g (I ^ {\prime} - \partial_ {\theta} \delta) - I g ^ {\prime}}{g q + I} \right] \\ = \frac {c}{4 \pi e} \frac {\mathcal {J} ^ {- 1}}{B _ {0}} \left[ - g (\partial_ {\psi} S) (\partial_ {\theta} \delta A _ {\parallel}) \right. \\ \left. + \left(I \partial_ {\psi} S + \frac {g \delta \partial_ {\theta} ^ {2} \delta}{g q + I}\right) \left(\partial_ {\zeta} \delta A _ {\parallel}\right) - \frac {g ^ {2} \partial_ {\theta} ^ {2} \delta}{g q + I} \left(\partial_ {\psi} \delta A _ {\parallel}\right) \right], \tag {D.8} \\ \end{array}
$$

where

$$
\begin{array}{l} \partial_ {\psi} S = \partial_ {\psi} \left[ \frac {g (I ^ {\prime} - \partial_ {\theta} \delta) - I g ^ {\prime}}{g q + I} \right] \\ = \frac {g (I ^ {\prime \prime} - \partial_ {\psi} \partial_ {\theta} \delta) - g ^ {\prime} \partial_ {\theta} \delta - I g ^ {\prime \prime}}{g q + I} \\ - \frac {[ g (I ^ {\prime} - \partial_ {\theta} \delta) - I g ^ {\prime} ] (g ^ {\prime} q + g q ^ {\prime} + I ^ {\prime})}{(g q + I) ^ {2}}. \tag {D.9} \\ \end{array}
$$

The sixth term of (D.1) becomes the summation of these two terms:

$$
\begin{array}{l} - \frac {c \nabla \times \boldsymbol {B} _ {0}}{e B _ {0} ^ {2}} \cdot \nabla \delta P _ {\parallel e} \\ = - \frac {c}{e (g q + I)} [ - g ^ {\prime} \partial_ {\theta} \delta P _ {\parallel \mathrm{e}} + (I ^ {\prime} - \partial_ {\theta} \delta) \partial_ {\zeta} \delta P _ {\parallel \mathrm{e}} ]. \tag {D.10} \\ \end{array}
$$

$$
n _ {0 \mathrm{e}} \frac {c \nabla \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \cdot \nabla \delta \phi = \frac {n _ {0 \mathrm{e}} c}{g q + I} [ - g ^ {\prime} \partial_ {\theta} \delta \phi + (I ^ {\prime} - \partial_ {\theta} \delta) \partial_ {\zeta} \delta \phi ]. \tag {D.11}
$$

The last term of (D.1) reads

$$
+ \frac {c \delta n _ {\mathrm{e}}}{B _ {0} ^ {2}} \nabla \times \boldsymbol {B} _ {0} \cdot \nabla \phi = \frac {c \delta n _ {\mathrm{e}}}{g q + I} \left[ - g ^ {\prime} \partial_ {\theta} \phi + \left(I ^ {\prime} - \partial_ {\theta} \delta\right) \partial_ {\zeta} \phi \right]. \tag {D.12}
$$

The $\nabla \times \boldsymbol { B } _ { 0 }$ term in (33) becomes

$$
\frac {m _ {\alpha} c v _ {\parallel} ^ {2}}{Z _ {\alpha} B _ {0} ^ {2}} \nabla \times \boldsymbol {B} _ {0} \cdot \nabla = \frac {m _ {\alpha} c v _ {\parallel} ^ {2}}{Z _ {\alpha} B _ {0} ^ {2}} \mathcal {J} ^ {- 1} \left[ - g ^ {\prime} \partial_ {\theta} + \left(I ^ {\prime} - \partial_ {\theta} \delta\right) \partial_ {\zeta} \right]. \tag {D.13}
$$

# D.3. Normalization of the equilibrium current terms

The normalization units and symbols in [1] are used. Normalize (D.1) to be

$$
\begin{array}{l} 0 = \partial_ {t} \delta n _ {\mathrm{e}} + \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}} \delta u _ {\parallel \mathrm{e}}}{B _ {0}}\right) + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}}}{B _ {0}}\right) \\ - n _ {0 \mathrm{e}} (\delta \boldsymbol {v} _ {* \mathrm{e}} + \boldsymbol {v} _ {E}) \cdot \frac {\nabla B _ {0}}{B _ {0}} \\ + \sum_ {\alpha \neq \mathrm{e}} Z _ {\alpha}   \delta B \cdot \nabla \left(\frac {n _ {0 \alpha} u _ {\parallel 0 \alpha}}{B _ {0}}\right) \\ - \frac {2}{\beta_ {a}} \frac {\rho_ {a} ^ {2}}{R _ {0} ^ {2}} \delta \boldsymbol {B} \cdot \nabla \left(\frac {\boldsymbol {b} _ {0} \cdot \nabla \times \boldsymbol {B} _ {0}}{B _ {0}}\right) \\ + \frac {\nabla \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \cdot \left[ - \nabla \delta P _ {\parallel \mathrm{e}} - \frac {\left(\delta P _ {\perp \mathrm{e}} - \delta P _ {\parallel \mathrm{e}}\right) \nabla B _ {0}}{B _ {0}} + n _ {0 \mathrm{e}} \cdot \nabla \phi \right] \\ + \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {0 \mathrm{e}} \delta u _ {\parallel \mathrm{e}}}{B _ {0}}\right) + B _ {0} \boldsymbol {v} _ {E} \cdot \nabla \left(\frac {\delta n _ {\mathrm{e}}}{B _ {0}}\right) \\ + \frac {\delta n _ {\mathrm{e}}}{B _ {0} ^ {2}} \boldsymbol {b} _ {0} \times \nabla B _ {0} \cdot \nabla \phi + \frac {\delta n _ {\mathrm{e}}}{B _ {0} ^ {2}} \nabla \times \boldsymbol {B} _ {0} \cdot \nabla \phi , \tag {D.14} \\ \end{array}
$$

where

$$
\beta_ {\mathrm{a}} = \frac {8 \pi n _ {\mathrm{a}} T _ {\mathrm{a}}}{B _ {\mathrm{a}} ^ {2}}, \tag {D.15}
$$

$$
\rho_ {\mathrm{a}} ^ {2} = \frac {T _ {\mathrm{a}}}{m _ {\mathrm{p}} \Omega_ {\mathrm{p}} ^ {2}}, \tag {D.16}
$$

with $T _ { \mathrm { a } }$ being the electron on-axis temperature. Normalize (D.7)–(D.12) to obtain:

$$
\begin{array}{l} Z _ {\alpha} \delta \boldsymbol {B} \cdot \nabla \left(\frac {n _ {0 \alpha} u _ {\parallel 0 \alpha}}{B _ {0}}\right) \\ = \frac {\mathcal {J} ^ {- 1}}{B _ {0}} \left[ \left(g \partial_ {\theta} \delta A _ {\parallel} - I \partial_ {\zeta} \delta A _ {\parallel}\right) \partial_ {\psi} \left(\frac {n _ {0 \alpha} u _ {\parallel 0 \alpha}}{B _ {0}}\right) \right. \\ + (\delta \partial_ {\zeta} \delta A _ {\parallel} - g \partial_ {\psi} \delta A _ {\parallel}) \partial_ {\theta} \left(\frac {n _ {0 \alpha} u _ {\parallel 0 \alpha}}{B _ {0}}\right) \\ \left. + \left(I \partial_ {\psi} \delta A _ {\parallel} - \delta \partial_ {\theta} \delta A _ {\parallel}\right) \partial_ {\zeta} \left(\frac {n _ {0 \alpha} u _ {\parallel 0 \alpha}}{B _ {0}}\right) \right], \tag {D.17} \\ \end{array}
$$

$$
\begin{array}{l} - \frac {2}{\beta_ {\mathrm{a}}} \frac {\rho_ {\mathrm{a}} ^ {2}}{R _ {0} ^ {2}} \delta \boldsymbol {B} \cdot \nabla \left(\frac {\boldsymbol {b} _ {0} \cdot \nabla \times \boldsymbol {B} _ {0}}{B _ {0}}\right) \\ = \frac {2}{\beta_ {\mathrm{a}}} \frac {\rho_ {\mathrm{a}} ^ {2}}{R _ {0} ^ {2}} \frac {\mathcal {J} ^ {- 1}}{B _ {0}} \left[ - g (\partial_ {\psi} S) (\partial_ {\theta} \delta A _ {\parallel}) \right. \\ \left. + \left(I \partial_ {\psi} S + \frac {g \delta \partial_ {\theta} ^ {2} \delta}{g q + I}\right) \left(\partial_ {\zeta} \delta A _ {\parallel}\right) - \frac {g ^ {2} \partial_ {\theta} ^ {2} \delta}{g q + I} \left(\partial_ {\psi} \delta A _ {\parallel}\right) \right], \tag {D.18} \\ \end{array}
$$

$$
\begin{array}{l} \partial_ {\psi} S = \partial_ {\psi} \left[ \frac {g (I ^ {\prime} - \partial_ {\theta} \delta) - I g ^ {\prime}}{g q + I} \right] \\ = \frac {g (I ^ {\prime \prime} - \partial_ {\psi} \partial_ {\theta} \delta) - g ^ {\prime} \partial_ {\theta} \delta - I g ^ {\prime \prime}}{g q + I} \\ - \frac {[ g (I ^ {\prime} - \partial_ {\theta} \delta) - I g ^ {\prime} ] (g ^ {\prime} q + g q ^ {\prime} + I ^ {\prime})}{(g q + I) ^ {2}}, \tag {D.19} \\ \end{array}
$$

$$
- \frac {\nabla \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \cdot \nabla \delta P _ {\parallel \mathrm{e}} = - \frac {1}{g q + I} \left[ - g ^ {\prime} \partial_ {\theta} \delta P _ {\parallel \mathrm{e}} + \left(I ^ {\prime} - \partial_ {\theta} \delta\right) \partial_ {\zeta} \delta P _ {\parallel \mathrm{e}} \right], \tag {D.20}
$$

$$
n _ {0 \mathrm{e}} \frac {\nabla \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \cdot \nabla \phi = \frac {n _ {0 \mathrm{e}}}{g q + I} [ - g ^ {\prime} \partial_ {\theta} \phi + (I ^ {\prime} - \partial_ {\theta} \delta) \partial_ {\zeta} \phi ], \tag {D.21}
$$

$$
\frac {\delta n _ {\mathrm{e}}}{B _ {0} ^ {2}} \nabla \times \boldsymbol {B} _ {0} \cdot \nabla \phi = \frac {\delta n _ {\mathrm{e}}}{g q + I} \left[ - g ^ {\prime} \partial_ {\theta} \phi + \left(I ^ {\prime} - \partial_ {\theta} \delta\right) \partial_ {\zeta} \phi \right]. \tag {D.22}
$$

# Appendix E. Magnetic field model with finite $\nabla \times B _ { 0 }$

In this appendix we keep the normalized quantities. All quantities in this appendix are equilibrium quantities, so the equilibrium subscript 0 for the magnetic field is omitted. The equilibrium geometry in GTC can either be taken from EFIT [19] as numerical accurate representation [20], or specified as the analytic approximate model. A simple analytic equilibrium in GTC for the magnetic field model is

$$
B = 1 - \epsilon \cos \theta + O (\epsilon^ {2}), \tag {E.1}
$$

$$
I = 0 + O (\epsilon^ {2}), \tag {E.2}
$$

$$
g = 1 + O (\epsilon^ {2}), \tag {E.3}
$$

$$
\delta = 0 + O (\epsilon), \tag {E.4}
$$

$$
\theta = \theta_ {0} + O (\epsilon), \tag {E.5}
$$

$$
\zeta = \zeta_ {0} + O (\epsilon), \tag {E.6}
$$

where $\epsilon = r / R _ { 0 }$ is the normalized radial coordinate, $\theta _ { 0 }$ and $\zeta _ { 0 }$ are the geometric poloidal and toroidal angles, and θ and $\zeta$ are the corresponding magnetic coordinates. Such a field model makes all the derivatives of $g$ and I in (D.2) zero, thus leading to zero equilibrium current. Here we extend this simple field model to a higher order one to recover the equilibrium current.

We assume concentric circular magnetic surfaces.

$$
^ \prime = \frac {\mathrm{d}}{\mathrm{d} \psi} = \frac {\mathrm{d} \epsilon}{\mathrm{d} \psi} \frac {\mathrm{d}}{\mathrm{d} \epsilon} = \frac {q}{\epsilon} \frac {\mathrm{d}}{\mathrm{d} \epsilon}, \tag {E.7}
$$

In the large-aspect-ratio limit, we expand the field related quantities with respect to :

$$
B = 1 - \epsilon \cos \theta_ {0} + \epsilon^ {2} B _ {2} + \epsilon^ {3} B _ {3} + \dots , \tag {E.8}
$$

$$
I = \epsilon^ {2} I _ {2} + \epsilon^ {3} I _ {3} + \dots , \tag {E.9}
$$

$$
g = 1 + \epsilon^ {2} g _ {2} + \epsilon^ {3} g _ {3} + \dots , \tag {E.10}
$$

$$
\theta = \theta_ {0} + \epsilon \theta_ {1} + \epsilon^ {2} \theta_ {2} + \dots , \tag {E.11}
$$

$$
\zeta = \zeta_ {0} + \epsilon \zeta_ {1} + \epsilon^ {2} \zeta_ {2} + \dots , \tag {E.12}
$$

where $g _ { i }$ and $I _ { i } ( i = 2 , 3 , . . . )$ are functions of the safety factor $q ;$ and $B _ { i } , \theta _ { i }$ and $\zeta _ { i } ( i = 1 , 2 , . . . )$ are periodic functions of $\theta _ { 0 }$ .

We want the field model to satisfy these conditions.

• The Jacobian satisfies $\mathcal { T } ^ { - 1 } = \nabla \psi \cdot \nabla \theta \times \nabla \zeta = B ^ { 2 } / ( g q +$ I ) so that I is a function of only ψ (equivalently , because of concentric-circular flux surfaces).   
• The radial component of the field is zero because of concentric-circular flux surfaces: $B _ { \epsilon } = \epsilon \delta / q + I \partial _ { \epsilon } \theta +$ $g \partial _ { \epsilon } \zeta = 0$ .   
• The field magnitude expression is consistent with the covariant representation: $\boldsymbol { B } = | \delta \nabla \psi + I \nabla \theta + g \nabla \zeta |$ .   
• The field line is straight in the (θ , ζ ) space, so $\boldsymbol { B } \cdot \boldsymbol { \nabla } \zeta / ( B$ · $\nabla \theta ) ~ = ~ q ( \psi )$ with q being the safety factor which is independent of θ and ζ .

By plugging the expansions (E.8)–(E.12) into the above conditions, and solving them up to the O() order, we obtain

$$
B = 1 - \epsilon \cos \theta_ {0} + O (\epsilon^ {2}), \tag {E.13}
$$

$$
\delta = \epsilon \sin \theta_ {0} + O (\epsilon^ {2}) = \epsilon \sin \theta + O (\epsilon^ {2}), \tag {E.14}
$$

$$
I = \frac {\epsilon^ {2}}{q} + O (\epsilon^ {4}), \tag {E.15}
$$

$$
I ^ {\prime} = 2 - s + O (\epsilon^ {2}), \tag {E.16}
$$

$$
g = 1 + O (\epsilon^ {2}), \tag {E.17}
$$

$$
g ^ {\prime} = O (\epsilon^ {0}), \tag {E.18}
$$

$$
\theta = \theta_ {0} - \epsilon \sin \theta_ {0} + O (\epsilon^ {2}), \tag {E.19}
$$

$$
\theta_ {0} = \theta + \epsilon \sin \theta + O (\epsilon^ {2}), \tag {E.20}
$$

$$
\zeta = \zeta_ {0} + O (\epsilon^ {4}), \tag {E.21}
$$

$$
\begin{array}{l} \nabla \times \boldsymbol {B} = O (\epsilon^ {0}) \nabla \psi \times \nabla \zeta \\ + [ (2 - s) - \epsilon \cos \theta + O (\epsilon^ {2}) ] \nabla \psi \times \nabla \theta , \tag {E.22} \\ \end{array}
$$

$$
\boldsymbol {b} \cdot \nabla \times \boldsymbol {B} = \frac {\mathcal {J} ^ {- 1}}{B} [ (2 - s) - \epsilon \cos \theta_ {0} + O (\epsilon) ]. \tag {E.23}
$$

Although it is straightforward to solve the equations up to the $O ( \epsilon ^ { 2 } )$ order, such a model would not be very useful because other effects come into play at the order of $O ( \epsilon ^ { 2 } )$ or even lower, such as the Shafranov shift and the finite pressure gradient effect. All of those effects are retained in the numerical equilibrium using EFIT solution. The field model of order $O ( \epsilon ) , \mathrm { i . e . } ( \mathrm { E . } 1 3 )  – ( \mathrm { E . } 2 1 )$ , is good enough to recover the parallel current and is therefore implemented. This first-order set of equilibrium is similar to an earlier GTC electrostatic simulation using analytic equilibrium [21]. It is straightforward to show that in (D.17)–(D.22) the terms containing the nonorthogonality factor δ are one order smaller than the leading order, and hence are dropped in the implementation for simplicity.

# References

[1] Holod I., Zhang W.L., Xiao Y. and Lin Z. 2009 Electromagnetic formulation of global gyrokinetic

particle simulation in toroidal geometry Phys. Plasmas 16 122307   
[2] Lin Z., Hahm T.S., Lee W.W., Tang W.M. and White R.B. 1998 Turbulent transport reduction by zonal flows: massively parallel simulations Science 281 1835–7   
[3] Nishimura Y. 2009 Excitation of low-n toroidicity induced Alfven eigenmodes by energetic particles in global ´ gyrokinetic tokamak plasmas Phys. Plasmas 16 030702   
[4] Deng W., Lin Z., Holod I., Wang X., Xiao Y. and Zhang W. 2010 Gyrokinetic particle simulations of reversed shear Alfven eigenmode excited by antenna and fast ions ´ Phys. Plasmas 17 112504   
[5] Zhang H.S., Lin Z., Holod I., Wang X., Xiao Y. and Zhang W.L. 2010 Gyrokinetic particle simulation of beta-induced Alfven eigenmode ´ Phys. Plasmas 17 112505   
[6] Berk H.L., Borba D.N., Breizman B.N., Pinches S.D. and Sharapov S.E. 2001 Theoretical interpretation of Alfven´ cascades in tokamaks with nonmonotonic q profiles Phys. Rev. Lett. 87 185002   
[7] Bussac M.N., Pellat R., Edery D. and Soule J.L. 1975 Internal kink modes in toroidal plasmas with circular cross sections Phys. Rev. Lett. 35 1638–41   
[8] Brizard A.J. and Hahm T.S. 2007 Foundations of nonlinear gyrokinetic theory Rev. Mod. Phys. 79 421–68   
[9] Lee W.W. 1987 Gyrokinetic particle simulation model J. Comput. Phys. 72 243–69   
[10] Lin Z. and Lee W.W. 1995 Method for solving the gyrokinetic Poisson equation in general geometry Phys. Rev. E 52 5646   
[11] Lin Z. and Chen L. 2001 A fluid–kinetic hybrid electron model for electromagnetic simulations Phys. Plasmas 8 1447–50   
[12] Hinton F.L. and Hazeltine R.D. 1976 Theory of plasma transport in toroidal confinement systems Rev. Mod. Phys. 48 239–308   
[13] Frieman E.A. and Chen L. 1982 Nonlinear gyrokinetic equations for low-frequency electromagnetic waves in general plasma equilibria Phys. Fluids 25 502–8   
[14] Biglari H. and Chen L. 1991 Unified theory of resonant excitation of kinetic ballooning modes by energetic ions and alpha particles in tokamaks Phys. Rev. Lett. 67 3681–4   
[15] Breizman B.N., Pekker M.S., Sharapov S.E. and JET EFDA contributors 2005 Plasma pressure effect on Alfven cascade´ eigenmodes Phys. Plasmas 12 112506   
[16] Breizman B.N., Berk H.L., Pekker M.S., Pinches S.D. and Sharapov S.E. 2003 Theory of Alfven eigenmodes in shear ´ reversed plasmas Phys. Plasmas 10 3649–60   
[17] Weiland J. 2000 Collective Modes in Inhomogeneous Plasma: Kinetic and Advanced Fluid Theory (Plasma Physics Series) (Bristol: Institute of Physics)   
[18] White R.B. 1990 Canonical Hamiltonian guiding center variables Phys. Fluids B 2 845–7   
[19] Lao L.L., St John H., Stambaugh R.D., Kellman A.G. and Pfeiffer W. 1985 Reconstruction of current profile parameters and plasma shapes in tokamaks Nucl. Fusion 25 1611   
[20] Xiao Y. et al 2012 Microturbulence simulation in general geometry, in preparation   
[21] Lin Z., Ethier S., Hahm T.S. and Tang W.M. 2002 Size scaling of turbulent transport in magnetically confined plasmas Phys. Rev. Lett. 88 195004