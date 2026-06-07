# Thermal ion kinetic effects and Landau dampingin fishbone modes

Chang Liu 1, †, Stephen C. Jardin 1, Jian Bao2, Nikolai Gorelenkov 1 ,Dylan P. Brennan 3, James Yang 1 and Mario Podesta 1

1Princeton Plasma Physics Laboratory, Princeton, NJ 08540, USA

2Institute of Physics, Chinese Academy of Sciences, Beijing 100190, PR China

3Independent Scholar

(Received 19 May 2022; revised 15 September 2022; accepted 15 September 2022)

The kinetic–magnetohydrodynamic (MHD) hybrid simulation approach for macroscopicinstabilities in plasmas can be extended to include the kinetic effects of both thermal ionsand energetic ions. The new coupling scheme includes synchronization of the densityand parallel velocity between thermal ions and MHD, in addition to pressure coupling,to ensure the quasineutrality condition and avoid numerical errors. The new approachhas been implemented in the kinetic-MHD code M3D-C1-K, and was used to studythe thermal ion kinetic effects and Landau damping in fishbone modes in both DIII-Dand NSTX. It is found that the thermal ion kinetic effects can cause an increase of thefrequencies of the non-resonant n 1 fishbone modes driven by energetic particles for$q _ { \mathrm { m i n } } > 1$ , and Landau damping can provide additional stabilization effects. A nonlinearsimulation for n 1 fishbone mode in NSTX is also performed, and the perturbation onmagnetic flux surfaces and the transport of energetic particles are calculated.

Key words: fusion plasma, plasma instabilities, plasma simulation

# 1. Introduction

The kinetic effects of thermal ions can become more important for physics studiestargeting fusion reactors, given the large ion temperature $( T _ { i } > 1 0 \mathrm { k e V } )$ and the presenceof high-energy alpha particles. In recent DIII-D experiments, it was observed that thermalions can drive both high-frequency chirping modes (Du et al. 2021) and beta-inducedAlfvén-acoustic eigenmodes (BAAEs)/low-frequency Alfvén modes (Gorelenkov et al.2009; Choi et al. 2021; Ma et al. 2022). These modes can lead to degradation of plasmaconfinement or even minor disruption. It is therefore necessary to incorporate these effectsin numerical simulation models for ITER and future reactors.

Although kinetic–magnetohydrodynamic models have been proposed before withthermal ions (Cheng & Johnson 1999; Park et al. 1999), it is challenging to include thethermal ion kinetic effects in hybrid simulation models (Todo & Sato 1998; Fu et al. 2006;Kim 2008), which combine particle-in-cell (PIC) and magnetohydrodynamics (MHD)simulations. These models were developed for simulating the physics of enegetic particles(EPs) or fast ions, which come from neutral beam injection or ion cyclotron resonanceheating (ICRH). The EPs can have a pressure or perpendicular current that is comparableto the thermal ions or electrons, but their density or momentum is often relatively smallcompared with the thermal ions. Their kinetic effects can then be included in the MHDframework through pressure or current coupling by adding corresponding terms in themomentum equation.

There are two major issues when extending this approach to thermal ions. First, since theMHD density and momentum equations are derived by taking moments of ion and electronkinetic equations, when thermal ion kinetic equations are calculated separately, theseMHD equations become redundant and the error between the two approaches can leadto numerical issues or even parasitic modes. Second, as ions and electrons are calculatedseparately (one as kinetic particles and one as a fluid component), the parallel electricforce between them must be calculated as a connection, which is often missing in idealMHD calculations or treated as a high-order two-fluid effect. These issues can be mitigatedby using a fully implicit or predictor–corrector method for particle pushing and MHDequation calculation (Barnes, Cheng & Parker 2008), with a cost of computation time.

In this paper, we describe a new kinetic–MHD coupling scheme, which is similar to theone used in the MEGA code for studying thermal ion kinetic effects in Large HelicalDevice (LHD) plasmas (Sato & Todo 2019, 2020). In this scheme, in addition to thecoupling terms in the MHD momentum equation, we have two more equations to connectthe MHD and kinetic parts. One is the synchronization of the parallel velocity between thekinetic ions and the MHD, and the other is the synchronization of ion density. These twonew equations are introduced to ensure quasineutrality and to avoid parasitic modes.

In this kinetic–MHD model, all the ions, including the thermal ones and the fast ones,are modelled as kinetic particles using the PIC method. The MHD equation is in chargeof calculating the evolution of fields and the electron pressure and temperature. Theparallel electric field caused by separation of electrons and ions is also added in the ionkinetic equations. This scheme is implemented in the kinetic–MHD code M3D-C1-K (Liuet al. 2022), which is based on the finite-element MHD code M3D-C1 (Ferraro & Jardin2009; Jardin et al. 2012). It is found that the semi-implicit method introduced for solvingthe MHD equations (Jardin et al. 2012) is helpful for stabilizing numerical instabilitiesafter including ion kinetic terms, and the simulation can run with large timesteps to savecomputation time.

Using this new model, we investigate the kinetic effects of thermal ions, especiallyLandau damping, in kinetic MHD simulations. We first tested the new simulation model inan ion acoustic wave (IAW) simulation, and achieved good agreement of mode frequencyand damping rate with the theory. We then studied n 1 (n is the toroidal mode number)fishbone modes using DIII-D and NSTX equilibrium with $q _ { \mathrm { m i n } }$ (the minimum safety factor)slightly larger than 1. This fishbone mode, which is connected to the non-resonant (1,1)kink mode, has been studied before using kinetic–MHD simulation without thermal ionkinetic effects (Brennan, Kim & Haye 2012; Wang et al. 2013; Shen et al. 2017, 2020).

We find that, for simulation with only fast ions treated kinetically, the dominant n 1mode has a transition from a classical fishbone mode to a Alfvén eigenmode (AE)like mode as $q _ { \mathrm { m i n } }$ increases, with a significant increase of mode frequency, which isconsistent with the NIMROD simulation results (Brennan et al. 2012). After adding akinetic treatment of the thermal ions, the frequencies of the fishbone modes increase andthe growth rates decrease. The AE-like mode branch becomes stable. These simulationresults indicate that both of the two modes are strongly affected by the Landau dampingeffect from thermal ions, which was not considered in previous kinetic–MHD simulations.

In addition, we undertook a nonlinear simulation for the fishbone mode to study the modesaturation and the effects on particle transport.

The paper is organized as follows. In $\ S 2$ we discuss the kinetic–MHD coupling schemeincluding the thermal ions, with density and parallel velocity synchronization. In $\ S 3$ wepresent the simulation results of IAWs using the new scheme, and compare the Landaudamping rates with theoretical results. In $\ S 4$ we show the numerical simulation of $n = 1$fishbone modes in a DIII-D equilibrium without and with the thermal ion kinetic effects.In $\ S 5$ we describe similar simulations in NSTX scenarios, using a more realistic EPdistribution. In $\ S 6$ we show the results of a nonlinear simulation of fishbones in NSTX,focusing on the mode saturation behaviour. Finally, the summary is given in $\ S 7$ .

# 2. Kinetic–MHD model with thermal ion kinetic effects

In this section we present the kinetic–MHD model implemented in the M3D-C1-Kcode. The code was initially developed as a kinetic module for the extended MHD codeM3D-C1 (Jardin et al. 2012) using a pressure coupling scheme, which is similar to otherkinetic–MHD codes like M3D-K (Fu et al. 2006) and NIMROD (Kim 2008). The particleequation of motion, particle weight equations and coupling scheme are described in Liuet al. (2022). In the new version of M3D-C1-K, we treat both the thermal ions and fastions as kinetic particles and calculate their dynamics using the PIC method, and electronsare treated using a fluid model. The MHD equations with kinetic coupling are as follows:

$$
\rho \left[ \frac {\partial \boldsymbol {v} _ {\perp}}{\partial t} + (\boldsymbol {v} _ {\perp} + \boldsymbol {v} _ {\parallel} \boldsymbol {b}) \cdot \nabla \boldsymbol {v} _ {\perp} \right] = \boldsymbol {J} \times \boldsymbol {B} - \nabla_ {\perp} p _ {e} - \nabla_ {\perp} \cdot [ P _ {i \parallel} \boldsymbol {b b} + P _ {i \perp} (\boldsymbol {I} - \boldsymbol {b b}) ]
$$

$$
- \nabla_ {\perp} \cdot \left[ P _ {f \parallel} \boldsymbol {b b} + P _ {f \perp} (\boldsymbol {I} - \boldsymbol {b b}) \right] + \nu \nabla^ {2} \boldsymbol {v} _ {\perp}, \tag {2.1}
$$

$$
\boldsymbol {J} = \frac {1}{\mu_ {0}} \nabla \times \boldsymbol {B}, \tag {2.2}
$$

$$
\frac {\partial \boldsymbol {B}}{\partial t} = - \nabla \times \boldsymbol {E}, \tag {2.3}
$$

$$
\boldsymbol {E} = - \boldsymbol {v} _ {\perp} \times \boldsymbol {B} + \eta \boldsymbol {J}. \tag {2.4}
$$

Here, $\rho$ is the total ion mass density, ${ \pmb v } _ { \parallel }$ and ${ \pmb v } _ { \bot }$ are the MHD velocity parallel andperpendicular to the magnetic field B, J is the plasma current density, $E$ is the electricfield, ν and $\eta$ are the viscosity and resistivity coefficients, $P _ { \parallel }$ and $P _ { \perp }$ are the parallel andperpendicular components of the ion pressure tensor and the subscripts i and $f$ representthermal ions and fast ions. The electron pressure $p _ { e }$ can either be calculated with theconvection and diffusion terms

$$
\frac {\partial p _ {e}}{\partial t} + \left(\boldsymbol {v} _ {\perp} + \boldsymbol {v} _ {\parallel} \boldsymbol {b}\right) \cdot \nabla p _ {e} = - \gamma_ {e} p _ {e} \nabla \cdot \left[ \left(\boldsymbol {v} _ {\perp} + \boldsymbol {v} _ {\parallel} \boldsymbol {b}\right) \right] + n _ {e} \nabla \cdot \left[ \kappa_ {\perp} \boldsymbol {I} + \kappa_ {\parallel} \boldsymbol {b b} \right] \cdot \nabla \left(\frac {p _ {e}}{n _ {e}}\right), \tag {2.5}
$$

or as a product of density and electron temperature $( p _ { e } = n _ { e } T _ { e } )$ . The temperature can becalculated separately

$$
\frac {\partial T _ {e}}{\partial t} + \left(\boldsymbol {v} _ {\perp} + \boldsymbol {v} _ {\parallel} \boldsymbol {b}\right) \cdot \nabla T _ {e} = - (\gamma_ {e} - 1) T _ {e} \nabla \cdot \left[ \left(\boldsymbol {v} _ {\perp} + \boldsymbol {v} _ {\parallel} \boldsymbol {b}\right) \right] + \nabla \cdot \left[ \kappa_ {\perp} \boldsymbol {I} + \kappa_ {\parallel} \boldsymbol {b b} \right] \cdot \nabla T _ {e}, \tag {2.6}
$$

where $\gamma _ { e }$ is the electron specific heat ratio and $\kappa _ { \parallel }$ and $\kappa _ { \perp }$ are the parallel and perpendicularheat transport coefficients.

The kinetic ion orbit follows the guiding-centre equation of motion

$$
\frac {\mathrm{d} X}{\mathrm{d} t} = \frac {1}{B ^ {\star}} \left[ V _ {\parallel} \boldsymbol {B} ^ {\star} - \boldsymbol {b} \times \left(E - \frac {\mu}{q} \nabla B\right) \right], \tag {2.7}
$$

$$
m \frac {\mathrm{d} V _ {\parallel}}{\mathrm{d} t} = \frac {1}{B ^ {\star}} B ^ {\star} \cdot (q E - \mu \nabla B), \tag {2.8}
$$

where

$$
\boldsymbol {B} ^ {\star} = \boldsymbol {B} + \frac {m V _ {\parallel}}{q} \nabla \times \boldsymbol {b}, \tag {2.9}
$$

$$
B ^ {\star} = B ^ {\star} \cdot b, \tag {2.10}
$$

$$
E ^ {\star} = E - \frac {1}{n _ {e} e} \nabla_ {\parallel} p _ {e}. \tag {2.11}
$$

Here, X is the particle guiding-centre location, $V _ { \parallel }$ the particle parallel velocity, $m$ is theion mass, $\mu = m V _ { \perp } ^ { 2 } / 2 B$ is the magnetic moment and $\pmb { b } = \pmb { B } / B$ . Note that the electric field$E ^ { \star }$ ⊥has an additional term in the parallel direction, $- \nabla _ { \| } p _ { e } / n _ { e } e$ . This term is obtained byignoring the inertial term in the electron momentum equation in the parallel direction.

Assuming that the ion distribution is given as a function of location $X ,$ , energy $\mathcal { E } =$$( 1 / 2 ) m V ^ { 2 }$ and pitch angle $\xi = V _ { \parallel } / V$ , the weight equation for $\delta f$ calculation is obtainedfrom drift kinetic equations

$$
\frac {\mathrm{d} w}{\mathrm{d} t} = - \alpha \left[ \left(\frac {\mathrm{d} X}{\mathrm{d} t}\right) _ {1} \cdot \nabla + \left(\frac {\mathrm{d} \mathcal {E}}{\mathrm{d} t}\right) _ {1} \frac {\partial}{\partial \mathcal {E}} + \left(\frac {\mathrm{d} \xi}{\mathrm{d} t}\right) _ {1} \frac {\partial}{\partial \xi} \right] \ln f _ {0}, \tag {2.12}
$$

where

$$
\left(\frac {\mathrm{d} \boldsymbol {X}}{\mathrm{d} t}\right) _ {1} = \frac {\boldsymbol {E} \times \boldsymbol {B}}{B ^ {2}} + V _ {\parallel} \delta \boldsymbol {b}, \tag {2.13}
$$

$$
\left(\frac {\mathrm{d} \mathcal {E}}{\mathrm{d} t}\right) _ {1} = \left[ V _ {\parallel} \boldsymbol {b} + \frac {m V _ {\parallel} ^ {2}}{q B} \boldsymbol {b} \cdot \nabla \times \boldsymbol {b} + \frac {\mu}{q B} \boldsymbol {b} \times \nabla B \right] \cdot q E ^ {\star}, \tag {2.14}
$$

$$
\left(\frac {\mathrm{d} \xi}{\mathrm{d} t}\right) _ {1} = \frac {1}{V} \frac {\mathrm{d} V _ {\parallel}}{\mathrm{d} t} - \frac {2 V _ {\parallel}}{m V ^ {3}} \frac {\mathrm{d} \mathcal {E}}{\mathrm{d} t}, \tag {2.15}
$$

$$
\left(\frac {\mathrm{d} V _ {\parallel}}{\mathrm{d} t}\right) _ {1} = \left[ \boldsymbol {b} + \frac {m V _ {\parallel}}{q B} \nabla \times \boldsymbol {b} \right] \cdot \frac {q}{m} E ^ {*} + \delta \boldsymbol {b} \cdot \left(- \frac {\mu}{m} \nabla B\right), \tag {2.16}
$$

and $\alpha = 1$ for linear calculations and $\alpha = 1 - w$ for nonlinear calculations. Alternatively,one can calculate the difference between the results of the equations of motion withequilibrium and perturbed fields to obtain these $( \cdot \cdot \cdot ) _ { 1 }$ terms.

Finally, the density, parallel velocity and pressure for thermal (subscript i) and fast(subscript f ) ions used in the MHD equations are calculated from particle deposition on

fields

$$
\delta n _ {i, f} (\boldsymbol {x}) = \sum_ {k _ {i, f}} \left(w _ {k _ {i, f}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {\star}}\right) S \left(\boldsymbol {x} - \boldsymbol {x} _ {k _ {i, f}}\right), \tag {2.17}
$$

$$
\delta \rho = m _ {i} \delta n _ {i} + m _ {f} \delta n _ {f}, \tag {2.18}
$$

$$
\delta n _ {e} = Z _ {i} \delta n _ {i} + Z _ {f} \delta n _ {f}, \tag {2.19}
$$

$$
\delta v _ {\parallel} (\boldsymbol {x}) = \frac {1}{n _ {e 0} + \delta n _ {e}} \left[ \sum_ {k _ {i}} Z _ {i} V _ {\parallel , k _ {i}} \left(w _ {k _ {i}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {\star}}\right) S (\boldsymbol {x} - \boldsymbol {x} _ {k}) - Z _ {i} n _ {i 0} v _ {\parallel i, 0} \right.
$$

$$
\left. + \sum_ {k _ {f}} Z _ {f} V _ {\parallel , k _ {f}} \left(w _ {k _ {f}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {*}}\right) S \left(\boldsymbol {x} - \boldsymbol {x} _ {k}\right) - Z _ {f} n _ {f 0} v _ {\parallel f, 0} \right], \tag {2.20}
$$

$$
\delta P _ {\parallel i, f} (\boldsymbol {x}) = \sum_ {k _ {i, f}} m _ {i, f} V _ {\parallel , k _ {i, f}} ^ {2} \left(w _ {k _ {i, f}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {*}}\right) S \left(\boldsymbol {x} - \boldsymbol {x} _ {k _ {i, f}}\right), \tag {2.21}
$$

$$
\delta P _ {\perp i, f} (\boldsymbol {x}) = \sum_ {k _ {i, f}} \mu_ {k _ {i, f}} B _ {0} \left(w _ {k _ {i, f}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {\star}} + \frac {\delta B _ {\parallel}}{B _ {0}}\right) S \left(\boldsymbol {x} - \boldsymbol {x} _ {k _ {i, f}}\right). \tag {2.22}
$$

Here, $S$ is the particle shape function, $k _ { i , f }$ are indices of particles, $m _ { i }$ and $m _ { f }$ are theion mass, $Z _ { i }$ and $Z _ { f }$ are ion effective charge, and $v _ { \parallel 0 }$ is the parallel velocity of the ionequilibrium distribution $f _ { 0 }$ . The details of the implementation of the particle depositioncalculation can be found in Liu $e t$ al. (2022). For simulations with finite Larmor radius(FLR) effects, both the field evaluation and the particle deposition need to take intoaccount average along the gyro-orbit.

The kinetic–MHD scheme here is similar to that implemented in MEGA (Sato & Todo2019, 2020), except that we use pressure coupling while MEGA uses current coupling.$\mathrm { A s }$ pointed out in Liu et $a l .$ (2022), the two kinds of coupling schemes are equivalentfor calculating $v _ { \perp }$ . Comparing with the pressure coupling scheme with thermal ions inPark $e t$ al. (1999), we have additional equations for synchronization of the ion densityand parallel velocity with MHD fields, whereas in Park et al. (1999) these quantities arecalculated by the MHD equations. For example, the parallel velocity is solved as

$$
\begin{array}{l} \rho \left[ \frac {\partial v _ {\parallel}}{\partial t} + (\boldsymbol {v} _ {\perp} + v _ {\parallel} \boldsymbol {b}) \cdot \nabla v _ {\parallel} \right] = - \nabla_ {\parallel} \cdot \left[ P _ {i \parallel} \boldsymbol {b b} + P _ {i \perp} (\boldsymbol {I} - \boldsymbol {b b}) \right] \\ - \nabla_ {\parallel} \cdot \left[ P _ {f \parallel} \boldsymbol {b b} + P _ {f \perp} (\boldsymbol {I} - \boldsymbol {b b}) \right] - \nabla_ {\parallel} p _ {e}. \tag {2.23} \\ \end{array}
$$

If assuming small ion energy and ignoring the gradient and curvature drifts, one can verifythat (2.23) can be obtained by taking the moment of the kinetic equations. Here, $\nabla _ { \parallel } p _ { e }$ isderived from the parallel electric field term in (2.11), which is used in particle weightequations. In principle, the pressure coupling scheme in Park et al. (1999) is equivalent toour coupling scheme and the simulation results should agree with each other, although thecalculations of the ion density and $v _ { \parallel }$ in the MHD equations are redundant.

However, we find that, in M3D-C1, due to the fact that the fluid equations and kineticequations are solved subsequently in one timestep, in the simulation using the scheme ofPark et al. (1999), the difference between δn and $\delta \boldsymbol { v } _ { \parallel }$ from the fluid and kinetic equationscan increase with time, which violates the quasineutrality condition and leads to parasiticmodes that overwhelm the numerical result. We thus replace the two MHD equations withthe synchronization schemes instead to avoid these issues. The perpendicular momentumequation (2.1) of MHD is kept as it provides additional information for kinetic simulation.In fact, (2.1) can be regarded as a decomposition of the plasma perpendicular current,in which the $\rho \partial \pmb { v } _ { \bot } / \partial t$ term represents the polarization current, and the pressure termsrepresent the drift and magnetization current.

The ions’ parallel velocity is used in the electron pressure (2.5) and temperatureequation (2.6), assuming that the electrons and ions are moving together. However, whenconsidering two-fluid effects, there is a difference between the electron and ion velocitiesdue to the parallel current. This difference can lead to correction terms in (2.5) and (2.6)that are proportional to $d _ { i } / L \ ( d _ { i }$ is the ion skin depth), and thus can be considered asa two-fluid term. These two-fluid terms are ignored in the current simulation model aswe are dealing with long-wavelength modes. The additional parallel electric field used in(2.11) is not included in Ohm’s law (2.4) for the same reason. These two-fluid effects canbe important for small-wavelengh modes like kinetic Alfvén waves (KAWs), and will bestudied in future.

# 3. Numerical simulation of IAWs

In this section we test the new version of M3D-C1-K in an IAW simulation. Theoscillation of IAWs can be easily simulated using a MHD code. However, for $T _ { i } \sim T _ { e }$IAWs will be strongly damped due to parallel Landau damping, which can only besimulated by including the kinetic effects of thermal ions.

In the simulation we treat thermal ions as kinetic particles and electrons as a fluidcomponent. Since IAW is an electrostatic mode, we only keep the MHD equation (2.5)and ignore the $v _ { \perp }$ terms. The MHD equation and the particle equation of motion arelimited to being one-dimensional along the wave vector. For the electron pressure wechoose the electron heat capacity ratio $\gamma _ { e } = 1$ assuming they are isothermal. The parallelvelocity is initialized like a sinusoidal function with a fixed wavenumber k, which can driveperturbations on $p _ { e }$ and $p _ { i }$ and lead to a standing wave. The electron and ion densities arethe same assuming $Z _ { \mathrm { e f f } } = 1$ , and the ion temperature is set to be a fraction of the electrontemperature.

For MHD-only simulation, we find that IAW gives oscillations of $\delta p$ and $\delta \boldsymbol { v } _ { \parallel }$ withlittle damping. With ion kinetic effects, the oscillation experiences damping, as shownin figure 1. We find that the mode damping rate is consistent with the theoretical Landaudamping rate of IAW, which is shown as the red line. Note that, for $T _ { i } / T _ { e } > 0 . 1$ , the Landaudamping rates $\gamma _ { \mathrm { L D } }$ of IAWs become comparable to $\omega$ and the perturbative calculation isnot accurate. In these cases $\gamma _ { \mathrm { L D } }$ should be solved numerically from the plasma dispersionfunction $Z ( \zeta )$ . Here, we use the empirical formula from Chen (2013) to obtain thefrequencies and the Landau damping rates of IAWs for $0 . 1 < T _ { i } / T _ { e } < 1$

$$
\omega = \omega_ {0} \sqrt {1 + \frac {3 T _ {i}}{T _ {e}}} \tag {3.1}
$$

$$
\frac {\gamma_ {\mathrm{LD}}}{\omega} = 1. 1 * \left(\frac {T _ {i}}{T _ {e}}\right) ^ {7 / 4} \exp \left[ - \left(\frac {T _ {i}}{T _ {e}}\right) ^ {2} \right], \tag {3.2}
$$

where $\omega _ { 0 } = k \sqrt { k _ { B } T _ { e } / m _ { i } }$ and $k _ { B }$ is the Boltzmann constant. Equation (3.1) is calculatedby assuming the ion heat capacity ratio $\gamma _ { i } = 3$ since they only suffer one-dimensionalcompression (McKinstrie, Giacone & Startsev 1999; Chen 2013).

Figure 2 shows the results of IAW frequencies and damping rates from the M3D-C1-Ksimulation for different values of $T _ { i } / T _ { e }$ . For small $T _ { i } / T _ { e }$ , the damping rate is zero and thefrequency is close to the MHD-only result $\omega _ { 0 }$ . For $T _ { i } / T _ { e } > 0 . 3$ , the damping rate becomescomparable to the frequency, indicating IAWs are strongly damped. Both ω and $\gamma _ { \mathrm { L D } }$ areclose to the theoretical results, indicating that the new kinetic–MHD model successfullycaptures the Landau damping physics.

We find that, for large $T _ { i } / T _ { e }$ , the mode can have echoes after being significantly damped,as shown in figure 3. This phenomenon is a typical nonlinear behaviour for the Landaudamped mode, which is different from dissipative damping (Kadomtsev 1968). This effectindicates that, although the mode is damped due to phase mixing, the particles still retainsome ‘memory’ of the preceding oscillation, which can be reflected as echoes at latertimes.

# 4. Linear simulation of fishbone modes in DIII-D

In this section we discuss the linear $n = 1$ fishbone mode simulation using M3D-C1-Kwithout and with thermal ion kinetic effects. We use an equilibrium from the DIII-Dtokamak experiment, obtained from hybrid discharge #125476, which has been studiedbefore for n  1 MHD instabilities using NIMROD (Brennan et al. 2012). In theexperiment, both a (1,1) kink mode and (2,1) and (3,2) tearing modes are present (LaHaye et al. 2010). We use a single equilibrium reconstruction from the EFIT code (Laoet al. 1990) including motional Stark effect profile data, by choosing a time (3425 ms)during the stationary phase of the discharge with benign tearing mode excitation. Toroidalflow is not included in the simulation. The equilibrium profiles of $q$ and total pressure, andthe shape of flux contours, are shown in figure 4. For this equilibrium the safety factor hasa minimum $q _ { \mathrm { m i n } } = 1 . 0 6$ located at $\psi / \psi _ { 0 } = 0 . 0 6 2 5$ , inside which there is a slightly reverseshear near the core. To study the effect of the $q$ profile on the stability of fishbone modes,we apply the Bateman scaling method (Bateman 1978) to the equilibrium, which meansthat we add a constant value to $F ^ { 2 } \left( F = R B _ { \phi } \right)$ to change the toroidal field while keepingthe pressure and the toroidal current fixed and the Grad–Shafranov equation satisfied.

Both thermal ions and fast ions from neutral beam injection are included in thekinetic–MHD simulation. Both of the populations are deuterium. The thermal ions areinitialized with a Maxwellian distribution, with density $n _ { i } = n _ { e } - n _ { f } \ ( n _ { f }$ is the fast iondensity) and temperature $T _ { i } = T _ { e }$ . The fast ions have a slowing-down distribution in energywith an isotropic distribution in pitch angle

$$
f _ {0} = \frac {n _ {f} (\psi)}{\mathcal {E} ^ {3 / 2} + \mathcal {E} _ {c} ^ {3 / 2}}, \tag {4.1}
$$

where $\mathcal { E } _ { c } = 1 0 $ keV is the critical energy; $f _ { 0 }$ has a cutoff energy $\mathcal { E } _ { \mathrm { m a x } } = 5 0 \mathrm { k e V } .$ Both ${ \mathcal { E } } _ { c }$ and${ \mathcal { E } } _ { \operatorname* { m a x } }$ are constants in the simulation domain. The density of the fast ions $n _ { f }$ has the sameprofile as the total pressure, so that the fraction of fast ion pressure to the total pressure isfixed (16 %) at different flux surfaces.

For linear simulations, we use a two-dimensional finite element mesh and a spectralrepresentation of the MHD fields in the toroidal direction. The two-dimensionalunstructured mesh has 5495 triangular elements which are uniformly distributed. Forthe kinetic–MHD simulation we use $8 \times 1 0 ^ { 6 }$ particle markers, half of which are for thesimulation of fast ions and the other half for the thermal ions.

The simulation results of mode growth rates and frequencies are summarized in figure $5 ,$ ,with $q _ { \mathrm { m i n } }$ varying from 1.0 to 1.2. The MHD-only result (blue line) shows that the$n = 1$ kink mode is unstable for $q _ { \mathrm { m i n } } < 1 . 0 6$ . After including the fast ion kinetic effects(red lines), the mode growth rates decrease for $q _ { \mathrm { m i n } } < 1 . 0 4$ , and the modes have finitefrequencies due to the wave–particle resonances, which increase with $q _ { \mathrm { m i n } }$ . For $q _ { \mathrm { m i n } } > 1 . 1$ ,there is still a weakly unstable $n = 1$ mode which is driven by fast ions, with frequenciessignificantly larger than those of the $q _ { \mathrm { m i n } } < 1 . 0 6$ cases. The manifest change of frequenciesindicates that the dominant $n = 1$ mode changes from a fishbone-like branch to a AE-likebranch with distinct frequencies. This mode can be beta-induced Alfvén eigenmode (BAE)or BAAE, and is coupled with the reversed shear Alfvén eigenmode (RSAE) given thereversed shear of $q$ profile near the core. The results of the mode frequencies and growthrates are close to the NIMROD results in Brennan et al. (2012), except that the growth ratefor $q _ { \mathrm { m i n } } > 1 . 1$ keeps dropping to zero as $q _ { \mathrm { m i n } }$ increases, whereas in Brennan et al. (2012)the growth rate is almost a constant for large $q _ { \mathrm { m i n } }$ .

The mode growth rates and frequencies including both fast ions and thermal ions areshown as green lines in figure 5. For the low-frequency fishbone-like branch, there is asignificant drop of the mode growth rate compared with the results with only fast ions,and an increase of the mode frequency. It is known that the fishbone mode is driven bythe trapped ions which can have resonances with the mode through precession motion.Therefore, the kinetic effects of thermal trapped ions can provide additional drive of thefishbone mode rotation and raise the mode frequency. On the other hand, the precessionmotion of trapped ions can weaken their response to the MHD mode and thus lower themode growth rate (Sato & Todo 2019). In addition, the parallel electric field is only turnedon in these thermal ion simulations, and the Landau damping can further stabilize themodes.

The two-dimensional structure of the fishbone mode for $q _ { \mathrm { m i n } } = 1 . 0 4$ including thermalions is summarized in figures 6–9. Figure 6 shows the mode structure of the perturbedvelocity streamfunction (δφ) and magnetic flux $( \delta \psi )$ . Here, $\delta \phi$ is dominated by $m = 1$near the core and $m = 2$ at the outer region, and $\delta \psi$ is dominated by $m = 2$ . Figure 7shows the structure of the electron and ion pressures, which is similar to the δφ structure.The similarity between $\delta p _ { e }$ and $\delta p _ { i }$ indicates that the quasineutrality condition is satisfied.Figure 8 shows the structure of the fast ion pressure, including parallel and perpendicularcomponents in (2.21) and (2.22). The non-adiabatic response $( \delta p _ { \perp } - \delta p _ { \parallel } )$ is mostly locatedin the low-field side, as it comes from the resonant trapped particles (Fu et al. 2006; Kim2008; Liu et al. 2022). Figure 9 shows the comparison of $\delta \boldsymbol { v } _ { \parallel }$ from the kinetic–MHDsimulation using parallel velocity synchronization (2.20), with the result of the simulationwith only fast ions and no synchronization. The two results are close and both aredominated by $m = 2$ , showing that the kinetic equations successfully capture the paralleldynamics of the MHD system.

According to the simulation results, we find that both the fishbone branch and theAE-like branch of the n 1 mode are susceptible to Landau damping of thermal ions.The parallel wavenumber can be estimated as follows:

$$
k _ {\parallel} \approx \frac {1}{R} \left(n - \frac {m}{q _ {\min}}\right). \tag {4.2}
$$

Using the mode frequency obtained from the simulation with fast ions and $m = 1$ , for$q _ { \mathrm { m i n } } = 1 . 0 4$ we have $\omega / k _ { \parallel } = 2 . 3 v _ { \mathrm { t h } }$ , and for $q _ { \mathrm { m i n } } = 1 . 1 5$ we have $\omega / k _ { \parallel } = 2 . 6 8 v _ { \mathrm { t h } }$ , where$v _ { \mathrm { t h } } = \sqrt { T _ { i } / m _ { i } }$ . Therefore, the Landau damping effects are important for both branches,which explains the stabilization of the mode by thermal ions for the $q _ { \mathrm { m i n } } > 1 . 0 6$ casesproviding their small growth rates without thermal ions. It is necessary to include thethermal ion kinetic effects and Landau damping in those cases to avoid false positiveresults.

In the above study we scan the value of $q _ { \mathrm { m i n } }$ by varying the toroidal field and keepingthe plasma pressure fixed. This can lead to changes in both $q _ { \mathrm { m i n } }$ and the plasma $\beta$ at thesame time, as discussed in Brennan et al. (2012). To separate the two effects, we rerun thereconstruction of the equilibrium by fixing the toroidal field and $q$ profile while scalingthe total pressure, by varying $T _ { e } , T _ { i }$ and the fast ion energy. The results of MHD-onlysimulations and simulations with fast ions and thermal ion kinetic effects are summarizedin figure 10, with $q _ { \mathrm { m i n } } = 1 . 0 4$ . The results indicate that, although the (1,1) mode bears thename ‘non-resonant kink mode’ in some of the literature (Wang et al. 2013), its growthrate has a strong dependence on the plasma beta value, especially for the MHD-onlysimulations, which is similar to pressure-driven modes. After including ion kinetic effects,the dependence of the growth rate on $\beta$ weakens, and the mode frequency is almostindependent of $\beta$ .

With the Landau damping effect included, the $n = 1$ mode is stable for $q _ { \mathrm { m i n } } > 1 . 0 6$ . Forthe original equilibrium from EFIT, $q _ { \mathrm { m i n } } = 1 . 0 6$ , the mode is at the stability boundary,which may be the result of nonlinear evolution of the fishbone mode and the flatteningof the current profile near the core. The fishbone-like mode in the simulation with$q _ { \mathrm { m i n } } = 1 . 0 4$ has a frequency of approximately $f = 6 . 1 3 \mathrm { k H z }$ . In the DIII-D experiment, thedominant $n = 1$ mode is identified to have a frequency of 18 kHz in the laboratory frame,and the toroidal rotate frequency is approximately 21 kHz. Therefore, the simulation of thefishbone-like mode is consistent with the measured frequency in the plasma frame.

# 5. Linear simulation of fishbone modes in NSTX

We did a similar study for the $n = 1$ mode under a NSTX experimental condition.The equilibrium $q$ profile is obtained from NSTX shot #134020 at 700 ms. The densityand temperature profiles are from the TRANSP (Ongena et al. 2012) calculation result.The Grad-Shafranov (G-S) equation was solved using these profiles in a M3D-C1two-dimensional mesh with 7199 elements. We ignore the contribution of high-Zimpurities and assume all the ions are deuterium. The profiles used in the simulation andthe shape of the flux contours are shown in figure 11. The $q$ profile has the same shapeas the EFIT $q$ profile, with $q _ { \mathrm { m i n } }$ located at $\sqrt { \psi _ { n o r m } } = 0 . 2$ . The core electron density is$1 . 0 4 \times 1 0 ^ { 2 0 } \mathrm { m } ^ { - 3 }$ and the core electron and ion temperature is approximately 0.74 keV. Theratio of EP beta to the total beta at the core is $\beta _ { \mathrm { E P } } / \beta = 1 7 . 3 \%$ . Note that a key differencefrom the DIII-D equilibrium is that NSTX has much larger plasma $\beta ( \beta _ { \mathrm { o n - a x i s } } = 5 0 . 8 \%$ vs.DIII-D $\beta _ { \mathrm { o n - a x i s } } = 1 2 . 4 \%$ . In the NSTX simulation we use the Spitzer resistivity calculatedfrom the local electron temperature, and apply a large value of the parallel heat conductioncoefficient $\kappa _ { \parallel }$ .

For EP we use an anisotropic distribution from the NUBEAM calculation. TheNUBEAM code provides three-dimensional $( r , \lambda = V _ { \parallel } / V$ , energy) information of injectedbeam ions from Monte Carlo calculation (Pankin et al. 2004), which is called the classicalfast ion distribution. The NUBEAM distribution near the magnetic axis (figure 12a) showsthat the lower-energy EPs $( \mathcal { E } < 4 0 \mathrm { k e V } )$ are mostly co-passing with $V _ { \parallel } / V \approx 1$ , and thehigher-energy EPs have a peak distribution at $V _ { \parallel } / V \approx 0 . 4$ . This initial distribution is quitenoisy, making it difficult to calculate the gradients of $f _ { 0 }$ in the phase space. In order touse it for $\delta f$ calculation, we apply a Gaussian smoothing operator to obtain a smootheddistribution, as shown in figure 12(b). This new distribution is then read into M3D-C1-Kas $f _ { 0 }$ and used for both particle initialization and $\delta f$ calculation. The radial profile of EPpressure is shown in figure 11, which is consistent with the TRANSP output.

In terms of the shortcomings of the Bateman scaling method, and the sensitivedependence of the n  1 mode growth rate on $\beta _ { ; }$ , as discussed in § 4, for NSTX we applya new method to scan the value of $q _ { \mathrm { m i n } } ,$ by fixing the toroidal field and changing theplasma current to fit the new $q$ profile. This method ensures that $\beta$ is almost fixed whenscanning $q _ { \mathrm { m i n } }$ . The results of kinetic–MHD and MHD-only $n = 1$ linear simulations aresummarized in figure 13. The threshold value of $q _ { \mathrm { m i n } }$ for $n = 1$ mode excitation is higherthan the DIII-D results, thanks to the larger $\beta .$ . For kinetic–MHD simulations with onlyfast ions (red lines), the growth rates decrease slightly from the MHD-only results, and thefishbone mode frequencies are almost constant $( \sim 0 . 4 \mathrm { k H z } )$ as $q _ { \mathrm { m i n } }$ changes. The AE-likemodes do not show up in the NSTX simulations.

After including the thermal ion kinetic effects, the frequencies of fishbone-like modesincrease significantly, while the growth rates decrease because of the precession motionof trapped ions and Landau damping. As shown in figure 12, the population of trappedparticles $( \lambda \approx 0 )$ in fast ions is relatively small compared with the co-passing ions, whichleads to the low frequency of the fishbone-like modes. The thermal ions, on the other hand,have an isotropic distribution and can provide a large population of trapped ions to drivethe fishbone-like mode. The mode structure of the fishbone-like mode for $q _ { \mathrm { m i n } } = 1 . 0 8$ isshown in figure 14. For $q _ { \mathrm { m i n } } > 1 . 1 4$ , the Landau damping effect stabilizes the AE-likemode, which is similar to the DIII-D results.

![](images/6af1d6913b9a6c591abcf49a5c48105891409b69420674c5a7e880ab3e24d351.jpg)



FIGURE 14. Two-dimensional structure of δφ (a) and δψ (b) from NSTX $n = 1$ linearsimulation of the $q _ { \mathrm { m i n } } = 1 . 0 8$ case with thermal ions.


In the NSTX experiment, both the kink $( m = 1 )$ and tearing $( m = 2 )$ modes have beenidentified using soft X-ray diagnostics, and the synergy effect of the two modes can lead tofast ion transport (Yang, Podestà & Fredrickson 2021). It is believed that the $m = 2$ modeis mainly a neoclassical tearing mode which is affected by the current associated with EPs.The $m = 1$ mode is marginally unstable in the M3D-C1-K simulation with thermal ionsunder experimental conditions $( 1 . 1 < q _ { \mathrm { m i n } } < 1 . 2 )$ , similar to the DIII-D case, which maybe a result of pressure and current relaxation due to the nonlinear saturation of the fishbonemode. The frequency observed in the experiment is less than 5 kHz after subtracting theDoppler frequency of toroidal rotation, which is close to the simulation frequency with$q _ { \mathrm { m i n } } = 1 . 1$ . Note that the oscillation frequency after nonlinear saturation can be lower thanthe linear result due to the downchirping of the fishbone mode.

# 6. Nonlinear simulation of the fishbone-like mode in NSTX

Based on the linear simulation, we conduct a nonlinear simulation of the $n = 1$fishbone-like mode including the thermal ion kinetic effects in NSTX. We use the sameMHD equilibrium and EP distribution as in $\ S 5$ , with $q _ { \mathrm { m i n } } = 1 . 0 8$ . The simulation utilizeda three-dimensional finite element mesh, and nonlinear terms are included in the MHDand δf equations. The mesh has 8 toroidal planes connected by Hermite finite elements inthe toroidal direction, which is good enough to resolve the $n = 1$ perturbation, as we focuson the growth and saturation of the $n = 1$ mode and its nonlinear coupling with the $n = 0$mode in this simulation. The mesh structure of each plane is the same as in the linearsimulation. We use $1 6 \times 1 0 ^ { 6 }$ particle markers for the PIC simulation.

The nonlinear simulation was conducted at the Perlmutter cluster at NERSC. For eachnonlinear simulation we use 8 nodes with 64 AMD cores and 4 NVIDIA Tesla A100 GPUson each node. The GPUs are used to do the MHD equation matrix element calculation andparticle pushing. The CPU was used to solve the matrix by calling PETSC library, andcalculate the particle moments.

The time evolution of the kinetic and magnetic parts of the MHD energy in thenonlinear NSTX fishbone simulation is shown in figure 15. We find that the $n = 1$ modereaches a saturation point at approximately $t = 0 . 5 \mathrm { m s }$ . The peak $\delta B / B _ { 0 }$ at this point isapproximately $2 . 0 \times 1 0 ^ { - 2 }$ , and the perturbed electron temperature has a maximum ofapproximately $8 6 \mathrm { e V } ~ ( 1 0 \%$ of the equilibrium on-axis $T _ { e } )$ . There is also an $n = 0$ modeexcited due to the nonlinear mode–mode coupling. After saturation, the magnetic energyof the $n = 1$ mode has some oscillations at a high level, and the energy of the $n = 0$ modekeeps growing, meaning that the change to the magnetic field topology does not decay.The Poincaré plot of the magnetic flux after mode saturation $( t = 1 . 2 \mathrm { m s } )$ is shown infigure 16(a). There is a clear shift of the magnetic axis due to the excitation of (1,1) mode.The kink boundary overlaps with the flux contour of $q = q _ { \mathrm { m i n } }$ , meaning that most of themagnetic perturbation happens in the reversed shear region. Although the equilibrium has$q _ { 0 } > 1 . 0 8$ , the excited mode creates a (1,1) island near the magnetic axis, and makes themagnetic fields near the $q = q _ { \mathrm { m i n } }$ flux surface stochastic. It also creates small (2,1) islandsnear the $q = 2$ surface.

The growth of the $n = 1$ mode can lead to transport of EPs. Figure 16(b) shows theflux-averaged profiles of EP density before and after mode saturation. This result showsthat, although the $n = 1$ mode can provide a large δB field, it only leads to a slight dropof EP density (approximately 10 %) near the radial location at $q = q _ { \mathrm { m i n } } ~ ( \rho = 0 . 2 )$ . Theprofile gradient does not drop to zero after saturation because the mode is susceptible toLandau damping, which means that is requires a finite radial gradient to excite. However,figure 16(b) is a flux-averaged result and does not show the change of gradient along themode’s resonance line in phase space, which may be more significant.

Note that the nonlinear saturation results depend sensitively on the value of $q _ { \mathrm { m i n } }$ justlike the linear growth rates. We have also done the nonlinear simulation for NSTX with$q _ { \mathrm { m i n } } = 1 . 1$ , using the same plasma and EP $\beta$ . We find that, in this case, the mode cansaturate at a much lower level. The saturation value of $\delta B / B _ { 0 }$ is approximately $3 . 3 \times 1 0 ^ { - 3 }$ ,and the maximum $\delta T .$ _e is approximately 20 eV. The perturbed fields are too small to createmagnetic islands or drive noticeable transport of EPs. Given that this small change of $q _ { \mathrm { m i n } }$can be within the error bar of the $q$ measurement in experiments, it is difficult to give adefinite answer on the nonlinear behaviour of the fishbone mode using current diagnosticsthrough numerical simulation.

# 7. Summary

The new kinetic–MHD simulation approach in this paper includes all the ions as kineticparticles, which is different from the classical approach that only deals with kineticeffects of fast ions. To implement this, part of the MHD equations, the density equationand the parallel velocity equation, are replaced by synchronization from kinetic particlesimulation, to avoid redundant calculation and parasitic modes caused by numerical errors.The rest of the MHD equations can still be solved using a semi-implicit method with alarge timestep, which is different from the fully kinetic or gyrokinetic simulation approach.The inclusion of thermal ion kinetic effects is important for macroscopic instabilitysimulations targeting ITER and fusion reactors with a large ion temperature.

The new simulation method has been used to study the thermal ion Landau dampingof IAWs and fishbone modes. It is found that the $n = 1$ fishbone modes driven in anequilibrium with $q _ { \mathrm { m i n } } > 1$ , or non-resonant fishbone modes, can be strongly affected bythe Landau damping effects, since the mode phase velocity in the parallel direction isof the same order as the ion thermal velocity. In the linear simulation using a DIII-Dand NSTX equilibrium, it is found that the n 1 AE-like modes driven by fast ions canbe stabilized by the thermal ions. Therefore it is necessary to revisit those non-resonantfishbone simulations done by kinetic–MHD codes, and add the thermal ion kinetic effects.Further analysis of the AE-like modes in the large $q _ { \mathrm { m i n } }$ cases can be done using aneigenvalue code like NOVA, which will be conducted in the future.

In developing the kinetic–MHD method, we include the parallel electric field calculatedfrom the electron pressure in the kinetic equations, which is essential for the IAWsimulation. This term, however, is not included in Ohm’s law in the MHD equations.The two-fluid terms, including the parallel and perpendicular electric fields driven by Hallterms and electron pressure, can be important for the calculation of plasma waves withwavelengths comparable to the ion skin depth, such as KAWs and whistler waves. Thetwo-fluid terms have been developed in M3D-C1 and used to calculate their effects onmagnetic reconnection (Beidler et al. 2016), but simulation with them requires furthertesting and improvement of the matrix solver. We plan to do simulations with electricfields in both fluid and kinetic equations, to study the two-fluid effects self-consistently infuture work.

# Acknowledgements

We would like to thank Y. Todo, M. Sato, R. Ma, F. Wang, X. Zhu, Z. Lin, G. Brochard,G. Dong and C. Kim for fruitful discussion. This work was supported by US Department ofEnergy grants DE-AC02-09CH11466. This research used the Traverse cluster at PrincetonUniversity. This research also used the Perlmutter cluster of the National Energy ResearchScientific Computing Center (NERSC), using a NERSC NESAP Tier 2 award.

Editor William Dorland thanks the referees for their advice in evaluating this article.

# Declaration of interests

The authors report no conflict of interest.

# REFERENCES



BARNES, D.C., CHENG, J. & PARKER, S.E. 2008 Low-noise particle algorithms for extendedmagnetohydrodynamic closure. Phys. Plasmas 15 (5), 055702.





BATEMAN, G. 1978 MHD instabilities. MIT Press. https://mitpress.mit.edu/9780262021319/mhd-instabilities/





BEIDLER, M.T., CASSAK, P.A., JARDIN, S.C. & FERRARO, N.M. 2016 Local properties of magneticreconnection in nonlinear resistive- and extended-magnetohydrodynamic toroidal simulations of thesawtooth crash. Plasma Phys. Control. Fusion 59 (2), 025007.





BRENNAN, D.P., KIM, C.C. & HAYE, R.J.L. 2012 Energetic particle effects on n 1 resistive MHDinstabilities in a DIII-D hybrid discharge. Nucl. Fusion 52 (3), 033004.





CHEN, F.F. 2013 Introduction to Plasma Physics and Controlled Fusion: Volume 1: Plasma Physics.Springer.





CHENG, C.Z. & JOHNSON, J.R. 1999 A kinetic-fluid model. J. Geophys. Res. 104 (A1), 413–427.





CHOI, G.J., LIU, P., WEI, X.S., NICOLAU, J.H., DONG, G., ZHANG, W.L., LIN, Z., HEIDBRINK, W.W.& HAHM, T.S. 2021 Gyrokinetic simulation of low-frequency Alfvénic modes in DIII-D tokamak.Nucl. Fusion 61 (6), 066007.





DU, X.D., HONG, R.J., HEIDBRINK, W.W., JIAN, X., WANG, H., EIDIETIS, N.W., VAN ZEELAND,M.A., AUSTIN, M.E., LIU, Y., CROCKER, N.A., et al. 2021 Multiscale chirping modes driven bythermal ions in a plasma with reactor-relevant ion temperature. Phys. Rev. Lett. 127 (2), 025001.





FERRARO, N.M. & JARDIN, S.C. 2009 Calculations of two-fluid magnetohydrodynamic axisymmetricsteady-states. J. Comput. Phys. 228 (20), 7742–7770.





FU, G.Y., PARK, W., STRAUSS, H.R., BRESLAU, J., CHEN, J., JARDIN, S. & SUGIYAMA, L.E. 2006Global hybrid simulations of energetic particle effects on the n 1 mode in tokamaks: internal kinkand fishbone instability. Phys. Plasmas 13 (5), 052517.





GORELENKOV, N.N., VAN ZEELAND, M.A., BERK, H.L., CROCKER, N.A., DARROW, D.,FREDRICKSON, E., FU, G.-Y., HEIDBRINK, W.W., MENARD, J. & NAZIKIAN, R. 2009Beta-induced Alfvén-acoustic eigenmodes in national spherical torus experiment and DIII-D drivenby beam ions. Phys. Plasmas 16 (5), 056107.





JARDIN, S.C., FERRARO, N., BRESLAU, J. & CHEN, J. 2012 Multiple timescale calculations of sawteethand other global macroscopic dynamics of tokamak plasmas. Comput. Sci. Disc. 5 (1), 014002.





KADOMTSEV, B.B. 1968 Landau damping and echo in a plasma. Sov. Phys. Uspekhi 11 (3), 328.





KIM, C.C. 2008 Impact of velocity space distribution on hybrid kinetic-magnetohydrodynamic simulationof the (1,1) mode. Phys. Plasmas 15 (7), 072507.





LA HAYE, R.J., BRENNAN, D.P., BUTTERY, R.J. & GERHARDT, S.P. 2010 Islands in the stream: theeffect of plasma flow on tearing stability. Phys. Plasmas 17 (5), 056110.





LAO, L.L., FERRON, J.R., GROEBNER, R.J., HOWL, W., JOHN, H.S., STRAIT, E.J. & TAYLOR, T.S.1990 Equilibrium analysis of current profiles in tokamaks. Nucl. Fusion 30 (6), 1035–1049.





LIU, C., JARDIN, S.C., QIN, H., XIAO, J., FERRARO, N.M. & BRESLAU, J. 2022 Hybrid simulationof energetic particles interacting with magnetohydrodynamics using a slow manifold algorithm andGPU acceleration. Comput. Phys. Commun. 275, 108313.





MA, R.R., CHEN, L., ZONCA, F., LI, Y. & QIU, Z. 2022 Theoretical studies of low-frequency Alfvénmodes in tokamak plasmas. Plasma Phys. Control. Fusion 64, 035019.





MCKINSTRIE, C.J., GIACONE, R.E. & STARTSEV, E.A. 1999 Accurate formulas for the Landau dampingrates of electrostatic waves. Phys. Plasmas 6 (2), 463–466.





ONGENA, J.P.H.E., VOITSEKHOVITCH, I., EVRARD, M. & MCCUNE, D. 2012 Numerical transportcodes. Fusion Sci. Technol. 61 (2T), 180–189.





PANKIN, A., MCCUNE, D., ANDRE, R., BATEMAN, G. & KRITZ, A. 2004 The tokamak Monte Carlo fastion module NUBEAM in the national transport code collaboration library. Comput. Phys. Commun.159 (3), 157–184.





PARK, W., BELOVA, E.V., FU, G.Y., TANG, X.Z., STRAUSS, H.R. & SUGIYAMA, L.E. 1999 Plasmasimulation studies using multilevel physics models. Phys. Plasmas 6 (5), 1796–1803.





SATO, M. & TODO, Y. 2019 Effect of precession drift motion of trapped thermal ions on ballooning modesin helical plasmas. Nucl. Fusion 59 (9), 094003.





SATO, M. & TODO, Y. 2020 Ion kinetic effects on linear pressure driven magnetohydrodynamicinstabilities in helical plasmas. J. Plasma Phys. 86 (3).





SHEN, W., WANG, F., FU, G.Y., XU, L., LI, G. & LIU, C. 2017 Hybrid simulation of fishbone instabilitiesin the EAST tokamak. Nucl. Fusion 57 (11), 116035.





SHEN, W., WANG, F., FU, G.Y., XU, L. & REN, Z. 2020 Hybrid simulation of fishbone instabilities withreversed safety factor profile. Nucl. Fusion 60 (10), 106016.





TODO, Y. & SATO, T. 1998 Linear and nonlinear particle-magnetohydrodynamic simulations of thetoroidal Alfvén eigenmode. Phys. Plasmas 5 (5), 1321–1327.





WANG, F., FU, G.Y., BRESLAU, J.A. & LIU, J.Y. 2013 Linear stability and nonlinear dynamics of thefishbone mode in spherical tokamaks. Phys. Plasmas 20 (10), 102506.





YANG, J., PODESTÀ, M. & FREDRICKSON, E.D. 2021 Synergy of coupled kink and tearing modes in fastion transport. Plasma Phys. Control. Fusion 63 (4), 045003.

