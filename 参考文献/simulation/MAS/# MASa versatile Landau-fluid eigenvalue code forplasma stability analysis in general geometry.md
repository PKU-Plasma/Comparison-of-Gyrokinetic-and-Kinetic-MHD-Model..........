PAPER • OPEN ACCESS

# MAS: a versatile Landau-fluid eigenvalue code forplasma stability analysis in general geometry

To cite this article: J. Bao  2023  63 076021

View the article online for updates and enhancements.

# You may also like

Characterization and control of the-magnetic diffusion effect in amagnetostrictive position sensorChao Deng, Yihua Kang, Bo Ye et al.

Verifying turbulence model reduction in-high tokamak plasmasA Najlaoui, Y Camenen, C Bourdelle et al.

Global simulations of kinetic--magnetohydrodynamic processes withenergetic electrons in tokamak plasmasJ. Bao, W.L. Zhang, D. Li et al.

# MAS: a versatile Landau-fluideigenvalue code for plasma stabilityanalysis in general geometry

J. Bao1,2,∗, W.L. Zhang1,2,3G. Meng9, J.Y. Cheng10, 1.2.3.*  ,∗, D. Li1,2,3, Z. Lin4, G. Dong5, C. Liu6, H.S. Xie7,8, C. Dong1,2 and J.T. Cao1,21,2

1 Beijing National Laboratory for Condensed Matter Physics and CAS Key Laboratory of Soft MatterPhysics, Institute of Physics, Chinese Academy of Sciences, Beijing 100190, China

2 University of Chinese Academy of Sciences, Beijing 100049, China

3 Songshan Lake Materials Laboratory, Dongguan, Guangdong 523808, China

4 University of California, Irvine, CA 92697, United States of America

5 Energy Singularity Co., Ltd, Shanghai, China

6 Princeton Plasma Physics Laboratory, Princeton University, PO Box 451, Princeton, NJ 08543, UnitedStates of America

7 Hebei Key Laboratory of Compact Fusion, Langfang 065001, China

8 ENN Science and Technology Development Co., Ltd, Langfang 065001, China

9 Max Planck Institut für Plasmaphysik, 85748 Garching, Germany

10 Department of Physics, University of Colorado at Boulder, Boulder, CO 80309, United States ofAmerica

E-mail: jbao@iphy.ac.cn and wzhang@iphy.ac.cn

Received 16 November 2022, revised 16 March 2023

Accepted for publication 2 May 2023

Published 7 June 2023

![](images/9011fc8e4233d8dd9b163bad3f3ff52af1978c8c62f53622a3d28007d7bed2fa.jpg)



CrossMark


# Abstract

We have developed a new global eigenvalue code, multiscale analysis for plasma stabilities(MAS), for studying plasma problems with wave toroidal mode number (n) and frequency (ω)in a broad range of interest in general tokamak geometry, based on a five-field Landau-fluiddescription of thermal plasmas. Beyond keeping the necessary plasma fluid response, we furtherretain the important kinetic effects including diamagnetic drift, ion finite Larmor radius, finiteparallel electric field $( E _ { | | } ) ,$ ion and electron Landau resonances in a self-consistent andnon-perturbative manner without sacrificing the attractive efficiency in computation. Thephysical capabilities of the code are evaluated and examined in terms of both theory andsimulation. In theory, the comprehensive Landau-fluid model implemented in MAS can bereduced to the well-known ideal magnetohydrodynamic (MHD) model, electrostatic ion-fluidmodel, and drift-kinetic model in various limits, which clearly delineates the physics validityregime. In simulation, MAS has been well benchmarked with theory and other gyrokinetic andkinetic-MHD hybrid codes in a manner of adopting the unified physical and numericalframework, which covers the kinetic Alfvén wave, ion sound wave, low-n kink, high-n iontemperature gradient mode and kinetic ballooning mode. Moreover, MAS is successfullyapplied to model the Alfvén eigenmode (AE) activities in DIII-D discharge #159243, which

![](images/c93a656f3a6c5399889a644b193f4f3c64ce43d73bb063e23dacfdab65c6deaa.jpg)


Original Content from this work may be used under theterms of the Creative Commons Attribution 4.0 licence. Any

further distribution of this work must maintain attribution to the author(s) andthe title of the work, journal citation and DOI.

faithfully captures the frequency sweeping of reversed shear AE, the tunneling damping oftoroidal AE, as well as the polarization characteristics of kinetic beta-induced AE andbeta-induced Alfvén-acoustic eigenmode being consistent with former gyrokinetic theory andsimulation. With respect to the key progress contributed to the community, MAS has theadvantage of combining rich physics ingredients, realistic global geometry and highcomputation efficiency together for plasma stability analysis in the linear regime.

Keywords: eigenvalue approach, plasma waves and instabilities, kinetic effects,general tokamak geometry

(Some figures may appear in colour only in the online journal)

# 1. Introduction

With the injection of high power radio frequency wavesand neutral-beam injection for heating and current drive,the plasma confinement properties of fusion reactors aremostly determined by various types of instabilities as the con-sequences of releasing the excessive free energy in the distri-bution functions, which give rise to the plasma profile relax-ations through disruption events [1], anomalous transports[2, 3], energy particle (EP) losses [4–6] etc. Specifically, theglobal magnetohydrodynamic (MHD) activities are the mostcrucial and fundamental constraints for limiting the plasmacurrent and pressure values in fusion devices [7], which canbe violent, such as sawtooth crash [8] and neoclassical tear-ing mode [9], and that generally destroy the overall equilib-rium stability and terminate the plasma confinement. In con-trast to the macroscopic MHD instabilities, the microscopicdrift-wave instabilities are mild and lead to plasma turbulent(anomalous) transport, which are mostly driven by the pres-sure gradients of each plasma species in an ambient nonuni-form magnetic field. Great efforts have been made to under-stand the mechanisms of excitation, saturation and turbulenttransport for various types of drift-wave instabilities, whichrestrict the confinements of particle, momentum and energy incurrent tokamaks [10]. Moreover, the population of EPs canbe increased through external auxiliary heating and internalfusion reaction (i.e. α-particle) processes, consequently EPscan drive originally stable Alfvén eigenmodes (AEs) to beunstable [11, 12], and generate new instabilities such asfishbone [13] and EP modes [14] owing to resonant wave–particle interactions. Due to the large finite Larmor radius(FLR) and finite orbit width (FOW) of EPs, these EP-driveninstabilities are usually characterized by mesoscale or macro-scale electromagnetic perturbations, which in turn induce largeEP transports and lead to fusion power loss. In addition, mod-ern tokamak geometry is no longer the concentric circle, theD shape, triangularity and elongation effects play importantroles to increase the device $\beta$ limit (where $\beta = 8 \pi P _ { 0 } / B _ { 0 } ^ { 2 }$ isthe ratio of the plasma pressure to the magnetic pressure). Inconsideration of the above factors, comprehensive modelingsof macroscale MHD modes, mesoscale EP-driven instabilit-ies such as AEs and microscale drift-wave instabilities usingrealistic experimental geometry, are necessary for under-standing the experimental phenomena, predicting the overallplasma confinement, and optimizing fusion power plantdesign [15].

There are two important approaches for modeling fusionplasma, which deal with the time derivative operator differ-ently, i.e. the eigenvalue approach by applying Fourier trans-formation $\partial _ { t } \to - i \omega$ and the initial value approach by dis-cretizing the operator numerically $\partial _ { t } \to 1 / \Delta t .$ . There is nodoubt that the initial value approach is more powerful inaddressing the complex nonlinear physics phenomenon sinceit allows the nonlinear dynamics such as mode–mode coup-ling/beating. But, the eigenvalue approach is more efficientand accurate than the initial value approach in the linearregime, which does not evolve the dynamics of physics quant-ities and suffer the numerical error of time domain discretiza-tion. Historically, many eigenvalue codes have been developedbased on the ideal or resistive MHD model for toroidal plas-mas, such as NOVA [16], CASTOR [17] and MARS [18] forlow-n kinks, gap-mode type AEs and resistive wall modes(RWMs), and ELITE [19] for high-n ballooning modes. Thecorresponding kinetic-MHD hybrid versions, NOVA-K [12],CASTOR-K [20] and MARS-K [21], can incorporate the kin-etic effects using an extended energy principle such as wave–particle resonance, FLR and FOW etc and recalculate thestability spectra either in a perturbative [12, 20] or a nonper-turbative manner [21]. However, most kinetic-MHD hybrideigenvalue codes use one-fluid MHD model for bulk plasmasby ignoring its kinetic effects, which is good for describinghigh frequency Alfvénic spectra that are mostly of the fluidtype. It is later found theoretically that the kinetic thermalion compression beyond the MHD physics can dramaticallyalter the polarization of low frequency AEs such as for thebeta-induced AE (BAE) [22, 23], where acoustic spectra andAlfvénic spectra couple together and should be treated on thesame footing by using physics model with essential kineticeffects. Regarding the fully gyrokinetic simulation using theeigenvalue approach, LIGKA [24] is developed for solvingthe gyrokinetic moment and quasi-neutrality (QN) equations,which can compute both the acoustic and Alfvénic spectrausing the exact distribution function in 5D phase space andhas the advantage in low frequency AE analysis [25, 26].Besides the gyrokinetic model, it is worth mentioning thatthe Landau closure technique for fluid approach (termed asLandau-fluid) can capture the crucial kinetic effects such asLandau resonance only using 3D spatial coordinates, and theclosure operator is first formulated in Fourier space for phys-ical problems with small spatial inhomogeneities [27] andlater extended to the configuration space to better incorpor-ate the plasma nonuniformity, boundary and geometry effects[28], which greatly saves computing cost by avoiding velo-city domain calculation and has been widely used for plasmaturbulence simulations [29, 30]. Recently, FAR3D [31] hascaptured the EP-AE Landau resonance in the well-circulatinglimit (i.e. assume zero pitch angle $\lambda = \mu B _ { a } / E = 0$ for allparticles) by using a modified Landau closure [32], whichis numerically efficient for computing the unstable AE spec-tra in 2D and 3D experimental geometries. It should also benoted that above eigenvalue codes apply Fourier expansionon the perturbations along poloidal and toroidal angles, whichrequires the retention of a large number of poloidal harmon-ics in the high-n regime for toroidal coupling. For comparison,the well-known ballooning representation is well-establishedfor short wave-length modes that satisfy the scale-separationfrom equilibrium [33], which transforms the two-dimensionalphysical problem in the poloidal plane to two one-dimensionalproblems (i.e. solving the parallel mode structure in the low-est order and the radial envelope in the higher order), thus theballooning approach is more efficient at incorporating the tor-oidal coupling effect for both theory and simulation, when theradial envelope variation can be ignored in the high-n regime.For example, the theoretical framework of general fishbone-like dispersion relation (GFLDR) [34] applies the balloon-ing approach and has many practical applications in EP phys-ics, and DAEPS code [35] is developed based on GFLDRthat keeps the properly asymptotic behavior in ballooningspace. Meanwhile, the fluctuation polarization informationcan be clearly reflected by the eigenvector solutions in bal-looning space, for example, FALCON code [36] computes theMHD continuous spectra based on the ballooning approachand reveals the mixed polarization of the shear Alfvén wave(SAW) and ion sound wave (ISW) through the Alfvénicityparameter (i.e. the degree of Alfvénic polarization) on disper-sion curves [37].

In fusion plasmas, each particle species contributes to boththe damping and driving of plasma spectra, and the relat-ive importance depends on the specific wave–particle reson-ance and plasma gradients. Thus, in order to make reliablepredictions for various plasma stabilities, both the stabil-izing and destabilizing effects of each species should bekept in the physics model to properly calculate the damp-ing and growth rates. However, many plasma stability codesbased on kinetic-MHD and Landau-fluid models lack theadequate kinetic effects of bulk plasmas associated with damp-ing and driving. The nonperturbative gyrokinetic approach[24] can deal with the kinetic effects, but requires a muchincreased computational cost compared to the perturbativekinetic-MHD approach [12]. To strike the balance betweenthese two methodologies in opposite limits, the nonperturb-ative Landau-fluid approach [27] adopts particular closuresin order to guarantee the response function being closeto the gyrokinetic model, which can compute the plasmaspectra efficiently with certain kinetic effects in the linearregime.

The purpose of this work is to demonstrate a new plasmastability eigenvalue code developed for the global and exper-imental geometry, namely, multiscale analysis for plasmastabilities (MAS) with a five-field $\left( \delta \phi , \delta A _ { | | } , \delta P _ { i } , \delta u _ { | | i } , \delta n _ { i } \right)$ Landau-fluid physics model formulated for bulk thermal plas-mas, which incorporates the essential kinetic effects asso-ciated with both driving and damping processes. The MASphysics model has three key characteristics: first the fullyelectromagnetic perturbations are considered, where the elec-trostatic potential $\delta \phi$ and parallel vector potential $\delta A _ { | | }$ areexplicitly evolved and the leading $\delta B _ { | | }$ effect of drift reversalcancellation is implicitly imposed. Second the thermal iondynamics are treated using an extended drift-ordering, whichkeeps the ion-diamagnetic drift, ion-FLR and ion-Landaudamping effects. Third the thermal electron physics not onlycovers the adiabatic electron response widely used in thegyrokinetic simulation model [38, 39] (including the finite par-allel electric field $E _ { | | }$ and electron-diamagnetic drift effectsin the lowest order), but also further extends to the electron-Landau damping on the side of adiabatic regime $( \omega < k _ { | | } \nu _ { \mathrm { t h e } } )$ .We then show our physics model can reduce to the well-known ideal reduced/full MHD, electrostatic ion-fluid anddrift-kinetic models in various physics limits, which constitutea hierarchy of models from simple to complex as a theoret-ical benchmark. After implementing the physics model into ageneral tokamak geometry represented in Boozer coordinates,we present the MAS multi-scale physics capabilities of low-nMHD modes, mediate-n AEs and high-n drift wave instabilit-ies by carrying out a series of benchmarks, which show goodagreements with other fusion codes. Moreover, It is worth-while mentioning that MAS can resolve MHD singularitiessuch as the Alfvénic and acoustic continuum resonances in aphysical manner by retaining the small-scale physics terms inthe higher order, rather than using the extra numerical viscos-ity in most kinetic-MHD hybrid codes. In addition, MAS hasa few early benchmarks and applications on EAST and DIII-Dexperiments with simplified models during code development[40–42], which are covered by the comprehensive Landau-fluid model presented in this work.

This paper is organized as follows. The theoretical formu-lation of the electromagnetic Landau-fluid physics model inMAS is introduced in section 2. In section 3, we present thenumerical schemes with respect to coordinate system, operatordiscretization and matrix construction for solving the physicsequation set in general geometry with complexity. The reduc-tions of the Landau-fluid model in various limits as theoreticalbenchmarks are given in section 4, and the numerical bench-marks of MAS for waves and instabilities of the reactive- anddissipative-type are shown in section 5, in both low and high-nregimes. The summary is given in section 6. The orientationconvention of flux coordinate system in MAS is introduced inappendix A. Appendices B and C provide additional supple-ments on ideal full-MHD and drift-kinetic models, which arerelevant to MAS theoretical benchmarks.

# 2. Electromagnetic Landau-fluid physics model  

An electromagnetic Landau-fluid model is applied inMAS code, which consists of dynamic equations for$\left( \delta \phi , \delta A _ { | | } , \delta P _ { i } , \delta u _ { | | i } , \delta n _ { i } \right)$ based on the extended drift-ordering,i.e. besides the resistive MHD physics, the present Landau-fluid model faithfully preserves kinetic effects includingion and electron diamagnetic drifts, ion FLR, ion and elec-tron Landau damping effects in a self-consistent and non-perturbative manner. Compared to many other tokamak sta-bility codes using one-fluid ideal/resistive MHD descriptionof thermal plasmas, the MAS Landau-fluid model covers abroad frequency range from bulk plasma diamagnetic fre-quency to Alfvén frequency and a wide spatial range fromion Larmor radius to machine minor radius. The governingequations of the Landau-fluid model include the vorticity  equation

$$
\frac {\partial}{\partial t} \frac {c}{V _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi \underbrace {+ \frac {\partial}{\partial t} \left(0 . 7 5 \rho_ {i} ^ {2} \nabla_ {\perp} ^ {2}\right) \frac {c}{V _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi} _ {\{\text { Ion - FLR } \}} + i \omega_ {* p, i} \frac {c}{V _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi \underbrace {} _ {\{\text { Drift } \}}
$$

$$
+ \mathbf {B} _ {0} \cdot \nabla \left(\frac {1}{B _ {0}} \nabla_ {\perp} ^ {2} \delta A _ {| |}\right) - \frac {4 \pi}{c} \boldsymbol {\delta B} \cdot \nabla \left(\frac {J _ {| | 0}}{B _ {0}}\right)
$$

$$
- 8 \pi (\nabla \delta P _ {i} + \nabla \delta P _ {e}) \cdot \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}} = 0, \tag {1}
$$

the parallel Ohm’s law

$$
\frac {\partial \delta A _ {| |}}{\partial t} = - c \mathbf {b} _ {0} \cdot \nabla \delta \phi \underbrace {+ \frac {c T _ {e 0}}{e n _ {e 0}} \mathbf {b} _ {0} \cdot \nabla \delta n _ {e} + \frac {c T _ {e 0}}{e n _ {e 0} B _ {0}} \boldsymbol {\delta B} \cdot \nabla n _ {e 0}} _ {\{\text { Drift } \}}
$$

$$
\underbrace {+ \frac {c m _ {e}}{e} \sqrt {\frac {\pi}{2}} v _ {\text { the }} | k _ {| |} | \delta u _ {| | e}} _ {\{\text { Electron   -   Landau } \}} \underbrace {+ \frac {c ^ {2}}{4 \pi} \eta_ {| |} \nabla_ {\perp} ^ {2} \delta A _ {| |}} _ {\{\text { Resistivity } \}}, \tag {2}
$$

the ion pressure equation

$$
\frac {\partial \delta P _ {i}}{\partial t} + \frac {c \mathbf {b} _ {0} \times \nabla \delta \phi}{B _ {0}} \cdot \nabla P _ {i 0} + 2 \Gamma_ {i \perp} P _ {i 0} c \nabla \delta \phi \cdot \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}}
$$

$$
+ \Gamma_ {i | |} P _ {i 0} \mathbf {B} _ {0} \cdot \nabla \left(\frac {\delta u _ {| | i}}{B _ {0}}\right) \underbrace {- i \Gamma_ {i \perp} \omega_ {* p , i} Z _ {i} n _ {i 0} \rho_ {i} ^ {2} \nabla_ {\perp} ^ {2} \delta \phi} _ {\{\text { Ion - FLR } \}}
$$

$$
\underbrace {+ 2 \Gamma_ {i \perp} P _ {i 0} \frac {c}{Z _ {i}} \nabla \delta T _ {i} \cdot \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}} + 2 \Gamma_ {i \perp} T _ {i 0} \frac {c}{Z _ {i}} \nabla \delta P _ {i} \cdot \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}}} _ {\{\text { Drift } \}}
$$

$$
\underbrace {+ n _ {i 0} \frac {2}{\sqrt {\pi}} \sqrt {2} v _ {t h i} | k _ {| |} | \delta T _ {i}} _ {\{\text { Ion - Landau } \}} = 0, \tag {3}
$$

the parallel momentum equation

$$
m _ {i} n _ {i 0} \frac {\partial \delta u _ {| | i}}{\partial t} = - \mathbf {b} _ {0} \cdot \nabla \delta P _ {e} - \frac {1}{B _ {0}} \boldsymbol {\delta B} \cdot \nabla P _ {e 0}
$$

$$
- \mathbf {b} _ {0} \cdot \nabla \delta P _ {i} - \frac {1}{B _ {0}} \boldsymbol {\delta B} \cdot \nabla P _ {i 0}
$$

$$
\underbrace {- Z _ {i} n _ {i 0} \frac {m _ {e}}{e} \sqrt {\frac {\pi}{2}} v _ {\text { the }} | k _ {| |} | \delta u _ {e | |}} _ {\{\text { Electron - Landau } \}}
$$

$$
\underbrace {- Z _ {i} n _ {i 0} \eta_ {| |} \frac {c}{4 \pi} \nabla_ {\perp} ^ {2} \delta A _ {| |}} _ {\{\text { Resistivity } \}}, \tag {4}
$$

and the ion continuity equation 

$$
\frac {\partial \delta n _ {i}}{\partial t} + \frac {c \mathbf {b} _ {0} \times \nabla \delta \phi}{B _ {0}} \cdot \nabla n _ {i 0} + 2 c n _ {i 0} \nabla \delta \phi \cdot \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}}
$$

$$
+ n _ {i 0} \mathbf {B} _ {0} \cdot \nabla \left(\frac {\delta u _ {| | i}}{B _ {0}}\right) \underbrace {- i \omega_ {* p , i} \frac {Z _ {i} n _ {i 0}}{T _ {i 0}} \rho_ {i} ^ {2} \nabla_ {\perp} ^ {2} \delta \phi} _ {\{\text {Ion - FLR} \}}
$$

$$
\underbrace {+ \frac {2 c}{Z _ {i}} \nabla \delta P _ {i} \cdot \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}}} _ {\{\text { Drift } \}} = 0, \tag {5}
$$

where $\begin{array} { r } { J _ { | | 0 } = \frac { c } { 4 \pi } \mathbf { b } _ { 0 } \cdot \nabla \times \mathbf { B } _ { 0 } } \end{array}$ is the parallel equilibrium cur-rent density, $\pmb { \kappa } = \mathbf { b } _ { 0 } \cdot \nabla \mathbf { b } _ { 0 }$ is the magnetic field curvature,$\rho _ { i } = \nu _ { \mathrm { t h i } } / \Omega _ { c i }$ is the ion Larmor radius, $\nu _ { \mathrm { t h i } } = \sqrt { T _ { i 0 } / m _ { i } } , \Omega _ { c i } =$ZiB0/ (cmi), $\omega _ { * p , i } = \omega _ { * n , i } + \omega _ { * T , i }$ is the ion diamagnetic fre-quency $\begin{array} { r } { ( \omega _ { * n , i } = - i \frac { c T _ { i 0 } } { Z _ { i } B _ { 0 } } \mathbf { b } _ { 0 } \times \frac { \nabla n _ { i 0 } } { n _ { i 0 } } \cdot \nabla } \end{array}$ −i cTi0 b0 × ZiB0 and $\begin{array} { r } { \omega _ { * T , i } = - i \frac { c } { Z _ { i } B _ { 0 } } \mathbf { b } _ { 0 } \times } \end{array}$$\begin{array} { r } { \nabla T _ { i 0 } \cdot \nabla ) , \ \eta _ { | | } = 0 . 5 \bar { 1 } \frac { m _ { e } \nu _ { e i } } { n _ { e 0 } e ^ { 2 } } } \end{array}$ i0 and $\nu _ { e i }$ i 0is the electron-ion col-ne0e2lision frequency. The electron perturbed pressure $\delta P _ { e }$ inequations (1) and (4) can be expressed as

$$
\delta P _ {e} = \delta n _ {e} T _ {e 0} + n _ {e 0} \delta T _ {e}, \tag {6}
$$

where the electron perturbed temperature $\delta T _ { e }$ is determined bythe isothermal condition

$$
\mathbf {b} _ {0} \cdot \nabla \delta T _ {e} + \frac {1}{B _ {0}} \delta \mathbf {B} \cdot \nabla T _ {e 0} = 0, \tag {7}
$$

and the electron perturbed density $\delta n _ { e }$ is calculated throughthe QN condition

$$
e \delta n _ {e} = Z _ {i} \delta n _ {i} \underbrace {+ \frac {c ^ {2}}{4 \pi V _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi} _ {\{\text { Drift } \}}. \tag {8}
$$

We have omitted the FLR modification on the ion polarizationdensity in equation (8), which is in the higher order of $k _ { \perp } ^ { 2 } \rho _ { i } ^ { 2 }$ compared to other ion FLR terms in equations (1), (3) and (5).

The electron parallel perturbed velocity $\delta u _ { | | e }$ in the electronLandau closure term of equations (2) and (4) are calculated by| {z }inverting Ampere’s law

$$
e n _ {e 0} \delta u _ {| | e} = Z _ {i} n _ {i 0} \delta u _ {| | i} \underbrace {+ \frac {c}{4 \pi} \nabla_ {\perp} ^ {2} \delta A _ {| |}} _ {\{\text { Drift } \}}, \tag {9}
$$

and the thermal ion perturbed temperature $\delta T _ { i }$ in the ionLandau closure term of equation (3) can be expressed as

$$
\delta T _ {i} = \frac {1}{n _ {i 0}} \left(\delta P _ {i} - \delta n _ {i} T _ {i 0}\right). \tag {10}
$$

Equations (1)–(10) form a closed system of Landau-fluidformulation based on the extended drift-ordering, namely,incorporating the ion and electron diamagnetic drifts on anequal footing with $\mathbf { E } \times \mathbf { B }$ drift, as well as keeping ion andelectron Landau damping effects and ion FLR. Note that theleading effect of parallel magnetic field perturbation $\delta B _ { | | }$ hasbeen imposed in the last term on the LHS of equation (1)(i.e. interchange term) through the perpendicular force bal-ance implicitly, which leads to a modification on the mag-netic drift (i.e. drift reversal cancellation by replacing $\nabla B _ { 0 } / B _ { 0 }$with $\kappa )$ and is shown to be important on KBM [44, 45],internal kink [42] and the low frequency Alfvén mode recentlyidentified in DIII-D [46]. On the other hand, the perpendic-ular compressibility associated with $\delta B _ { | | }$ gives rise to thefast wave branch, which is removed from the Landau-fluidmodel to avoid the numerical pollution on the slow mode spec-tra of physics interest [47]. Moreover, the well-known gyro-viscosity cancellation [48] has been considered in the deriv-ations of equations (1), (3) and (5) for thermal ions based onthe Braginskii model [49]. The electron model described byequations (2) and (7) retains both the adiabatic and convectiveresponses to the electromagnetic fields, which is also consist-ent with the adiabatic density response in gyrokinetic simula-tions, namely, equation (19) of [39]. 

# 3. Numerical method

MAS solves $\left( \delta \phi , \delta A _ { | | } , \delta P _ { i } , \delta u _ { | | i } , \delta n _ { i } \right)$ in general geometryusing the Landau-fluid model described in section 2, whichapplies the finite difference discretization in the radial dir-ection and Fourier decompositions in the poloidal and tor-oidal directions. Specifically, MAS first constructs the Boozercoordinates based on the EFIT equilibria, second expands thephysical operators in Boozer coordinates and constructs thematrix equation in the form of a general linear eigenvalueproblem, and third solves the eigenvalues and eigenvectors ofthe matrix equation. The coordinate system, operator discret-ization and matrix structure are described in this section.

# 3.1. MAS coordinate system: Boozer coordinates

The general flux coordinates use the poloidal magnetic flux $\psi$as the radial coordinate, and choose the proper poloidal angle $\theta$and toroidal angle ζ to guarantee the straight field line nature ofthe grids aligned along the $\alpha = q \left( \psi \right) \theta - \zeta$ direction. Boozercoordinates are one special case of general flux coordinates,which additionally have the simple forms of the ${ \bf { B } } _ { 0 }$ field inboth covariant and contravariant representations besides thestraight field line property

$$
\mathbf {B} _ {0} = \delta (\psi , \theta) \nabla \psi + I (\psi) \nabla \theta + g (\psi) \nabla \zeta \tag {11}
$$

and

$$
\mathbf {B} _ {0} = q (\psi) \nabla \psi \times \nabla \theta - \nabla \psi \times \nabla \zeta , \tag {12}
$$

where $I ( \psi ) , g \left( \psi \right)$ and $q \left( \psi \right)$ only depend on ψ, and $\delta \left( \psi , \theta \right)$ arises due to the nonorthogonality of $( \psi , \theta , \zeta )$ coordinates[50]. The Jacobian can then be obtained using equations (11)and (12) as

$$
J (\psi , \theta) = (\nabla \psi \times \nabla \theta \cdot \nabla \zeta) ^ {- 1} = \frac {g (\psi) q (\psi) + I (\psi)}{B _ {0} ^ {2}}. \tag {13}
$$

The gradient and Laplacian operators in general flux coordin-ates (including Boozer coordinates) can be expressed as [51]

$$
\nabla = \frac {\partial}{\partial \psi} \nabla \psi + \frac {\partial}{\partial \theta} \nabla \theta + \frac {\partial}{\partial \zeta} \nabla \zeta \tag {14}
$$

and

$$
\begin{array}{l} \nabla^ {2} = \frac {1}{J} \frac {\partial}{\partial \psi} \left[ J g ^ {\psi \psi} \frac {\partial}{\partial \psi} + J g ^ {\psi \theta} \frac {\partial}{\partial \theta} + J g ^ {\psi \zeta} \frac {\partial}{\partial \zeta} \right] \\ + \frac {1}{J} \frac {\partial}{\partial \theta} \left[ J g ^ {\psi \theta} \frac {\partial}{\partial \psi} + J g ^ {\theta \theta} \frac {\partial}{\partial \theta} + J g ^ {\theta \zeta} \frac {\partial}{\partial \zeta} \right] \tag {15} \\ + \frac {1}{J} \frac {\partial}{\partial \zeta} \left[ J g ^ {\psi \zeta} \frac {\partial}{\partial \psi} + J g ^ {\theta \zeta} \frac {\partial}{\partial \theta} + J g ^ {\zeta \zeta} \frac {\partial}{\partial \zeta} \right], \\ \end{array}
$$

where $g ^ { \xi _ { \alpha } \xi _ { \beta } } = \nabla \xi _ { \alpha } \cdot \nabla \xi _ { \beta }$ represents the metric tensor ele-ment, with $\xi _ { \alpha }$ and $\xi _ { \beta }$ being the $( \psi , \theta , \zeta )$ dimensions of Boozercoordinates. Considering equations (11)–(15), the Landau-fluid model in section 2 can be expanded in Boozer coordinatesstraightforwardly, which fully retains the complex geometryeffects in a concise form.

We then show the mesh system of MAS in a Cartesiancoordinate system in figure 1, which is regularly aligned alongψ, $\theta$ and $\zeta .$ It is noted that the poloidal plane grids with thesame $\zeta$ angle are on a curved surface in figure 1(a), and the dif-ference between $\zeta$ and the cylindrical angle ϕ, i.e. $\nu \left( \psi , \theta \right) =$$\phi - \zeta .$ , relies on ψ and $\theta$ for an axisymmetric tokamak asshown in figure 1(c). In order to obtain a straight field linesystem, the choice of $\theta$ coordinate in equations (11)–(13) isalso different from the geometric poloidal angle as shown infigure 1(b). The contravariant basis vectors $( \nabla \psi , \nabla \theta , \nabla \zeta )$ sat-isfy the right-handed rule by equation (13), and the conven-tion of the basis vector direction in MAS is introduced inappendix $\mathrm { A } .$ In addition, EFIT equilibrium represented in cyl-indrical coordinates $( R , \phi , Z )$ is used as the input for MASto construct Boozer coordinates $( \psi , \theta , \zeta )$ , and the mappingalgorithm between these two different coordinates is left to aseparate work.

# 3.2. Operator discretization and matrix structuref g f g f

For numerical convenience, we define 

$$
\begin{array}{l} \mathbf {X} = \left(\widetilde {\delta \phi}, \widetilde {\delta A _ {| |}}, \widetilde {\delta P _ {i}}, \widetilde {\delta u _ {| | i}}, \widetilde {\delta n _ {i}}\right) ^ {T} \tag {16} \\ = \left(- i c \delta \phi , \delta A _ {| |} / B _ {0}, \delta P _ {i}, i \delta u _ {| | i} / B _ {0}, \delta n _ {i}\right) ^ {T} \\ \end{array}
$$

as the unknown vector, then equations (1)–(5) can be cast intoa matrix equation by considering equations (6)–(10)

$$
\mathbb {A} \mathbf {X} = \omega \mathbb {B} \mathbf {X}, \tag {17}
$$

where ω is the eigenvalue of frequency, A and B are twoXsparse matrices of operators which are independent of ω. Theunknown vector X is represented in Boozer coordinates as

$$
\mathbf {X} = \sum_ {m} \mathbf {X} _ {m} (\psi) \exp (- i m \theta + i n \zeta), \tag {18}
$$

where m and n are the poloidal and toroidal mode numbers,i.e. Fourier conjugates of Boozer poloidal angle θ and toroidalangle ζ.

The structures of matrices A and B are shown in figures 2(a)and (b). Based on the definition of X in equations (16) and (18) with n being linearly conserved in an axisymmet-ric tokamak, it is natural to partition A and B into blocksin three levels, i.e. $5 \times 5$ physics variable blocks in terms of$\left( \widetilde { \delta \phi } , \widetilde { \delta A _ { | | } } , \widetilde { \delta P _ { i } } , \widetilde { \delta u _ { | | i } } , \widetilde { \delta n _ { i } } \right)$ in the first level, each physics vari-able block is further partitioned into M  M poloidal blocks(where M is the number of m-harmonics) in terms of poloidalcoupling between m-harmonics in the second level, and eachpoloidal block is an R R dimension submatrix (where R is theradial grid number) which represents the radial dependence ofoperators in the third level.

Specifically, all orders of poloidal coupling, i.e. $m \pm \Delta m$with ∆m ⩾ 1, can be handled in MAS with the constraints$m + \Delta m \leqslant m _ { \mathrm { m a x } }$ and $m - \Delta m > m _ { \mathrm { { m i n } } }$ when the physical oper-ator has θ dependence, while the poloidal coupling is notnecessary (i.e. ∆m = 0) when the physical operator does notrely on θ. The structures of the physics variable block with andwithout poloidal coupling are shown in figures 2(c) and (e),respectively, which correspond to the purple and red shadedregions in figure 2(a). The radial discretization is incorpor-ated in each poloidal block, for example, figure 2(d) showsthe detailed structure of the green shaded region in figure 2(c),where the finite difference method with second order accur-acy (i.e. three radial grids are involved) is applied for discret-izing the radially differential operators (i.e. first and secondorder derivatives with respect to ψ), and the Dirichlet bound-ary condition is applied at the inner and outer-radial boundar-ies. Figure 2(f ) shows the diagonal matrix for the operator withzeroth derivative at ψ, which corresponds to the cyan shadedregion in figure 2(e).

The numerical framework of MAS is constructed inMATLAB. Besides implementing the A and B matrices fordiscretized physical operators, we solve eigenvalue $\omega$ andeigenvector X of equation (17) by using eigs in MATLAB,which is efficient for finding solutions in the specific ω rangeof interest. For example, the numerical simulation of reversedshear AE (RSAE) in figure 6 is performed on a laptop withIntel Core i9 CPU (2.3 GHz, 8-Core), which takes about 3 minusing R = 513 radial grids and M = 17 coupled m-harmonics.The detailed cost of CPU time includes 140 s for mappingBoozer coordinates based on EFIT equilibrium, 40 s for pre-paring the physical operator matrices, and 10 s for solving thematrix equation, namely, equation (17).

# 4. Theoretical benchmarks: reductions ofLandau-fluid formulation in various limits

In order to delineate the validity regime of the present Landau-fluid model in a clear and concise manner, in this section weshow the reductions to several well-known reduced modelswithin the interested limits.

# 4.1. Ideal full-MHD model

Using the ideal MHD ordering, the terms of the Landau-fluid model described in section 2 labeled by {drift}, {IonFLR}, {Ion Landau}, {Electron Landau} and {Resistivity}are negligibly small and thus removed. Equations (1)–(5) thenreduce to

![](images/c679caa1c9c31ab1d983e4f4f7b9ec30256ce0ca5528b61ecc4a0afff105fd57.jpg)


![](images/28d73d58f5cb569161900784d08515c8e7ccaee4ccf1808e4e29961350edd0ac.jpg)


![](images/980007b463338f0b89d55ba2398dfa5b6430743327e1fc28d6642bfb882ee46e.jpg)


$$
\frac {\partial}{\partial t} \frac {c}{V _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi + \mathbf {B} _ {0} \cdot \nabla \left(\frac {1}{B _ {0}} \nabla_ {\perp} ^ {2} \delta A _ {| |}\right) - \frac {4 \pi}{c} \boldsymbol {\delta B} \cdot \nabla \left(\frac {J _ {| | 0}}{B _ {0}}\right)
$$

$$
- 8 \pi (\nabla \delta P _ {i} + \nabla \delta P _ {e}) \cdot \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}} = 0, \tag {19}
$$

$$
\frac {\partial \delta A _ {| |}}{\partial t} = - c \mathbf {b} _ {0} \cdot \nabla \delta \phi , \tag {20}
$$

$$
\frac {\partial \delta P _ {i}}{\partial t} + \frac {c \mathbf {b} _ {0} \times \nabla \delta \phi}{B _ {0}} \cdot \nabla P _ {i 0} + 2 \Gamma_ {i \perp} P _ {i 0} c \nabla \delta \phi \cdot \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}}
$$

$$
+ \Gamma_ {i | |} P _ {i 0} \mathbf {B} _ {0} \cdot \nabla \left(\frac {\delta u _ {| | i}}{B _ {0}}\right) = 0, \tag {21}
$$

$$
m _ {i} n _ {i 0} \frac {\partial \delta u _ {| | i}}{\partial t} = - \mathbf {b} _ {0} \cdot \nabla \delta P _ {e} - \frac {1}{B _ {0}} \boldsymbol {\delta B} \cdot \nabla P _ {e 0}
$$

$$
- \mathbf {b} _ {0} \cdot \nabla \delta P _ {i} - \frac {1}{B _ {0}} \boldsymbol {\delta B} \cdot \nabla P _ {i 0}, \tag {22}
$$

$$
\frac {\partial \delta n _ {i}}{\partial t} + \frac {c \mathbf {b} _ {0} \times \nabla \delta \phi}{B _ {0}} \cdot \nabla n _ {i 0} + 2 c n _ {i 0} \nabla \delta \phi \cdot \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}}
$$

$$
+ n _ {i 0} \mathbf {B} _ {0} \cdot \nabla \left(\frac {\delta u _ {| | i}}{B _ {0}}\right) = 0. \tag {23}
$$

Note that the charge and current densities of ion and electronspecies are equal to each other due to the one-fluid MHD con-straint, and thus equations (8) and (9) become

$$
e \delta n _ {e} = Z _ {i} \delta n _ {i} \tag {24}
$$

and

$$
e n _ {e 0} \delta u _ {| | e} = Z _ {i} n _ {i 0} \delta u _ {| | i}. \tag {25}
$$

Moreover, equations (6) and (7) still hold for computing $\delta P _ { e } ,$ ,while equation (10) is not used in the ideal full-MHD limit,since the $\delta T _ { i }$ related term has been dropped in equation (21).

As illustrated in section 2, an effective $\delta B _ { | | }$ model isimposed in equation (19) by modifying the interchange termusing κ instead of $\nabla B _ { 0 } / B _ { 0 }$ , which is important for the quant-itative accuracy of low-n MHD instabilities such as $m = n =$1 kink mode [52]. Thus, equations (19)–(25) together withequations (6) and (7) comprise the ideal full-MHD model inthis work, which captures important MHD compressibilities  including $E \times B$ drift compression in the presence of a non-uniform magnetic field and parallel sound wave, as well as theleading $\delta B _ { | | }$ effect of drift reversal cancellation. Though thepotential equations using $\left( \delta \phi , \delta A _ { | | } \right)$ are very different from theclassic ideal full-MHD equations using electromagnetic fields  (E, B), these two forms are equivalent for full-MHD physics inthe regimes of $\omega \ll \Omega _ { c i }$ and $k _ { | | } \ll k _ { \perp }$ , and the detailed deriva-tion is shown in appendix B. Compared to classic (E, B) form,the $\left( \delta \phi , \delta A _ { | | } \right)$ form well separates key physics terms in thevorticity equation and greatly simplifies the numerical imple-mentation by using the scalar equation rather than the vectorequation. Furthermore, the $\left( \delta \phi , \delta A _ { | | } \right)$ form removes the highfrequency fast wave with $\omega = k _ { \perp } V _ { A } \sim \Omega _ { c i }$ , which is free ofspectral pollution in traditional MHD stability computationusing the (E, B) form [47].

It should be noted that the $\delta E _ { | | }$ role is subtle in theframework of ideal full-MHD. On one hand, $\delta E _ { | | } = 0$ isa typically ideal MHD constraint in equation (20), on theother hand, $Z _ { i } n _ { i 0 } \delta E _ { | | } = - \mathbf { b } _ { 0 } \cdot \nabla \delta P _ { e } - \left( 1 / B _ { 0 } \right) \delta \mathbf { { \cal B } } \cdot \nabla P _ { e 0 } \neq 0$has been imposed in equation (22), which gives rise to the ISWas pointed out by J. Freidberg in [53].

# 4.2. Reduced-MHD model using slow sound approximation

Considering the fact that ISW is not a major concern in theAlfvén frequency regime, such as for toroidal AE (TAE) etc,one can further simplify the ideal full-MHD model describedin section 4.1 by applying the slow sound approximation[54], i.e. retaining the $E \times B$ drift compression due to a non-uniform magnetic field in equations (21) and (23) and effect-ive $\delta B _ { | | }$ modification of the interchange term of equation (19)while removing the parallel sound wave by setting $\delta u _ { | | i } =$$\delta u _ { | | e } = 0$ . Equation (22) is then removed from the system, andequations (21) and (23) become

$$
\frac {\partial \delta P _ {i}}{\partial t} + \frac {c \mathbf {b} _ {0} \times \nabla \delta \phi}{B _ {0}} \cdot \nabla P _ {i 0} + 2 \Gamma_ {i \perp} P _ {i 0} c \nabla \delta \phi \cdot \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}} = 0 \tag {26}
$$

and

$$
\frac {\partial \delta n _ {i}}{\partial t} + \frac {c \mathbf {b} _ {0} \times \nabla \delta \phi}{B _ {0}} \cdot \nabla n _ {i 0} + 2 c n _ {i 0} \nabla \delta \phi \cdot \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}} = 0. \tag {27}
$$

It has been shown that the diamagnetic drift convectionon MHD $E \times B$ flow is important for the perpendicularmomentum balance in the high-n regime that applies drift-ordering [55], thus the equivalent term is also retained in thevorticity equation of the reduced-MHD model here:| {z }

$$
\begin{array}{l} \frac {\partial}{\partial t} \frac {c}{V _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi \underbrace {+ i \omega_ {* p , i} \frac {c}{V _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi} _ {\{\text { Drift } \}} + \mathbf {B} _ {0} \cdot \nabla \left(\frac {1}{B _ {0}} \nabla_ {\perp} ^ {2} \delta A _ {| |}\right) \\ - \frac {4 \pi}{c} \delta \boldsymbol {B} \cdot \nabla \left(\frac {J _ {| | 0}}{B _ {0}}\right) - 8 \pi \nabla \left(\delta P _ {i} + \nabla \delta P _ {e}\right) \cdot \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}} = 0. \tag {28} \\ \end{array}
$$

Equations (6), (7), (20), (24) and (26)–(28) constitute a closedsystem, which is referred to as the drift reduced-MHD modelor the ideal reduced-MHD model, depending on whether thesecond term related to $\omega _ { * p , i }$ in equation (28) is included or not.One may argue the consistency issue that the diamagnetic driftterm is only kept in equation (28) while not in equations (26)and (27) in the drift reduced-MHD model. The reason is thatdiamagnetic drift corrections on $\delta P _ { e }$ and $\delta { P _ { i } }$ are higher ordereffects for MHD modes near the Alfvén frequency, due to thepartial cancellation of diamagnetic drifts between ion and elec-tron species in the total pressure equation (i.e. for $\delta P _ { e } + \delta P _ { i } )$ ,considering that $T _ { e 0 } \sim T _ { i 0 } [ 4 8 ]$ . The $\omega _ { * p , i }$ term in equation (28)can be considered as the lowest order FLR effect [56], whichcan affect the AE mode structure and frequency found in recentgyrokinetic simulations [57]. The reduced-MHD model usingslow sound approximation is efficient for computing high fre-quency AEs such as TAE, as well as validating advanced mod-els with more physics effects.

# 4.3. Electrostatic ion-fluid model

In the electrostatic limit that $\delta A _ { | | } \to 0 .$ , the Landau-fluid modelin section 2 reduces to the three-field electrostatic ion-fluidmodel with adiabatic electrons [58]. We shall further demon-strate the valid regime of the electrostatic approximation,which is useful to differentiate the electrostatic and elec-tromagnetic drift wave instabilities, such as ion temperaturegradient mode (ITG) and kinetic ballooning mode (KBM).

Ignoring the second order FLR term and kink drive inequation (1) and defining $\begin{array} { r } { \mathbf { v _ { d } } = \frac { c T _ { i 0 } } { Z _ { i } } \frac { \mathbf { b } _ { 0 } \times \boldsymbol { \kappa } } { B _ { 0 } } } \end{array}$ cTi0 b0×κ and vd = iωd, we $\mathbf { v _ { d } } \cdot \nabla = i \omega _ { d } ,$have

$$
\begin{array}{l} - k _ {| |} k _ {\perp} ^ {2} \delta A _ {| |} = - (\omega - \omega_ {* p, i}) \frac {c}{V _ {A} ^ {2}} k _ {\perp} ^ {2} \delta \phi + \frac {8 \pi Z _ {i}}{c T _ {i 0}} \omega_ {d i} \delta P _ {i} \\ - \frac {8 \pi e}{c T _ {e 0}} \omega_ {d e} \delta P _ {e}, \tag {29} \\ \end{array}
$$

and from equations (2), (6) and $( 7 ) , \delta P _ { e }$ can be expressed as

$$
\delta P _ {e} = - \left(1 - \frac {\omega_ {* p , e}}{\omega}\right) \frac {e n _ {e 0}}{T _ {e 0}} \frac {\omega}{c k _ {| |}} \delta A _ {| |} + \frac {e n _ {e 0}}{T _ {e 0}} \delta \phi , \tag {30}
$$

where the electron Landau damping and resistivity effectsare ignand $\begin{array} { r } { \omega _ { * p , e } = \omega _ { * n , e } + \omega _ { * T , e } , \ \tilde { \omega } _ { * n , e } = - i \frac { c T _ { e 0 } } { q _ { e } B _ { 0 } } \mathbf { b } _ { 0 } \times \frac { \nabla n _ { e 0 } } { n _ { e 0 } } } \end{array}$ ∇ne0 ·
$\begin{array} { r } { \omega _ { * T , e } = - i \frac { c } { a . \mathrm { B } \mathrm { 0 } } \mathbf { b } \mathrm { 0 } \times \nabla T _ { e 0 } \cdot \nabla } \end{array}$$\delta A _ { | | }$ in terms of δϕ and $\delta { P _ { i } }$ as

$$
\begin{array}{l} \delta A _ {| |} = c k _ {| |} \frac {\left(\omega - \omega_ {* p , i}\right) \frac {k _ {\perp} ^ {2}}{\bar {V} _ {A} ^ {2}} - \frac {8 \pi Z _ {i} ^ {2} n _ {i 0}}{c ^ {2} T _ {i 0}} \omega_ {d i}}{k _ {| |} ^ {2} k _ {\perp} ^ {2} + \frac {8 \pi e ^ {2} n _ {e 0}}{c ^ {2} T _ {e 0}} \omega \omega_ {d e} \left(1 - \frac {\omega_ {* p , e}}{\omega}\right)} \delta \phi \\ - c k _ {| |} \frac {\frac {8 \pi Z _ {i} ^ {2} n _ {i 0}}{c ^ {2} T _ {i 0}} \omega_ {d i}}{k _ {| |} ^ {2} k _ {\perp} ^ {2} + \frac {8 \pi e ^ {2} n _ {e 0}}{c ^ {2} T _ {e 0}} \omega \omega_ {d e} \left(1 - \frac {\omega_ {* p , e}}{\omega}\right)} \frac {\delta P _ {i}}{Z _ {i} n _ {i 0}}. \tag {31} \\ \end{array}
$$

Meanwhile, considering equations (2) and (7), we can writeequation (4) as| {z

$$
\delta u _ {| | i} = \underbrace {\frac {Z _ {i}}{m _ {i}} \frac {k _ {| |}}{\omega} \delta \phi} _ {\{I \}} + \underbrace {\frac {1}{m _ {i} n _ {i 0}} \frac {k _ {| |}}{\omega} \delta P _ {i}} _ {\{I I \}} - \underbrace {\frac {Z _ {i}}{c m _ {i}} \left(1 - \frac {\omega_ {* p , i}}{\omega}\right) \delta A _ {| |}} _ {\{I I I \}}. \tag {32}
$$

Substituting equation (31) into equation (32), it is straight-forward to compare the electrostatic contributions (denotedby terms {I} and {II}) with electromagnetic contributions(denoted by term {III}) to find out the validity regime of elec-trostatic approximation. In the limit of $\delta A _ { | | } \to 0$ , we have thefollowing relations:

$$
\left(\omega - \omega_ {* p, i}\right) ^ {2} \ll k _ {| |} ^ {2} V _ {A} ^ {2} \tag {33}
$$

and

$$
\beta_ {i} \ll k _ {\perp} ^ {2} \rho_ {i} ^ {2} \frac {k _ {| |} ^ {2} v _ {t h i} ^ {2}}{\omega_ {d i} (\omega - \omega_ {* p , i})}, \tag {34}
$$

namely, when the low frequency condition (much lower thanAlfvén frequency) and the low $\beta _ { i }$ condition (much smallerthan the threshold βh = k2⊥ρ2i k2||v2thiωdi(ω−ω p,i) ) a $\begin{array} { r } { \beta _ { h } = k _ { \perp } ^ { 2 } \rho _ { i } ^ { 2 } \frac { k _ { | | } ^ { 2 } \nu _ { \mathrm { t h i } } ^ { 2 } } { \omega _ { d i } ( \omega - \omega _ { * p , i } ) } ) } \end{array}$ re satisfied simul-taneously, $\delta A _ { | | }$ related terms can be safely ignored withoutsacrificing much physics accuracy compared to the originalelectromagnetic Landau-fluid model.

# 4.4. Comparison with the drift-kinetic model in uniformplasmas

In order to evaluate the accuracy of Landau resonance in theMAS physics model, it is necessary to compare the analyticdispersion relation in uniform plasmas between the Landau-fluid model with the drift-kinetic model. Dropping the terms  associated with non-uniform plasma equilibrium and ion-FLReffects, equations (1)–(6) reduce to

$$
\frac {\partial}{\partial t} \frac {c}{V _ {A} ^ {2}} \nabla_ {\perp} ^ {2} \delta \phi + \mathbf {b} _ {0} \cdot \nabla \left(\nabla_ {\perp} ^ {2} \delta A _ {| |}\right) = 0, \tag {35}
$$

$$
\frac {\partial \delta A _ {| |}}{\partial t} = - c \mathbf {b} _ {0} \cdot \nabla \delta \phi + \frac {c T _ {e 0}}{e n _ {e 0}} \mathbf {b} _ {0} \cdot \nabla \delta n _ {e} + \frac {c m _ {e}}{e} \sqrt {\frac {\pi}{2}} v _ {\text { the }} | k _ {| |} | \delta u _ {| | e}, \tag {36}
$$

$$
\frac {\partial \delta P _ {i}}{\partial t} + \Gamma_ {i | |} P _ {i 0} \mathbf {b} _ {0} \cdot \nabla \delta u _ {| | i} + n _ {i 0} \frac {2}{\sqrt {\pi}} \sqrt {2} v _ {\mathrm{thi}} | k _ {| |} | \delta T _ {i} = 0, \tag {37}
$$

$$
m _ {i} n _ {i 0} \frac {\partial \delta u _ {| | i}}{\partial t} = - \mathbf {b} _ {0} \cdot \nabla \delta P _ {e} - \mathbf {b} _ {0} \cdot \nabla \delta P _ {i}
$$

$$
- Z _ {i} n _ {i 0} \frac {m _ {e}}{e} \sqrt {\frac {\pi}{2}} v _ {\text { the }} | k _ {| |} | \delta u _ {e | |}, \tag {38}
$$

$$
\frac {\partial \delta n _ {i}}{\partial t} + n _ {i 0} \mathbf {b} _ {0} \cdot \nabla \delta u _ {| | i} = 0, \tag {39}
$$

and

$$
\delta P _ {e} = \delta n _ {e} T _ {e 0}. \tag {40}
$$

Taking the ansatz e−iωt+ik·x and applying the Fourier trans-form: $\partial _ { t } = - i \omega t , \nabla _ { \perp } = i \mathbf { k } _ { \perp }$ ⊥ and $\mathbf { b } _ { 0 } \cdot \nabla = i k _ { | | }$ , the linear dis-persion relation of kinetic Alfvén wave (KAW) based onequations (8)–(10), (35)–(40) is

$$
\left[ \frac {\omega^ {2}}{k _ {| |} ^ {2} V _ {A} ^ {2}} - 1 \right] \left[ R _ {e} ^ {\mathrm{LF}} \left(\xi_ {e}\right) + \frac {T _ {e 0}}{T _ {i 0}} \frac {Z _ {i} ^ {2} n _ {i 0}}{e ^ {2} n _ {e 0}} R _ {i} ^ {\mathrm{LF}} \left(\xi_ {i}\right) \right] = \frac {Z _ {i} ^ {2} n _ {i 0}}{e ^ {2} n _ {e 0}} k _ {\perp} ^ {2} \rho_ {s} ^ {2}, \tag {41}
$$

where $\begin{array} { r } { \rho _ { s } = C _ { s } / \Omega _ { c i } , C _ { s } = \sqrt { T _ { e 0 } / m _ { i } } , \Omega _ { c i } = \frac { Z _ { i } B _ { 0 } } { c m _ { i } } } \end{array}$ , and $V _ { A } =$$B _ { 0 } / \sqrt { 4 \pi n _ { i 0 } m _ { i } } . ~ R _ { e }$ and $R _ { i }$ are the plasma response functionsfor electron and ion species in Landau-fluid

$$
R _ {e} ^ {\mathrm{LF}} \left(\xi_ {e}\right) = \frac {1}{1 - i \sqrt {\frac {\pi}{2}} \left| \xi_ {e} \right|} \tag {42}
$$

and

$$
R _ {i} ^ {\mathrm{LF}} (\xi_ {i}) = \frac {| \xi_ {i} | + i \frac {2}{\sqrt {\pi}}}{- 2 \xi_ {i} ^ {2} | \xi_ {i} | - i \frac {4}{\sqrt {\pi}} \xi_ {i} ^ {2} + \Gamma_ {i | |} | \xi_ {i} | + i \frac {2}{\sqrt {\pi}}}, \tag {43}
$$

where equation (42) is only valid in the regime of $\omega < k _ { | | } \nu _ { \mathrm { t h e } }$due to the fact that the electron inertia term is ignored in theLandau-fluid model.

For comparison, the linear dispersion relation of the drift-kinetic model with both ion and electron species is

$$
\left[ \frac {\omega^ {2}}{k _ {| |} ^ {2} V _ {A} ^ {2}} - 1 \right] \left[ R _ {e} ^ {\mathrm{DK}} \left(\xi_ {e}\right) + \frac {T _ {e 0}}{T _ {i 0}} \frac {Z _ {i} ^ {2} n _ {i 0}}{e ^ {2} n _ {e 0}} R _ {i} ^ {\mathrm{DK}} \left(\xi_ {i}\right) \right] = \frac {Z _ {i} ^ {2} n _ {i 0}}{e ^ {2} n _ {e 0}} k _ {\perp} ^ {2} \rho_ {s} ^ {2}, \tag {44}
$$

where

$$
R _ {e} ^ {\mathrm{DK}} (\xi_ {e}) = 1 + \xi_ {e} Z (\xi_ {e}) \tag {45}
$$

and

$$
R _ {i} ^ {\mathrm{DK}} (\xi_ {i}) = 1 + \xi_ {i} Z (\xi_ {i}), \tag {46}
$$

and the derivation of equation (44) is shown in appendix C.It is seen that in uniform plasmas, the Landau-fluid disper-sion relation equation (41) has the same form as the drift-kinetic model result equation (44), where the differences areonly from the definitions of the plasma response functions $R _ { e }$and $R _ { i }$ . In order to guarantee the accuracy of the Landau res-onance, the coefficients in equations (42) and (43) have beencompared with the benchmarking on the analytic dispersionrelation in uniform plasmas, for example, $\Gamma _ { i | | } = 3$ should beapplied in equation (43) in order to match the drift-kineticresult equation (46) asymptotically in both the $\xi _ { i } \to + \infty$ and$\xi _ { i } \to 0$ regimes [27]. The comparison of $R _ { e }$ and $R _ { i }$ betweenthe Landau-fluid model and drift-kinetic model are shown infigure 3, and it can be seen that the differences are small inthe interested ranges, i.e. the electron adiabatic regime and ioninertia regime.

We list the features of the Landau-fluid model and sev-eral reductions in table 1, of which details are described insections 2 and 4. It is seen that the comprehensive Landau-fluid model is constrained by ideal full-MHD model in thelong wavelength limit, electrostatic ion-fluid model in thelow frequency $\left( \omega \ll \omega _ { A } \right)$ and low-β limit, and drift-kineticmodel with Landau resonance in the uniform plasma limit,which guarantees the reliability of physics model for diversephysics issues with complex polarization features in realisticexperiments.

On the other hand, in order to better delineate the validityregime, the restrictions of the MAS Landau-fluid model areclarified by comparing with a fully gyrokinetic approach suchas LIGKA [24, 59]. In LIGKA code, all plasma species includ-ing thermal ions, thermal electrons and EP ions are describedby using a gyrokinetic model, and the important wave–particleresonance and FOW effects are obtained numerically throughrealistic particle orbit integrals in phase space, which provideaccurate kinetic responses in both the Alfvénic and acous-tic frequency ranges. In addition, LIGKA can also solve the


Table 1. Comparison of the involved physics effects between the comprehensive Landau-fluid model and simplified models from reductionsin various limits.


<table><tr><td>Model</td><td><eq>E \times B</eq> drift compression</td><td>Acoustic compression</td><td>Diamagnetic drift</td><td>Ion-FLR</td><td><eq>\delta E_{||}</eq></td><td>Landau resonance</td><td><eq>\delta A_{||}</eq></td></tr><tr><td>(I) Landau-fluid</td><td>Yes</td><td>Yes</td><td>Ion, electron</td><td>Yes</td><td>Finite</td><td>Ion, electron</td><td>Yes</td></tr><tr><td>(II) Ideal full-MHD</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>Zero</td><td>No</td><td>Yes</td></tr><tr><td>(III) Ideal reduced-MHD</td><td>Yes</td><td>No</td><td>No</td><td>No</td><td>Zero</td><td>No</td><td>Yes</td></tr><tr><td>(IV) Drift reduced-MHD</td><td>Yes</td><td>No</td><td>Ion only</td><td>No</td><td>Zero</td><td>No</td><td>Yes</td></tr><tr><td>(V) Electrostatic ion-fluid</td><td>Yes</td><td>Yes</td><td>Ion only</td><td>Yes</td><td>Finite</td><td>Ion only</td><td>No</td></tr><tr><td>(VI) Uniform drift-kinetic</td><td>No</td><td>Yes</td><td>No</td><td>No</td><td>Finite</td><td>Ion, electron</td><td>Yes</td></tr></table>

SAW and ISW spectra based on the reduced gyrokinetic modelthat uses well-circulating approximation [60], which is suit-able in the Alfvénic frequency range but suffers error in theacoustic frequency range. Compared to a fully gyrokineticapproach, the main physics restrictions of the MAS modelinclude (i) the $\mathrm { E P }$ ions are not considered yet; (ii) the thermalions are described by three-moment equations (3)–(5) wherethe trapped ion and FOW effects are absent and the plasmaresponse deviates from gyrokinetic response in the low fre-quency regime (i.e. the thermal ion magnetic drift frequency$\begin{array} { r } { \omega _ { d i } = - i \frac { c T _ { i 0 } } { Z _ { i } } \frac { \mathbf { b } _ { 0 } \times \mathbf { \boldsymbol { \kappa } } } { B _ { 0 } } \cdot \nabla ) } \end{array}$ ; (iii) the isothermal condition is appliedfor the thermal electron model, which drops the electron tem-perature gradient drive, and other restrictions are the same asfor the thermal ion.

In particular, with the addition of further thermal ion dia-magnetic drifts on top of the model in section 4.4, the responsefunction of three-moment closure in slab geometry has beenderived by equation (13) of [27], which can fit the drift-kineticresponse quantitatively, i.e. equation (12) of [27], and is con-sistent with the corresponding term in the gyrokinetic disper-sion relation that uses well-circulating approximation, e.g. Dfunctions in equation (10) of [22] and equation (1) of [26].Thus, the thermal ion model in MAS can incorporate thediamagnetic drift and parallel ion Landau damping effectsbeing close to gyrokinetic model when the magnetic drift fre-quency of the thermal ion is small, such as in the Alfvénicfrequency range $\omega \sim \omega _ { A } \gg \omega _ { d i }$ , while the thermal ion kineticparticle compression (KPC) terms in the gyrokinetic disper-sion relation, i.e. N and H functions in equation (1) of [26],cannot be fitted by the current MAS model, which require theimplementation of more closures associated with $\omega _ { d i }$ [29] thanthe Hammett–Perkins closure deployed already [27]. In sum-mary, the MAS Landau-fluid model is more appropriate forcomputing spectra in the Alfvénic frequency range that agreewith the gyrokinetic dispersion relation quantitatively, whilethe error associated with $\omega _ { d i }$ is amplified in the acoustic fre-quency range where the parallel ion Landau damping is stillqualitatively valid.

# 5. Numerical benchmarks

In order to present the MAS capabilities for addressing certainplasma problems and to verify the numerical implementation,in this section we carry out MAS benchmark simulations oftypical plasma waves and instabilities.

# 5.1. Normal modes: KAW and ISW with Landau dampingq

There are two branches of normal modes in the linear disper-sion relation of the drift-kinetic model from equation (44):one is the high frequency solution of KAW with $\omega \approx$$k _ { | | } V _ { A } \sqrt { 1 + k _ { \perp } ^ { 2 } \rho _ { s } ^ { 2 } }$ , and the other is the low frequency solu-tion of ISW with $\omega \approx k _ { | | } C _ { s }$ , which is solved from $R _ { e } ^ { \mathrm { D K } } \left( \xi _ { e } \right) +$Te0 Z2i ni02 RDKi (ξi) ≈ 0 with ξe ≪ 1 and ξi ≫ 1 [61]. We compare $\begin{array} { r } { \frac { T _ { e 0 } } { T _ { s } } \frac { Z _ { i } ^ { 2 } n _ { i 0 } } { e ^ { 2 } n \mathcal { A } } R _ { i } ^ { \mathrm { D K } } \left( \xi _ { i } \right) \approx 0 } \end{array}$ $\xi _ { e } \ll 1$T e ni0 e0the KAW and ISW solutions from MAS simulations with drift-kinetic theory, in order to verify that the Landau-fluid modelcan treat the kinetic ion and electron responses accurately inuniform plasmas. The ISW branch is mostly determined bythe response functions in equations (42), (43), (45) and (46),which have been compared in figure 3 showing good agree-ments in the electron adiabatic regime $( \xi _ { e } \ll 1 )$ and ion inertiaregime $( \xi _ { i } \gg 1 )$ , thus it is proven that the Landau-fluid modelis valid for ISW, and so we do not show repetitive numericalsimulations of ISW here. Next, we benchmark the MAS sim-ulation results of KAW branch against the drift-kinetic theory.

Two species cylindrical plasma with uniform magneticfield in the axial direction is applied in the simulation, whichconsists of proton ions and electrons. The following equi-librium and perturbation parameters are fixed in the bench-marks: the magnetic field $B _ { 0 } = 1 . 0 \mathrm { T } .$ , ion and electron tem-peratures- $T _ { i 0 } = T _ { e 0 } = 1 . 0 \mathrm { k e V } .$ , and the parallel wave vector$k _ { | | } = n / R _ { 0 } = 4 . 0 \mathrm { m } ^ { - 1 }$ (where n is the axial mode number,and the cylinder axial length is 2π $R _ { 0 }$ with $R _ { 0 } = 1 . 0 \mathrm { m } )$ . Wethen scan the plasma density in the range of $n _ { i 0 } = n _ { e 0 } \in$$\left[ 1 . 0 \times 1 0 ^ { 1 1 } \mathrm { c m } ^ { - 3 } , 5 . 0 \times 1 0 ^ { 1 5 } \mathrm { c m } ^ { - 3 } \right]$ , and $k _ { \perp } \rho _ { s }$ in the range of[0.01,0.36]. The MAS simulation results of KAW frequencyand damping rate are shown in figures 4(b) and (e), whichagree well with drift-kinetic theory solutions (figures 4(a) and(d)) in most $\beta - k _ { \perp } \rho _ { s }$ domains. It is also seen from figure 4 thatthe KAW damping rate has a much more sensitive dependenceon $k _ { \perp } \rho _ { s }$ compared to the frequency.

The KAW damping rate varies non-monotonically with $\beta$from both drift-kinetic theory and MAS simulation, whichis explained as follows. The KAW parallel phase velocitycan be approximated, i.e. as $\nu _ { p } = \omega / k _ { | | } \approx V _ { A } \sqrt { 1 + k _ { \perp } ^ { 2 } \rho _ { s } ^ { 2 } }$ , thenthe ratios of $\nu _ { p }$ to ion and electron thermal velocities, whichqdetermine the Landau resonance strength, can be estimated by

$$
\xi_ {i} = \frac {v _ {p}}{\sqrt {2} v _ {\mathrm{thi}}} = \sqrt {\frac {1}{\beta_ {i}}} \sqrt {1 + k _ {\perp} ^ {2} \rho_ {s} ^ {2}} \tag {47}
$$

and

$$
\xi_ {e} = \frac {v _ {p}}{\sqrt {2} v _ {\mathrm{the}}} = \sqrt {\frac {1}{\beta_ {e}}} \sqrt {\frac {m _ {e}}{m _ {i}}} \sqrt {1 + k _ {\perp} ^ {2} \rho_ {s} ^ {2}}. \tag {48}
$$

Equations (47) and (48) indicate that the ion and elec-tron Landau dampings favor high- and low-β plasma condi-tions, respectively (i.e. β 1 for $\xi _ { i } \sim 1$ , and $\beta _ { e } \sim m _ { e } / m _ { i }$ for$\xi _ { e } \sim 1 )$ . In figure 4(d) of the drift-kinetic results, the dashedand solid lines correspond to the local maximal damping ofKAW dominated by electron and ion species respectively, andthe magenta circles mark the weakly damped region (i.e. avalley of damping rate variation along β) due to the lack ofresonance condition $k _ { | | } \nu _ { \mathrm { t h i } } \ll \omega \ll k _ { | | } \nu _ { \mathrm { t h e } }$ . When $\beta _ { e }$ gets closeto and smaller than $m _ { e } / m _ { i } ,$ , the high frequency solution ofequation (44) is no longer KAW (which assumes electronadiabatic response dominates) and becomes the inertia Alfvénwave where the parallel phase velocity is greater than $\nu _ { \mathrm { t h e } }$ , asindicated by the region on the left hand side of the dashed linein figure $4 ( d )$ . There are relatively large differences on bothfrequency and damping rate in this $\mathrm { l o w } - \beta$ regime $( \beta _ { e } \sim m _ { e } / m _ { i } )$when comparing MAS simulation results (figures 4(b) and (e))and drift-kinetic theory (figures 4(a) and (d)), because we dropthe electron inertia term in equation (2) of the Landau-fluidmodel and thus remove the trivial inertia Alfvén wave physics.As we expected, the MAS simulations of KAW frequency anddamping rate are consistent with drift-kinetic theory in the $\beta$regime of recent tokamaks (i.e. $\beta _ { e } \sim \beta _ { i } \in [ 0 . 0 0 1 , 0 . 1 ] )$ , whilethe extremely low- and high- $- \beta$ regimes with relatively largediscrepancies are out of scope for a tokamak plasma study.

With regard to practical applications, MAS is able to sim-ulate the mode conversion processes of KAWs [62] in awide β-domain where both electron and ion Landau damp-ing effects are properly taken into account. Furthermore,although ion Landau damping is much weaker than elec-tron Landau damping for KAWs in tokamak plasmas with$\beta \sim 0 . 0 1$ , the KAWs can form the radially bounded statesdue to the geometry effect, such as kinetic beta-induced AE(KBAE) due to geodesic magnetic curvature, which suffersmuch stronger ion Landau damping in the regime of $\omega \sim \omega _ { t i }$$\left( \omega _ { t i } = \sqrt { 2 T _ { i 0 } / m _ { i } } / q / R _ { 0 } \right)$ [22, 59].

# 5.2. Low-n MHD instability: ideal internal kink mode

In section 4.1, we have shown that the MAS Landau-fluidmodel can faithfully cover the ideal full-MHD physics exceptfor fast wave. However, the MHD reduction of the Landau-fluid model still applies separate heat ratios for ion and elec-tron species, which differs from the one-fluid MHD treatmentthat uses a single heat ratio in equations (56) and (58)–(61)of appendix B. The relation of heat ratios between the one-fluid MHD and Landau-fluid reduction in section 4.1 can bededuced from equations (6), (7), (20)–(25) as

$$
\Gamma P _ {0} = P _ {e 0} + \Gamma_ {i \perp} P _ {i 0} = P _ {e 0} + \Gamma_ {i | |} P _ {i 0}, \tag {49}
$$

where $P _ { 0 } = P _ { e 0 } + P _ { i 0 }$ . In equation (49), the unity heat ratio forthe electron is consistent with its isothermal assumption in theLandau-fluid model, and the MHD isotropic condition requires$\Gamma _ { i \perp } = \Gamma _ { i | | }$ . Thus we can adjust $\Gamma _ { i \perp }$ and $\Gamma _ { i | | }$ synchronously inthe MAS simulation to represent an effective Γ of the one-fluidMHD.

MAS has been benchmarked with other kinetic-MHDhybrid and gyrokinetic codes for $m = n = 1$ internal kinkmode in DIII-D shot #141216 [42], and the comparison ofkink growth rate is shown in figure 5. Besides the excellentagreement of cross-code comparison with the nonideal effectsbeing suppressed in all benchmarking codes, the benchmarkshows that kink growth rate scales almost linearly with $\beta ,$which is due to the combination of global pressure gradientdrive and local current gradient drive at the $q = 1$ surface. Themode structures of electrostatic potential δϕ and parallel vec-tor potential $\delta A _ { | | }$ are shown in figure 6, where $\delta \phi$ is domin-ant by the $m = 1$ poloidal harmonic, while $\delta A _ { | | }$ exhibits thelarge $m = 0$ and $m = 2$ sidebands as comparable to the $m = 1$primary poloidal harmonic, which is caused by the ideal MHDconstraint $( \mathrm { i . e . } -  { \mathbf { b } } _ { 0 } \cdot \nabla \delta \phi - ( 1 / c ) \partial _ { t } \delta A _ { | | } = 0 )$ . We then per-form the $\beta$ scan for different Γ values as shown in figure 7,where it is found that the kink growth rates almost remain thesame between $\Gamma = 1$ and $\Gamma = 5 / 3$ . However, when we removeall plasma compressibilities by setting $\Gamma = 0$ , the kink growthrate increases nearly by a factor of two compared to the finite-Γ cases, which indicates the importance of the finite-β effecton internal kink mode that requires the retention of $E \times B$drift compression due to non-uniform magnetic field, parallelsound wave and $\delta B _ { | | }$ modification on the MHD interchangedrive simultaneously, and recent full-MHD theory and sim-ulation also draw similar conclusions [52, 63]. In summary,MAS is capable of simulating macroscopic MHD instabilitywith a Dirichlet boundary condition in the plasma edge, andboth the ideal full-MHD model and comprehensive Landau-fluid model with bulk plasma kinetic effects can be applied.

# 5.3. High-n drift wave instabilities: ITG and KBM

The MAS simulations of drift wave instabilities are carriedout using the Cyclone Base Case (CBC) parameters [64].The $( s - \alpha )$ -like concentric circular geometry is applied with$R _ { 0 } = 8 3 . 5$ cm and $a = 0 . 3 6 R _ { 0 }$ , and the $q = 1 . 4$ rational sur-face is located at $r = 0 . 5 a$ with magnetic shear $s = 0 . 7 8$ .The proton thermal ion $( Z _ { i } = e )$ temperature profile isequal to the thermal electron. At r = 0.5a, $T _ { i 0 } = T _ { e 0 } =$2223 eV, $R _ { 0 } / L _ { T i } = R _ { 0 } / L _ { T e } = 6 . 9 , R _ { 0 } / L _ { n i } = R _ { 0 } / L _ { n e } = 2 . 2$ , and$\eta _ { i } = L _ { n i } / L _ { T i } = 3 . 1 4$ , where $L _ { T }$ and $L _ { n }$ are the scale lengthsof temperature and density, respectively. The magnetic fieldstrength on the magnetic axis is $B _ { a } = 2 . 0 1 \mathrm { ~ T ~ }$ The toroidalmode number $n = 1 0$ is chosen in the simulations corres-ponding to $k _ { \theta } \rho _ { s } = 0 . 2 2$ at $r = 0 . 5$ , and the poloidal harmon-ics $m \in [ 8 , 2 4 ]$ are kept, which are enough to include the res-onant perturbations on each rational surfaces in the radialdomain. To verify the ITG and KBM dispersion relations withformer gyrokinetic simulations [45], we fix the plasma tem-perature and vary the density for the $\beta _ { e }$ scan in the range of$\beta _ { e } \in [ 0 , 0 . 0 2 ]$ ].

It should be pointed out that the thermal ion KPC termhas a complex dependence on $( \omega , \mathbf { k } )$ in the first-principlegyrokinetic model [22, 26, 60], and the effective heat ratios$\Gamma _ { i \perp , | | } \left( \omega , \mathbf { k } \right)$ are no longer constant. Here, we focus on present-ing the MAS simulation capability of ITG and KBM in theLandau-fluid framework, and the constant $\Gamma _ { i | | }$ and $\Gamma _ { i \perp }$ areused for all cases in the $\beta _ { e }$ scan, of which dependencieson $( \omega , \mathbf { k } )$ require more detailed derivations and are out ofthe scope of this paper. Considering that the particle paralleldynamics are much faster than the perpendicular in anisotropicmagnetized plasmas, $\Gamma _ { i | | }$ and $\Gamma _ { i \perp }$ are generally different fromeach other, $\Gamma _ { i | | } = 3$ is chosen for the quantitative correctness ofion parallel Landau damping [27] as confirmed in section 4.4,and we apply the commonly used heat ratio values in the per-pendicular direction, i.e. $\Gamma _ { i \perp } = 1$ and $\Gamma _ { i \perp } = 5 / 3$ , for the fol-lowing simulations of ITG and KBM.

As shown in figure 8(a), MAS simulations using $\Gamma _ { i \perp } =$1 agree well with GTC first-principle results on both ITGand KBM frequencies, while the absence of the collisionlesstrapped electron mode (TEM) branch in MAS is due to the factthat trapped electron dynamics is not yet included in Landau-fluid model. Meanwhile, the $\mathrm { f i n i t e } { \cdot } \beta$ stabilization effect onITG and the onset of KBM are observed in the $\beta _ { e }$ scan with$\Gamma _ { i \perp } = 1$ , as shown in figure 8(b), which are consistent withgyrokinetic simulations [45]. For $\Gamma _ { i \perp } = 5 / 3$ cases, only theKBM branch of $\omega _ { \mathrm { K B M } } \gg \omega _ { d i }$ is unstable, while the ITG branchof ω $\sim \omega _ { d i }$ becomes stable, because $\Gamma _ { i \perp } > 1$ amplifies the$\omega _ { d i }$ related term in equation (3) which effectively stabilizes thelow frequency ITG mode. There are relatively large growthrate differences between MAS and GTC results, which areattributed to trapped electron effects upon ITG [65] and KBM[66], and the fact that the thermal ion KPC term in the gyrokin-etic dispersion relation [22, 26] cannot be fitted by the presentLandau-fluid model in MAS, as illustrated in section 4.

Next we show the mode structures of $\delta \phi$ and $\delta A _ { | | }$for ITG at $\beta _ { e } = 0 . 0 0 2 2$ and KBM at $\beta _ { e } = 0 . 0 2$ infigures 9 and $1 0 ( a ) – ( d )$ . Both ITG and KBM show balloon-ing structure in δϕ and anti-ballooning structure in $\delta A _ { | | }$ . TheITG perturbation exhibits a more obvious ballooning anglethan KBM, which deviates from out-midplane, and the KBMeigenmode structure is close to the ideal ballooning modebeing self-adjointness in the high $\beta _ { e }$ regime. Figure $9 ( e )$ showsthe ITG polarization, where the amplitude of the electrostaticparallel electric field $E _ { | | } ^ { \mathrm { E S } } = - \mathbf { b } _ { 0 } \cdot \bar { \nabla } \delta \phi$ is almost the same asthe net parallel electric field $E _ { | | } ^ { \mathrm { N e t } } = - \mathbf { b } _ { 0 } \cdot \nabla \delta \phi - \left( 1 / c \right) \partial _ { t } \delta A _ { | | } .$ ,which indicates the quasi-electrostatic nature of ITG mode.In contrast, the $E _ { | | } ^ { \mathrm { { N e t } } }$ amplitude is much smaller than $E _ { | | } ^ { \mathrm { E S } }$ forKBM due to the partial cancellation between longitudinaland transverse electric fields as shown in figure $1 0 ( e )$ , whichindicates the KBM polarization is predominantly Alfvénic,i.e. $| E _ { | | } ^ { \mathrm { N e t } } | \sim 0 \ll | E _ { | | } ^ { \mathrm { E S } } |$ . Building on the above linear verific-ations of ITG and KBM, MAS can be applied for studyingion-scale drift wave instabilities in both the electrostatic andelectromagnetic regimes.

# 6. Applications: bulk plasma kinetic effects on AEin DIII-D geometry

Both theory [67–69] and experiment [70] have shown thatthe ideal MHD description of bulk plasmas is incomplete forAE activities, of which kinetic effects can damp AEs andthus determine the EP-driven thresholds, resolve the singu-larity arising from the resonance between MHD modes andAlfvén continua, and form kinetic AEs by trapping KAWsin the local potential well of the Alfvén continuous spec-tra, etc. In this section, we carry out MAS simulation of AEactivities of interest in DIII-D experimental geometry, includ-ing RSAE, TAE, KBAE and beta-induced Alfvén-acoustic     eigenmode (BAAE), in which both the MHD and kinetic  physics are well validated. The parallel and perpendicularheat ratios for the Landau-fluid, full-MHD and reduced-MHDmodels are $\left( \Gamma _ { i | | } , \Gamma _ { i \perp } \right) = ( 3 , 7 / 4 ) , \left( \Gamma _ { i | | } , \Gamma _ { i \perp } \right) = ( 7 / 4 , 7 / 4 )$ and$\left( \Gamma _ { i | | } , \Gamma _ { i \perp } \right) = \left( 0 , 7 / 4 \right)$ , respectively.

We focus on DIII-D shot #159243 with comprehensive dia-gnostics on RSAE and TAE [71], of which the equilibriumat 805 ms has been used for recent V&V studies betweengyrokinetic and kinetic-MHD hybrid codes [72]. The magneticfield geometry, safety factor q, bulk plasma density and tem-perature profiles $( n _ { e } , T _ { e } , T _ { i } )$ are described in figure 3 of [72].The toroidal mode n = 4 continuous spectra of SAW and ISWas well as discrete AEs are shown in figure 11.

# 6.1. RSAE: kinetic effects resolve the MHD singularity arisingfrom Alfvén continuum resonance

RSAE is frequently observed in the NBI heated plasmas inthe presence of a reversed magnetic shear, and the formationmechanism has been well understood theoretically [73–76].At 805 ms of DIII-D shot #159243, RSAE is found as thedominant instability in recent V&V study [72], and is simu-lated by MAS here to clarify the roles of MHD and kineticeffects on RSAE physics. We compute the RSAE mode struc-ture and dispersion relation using hierarchical physics modelsintroduced in sections 2 and 4. Specifically, the ideal reduced-MHD model using slow sound approximation in section 4.2,the ideal full-MHD model in section 4.1, and the Landau-fluidmodel without and with ion FLR terms labeled by {Ion-FLR}in section 2 are used for comparison in order to delineate dif-ferent level physics.

The comparison of n = 4 RSAE mode structure betweenfour models in different levels are shown in figure 12. In thelowest order of MHD physics, all models exhibit that RSAElocates around the $q _ { \mathrm { m i n } } = 2 . 9 4 5$ surface, indicating that MAScan correctly deal with the basic nature of RSAE. Beyondthe MHD physics, we shall show that the bulk plasma kineticeffects have non-trivial influences on the mode structure in thehigher order. At the radial locations where the RSAE reson-ates with the Alfvén continuum (i.e. the intersections betweenRSAE and Alfvén continua in figure 11), the reduced and full-MHD models show unphysical spikes on the mode structurein figures 12(e) and $( f ) .$ , which are due to the MHD singu-larity arising from Alfvén resonance. In the early study ofMHD, the MHD singularity has been avoided by excludingthe Alfvén resonance region from the simulation domain whenit does not affect the AE potential well much [77], however,this method is not valid for our RSAE case. When the kin-etic terms responsible for small scale physics are retained inthe model, such as finite $E _ { | | }$ , Landau damping and ion FLReffects etc, this MHD singularity can be resolved in a phys-ical manner through SAW-KAW mode conversion in the res-onance region, where the mode structures become smooth, asshown in figures 12(g) and (h). Moreover, the KAWs sufferLandau damping and the residual parts (fine scale perturb-ations) superpose on the RSAE in the radial domain abovethe $m = 1 2$ continuum where KAW can propagate. It is alsofound that the ion-FLR effect can enhance KAW perturbationsby comparing figures 12(g) and (h), which is consistent withformer kinetic study [78]. Meanwhile, the bulk plasma kin-etic effects non-perturbatively modify the RSAE 2D poloidalmode structure by breaking the radial symmetry as shownin figures 12(c) and $( d )$ , which is characterized with a tri-angle shape with radial phase variation. On the other hand,the RSAE real frequencies from the four models in figure 12are 60.0 kHz, 60.6 kHz, 62.5 kHz and 62.8 kHz respectively,and the kinetic influences are weak. However, the one-fluidMHD calculations cannot provide the damping rate inform-ation, while the Landau-fluid calculations give the dampingrates $\gamma _ { d } / \omega = - 1 . 8 2 \%$ and $\gamma _ { d } / \omega = - 1 . 6 7 \%$ respectively, byincorporating radiative damping, Landau damping and con-tinuum damping, and the ion-FLR effect on damping rate ismodest consistent with the minor change of mode structure.The n = 4 RSAE mode structures obtained from MHD andLandau-fluid models in figure 12 are consistent with other per-turbative and non-perturbative codes from figures 5 and 6 of[72] respectively, which indicate the reliability of the MAShierarchy physics model and the accuracy of the numericalimplementation.

We then simulate RSAEs from $n = 3$ to $n = 6$ using thecomprehensive Landau-fluid model in section 2, and comparethis with other gyrokinetic and kinetic-MHD hybrid codes in[72] (note that the EP non-perturbative effect on RSAE realfrequency in this shot has been proved to be small). The RSAEreal frequencies from MAS show good agreements with othercodes in figure 13(a), and MAS further gives the damping ratesin figure 13(b), which are ignored by the kinetic-MHD hybridcodes and are difficult to measure in the initial value gyrokin-etic codes. The increase of RSAE frequency with n number"  #in figure 13 can be explained by the following estimation ofRSAE frequency in low-β plasmas:

$$
\omega_ {\mathrm{RSAE}} \approx \left[ \left(\frac {m}{q _ {\min}} - n\right) ^ {2} \frac {V _ {A} ^ {2}}{R _ {0} ^ {2}} + \omega_ {\mathrm{geod}} ^ {2} \right] ^ {1 / 2} + \delta \omega , \tag {50}
$$

![](images/fae2a8ee8808fef78f6f3738517d906300c702ec1b04a102ac8688eed78d3ece.jpg)



Figure 12. The 2D poloidal mode structure of δϕ for n = 4 RSAE using (a) ideal reduced-MHD modelp $( \mathbf { f } = 6 0 . 0 \mathbf { k H z } ) , ( b )$ ideal full-MHDmodel (f = 60.6 kHz), (c) Landau-fluid model without ion-FLR terms only $( f = 6 2 . 5 \mathrm { k H z } , \gamma _ { d } / \omega _ { r } = - 1 . 8 2 \% )$ , and (d) comprehensiveLandau-fluid model $( \mathrm { f } = 6 2 . 8 \mathrm { k H z } , \gamma _ { d } / \omega _ { r } = - 1 . 6 7 \% ) . ( e ) \ – ( h )$ are the corresponding radial structures of each poloidal harmonics.


where $\omega _ { \mathrm { g e o d } } = \sqrt { 2 \Gamma P _ { 0 } / \left( m _ { i } n _ { i 0 } \right) } / R _ { 0 }$ is the geodesic acousticfrequency, and δω represents the deviation of the discreteeigenmode from the reverse shear extreme point of the Alfvéncontinuum. Analogous to the zero-point energy in a quantummechanical system, $\delta \omega$ is determined by toroidicity, fast ion,pressure gradient, etc and has a modest correction on ωRSAE.It has been known that the principal dominant poloidal har-monic m of RSAE satisfies $m - 0 . 5 < n q _ { \mathrm { m i n } } < m \ [ 7 5 ]$ , thus itis straightforward to show that $\omega _ { \mathrm { R S A E } }$ increases with $( n , m ) =$(3, 9) , (4, 12) , (5, 15) , (6, 18) in terms of $q _ { \mathrm { m i n } } = 2 . 9 4 5$ basedon equation (50).

More importantly, equation (50) indicates that $\omega _ { \mathrm { R S A E } }$ relieson $q _ { \mathrm { m i n } }$ sensitively, which commonly exhibits an upward fre-quency sweeping pattern when $q _ { \mathrm { m i n } }$ decreases with time fromexperimental observations $[ 7 1 , 7 3 , 7 4 ]$ . In order to further val-idate our model, we scan the $q _ { \mathrm { m i n } }$ in the range around theexperimental value by adding a small constant $\Delta q$ to the q-profile in the simulation, and $m > n q _ { \mathrm { m i n } }$ is satisfied for all$q _ { \mathrm { m i n } }$ values with $n = 4$ and $m = 1 2$ . It should be pointed outthat the Grad–Shafranov relation breaks when finite $\Delta q$ isinduced without making other modifications on equilibrium,however, this inconsistency is ignorable since $\Delta q / q _ { \mathrm { m i n } } \sim$$O ( 1 0 ^ { - 2 } )$ . The $n = 4$ Alfvén continua and RSAE amplitudesfor the continuously varied $q _ { \mathrm { m i n } }$ are shown in figure $1 4 ( a )$ .As $q _ { \mathrm { m i n } }$ decreases, the extreme point of the $m = 1 2$ con-tinuum upshifts and induces the RSAE to chirp up in fre-quency as shown by the yellow circle lines, and meanwhile theextreme point of the $m = 1 1$ continuum downshifts closely tothe $m = 1 2$ continuum. When $q _ { \mathrm { m i n } }$ decreases below the RSAE-TAE transition threshold $q _ { \mathrm { T A E } } = \left( 2 m - 1 \right) / \left( 2 n \right) = 2 . 8 7 5$ , the$m = 1 1$ and $m = 1 2$ continua begin to merge with each other byexchanging the extreme points, and two TAE gaps form at bothsides of the $q _ { \mathrm { m i n } }$ surface, as shown by the $q _ { \mathrm { m i n } } = 2 . 8 6 5$ case$( q _ { \mathrm { m i n } } < q _ { \mathrm { T A E } } )$ . The corresponding poloidal harmonic struc-tures are shown in figure 14(b), and it can be seen that as $q _ { \mathrm { m i n } }$drops, the amplitude of the sub-dominant $m = 1 1$ harmonicbecomes larger and finally comparable to the principal dom-inant $m = 1 2$ harmonic, which indicates the transition fromRSAE to TAE. So far, the main RSAE physics associated withbulk plasmas have been well validated with important kineticcharacteristics in MAS, including mode structure/dispersionrelation, RSAE-Alfvén continuum interaction/mode conver-sion, and RSAE-TAE transition.

# 6.2. TAE: kinetic effects enable tunneling interaction betweenAlfvén gap mode and continuum

TAE is also routinely observed in fusion experiments, which isformed by toroidicity and magnetic shear in the continuum gapof neighboring poloidal harmonics m and $m + 1$ . In the sameDIII-D shot, the ECE data shows $n = 4 - 6$ TAEs at the sametime with RSAEs [71]. The TAE simulations in this subsectionare performed using the comprehensive Landau-fluid model insection 2.

We first analyze the n = 4 TAE mode structure, frequencyand damping rate as shown in figure 15. In DIII-D plasmas,the TAE exhibits radially global structure that consists of mul-tiple poloidal harmonics. For the $n = 4$ mode, there are mul-tiple TAE eigenstates with discrete frequencies, as shown infigure 11, and the corresponding mode structures are featuredby radial quantum number $p$ varying from 1 to 4, as shownin figure 15. As the $p$ number increases, the TAE real fre-quency (ω ) decreases and the damping rate $( \gamma _ { d } )$ increases, andthe ratios are $\gamma _ { d } / \omega _ { r } = - 1 . 0 7 \% , - 1 . 1 \% , - 2 . 0 4 \% , - 3 . 0 1 \%$ for$p = 1 , 2 , 3 ,$ , 4 respectively. It has been studied analytically [69]and numerically [79, 80] that the bulk plasmas kinetic effectscan lead to the tunneling interaction between TAE and Alfvéncontinuum in the absence of AE-continuum resonance, whichstill results in a superposition of KAW and TAE mode struc-tures. In figures 15(e)–(h), the fine scale structures correspondto KAW perturbations as the tunneling strength between TAEand Alfvén continuum, which increases with $p$ number and isdetermined by the higher order kinetic terms as well as the tun-neling distance between TAE and the nearest SAW continuum.

Next, we choose the $p = 1$ and $p { = } 2 \mathrm { T A E s }$ for the n numberscan, which are weakly damped and observed in experiment[71, 72]. In order to clarify various physics effects on the TAEdispersion relation, the ideal reduced-MHD, drift reduced-MHD, and comprehensive Landau-fluid models are appliedfor comparison in figure 16. All models indicate that both $p = 1$and $p { = } 2 \mathrm { T A E }$ frequencies increase with n number, while thedetailed characteristics and the interpretations of underlyingphysics are listed below:

1. In figure $1 6 ( a )$ , the ideal reduced-MHD results indicatethat the frequency of the $p = 1 ~ \mathrm { T A E }$ branch approachesto a constant as the $n$ number increases, and this constantcorresponds to the high-n ballooning mode theory predic-tion, which requires the separation between the radial scalelengths of plasma equilibrium, TAE envelope and poloidalharmonics.

2. The ideal reduced-MHD Alfvén continua with different nnumbers are compared in figure 16(b), which show thesame TAE gap structure. Thus the increase of TAE fre-quency with n number is completely due to the breaking ofthe scale-length separation condition in the ideal reduced-MHD framework.

![](images/fd318dff366d5cd42a04b5f5bd204452d221a40149446c0e1ae4419205193555.jpg)



Figure 15. The 2D poloidal mode structure of $\delta \phi$ for n = 4 TAE with different radial mode numbers. $( a ) p = 1$ with $f _ { \mathrm { T A E } } = 1 0 6 . 3$ kHz andγ /ωr = 1.07%. $( b ) p = 2$ with $f _ { \mathrm { T A E } } = 8 9 .$ 9 kHz and $\gamma _ { d } / \omega _ { r } = - 1 . 1 \%$ . (c) $p = 3$ with $f _ { \mathrm { T A E } } = 7 9 . 7$ kHz and $\gamma _ { d } / \omega _ { r } = - 2 . 0 4 \% . \left( d \right) p = 4$with $f _ { \mathrm { T A E } } = 7 1 . 7$ kHz and $\gamma _ { d } / \omega _ { r } = - 3 . 0 1 \%$ .


3. The increase of the $p { = } 2 \mathrm { T A E }$ frequency with n number isfaster than the $p = 1 \mathrm { T A E }$ branch as shown in figure 16(a).The $p = 2$ TAE envelope scale-length is shorter thanthe$p = 1 ~ \mathrm { T A E }$ , and it requires narrower poloidal harmonics(corresponding to higher m and n numbers) in order to sat-isfy the scale-length separation condition and approach thefrequency limit predicted by the ballooning mode theory.

4. The drift reduced-MHD simulation of TAE shows a higherfrequency compared to the ideal reduced-MHD simulationfor each n number as shown in figure 16(a), and the fre-quency increase is close to the Alfvén continuum upshift byion diamagnetic frequency $\omega _ { p , i } ^ { * }$ measured from figure 16(c),thus the TAE frequency modification by plasma diamag-netic effect is mainly due to the change of TAE gapstructure.

5. The comprehensive Landau-fluid simulation shows thehighest TAE frequency compared to the ideal and driftreduced-MHD results in figure 16(a), and the frequency dif-ferences come from the plasma compressibility and kineticeffects. As the n number increases, both $p = 1$ and $p = 2$TAE frequencies get closer to the upper continuum of theTAE gap, and consequently enhance the radiative damping.

In order to further elucidate the tunneling mechanismbetween the TAE gap mode and Alfvén continuum, we com-pare the n = 6 and n = 8 TAE mode structures with the sameradial quantum number p = 1 based on the Landau-fluid sim-ulations as shown in figures 17 and 18, where the TAE fre-quencies, radial positions and amplitude contours are plot-ted together with the Alfvén continua. For the $n = 6$ case infigure 17, the radial profile of each poloidal harmonic exhib-its the fine scale perturbation with small amplitude on thetop, because the KAWs are excited at TAE frequency throughtunneling effect in presence of the fourth-order kinetic termssuch as the ion-FLR and finite $E _ { | | }$ . Here, the KAW frequencyand n number are the same with TAE, and the coupling loca-tion associated with $k _ { | | }$ is determined by the KAW dispersionrelation. For comparison, the tunneling effect in the $n = 8$ caseis much stronger than the n = 6 case, along with the higheramplitude of fine scale structure in figure 18 as well as thelarger damping rate in figure 16(a). The main causes can besummarized as:

1. The $n = 8$ TAE frequency is closer to the accumulatingpoints of the upper continuous spectra, which shortens thetunneling distance and then reduces the cut-off loss of KAWenergy.

2. The radial width of the TAE poloidal harmonic of the n = 8case is narrower than the $n = 6$ case, which gives rise to ahigher $k _ { \perp }$ value and increases the kinetic terms such as ion-FLR and finite $E _ { | | }$ for KAW excitation.

3. The amplitude of KAW perturbation is related to the radiat-ive damping strength, namely, a fraction of the TAE energytunnels to the short-wavelength structure so that the kineticdissipations (such as Landau damping) can take place.

In addition, the $n { = } 8 \ \mathrm { T A E { \mathrm { - } } K A W }$ coupling extends to theplasma core region (in the range of $0 . 2 < \sqrt { \psi _ { T } } < 0 . 3 5 )$ withlarge amplitude oscillations, shown in figure 18, which nolonger attributes to the tunneling effect. Instead, the TAEfrequency touches the upper continuous spectra in the coreregion and Alfvén resonance happens, which results in themode conversion and KAW excitation. In the plasma edge$( \sqrt { \psi _ { T } } > 0 . 8 5 )$ , although the m > 39 poloidal harmonics of then = 8 TAE are close to the upper continuum, the KAWs due tothe tunneling interaction or Alfvén resonance are not obvious,because the low edge temperatures weaken the kinetic effects.

# 6.3. KBAE and BAAE: kinetic effects determine theexistences of low-frequency Alfvénic fluctuations

The low frequency AE, KBAE with $\omega \sim \left[ 7 T _ { i } / \left( 2 T _ { e } \right) + \right.$$2 ] ^ { 1 / 2 } C _ { s } / R _ { 0 }$ and BAAE with $\omega \sim C _ { s } / \left( q R _ { 0 } \right)$ in toroidal plas-mas, are also studied using the MAS Landau-fluid simula-tions. In DIII-D discharge # 159243, KBAE and BAAE are notobserved together with RSAE and TAE, since the bulk plasmadamping becomes heavier in the low frequency regime whichexceeds the EP drive and stabilizes the modes. Although EPdrive is not incorporated in this work, MAS is able to analyzethe stable KBAE and BAAE by providing the damping rate,frequency and mode structure in a non-perturbative manner,which could serve as important channels for indirect heatingof bulk plasmas by energetic particles (include α particle). Asshown in figure 11, there exist both n = 4 KBAE and BAAEat the rational surface of $q = 3$ in the frequency regime, beingclose to the theoretical prediction, and the details are explainedas follows.

The BAE gap is generated due to the geodesic magneticcurvature associated with $E \times B$ drift compression in finite- $- \beta$plasmas, which is below the TAE gap as shown in figure 11. Inthe continuous spectra between TAE and BAE gaps, the con-tinuum accumulation point (CAP) at the rational surface with$k _ { | | } \sim 0$ has a finite frequency, which is called BAE-CAP fre-quency as $\omega _ { \mathrm { B A E - C A P } } = \left[ 7 T _ { i } / \left( 2 T _ { e } \right) + 2 \right] ^ { 1 / 2 } C _ { s } / R _ { 0 }$ . When thekinetic effects are incorporated, the continuous SAW spec-tra around BAE CAP are discretized into radially boundedstates, i.e. KBAEs, which are caused by trapping the inwardpropagating KAWs in the continuum potential wells. Infigure 11, a typical KBAE locates in the continuum potentialwell of $m = 1 2 \ \mathrm { S A W }$ , and the mode frequency and dampingrate are $f _ { \mathrm { k b a e } } = 4 6 . 5 \mathrm { k H z }$ and $\gamma _ { d } / \omega _ { r } = - 6 . 1 \% ,$ respectively,which suffers larger bulk plasma damping than RSAE. On theother hand, the center of the BAAE gap is around 10 kHz infigure 11, which is formed due to the coupling of Alfvénicand acoustic continua through geodesic magnetic curvature.Here, the criterion of Alfvénic and acoustic polarizations forthe ideal full-MHD continua in figure 11 is determined bythe maximal amplitude poloidal harmonic among the coupledSAWs and ISWs. It is seen that the upper continuous spectra ofthe BAAE gap only contain the purely acoustic branch whilethe lower ones contain both Alfvénic and acoustic branches,which is consistent with former theory and simulation [81,82]. In the BAAE gap, a discretized BAAE is found abovethe $m = 1 2$ Alfvén continuum with a low frequency of $f _ { \mathrm { b a a e } } =$10 kHz and a large damping rate of $\gamma _ { d } / \omega _ { r } = - 2 5 . 1 \%$ . As tothe experimental relevance, the low-frequency Alfvénic fluc-tuations in the BAAE gap of the Alfvén continuum have beenobserved during sawtooth cycle in ASDEX Upgrade [83],DIII-D [84] and EAST [85] etc, of which frequency increaseswith increasing Te. However, it has been debated for a longtime whether the heavily damped BAAE really exist, andrecent gyrokinetic analyses support the view that the reactive-type KBM instability with $\omega \sim \omega _ { * p , i }$ is responsible for theselow-frequency Alfvén modes [59, 83, 86].

The mode structures and polarizations of KBAE and BAAEare shown in figures 19 and 20, respectively. Both the KBAEand BAAE exhibit weakly ballooning structures in the elec-trostatic potential δϕ, which are dominated by the $m = 1 2$principal poloidal harmonic and $m = 1 1$ and $m = 1 3$ poloidalsidebands with smaller amplitudes. From figure $1 9 ( c ) .$ it isnoted that the peak amplitude of the $m = 1 2$ harmonic ofKBAE deviates from the $q = 3$ rational surface where $k _ { | | } \sim 0 .$ ,which is due to the radial symmetry breaking of the $m = 1 2$continuum potential well above the BAE-CAP frequency asshown in figure 11. For comparison, the peak amplitudeof the $m = 1 2$ harmonic in BAAE is located at the $q = 3$rational surface (i.e. the Alfvénic-acoustic coupling location)as shown in figure 20(c), which is consistent with the res-ults of theory and gyrokinetic simulation in the presence ofnormal magnetic shear. Compared to the $\delta \phi$ structure, theamplitudes of the $m = 1 1$ and $m = 1 3$ poloidal sidebands of$\delta A _ { | | }$ increase and get close to the m = 12 principal poloidalharmonic for both KBAE and BAAE, which are shown infigures 19(c), (d) and 20(c), (d). Moreover, the radial struc-tures of electrostatic parallel electric field $E _ { | | } ^ { \mathrm { E S } } = - \mathbf { b } _ { 0 } \cdot \nabla \delta \phi$and net parallel electric field $E _ { | | } ^ { \mathrm { N e t } } = - \mathbf { b } _ { 0 } \cdot \nabla \delta \ddot { \phi } - \left( 1 / c \right) \partial _ { t } \delta A _ { | | }$ |are shown in figures 19(e) and 20(e) for KBAE and BAAE,respectively. One can see that $| E _ { | | } ^ { \mathrm { N e t } } | \ll | E _ { | | } ^ { \mathrm { E S } } |$ is valid forall poloidal harmonics of KBAE in figure 19(e), indicat-ing the Alfvénic polarization that $\delta \phi$ and $\delta A _ { | | }$ terms in $E _ { | | } ^ { \mathrm { { N e t } } }$ are comparable and mainly cancel with each other. For theBAAE case in figure $2 0 ( e )$ , the Alfvénic polarization (i.e.$| E _ { | | } ^ { \mathrm { N e t } } | \ll | E _ { | | } ^ { \mathrm { E S } } | )$ is only valid for the $m = 1 2$ principal poloidalharmonic, while the $m = 1 1$ and $m = 1 3$ poloidal sidebandsexhibit acoustic polarization since the $| E _ { | | } ^ { \mathrm { N e t } } | \sim | E _ { | | } ^ { \mathrm { E S } } |$ and $\delta A _ { | | }$ effect is weak. This special polarization nature of BAAE isalso discovered by the former MHD [81, 87] and gyrokineticsimulations [82, 88].

Based on MAS simulations, we conclude that the bulkplasma kinetic effects are crucial to the existences of KBAEand BAAE:

1. The formation of discretized KBAE requires high order kin-etic terms beyond the MHD model. Our Landau-fluid modelcovers KBAE physics by keeping the ion-FLR, diamag-netic drift and Landau damping effects consistent with thegyrokinetic model [89–92].

2. Previous gyrokinetic simulations [82, 88] have shown thatthe BAAE in nomenclature [81] suffers severe Landaudamping in the regime of $T _ { i } \sim T _ { e }$ , which is beyond theone-fluid MHD physics. Our Landau-fluid model incorpor-ates the Landau damping physics in the BAAE simulation(recall $\gamma _ { d } / \omega _ { r } = - 2 5 . 1 \% )$ ), and supports recent GFLDR the-ory analysis [93] on the view that BAAE is more difficultto excite than other AEs.

# 7. Summary

In this work, a five-field Landau-fluid eigenvalue code MAShas been developed to analyze bulk plasma stability with kin-etic effects. The formulation of the MAS physics model hasbeen well examined and gauged through comparison with theideal MHD, electrostatic ion-fluid and drift-kinetic models indifferent limits. Meanwhile, MAS is numerically verified andvalidated for the typical reactive- and dissipative-type eigen-modes in fusion plasmas, including internal kink, ITG andKBM. Furthermore, the common AE activities in experiments,such as frequency sweeping of RSAE, radiative damping ofTAE, and low frequency AEs including KBAE and BAAE,have been produced by MAS using the experimental paramet-ers of a well-diagnosed DIII-D shot. The main physical andnumerical features of MAS can be summarized as follows.

1. Broad range of validity regime. The Landau-fluid phys-ics model in MAS can recover ideal full-MHD, electro-static ion-fluid and drift-kinetic models in the limits of longwavelength, electrostatic and uniform plasma, respectively.

2. Bulk plasma kinetic effects. Besides the fundamentalMHD physics, the MAS Landau-fluid physics model fur-ther incorporates various kinetic effects of bulk plasma self-consistently, including ion and electron diamagnetic drifts,ion-FLR, ion and electron Landau resonances and finiteparallel electric field $E _ { | | }$ .

3. Nonperturbative approach. With retaining abundant kin-etic effects, the Landau-fluid equation set can still beapplied to a generalized linear eigenvalue problem for ω,which does not involve the complex ω dependence and hasa numerical convenience similar to MHD models [17, 43].Consequently the eigenmodes are solved nonperturbat-ively with respect to the kinetic terms, which can give thekinetic-determined and kinetic-modified mode structuresdirectly.

4. Experimental geometry. The MAS code is developedbased on realistic experimental geometry using Boozercoordinates, which has simple forms of the Jacobian and${ \bf { B } } _ { 0 }$ field and thus simplifies the physics formulation expan-ded in complex geometry while still capturing all geometryeffects through the metric tensors.

5. Resolve MHD singularity. The MHD singularity arisingfrom the interactions between discretized eigenmodes andcontinuous spectra with either Alfvénic or acoustic polariz-ation, is well-resolved in MAS through keeping the small-scale kinetic terms in the Landau-fluid model, which res-ults in smooth mode structures at the interaction locationrather than the spikes in traditional MHD calculation. Thus,MAS can properly address the bulk plasma damping effectson AEs in a physical manner, namely, continuum damping,Landau damping and radiative damping.

6. Wide and practical applications for fusion plasma prob-lems. MAS has been successfully benchmarked and val-idated for the Landau damping of normal modes (e.g.KAW and ISW), the macroscopic MHD modes (e.g. kink),the microscopic drift-wave instabilities in low- and high-βregimes (e.g. ITG and KBM), and typical AEs (e.g. RSAE,TAE, KBAE and BAAE) with different polarizations whichare widely observed in experiments.

7. Well-circulating limit for bulk plasma. The momentequations in the Landau-fluid model approximate the bulkplasma dynamics in the well-circulating limit, which ismore accurate for a high aspect-ratio device with a largefraction of passing particles.

We present the physics model, numerical scheme, verific-ations and validations of the MAS code systematically, asthe demonstration of an efficient tool for analyzing plasmaactivities in theoretical and experimental applications. TheMAS code and data in this work are available for collabor-ative communication, please contact the first two authors formore details. Although MAS is capable of describing manyion-scale waves and instabilities with essential kinetic effects,it still lacks the trapped particle effects of bulk plasma suchas neoclassical inertia [86] and TEM drive [94], which can beimportant in the regimes of low frequency (i.e. close to thermalion magnetic drift frequency ω $\sim \omega _ { d i } )$ and low aspect-ratio. Onthe other hand, the EP resonance associated to curvature driftis necessary for AE excitations, of which response functionwith important FLR and FOW effects cannot be easily fittedby the Landau closure technique. Thus, in general, EP dynam-ics require a gyrokinetic treatment with high fidelity [22, 24].We plan to extend the MAS formulation to include trappedthermal particle and EP dynamics in future studies, and at thesame time keep the computational advantage of high efficiencywith these upgrades.

# Acknowledgments

This work is supported by the National MCF EnergyR&D Program under Grant Nos. 2018YFE0304100 and2017YFE0301300; National Natural Science Foundation ofChina under Grant Nos. 12275351, 11905290 and 11835016;and the start-up funding of the Institute of Physics, ChineseAcademy of Sciences under Grant No. Y9K5011R21. Wewould like to thank Liu Chen, Xiaogang Wang, GuoyongFu, Zhixin Lu, Wei Chen, Zhiyong Qiu, Zhengxiong Wang,Jiquan Li, Huishan Cai, Zhibin Guo, Ruirui Ma and GuillaumeBrochard for useful discussions.

# Appendix A. The orientation convention of thebasis vector in Boozer coordinates

MAS uses the right-handed Boozer coordinates $( \psi , \theta , \zeta )$ , ofwhich the contravariant basis vectors satisfy $\nabla \psi \times \nabla \theta \cdot \nabla \zeta =$$J ^ { - 1 } > 0$ . Specifically, ψ is orthogonal to the magnetic fluxsurface and always points to the edge, ∇ζ is chosen to be alongthe co-current direction (same as the toroidal plasma current$I _ { p }$ direction), and the ∇θ direction can then be determined bythe right-handed rule. Each combination of contravariant basisvector directions is shown in figure 21, and the EFIT coordin-ates $( R , \phi , Z )$ (right-handed cylindrical coordinates) are shownas the frame of reference.

![](images/1fa133bab63bff84216958fb26f768a92c23edd86d1977975da5655037495b92.jpg)


![](images/f6bdbe1583792fe7bb7ca16959ac292b1b999058aa58765ca0eff6cf0ac3fa01.jpg)



Figure 21. The reference right-handed cylindrical coordinates $( R , \phi , Z )$ in EFIT are shown by the grey color, where the unit vector $\hat { \phi }$ isalong the counter-clockwise direction from the top view of the tokamak. (a) $I _ { p }$ and $\nabla \zeta$ are opposite to the direction of $\hat { \phi } ,$ , and $\nabla \theta$ is alongthe counter-clockwise direction in the poloidal plane.   $( b ) I _ { p }$ and $\nabla \zeta$ are along the direction of $\hat { \phi } ,$ , and θ is along the clockwise direction inthe poloidal plane.


# Appendix B. Ideal full-MHD equations in$\left( \delta \phi , \delta A _ { | | } , \delta B _ { | | } \right)$ potentials

The one-fluid MHD model using electromagnetic fields    $\mathbf { ( E , B ) }$ has been widely applied to describe the bulk plasma dynam-ics in many fluid and fluid-kinetic hybrid codes. It is useful tomap the classic ideal full-MHD equation set using (E, B) fieldsto the form using $\left( \delta \phi , \delta A _ { | | } , \delta B _ { | | } \right)$ potentials, which could con-nect our Landau-fluid model and ideal full-MHD model. Let usstart from the linearized ideal full-MHD equation set in termsof (E, B)

$$
\rho_ {0} \frac {\partial \delta \mathbf {u}}{\partial t} = - \nabla \delta P + \frac {1}{c} \delta \mathbf {J} \times \mathbf {B} _ {0} + \frac {1}{c} \mathbf {J} _ {0} \times \delta \mathbf {B}, \tag {51}
$$

$$
\nabla \times \delta \mathbf {B} = \frac {4 \pi}{c} \delta \mathbf {J}, \tag {52}
$$

$$
\frac {\partial \delta \mathbf {B}}{\partial t} = - c \nabla \times \delta \mathbf {E} \tag {53}
$$

$$
\delta \mathbf {E} + \frac {1}{c} \delta \mathbf {u} \times \mathbf {B} _ {0} = 0, \tag {54}
$$

$$
\frac {\partial \delta P}{\partial t} = - \mathbf {v} \cdot \nabla P _ {0} - \Gamma P _ {0} \nabla \cdot \mathbf {v}, \tag {55}
$$

where δu is the MHD perturbed velocity, $\rho _ { 0 } = n _ { i 0 } m _ { i }$ is theplasma mass density, Γ is the one-fluid MHD heat ratio, $P _ { 0 } =$$P _ { e 0 } + P _ { i 0 }$ and $\delta P = \delta P _ { e } + \delta P _ { i }$ are the total equilibrium and per-turbed pressures, $\mathbf { J } _ { 0 }$ and $\delta \mathbf { J }$ are the equilibrium and perturbedcurrents, $\mathbf { B } _ { 0 }$ and δB are the equilibrium and perturbed mag-netic fields, and δE is the perturbed electric field.

Using equation (54) and the definition $\delta { \bf E } = - \nabla \delta \phi -$$\mathbf { \Pi } \left( 1 / c \right) \partial _ { t } \delta \mathbf { A }$ , we can derive the parallel Ohm’s law straightfor-wardly, which serves as the dynamic equation for $\delta A _ { | | }$

$$
\frac {\partial \delta A _ {| |}}{\partial t} = - c \mathbf {b} _ {0} \cdot \nabla \delta \phi . \tag {56}
$$

Meanwhile, we can decompose the MHD velocity into theelectrostatic and inductive parts of perpendicular $\mathbf { E } \times \mathbf { B }$ driftand the parallel motion

$$
\delta \mathbf {u} = \frac {c \mathbf {b} _ {0} \times \nabla_ {\perp} \delta \phi}{B _ {0}} + \frac {1}{B _ {0}} \mathbf {b} _ {0} \times \frac {\partial \delta \mathbf {A} _ {\perp}}{\partial t} + \delta u _ {| |} \mathbf {b} _ {0}. \tag {57}
$$

The unstable MHD modes in strongly magnetized plasmasare commonly characterized by the mode structures elong-ated along $\mathbf { B } _ { 0 }$ field lines with $k _ { | | } \ll k _ { \perp }$ , then the approxim-ations $\nabla \times \left( \delta A _ { | | } \mathbf { b } _ { 0 } \right) \approx \delta \mathbf { B } _ { \perp }$ and $\nabla \times \delta \mathbf { A } _ { \perp }$ ~ $\delta B _ { | | } \mathbf { b } _ { 0 }$ are validfor most plasma regimes of interest. Following [75, 76], wecan derive the coupled equations for $\delta \phi , \delta B _ { | | }$ and $\delta u _ { | | }$ bytaking the proper projections of equation (51) while consid-ering equation (57). First, we operate $\nabla \cdot \left[ \left( \pmb { b _ { 0 } } / B _ { 0 } \right) \times \cdots \right]$ onboth sides of equation (51), and yield the ideal MHD vorticityequation as the dynamic equation for $\delta \phi$

$$
\begin{array}{l} \frac {\partial}{\partial t} \nabla \cdot \left(\frac {c}{V _ {A} ^ {2}} \nabla_ {\perp} \delta \phi\right) + \mathbf {B} _ {0} \cdot \nabla \left[ \frac {1}{B _ {0} ^ {2}} \nabla \cdot \left(B _ {0} \nabla_ {\perp} \delta A _ {| |}\right) \right] \\ - 8 \pi \nabla \delta P \cdot \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}} - \frac {4 \pi}{c} \delta \mathbf {B} \cdot \nabla \left(\frac {J _ {| | 0}}{B _ {0}}\right) = 0. \tag {58} \\ \end{array}
$$

Next, by taking $\nabla _ { \perp } \times [ B _ { 0 } \times \cdots ]$ on equation (51), we have thedynamic equation for $\delta B _ { | | }$

$$
\frac {1}{V _ {A} ^ {2}} \frac {\partial^ {2} \delta B _ {| |}}{\partial t ^ {2}} = \frac {4 \pi}{B _ {0}} \nabla_ {\perp} ^ {2} \delta P + \nabla_ {\perp} ^ {2} \delta B _ {| |}, \tag {59}
$$

where the inertia term on the LHS of equation (59) contributesto the high frequency CAWs and is often omitted in the lowfrequency regime $\omega \ll \Omega _ { c i } .$ It should also be pointed out thatthe higher order terms in $k _ { | | } / k _ { \perp }$ are omitted in equations (58)and (59). The plasma parallel momentum equation remains thesame with the classic ideal full-MHD model, which is derivedby taking the dot product between equation (51) and the unitvector of magnetic field ${ \bf b } _ { 0 }$

$$
\rho_ {0} \frac {\partial \delta u _ {| |}}{\partial t} = - \mathbf {b} _ {0} \cdot \nabla \delta P - \frac {\delta \mathbf {B}}{B _ {0}} \cdot \nabla P _ {0}, \tag {60}
$$

where we also use the equilibrium force balance $\nabla P _ { 0 } =$$\frac { 1 } { c } \mathbf { J } _ { 0 } \times \mathbf { B } _ { 0 }$ to derive above form. Substituting equation (57) intoequation (55), the MHD pressure equation in terms of poten-tials can be expressed as

$$
\begin{array}{l} \frac {\partial \delta P}{\partial t} = - \frac {c \mathbf {b} _ {0} \times \nabla \delta \phi}{B _ {0}} \cdot \nabla P _ {0} - 2 \Gamma P _ {0} c \nabla \delta \phi \cdot \frac {\mathbf {b} _ {0} \times \boldsymbol {\kappa}}{B _ {0}} \\ + \Gamma P _ {0} \frac {1}{B _ {0}} \frac {\partial \delta B _ {| |}}{\partial t} - \Gamma P _ {0} \mathbf {B} _ {0} \cdot \nabla \left(\frac {\delta u _ {| |}}{B _ {0}}\right), \tag {61} \\ \end{array}
$$

where we have dropped the term $\begin{array} { r } { - \frac { 1 } { B _ { 0 } } \mathbf { b } _ { 0 } \times \frac { \partial \delta \mathbf { A } _ { \perp } } { \partial t } \cdot \nabla P _ { 0 } } \end{array}$ B ∂δA⊥ P on theRHS of equation (61), as the convection is mainly caused  by the slow modes characterized with $| c \nabla _ { \perp } \delta \phi | \gg | \partial _ { t } \delta \mathbf { A } _ { \perp } |$in strongly magnetized plasmas. Equations (56) and (58)–(61) consist of a closed equation set as an ideal full-MHDframework in terms of potentials $\left( \delta \phi , \delta A _ { | | } , \delta B _ { | | } \right)$ . Note thatequation (59) reduces to the perpendicular force balance rela-tion $4 \pi \delta P + \delta B _ { | | } B _ { 0 } = 0$ by removing the undesired fast wave(i.e. the inertia term), which has been considered in the deriv-ation of the interchange term in equation (58) [76] and gives  the leading $\delta \boldsymbol { B } _ { | | }$ effect implicitly, i.e. drift reversal cancellation[44, 45]. Thus equation (59) is redundant and can be dropped.Meanwhile the $\delta B _ { | | }$ | term in equation (61) is $O \left( \beta \right)$ order smalland can also be dropped, then we can arrive at the $\left( \delta \phi , \delta A _ { | | } \right)$form in section 4.1.

Next we show a simple benchmark of the above potentialform of MHD equation set against the analytic dispersion rela-tion in the uniform plasma limit. By removing the equilibriumnon-uniformities, the MHD shear Alfvén wave can be derivedusing equations (56) and (58) as

$$
\omega^ {2} = k _ {| |} ^ {2} V _ {A} ^ {2}, \tag {62}
$$

and the MHD slow and fast wave branches can be obtained t from equations (59)–(61) as

$$
\omega^ {2} = \frac {k ^ {2} C _ {s} ^ {2} + k _ {\perp} ^ {2} V _ {A} ^ {2}}{2} \left[ 1 \pm \sqrt {1 - \frac {4 k _ {\perp} ^ {2} k _ {| |} ^ {2} C _ {s} ^ {2} V _ {A} ^ {2}}{\left(k ^ {2} C _ {s} ^ {2} + k _ {\perp} ^ {2} V _ {A} ^ {2}\right) ^ {2}}} \right], \tag {63}
$$

where $C _ { s } = \sqrt { \Gamma P _ { 0 } / \rho _ { 0 } }$ . Comparing equations (62) and (63)with the results from the classic MHD model using (E, B)fields [53], it is seen that the analytic dispersion relations ofpotential form are valid in the regime of   $k _ { | | } \ll k _ { \perp }$ , which isconsistent with the assumption made for the derivations ofmodel equations of potential form.

Hence, the MHD equations in terms of potentials$\left( \delta \phi , \delta A _ { | | } , \delta B _ { | | } \right)$ , equations (56), (58)–(61), can be used tocompare to the comprehensive Landau-fluid model or otheradvanced models using potentials straightforwardly for val-idating simulation results and delineating the new physicseffects.

# Appendix C. Plasma dispersion relation using thedrift-kinetic model

Here, we briefly explain the derivation of the drift-kineticdispersion relation equation (44). In uniform plasmas andmagnetic field, the drift-kinetic equation for each particle spe-cies is

$$
\left(\frac {\partial}{\partial t} + v _ {| |} \mathbf {b} _ {0} \cdot \nabla\right) \delta f _ {\alpha} = \frac {Z _ {\alpha}}{m _ {\alpha}} \left(\mathbf {b} _ {0} \cdot \nabla \delta \phi + \frac {1}{c} \frac {\partial \delta A _ {| |}}{\partial t}\right) \frac {\partial f _ {\alpha 0}}{\partial v _ {| |}}, \tag {64}
$$

where the subscript $\alpha = i ,$ e stands for the ion and electron spe-cies, $m _ { \alpha } , Z _ { \alpha }$ and $\nu _ { | | }$ represent particle mass, charge and par-allel velocity, respectively. Considering $\begin{array} { r } { \delta n _ { \alpha } = \int \mathbf { d v } \delta f _ { o } } \end{array}$ and$\begin{array} { r } { n _ { \alpha 0 } \delta u _ { | | \alpha } = \int \mathbf { d v } \nu _ { | | } \delta f _ { \alpha } } \end{array}$ , equations (8), (9) and (64) form a closed linear system of drift kinetic model in uniform plas-mas. Applying the Fourier transforms $\partial _ { t } \to - i \omega$ and ${ \bf b } _ { 0 } \cdot \nabla \to$$i k _ { | | } ,$ , and substituting the Maxwellian equilibrium distribution  $\begin{array} { r } { f _ { \alpha 0 } = n _ { \alpha 0 } \left( \frac { m _ { \alpha } } { 2 \pi T _ { \alpha 0 } } \right) ^ { 3 / 2 } e x p \bigg ( - \frac { m _ { \alpha } v _ { | | } ^ { 2 } + 2 \mu B _ { 0 } } { 2 T _ { \alpha 0 } } \bigg ) } \end{array}$ into equation (64),the perturbed distribution $\bar { \delta } f _ { \alpha }$ can be solved as

$$
\delta f _ {\alpha} = \frac {Z _ {\alpha}}{T _ {\alpha 0}} \left(\frac {k _ {| |} v _ {| |}}{\omega - k _ {| |} v _ {| |}}\right) \left(\delta \phi - \frac {1}{c} \frac {\omega}{k _ {| |}} \delta A _ {| |}\right) f _ {\alpha 0}. \tag {65}
$$

The corresponding $\delta n _ { \alpha }$ and $\delta u _ { | | \alpha }$ are then calculated by integ-rating equation (65) over the velocity space

$$
\delta n _ {\alpha} = - \frac {Z _ {\alpha} n _ {\alpha 0}}{T _ {\alpha 0}} \left(\delta \phi - \frac {1}{c} \frac {\omega}{k _ {| |}} \delta A _ {| |}\right) [ 1 + \xi_ {\alpha} Z (\xi_ {\alpha}) ] \tag {66}
$$

and

$$
\delta u _ {| | \alpha} = - \frac {Z _ {\alpha}}{T _ {\alpha 0}} \frac {\omega}{k _ {| |}} \left(\delta \phi - \frac {1}{c} \frac {\omega}{k _ {| |}} \delta A _ {| |}\right) [ 1 + \xi_ {\alpha} Z (\xi_ {\alpha}) ], \tag {67}
$$

where $\xi _ { \alpha } = \omega / \left( \sqrt { 2 } k _ { | | } \nu _ { t h \alpha } \right) , \nu _ { t h \alpha } = \sqrt { T _ { \alpha 0 } / m _ { \alpha } }$ is the thermalspeed, and $\begin{array} { r } { Z ( \xi _ { \alpha } ) = \frac { 1 } { \sqrt { \pi } } \int _ { - \infty } ^ { + \infty } \frac { e x p ( - t ^ { 2 } ) } { t - \xi _ { \alpha } } } \end{array}$ dt is the plasma dis-equations (8) and (9) and after some algebra, we can arrive at the desired equation for the linear dispersion relation of thedrift-kinetic model, i.e.

$$
\begin{array}{l} \left[ \frac {\omega^ {2}}{k _ {| |} ^ {2} V _ {A} ^ {2}} - 1 \right] \left[ 1 + \xi_ {e} Z (\xi_ {e}) + \frac {T _ {e 0}}{T _ {i 0}} \frac {Z _ {i} ^ {2} n _ {i 0}}{e ^ {2} n _ {e 0}} (1 + \xi_ {i} Z (\xi_ {i})) \right] \\ = \frac {Z _ {i} ^ {2} n _ {i 0}}{e ^ {2} n _ {e 0}} k _ {\perp} ^ {2} \rho_ {s} ^ {2}. \tag {68} \\ \end{array}
$$

It is seen that the SAW and ISW are coupled through finite$k _ { \perp } ^ { 2 } \rho _ { s } ^ { 2 }$ and decoupled in the long wavelength limit of $k _ { \perp } ^ { 2 } \rho _ { s } ^ { 2 } \to 0$ .

# ORCID iDs

W.L. Zhang  https://orcid.org/0000-0002-7136-2119

G. Dong  https://orcid.org/0000-0002-7734-3736

C. Liu  https://orcid.org/0000-0002-6747-955X

G. Meng  https://orcid.org/0000-0002-0969-733X

# References



[1] Hender T.C. et al 2007 Progress in the ITER physicsbasis—Chapter 3: MHD stability, operational limits anddisruptions Nucl. Fusion 47 S128





[2] Doyle E.J. et al 2007 Progress in the ITER physicsbasis—Chapter 2: plasma confinement and transport Nucl.Fusion 47 S18





[3] Lin Z., Hahm T.S., Lee W.W., Tang W.M. and White R.B.1998 Turbulent transport reduction by zonal flows:massively parallel simulations Science 281 1835





[4] Fasoli A. et al 2007 Progress in the ITER physicsbasis—Chapter 5: physics of energetic ions Nucl. Fusion47 S264





[5] Heidbrink W.W. 2008 Basic physics of Alfvén instabilitiesdriven by energetic particles in toroidally confined plasmasPhys. Plasmas 15 055501





[6] Heidbrink W.W. and White R.B. 2020 Mechanisms ofenergetic-particle transport in magnetically confinedplasmas Phys. Plasmas 27 030901





[7] Troyon F., Gruber R., Saurenmann H., Semenzato S. andSucci S. 1984 MHD limits to plasma confinement PlasmaPhys. Control. Fusion 26 209





[8] Kadomtsev B.B. 1975 Disruptive instability in tokamaks Sov.J. Plasma Phys. 1 389 (available at: www.osti.gov/biblio/7147025)





[9] Qu W.X. and Callen J.D. 1985 Nonlinear growth of a singleneoclassical MHD tearing mode in a tokamak Report No.UWPR 85-5 (University of Wisconsin)





[10] Horton W. 1999 Drift waves and transport Rev. Mod. Phys.71 735





[11] Fu G.Y. and van Dam J.W. 1989 Excitation of thetoroidicity-induced shear Alfvén eigenmode by fusion alphaparticles in an ignited tokamak Phys. Fluids B 1 1949





[12] Cheng C.Z. 1992 Kinetic extensions ofmagnetohydrodynamics for axisymmetric toroidal plasmasPhys. Rep. 211 1





[13] Chen L., White R.B. and Rosenbluth M.N. 1984 Excitation ofinternal kink modes by trapped energetic beam ions Phys.Rev. Lett. 52 1122





[14] Zonca F. and Chen L. 2000 Destabilization of energeticparticle modes by localized particle sources Phys. Plasmas7 4600





[15] Fasoli A., Brunner S., Cooper W.A., Graves J.P., Ricci P.,Sauter O. and Villard L. 2016 Computational challenges inmagnetic-confinement fusion physics Nat. Phys.12 411





[16] Cheng C.Z. and Chance M.S. 1987 NOVA: a nonvariationalcode for solving the MHD stability of axisymmetrictoroidal plasmas J. Comput. Phys. 71 124–46





[17] Kerner W., Goedbloed J.P., Huysmans G.T.A., Poedts S. andSchwarz E. 1998 CASTOR: normal-mode analysis ofresistive MHD plasmas J. Comput. Phys. 142 271





[18] Bondeson A., Vlad G. and Lütjens H. 1992 Resistive toroidalstability of internal kink modes in circular and shapedtokamaks Phys. Fluids B 4 1889





[19] Wilson H.R., Snyder P.B., Huysmans G.T.A. and Miller R.L.2002 Numerical studies of edge localized instabilities intokamaks Phys. Plasmas 9 1277





[20] Borba D. and Kerner W. 1999 CASTOR-K: stability analysisof Alfvén eigenmodes in the presence of energetic ions intokamaks J. Comput. Phys. 153 101





[21] Liu Y., Chu M.S., Chapman I.T. and Hender T.C. 2008Toroidal self-consistent modeling of drift kinetic effects onthe resistive wall mode Phys. Plasmas 15 112503





[22] Zonca F., Chen L. and Santoro R.A. 1996 Kinetic theory oflow-frequency Alfvén modes in tokamaks Plasma Phys.Control. Fusion 38 2011





[23] Chavdarovski I. and Zonca F. 2009 Effects of trapped particledynamics on the structures of a low-frequency shear Alfvéncontinuous spectrum Plasma Phys. Control. Fusion51 115001





[24] Lauber P., Günter S., Könies A. and Pinches S.D. 2007LIGKA: a linear gyrokinetic code for the description of





background kinetic and fast particle effects on the MHDstability in tokamaks J. Comput. Phys. 226 447





[25] Lauber P. and Günter S. 2008 Damping and drive oflow-frequency modes in tokamak plasmas Nucl. Fusion48 084002





[26] Lauber P. et al 2009 Kinetic Alfvén eigenmodes at ASDEXUpgrade Plasma Phys. Control. Fusion 51 124009





[27] Hammett G.W. and Perkins F.W. 1990 Fluid moment modelsfor Landau damping with application to theion-temperature-gradient instability Phys. Rev. Lett.64 3019





[28] Dimits A.M., Joseph I. and Umansky M.V. 2014 A fastnon-Fourier method for Landau-fluid operators Phys.Plasmas 21 055907





[29] Snyder P.B. and Hammett G.W. 2001 A Landau fluid modelfor electromagnetic plasma microturbulence Phys. Plasmas8 3199





[30] Ma C.H. and Xu X.Q. 2016 Global kinetic ballooning modesimulations in BOUT++ Nucl. Fusion 57 016002





[31] Varela J., Spong D.A. and Garcia L. 2017 Analysis of Alfvéneigenmode destabilization by energetic particles in LargeHelical Device using a Landau-closure model Nucl. Fusion57 046018





[32] Spong D.A. 2013 Simulation of Alfvén frequency cascademodes in reversed shear-discharges using a Landau-closuremodel Nucl. Fusion 53 053008





[33] Connor J.W., Hastie R.J. and Taylor J.B. 1979 High modenumber stability of an axisymmetric toroidal plasma Proc.R. Soc. A 365 1–17





[34] Zonca F. and Chen L. 2014 Theory on excitations of driftAlfvén waves by energetic particles. II. The generalfishbone-like dispersion relation Phys. Plasmas 21 072121





[35] Li Y., Hu S., Zheng W. and Xiao Y. 2020 Drift Alfvénenergetic particle stability with circulating particles Phys.Plasmas 27 062505





[36] Falessi M.V., Carlevaro N., Fusco V., Vlad G. and Zonca F.2019 Shear Alfvén and acoustic continuum in generalaxisymmetric toroidal geometry Phys. Plasmas 26 082502





[37] Falessi M.V., Carlevaro N., Fusco V., Giovannozzi E.,Lauber P., Vlad G. and Zonca F. 2020 On the polarization ofshear Alfvén and acoustic continuous spectra in toroidalplasmas J. Plasma Phys. 86 845860501





[38] Holod I., Zhang W.L., Xiao Y. and Lin Z. 2009Electromagnetic formulation of global gyrokinetic particlesimulation in toroidal geometry Phys. Plasmas 16 122307





[39] Bao J., Liu D. and Lin Z. 2017 A conservative scheme of driftkinetic electrons for gyrokinetic simulation of kinetic-MHDprocesses in toroidal plasmas Phys. Plasmas 24 102516





[40] Bao J., Zhang W.L., Li D. and Lin Z. 2021 Effects of plasmadiamagnetic drift on Alfvén continua and discreteeigenmodes in tokamaks J. Fusion Energy 39 382





[41] Zhao N. et al 2021 Multiple Alfvén eigenmodes induced byenergetic electrons and nonlinear mode couplings in EASTradio-frequency heated H-mode plasmas Nucl. Fusion61 046013





[42] Brochard G. et al 2022 Verification and validation of lineargyrokinetic and kinetic-MHD simulations for internal kinkinstability in DIII-D tokamak Nucl. Fusion 62 036021





[43] Xie H.-S. and Xiao Y. 2015 Parallel equilibrium current effecton existence of reversed shear Alfvén eigenmodes Phys.Plasmas 22 022518





[44] Joiner N., Hirose A. and Dorland W. 2010 Parallel magneticfield perturbations in gyrokinetic simulations Phys. Plasmas17 072104





[45] Dong G., Bao J., Bhattacharjee A., Brizard A., Lin Z. andPorazik P. 2017 Gyrokinetic particle simulations of theeffects of compressional magnetic perturbations ondrift-Alfvénic instabilities in tokamaks Phys. Plasmas24 081205





[46] Choi G.J. et al 2021 Gyrokinetic simulation of low-frequencyAlfvénic modes in DIII-D tokamak Nucl. Fusion 61 066007





[47] Jardin S. 2010 Computational Methods in Plasma Physics(Boca Raton, FL: CRC press)





[48] Hazeltine R.D. and Meiss J.D. 2003 Plasma Confinement(New York: Dover) ch 6





[49] Braginskii S.I. 1965 Transport properties in a plasma Reviewsof Plasma Physics vol 1, ed M.A. Leontovish (New York:Consultants Bureau) p 205





[50] Boozer A.H. 1981 Plasma equilibrium with rational magneticsurfaces Phys. Fluids 24 1999





[51] White R.B. 2013 Theory of Toroidally Confined Plasmas(Singapore: The World Scientific)





[52] Graves J.P., Zullino D., Brunetti D., Lanthaler S. andWahlberg C. 2019 Reduced models for parallel magneticfield fluctuations and their impact on pressure gradientdriven MHD instabilities in axisymmetric toroidal plasmasPlasma Phys. Control. Fusion 61 104003





[53] Freidberg J.P. 2014 Ideal MHD (Cambridge: CambridgeUniversity Press) pp 377–8





[54] Chu M.S., Greene J.M., Lao L.L., Turnbull A.D. andChance M.S. 1992 A numerical study of the high-n shearAlfvén spectrum gap and the high-n gap mode Phys. FluidsB 4 3713





[55] Schnack D.D. et al 2006 Computational modeling of fullyionized magnetized plasmas using the fluid approximationPhys. Plasmas 13 058103





[56] Deng W., Lin Z. and Holod I. 2012 Gyrokinetic simulationmodel for kinetic magnetohydrodynamic processes inmagnetized plasmas Nucl. Fusion 52 023005





[57] Wang Z.X., Lin Z., Holod I., Heidbrink W.W., Tobias B., VanZeeland M. and Austin M.E. 2013 Radial localization oftoroidicity-induced Alfvén eigenmodes Phys. Rev. Lett.111 145003





[58] Garbet X. et al 2001 Global simulations of ion turbulence withmagnetic shear reversal Phys. Plasmas 8 2793





[59] Lauber P. 2013 Super-thermal particles in hotplasmas—Kinetic models, numerical solution strategiesand comparison to tokamak experiments Phys. Rep.533 33–68





[60] Bierwage A. and Lauber P. 2017 Gyrokinetic analysis of low-nshear Alfvén and ion sound wave spectra in a high-betatokamak plasma Nucl. Fusion 57 116063





[61] Lin Z. and Chen L. 2001 A fluid–kinetic hybrid electron modelfor electromagnetic simulations Phys. Plasmas 8 1447





[62] Hasegawa A. and Chen L. 1976 Kinetic processes in plasmaheating by resonant mode conversion of Alfvén wave Phys.Fluids 19 1924–34





[63] Pamela S.J.P., Bhole A., Huijsmans G.T.A., Nkonga B.,Hoelzl M., Krebs I. and Strumberger E. 2020 Extendedfull-MHD simulation of non-linear instabilities in tokamakplasmas Phys. Plasmas 27 102510





[64] Dimits A.M. et al 2000 Comparisons and physics basis oftokamak transport models and turbulence simulations Phys.Plasmas 7 969





[65] Lin Z., Nishimura Y., Xiao Y., Holod I., Zhang W.L. andChen L. 2007 Global gyrokinetic particle simulations withkinetic electrons Plasma Phys. Control. Fusion 49 B163





[66] Cheng C.Z. and Gorelenkov N.N. 2004 Trapped electronstabilization of ballooning modes in low aspect ratiotoroidal plasmas Phys. Plasmas 11 4784





[67] Berk H.L., Van Dam J.W., Guo Z. and Lindberg D.M. 1992Continuum damping of low-n toroidicity-induced shearAlfvén eigenmodes Phys. Fluids B 4 1806





[68] Rosenbluth M.N., Berk H.L., Van Dam J.W. andLindberg D.M. 1992 Continuum damping ofhigh-mode-number toroidal Alfvén waves Phys. Rev. Lett.68 596





[69] Mett R.R. and Mahajan S.M. 1992 Kinetic theory oftoroidicity-induced Alfvén eigenmodes Phys. Fluids B4 2885





[70] Fasoli A. et al 1995 Direct measurement of the damping oftoroidicity-induced Alfvén eigenmodes Phys. Rev. Lett.75 645





[71] Collins C.S. et al 2016 Observation of critical-gradientbehavior in Alfvén-eigenmode-induced fast-ion transportPhys. Rev. Lett. 116 095001





[72] Taimourzadeh S. et al 2019 Verification and validation ofintegrated simulation of energetic particles in fusionplasmas Nucl. Fusion 59 066006





[73] Berk H.L., Borba D.N., Breizman B.N., Pinches S.D. andSharapov S.E. 2001 Theoretical interpretation of Alfvéncascades in tokamaks with nonmonotonic q profiles Phys.Rev. Lett. 87 185002





[74] Breizman B.N., Berk H.L., Pekker M.S., Pinches S.D. andSharapov S.E. 2003 Theory of Alfvén eigenmodes in shearreversed plasmas Phys. Plasmas 10 3649





[75] Breizman B.N., Pekker M.S. and Sharapov S.E. (JET EFDAContributors) 2005 Plasma pressure effect on Alfvéncascade eigenmodes Phys. Plasmas 12 112506





[76] Fu G.Y. and Berk H.L. 2006 Effects of pressure gradient onexistence of Alfvén cascade modes in reversed sheartokamak plasmas Phys. Plasmas 13 052502





[77] Hu Y., Li G., Gorelenkov N.N., Cai H., Yang W., Zhou D. andRen Q. 2014 Numerical study of Alfvén eigenmodes in theExperimental Advanced Superconducting Tokamak Phys.Plasmas 21 052510





[78] Yu L.M., Fu G.-Y. and Sheng Z.-M. 2009 Kinetic damping ofAlfvén eigenmodes in general tokamak geometry Phys.Plasmas 16 072505





[79] Fu G.Y., Berk H.L. and Pletzer A. 2005 Kinetic damping oftoroidal Alfvén eigenmodes Phys. Plasmas 12 082505





[80] Lauber P., Günter S. and Pinches S.D. 2005 Kinetic propertiesof shear Alfvén eigenmodes in tokamak plasmas Phys.Plasmas 12 122501





[81] Gorelenkov N.N., Berk H.L., Fredrickson E. andSharapov S.E. (JET EFDA Contributors) 2007 Predictionsand observations of low-shear beta-induced shearAlfvén-acoustic eigenmodes in toroidal plasmas Phys. Lett.A 370 70





[82] Zhang H.S., Liu Y.Q., Lin Z. and Zhang W.L. 2016Gyrokinetic particle simulation of beta-inducedAlfvén-acoustic eigenmode Phys. Plasmas 23 042510





[83] Curran D., Lauber P., Mc Carthy P.J., da Graca S. andIgochine V. (ASDEX Upgrade Team) 2012 Low-frequencyAlfvén eigenmodes during the sawtooth cycle at ASDEXUpgrade Plasma Phys. Control. Fusion 54 055001





[84] Heidbrink W.W., Van Zeeland M.A., Austin M.E.,Bierwage A., Chen L., Choi G.J., Lauber P., Lin Z.,McKee G.R. and Spong D.A. 2020 ‘BAAE’ instabilitiesobserved without fast ion drive Nucl. Fusion 61 016029





[85] Xu M. et al 2020 Excitation of the beta-inducedAlfvén-acoustic eigenmode during sawtooth-like oscillationin EAST Nucl. Fusion 60 112005





[86] Ma R., Chen L., Zonca F., Li Y. and Qiu Z. 2022 Theoreticalstudies of low-frequency Alfvén modes in tokamak plasmasPlasma Phys. Control. Fusion 64 035019





[87] Gorelenkov N.N. et al 2007 Predictions and observations ofglobal beta-induced Alfvén-acoustic modes in JET andNSTX Plasma Phys. Control. Fusion 49 B371





[88] Liu Y., Lin Z., Zhang H.S. and Zhang W.L. 2017 Excitation oflow frequency Alfvén eigenmodes in toroidal plasmas Nucl.Fusion 57 114001





[89] Zonca F., Chen L., Santoro R.A. and Dong J.Q. 1998Existence of discrete modes in an unstable shear Alfvéncontinuous spectrum Plasma Phys. Control. Fusion 40 2009





[90] Wang X., Zonca F. and Chen L. 2010 Theory and simulationof discrete kinetic beta induced Alfvén eigenmode intokamak plasmas Plasma Phys. Control. Fusion52 115005





[91] Ma R., Zonca F. and Chen L. 2015 Global theory ofbeta-induced Alfvén eigenmode excited by energetic ionsPhys. Plasmas 22 092501





[92] Lu Z.X., Wang X., Lauber P. and Zonca F. 2018 Kinetic effectsof thermal ions and energetic particles on discrete kinetic





BAE mode generation and symmetry breaking Nucl. Fusion58 082021





[93] Chen L. and Zonca F. 2017 On energetic-particle excitations oflow-frequency Alfvén eigenmodes in toroidal plasma Phys.Plasmas 24 072511





[94] Li H., Li J.Q., Fu Y.L., Wang Z.X. and Jiang M. 2022Simulation prediction of micro-instability transition andassociated particle transport in tokamak plasmas Nucl.Fusion 62 036014

