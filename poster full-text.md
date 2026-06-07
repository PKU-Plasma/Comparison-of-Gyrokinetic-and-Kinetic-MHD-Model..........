# M3D-C1-K Drift-MHD Corrections and Benchmark ofKinetic-MHD and Gyrokinetic Simulations for Internal Kink Mode

Ziyu Wang1 , Chang Liu1, † , Jian Bao2 , Xishuo Wei3 , Guillaume Brochard4 , Haotian Chen1,

Meng Chit Ho1 , Yutian Ren1 , Ziheng Zhou1 , Jinhang Li1 , Tieshuan Fan1,5 , Zhihong Lin3 , Baonian Wan5,†

1 State Key Laboratory of Nuclear Physics and Technology, School of Physics, Peking University, Beijing 100871, China

2 Institute of Physics, Chinese Academy of Sciences, Beijing 100190, China

3 Department of Physics and Astronomy, University of California,Irvine, California 92697, USA

4 Aix-Marseille Universit´e, CNRS PIIM, UMR 7345, Marseille, France

5 Institute of Plasma Physics, Chinese Academy of Sciences, Hefei 230031, China

† changliu@pku.edu.cn, bnwan@ipp.ac.cn

# Abstract

Magnetohydrodynamic (MHD) modes significantly affect the confinement, stability, and transport of plasma in tokamak, and they can also interact nonlinearly with energetic particles (EPs). Thus,understanding and controlling MHD modes is crucial for achieving stable, highly efficient, and high-parameter plasma operations. The Internal Kink Mode is a critical kind of current-driven MHDinstability that, under various conditions, can evolve into sawtooth oscillations or tearing modes. Furthermore, the resonance between the kink mode and EPs excites the fishbone branch.

Experimentally, it is widely observed that the emergence of m=1/n=1 modes, such as the kink or fishbone modes, can improve plasma confinement. The underlying mechanism may be that fishbone-driven self-organized zonal flows suppress turbulent transport, thereby facilitating the formation of internal transport barriers (ITBs). Consequently, theoretical and simulation studies of kink modesand fishbone are of great significance for future devices like BEST and CFEDR.

Accurate simulations and an in-depth understanding of the linear growth phase of current-driven instabilities (e.g., the kink mode) are fundamental for subsequent research. In this poster, taking thevorticity equations derived from both the M3D-C1-K and GTC models as a common theoretical baseline, we derive the correction terms under the drift-MHD assumption and implement these modelsupplements and code upgrades in M3D-C1-K. Subsequently, by combining kinetic-MHD hybrid simulations (M3D-C1-K), gyrokinetic simulations (GTC), and eigenvalue simulations (MAS),we conduct systematic cross-code benchmark studies focusing on the DIII-D #141216 internal kink mode and another typical case. This provides a solid foundation for our future work.

Keywords: Drift-MHD; Kinetic-MHD Hybrid Simulation; Gyrokinetic Simulation; Internal Kink Mode

# Introduction

Problem: Previous cross-code benchmarks between kinetic-MHD hybrid models (e.g., M3D-C1-K) and gyrokinetic models (e.g., GTC) revealed discrepancies in calculating the linear growthrates and nonlinear frequency chirping for Kink/Fishbone discharges (cf. G. Brochard et al. 22NF/24PRL&25NF[1-3]).

Corrections: By strictly comparing the fundamental equations (parallel momentum equation & linear vorticity equation) of GTC and M3D-C1-K, we identified the theoretical roots of the benchmarkdiscrepancies and implemented the following corrections in M3D-C1-K:

Correction 1: Pressure Coupling in Parallel Momentum Equation

The ideal MHD coupling scheme used in M3D-C1-K [4] lacks the drift and perpendicular magnetic field pressure corrections present in GTC.

Introducing the perpendicular magnetic field pressure coupling correction achieves linear equivalence between the two codes.

Correction 2: Diamagnetic Drift in Perpendicular Momentum Equation

Most current Kinetic-MHD codes omit the diamagnetic drift velocity in the perpendicular momentum equation. We derived and added the diamagnetic drift correction term into M3D-C1-K.

Then, based on the upgraded physical model, multi-code verifications (M3D-C1-K, GTC, MAS, JOREK, ORB5) were conducted for the DIII-D #141216 Internal Kink Mode and another typical case.

# M3D-C1-K Drift-MHD Corrections

# Correction 1: Pressure Coupling in Parallel Momentum Equation

GTCformulation:

$$
\frac {d}{d t} f _ {s} (\mathbf {X}, \mu , v _ {\parallel}, t) \equiv \left[ \frac {\partial}{\partial t} + \dot {\mathbf {X}} \cdot \nabla + \dot {v} _ {\parallel} \frac {\partial}{\partial v _ {\parallel}} \right] f _ {s} = 0
$$

Equations of Motion:

$$
\dot {\mathbf {X}} = v _ {\|} \frac {\mathbf {B} _ {0} ^ {*} + \langle \delta \mathbf {B} _ {\perp} \rangle}{B _ {\|} ^ {*}} + \frac {\mathbf {b} _ {0}}{B _ {\|} ^ {*}} \times \left[ \frac {\mu \nabla B _ {0}}{Z _ {s}} + \nabla (\langle \phi \rangle - \langle A _ {\|} \cdot v _ {\perp} \rangle + \psi_ {N L}) \right]
$$

$$
\dot {v} _ {\parallel} = - \frac {Z _ {s}}{m _ {s}} \left[ \frac {\mathbf {B} _ {0} ^ {*} + \langle \delta \mathbf {B} _ {\perp} \rangle}{B _ {\parallel} ^ {*}} \cdot \left[ \frac {\mu \nabla B _ {0}}{Z _ {s}} + \nabla (\langle \phi \rangle - \langle A _ {\parallel} \cdot v _ {\perp} \rangle + \psi_ {N L}) \right] + \frac {\partial \langle A _ {\parallel} \rangle}{\partial t} \right]
$$

Definitions:

$$
\mathbf {B} _ {0} ^ {*} \equiv \mathbf {B} _ {0} + \frac {m _ {s} v _ {\parallel}}{Z _ {s}} \nabla \times \mathbf {b} _ {0}, B _ {\parallel} ^ {*} = \mathbf {b} _ {0} \cdot \mathbf {B} _ {0} ^ {*} = B _ {0} + \frac {m _ {s} v _ {\parallel}}{Z _ {s}} \mathbf {b} _ {0} \cdot \nabla \times \mathbf {b} _ {0}
$$

$$
\langle \delta \mathbf {B} _ {\perp} \rangle = \nabla \times (\langle A _ {\parallel} \rangle \mathbf {b} _ {0}), \quad \langle \phi \rangle (\mathbf {x}, t) \equiv \frac {1}{2 \pi} \oint d \theta \int d \mathbf {x} ^ {\prime} \phi (\mathbf {x} ^ {\prime}, t) \delta (\mathbf {x} ^ {\prime} + \rho - \mathbf {x})
$$

$$
\delta B _ {\parallel} = \mathbf {b} _ {0} \cdot \nabla \times A _ {\perp}, \quad \langle \delta \mathbf {B} \rangle = \nabla \times (\langle \delta A _ {\parallel} \rangle \mathbf {b} _ {0})
$$

Derivation of the momentum equation:

$$
\int v _ {\parallel} \left[ \frac {\partial}{\partial t} (B _ {\parallel} ^ {*} f) + \nabla \cdot (\dot {\mathbf {X}} B _ {\parallel} ^ {*} f) + \frac {\partial}{\partial v _ {\parallel}} (\dot {v} _ {\parallel} B _ {\parallel} ^ {*} f) \right] d \mu d v _ {\parallel} = 0
$$

Term1(Time Derivative):

$$
\int v _ {\|} \frac {\partial}{\partial t} (B _ {\|} ^ {*} f) d \mu d v _ {\|} = \frac {\partial}{\partial t} \int B _ {\|} ^ {*} v _ {\|} f d \mu d v _ {\|} = \frac {\partial}{\partial t} [ m n _ {0} (u _ {\| 0} + \delta u _ {\|}) ]
$$

Term 2 (Divergence):

$$
\int v _ {\parallel} \nabla \cdot (\dot {\mathbf {X}} B _ {\parallel} ^ {*} f) d \mu d v _ {\parallel}
$$

$$
= \nabla \cdot \int \left[ v _ {\parallel} ^ {2} (\mathbf {B} _ {0} ^ {*} + \delta \mathbf {B} _ {\perp}) + \frac {v _ {\parallel} \mathbf {b} _ {0}}{Z _ {s}} \times \left[ \mu \nabla B _ {0} + Z _ {s} \nabla (\phi - A _ {\parallel} v _ {\perp}) \right] \right] f
$$

$$
= (P _ {\parallel 0} + \delta P _ {\parallel}) (\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}}) + m n _ {0} (u _ {\parallel 0} + \delta u _ {\parallel}) (\mathbf {V} _ {c} + \mathbf {V} _ {g} + \mathbf {V} _ {E} + \mathbf {V} _ {b _ {\parallel}})
$$

IntegrationbyParts oni| term:

$$
\int v _ {\|} \frac {\partial}{\partial v _ {\|}} (\dot {v} _ {\|} B _ {\|} ^ {*} f) d \mu d v _ {\|} = - \int \dot {v} _ {\|} B _ {\|} ^ {*} f d \mu d v _ {\|}
$$

$$
= \int \frac {f}{m} \left(\left(\mathbf {B} _ {0} ^ {*} + \delta \mathbf {B} _ {\perp}\right) \cdot \left[ \mu \nabla B _ {0} + Z _ {s} \nabla \phi - \dots \right] + Z _ {s} B _ {\parallel} ^ {*} \frac {\partial A _ {\parallel}}{\partial t}\right) d \mu d v _ {\parallel}
$$

Comparing the three schemes (GTC, Park1999, M3D-C1-K) :

1. Under the ideal MHD limit, the pressure coupling scheme in Park et al. (1999) is known to be equivalent to that in M3D-C1-K[6]

2. Without considering the correction terms and nonlinear terms, the formulation in Park et al. (1999) is strictly identical to GTC.

3. GTC parallel momentum equation includes drift, perpendicular magnetic field pressure, and parallel electric field.

The kinetic equation in M3D-C1-K includes the drift and the parallel electric field, whereas the Park (1999) model includes none of these.

After incorporating the perpendicular magnetic field pressure coupling correction term into M3D-C1-K, its parallel formulation becomes

equivalent to GTC in the linear phase; whereas the Park et al. (1999) model requires further corrections.

GTC parallel momentum equation

$$
+ \nabla \cdot \left[ \delta P _ {\perp} \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} + (P _ {\| 0} + \delta P _ {\|}) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \right] + \delta P _ {\perp} \mathbf {b} _ {0} \cdot \frac {\nabla B _ {0}}{B _ {0}} + (P _ {\perp 0} + \delta P _ {\perp}) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \frac {\nabla B _ {0}}{B _ {0}}
$$

$$
+ Z (n _ {0} + \delta n) \mathbf {b} _ {0} \cdot \nabla \phi + Z (n _ {0} + \delta n) \frac {\delta \mathbf {B} _ {\perp}}{R} \cdot \nabla \phi
$$

$$
+ \left(P _ {\perp 0} + \delta P _ {\perp}\right) \mathbf {b} _ {0} \cdot \frac {\nabla \delta B _ {\parallel}}{B _ {0}} + \boxed {(P _ {\perp 0} + \delta P _ {\perp}) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \frac {\nabla \delta B _ {\parallel}}{B _ {0}}} + (n q \delta n) \frac {\partial A _ {\parallel}}{\partial t}
$$

Ideal MHD parallel momentum equation (Park et al., 1999[5])

$$
\rho \left[ \frac {\partial v _ {\parallel}}{\partial t} + \left(\boldsymbol {v} _ {\perp} + v _ {\parallel} \boldsymbol {b}\right) \cdot \nabla v _ {\parallel} \right] = - \nabla_ {\parallel} \cdot \left[ P _ {i \parallel} \boldsymbol {b b} + P _ {i \perp} (\boldsymbol {I} - \boldsymbol {b b}) \right]
$$

$$
- \nabla_ {\parallel} \cdot \left[ P _ {f \parallel} \boldsymbol {b b} + P _ {f \perp} (\boldsymbol {I} - \boldsymbol {b b}) \right] - \nabla_ {\parallel} p _ {e}.
$$

M3D-C1-K parallel momentum equation [4]

$$
\frac {\mathrm{d} X}{\mathrm{d} t} = \frac {1}{B ^ {\star}} \left[ V _ {\parallel} B ^ {\star} - b \times \left(E - \frac {\mu}{q} \nabla B\right) \right]
$$

$$
m \frac {\mathrm{d} V _ {\parallel}}{\mathrm{d} t} = \frac {1}{B ^ {\star}} B ^ {\star} \cdot (q E - \mu \nabla B),
$$

$$
\delta v _ {\parallel} (\boldsymbol {x}) = \frac {1}{n _ {e 0} + \delta n _ {e}} \left| \sum_ {k _ {i}} Z _ {i} V _ {\parallel , k _ {i}} \left(w _ {k _ {i}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {*}}\right) S (\boldsymbol {x} - \boldsymbol {x} _ {k}) - Z _ {i} n _ {i 0} v _ {\parallel i, 0} \right.
$$

$$
\left. + \sum_ {k _ {f}} Z _ {f} V _ {\parallel , k _ {f}} \left(w _ {k _ {f}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {*}}\right) S (\boldsymbol {x} - \boldsymbol {x} _ {k}) - Z _ {f} n _ {f 0} v _ {\parallel f, 0} \right]
$$

$$
\delta P _ {\parallel i, f} (\boldsymbol {x}) = \sum_ {k _ {i, f}} m _ {i, f} V _ {\parallel , k _ {i, f}} ^ {2} \left(w _ {k _ {i, f}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {\star}}\right) S \left(\boldsymbol {x} - \boldsymbol {x} _ {k _ {i, f}}\right),
$$

$$
\delta P _ {\perp i, f} (\boldsymbol {x}) = \sum_ {k _ {i, f}} \mu_ {k _ {i, f}} B _ {0} \left(w _ {k _ {i, f}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {*}} + \frac {\delta B _ {\parallel}}{B _ {0}}\right) S \left(\boldsymbol {x} - \boldsymbol {x} _ {k _ {i, f}}\right)
$$

# Correction 2: Diamagnetic Drift in Perpendicular Momentum Equation

GTC linear gyrokinetic model

$$
L f (\boldsymbol {R}, \boldsymbol {\mu}, v _ {| |}, t) = 0 \quad \begin{array}{l} \boldsymbol {v} _ {d} = \frac {r}{m _ {s} \Omega_ {s}} \boldsymbol {b} _ {0} \times \nabla B _ {0} + \frac {m}{\Omega_ {s}} \boldsymbol {b} _ {0} \times \boldsymbol {b} _ {0} \cdot \nabla \boldsymbol {b} _ {0}, \\ c \boldsymbol {b} _ {0} \times \nabla \langle \phi \rangle \end{array}
$$

$$
L _ {0} = \frac {\partial}{\partial t} + \left(v _ {| |} \boldsymbol {b} _ {0} + \boldsymbol {v} _ {d}\right) \cdot \nabla - \frac {\mu}{m _ {+} B _ {0}} \boldsymbol {B} _ {0} ^ {*} \cdot \nabla B _ {0} \frac {\partial}{\partial v _ {| |}}, \quad \langle \boldsymbol {v} _ {E} \rangle = \frac {\sigma}{B _ {0}}
$$

$$
\delta L ^ {L} = \left(v _ {| |} \frac {\langle \boldsymbol {\delta B} \rangle}{B _ {0}} + \langle \boldsymbol {v} _ {\boldsymbol {E}} \rangle\right) \cdot \nabla - \left[ \frac {\mu}{m _ {s} B _ {0}} \langle \boldsymbol {\delta B} \rangle \cdot \nabla B _ {0} + \frac {Z _ {s}}{m _ {s}} \left(\frac {\boldsymbol {B} _ {0} ^ {*}}{B _ {0}} \cdot \nabla \langle \phi \rangle + \frac {1}{c} \frac {\partial \langle \delta A _ {| |} \rangle}{\partial t}\right) \right] \frac {\partial}{\partial v _ {| |}},
$$

$$
L _ {0} \delta f _ {s} + \delta L ^ {L} f _ {s 0} = 0 \quad \sum_ {s} \frac {Z _ {s} ^ {2} n _ {s 0}}{T _ {s 0}} (\phi - \widetilde {\phi} _ {s}) = \sum_ {s} Z _ {s} \langle \delta n _ {s} \rangle , \quad \nabla_ {\perp} ^ {2} A _ {| |} = - \frac {4 \pi}{c} \sum_ {s} \langle J _ {| | s} \rangle ,
$$

GTC linear vorticity equation

$$
F _ {s 0} = n _ {s 0} \left(\frac {m _ {s}}{2 \pi T _ {s 0}}\right) ^ {3 / 2} e x p \left(- \frac {m _ {s} \left(v _ {| |} - u _ {s | | 0}\right) ^ {2} + 2 \mu B _ {0}}{2 T _ {s 0}}\right)
$$

$$
\left. \nabla F _ {s 0} \right| _ {\mu} = \frac {\nabla n _ {s 0}}{n _ {s 0}} F _ {s 0} + \left(\frac {m v _ {| |} ^ {2} + 2 \mu B _ {0}}{2 T _ {s 0}} - \frac {3}{2}\right) \frac {\nabla T _ {s 0}}{T _ {s 0}} F _ {s 0} - \frac {\mu \nabla B _ {0}}{T _ {s 0}} F _ {s 0} + \frac {m _ {s} (v _ {| |} - u _ {| | s 0}) \nabla u _ {| | s 0}}{T _ {s}} F _ {s 0}
$$

$$
\frac {\partial \delta f _ {s}}{\partial t} + \left(v _ {| |} \boldsymbol {b _ {0}} + \boldsymbol {v _ {d}}\right) \cdot \nabla \delta f _ {s} + \left(\boldsymbol {v _ {E}} + \frac {v _ {| |}}{B _ {0}} \delta \boldsymbol {B}\right) \cdot \nabla F _ {s 0} + \left\langle v _ {| |} \frac {\partial \left(F _ {s 0} + \delta f _ {s}\right)}{\partial v _ {| |}} \right\rangle_ {v} = 0
$$

$$
\frac {\partial \left\langle \delta n _ {s} \right\rangle}{\partial t} + \underbrace {+ \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {1}{Z _ {s}} \left(J _ {| | s}\right) B _ {0}\right)} _ {\text {Ris,   d}, \text {d}, \text {d}} - 2 \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b} _ {0} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \frac {\omega_ {* p s}}{\omega} + \underbrace {\frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b} _ {0} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi [ 2 \Gamma_ {0} + b _ {s} (\Gamma_ {1} - \Gamma_ {0}) ]} _ {\text {Interleaves (high, low)}}
$$

$$
- \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b} _ {0} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \left\{\frac {\omega_ {* n s}}{\omega} [ 2 (\Gamma_ {0} - 1) + b _ {s} (\Gamma_ {1} - \Gamma_ {0}) ] + \frac {\omega_ {* T s}}{\omega} [ 2 (b _ {s} - 1) ^ {2} \Gamma_ {0} - 2 + b _ {s} \Gamma_ {1} (3 - 2 b _ {s}) ] \right\}
$$

$$
\underbrace {- i \frac {Z _ {s} \phi}{T _ {s 0}} n _ {s 0} \omega_ {* n s} \Gamma_ {0} + i \frac {Z _ {s} \phi}{T _ {s 0}} n _ {s 0} \omega_ {* T s} [ b _ {s} \Gamma_ {0} - b _ {s} \Gamma_ {1} ]} _ {\text {Diamagnetic drift}} + \underbrace {\delta B \cdot \nabla \left(\frac {1}{Z _ {s}} \frac {\langle J _ {| | s 0} \rangle}{B _ {0}}\right)} _ {\text {Kink}}
$$

$$
\underbrace {+ \left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \delta K _ {s} \right\rangle_ {v}} _ {\text { Nonadiabatic   response }} = 0.
$$

M3D-C1-K linear vorticity equationChang Liu et al. (2022) Eq. (2.1):

$$
\rho \left(\frac {\partial \boldsymbol {v}}{\partial t} + \boldsymbol {v} \cdot \nabla \boldsymbol {v}\right) = \boldsymbol {J} \times \boldsymbol {B} - \nabla \cdot \boldsymbol {P} _ {t o t}
$$

$$
\boldsymbol {v} = \boldsymbol {v} _ {0} + \boldsymbol {v} _ {1} \quad \mathrm{LHS} \approx \rho_ {0} \frac {\partial \boldsymbol {v} _ {1}}{\partial t} + \rho_ {0} (\boldsymbol {v} _ {0} \cdot \nabla \boldsymbol {v} _ {1}) + \rho_ {0} (\boldsymbol {v} _ {1} \cdot \nabla \boldsymbol {v} _ {0})
$$

$$
\begin{array}{l l} \boldsymbol {B} = \boldsymbol {B} _ {0} + \boldsymbol {B} _ {1} & \\ \boldsymbol {I} = \boldsymbol {I} _ {1} + \boldsymbol {I} _ {2} & \end{array} \quad \mathrm{RHS} \approx \boldsymbol {J} _ {1} \times \boldsymbol {B} _ {0} + \boldsymbol {J} _ {0} \times \boldsymbol {B} _ {1} - \nabla \cdot \boldsymbol {P} _ {1}
$$

$$
\boldsymbol {P} _ {\text {tot}} = \boldsymbol {P} _ {0} + \boldsymbol {P} _ {1} \quad \nabla \cdot \left(\frac {\boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \times [ \dots ]\right) \Bigg \downarrow
$$

$$
\underbrace {\nabla \cdot \left[ \frac {\rho_ {0}}{B _ {0} ^ {2}} \left(\frac {\partial}{\partial t} + \boldsymbol {v} _ {0} \cdot \nabla\right) \nabla_ {\perp} \phi \right]} _ {\text {1. Inertia + Doppler}} + \underbrace {\nabla \cdot \left[ \frac {\rho_ {0}}{B _ {0} ^ {2}} \boldsymbol {B} _ {0} \times (\boldsymbol {v} _ {E} \cdot \nabla \boldsymbol {v} _ {0}) \right]} _ {\text {2. Shear Flow (KH)}} + \underbrace {\boldsymbol {B} _ {0} \cdot \nabla \left(\frac {J _ {1 1}}{B _ {0}}\right)} _ {\text {3. Field Line Bending}} + \underbrace {\nabla \cdot \left[ \frac {\boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \times (\boldsymbol {J} _ {0} \times \boldsymbol {B} _ {1}) \right]} _ {\text {4. Kink Drive}} + \underbrace {\nabla \cdot \left[ \frac {\boldsymbol {B} _ {0} \times \nabla \cdot \boldsymbol {P} _ {\mathrm{tot,1}}}{B _ {0} ^ {2}} \right]} _ {\text {5. Pressure / Kinetic}} =
$$

Comparing with the linear vorticity equation of GT

and M3D-C1-K, several observations can be made:

1. The field line bending terms are strictly identical.

2. With the ?? correction applied to GTC, the Kink

drive terms are strictly identical to those in M3D-C1-

3. In the Inertia term, GTC includes a fully kinetic

polarization current with FLR corrections, whereas

M3D-C1-K includes the polarization current in the

fluid limit. This difference has a minor impact durinthe linear phase of Fishbone/Kink modes.

4. The interchange terms in GTC and M3D-C1-K are strictly identical at the leading

order; the higher-order terms reflect FLR effects, which requires comparing the kinetpressure corrections in M3D-C1-K. This has a minor impact on the linear phase.

5. The linear vorticity equation in GTC doesn’t include the equilibrium flow and its evolution, while M3D-C1-K can include theDoppler Shift and Shear Flow/PVG effects generated by the equilibrium flow, so plasma rotation can be considered in M3D-C1-K.6. The linear vorticity equation in GTC contains a diamagnetic drift term. However, currently some Kinetic-MHD hybrid simulationcodes including M3D-C1-K have not considered the diamagnetic drift velocity correction term ?∗? ·?? in the MHD perpendicularmomentum equation, where ?∗? = ?0 × ???/?∗ . After adding the diamagnetic drift correction term to M3D-C1-K, the differencefrom the diamagnetic drift term in the GTC linear vorticity equation is merely the FLR correction of the temperature gradient, whichhas a minor effect on current analyses of the linear phase.This explains the differences in the Internal Kink Mode growth ratesobtained from GTC, M3D-C1-K, and XTOR-K simulations reported in G. Brochard et al. 22NF[1].

Conclusion: After incorporating these two corrections, the residual differences between the linear vorticity equations of the two models are reduced merely to high-order FLR effects of thetemperature gradient, fundamentally eliminating the theoretical divergence in calculating linear growth rates.

# Benchmark of Kinetic-MHD and Gyrokinetic Simulations for Internal Kink Mode

D3D#141216 Kink ideal MHD simulation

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


The Kink mode growth rate simulatedby the GTC 4.7 fluidmodel is higherthan those obtained from other codes.Addressing this discrepancy requiresthe simultaneous inclusion ofgeometric effects (e.g., delta current)and physical corrections within GTC'sideal MHD model. We are currentlyworking on this issue; however, due toscope and space constraints, it will notbe discussed in detail in this poster.

Large-aspect-ratio circular cross-section Kink ideal MHD simulation

GTC4.7fluidmodel

MAS

![](images/eb54ef06d488d6cb046f1949252d38442004cef75b33c5a014ca445f0d1dd6ec.jpg)


![](images/fb43b5aa8a1c375b222c5ddd6c63ac3de81ffa9ae285d77c798a674f7acad771.jpg)


![](images/f4450848a0699d777b5c9987a0ada578e439b910c31e10fe5825eda819558fc3.jpg)


![](images/cb3075a0f291a3265515a23058536902ad780af18e2a7c3b28cebabce6d824f9.jpg)


M3D-C1-K

GTC 4.3 master branch fails to correctly simulatethe Kink mode for this case. Meanwhile, GTC 4.7fluid model has already incorporated geometriccorrections, and physical corrections are currentlybeing implemented. Once these corrections arecompleted, the simulated growth rate is expectedto be approximately twice that of the full-MHDresults. Furthermore, we are conducting GTCkinetic simulations for both Kink and Fishbonemodes, with plans to explore the effects of ZonalFlows (ZFs). These related efforts are steadilyprogressing.

# references

[1]G. Brochard. et al 2022 Nucl. Fusion 62 036021

[2]G. Brochard. et al 2024 Phys. Rev. Lett. 132, 075101.

[3]G. Brochard. et al 2025 Nucl. Fusion 65 016052

[4]Liu C. et al 2022 Comput. Phys. Commun. 275 108313

[5]PARK. et al 1999 Phys. Plasmas 6 (5), 1796–1803.

[6]Liu C. et al. 2022 Journal of Plasma Physics.;88(6):905880610.