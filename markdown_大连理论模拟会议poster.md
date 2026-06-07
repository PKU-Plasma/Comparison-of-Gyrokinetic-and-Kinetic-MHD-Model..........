# M3D-C1-K Drift-MHD Corrections and Benchmark ofKinetic-MHD and Gyrokinetic Simulations for Internal Kink Mode

Ziyu Wang1 , Chang Liu1, † , Jian Bao2 , Xishuo Wei3 , Guillaume Brochard4 , Haotian Chen1,

Meng Chit Ho1 , Yutian Ren1 , Ziheng Zhou1 , Jinhang Li1 , Tieshuan Fan1,5 , Zhihong Lin3 , Baonian Wan5,†

1 State Key Laboratory of Nuclear Physics and Technology, School of Physics, Peking University, Beijing 100871, China

2 Institute of Physics, Chinese Academy of Sciences, Beijing 100190, China

3 Department of Physics and Astronomy, University of California,Irvine, California 92697, USA

4 Aix-Marseille Universit´e, CNRS PIIM, UMR 7345, Marseille, France

5 Institute of Plasma Physics, Chinese Academy of Sciences, Hefei 230031, China

† changliu@pku.edu.cn, bnwan@ipp.ac.cn

![](images/a37e99424c49c5655dec52df6f27a8c44d937dc4bfbc0a8329604a6eaf1693b5.jpg)


![](images/c7b91aab41601ef23de63873efc62a55e4e97e09d1e1c5ee325d729ef8a800b9.jpg)


# Abstract

Magnetohydrodynamic (MHD) modes significantly affect the confinement, stability, and transport of plasma in tokamak, and they can also interact nonlinearly with energetic particles (EPs). Thus,understanding and controlling MHD modes is crucial for achieving stable, highly efficient, and high-parameter plasma operations. The Internal Kink Mode is a critical kind of current-driven MHDinstability that, under various conditions, can evolve into sawtooth oscillations or tearing modes. Furthermore, the resonance between the kink mode and EPs excites the fishbone branch.

Experimentally, it is widely observed that the emergence of m=1/n=1 modes, such as the kink or fishbone modes, can improve plasma confinement. The underlying mechanism may be that fishbone-driven self-organized zonal flows suppress turbulent transport, thereby facilitating the formation of internal transport barriers (ITBs). Consequently, theoretical and simulation studies of kink modesand fishbone are of great significance for future devices like BEST and CFEDR.

Accurate simulations and an in-depth understanding of the linear growth phase of current-driven instabilities (e.g., the kink mode) are fundamental for subsequent research. In this poster, taking thevorticity equations derived from both the M3D-C1-K and GTC models as a common theoretical baseline, we derive the correction terms under the drift-MHD assumption and implement these modelsupplements and code upgrades in M3D-C1-K. Subsequently, by combining kinetic-MHD hybrid simulations (M3D-C1-K), gyrokinetic simulations (GTC), and eigenvalue simulations (MAS),we conduct systematic cross-code benchmark studies focusing on the DIII-D #141216 internal kink mode and another typical case. This provides a solid foundation for our future work.

Keywords: Drift-MHD; Kinetic-MHD Hybrid Simulation; Gyrokinetic Simulation; Internal Kink Mode

# Introduction

· Problem: Discrepancies found between Kinetic-MHD (M3D-C1-K) and gyrokinetic (GTC) models in simulating Kink/Fishbone modes.

· Method: Compared parallel momentum and linear vorticity equations to identify missing physics in M3D-C1-K

· Correction 1: Added perpendicular magnetic field pressure coupling to achieve linear equivalence with GTC.

· Correction 2: Implemented a derived diamagnetic drift correction term in the perpendicular momentum equation.

· Verification: Validated the upgraded model against GTC, MARS, JOREK, and ORB5 using DIII-D/another critical case.

# M3D-C1-K Drift-MHD Corrections

# Correction 1: Pressure Coupling in Parallel Momentum Equation

GTC parallel momentum equation

![](images/7dda9489b837a304fab561cc48224a791f32792677c534055bdc0dd2e67fce86.jpg)


![](images/dbc5a9feff65150802395e3621042be75c41256ea21995c03c0c259c6aa4e72d.jpg)


Ideal MHD parallel momentum equation (Park 1999[5])

$$
\rho \left[ \frac {\partial v _ {\parallel}}{\partial t} + \left(\boldsymbol {v} _ {\perp} + v _ {\parallel} \boldsymbol {b}\right) \cdot \nabla v _ {\parallel} \right] = - \nabla_ {\parallel} \cdot \left[ P _ {i \parallel} \boldsymbol {b b} + P _ {i \perp} (\boldsymbol {I} - \boldsymbol {b b}) \right]
$$

$$
- \nabla_ {\|} \cdot \left[ P _ {f \|} \boldsymbol {b b} + P _ {f \perp} (\boldsymbol {I} - \boldsymbol {b b}) \right] - \nabla_ {\|} p _ {e}. \quad \delta P _ {\perp i, f} (\boldsymbol {x}) = \sum_ {k _ {i, f}} \mu_ {k _ {i, f}} B _ {0} \left(w _ {k _ {i, f}} + \frac {\delta B _ {\|}}{B _ {0} ^ {*}} + \frac {\delta B _ {\|}}{B _ {0}}\right) S \left(\boldsymbol {x} - \boldsymbol {x} _ {k _ {i, f}}\right)
$$

Comparing the three schemes (GTC, Park1999, M3D-C1-K) :

· Equivalence in Limits: Park (1999) and M3D-C1-K are equivalent underthe ideal MHD limit [6]; Park (1999) is strictly identical to GTC whenexcluding correction/nonlinear terms.

· Physics Components: GTC includes drift, perpendicular magnetic pressure,and $E _ { \parallel } .$ . M3D-C1-K includes drift and $E _ { \parallel } ,$ while Park (1999) includes none ofthese.

· Key Correction: By adding perpendicular magnetic field pressure coupling,M3D-C1-K achieves linear equivalence with GTC, whereas Park (1999)remains incomplete.

M3D-C1-K parallel momentum equation [4]

$$
\frac {\mathrm{d} X}{\mathrm{d} t} = \frac {1}{B ^ {\star}} \left[ V _ {\parallel} B ^ {\star} - b \times \left(E - \frac {\mu}{q} \nabla B\right) \right]
$$

$$
m \frac {\mathrm{d} V _ {\parallel}}{\mathrm{d} t} = \frac {1}{B ^ {*}} B ^ {*} \cdot (q E - \mu \nabla B),
$$

$$
\delta v _ {\parallel} (\boldsymbol {x}) = \frac {1}{n _ {e 0} + \delta n _ {e}} \left[ \sum_ {k _ {i}} Z _ {i} V _ {\parallel , k _ {i}} \left(w _ {k _ {i}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {*}}\right) S (\boldsymbol {x} - \boldsymbol {x} _ {k}) - Z _ {i} n _ {i 0} v _ {\parallel i, 0} \right.
$$

$$
\left. + \sum_ {k _ {f}} Z _ {f} V _ {\parallel , k _ {f}} \left(w _ {k _ {f}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {*}}\right) S (\boldsymbol {x} - \boldsymbol {x} _ {k}) - Z _ {f} n _ {f 0} v _ {\parallel f, 0} \right].
$$

$$
\delta P _ {\parallel i, f} (\boldsymbol {x}) = \sum_ {k _ {i, f}} m _ {i, f} V _ {\parallel , k _ {i, f}} ^ {2} \left(w _ {k _ {i, f}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {\star}}\right) S \left(\boldsymbol {x} - \boldsymbol {x} _ {k _ {i, f}}\right),
$$

$$
\delta P _ {\perp i, f} (\boldsymbol {x}) = \sum_ {k _ {i, f}} \mu_ {k _ {i, f}} B _ {0} \left(w _ {k _ {i, f}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {*}} + \frac {\delta B _ {\parallel}}{B _ {0}}\right) S \left(\boldsymbol {x} - \boldsymbol {x} _ {k _ {i, f}}\right)
$$

# Correction 2: Diamagnetic Drift in Perpendicular Momentum Equation

GTC linear vorticity equation

M3D-C1-K linear vorticity equation

$$
\frac {\partial \left\langle \delta n _ {s} \right\rangle}{\partial t} + \underbrace {B _ {0} \cdot \nabla \left(\frac {1}{Z _ {s}} \frac {\left\langle J _ {| | s} \right\rangle}{B _ {0}}\right)} _ {\text { Fieldine   bending }} - \underbrace {- 2 \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b} _ {0} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \frac {\omega_ {* p s}}{\omega}} _ {\text { Interchange }} + \underbrace {\frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b} _ {0} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi [ 2 \Gamma_ {0} + b _ {s} (\Gamma_ {1} - \Gamma_ {0}) ]} _ {\text { Interchange(high   order) }}
$$

Chang Liuet al. (2022) Eq. (2.1):

$$
\rho \left(\frac {\partial \boldsymbol {v}}{\partial t} + \boldsymbol {v} \cdot \nabla \boldsymbol {v}\right) = \boldsymbol {J} \times \boldsymbol {B} - \nabla \cdot \boldsymbol {P} _ {t o t}
$$

$$
- \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \left\{\frac {\omega_ {* n s}}{\omega} \left[ 2 (\Gamma_ {0} - 1) + b _ {s} (\Gamma_ {1} - \Gamma_ {0}) \right] + \frac {\omega_ {* T s}}{\omega} \left[ 2 (b _ {s} - 1) ^ {2} \Gamma_ {0} - 2 + b _ {s} \Gamma_ {1} (3 - 2 b _ {s}) \right] \right\}
$$

$$
\mathrm{RHS} \approx J _ {1} \times B _ {0} + J _ {0} \times B _ {1} - \nabla \cdot P _ {1}
$$

$$
\underbrace {- i \frac {Z _ {s} \phi}{T _ {s 0}} n _ {s 0} \omega_ {* n s} \Gamma_ {0} + i \frac {Z _ {s} \phi}{T _ {s 0}} n _ {s 0} \omega_ {* T s} [ b _ {s} \Gamma_ {0} - b _ {s} \Gamma_ {1} ]} _ {\text { Diamagnetic   drift }} + \underbrace {\delta B \cdot \nabla \left(\frac {1}{Z _ {s}} \frac {\langle J _ {| | s 0} \rangle}{B _ {0}}\right)} _ {\text { Kink }}
$$

$$
\mathrm{LHS} \approx \rho_ {0} \frac {\partial \boldsymbol {v} _ {1}}{\partial t} + \rho_ {0} (\boldsymbol {v} _ {0} \cdot \nabla \boldsymbol {v} _ {1}) + \rho_ {0} (\boldsymbol {v} _ {1} \cdot \nabla \boldsymbol {v} _ {0})
$$

$$
\underbrace {+ \left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \delta K _ {s} \right\rangle_ {v}} _ {\text { Nonadiabatic   response }} = 0.
$$

$$
\begin{array}{l} \boldsymbol {v} = \boldsymbol {v} _ {0} + \boldsymbol {v} _ {1} \\ B = B _ {0} + B _ {1} \\ J = J _ {0} + J _ {1} \\ P _ {t o t} = P _ {0} + P _ {1} \end{array} \nabla \cdot \left(\frac {\boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \times [ \dots ]\right) \Bigg \downarrow
$$

$$
\underbrace {\nabla \cdot \left[ \frac {\rho_ {0}}{B _ {0} ^ {2}} \left(\frac {\partial}{\partial t} + \boldsymbol {v} _ {0} \cdot \nabla\right) \nabla_ {\perp} \phi \right]} _ {\text {1. Inertia + Doppler}} + \underbrace {\nabla \cdot \left[ \frac {\rho_ {0}}{B _ {0} ^ {2}} \boldsymbol {B} _ {0} \times (\boldsymbol {v} _ {E} \cdot \nabla \boldsymbol {v} _ {0}) \right]} _ {\text {2. Shear Flow (KH)}} + \underbrace {\boldsymbol {B} _ {0} \cdot \nabla \left(\frac {J _ {\parallel 1}}{B _ {0}}\right)} _ {\text {3. Field Line Bending}} + \underbrace {\nabla \cdot \left[ \frac {\boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \times (\boldsymbol {J} _ {0} \times \boldsymbol {B} _ {1}) \right]} _ {\text {4. Kink Drive}} + \underbrace {\nabla \cdot \left[ \frac {\boldsymbol {B} _ {0} \times \nabla \cdot \boldsymbol {P} _ {t o t , 1}}{B _ {0} ^ {2}} \right]} _ {\text {5. Pressure / Kinetic}} = 0
$$

# Comparing with the linear vorticity equation of GTC and M3D-C1-K：

· Identical Physics: Field line bending and Kink drive terms (with ??∥)are strictly identical between GTC and M3D-C1-K.

· Minor Discrepancies: Differences in Inertia (kinetic vs. fluidpolarization) and Interchange (higher-order FLR effects) terms have anegligible impact on the linear phase.

· M3D-C1-K Advantage: Unlike GTC, M3D-C1-K incorporatesequilibrium flow effects (Doppler shift, shear flow, and PVG), allowingfor the simulation of plasma rotation.

· Key Correction: Adding the diamagnetic drift term $( V _ { * P _ { i } } { \cdot } V V )$ to M3D-C1-K resolves previously observed growth rate discrepancies (e.g.,

Brochard et al. 2022) with only minor remaining FLR-related differences.

# Benchmark of Kinetic-MHD and Gyrokinetic Simulations for Internal Kink Mode

D3D#141216 Kink ideal MHD simulation

GTC4.3master

GTC4.7fluidmodel

MAS

![](images/968638df4d4c6b1f876f37f010d98d44f0c90469de6cf02104dd8e2b1f2a9253.jpg)


![](images/14359b95f4ceb9a883cdaea0809c2a6071242ae4c9f25d3f60b95a4c36b09134.jpg)


![](images/091963f36dd94bfd964fabc9f3a481cc3d85769a63b7c9512ae4964272765b13.jpg)


M3D-C1-K

![](images/16a016a4d39406d1a27835d35923f9c299f4f85adbb6c85c81555a1427a39bca.jpg)


![](images/2231115bb64c85a8d625a94257a7566e06fe0c07b55a94b233b8b8803e1c675b.jpg)


![](images/0715bedc0c3a43dae6ff0ec9dc944d5d7c6750d4ee3693a6eafb292cd6fab833.jpg)


![](images/19adf1e785fa4ca48e67c5c836b31ed3b2ee7cd4d65a14b87f4339269b4bc26a.jpg)


Ongoing Work:

Discrepancies in GTC 4.7Kink growth rates requiregeometric (e.g., delta current)and physical corrections;these are currently beingaddressed and are outside thisposter’s scope.

Large-aspect-ratio circular cross-section Kink ideal MHD simulation

GTC4.7fluidmodel

MAS

![](images/a9bb17e154f3ec0fc63146429e9fbf6f6d4c3065161f8c834729160e060924b6.jpg)


![](images/b14eebf9ba8d9ba234c43ba23ce55576b3050bbaf3e4a9176c2a029cdd7ddbbf.jpg)


GTC 4.3 fails this benchmark, GTC 4.7is being upgraded (geometric/physicalcorrections) to resolve GTC 4.3 failures,aiming for ~2× Full-MHD growth rates.Kinetic simulations for Kink/Fishbonemodes and Zonal Flow (ZF) effects arecurrently underway.

# references

[1]G. Brochard. et al 2022 Nucl. Fusion 62 036021

[2]G. Brochard. et al 2024 Phys. Rev. Lett. 132, 075101.

[3]G. Brochard. et al 2025 Nucl. Fusion 65 016052

[4]Liu C. et al 2022 Comput. Phys. Commun. 275 108313

[5]PARK. et al 1999 Phys. Plasmas 6 (5), 1796–1803.

[6]Liu C. et al. 2022 Journal of Plasma Physics.;88(6):905880610.