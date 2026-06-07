# Physics of Alfven waves and energetic particles ´in burning plasmas

Liu Chen*

Institute for Fusion Theory and Simulation and Department of Physics, Zhejiang University,Hangzhou, 310027 People’s Republic of China, China andDepartment of Physics and Astronomy, University of California,Irvine, California 92697-4575, USA

Fulvio Zonca

C.R. ENEA Frascati–C.P. 65, 00044 Frascati, Italyand Institute for Fusion Theory and Simulation and Department of Physics,Zhejiang University, Hangzhou, 310027 People’s Republic of China, China

(published 23 March 2016)

Dynamics of shear Alfven waves and energetic particles are crucial to the performance of burning ´fusion plasmas. This article reviews linear as well as nonlinear physics of shear Alfven waves and ´their self-consistent interaction with energetic particles in tokamak fusion devices. More specifically,the review on the linear physics deals with wave spectral properties and collective excitations byenergetic particles via wave-particle resonances. The nonlinear physics deals with nonlinear wave-wave interactions as well as nonlinear wave-energetic particle interactions. Both linear as well asnonlinear physics demonstrate the qualitatively important roles played by realistic equilibriumnonuniformities, magnetic field geometries, and the specific radial mode structures in determining theinstability evolution, saturation, and, ultimately, energetic-particle transport. These topics arepresented within a single unified theoretical framework, where experimental observations andnumerical simulation results are referred to elucidate concepts and physics processes.

DOI: 10.1103/RevModPhys.88.015008

# CONTENTS

I. Introduction 2

A. Historical review 2

B. Scope of the present review 4

II. Basic Equations and Concepts 5

A. Gyrokinetic ordering of physical quantities 6

B. Theoretical model and formal governing equations 6

C. Ordering estimates of vorticity equation andphysical time scales 7

D. Reduced equations for low-β drift Alfven waves´ 8

E. Drift Alfven waves excited by energetic particles ´in low-β fusion plasmas 10

III. Linear Alfven Wave Physics in Nonuniform Plasmas´ 12

A. Continuous spectrum, kinetic Alfven waves, and´global Alfven eigenmodes´ 12

B. Alfven eigenmodes and energetic-particle modes in two-´dimensional toroidal plasmas 13

C. The general fishbonelike dispersion relation 15

IV. Nonlinear Alfven Wave Behavior and Self-consistent´Interactions with Energetic Particles 19

A. General theoretical approach 20

B. Nonlinear shear Alfven waves in uniform plasmas´ 21

1. Effects of finite ion compressibility 22

2. Parametric decays of kinetic Alfven waves´ 24

3. Nonlinear excitation of convective cellsby kinetic Alfven waves´ 26

C. Nonlinear mode coupling of shear Alfven waves in ´toroidal plasmas 27

1. Toroidal Alfven eigenmode frequency ´cascading via nonlinear ion Landau damping 28

2. Nonlinear excitation of zonal structures bytoroidal Alfven eigenmodes´ 28

3. Toroidal Alfven eigenmode saturation via´nonlinear modification of local continuum 30

4. Alfven eigenmodes in the presence of a finite-size ´magnetic island 32

D. Nonlinear wave-particle dynamics 32

1. The physics of the collisionless nonlinearbeam-plasma system 33

2. The nonlinear beam-plasma system withsources and collisions 36

a. Steady-state saturation of the collisionalbeam-plasma system 36

b. Collisional beam-plasma system withperiodic and chaotic pulsations 37

c. Nonlinear dynamics of phase-space holesand clumps 38

3. The bump-on-tail problem as paradigm forAlfven eigenmodes near marginal stability´ 40

4. Numerical simulations of perturbative excitationof Alfven eigenmodes´ 42

5. Nonlinear dynamics of Alfvenic fluctuations in ´nonuniform toroidal plasmas 43

a. From local to mesoscale energetic-particleredistributions 45b. Nonlinear equations for energetic-particle phase-space zonal structures 47

6. Nonlinear dynamics of energetic-particle modes andavalanches 50

7. The fishbone burst cycle 55

E. Further remarks on general theoretical issues andbroader implications 59

V. Energetic-particle Transport in Fusion Plasmas 60

A. Suprathermal test-particle transport 60

B. Self-consistent nonperturbative energetic-particletransport 61

C. Transport of energetic particles by microscopicturbulence 62

VI. Concluding Remarks and Outlooks 62

A. Energetic-particle transport in the presence of manymodes 63

B. Complex behavior in burning plasmas 64

Acknowledgments 64

References 65

# I. INTRODUCTION

Since the mid 20th century, mankind has pursued magneticfusion energy (MFE) research, which has reached a crucialstage with the construction of the International ThermonuclearExperimental Reactor (ITER) (Tamabechi et al., 1991; Aymaret al., 1997). The purpose of ITER is investigating the physicsof burning plasmas, where deuterium-tritium (D-T) fusionreactions

$$
\mathrm{D} + \mathrm{T} \rightarrow {} ^ {4} \mathrm{He} (3. 5 2 \mathrm{MeV}) + n (1 4. 0 6 \mathrm{MeV})
$$

produce α particles and neutrons. In ideal conditions for afusion reactor, α particles thermalize (slow down) due toCoulomb collisions with the thermal plasma and sustain thefusion process by supplying the power input required to keepthe plasma in “ignition” condition. Thus, α particles need tohave sufficiently good confinement.

In toroidally symmetric magnetic fusion experimentaldevices (tokamaks), e.g., ITER, the geometry of the confiningequilibrium magnetic field $\pmb { { \cal B } } _ { 0 }$ is conceived to ensure properlyconfined charged-particle orbits, including fusion α particles.While transport due to classical collisional processes issufficiently small, the concern is transport via collectivefluctuations driven unstable by α particles via wave-particleresonances. Such collective instabilities may be toroidalsymmetry breaking and, thus, lead to enhanced α-particleloss. Such “anomalous” enhanced loss is, of course, detri-mental to the success of MFE research.

In order to achieve wave-particle resonances, the α-particlecharacteristic dynamical frequencies need to match the wavefrequencies of collective instabilities. As typically α-particlevelocity-space distribution function is isotropic and, afterslowing down due to Coulomb collisions, decreases withenergy; i.e., a velocity-space gradient is stabilizing, no collec-tive fluctuations around the cyclotron frequency (or “gyrofre-quency”) will be excited. That is, the relevant instability drive isdue to the finite real-space gradients. The dynamical frequen-cies are, thus, associated with the guiding-center motion, i.e.,transit, bounce, and precessional frequencies in, e.g., a tokamakdevice. The corresponding wave frequencies then fall inside themagnetohydrodynamic (MHD) regime (Alfven, 1942 ´ , 1950),which are $\mathcal { O } ( 1 0 ^ { - 2 } )$ smaller than the ion gyrofrequency $\Omega _ { i }$ forð Þtypical tokamak parameters. As to the three finite-frequencyMHD modes, the most relevant one is the nearly incompress-ible, anisotropic shear Alfven wave (SAW) with dispersion ´relation $\omega = k _ { \parallel } v _ { A } .$ . Here $k _ { \parallel } = \pmb { k } \cdot \pmb { B } _ { 0 } / B _ { 0 }$ is the parallel wavenumber and $v _ { A } = B _ { 0 } / \sqrt { 4 \pi Q _ { m 0 } }$ is the Alfven speed, with ´ $\varrho _ { m 0 }$¼the plasma mass density. The compressional, fast Alfven wave ´with $\omega _ { f } \simeq k v _ { A }$ tends to have frequencies at least O 10 higherð Þthan those of SAW and generally is more difficult to excite. Theslow sound wave with $\omega _ { s } \simeq k _ { \parallel } c _ { s } \left( c _ { s } \right.$ is the ion sound speed) isalso typically stable due to significant ion Landau damping with$T _ { e } \sim T _ { i }$ , where $T _ { e }$ and $T _ { i }$ are, respectively, thermal electron andion temperatures. This discussion is also applicable to energetic,fast (relative to the thermal background plasma) chargedparticles produced by auxiliary heating sources such asradio-frequency waves and/or neutral beam injection.Collective excitations of SAW instabilities by energetic, fastparticles (EPs) and the ensuing nonlinear consequences on EPconfinement as well as, on longer time scales, the confinementand stability of thermal background plasmas are, thus, crucialissues for both present-day MFE devices and future burning-plasma experiments.

# A. Historical review

Energetic particles in burning plasmas consist of electricallycharged fusion products as well as suprathermal ions andelectrons, generated by external power sources that are used forheating and current drive or, more generally, for tailoring andcontrolling equilibrium plasma profiles. The possible detrimen-tal roles of SAWs on EP confinement in burning plasmas wasbrought to researchers’ attention since the pioneering works byKolesnichenko and Oraevskij (1967), Belikov, Kolesnichenko,and Oraevskij (1968), Mikhailovskii (1975), and Rosenbluthand Rutherford (1975). In particular, Kolesnichenko andOraevskij (1967) suggested that instabilities may be causedby fusion products, and Belikov, Kolesnichenko, and Oraevskij(1968) showed for the first time the existence of SAWinstabilities with $\omega \simeq k _ { \parallel } v _ { A }$ driven by monoenergetic EPs. Asthe characteristic frequencies of EP motions in fusion devicesare of the same order of those typical of SAWs, and the SAWgroup velocity is parallel to $B _ { 0 } ,$ resonant wave-particle inter-actions may directly excite a variety of SAWs as well as yieldan efficient transport channel for EPs.

In the 1980s, increasing theoretical attention was devoted tothe analysis of the effects of fusion α’s in burning plasmas,e.g., in the works by Kolesnichenko (1980) and Tsang,Sigmar, and Whitson (1981). However, the problem ofSAWs interactions with EPs and of related transport processesbecame an issue of immediate practical interest at the time ofthe first observation of the fishbone mode instability in thePoloidal Divertor eXperiment (PDX) tokamak (McGuireet al., 1983), causing dramatic global losses of EPs due toa secular transport process (White et al., 1983). This insta-bility was explained as resonant excitation of an internal kinkmode and its self-consistent nonlinear interplay with the EPnonuniform source (Chen, White, and Rosenbluth, 1984;Coppi and Porcelli, 1986). After fishbone observation andtheoretical interpretation, MHD modes were considered on thesame footing as SAWs concerning their possible effect on EPsconfinement. Essential physics ingredients in these analyseswere nonuniform equilibrium profiles of EP sources, of SAWcontinuous spectrum (Chen, White, and Rosenbluth, 1984;Cheng, Chen, and Chance, 1985; Chen, 1988, 1994), thecorresponding continuum damping by phase mixing (Grad,1969), the specific equilibrium geometries of magnetizedplasmas, and the resultant frequency gaps inside the SAWcontinuum (Pogutse and Yurchenko, 1978; D’Ippolito andGoedbloed, 1980; Kieras and Tataronis, 1982). In the sameyears, further demonstration of the articulated role played byEPs in tokamak plasmas came with the evidence of“sawtooth” 1 stabilization in plasma discharges with additionalheating (Campbell et al., 1988) observed in the Joint EuropeanTorus (JET) (Rebut, Bickerton, and Kenn, 1985). This wasexplained with the strong stabilizing effect of magneticallytrapped EPs on the internal kink mode (Coppi et al., 1988;White et al., 1988) and is an important example of plasmaoperation control by external power input.

An important theoretical result was that discrete Alfven´eigenmodes (AEs), such as toroidal AEs (TAEs), can existessentially free of continuum damping in the frequency gapsof the SAW continuous spectrum (Cheng, Chen, and Chance,1985). Experimental observations of TAEs (Heidbrink et al.,1991; Wong et al., 1991) and of lower frequency AEs dubbedbeta-induced AEs (BAEs) (Heidbrink, Strait et al., 1993), and,most importantly, the evidence that these modes may havesignificant impact on EP transport were the findings thatbrought significant and continuing attention to the physics ofSAWs and EPs in burning plasmas. In fact, only a smallfraction of fusion α’s or EP losses can be tolerated in ITERwithout significantly degrading the fusion yield or damagingthe plasma facing components (ITER Physics Expert Groupon Energetic Particles, Heating and Current Drive, 1999;Fasoli et al., 2007; Pinches et al., 2015).

Another important theoretical prediction was the existenceof energetic-particle continuum modes (EPMs) (Chen, 1994),i.e., non-normal modes of the SAW continuous spectrum,which emerge as discrete fluctuations at the frequency thatmaximizes wave-EP power exchange above the thresholdcondition associated with continuum damping. In this respect,fishbones could be considered the first example of EPM. Inthe presence of EPM and/or fishbones, the low critical level oftolerable EP losses in a fusion device can become more severe.In fact, being non-normal modes, both fishbones and EPMsmaintain maximum wave-EP power exchange and ensuing EPtransport through their nonlinear evolution by phase lockingwith resonant particles via frequency sweeping (Briguglio,Zonca, and Vlad, 1998; Vlad et al., 2004, 2013; Zonca et al.,2005, 2015b; Briguglio et al., 2007). In turn, phase locking isresponsible for the secular transport process first introducedby White et al. (1983) to explain fishbone induced EP losses.Intuitively, secular losses of EPs are characterized by adifferent energy spectrum than EP diffusive losses and tendto be more critical, since resonant EPs are typically lost beforesignificant thermalization (White et al., 1983; Chen, 1988).The self-consistent nonlinear interplay of EP spatial distribu-tions with the EPM radial mode structures plays a crucial rolein all of these processes. Experimental observations of EPMsand corresponding EP transport came right after their theo-retical prediction (Gorelenkov et al., 2000; Gorelenkov andHeidbrink, 2002). Meanwhile, first spectacular observationsof these phenomena, dubbed abrupt large amplitude events(ALEs) (Shinohara et al., 2001), were reported in the JT-60Utokamak (Shinohara et al., 2004) and are among the clearestexperimental evidences of strong EP redistributions alongwith observations of EP losses and redistributions in theDoublet III-D (DIII-D) (Duong et al., 1993; Strait et al., 1993;Heidbrink and Sadler, 1994) and National Spherical ToruseXperiment (NSTX) tokamaks (Fredrickson et al., 2009;Podestà et al., 2009, 2011).

Since the early evidence of AEs and EPMs in tokamakplasmas, a whole “zoology” of modes have been observed(Heidbrink, 2002), with a classification following the quali-tative features of experimental measurements. All thesefluctuations can be actually understood and explained withinthe theoretical framework based on one single general fish-bonelike dispersion relation (GFLDR) (Zonca and Chen,2014b, 2014c), first introduced for the description of thefishbone mode (Chen, White, and Rosenbluth, 1984), andlater on derived for different branches of SAW fluctuations,demonstrating its general validity (Zonca and Chen, 2006,2007; Chen and Zonca, 2007a; Zonca et al., 2007a; Chen,2008). The usefulness of the GFLDR theoretical frameworkstands in its capability of providing a simple description of theunderlying physics and extracting the distinctive features ofthe different AE and EPM branches that have been observedexperimentally or in numerical simulations. Furthermore, theGFLDR also naturally introduces the spatiotemporal scales ofthe process involved, explaining thereby the connectionbetween MHD fluctuations, SAWs, and drift wave turbulence(DWT). The historical review of various experimental obser-vations of AE and EPM and their theoretical interpretations isfurther articulated in Secs. III and IV. Successful feedbacksbetween theory and experiment in this area were madepossible by the development of impressive diagnostic tech-niques as well as numerical simulation capabilities, accom-panied by detailed physics understanding. Meanwhile, oneelement of enrichment was brought by the fruitful exchangesbetween MFE tokamak and stellarator expert communities(Kolesnichenko et al., 2011; Toi et al., 2011).

Of the two “routes” to nonlinear dynamics of EP-driven SAWinstabilities (Chen and Zonca, 2013), i.e., nonlinear wave-waveand wave-EP interactions (cf. Sec. IV), the former one washistorically addressed first in the classic work by HannesAlfven, demonstrating the existence of the pure´ “Alfvenic´state,” where SAW can exist in uniform, incompressibleMHD plasmas independently of their amplitude due to thecancellation of Reynolds and Maxwell stresses and the incom-pressible plasma motion produced by SAW (Alfven, 1942 ´ ,1950; Walen, 1944 ´ ). However, nonlinear SAW-EP interactionshave attracted most of the interest until recently because of theimportant role of EP transport in burning plasmas.

Within the first route, it is illuminating to explore thevarious nonlinear wave-wave interactions that could lead tothe breaking of the Alfvenic state ( ´ Chen and Zonca, 2013).

The effect of plasma compressibility in the macroscopic MHDlimit was investigated by Sagdeev and Galeev (1969), dem-onstrating the decay instability of a SAW into an ion soundwave (ISW) and a backscattered SAW. Later, plasma com-pressibility effects were explored by Hasegawa and Chen(1976) for microscale fluctuations with wavelengths of theorder of the thermal ion Larmor radius. This analysis not onlygeneralized the MHD results on the decay instability, butdemonstrated important consequences on plasma transportdue to the different features of scattered SAW fluctuationspectra. These processes are discussed in Sec. IV.B, whileSec. IV.C analyzes examples of processes that could break theAlfvenic state in toroidal geometry as well as lead to cross- ´scale couplings among MHD fluctuations, SAWs, and DWT.

Within the second route (cf. Sec. IV.D), the first nonlinearanalysis of “thermonuclear Alfven instability ´ ” was reportedby Belikov, Kolesnichenko, and Oraevskij (1974), using thequasilinear description of a weakly turbulent plasma(Vedenov, Velikhov, and Sagdeev, 1961; Drummond andPines, 1962). This case shows the important influence oforiginal works on nonlinear wave-particle dynamics in one-dimensional (1D) systems, investigated by pioneers in theearly 1960s (O’Neil and Malmberg, 1968), adopting theparadigmatic case of the interaction of a suprathermal electronbeam with a plasma in a strong axial magnetic field. Thissystem provides the framework in which various processeswere investigated and understood, such as mode dispersionrelations, Landau damping in a finite-amplitude wave(Mazitov, 1965; O’Neil, 1965), and nonlinear behavior dueto wave-particle interactions (O’Neil, Winfrey, and Malmberg,1971). The interest for the beam-plasma system was revived inthe 1990s, when it was proposed as a paradigm for interpret-ing experimental observation of AEs excitation by EPs andrelated nonlinear dynamics processes near marginal stability(Berk, Breizman, and Ye, 1992a; Breizman, Berk, and Ye,1993; Berk, Breizman, and Pekker, 1996; Berk, Breizman,and Petiashvili, 1997; Breizman et al., 1997), based on theirone-to-one correspondence with the evolution of the “bump-on-tail” instability (Langmuir wave) in a 1D uniform plasma(Berk and Breizman, 1990a, 1990b, 1990c). This bump-on-tail paradigm, recently reviewed by Breizman and Sharapov(2011), was extensively applied for comparisons of theoreticalmodel predictions with experimental observations. There are,however, processes crucial to the dynamics of toroidalplasmas such as fishbone induced EP losses (White et al.,1983) as well as nonlinear EPM dynamics and ensuing EPtransport (Briguglio, Zonca, and Vlad, 1998; Zonca et al.,2000, 2005; Vlad et al., 2004), which would require theo-retical analyses based on an alternative “fishbone” paradigm(Chen and Zonca, 2013; Zonca et al., 2015b). Magnetic fieldgeometry and plasma nonuniformities play major roles in thisfishbone paradigm. In particular, nonlinear dynamics due tothe self-consistent interplay of fluctuations evolution and EPtransport leads typically to secular EP losses due toEPMs, fishbones, and phase locking of fluctuations withresonant particles via frequency sweeping. Ultimately,it is possible to demonstrate the unification of these twoparadigms for nonlinear wave-EP interactions (cf. Sec. IV.D),based on the solution of the Dyson equation for the EPdistribution function (Al’tshul’ and Karpman, 1965).

Because of the intrinsic complexity involved in a self-consistent nonlinear description of SAW fluctuations withEPs, EP transport in burning plasmas has typically beenaddressed by test-particle methods (Hsu and Sigmar, 1992;Sigmar et al., 1992), i.e., removing the possible feedback ofEP redistributions on a given fluctuation spectrum (cf. Sec. V).As AE fluctuations are local in nature and have generallysmall intensity [see, e.g., Heidbrink (2008)], EP redistrib-utions by AEs are expected to be typically small, unlessstochastization threshold of EP motions in phase space isreached in the presence of many modes. Realistic predictionsof test-particle transport in ITER are, however, still notavailable. In fact, not only is the threshold for stochasticEP transport sensitive to details of the underlying physicsand adopted model (White et al., 2010a, 2010b), but predict-ing EP redistributions and losses requires necessarily realisticsources, geometries, and boundary conditions. Such thoroughand detailed calculation of AE spectra in ITER withcomprehensive global gyrokinetic and/or extended hybridMHD-gyrokinetic codes (cf. Sec. II) could be likely availablein the near future due to the progress in both computationalcapabilities and understanding of essential physicsingredients.

# B. Scope of the present review

The first and thorough experimental review of SAW and EPphysics in burning plasmas was given by Heidbrink andSadler (1994). This work was followed by that of Wong(1999), which was focused on experiments in the TokamakFusion Test Reactor (TFTR) (Grove and Meade, 1985) butprovided a general overview in this area. A dedicated reviewof α-particle physics experiments in TFTR was given byZweben et al. (2000), while high performance D-T experi-ments in JET (Gibson, 1998) were stable to SAW excited byfusion α’s (Sharapov et al., 1999). Meanwhile, the ITERPhysics Expert Group on Energetic Particles, Heating andCurrent Drive (1999) gave the first review of the physics ofSAW and EPs in ITER plasmas, which was updated later on(Fasoli et al., 2007), while the most recent review of this topiccan be found in Pinches et al. (2015).

Basic theoretical reviews can be found in Mahajan (1995),analyzing the general linear properties of the SAW fluctuationspectrum, and in Chen and Zonca (1995), with a discussion ofthe complications and twists of SAW physics in realistictoroidal geometries. A general overview of both linear andnonlinear SAW and EP physics was given by Vlad, Zonca, andBriguglio (1999), along with a discussion of numericalsimulation results using the hybrid MHD-gyrokinetic model(Park et al., 1992). The work by Pinches et al. (2004) mainlyfocused on the interplay between advancements in nonlineartheory, also reviewed by Breizman (2006), and comparisonswith experimental data. Other brief overviews are available,with emphasis on the self-consistent interaction of nonlinearSAW dynamics with EP transport and complex behavior inburning plasmas (Zonca et al., 2006; Chen and Zonca, 2007a).

Key issues for burning plasmas were summarized byHeidbrink (2002) and a general review of basic physics ofSAWs and EPs in toroidal plasmas was given by Heidbrink(2008). An updated view of experimental results since Wong(1999) and Heidbrink (2002) and of the further progress innonlinear theory comparison with experimental data waspresented by Breizman and Sharapov (2011). Recent over-view works meanwhile focused on the progress made indeveloping innovative diagnostic techniques and on themodeling effort for the interpretation of the correspondingobservations (Sharapov et al., 2013; Gorelenkov, Pinches, andToi, 2014) as well as on the kinetic models and numericalsolution strategies adopted in comparisons of numericalsimulation results to experiments (Lauber, 2013). For stella-rators, a recent experimental review can be found in Toi et al.(2011), while theoretical aspects were reviewed byKolesnichenko et al. (2011), with emphasis on both the“affinity and difference between energetic-ion-driven insta-bilities in 2D and 3D toroidal systems.”

The scope of this review is to provide a comprehensiveanalysis of physics processes involved with SAW and EPbehavior in burning plasmas within a unified and self-contained theoretical framework. As prevalent Alfvenic fluc-´tuations are in the MHD frequency range $( | \omega | \ll \Omega _ { i } )$ , basicj jequations are derived from the nonlinear gyrokinetic equation(Frieman and Chen, 1982); cf. Sec. II. Most detailed deriva-tions, which interested readers can find in Zonca and Chen2014b, 2014c), are omitted in Sec. II. The main scope ofSec. II is the discussion of fundamental physics processesdescribed by basic equations, especially their characteristicspatial and temporal scales.

Experimental observations and numerical simulation resultsare important elements of existing literature in this area andare referred to in this work as a means for elucidatingtheoretical concepts. Thus, this review offers different levelsof reading that are merged and integrated into the samenarrative to address the different aspects that may be of interestto theoreticians, modelers, and/or experimentalists. TheGFLDR (cf. Sec. III.C) provides the foundation for the unifiedtheoretical framework used throughout this work and isderived and discussed in Zonca and Chen (2014b, 2014c).The present review shows the usefulness of the GFLDRtheoretical framework in suggesting the interpretation ofexperimental observations and numerical simulation resultson the basis of the underlying physics. In this respect, variousmodels and computation techniques with different levels ofapproximation can also be employed to validate and verifytheoretical predictions.

The application of the GFLDR theoretical framework tononlinear SAW and EP dynamics (cf. Sec. IV) allowsseparating wave-wave and wave-EP nonlinear interactionsbased on the respective spatiotemporal scales and unifying thebump-on-tail and fishbone paradigms for nonlinear SAW-EPinteractions (Zonca et al., 2015b) based on the solution of theDyson equation for the EP distribution function. It alsonaturally yields to the formulation of a general nonlinearSchrödinger equation (NLSE) with integrodifferential non-linear terms (cf. Sec. IV.A), which can be used to drawanalogies between this area of MFE and neighboring fields ofphysics research, such as fluid turbulence, condensed matter,nonlinear dynamics and complexity, fractional kinetics, andaccelerator physics (cf. Secs. IV.D and IV.E). This unifiedapproach also elucidates the role of EPs as mediators of cross-scale coupling and long time-scale behavior in burningplasmas (Zonca, 2008; Zonca and Chen, 2008; Zoncaet al., 2013), reviewed by Zonca et al. (2015a).

In spite of the broad range of topics discussed in this review,it is far from being complete. A summary of relevant issuesleft out of this work is given in Sec. VI, along with elementsfor reflections on some of the major research topics in theMFE field for the next decade or so, in the perspective of ITERoperations.

# II. BASIC EQUATIONS AND CONCEPTS

In this section, we consider a magnetized plasma in generalgeometry and briefly review equations for low-frequencyelectromagnetic fluctuations, produced by the self-consistentcharged-particle motion. The low-frequency ordering in mag-netized plasmas is referred as usual to oscillation frequenciesthat are much smaller than the ion cyclotron frequency $\Omega _ { i } ,$where $\Omega = e B _ { 0 } / m c$ , with the subscript i denoting ions, $B _ { 0 }$¼denotes the strength of the local equilibrium magnetic field,e stands for the generic particle electric charge, and m for itsmass. Similarly, the subscript e refers to electrons and thesubscript E denotes EPs, which may be ions and/or electrons.

A self-consistent description of low-frequency fluctuationsis based on the derivation of gyrokinetic Maxwell equations(Antonsen and Lane, 1980; Catto, Tang, and Baldwin, 1981;Frieman and Chen, 1982),2 expressed in terms of moments ofthe gyrocenter Vlasov (Boltzmann) distribution. Within thisapproach, one can systematically decouple (Rutherford andFrieman, 1968; Taylor and Hastie, 1968) the nearly periodicparticle gyromotion (Kruskal, 1962; Northrop, 1963) from thefluctuation dynamics. This is achieved in two steps (Dubinet al., 1983; Hahm, 1988; Hahm, Lee, and Brizard, 1988;Brizard, 1989), based on asymptotic decoupling of the fastgyromotion time scale from a set of Hamilton equations byLie-transform methods (Littlejohn, 1982; Brizard, 1990; Qinand Tang, 2004). First, the guiding-center Hamilton equationsare derived eliminating the gyroangle dependence due to thegyromotion of charged particles about $\mathbf { { \mathit { B } } } _ { 0 } .$ . Second, the newgyrocenter Hamilton equations are obtained eliminating thegyroangle dependence in the perturbed guiding-center equa-tions due to the presence of electromagnetic fluctuations. Inthis way (Brizard and Hahm, 2007), it is possible to constructthe gyrocenter magnetic moment as an adiabatic invariantcorresponding to the fast and nearly periodic particle gyro-motion in the gyrocenter gyroangle, while the guiding-centermagnetic moment adiabatic invariance is modified by theintroduction of low-frequency fluctuations (Taylor, 1967).

In the following, we discuss equations governing the low-frequency response of a quasineutral, finite-β, magnetizedplasma, with $\beta = 8 \pi P / B _ { 0 } ^ { 2 }$ defined as the ratio between kinetic¼and magnetic energy densities. We describe the low-frequencyplasma oscillations in terms of three fluctuating scalar fields,having chosen to work in the Coulomb gauge: the scalarpotential perturbation $\delta \phi ,$ , the parallel (to $\pmb { b } = \pmb { B } _ { 0 } / B _ { 0 } )$ mag-netic field perturbation $\delta B _ { \parallel } .$ ¼, and the parallel (to b) vectorpotential fluctuation $\delta A _ { \parallel } .$ . For simplicity and hence clarity, we,unless otherwise explicitly stated, neglected in this reviewplasma rotation effects, which may be important in practicalapplications (see, e.g., Secs. III.C and V.B) and can be, inprinciple, included via extensions of the present theoreticalframework.

# A. Gyrokinetic ordering of physical quantities

The ordering of spatiotemporal scales and fluctuationstrength is the usual one in gyrokinetic theory. The back-ground plasma is described by means of the small parameter$\epsilon _ { B } \equiv \rho _ { i } / L _ { B }$ , with $\rho _ { i }$ denoting the ion Larmor radius and

$$
\left| \rho_ {i} \boldsymbol {\nabla} \ln B _ {0} \right| \sim \epsilon_ {B} \quad \text { and } \quad \left| \frac {1}{\Omega_ {i}} \frac {\partial}{\partial t} \ln B _ {0} \right| \sim \epsilon_ {B} ^ {3}. \tag {2.1}
$$

A similar ordering is introduced for the background Vlasov(Boltzmann) distribution function $f _ { 0 } { \mathrm { : } }$

$$
\left| \rho_ {i} \boldsymbol {\nabla} \ln f _ {0} \right| \sim \epsilon_ {F} \quad \text { and } \quad \left| \frac {1}{\Omega_ {i}} \frac {\partial}{\partial t} \ln f _ {0} \right| \sim \epsilon_ {F} ^ {3}. \tag {2.2}
$$

The usefulness of having separate orderings, based on $\epsilon _ { B }$ and$\epsilon _ { F } ,$ is the possibility of introducing $\epsilon _ { B } / \epsilon _ { F }$ as an auxiliaryordering parameter for exploiting the inverse aspect-ratioexpansion in $a / R _ { 0 } \sim \epsilon _ { B } / \epsilon _ { F }$ , with a and $R _ { 0 }$ the torus minorand major radii, respectively. The time-scale ordering ofEqs. (2.1) and (2.2) is consistent with the transport time-scaleordering (Hinton and Hazeltine, 1976), as noted by Friemanand Chen (1982).

Spatial and temporal scales in the fluctuation fields$( \delta \phi , \delta A _ { \parallel } , \delta B _ { \parallel } )$ and distribution function $( \delta f )$ are describedð Þin terms of the ordering parameters $( \epsilon _ { \perp } , \epsilon _ { \omega } )$

$$
\left| \boldsymbol {k} _ {\perp} \rho_ {i} \right| \sim \epsilon_ {\perp} \sim 1 \quad \text { and } \quad \left| \frac {\omega}{\Omega_ {i}} \right| \sim \epsilon_ {\omega} \ll 1, \tag {2.3}
$$

with k and ω the wave vector and angular frequency, and thesubscript ⊥ indicating the component perpendicular to b. Theordering for $k _ { \parallel }$ is obtained from the condition that strongwave-particle interactions may be accounted for, i.e., denotingby $v _ { t i }$ the ion characteristic (thermal) speed

$$
\omega \sim k _ {\parallel} v _ {t i} \quad \text { and } \quad \left| \frac {k _ {\parallel}}{k _ {\perp}} \right| \sim \frac {\epsilon_ {\omega}}{\epsilon_ {\perp}}. \tag {2.4}
$$

The ordering of Eqs. (2.3) and (2.4) may be applied either tothermal ions as usual or to EPs, yielding to a broad range offrequency and wavelength spectra of fluctuations that can bedescribed within the present theoretical framework(cf. Secs. II.B, II.D, and II.E as well as Sec. III).

When investigating fluctuations of the Alfven branch, the ´$| k _ { \parallel } / k _ { \perp } |$ ratio reflects the frequency ratio of shear to compres-j jsional waves. In most of this work (see Secs. II.D and II.E), weassume that these frequency scales are well separated for thisis the condition under which SAW and DAW (drift Alfven´wave) are most easily excited by both thermal plasma and EPsin fusion plasmas. Meanwhile, when considering compres-sional Alfven waves (CAWs), the frequency ordering reads ´$\omega / \Omega _ { i } \sim \vert k _ { \perp } \vert v _ { A } / \Omega _ { i } \sim \vert k _ { \perp } \rho _ { i } \vert / \beta ^ { 1 / 2 }$ , so that the oscillation

frequency can no longer be considered small compared with$\Omega _ { i }$ for typical conditions in fusion plasmas. In this case, ahigh-frequency gyrokinetic description of linear plasmadynamics may still be derived (Chen and Tsai, 1983; Tsai,Van Dam, and Chen, 1984; Lashmore-Davies and Dendy,1989; Qin, Tang, Lee, and Rewoldt, 1999; Qin, Tang, and Lee,2000), but its discussion is outside the scope of this review.Note that while the condition $| k _ { \parallel } / k _ { \perp } | \simeq \epsilon _ { \omega } / \epsilon _ { \perp } \ll 1$ is con-j jsistent with gyrokinetic ordering, it is in general not necessary(Qin, Tang, and Rewoldt, 1998, 1999; Brizard andHahm, 2007).

The relative fluctuation levels are estimated by the orderingparameter $\epsilon _ { \delta } \dot { } \dot { } { }$

$$
\epsilon_ {\perp} \left| \frac {\delta f}{f _ {0}} \right| \sim \left| \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}} \right| \sim \left| \frac {\delta \dot {\bar {X}} _ {\perp}}{v _ {t i}} \right| \sim \epsilon_ {\delta} \ll 1, \tag {2.5}
$$

with $\delta \dot { \bar { \mathbf X } } _ { \perp }$ the perturbed gyrocenter velocity [cf. Eq. (2.25)]

$$
\left| \delta \dot {\bar {X}} _ {\perp} \right| \sim \left| \frac {c \delta E _ {\perp}}{B _ {0}} \right| \sim \left| v _ {\parallel} \frac {\delta B _ {\perp}}{B _ {0}} \right| \sim \left| \epsilon_ {\perp} \frac {e}{T _ {i}} \delta \phi \right| v _ {t i} \sim \left| \epsilon_ {\perp} \frac {e}{T _ {i}} \frac {v _ {\parallel}}{c} \delta A _ {\parallel} \right| v _ {t i} \tag {2.6}
$$

and $T _ { i }$ stands for the ion characteristic (thermal) energy.Finally, due to the condition $| k _ { \parallel } / k _ { \perp } | \ll 1$ , the compressionalj jcomponent of the magnetic field fluctuation3 $\delta B _ { \parallel }$ satisfies theperpendicular pressure balance (Chen and Hasegawa, 1991)

$$
\nabla_ {\perp} (B _ {0} \delta B _ {\parallel} + 4 \pi \delta P _ {\perp}) \simeq 0. \tag {2.7}
$$

Thus, $\delta B _ { \parallel }$ is ordered as

$$
\left| \frac {\delta B _ {\parallel}}{B _ {0}} \right| \sim \beta \epsilon_ {\delta} \ll 1 \Rightarrow \left| \mu \frac {\nabla_ {\perp} \delta B _ {\parallel}}{\Omega_ {i}} \right| \sim \beta \epsilon_ {\perp} \epsilon_ {\delta} v _ {t i} \tag {2.8}
$$

which applies in general for both low- and high $- \beta$ magnetizedplasmas. Here $\mu = v _ { \perp } ^ { 2 } / ( 2 B _ { 0 } )$ is the magnetic moment.

¼ ð ÞIn Sec. II.B, we summarize equations governing the low-frequency response of a quasineutral, finite $\cdot \beta ,$ magnetizedplasma, which apply for arbitrary $\beta ,$ i.e., in both space (Chenand Hasegawa, 1991), for $\beta \sim 1$ , and laboratory plasmas(Hahm, Lee, and Brizard, 1988), for $\beta \ll 1$ . The simplifiedequations for $\beta \ll 1$ , more readily adopted for the descriptionof DAW dynamics in tokamaks which are the main focus ofthis review, will be discussed in Sec. II.D. Finally, the furtherlimiting case of governing equations that may be generallyadopted for investigating DAW excitation by EPs in burningplasmas is given in Sec. II.E.

# B. Theoretical model and formal governing equations

Consistent with the gyrokinetic wavelength ordering, dis-cussed in Sec. II.A, we assume $k ^ { 2 } \lambda _ { D } ^ { 2 } \sim \lambda _ { D } ^ { 2 } / \bar { \rho _ { i } ^ { 2 } } = \Omega _ { i } ^ { 2 } / \omega _ { p i } ^ { 2 } \ll 1$ ,with $\lambda _ { D }$ the Debye length and $\omega _ { p i }$ ¼the ion plasma frequency.

Thus, Poisson’s equation becomes the quasineutralitycondition

$$
\sum e \langle \delta f \rangle_ {v} = 0, \tag {2.9}
$$

where $\displaystyle \sum$ implicitly indicates summation on all particlespecies and $\langle \cdots \rangle _ { \imath }$ denotes integration in velocity space.

h- - -iThe equation for $\delta B _ { \parallel }$ is readily obtained from theperpendicular component of the low-frequency Ampère’slaw (without displacement current, since $| \bar { k | ^ { 2 } } c ^ { 2 } \gg | \omega | ^ { 2 } )$

$$
\begin{array}{l} \boldsymbol {\nabla} _ {\perp} \delta B _ {\parallel} = \kappa \delta B _ {\parallel} + \nabla_ {\parallel} \delta \boldsymbol {B} _ {\perp} + (\boldsymbol {\nabla} \boldsymbol {b}) \cdot \delta \boldsymbol {B} _ {\perp} \\ + \frac {4 \pi}{c} \sum e \langle \boldsymbol {b} \times \boldsymbol {v} _ {\perp} \delta f \rangle_ {v}. \tag {2.10} \\ \end{array}
$$

Here $\nabla _ { \parallel } \equiv \pmb { b } \cdot \pmb { \nabla } , ~ \pmb { \nabla } _ { \perp } \equiv \pmb { \nabla } - \pmb { b } \nabla _ { \parallel } , ~ \pmb { \kappa } \equiv \pmb { b } \cdot \pmb { \nabla } \pmb { b }$ is the equilib-rium magnetic field curvature, and the perpendicular magneticfield fluctuation can be expressed as

$$
\delta \boldsymbol {B} _ {\perp} = \nabla_ {\perp} \delta A _ {\parallel} \times \boldsymbol {b} + (\boldsymbol {b} \times \kappa) \delta A _ {\parallel} + \boldsymbol {b} \times \nabla_ {\parallel} \delta \boldsymbol {A} _ {\perp}
$$

$$
+ (\boldsymbol {b} \times \nabla \boldsymbol {b}) \cdot \delta \boldsymbol {A} _ {\perp}. \tag {2.11}
$$

The equation for $\delta A _ { \parallel }$ can be written in terms of the vorticityequation

$$
\boldsymbol {\nabla} \cdot \delta \boldsymbol {j} = \boldsymbol {B} _ {0} \cdot \boldsymbol {\nabla} \left(\frac {\delta j _ {\parallel}}{B _ {0}}\right) + \boldsymbol {\nabla} \cdot \delta \boldsymbol {j} _ {\perp} = 0. \tag {2.12}
$$

Here the fluctuating parallel current density is expressed interms of $\delta A _ { \parallel }$ via the parallel component of the low-frequencyAmpère’s law

$$
\delta j _ {\parallel} = \frac {c}{4 \pi} \boldsymbol {b} \cdot \nabla \times (\nabla \times \delta \boldsymbol {A})
$$

$$
= \frac {c}{4 \pi} \left\{\left[ - \nabla^ {2} + \kappa^ {2} + (\boldsymbol {\nabla} \boldsymbol {b}): (\boldsymbol {\nabla} \boldsymbol {b}) \right] \delta A _ {\parallel} + (\boldsymbol {\nabla} \times \boldsymbol {b}) _ {\parallel} \delta B _ {\parallel} \right.
$$

$$
+ (\boldsymbol {\nabla} \boldsymbol {b}): (\boldsymbol {\nabla} \delta \boldsymbol {A} _ {\perp}) + \boldsymbol {\nabla} \cdot [ (\boldsymbol {\nabla} \boldsymbol {b}) \cdot \delta \boldsymbol {A} _ {\perp} ]
$$

$$
+ (\boldsymbol {\kappa} \cdot \nabla \boldsymbol {b}) \cdot \delta \boldsymbol {A} _ {\perp} + (\boldsymbol {b} \cdot \nabla \delta \boldsymbol {A} _ {\perp}) \cdot \boldsymbol {\kappa} \}, \tag {2.13}
$$

while the fluctuating perpendicular current is obtained fromthe perpendicular component of the force balance

$$
\frac {\partial}{\partial t} \delta (\varrho_ {m} \boldsymbol {u}) = - \boldsymbol {\nabla} \cdot \delta \mathcal {P} + \delta \left(\frac {\boldsymbol {j} \times \boldsymbol {B}}{c}\right). \tag {2.14}
$$

Here as usual we introduced the fluctuating plasma massdensity and flow

$$
\delta \varrho_ {m} = \sum m \langle \delta f \rangle_ {v} \quad \text { and } \quad \delta (\varrho_ {m} \boldsymbol {u}) = \sum m \langle \boldsymbol {v} \delta f \rangle_ {v}, \tag {2.15}
$$

as well as the perturbed stress tensor $\delta \mathcal { P }$

$$
\delta \mathcal {P} = \sum m \langle \boldsymbol {v} \boldsymbol {v} \delta f \rangle_ {v}. \tag {2.16}
$$

Equation (2.14) is readily solved for $\delta \pmb { j } _ { \bot }$ and yields

$$
\begin{array}{l} \left(1 + \frac {\delta B _ {\parallel}}{B _ {0}}\right) \delta \boldsymbol {j} _ {\perp} = \frac {c}{B _ {0}} \boldsymbol {b} \times \left[ \frac {\partial}{\partial t} \delta \left(\varrho_ {m} \boldsymbol {u}\right) + \boldsymbol {\nabla} \cdot \delta \mathcal {P} \right] \\ - \boldsymbol {j} _ {\perp 0} \frac {\delta B _ {\parallel}}{B _ {0}} + (j _ {\parallel 0} + \delta j _ {\parallel}) \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}}. \tag {2.17} \\ \end{array}
$$

Substituting back into Eq. (2.12), one obtains the general formof the vorticity equation

$$
\begin{array}{l} B _ {0} \left(\boldsymbol {b} + \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}}\right) \cdot \boldsymbol {\nabla} \left(\frac {\delta j _ {\parallel}}{B _ {0}}\right) + \delta \boldsymbol {B} _ {\perp} \cdot \boldsymbol {\nabla} \left(\frac {j _ {\parallel 0}}{B _ {0}}\right) + \delta B _ {\parallel} \nabla_ {\parallel} \left(\frac {\delta j _ {\parallel}}{B _ {0}} + \frac {j _ {\parallel 0}}{B _ {0}}\right) \\ - \left(\boldsymbol {j} _ {0} + \delta \boldsymbol {j}\right) \cdot \boldsymbol {\nabla} \left(\frac {\delta B _ {\parallel}}{B _ {0}}\right) + \boldsymbol {\nabla} \cdot \left[ \frac {c}{B _ {0}} \boldsymbol {b} \times \left(\frac {\partial}{\partial t} \delta \left(\varrho_ {m} \boldsymbol {u}\right) + \boldsymbol {\nabla} \cdot \delta \mathcal {P}\right) \right] = 0. \tag {2.18} \\ \end{array}
$$

Equations (2.9), (2.10), and (2.18) form the closed set ofdynamic equations formally governing the low-frequencyresponse of a quasineutral, finite $\mathopen { } \mathclose \bgroup \left. - \beta , \aftergroup \egroup \right.$ magnetized plasma, oncethe perturbed particle distribution function $\delta f$ is given and theperpendicular magnetic field fluctuation is obtained byEq. (2.11). Note that they still hold for finite plasma rotation,about which no assumption has been made so far. Meanwhile,Eqs. (2.13) and (2.17) are considered as definitions for $\delta \boldsymbol { j } _ { \parallel }$ and$\delta \pmb { j } _ { \bot }$ , and Eqs. (2.15) and (2.16) are used for $\delta ( \varrho _ { m } \pmb { u } )$ and $\delta { \mathcal P } .$ . Infact, given $\delta A _ { \parallel }$ and $\delta \boldsymbol { B } _ { \parallel } = \boldsymbol { b } \cdot \boldsymbol { \nabla } \times \delta \boldsymbol { A }$ ð Þ, and noting the Coulombgauge $\pmb { \nabla } \cdot \delta \pmb { A } = 0 , \delta \pmb { A }$ ¼is uniquely determined. By construc-¼tion, Eqs. (2.9), (2.10), and (2.18), for wavelengths that aremuch longer than the Debye length, are completely equivalentto the gyrokinetic Maxwell equations (Brizard and Hahm,2007), once the perturbed particle fluid moments are expressedin terms of the perturbed gyrocenter fluid moments (Brizard,1992). These equations are also equivalent to the formulationadopted in most literature, once the parallel Ampère’s law isemployed in the vorticity equation (2.18).

# C. Ordering estimates of vorticity equation and physicaltime scales

Unlike most treatments available in the literature, thepresent theoretical framework does not assume any particularordering of the perpendicular wavelength with respect tocharacteristic equilibrium spatial scales: this is the reason whyEqs. (2.10), (2.11), and (2.13) maintain terms that depend onequilibrium geometry, which may be important when treatinglong-wavelength modes (Qin, Tang, and Rewoldt, 1998, 1999;Brizard and Hahm, 2007). However, while the nonlinearformal kinetic equations governing collisionless plasmas inthe drift-kinetic limit (vanishing Larmor radius) were given byKulsrud (1983), expressions of the perturbed particle in termsof the perturbed gyrocenter fluid moments (Brizard, 1992),valid for general low-frequency fluctuations and at arbitrarywavelengths are still not available at present. Nonetheless,Eqs. (2.9), (2.10), and (2.18) allow a detailed discussion of therelative importance of various contributions and, ultimately,the derivation of a set of reduced nonlinear equations, whichwill be used in the present work.

The first term in the vorticity equation (2.18) represents thelinear magnetic field line bending, which we denote as $\mathcal { O } ( 1 )$ .ð ÞThe second one is its nonlinear extension, related to theperpendicular Maxwell stress, ordered as ${ \sim } \epsilon _ { \perp } \epsilon _ { \delta } / \epsilon _ { \omega }$(cf. Sec. II.A). The third term, representing the kink drive,is of the order of ${ \sim } \epsilon _ { F } / \epsilon _ { \perp }$ . Meanwhile, the fourth to seventhterms containing $\delta B _ { \parallel }$ are, respectively, of the order of $\beta \epsilon _ { \delta }$ ,$\beta \epsilon _ { B } / \epsilon _ { \perp } , \ \beta ^ { 2 } \epsilon _ { F } / \epsilon _ { B } .$ , and $\beta ^ { 2 } \epsilon _ { \perp } \epsilon _ { \delta } / \epsilon _ { \omega } .$ The last two terms inEq. (2.18) represent the plasma inertia response and the stresstensor contribution, which includes the usual Reynolds stressas well as the divergence of the nonlinear diamagnetic current.The linear plasma inertia response is of the order of${ \sim } \omega ^ { 2 } / k _ { \parallel } ^ { 2 } v _ { A } ^ { 2 } ,$ , whereas its nonlinear contribution is an order${ \sim } \epsilon _ { \delta } / \epsilon _ { \perp }$ higher. The stress tensor linear contribution is of thesame order as the inertia term, while the nonlinear pressurestress tensor response is ${ \sim } ( \epsilon _ { \delta } \epsilon _ { \perp } / \epsilon _ { \omega } ) ( \omega ^ { 2 } / k _ { \parallel } ^ { 2 } v _ { A } ^ { 2 } )$ , the same asthe Maxwell stress.

From these estimates, we note that while the perpendicularMaxwell stress and the pressure stress tensor contribution areof the same order, $\sim \epsilon _ { \perp } \epsilon _ { \delta } / \epsilon _ { \omega } ,$ the inertia (polarization) non-linearity is of the order of ${ \sim } \epsilon _ { \delta } / \epsilon _ { \perp }$ . Therefore, we cananticipate that for $\epsilon _ { \perp } ^ { 2 } \sim \epsilon _ { \omega }$ there will be a transition fromnonlinear dynamics dominated by the polarization response(Sagdeev and Galeev, 1969), where the nonlinear MHDdescription is reasonably applicable, to a regime wheredominant nonlinear interactions are due to the pressure stresstensor and Maxwell stress, which is the typical condition ofgyrokinetic plasma behavior. This transition, first pointed outby Hasegawa and Chen (1976) for kinetic Alfven waves ´(KAWs), is further discussed in Sec. IV.B and has importantconsequence on the spectral features of Alfven waves and´related transport processes (Chen and Zonca, 2011).

Applying the same orderings to other terms in Eq. (2.18), itcan also be concluded that in tokamaks of current interest,where $\beta \lesssim \mathcal { O } ( \epsilon _ { B } / \epsilon _ { F } ) \sim \mathcal { O } ( 1 0 ^ { - 1 } )$ , the linear terms ∝ $\delta B _ { \parallel }$ are${ \sim } \beta \epsilon _ { B } / \epsilon _ { \perp }$ and ${ \sim } \beta ^ { 2 } \epsilon _ { F } / \epsilon _ { \omega } \sim \beta ^ { 2 } \epsilon _ { F } / \epsilon _ { B } \lesssim \beta$ and, hence, generallynegligible. However, more careful consideration is neededconcerning the nonlinear behavior. For $\epsilon _ { \omega } > \epsilon _ { \perp } ^ { 2 }$ , the polari-zation nonlinearity overwhelms the Maxwell stress and thepressure stress tensor nonlinearity, and the nonlinear $\delta B _ { \parallel }$contribution is negligible provided that

$$
\begin{array}{l} \mathcal {O} (\epsilon_ {\delta} / \epsilon_ {\perp}) \gg \mathcal {O} (\beta \epsilon_ {\delta}; \beta^ {2} \epsilon_ {\perp} \epsilon_ {\delta} / \epsilon_ {\omega}) \\ \Rightarrow \mathcal {O} (\epsilon_ {\perp} ^ {- 1}) > \mathcal {O} (\epsilon_ {\omega} ^ {1 / 2} / \epsilon_ {\perp}) > \mathcal {O} (1) > \beta , \\ \end{array}
$$

which is readily satisfied for laboratory plasmas. In theopposite limit, $\epsilon _ { \omega } < \epsilon _ { \perp } ^ { 2 }$ , Maxwell stress and pressure stresstensors are also typically larger than the nonlinear $\delta B _ { \parallel }$contribution, since

$$
\mathcal {O} (\epsilon_ {\perp} \epsilon_ {\delta} / \epsilon_ {\omega}) \gg \mathcal {O} (\beta \epsilon_ {\delta}; \beta^ {2} \epsilon_ {\perp} \epsilon_ {\delta} / \epsilon_ {\omega}).
$$

However, for long-wavelength incompressible SAWs in uni-form plasmas, satisfying $\omega ^ { \bar { 2 } } = k _ { \parallel } ^ { 2 } v _ { A } ^ { 2 }$ , Reynolds and Maxwellstresses cancel exactly, yielding the well-known properties ofthe Alfvenic state ´ (Alfven, 1942 ´ , 1950; Walen, 1944 ´ ; Elsasser,1956; Hasegawa and Sato, 1989), discussed in Sec. IV.B.Although a realistic system can approach only the Alfvenic ´state, it is in this case important to make sure that residualeffects of nonexact cancellations of Reynolds and Maxwellstresses remain more significant than the $\delta B _ { \parallel }$ nonlinear term.

Since it is possible to formally write $\omega = \omega _ { 0 } + i \partial _ { i }$ , with ω0¼ þthe typical linear mode frequency, the significance of thenonlinear terms also depends on the relative time scales ofthe phenomena they produce in the dynamic evolution of thesystem. Ignoring the nonlinear $\delta B _ { \parallel }$ contribution for ${ \epsilon _ { \omega } } < \epsilon _ { \perp } ^ { 2 }$thus sets a minimum constraint on both the linear $( \gamma _ { L } )$ andnonlinear $( \tau _ { N L } ^ { - 1 } )$ rates, i.e.,

$$
\left| \gamma_ {L} / \omega_ {0} \right| \sim \left| \omega_ {0} \tau_ {N L} \right| ^ {- 1} \gg \mathcal {O} \left(\beta \epsilon_ {\delta}; \beta^ {2} \epsilon_ {\perp} \epsilon_ {\delta} / \epsilon_ {\omega}\right).
$$

Thus, one needs to keep these self-consistency requirementsin mind when making numerical simulations or theoreticalanalyses close to the marginal stability condition and/orexamining a long time-scale behavior. In fact, nonlinearAlfven wave behavior and self-consistent interactions with ´EPs in fusion plasmas (see Sec. IV) are characterized by$\tau _ { N L } \sim \gamma _ { L } ^ { - 1 } \sim \epsilon _ { B } \dot { \epsilon _ { F } ^ { - 1 } } \beta ^ { - 1 } \omega ^ { - 1 } \ll \epsilon _ { B } ^ { - 1 } \epsilon _ { \omega } ^ { - 1 } \Omega ^ { - 1 }$ . For typical low-βtoroidal plasmas $[ \beta \lesssim \mathcal { O } ( \epsilon _ { B } / \epsilon _ { F } ) \sim \mathcal { O } ( 1 0 ^ { - 1 } ) ]$ , which are theðmain focus of this work, ∝ $\delta B _ { \parallel }$ Þ ð Þterms in Eq. (2.18) typicallyaffect the mode dynamics on time scales that are longer than$\tau _ { N L }$ . Thus, they can be consistently neglected in the presentanalysis. However, these terms may become important whenconsidering longer time-scale behavior, $\mathrm { e . g . , ~ } \tau _ { N L } \sim \epsilon _ { \omega } ^ { - 1 } \omega ^ { - 1 }$ ,where $\beta ^ { 2 } \ll \epsilon _ { \omega } / \epsilon _ { \perp }$ may not be so well satisfied in tight aspect-ratio tokamaks (Cox and MAST Team, 1999; Ono et al.,2000). These self-consistency requirements on linear andnonlinear rates must also be obeyed when looking at modenonlinear dynamics to explore the global variations of plasmaequilibrium on the transport time scale [see Eqs. (2.1) and(2.2)]. Although this is an important issue as the forefront ofmagnetic fusion research, it is outside the scope of this review.

In Sec. II.D, the reduced nonlinear gyrokinetic forms ofgoverning equations are derived specifically for low-β plas-mas, which may be readily adopted for the description of theDAW dynamics in tokamaks (Mikhailovskii and Rudakov,1963; Hasegawa and Chen, 1976; Tang and Luhmann, 1976;Chen et al., 1978; Tang, Connor, and Hastie, 1980; Friemanand Chen, 1982; Hahm, Lee, and Brizard, 1988; Scott, 1997).

# D. Reduced equations for low-β drift Alfven waves ´

Since all the works in this review are limited to time scales

$$
\left| \omega_ {0} \tau_ {N L} \right| ^ {- 1} \sim \left| \gamma_ {L} / \omega_ {0} \right| \gg \epsilon_ {\omega},
$$

we may self-consistently neglect $\delta B _ { \parallel }$ terms (cf. Sec. II.C) andfollowing Chen et al. (2001) derive the nonlinear gyrokineticvorticity equation by taking moments of the nonlineargyrokinetic equation of Frieman and Chen (1982). Note thatthis is equivalent to describing the gyrocenter Hamiltonian upto ${ \sim } \epsilon _ { \delta }$ linear terms. For longer time scales, we need to include${ \sim } \epsilon _ { \delta } ^ { 2 }$ terms to ensure the exact conservation of the gyrokineticenergy (Brizard and Hahm, 2007).

It can be readily shown that the particle distributionfunction f can be written as

$$
\begin{array}{l} f = e ^ {- \rho \cdot \nabla} \left[ \bar {F} - \frac {e}{m} \left(\frac {\partial \bar {F}}{\partial \mathcal {E}} + \frac {1}{B _ {0}} \frac {\partial \bar {F}}{\partial \mu}\right) \langle \delta L _ {g} \rangle \right] \\ + \frac {e}{m} \left[ \frac {\partial \bar {F}}{\partial \mathcal {E}} \delta \phi + \frac {1}{B _ {0}} \frac {\partial \bar {F}}{\partial \mu} \delta L \right], \tag {2.19} \\ \end{array}
$$

where $\bar { F }$ is the gyrocenter distribution function (Brizard andHahm, 2007), $e ^ { - \bar { \rho } \cdot \bar { \pmb { v } } }$ is the transformation from guiding centerto particle coordinates, $\pmb { \rho } \equiv \Omega ^ { - 1 } \pmb { b } \times \pmb { \nu } , \left. \cdots \cdot \right.$ denotes gyrophaseaveraging, $\mathcal { E } = v ^ { 2 } / 2$ h- - -iis the energy per unit mass, $\mu$ is the¼magnetic moment adiabatic invariant $\mu = v _ { \perp } ^ { 2 } / ( 2 B _ { 0 } ) + \cdots ,$and

$$
\delta L _ {g} = \delta \phi_ {g} - \frac {v _ {\parallel}}{c} \delta A _ {\parallel g} = e ^ {\rho \cdot \nabla} \delta L = e ^ {\rho \cdot \nabla} \left(\delta \phi - \frac {v _ {\parallel}}{c} \delta A _ {\parallel}\right). \tag {2.20}
$$

In Eq. (2.19), all terms that are not acted upon by $e ^ { - { \boldsymbol { \rho } } \cdot \mathbf { V } }$ are theadiabatic response of the particle distribution function,the other terms representing the nonadiabatic response ofthe guiding-center distribution. Up to order $\mathcal { O } ( \epsilon _ { \delta } )$ , one canð Þfurther reduce Eq. (2.19) to the following decomposition forthe fluctuating particle distribution function (Frieman andChen, 1982):

$$
\delta f = e ^ {- \rho \cdot \nabla} \left[ \delta g - \frac {e}{m} \frac {1}{B _ {0}} \frac {\partial \bar {F} _ {0}}{\partial \mu} \langle \delta L _ {g} \rangle \right] + \frac {e}{m} \left[ \frac {\partial \bar {F} _ {0}}{\partial \mathcal {E}} \delta \phi + \frac {1}{B _ {0}} \frac {\partial \bar {F} _ {0}}{\partial \mu} \delta L \right], \tag {2.21}
$$

where the fluctuating gyrocenter distribution function $\delta \bar { F }$ isrelated to the nonadiabatic response $\delta g$ as

$$
\delta \bar {F} = \delta g + \frac {e}{m} \frac {\partial \bar {F} _ {0}}{\partial \mathcal {E}} \left\langle \delta L _ {g} \right\rangle , \tag {2.22}
$$

and $\delta g$ obeys the following nonlinear gyrokinetic equation(Frieman and Chen, 1982):

$$
\begin{array}{l} \left(\frac {\partial}{\partial t} + v _ {\parallel} \nabla_ {\parallel} + \boldsymbol {v} _ {d} \cdot \boldsymbol {\nabla} _ {\perp}\right) \delta g \\ = - \left(\frac {e}{m} \frac {\partial}{\partial t} \langle \delta L _ {g} \rangle \frac {\partial \bar {F} _ {0}}{\partial \mathcal {E}} + \frac {c}{B _ {0}} \boldsymbol {b} \times \boldsymbol {\nabla} \langle \delta L _ {g} \rangle \cdot \boldsymbol {\nabla} \bar {F} _ {0}\right) \\ - \frac {c}{B _ {0}} \boldsymbol {b} \times \nabla \left\langle \delta L _ {g} \right\rangle \cdot \nabla \delta g. \tag {2.23} \\ \end{array}
$$

Here the magnetic-drift velocity $\nu _ { d }$ is

$$
\boldsymbol {v} _ {d} = \frac {\boldsymbol {b}}{\Omega} \times (\mu \nabla B _ {0} + \kappa v _ {\parallel} ^ {2}) \simeq \frac {(\mu B _ {0} + v _ {\parallel} ^ {2})}{\Omega} \boldsymbol {b} \times \kappa , \tag {2.24}
$$

where $\nabla B _ { 0 } \simeq \kappa B _ { 0 }$ in the low-β limit and is consistentwith well-known cancellations in the linear vorticityequation, arising from the perpendicular pressure balance,Eq. (2.7), and plasma equilibrium condition (Hasegawa andSato, 1989). In the long-wavelength limit, Eq. (2.23) hasto be slightly modified to account for the perturbedgyrocenter motion at $\mathcal { O } ( \epsilon _ { \delta } )$ being given by (Brizard andHahm, 2007)

$$
\begin{array}{l} \delta \dot {\bar {X}} _ {\perp} = \frac {c}{B _ {0}} \boldsymbol {b} \times \nabla \left\langle \delta L _ {g} \right\rangle + \frac {v _ {\parallel}}{B _ {0}} \kappa \left\langle \delta A _ {\parallel g} \right\rangle \\ = \frac {c}{B _ {0}} \boldsymbol {b} \times \boldsymbol {\nabla} \left\langle \delta \phi_ {g} \right\rangle + v _ {\parallel} \frac {\left\langle \delta \boldsymbol {B} _ {\perp g} \right\rangle}{B _ {0}}, \tag {2.25} \\ \end{array}
$$

with $\langle \delta \pmb { B } _ { \perp g } \rangle = \pmb { \nabla } \times \pmb { b } \langle \delta \pmb { A } _ { \parallel g } \rangle$ . As shown by Qin, Tang, andh i ¼ h iRewoldt (1998, 1999), this distinction is important for thelinear response only, since the nonlinear $\mathbfcal { E } \times \mathbfcal { B }$ convection andnonlinear line bending are small at $\epsilon _ { \perp } ^ { 2 } < \epsilon _ { \omega }$ (see Sec. II.B).For simplicity and hence clarity, Eq. (2.23) assumes noequilibrium plasma rotation that, however, can be taken intoaccount by nonlinear gyrokinetic theory [see, e.g., Brizard andHahm (2007)].

The following nonlinear gyrokinetic vorticity equation(Chen et al., 2001) can then be derived from Eq. (2.23) actedupon by $\sum e e ^ { - \boldsymbol { \rho } \cdot \boldsymbol { \nabla } }$ and integrated in velocity space (Zonca andChen, 2014b):

$$
\begin{array}{l} B _ {0} \left(\nabla_ {\parallel} + \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}} \cdot \boldsymbol {\nabla}\right) \left(\frac {\delta j _ {\parallel}}{B _ {0}}\right) - \boldsymbol {\nabla} \cdot \sum \left\langle \frac {e ^ {2}}{m} \frac {2 \mu}{\Omega^ {2}} \left(B _ {0} \frac {\partial \bar {F} _ {0}}{\partial \mathcal {E}} + \frac {\partial \bar {F} _ {0}}{\partial \mu}\right) \left(\frac {J _ {0} ^ {2} - 1}{\lambda^ {2}}\right) \right\rangle_ {v} \boldsymbol {\nabla} _ {\perp} \frac {\partial}{\partial t} \delta \phi \\ - \sum e c \boldsymbol {b} \times \nabla \left\langle \frac {2 \mu}{\Omega^ {2}} \bar {F} _ {0} \left(\frac {J _ {0} ^ {2} - 1}{\lambda^ {2}}\right) \right\rangle_ {v} \cdot \nabla \nabla_ {\perp} ^ {2} \delta \phi + \frac {c}{B _ {0}} \boldsymbol {b} \times \boldsymbol {\kappa} \cdot \nabla \sum \left\langle m (\mu B _ {0} + v _ {\parallel} ^ {2}) J _ {0} \delta g \right\rangle_ {v} \\ + \delta \boldsymbol {B} _ {\perp} \cdot \boldsymbol {\nabla} \left(\frac {j _ {\parallel 0}}{B _ {0}}\right) + \sum e \left\langle J _ {0} \left[ \frac {c}{B _ {0}} \boldsymbol {b} \times \boldsymbol {\nabla} (J _ {0} \delta \phi) \cdot \boldsymbol {\nabla} \delta g \right] - \frac {c}{B _ {0}} \boldsymbol {b} \times \boldsymbol {\nabla} \delta \phi \cdot \boldsymbol {\nabla} (J _ {0} \delta g) \right\rangle_ {v} \\ + \frac {c}{B _ {0}} \boldsymbol {b} \times \boldsymbol {\nabla} \delta \phi \cdot \boldsymbol {\nabla} \left[ \boldsymbol {\nabla} \cdot \sum \left\langle \frac {e ^ {2}}{m} \frac {2 \mu}{\Omega^ {2}} \frac {\partial \bar {F} _ {0}}{\partial \mu} \left(\frac {1 - J _ {0} ^ {2}}{\lambda^ {2}}\right) \right\rangle_ {v} \boldsymbol {\nabla} _ {\perp} \delta \phi \right] = 0. \tag {2.26} \\ \end{array}
$$

Here $J _ { 0 }$ is the Bessel function of argument λ and $\lambda ^ { 2 } =$$2 \mu B _ { 0 } k _ { \perp } ^ { 2 } / \Omega ^ { 2 }$ ¼. Nonlinear plasma behavior enters implicitly,in the pressure curvature coupling with $\delta g ,$ and explicitly,through the perpendicular Maxwell stress (nonlinear linebending) and the next to last term on the left-hand side,which can be shown to be connected with nonlineardiamagnetic response and gyrokinetic generalization ofthe Reynolds stress. Note that Eq. (2.26) is pertinentto the short-wavelength regime $( \epsilon _ { \perp } ^ { 2 } > \epsilon _ { \omega } ) .$ , consistent withthe gyrokinetic ordering discussed in Sec. II.A. In the$\epsilon _ { \perp } ^ { 2 } \lesssim \epsilon _ { \omega }$ long-wavelength limit, it is necessary to includean additional term on the left-hand side of Eq. (2.26),representing the divergence of the nonlinear polarizationcurrent due to mass density fluctuation, i.e.,

$$
- \frac {c ^ {2}}{4 \pi} \boldsymbol {\nabla} \cdot \left(\frac {\delta \varrho_ {m}}{\varrho_ {m 0} v _ {A} ^ {2}} \boldsymbol {\nabla} _ {\perp} \frac {\partial}{\partial t} \delta \phi\right). \tag {2.27}
$$

Meanwhile, the quasineutrality condition equation (2.9)can be rewritten as

$$
\begin{array}{l} \sum \left\langle \frac {e ^ {2}}{m} \frac {\partial \bar {F} _ {0}}{\partial \mathcal {E}} \right\rangle_ {v} \delta \phi + \boldsymbol {\nabla} \cdot \sum \left\langle \frac {e ^ {2}}{m} \frac {2 \mu}{\Omega^ {2}} \frac {\partial \bar {F} _ {0}}{\partial \mu} \left(\frac {J _ {0} ^ {2} - 1}{\lambda^ {2}}\right) \right\rangle_ {v} \boldsymbol {\nabla} _ {\perp} \delta \phi \\ + \sum \left\langle e J _ {0} (\lambda) \delta g \right\rangle_ {v} = 0. \tag {2.28} \\ \end{array}
$$

The presence of $J _ { 0 }$ and of velocity-space integralsinvolving δg in Eqs. (2.26) and (2.28) shows that theyare integrodifferential equations. Given that $\delta \pm =$$[ \pmb { \nabla } \times ( \pmb { b } \delta A _ { \parallel } ) ] _ { \perp }$ and $\begin{array} { r } { \delta B _ { \parallel } = \mathbf { \hat { ( } nabla } \mathbf { \nabla } \mathbf { v } \times \mathbf { \boldsymbol { b } } ) _ { \parallel } \delta A _ { \parallel } , ^ { 4 } } \end{array}$ ¼these equations½ ð Þ ¼ ð Þare closed by the nonlinear gyrokinetic equation (2.23),along with Eq. (2.25), and by the reduced form of theparallel Ampère’s law, Eq. (2.13),

$$
\begin{array}{l} \delta j _ {\parallel} = \frac {c}{4 \pi} \boldsymbol {b} \cdot \nabla \times (\nabla \times \delta \boldsymbol {A}) \\ = \frac {c}{4 \pi} [ - \nabla^ {2} + \kappa^ {2} + (\boldsymbol {\nabla} \boldsymbol {b}): (\boldsymbol {\nabla} \boldsymbol {b}) + (\boldsymbol {\nabla} \times \boldsymbol {b}) _ {\parallel} ^ {2} ] \delta A _ {\parallel}. \tag {2.29} \\ \end{array}
$$

Equations (2.26)–(2.29) are the governing gyrokineticequations for low-β DAWs, adopted throughout this workto investigate their nonlinear dynamics on time scales$\gamma _ { L } \tau _ { N L } \sim 1$ .

Equations (2.26)–(2.29) need to be supplemented byequations governing zonal structures, i.e., for fluctuationsthat have $k _ { \parallel } \equiv 0$ identically in the whole plasma5 and playcrucial roles in regulating DAW dynamics, as shown inSec. IV. First we note that Eqs. (2.26) and (2.28) are notindependent for $\delta \phi _ { z }$ z (Chen et al., 2001), with the subscript zstanding for zonal. While Eq. (2.26) governs the evolution of$\delta \phi _ { z } , \delta A _ { \parallel z }$ is governed by Eq. (2.29), with the zonal current$\delta j _ { \parallel z }$ computed from the solution of Eq. (2.23). Assumingconsistently throughout this review that $\delta { j _ { \parallel } }$ is carried byelectrons and that $\bar { k } _ { \perp } ^ { 2 } \delta _ { e } ^ { 2 } \sim \epsilon _ { \perp } ^ { 2 } \delta _ { e } ^ { 2 } / \rho _ { i } ^ { 2 } \ll 1$ , with $\delta _ { e } = c / \omega _ { p e }$ thecollisionless skin depth and $\omega _ { p e }$ ¼the electron plasma fre-quency, Eq. (2.29) for the zonal current becomes essentially$\delta j _ { \parallel z e } \simeq 0$ , which reads

$$
\frac {\partial}{\partial t} \delta A _ {\parallel z} = \left(\frac {c}{B _ {0}} \boldsymbol {b} \times \nabla \delta A _ {\parallel} \cdot \nabla \delta \psi\right) _ {z}, \tag {2.30}
$$

after a straightforward calculation of $\delta f _ { z e }$ from Eq. (2.23),

$$
\frac {\partial}{\partial t} \delta f _ {z e} = \frac {e}{T _ {e}} \frac {v _ {\parallel}}{c} \bar {F} _ {0 e} \left(\frac {\partial}{\partial t} \delta A _ {\parallel} - \frac {c}{B _ {0}} \boldsymbol {b} \times \nabla \delta A _ {\parallel} \cdot \nabla \delta \psi\right) _ {z},
$$

with δψ defined by

$$
\boldsymbol {b} \cdot \nabla \delta \psi \equiv - \frac {1}{c} \frac {\partial}{\partial t} \delta A _ {\parallel}, \tag {2.31}
$$

for given $\delta A _ { \parallel }$ with $k _ { \parallel } \neq 0$ . Note that $\operatorname { E q . }$ (2.30) can also bereadily derived from a massless electron force balance along$\mathbf { { \cal B } } _ { 0 } .$ When considering DAWs excited by EPs, Eq. (2.26) canbe further reduced, as done in Sec. II.E.

# E. Drift Alfven waves excited by energetic particles in low- ´ βfusion plasmas

In burning plasmas, EPs are characterized by an energydensity, which is comparable to that of the thermal plasma, sothat $\beta _ { E } \sim \beta .$ . However, due to the significantly higher energy$T _ { 0 i } / T _ { 0 E } = \mathcal { O } ( 1 0 ^ { - 2 } )$ , the EP density is typically low,$n _ { 0 E } / n _ { 0 i } \sim T _ { 0 i } / T _ { 0 E } .$ Þ Thus, it is generally possible to considerreactor relevant plasmas consisting of two components (Chen,White, and Rosenbluth, 1984): a core or thermal plasmacomponent, essentially providing an isotropic Maxwellianbackground made of electrons (e) and ions (i), and anenergetic component (E), which is often anisotropic andnon-Maxwellian.

A detailed discussion of the general wavelength andfrequency orderings for the case of DAWs resonantly excitedby EPs in space plasmas was given by Chen and Hasegawa(1991) and later by Zonca and Chen (2006) for low-βlaboratory plasmas, where

$$
n _ {0 E} / n _ {0 i} \sim T _ {0 i} / T _ {0 E} = \mathcal {O} (1 0 ^ {- 2}) \lesssim \beta_ {i} \sim \beta_ {E} \lesssim \mathcal {O} (1 0 ^ {- 1}). \tag {2.32}
$$

Meanwhile, most unstable EP-driven modes are characterizedby $| k _ { \theta } \rho _ { E } | \lesssim 1$ (Berk, Breizman, and Ye, 1992b; Fu and Cheng,j j1992; Tsai and Chen, 1993; Chen, 1994), where $\rho _ { E }$ is the EPLarmor radius. More precisely, $\rho _ { E }$ represents the characteristicEP magnetic-drift orbit width, corresponding to the relevantwave-particle resonance and typically larger than the EPLarmor radius. Finally, thermal electrons typically have$v _ { t e } \gg v _ { A } .$ , corresponding to $\beta \gg m _ { e } / m _ { i }$ , and hence can beapproximated as a massless fluid. These orderings, in additionto those of Sec. II.A and the low $- \beta$ assumption used inSec. II.D, allow us to further simplify Eqs. (2.26) and (2.28),while maintaining an accurate description of nonlineardynamics of SAW excited by EPs.

From Eq. (2.23), the thermal electron response as amassless fluid $( | v _ { \parallel } \nabla _ { \parallel } | \gg | \partial _ { t } |$ and $| v _ { \parallel } \delta B _ { \perp } | \gg | c \delta E _ { \perp } | )$ is

$$
\left(\boldsymbol {b} + \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}}\right) \cdot \boldsymbol {\nabla} \delta g _ {e} = - \left(\frac {e}{m _ {e} c} \frac {\partial \delta A _ {\parallel}}{\partial t} \frac {\partial \bar {F} _ {0 e}}{\partial \mathcal {E}} + \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}} \cdot \boldsymbol {\nabla} \bar {F} _ {0 e}\right). \tag {2.33}
$$

Here e denotes the positive electron charge and core electronresponse due to particles near the trapped to circulatingparticle boundary has been neglected. Using Eq. (2.33) fora Maxwellian electron core to explicitly evaluate the corre-sponding perturbed electric charge and recalling Eq. (2.31),the quasineutrality condition, Eq. (2.28) acted upon by$\left( \pmb { b } + \delta \pmb { B } _ { \perp } / \pmb { B } _ { 0 } \right) \cdot \pmb { \nabla }$ can be cast as (Zonca and Chen, 2014b)

$$
\begin{array}{l} \frac {n _ {0 e} e ^ {2}}{T _ {0 e}} \left[ \boldsymbol {b} \cdot \boldsymbol {\nabla} (\delta \phi - \delta \psi) + \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}} \cdot \boldsymbol {\nabla} \delta \phi \right] \\ = \left(\boldsymbol {b} + \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}}\right) \cdot \nabla \sum_ {\neq e} (e \langle \delta f \rangle_ {v} + e \langle \bar {F} _ {0} \rangle_ {v}), \tag {2.34} \\ \end{array}
$$

where $\sum _ { \neq e }$ denotes a summation on particle species exceptfor core electrons and equilibrium charge neutrality has beenused explicitly. Note that Eq. (2.34) is just the extended Ohm’slaw

$$
\left(\boldsymbol {b} + \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}}\right) \cdot \delta \boldsymbol {E} = - \left(\boldsymbol {b} + \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}}\right) \cdot \frac {\nabla P _ {e}}{n _ {0 e} e}, \tag {2.35}
$$

having assumed isothermal electron response. Furthermore,the ordering of Eq. (2.32) allows ignoring the contribution ofEPs to the plasma density,6 while the wavelength ordering$| k _ { \theta } \rho _ { E } | \lesssim 1$ indicates that ${ \epsilon _ { \perp } } \ll 1$ for the core plasma compo-j jnent. Thus, the quasineutrality condition, Eq. (2.28) or (2.34),at the lowest order reduces to the ideal MHD approximation$\delta E _ { \parallel } = 0$ or δϕ  δψ.

¼ ¼The gyrokinetic vorticity equation is also greatly simplifiedwith the additional ordering introduced in this section andcan be shown to yield [see Zonca and Chen (2014b) fordetails]

$$
\begin{array}{l} B _ {0} \left(\nabla_ {\parallel} + \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}} \cdot \boldsymbol {\nabla}\right) \left(\frac {\delta j _ {\parallel}}{B _ {0}}\right) \\ - \frac {c ^ {2}}{4 \pi} \boldsymbol {\nabla} \cdot \left\{\left[ \left(1 + \frac {\delta \varrho_ {m}}{\varrho_ {m 0}}\right) \frac {1}{v _ {A} ^ {2}} + \frac {3 \pi}{B _ {0} ^ {2}} \left(\frac {P _ {0 \perp i}}{\Omega_ {i} ^ {2}} + \frac {P _ {0 \perp E}}{\Omega_ {E} ^ {2}}\right) \nabla_ {\perp} ^ {2} \right] \boldsymbol {\nabla} _ {\perp} \frac {\partial}{\partial t} \delta \phi \right\} \\ + \frac {c ^ {2}}{4 \pi} \boldsymbol {b} \times \boldsymbol {\nabla} \left[ \frac {4 \pi}{B _ {0} ^ {2}} \left(\frac {P _ {0 \perp i}}{\Omega_ {i}} + \frac {P _ {0 \perp E}}{\Omega_ {E}}\right) \right] \cdot \boldsymbol {\nabla} \nabla_ {\perp} ^ {2} \delta \phi \\ + \frac {c}{B _ {0}} \boldsymbol {b} \times \boldsymbol {\kappa} \cdot \nabla \sum \left\langle m \left(\mu B _ {0} + v _ {\parallel} ^ {2}\right) J _ {0} \delta g \right\rangle_ {v} + \delta \boldsymbol {B} _ {\perp} \cdot \nabla \left(\frac {j _ {\parallel 0}}{B _ {0}}\right) \\ + \sum_ {\neq e} \frac {e c}{2 \Omega^ {2}} \left\{\boldsymbol {b} \times \boldsymbol {\nabla} \left(\nabla_ {\perp} ^ {2} \delta \phi\right) \cdot \boldsymbol {\nabla} \langle \mu \delta g \rangle_ {v} - \boldsymbol {b} \times \boldsymbol {\nabla} \delta \phi \cdot \boldsymbol {\nabla} \langle \mu \nabla_ {\perp} ^ {2} \delta g \rangle_ {v} \right. \\ - \nabla_ {\perp} ^ {2} [ \boldsymbol {b} \times \boldsymbol {\nabla} \delta \phi \cdot \boldsymbol {\nabla} \langle \mu \delta g \rangle_ {v} ] \} = 0. \tag {2.36} \\ \end{array}
$$

Here we used the definition $P _ { 0 \perp } = \langle m \mu B _ { 0 } \bar { F } _ { 0 } \rangle$ v and adopted¼ h ithe long-wavelength limit for both thermal and energetic ions.In this way, note that energetic ions,7 even though they do notcontribute to plasma inertia due to Eq. (2.32), contribute bothto a finite Larmor radius correction to the plasma inertia(KAW) (Briguglio et al., 1995) and to the diamagneticresponse (Wang et al., 2011; Lauber et al., 2012) (seeSec. III.C), for these terms depend explicitly on perpendicularpressure. Note also that we omitted the long-wavelengthformal expansions of pressure gradient curvature couplingfor simplicity and clarity of the physics presentation.

In the case of highly energetic ions, the gyrokinetic vorticityequation (2.26), formally viewed as the fluctuating chargecontinuity equation, i.e., $\begin{array} { r } { \pmb { \nabla } \cdot \delta \pmb { j } = 0 , } \end{array}$ can be read as currents¼in the core component balancing the “charge uncovering”(charge separation) effect due to the large EP orbits(Rosenbluth, 1982; Berk et al., 1985). This interpretationwas originally proposed by Rosenbluth (1982) in stabilityanalyses of tandem mirror and elmo bumpy torus configu-rations. The corresponding reduced form of Eq. (2.26) canthen be obtained taking $J _ { 0 } \to 0$ in EP contributions, whilethe thermal plasma component is still described by the long-wavelength limit as in Eq. (2.36). This approach to chargeuncovering was reproposed by Mikhailovskii et al. (2004)and Sharapov, Mikhailovskii, and Huysmans (2004) toinvestigate the effects of nonresonant EPs on MHD insta-bilities. A general description, valid for arbitrary wave-lengths, can be obtained by noting that magnetic-drift orbitsof highly suprathermal EPs are typically much larger thantheir Larmor radius. Thus, taking the drift-kinetic limit$( J _ { 0 } = 1 )$ for EPs is consistent with both small and large¼EP magnetic-drift orbit limits and adequately renders bothresonant and nonresonant EP dynamics, including theirnearly adiabatic response to short-wavelength modes [seeZonca and Chen (2006) for an in-depth discussion of theseissues]. For this reason, EP contribution to KAW anddiamagnetic terms can be formally neglected inEq. (2.36), which further reduces to

$$
\begin{array}{l} B _ {0} \left(\nabla_ {\parallel} + \frac {\delta \boldsymbol {B} _ {\perp}}{B _ {0}} \cdot \boldsymbol {\nabla}\right) \left(\frac {\delta j _ {\parallel}}{B _ {0}}\right) \\ - \frac {c ^ {2}}{4 \pi} \boldsymbol {\nabla} \cdot \left\{\left[ \left(1 + \frac {\delta \varrho_ {m}}{\varrho_ {m 0}}\right) \frac {1}{v _ {A} ^ {2}} + \frac {3 \pi}{B _ {0} ^ {2}} \left(\frac {P _ {0 \perp i}}{\Omega_ {i} ^ {2}}\right) \nabla_ {\perp} ^ {2} \right] \boldsymbol {\nabla} _ {\perp} \frac {\partial}{\partial t} \delta \phi \right\} \\ + \frac {c ^ {2}}{4 \pi} \boldsymbol {b} \times \boldsymbol {\nabla} \left[ \frac {4 \pi}{B _ {0} ^ {2}} \left(\frac {P _ {0 \perp i}}{\Omega_ {i}}\right) \right] \cdot \boldsymbol {\nabla} \nabla_ {\perp} ^ {2} \delta \phi \\ + \frac {c}{B _ {0}} \boldsymbol {b} \times \boldsymbol {\kappa} \cdot \nabla \sum \left\langle m (\mu B _ {0} + v _ {\parallel} ^ {2}) J _ {0} \delta g \right\rangle_ {v} \\ + \delta \boldsymbol {B} _ {\perp} \cdot \nabla \left(\frac {j _ {\parallel 0}}{B _ {0}}\right) + \sum_ {\neq e} \frac {e c}{2 \Omega^ {2}} \left\{\boldsymbol {b} \times \nabla (\nabla_ {\perp} ^ {2} \delta \phi) \cdot \nabla \langle \mu \delta g \rangle_ {v} \right. \\ \left. - \boldsymbol {b} \times \boldsymbol {\nabla} \delta \phi \cdot \boldsymbol {\nabla} \langle \mu \nabla_ {\perp} ^ {2} \delta g \rangle_ {v} - \nabla_ {\perp} ^ {2} [ \boldsymbol {b} \times \boldsymbol {\nabla} \delta \phi \cdot \boldsymbol {\nabla} \langle \mu \delta g \rangle_ {v} ] \right\} = 0. \tag {2.37} \\ \end{array}
$$

Here the nonlinear stress tensor is due to thermal ions onlyand $J _ { 0 } \to 1$ in the EP pressure gradient curvature couplingterm. It is also worthwhile noting that Eq. (2.37) correctlydescribes reactor relevant plasma conditions, since $\beta _ { E } \sim$$( \tau _ { s d } / \tau _ { E } ) \beta _ { i }$ and the energetic ion (collisional) slowing downð Þtime on thermal electrons $\tau _ { s d }$ is short compared to theenergy confinement time $\tau _ { E } .$ . Equation (2.37) is crucial forthe validity of many of the hybrid MHD-gyrokineticdescriptions of SAW excitations by energetic ions (Parket al., 1992, 1999; Briguglio et al., 1995; Todo et al., 1995;Briguglio, Zonca, and Vlad, 1998; Todo and Sato, 1998),which have provided the first successful numerical simu-lation approach to this problem.

In the linear limit, Eq. (2.37) coincides with the gyrokineticvorticity equation discussed by Qin, Tang, and Rewoldt (1998,1999) and, dropping KAW and diamagnetic terms as well,with the reduced form of the linear kinetic-MHD model byBrizard (1994).

# III. LINEAR ALFVEN WAVE PHYSICS ´IN NONUNIFORM PLASMAS

Shear Alfven waves are anisotropic electromagnetic waves ´existing in magnetized plasmas, which have parallel wave-lengths $\lambda _ { \parallel } \sim L _ { \parallel }$ comparable to the system size along theequilibrium magnetic field $\pmb { B } _ { 0 } .$ They can, however, have awide range in the perpendicular wavelengths $\lambda _ { \perp } , \rho _ { i } < \lambda _ { \perp } < L _ { \perp } ,$with $\rho _ { i }$ the ion Larmor radius and $L _ { \perp }$ the system sizeperpendicular to $\mathbf { { \cal B } } _ { 0 } .$ . The SAW frequency is $\omega \simeq k _ { \parallel } v _ { A } \sim$$\mathcal { O } ( v _ { A } / L _ { \parallel } )$ much less than the ion cyclotron frequency $\Omega _ { i } .$ð ÞHere notations are those introduced in Sec. II.

SAW dynamics is, hence, of low frequency and macro-scopic scales and, therefore, may cause significant perturba-tions in the bulk of the plasma. Furthermore, SAW dynamicsis nearly incompressible, whereas CAW and slow soundwaves tend to be stabilized by finite magnetic and/or plasmacompression as well as finite ion Landau damping. These arethe primary reasons why SAWs play many important roles inlaboratory and space plasmas. Some examples are (1) heatingof laboratory (Grossman and Tataronis, 1973; Chen andHasegawa, 1974a; Hasegawa and Chen, 1974; Tataronis,1975) and solar corona plasmas (Ionson, 1982); (2) resonantinteractions with EPs produced during high-power neutralbeam and/or radio-frequency laboratory heating experimentsor with alpha particles produced in D-T fusionplasmas (Kolesnichenko and Oraevskij, 1967; Belikov,Kolesnichenko, and Oraevskij, 1968; Mikhailovskii, 1975;Rosenbluth and Rutherford, 1975; Kolesnichenko, 1980;Tsang, Sigmar, and Whitson, 1981; Chen, 1988; Fu andVan Dam, 1989a, 1989b), which is the main subject of thisreview work; (3) cross-field transport in magnetosphericplasmas, e.g., the day-side magnetopause (Hasegawa andMima, 1978); and (4) acceleration of electrons along theauroral field lines (Hasegawa, 1976).

One of the most important properties of SAW is that itsgroup velocity $\nu _ { g }$ is directed along $\mathbf { { \mathit { B } } } _ { 0 } ,$ i.e., ${ \nu _ { g } } \simeq { \nu _ { A } }$ . Innonuniform plasmas with spatially varying $v _ { A }$ this propertycan then lead to singular oscillations at the local SAWfrequency, for the wave energy is “confined” to the localfield line. As the local SAW frequency varies continuously, wethen have oscillations which constitute the so-called SAWcontinuous spectrum or continuum (Grad, 1969). The exist-ence of SAW continuum then suggests that at the layer wherethe frequency of the applied radio-frequency source matchesthe local SAW frequency, the wave equation has a singularpoint leading to resonant wave absorption and the Alfven´wave heating scheme (Grossman and Tataronis, 1973; Chenand Hasegawa, 1974a, 1974b; Hasegawa and Chen, 1974).That the wave solution becomes singular is due to theinadequacy of ideal MHD approximation. Including micro-scopic kinetic effects, such as finite ion Larmor radii (FLR),removes the singular behavior by allowing small but finite $\nu _ { g }$across $\pmb { { \cal B } } _ { 0 }$ . That is, we have the linear mode conversion ofresonant SAW to KAW (Hasegawa and Chen, 1975, 1976).

More generally, plasma nonuniformity and equilibriummagnetic field geometry not only modify the SAW frequencyspectrum, causing the existence of gaps in the continuum(Pogutse and Yurchenko, 1978; D’Ippolito and Goedbloed,1980; Kieras and Tataronis, 1982), but may also causecollective oscillations, i.e., discrete AEs within the gaps(Cheng, Chen, and Chance, 1985). These fundamental con-cepts and processes of SAW in nonuniform plasmas are brieflyreviewed in this section, since basic theoretical reviews oflinear SAW spectrum properties are available in the literaturefor both 1D systems (Mahajan, 1995) and axisymmetrictoroidal (2D) plasmas (Chen and Zonca, 1995). Numericalsimulations of stability properties of SAW excited by EP intokamak plasmas were extensively discussed by Vlad, Zonca,and Briguglio (1999), and in the recent review by Lauber(2013), focused on kinetic models, numerical solution strat-egies, and comparison to tokamak experiments. Similaritiesand differences of these physics with those of SAW in 3Dtoroidal equilibria were given by Kolesnichenko et al. (2011)and Toi et al. (2011). This section is also devoted to theformulation of the GFLDR, which provides a unified theo-retical framework for describing and understanding thevarious branches of SAW fluctuations (Zonca and Chen,2014b, 2014c). The GFLDR can also be extended tononlinear analyses and will be the starting point for ourdiscussion of nonlinear SAW physics and their inter-actions with EPs in Sec. IV.

# A. Continuous spectrum, kinetic Alfven waves, ´and global Alfven eigenmodes ´

Considering a 1D plasma slab confined in straight magneticfield (Chen and Hasegawa, 1974a; Goedbloed, 1984), one candemonstrate that the governing equation for the plasmadisplacement in the direction of nonuniformity (say x)becomes singular at

$$
\omega^ {2} = \omega_ {A} ^ {2} (x) \equiv k _ {\parallel} ^ {2} (x) v _ {A} ^ {2} (x) \tag {3.1}
$$

and

$$
\omega^ {2} = \omega_ {S} ^ {2} (x) \equiv [ 1 + v _ {S} ^ {2} (x) / v _ {A} ^ {2} (x) ] ^ {- 1} k _ {\parallel} ^ {2} (x) v _ {S} ^ {2} (x), \tag {3.2}
$$

corresponding to the appearance of two continuous spectrawith $\bar { v } _ { S } ^ { 2 } ( x ) \stackrel {  } { = } \Gamma P _ { 0 } ( x ) / \bar { Q } _ { m 0 } ( x )$ representing the sound speedð Þ ¼ ð Þ ð Þand Γ the appropriate adiabatic index. Meanwhile, adoptingthe slow sound wave approximation $( v _ { S } ^ { 2 } / v _ { A } ^ { 2 } \to 0 )$ and assum-ing, for simplicity, that $\varrho _ { 0 } = \varrho _ { 0 } ( x )$ while $\mathbf { B } _ { 0 } = B _ { 0 } \mathbf { e } _ { z } ,$ , it ispossible to show that the plasma displacement $\delta \xi _ { x }$ becomeslogarithmically singular as the SAW resonance is approached.In fact, the SAW group velocity is directed along $\mathbf { { \cal B } } _ { 0 } .$ . Thus, thelatter one “piles up” wave energy at the radial location wherethe SAW spectrum is resonantly excited, explaining the originof “local singular oscillations” (Chen and Zonca, 1995).

Resonant excitation is connected with SAW resonantabsorption (Chen and Hasegawa, 1974a, 1974b). In fact, afinite amount of wave energy can be absorbed at the SAWresonant layer. Meanwhile, the time-averaged energy absorp-tion rate is given by the Poynting flux into that infinitelynarrow layer, and it occurs on time scales ${ \sim } ( { \omega _ { A } } ^ { \prime } \Delta x ) ^ { - 1 }$ , withð ÞΔx the perturbation “radial” extent.8 Corresponding to this,the radial wave vector $\left| k _ { x } \right| \sim \left| \omega _ { A } ^ { \prime } ( x ) t \right|$ and, thus, $| k _ { x } | $ ∞ asj j j ð Þ j j jt → ∞, i.e., the wave function becomes singular in theasymptotic time limit, in agreement with the eigenmodeanalysis. While $\delta \xi _ { x } \sim ( 1 / t ) \exp [ - i \omega _ { A } ( x ) t ]$ as t → ∞ becauseð Þ ½ ð Þ of phase mixing of the SAW continuous spectrum(Barston, 1964; Grad, 1969; Sedláček, 1971), the binormal$( \pmb { e } _ { \nu } = \pmb { e } _ { z } \times \pmb { e } _ { x } )$ plasma displacement $\delta \xi _ { y } \sim \exp [ - i \omega _ { A } ( x ) t ]$ does¼ ½ ð Þ not decay algebraically in time and represents the undampedoscillations at frequencies of the SAW continuum, which areroutinely observed in the Earth’s magnetosphere (Engebretsonet al., 1987) and have also been demonstrated by ideal MHDinitial value numerical simulations [see, e.g., Vlad, Zonca, andBriguglio (1999)].

When the ideal MHD model breaks down at very shortscales, the typically most relevant new dynamics are asso-ciated with charge separation, i.e., with the finite $\delta E _ { \parallel }$fluctuations due to FLR $( \rho _ { i } )$ , small but finite electron inertiaand finite plasma resistivity. In the presence of finite $\delta E _ { \parallel } .$additional effects due to wave-particle interactions alsoappear, which yield collisionless wave dissipation (Landaudamping). Incorporating such “kinetic” effects essentiallyallows finite energy propagation across the resonant surfaces.Thus, wave energy will no longer pile up at these radiallocations and all wave-function singularities are removed onshort scales. A dedicated monograph on KAWs was given byWu (2012). Here we limit our discussion to the case in which$m _ { e } / m _ { i } \ll \beta _ { e } \ll 1$ . Furthermore, for simplicity, we alsoassume $( k _ { x } ^ { 2 } + k _ { y } ^ { 2 } ) \rho _ { i } ^ { 2 } \equiv k _ { \perp } ^ { 2 } \rho _ { i } ^ { 2 } \ll 1$ . It is then possible to showð þ Þthat the Wentzel-Kramers-Brillouin (WKB) local dispersionrelation of KAWs is an extension of Eq. (3.1):

$$
\omega^ {2} = (1 + k _ {\perp} ^ {2} \rho_ {K} ^ {2}) \omega_ {A} ^ {2}, \tag {3.3}
$$

where (Hasegawa and Chen, 1975, 1976)

$$
\begin{array}{l} \rho_ {K} ^ {2} = [ (3 / 4) (1 - i \delta_ {i}) + (T _ {e} / T _ {i}) (1 - i \delta_ {e}) ] \rho_ {i} ^ {2} \\ - i \eta c ^ {2} / 4 \pi \omega . \tag {3.4} \\ \end{array}
$$

Here terms $\propto 3 / 4$ and $T _ { e } / T _ { i }$ represent, respectively, FLRcorrections to plasma inertia and parallel electric field, $\delta _ { i }$ and$\delta _ { e }$ indicate ion and electron Landau damping contributions,and η is plasma resistivity.

That KAW possesses finite $\delta E _ { \parallel }$ not only modifies the linearwave properties but also, perhaps more significantly, thenonlinear particle and wave dynamics. More specifically,$\delta E _ { \parallel }$ may lead to phase-space transport, i.e., heating, accel-eration, and cross-field transport (Hasegawa and Chen, 1976;Chen, 1999). In addition, KAW could break the so-callednonlinear pure Alfvenic state (´ Alfven, 1942´ , 1950; Walen,´1944; Elsasser, 1956; Hasegawa and Sato, 1989)(cf. Sec. IV.B) and lead to enhanced rates of nonlinearmode-coupling effects such as parametric decay instabilities(DuBois and Goldman, 1965, 1967; Nishikawa, 1968; Kawand Dawson, 1969) (cf. Sec. IV.B) as well as the generation ofconvective cells or zonal structures (Hasegawa, Maclennan,and Kodama, 1979) (cf. Secs. IV.B and IV.C).

In addition to the local oscillations of the SAW continuum,a global AE (GAE) (Appert et al., 1982; Ross, Chen, andMahajan, 1982; Mahajan, Ross, and Chen, 1983; Goedbloed,1984) may also exist in a 1D nonuniform plasma. Such globalmodes, if destabilized by EPs, could affect confinement over alarge region of the plasma. In order to minimize damping dueto coupling with the SAW continuum, global mode structuresare preferentially excited near regions where the resonantenergy absorption rate $\propto \omega _ { A } { ' }$ vanishes, i.e., near an extremumof the SAW continuous spectrum (cf. Sec. III.B for furtherdiscussion). Detailed analyses of mode structures, frequen-cies, and stability properties can be found in Appert et al.(1982), Ross, Chen, and Mahajan (1982), Mahajan, Ross, andChen (1983), Goedbloed (1984), and Mahajan (1995). In thepresence of nonideal terms, such as, e.g., resistivity or FLReffects, other discrete, closely spaced (in frequency), localized(in radius) kinetic GAE modes (KGAEs) also exist in additionto GAEs (Mahajan, 1995). These modes “replace” the SAWcontinuous spectrum, due to the trapping of KAW as a boundstate in the radial region where the mode frequency exceedsthe local SAW continuum frequency. That nonideal effectsdiscretize the SAW continuum is a general result that will befurther discussed in Sec. III.B.

# B. Alfven eigenmodes and energetic-particle modes ´in two-dimensional toroidal plasmas

In nearly 2D or 3D toroidal devices, the main additionalcomplication that modifies the SAW fluctuation spectrumwith respect to the 1D case is due to modulations of $v _ { A }$ along$\mathbf { B } _ { 0 } .$ This causes the loss of translational symmetry for SAWstraveling along $\mathbf { B } _ { 0 }$ and sampling regions of periodicallyvarying $v _ { A }$ . Similar to electron wave packets traveling in a1D periodic lattice of period L [see, e.g., Kittel (1971)], SAWsin toroidal systems are characterized by gaps in their con-tinuous spectrum, corresponding to the formation of standingwaves at the Bragg reflection condition, i.e.,

$$
k _ {\parallel} = \frac {\ell}{2 L _ {0}}, \qquad \omega^ {2} = \frac {\ell^ {2} v _ {A} ^ {2}}{4 L _ {0} ^ {2}}, \qquad \ell \in \mathbb {N}, \qquad (3. 5)
$$

with $L = 2 \pi L _ { 0 }$ the connection length9 and $v _ { A }$ being a¼“typical” value of the Alfven speed on the reference magnetic ´surface. In tokamak plasmas, the existence of gaps in theSAW continuous spectrum was discussed by Pogutse andYurchenko (1978), D’Ippolito and Goedbloed (1980), andKieras and Tataronis (1982). In this case, given that $L _ { 0 } \simeq q R _ { 0 }$for circular plasmas with large aspect ratio $R _ { 0 } / a$ [see Sec. II,the remark following Eq. (2.2)], q being the safety factor(representing the pitch of equilibrium magnetic field lineswinding on a given flux surface), the dominant frequency gapoccurs at $v _ { A } / ( 2 q R _ { 0 } )$ and is due to the finite poloidalð Þasymmetry of the system (Kieras and Tataronis, 1982).Other gaps also generally exist at $\omega = \ell v _ { A } / ( 2 q R _ { 0 } )$ , due¼ ð Þto either noncircularity of the magnetic flux surfaces$( \ell = 2 , 3 , \ldots )$ (Betti and Freidberg, 1991), to the anisotropic¼trapped EP population $( \ell = 1 , 2 , 3 , \ldots )$ (Van Dam and¼Rosenbluth, 1998), or to finite-β (mainly l  2, with $\beta$ the¼ratio between kinetic and magnetic pressures) (Zheng and

Chen, 1998a, 1998b). A low-frequency gap, corresponding to$\ell = 0 ,$ , also exists because of finite plasma compressibility¼(Chu et al., 1992, 1993; Turnbull et al., 1993) at $\omega =$$\beta _ { i } ^ { 1 / 2 } v _ { A } / R _ { 0 } \ll v _ { A } / R _ { 0 }$ .

In order to nullify or minimize continuum damping,discrete AEs must be localized in the SAW continuumfrequency gaps and/or around radial positions, where$( d / d r ) \omega _ { A } ( r ) = 0$ (cf. Sec. III.A). The degeneracy of AEð Þ ð Þ ¼mode frequency with the continuous spectrum is removed byequilibrium nonuniformities, which make it possible for thesefluctuations to exist as discrete modes. Continuing further theanalogy with the 1D periodic lattice case, discrete AE can belocalized in the continuum frequency gaps because of MHDand/or kinetic effects due to both thermal plasma and/or EPs,which play the role of “defects” (Zonca et al., 2006; Chen andZonca, 2007a). The particular role of EPs in the resonantexcitation of SAWs was noted already in the late 1960s and1970s along with the possible detrimental effects of collectiveSAW fluctuations as well as of lower frequency MHD modeson EP confinement (see Sec. I.A).

Discrete AEs existing in the various frequency gaps haveaccordingly been given different names. The first example isTAE (Cheng, Chen, and Chance, 1985) for $\omega \simeq v _ { A } / ( 2 q R _ { 0 } )$ .ð ÞThis is a particularly important case for it was the firstdemonstration of the existence of AEs in toroidal plasmas,thereby fixing a paradigm for subsequent AE investigations.Other examples are the ellipticity induced AE (EAE) (Bettiand Freidberg, 1991, 1992) for $\omega \simeq v _ { A } / ( q R _ { 0 } )$ and noncircularð Þtriangularity (or other shaping effects) induced AE (NAE)(Betti and Freidberg, 1991, 1992) for $\omega \simeq \ell v _ { A } / ( 2 q R _ { 0 } )$and $\ell \geq 3 .$ ð Þ, as shown by Eq. (3.5). The low-frequency SAWcontinuum frequency gap at $\omega \simeq \beta _ { i } ^ { 1 / 2 } ( 7 / 4 + T _ { e } / T _ { i } ) ^ { 1 / \bar { 2 } } v _ { A } / R _ { 0 }$ð þ Þ(Mikhailowskii, 1973; Kotschenreuther, 1986; Zonca, Chen,and Santoro, 1996) deserves a special note, since the modefrequency can be comparable with thermal ion diamagnetic$( \omega _ { * p i } )$ and/or transit $( \omega _ { t i } )$ frequencies, i.e., $| \omega | \sim \omega _ { * p i } \sim \omega _ { t i }$ . j j This is the frequency range where SAWs may exist as MHDfluctuations and/or their kinetic or resistive counterparts. Wegenerally refer to this frequency gap as the kinetic thermal ion(KTI) gap (Chen and Zonca, 2007a). In fact, the ideal MHDaccumulation point, ω  0 at $k _ { \parallel } = 0$ from Eq. (3.5), is shifted¼ ¼either by the ion diamagnetic drift, as in the kinetic ballooningmode (KBM) case (Biglari and Chen, 1991), or by parallel andperpendicular ion compressibility, as for BAEs (Heidbrink,Strait et al., 1993; Turnbull et al., 1993), or, more generally, bythe combined effects of finite ion temperature gradient $( \pmb { \nabla } T _ { i } )$ and wave-particle resonances with thermal ions, as for theAlfven ion temperature gradient (AITG) driven mode ( ´ Zoncaet al., 1999). For the AITG, the SAW continuum accumulationpoint could be shifted to the complex ω plane (Mikhailowskii,1973; Kotschenreuther, 1986; Zonca, Chen, and Santoro,1996) and, thus, become unstable for modes with sufficientlyshort wavelength $( \lambda _ { \perp } \gtrsim \rho _ { i } )$ . The mode localization conditioninside the frequency gap then leads to the excitation ofunstable discrete AITG even in the absence of EP drive(Zonca, Chen, and Santoro, 1996; Zonca et al., 1998, 1999;Nazikian et al., 2006). In this case, they are sometimesreferred to as beta-induced temperature gradient eigenmodes(Mikhailovskii and Sharapov, 1999a, 1999b). The predomi-nance of either an ion diamagnetic drift (KBM) or parallel andperpendicular ion compressibility (BAE) in the KTI frequencygap depends on both wave number and plasma equilibriumnonuniformity: AITGs are typically excited when both effectsare of the same order (Zonca, Chen, and Santoro, 1996; Zoncaet al., 1999). Thus, two bands of low-frequency Alfvenic ´activities are generally expected, with varying frequency-dependent geodesic curvature coupling to the ion-acousticwave (Chavdarovski and Zonca, 2009, 2014; Lauber et al.,2009; Zonca et al., 2010), of which—in the long-wavelengthlimit—the lower one refers to the ion diamagnetic frequency,consistent with recent numerical simulation results andexperimental observations (Curran et al., 2012; Lauberet al., 2012). Another low-frequency fluctuation branch alsoexists, characterized by strong coupling of the SAW to the ion-acoustic wave and called the beta-induced Alfven acoustic ´eigenmode (BAAE) (Gorelenkov et al., 2007, 2009;Gorelenkov, Berk et al., 2007), which, however, is affectedby strong Landau damping, unless $T _ { e } / T _ { i } \gg 1$ (Zonca et al.,2010). In this respect, experimental observation of BAAEs inNSTX and JET (Gorelenkov et al., 2007; Gorelenkov, Berket al., 2007) with $T _ { e } / T _ { i } \sim 1$ is somewhat “puzzling.”Experimental evidence of BAAEs is also reported inDIII-D (Gorelenkov et al., 2009), ASDEX Upgrade(Curran et al., 2012), and HL-2A (Yi et al., 2012). This“puzzle” may be actually understood with a proper kinetictreatment of low-frequency Alfvenic and acoustic modes, ´which demonstrates that strong coupling of KBM and BAAEbranches may occur and affect mode frequency, polarization,and damping rate, suggesting such fluctuations may indeed beobserved in this “strong coupling” condition due to reduceddamping (Chavdarovski and Zonca, 2014).

Consistently with the fact that degeneracy of AE frequencywith the SAW continuum is removed by equilibrium non-uniformities, various local plasma profiles can producevariants of the AEs mentioned previously. In the case ofTAEs with low magnetic shear values, $| s | = | ( r / q ) d q / d r | \ll 1$j j ¼ jð Þ jtypical of the plasma near the magnetic axis, they have beencalled core-localized TAEs (Berk, Van Dam et al., 1995; Fu,1995) or also tornado modes (Kramer et al., 2004) when theyare excited within the q  1 magnetic flux surface. GAEs may¼also exist (cf. Sec. III.A), although they tend to be morestrongly damped due to coupling with the continuous spec-trum (Li, Mahajan, and Ross, 1987; Weiland, Lisak, andWilhelmsson, 1987; Cheng, Fu, and Van Dam, 1988; Fu et al.,1989) and are localized in both frequency and radial positionnear $( d / d r ) \omega _ { A } ( r ) = 0 . \mathrm { \ A }$ special case of $( d / d r ) \omega _ { A } ( r ) = 0$ isð Þ ð Þ ¼ ð Þ ð Þ ¼given by hollow-q profiles, characterized by negative mag-netic shear $s < 0$ inside the minimum-q surface. For theseequilibria, a frequency gap is formed in the local SAWcontinuous spectrum, where AE can be excited (Berket al., 2001) yielding the so-called Alfven cascades (ACs) ´(Sharapov et al., 2001) or reversed-shear AE (RSAE) (Kimuraet al., 1998; Takechi et al., 2002). These modes havefrequencies that are typically less than that of TAEs, althoughthere are experimental observations of RSAE near the EAEand NAE gaps (Kramer and Fu, 2006; Kramer et al., 2008).

In addition, a variety of kinetic counterparts of ideal AEsalso exists, in analogy to the existence of KAW as acounterpart of SAWs, discussed in Sec. III.A. Typical exam-ples are kinetic TAE (KTAE) that are obtained when, e.g.,finite resistivity (Cheng, Chen, and Chance, 1985) or FLReffects are accounted for, as in Mett and Mahajan (1992a,1992b), Berk, Mett, and Lindberg (1993), and Candy andRosenbluth (1993, 1994). Similarly, one could show thatkinetic BAE (KBAE) also exist (Zonca et al., 1998, 1999;Wang, Zonca, and Chen, 2010; Wang et al., 2011) as thegranularity of the SAW continuum becomes evident when theplasma response is probed on sufficiently short spatial scalesand sufficiently long temporal scales (Chen and Zonca, 1995;Zonca and Chen, 1996). The most practically importantconsequence of KAW is their excitation by mode conversion(Hasegawa and Chen, 1975, 1976), mostly via FLR effects,due to the radial singular structures of SAW continuousspectrum (cf. Sec. III.A). Since KAW are not generallyabsorbed locally nearby the mode conversion layer in hightemperature plasmas (Jaun, Fasoli, and Heidbrink, 1998; Jaunet al., 2000; Kolesnichenko et al., 2005), mode structures, andstability properties of SAWs are truly kinetic and global innature, and it becomes crucial to properly account for all thesephysics in realistic comparisons with experimental observa-tions and in stability predictions in reactor relevant conditions.

A final important class of Alfvenic fluctuations in 2D´nonuniform systems is given by EPMs (Chen, 1994), whichoriginate at marginal stability as non-normal modes of theSAW continuous spectrum and are resonantly excited at thecharacteristic frequency of EP motions. The excitation con-dition of EPM is independent of the existence of AE inside thefrequency gaps, but it requires that the mode drive issufficiently strong to overcome continuum damping(cf. Sec. III.C). Being connected with a condition on thebeam energy density, EPM can manifest themselves in avariety of different forms, the best known and first observed ofwhich is the fishbone mode (McGuire et al., 1983), i.e., aninternal kink oscillation with toroidal mode number $n = 1$ ,¼which is resonantly excited typically by the toroidal preces-sion resonance with magnetically trapped EPs (Chen, White,and Rosenbluth, 1984). As for AE, the fishbone “gap mode”also exists, for weaker EP beam power density, in the low-frequency KTI gap, dominated by diamagnetic response andsmoothly connecting with the ideal and resistive internal kinkmode for vanishing kinetic effects (Coppi and Porcelli, 1986).

As all instabilities that tap the expansion free energy fromEP spatial gradients, AE and EPM have both linear growthand transport rates (Chen, 1999) proportional to the modenumber; thus, short wavelengths tend to be favored. On theother hand, due to the orbit-averaging effect in wave-particleinteractions, the typical lower bound for $\lambda _ { \perp }$ is set by thecharacteristic EP orbit width $\rho _ { E } ,$ , which, in toroidal devices, isdetermined by magnetic drifts and is generally larger than theLarmor radius (Berk, Breizman, and Ye, 1992b; Fu andCheng, 1992; Tsai and Chen, 1993; Chen, 1994). For thisreason, modes with $\lambda _ { \perp } \gtrsim \rho _ { E }$ are expected to play a dominantrole both for resonant excitations of collective SAWs andDAWs and for producing fluctuation enhanced EP transport.This condition corresponds to $n _ { \mathrm { m a x } } q \lesssim r / \rho _ { E }$ for the maximumtoroidal mode number of linearly excited Alfvenic modes. ´Generally, AEs in the same gap have nearly degeneratefrequency for the various toroidal mode numbers, as in thecase of TAE (Cheng, Chen, and Chance, 1985). Moreover,each nth mode has ${ \sim } O ( n q r / R _ { 0 } )$ different possiblerealizations (radial eigenstates) of AE localized at differentradial locations. Thus, within the TAE gap we may expect${ \sim } O ( n ^ { 2 } q r / R _ { 0 } )$ AEs forming a “dense population of eigenm-ð Þodes (lighthouses) with unique (equilibrium-dependent)frequencies and locations” (Chen and Zonca, 2007a). InSecs. V and VI, the significant implications of this fact onthe nonlinear AE physics are discussed.

In Sec. III.C, we discuss how all this Alfven zoology ´(Heidbrink, 2002) can be described by one single dispersionrelation (GFLDR) written in a general “fishbonelike” form,which can be adopted for linear stability studies as well as forsystematic extensions to the nonlinear regime (cf. Sec. IV.A)(Zonca and Chen, 2014b, 2014c).

# C. The general fishbonelike dispersion relation

We assume that the equilibrium $\pmb { { \cal B } } _ { 0 }$ can be expressed in theusual form

$$
\boldsymbol {B} _ {0} = F (\psi) \boldsymbol {\nabla} \varphi + \boldsymbol {\nabla} \varphi \times \boldsymbol {\nabla} \psi , \tag {3.6}
$$

where $\varphi$ is the physical toroidal angle, identifying thesymmetry of the system at equilibrium, and ψ is the poloidalmagnetic flux function. Moreover, we use a straight magneticfield line toroidal coordinates system $( r , \theta , \zeta )$ , where r is að Þradial-like coordinate depending only on the magnetic fluxfunction $\psi , ^ { 1 0 }$ while θ and $\zeta$ are periodic anglelike variables,the latter being the ignorable (symmetry) coordinate of theplasma equilibrium. More precisely, ζ is the general toroidalangle defined by

$$
\boldsymbol {B} _ {0} \cdot \nabla \zeta / \boldsymbol {B} _ {0} \cdot \nabla \theta = q (r), \tag {3.7}
$$

where $q ( r )$ is the safety factor profile and θ is chosen such thatð Þthe Jacobian $\mathcal { I } = ( \nabla \psi \times \nabla \theta \cdot \nabla \zeta ) ^ { - 1 }$ satisfies the condition of$\mathcal { I } B _ { 0 } ^ { 2 }$ ¼ ð Þbeing a flux function, i.e., $( r , \theta , \zeta )$ are Boozer coor-ð Þdinates (Boozer, 1981, 1982). A scalar function $f ( r , \theta , \zeta )$ ,ð Þdescribing a generic fluctuating field, can be decomposed as aFourier series

$$
f (r, \theta , \zeta) = \sum_ {n \in \mathbb {Z}} e ^ {i n \zeta} F _ {n} (r, \theta) = \sum_ {m, n \in \mathbb {Z}} e ^ {i n \zeta - i m \theta} f _ {m, n} (r), \tag {3.8}
$$

where Z denotes the set of integers, and the toroidal Fouriercomponents $\boldsymbol { F } _ { n } ( \boldsymbol { r } , \theta )$ are independent in the linear limit, whileð Þthe poloidal Fourier components $f _ { m , n } ( r )$ are not, due to theð Þequilibrium geometry. Note that, for simplicity, time depend-ences are assumed implicit. The GFLDR derivation is based onthe construction of a nonlinear functional form $\delta { \mathcal { L } } ( \delta \phi , \delta \psi )$ð Þfrom Eqs. (2.26) and (2.28) (Chen and Hasegawa, 1991; Ederyet al., 1992). The final result can be put in close connection withvarious forms of the MHD energy principle (Bernstein et $a l .$ ,1958; Kruskal and Oberman, 1958; Rosenbluth and Rostoker,1959; Taylor and Hastie, 1965; Antonsen, Lane, and Ramos,1981; Antonsen and Lee, 1982; Van Dam, Rosenbluth, and

Lee, 1982; Porcelli and Rosenbluth, 1998), due to the factthat, in the long-wavelength limit, Eqs. (2.26)–(2.29) canbe cast as Eqs. (2.34)–(2.37), i.e., they recover reducedMHD as a limiting case of nonlinear gyrokinetic equationsand their linearized form reduces to the kinetic-MHDequations discussed in Sec. II.E. When nonlinear terms areincluded, δL δϕ; δψ is generally not variational, although$\delta \mathcal { L } ( \delta \phi , \delta \psi ) = 0$ Þby definition, when the functional is com-ð Þ ¼puted for the actual solution of Eqs. (2.34) and (2.37).

The construction of the GFLDR assumes that fluctuationsare characterized by two radial scales, due to the existence ofthe SAW continuous spectrum. As a result, the contributionfrom regular regions δW is readily separated from that due tosingular layers −δI, yielding $\delta \mathcal { L } = \delta W - \delta I$ . Radial scale¼separation can be explicitly accounted for by adopting themode structure decomposition approach discussed by Zonca,Chen, and White (2004) and Lu, Zonca, and Cardinali(2012), 11 which, for short-wavelength modes, reduces tothe well-known “ballooning representation” (Coppi, 1977;Glasser, 1977; Lee and Van Dam, 1977; Connor, Hastie, andTaylor, 1978, 1979; Pegoraro and Schep, 1978; Dewar et al.,1981; Hazeltine, Hitchcock, and Mahajan, 1981; Dewar et al.,1982), and consists of writing a generic fluctuating field$f ( r , \theta , \zeta )$ , decomposed as in Eq. (3.8), in the form

$$
\begin{array}{l} f (r, \theta , \zeta) = \sum_ {m, n \in \mathbb {Z}} e ^ {i n \zeta - i m \theta} \int_ {- \infty} ^ {\infty} e ^ {i (m - n q) \vartheta} \hat {f} _ {n} (r, \vartheta) d \vartheta \\ = \sum_ {m, n \in \mathbb {Z}} e ^ {i n \zeta - i m \theta} \int_ {- \infty} ^ {\infty} e ^ {i (m - n q) \vartheta} \mathcal {P} _ {B n} (r, \vartheta) [ f ] d \vartheta . \tag {3.9} \\ \end{array}
$$

Equation (3.9) introduces and defines the projection operator$\mathcal { P } _ { B n } ^ { \mathsf { ^ { - } } } ( r , \vartheta ) \colon f ( r , \theta , \zeta ) \mapsto \hat { f } _ { n } ( r , \vartheta )$ , with $\hat { \boldsymbol f } _ { n } ( \boldsymbol r , \vartheta )$ satisfyingð Þ ð Þregularity conditions at $| \vartheta |  \infty$ ð Þ(Zonca and Chen, 2014b),j jand ϑ corresponds to an extended poloidal angle. In fact,multiplication by a periodic function $p ( \theta )$ in $( r , \theta )$ spaceð Þ ðcorresponds to multiplication by a periodic function $p ( \vartheta )$ inr; ϑ space and $\pmb { b } \cdot \bar { \pmb { \nabla } } \mapsto ( \mathcal { I } B _ { 0 } ) ^ { \bar { - 1 } } \partial _ { \vartheta } ^ { - }$ ð Þ. Finally, when operatingð Þ ð Þon a function in this ballooning representation, we find

$$
\boldsymbol {\nabla} _ {\perp} \mapsto \boldsymbol {\nabla} r \left(- i n q ^ {\prime} \vartheta + \frac {\partial}{\partial r}\right) + i n \boldsymbol {\nabla} \zeta + \boldsymbol {\nabla} \theta \left(\frac {\partial}{\partial \vartheta} - i n q\right)
$$

$$
- \frac {\boldsymbol {b}}{\mathcal {J} B _ {0}} \frac {\partial}{\partial \vartheta}, \tag {3.10}
$$

with $q ^ { \prime }$ denoting the radial derivative of $q ( r )$ , defined byð ÞEq. (3.7), with respect to r. Introducing the magnetic shear as

$$
s = s (r) = r q ^ {\prime} (r) / q (r), \tag {3.11}
$$

and adopting the notation

$$
\delta \hat {\Psi} _ {n} \equiv \hat {\kappa} _ {\perp} \delta \hat {\psi} _ {n} \quad \text { and } \quad k _ {\vartheta} ^ {2} \hat {\kappa} _ {\perp} ^ {2} \equiv - \nabla_ {\perp} ^ {2}, \tag {3.12}
$$

it can be shown that δI is given by (Zonca and Chen, 2014b)

$$
\delta I = \frac {2 \pi^ {2} c ^ {2}}{| \omega | ^ {2}} \sum_ {n \in \mathbb {Z}} \frac {| k _ {\vartheta} | (d \psi / d r)}{| s | ^ {2} \mathcal {J} B _ {0} ^ {2}} \Bigg | _ {r = r _ {0}, \vartheta = 0} (\delta \hat {\Psi} _ {- n 0 ^ {+}} ^ {\dagger} \delta \hat {\Psi} _ {n 0 ^ {+}}) i | s | \Lambda_ {n}, \tag {3.13}
$$

with the summation on all singular layer contributions leftimplicit. Furthermore, $\delta \psi ^ { \dagger }$ is the adjoint of δψ with thedefinition by Gerjuoy, Rau, and Spruch (1983), $\delta \hat { \Psi } _ { n 0 ^ { + } } = $$\delta \hat { \Psi } _ { n } \big ( r _ { 0 } , \vartheta  0 ^ { + } \big )$ is used as normalization, and $\Lambda _ { n }$ ¼is obtainedðfrom

$$
i \Lambda_ {n} \equiv \frac {1}{2} (\delta \hat {\Psi} _ {- n 0 ^ {+}} ^ {\dagger} \delta \hat {\Psi} _ {n 0 ^ {+}}) ^ {- 1} [ \delta \hat {\Psi} _ {- n} ^ {\dagger} (\vartheta) \partial_ {\vartheta} \delta \hat {\Psi} _ {n} (\vartheta) ] _ {\vartheta \to 0 ^ {-}} ^ {\vartheta \to 0 ^ {+}}, \tag {3.14}
$$

i.e., from the solution of Eq. (2.37) for $\hat { \kappa } _ { \perp } ^ { 2 } = k _ { \perp } ^ { 2 } / k _ { \vartheta } ^ { 2 } \simeq$$s ^ { 2 } \vartheta ^ { 2 } | \boldsymbol { \nabla } r | ^ { 2 } \gg 1$ ⊥ ¼ ⊥ with outgoing wave boundary conditions,j jcorresponding to causality constraints. Thus, Eq. (3.13) con-tains the information on the sharp varying structures of SAWfluctuation associated with the continuous spectrum.Meanwhile, one can show that (Zonca and Chen, 2014b)

$$
\begin{array}{l} \delta W = \lim _ {\vartheta_ {1} \rightarrow \infty} (2 \pi) ^ {3} \int_ {0} ^ {a} d r \frac {d \psi / d r}{2} \int_ {- \vartheta_ {1}} ^ {\vartheta_ {1}} \mathcal {J} d \vartheta \\ \times \sum_ {n, \ell \in \mathbb {Z}} e ^ {- 2 \pi i n q \ell} \left\{\mathcal {P} _ {B - n} (r, \vartheta) [ \delta \boldsymbol {B} ^ {\dagger} ] \cdot \mathcal {P} _ {B n} (r, \vartheta + 2 \pi \ell) \left[ \frac {\delta \boldsymbol {B}}{4 \pi} \right] \right. \\ + \mathcal {P} _ {B - n} (r, \vartheta) [ \partial_ {t} ^ {- 1} \delta \phi^ {\dagger} ] \mathcal {P} _ {B n} (r, \vartheta + 2 \pi \ell) \\ \times \left[ - \frac {c ^ {2}}{4 \pi} \boldsymbol {\nabla} \cdot \left(\frac {1}{v _ {A} ^ {2}} \boldsymbol {\nabla} _ {\perp} \frac {\partial}{\partial t} \delta \phi\right) + \frac {c ^ {2}}{4 \pi} \boldsymbol {b} \times \boldsymbol {\nabla} \left[ \frac {4 \pi}{B _ {0} ^ {2}} \left(\frac {P _ {0 \perp i}}{\Omega_ {i}}\right) \right] \right. \\ \cdot \nabla \nabla_ {\perp} ^ {2} \delta \phi + \frac {c}{B _ {0}} \boldsymbol {b} \times \boldsymbol {\kappa} \cdot \nabla \sum \left\langle m (\mu B _ {0} + v _ {\parallel} ^ {2}) J _ {0} \delta g \right\rangle_ {v} \\ \left. \left. + \delta \boldsymbol {B} _ {\perp} \cdot \boldsymbol {\nabla} \left(\frac {j _ {\parallel 0}}{B _ {0}}\right) \right] \right\}. \tag {3.15} \\ \end{array}
$$

Formally nonlinear terms due to core plasma dynamics(cf. Secs. II.D and II.E) may be dropped in the expressionfor δW (Zonca and Chen, 2014b). For the same reason,thermal ion FLR terms are dropped and $\delta \phi = \delta \psi$ is explicitly¼imposed in Eq. (3.15). As in ideal MHD, most importantdestabilization effects come from the last two terms, the“ballooning interchange” and the “kink” drive, respectively(Furth et al., 1965; Greene and Johnson, 1968; Freidberg,1987). Note that the expression for δW is still nonlinear due tothe implicit nonlinear response included in the ballooning-interchange contribution, which also maintains FLR effects ofEPs. Adopting the normalization for δW in Eq. (3.15) as inEq. (3.13), it is possible to rewrite (Zonca and Chen, 2014b)

$$
\delta W = \frac {2 \pi^ {2} c ^ {2}}{| \omega | ^ {2}} \sum_ {n \in \mathbb {Z}} \frac {| k _ {\vartheta} | (d \psi / d r)}{| s | ^ {2} \mathcal {J} B _ {0} ^ {2}} \Bigg | _ {r = r _ {0}, \vartheta = 0} (\delta \hat {\Psi} _ {- n 0 ^ {+}} ^ {\dagger} \delta \hat {\Psi} _ {n 0 ^ {+}}) \delta \hat {W} _ {n}. \tag {3.16}
$$

Thus, the GFLDR is derived from $\delta \mathcal { L } = \delta W - \delta I = 0$ com-¼ ¼bining Eqs. (3.13) and (3.16), and for a single-n toroidalmode, is given by

$$
i | s | \Lambda_ {n} = \delta \hat {W} _ {n f} + \delta \hat {W} _ {n k}. \tag {3.17}
$$

The generalized inertia term $\Lambda _ { n } ( \omega )$ accounts for the thermalð Þion response and can be extended to include EP effects forlong-wavelength modes (Briguglio et al., 1995), as well as, forshorter wavelength modes, thermal ion FLR effects.Meanwhile, $\Lambda _ { n }$ can also be modified to include the stresstensor, Maxwell stress, and polarization nonlinearity, byincluding the corresponding terms from Eq. (2.37) (seeSec. IV.C). Same as the inertia term, the potential energy$\delta \hat { W } _ { n }$ accounts for both linear and nonlinear responses due tothe presence of $\delta g$ in Eq. (3.15). The right-hand side ofEq. (3.17) also distinguishes between “fluid” $( \delta \hat { W } _ { n f } )$ andkinetic $( \delta \hat { W } _ { n k } )$ contributions to the potential energy $\delta \hat { W } _ { n }$(Chen, White, and Rosenbluth, 1984). The expression for$\delta \hat { W } _ { n f }$ is obtained from Eq. (3.16) using the fluid limit for thegyrokinetic particle response $\delta g$ in Eq. (3.15), while $\delta \hat { W } _ { n k }$accounts for the remaining kinetic particle response. In thelow-frequency limit $( | \Lambda _ { n } ^ { 2 } | \ll 1 ) , \delta \hat { W } _ { n f }$ is independent of ω andj jreduces to the well-known MHD limiting forms. Meanwhile,$\delta \hat { W } _ { n k } ( \omega )$ is always a function of $\omega ,$ as it reflects resonant asð Þwell as nonresonant wave-particle interactions. Dispersionrelations in a form similar to Eq. (3.17) have been derived inmany works on the effect of EPs on low-frequency MHDmodes by precession resonance (Chen, White, andRosenbluth, 1984; Rewoldt and Tang, 1984; Spong et al.,1985; Weiland and Chen, 1985; White et al., 1985; Biglari andChen, 1986; Coppi and Porcelli, 1986; White, Romanelli, andBussac, 1990). Meanwhile, the generality of Eq. (3.17) and itsapplicability to low-frequency MHD modes (Chen, White,and Rosenbluth, 1984; Liljeström and Weiland, 1992), as wellas to KBM (Biglari and Chen, 1991; Tsai and Chen, 1993) andhigher frequency SAWs (Chen, 1988; Chen et al., 1989;Biglari, Zonca, and Chen, 1992), was formulated by Chen(1994) and Zonca, Chen, and Santoro (1996) and formalizedby Zonca et al. (1999, 2007a), Zonca and Chen (2006, 2007),and Chen and Zonca (2007a). When magnetic shear vanishesat one isolated singular layer (s  0 at $r = r _ { 0 }$ where$k _ { \parallel n } = k _ { \parallel n 0 } )$ ¼ ¼, it is possible to construct the (local) extension¼of Eq. (3.17) that, for $\left| \Lambda _ { n } ^ { 2 } \right| \ll 1$ , becomes (Zonca et al., 2007a)

$$
\begin{array}{l} i S (\Lambda_ {n} ^ {2} - k _ {\parallel n 0} ^ {2} L _ {0} ^ {2}) ^ {1 / 2} [ (1 / n) k _ {\parallel n 0} L _ {0} - (i / n) (\Lambda_ {n} ^ {2} - k _ {\parallel n 0} ^ {2} L _ {0} ^ {2}) ^ {1 / 2} ] ^ {1 / 2} \\ = \delta \hat {W} _ {n f} + \delta \hat {W} _ {n k}, \tag {3.18} \\ \end{array}
$$

originally derived by Hastie et al. (1987) for internal kinkmode stability analyses, where

$$
S ^ {2} = r _ {0} ^ {2} q ^ {\prime \prime} (r _ {0}) / q (r _ {0}) ^ {2}. \tag {3.19}
$$

The GFLDR generally demonstrates the existence of twotypes of modes (Zonca and Chen, 2006): a discrete gap mode,or AE, for $\mathbb { R e } \Lambda _ { n } ^ { 2 } < 0 .$ , and an EPM (Chen, 1994) for$\mathbb { R e } \Lambda _ { n } ^ { 2 } > 0$ . The combined effect of $\delta \hat { W } _ { n f }$ and $\delta \hat { W } _ { n k }$ deter-mines the existence conditions of AEs, and various effects in$\delta \hat { W } _ { n f }$ and $\delta \hat { W } _ { n k }$ can lead to AE localization in various gaps,i.e., to different species of AE (Chen and Zonca, 2007a). Thetransition between AE and EPM is generally continuous withvarying plasma parameters and a net distinction is possibleonly when the distance of the mode frequency from the SAWaccumulation point $( \Lambda _ { n } = 0 )$ is larger than the mode lineargrowth rate $\gamma _ { L }$ ¼or the characteristic inverse nonlinear time $\tau _ { N L } ^ { - 1 }$(cf. Sec. II.C). In the low-frequency limit $( \left| \Lambda _ { n } ^ { 2 } \right| \ll 1 )$ , when thej jAE frequency is above the SAW continuum accumulationpoint $\omega _ { \ell } .$ , the causality constraint for AE existence inside theSAW frequency gap is (Chen and Zonca, 2007a; Zonca andChen, 2014b)

$$
\delta \hat {W} _ {n f} + \mathbb {R e} \delta \hat {W} _ {n k} > 0. \tag {3.20}
$$

Similarly, for AE frequency below the SAW continuumaccumulation point $\omega _ { u } ,$ the AE existence condition becomes

$$
\delta \hat {W} _ {n f} + \mathbb {R e} \delta \hat {W} _ {n k} <   0. \tag {3.21}
$$

For EPM meanwhile the $i \Lambda _ { n }$ term in Eq. (3.17) representscontinuum damping and the threshold in EP drive for modeexcitation. In fact, near marginal stability,

$$
\delta \hat {W} _ {n f} + \mathbb {R e} \delta \hat {W} _ {n k} = 0, \Rightarrow \text {   determines   } \omega_ {0},
$$

$$
\frac {\gamma_ {L}}{\omega_ {0}} = \frac {| s | ^ {- 1} \mathbb {I m} \delta \hat {W} _ {k n} - \Lambda_ {n}}{(- \omega_ {0} | s | ^ {- 1} \partial \mathbb {R e} \delta \hat {W} _ {n} / \partial \omega_ {0})}, \Rightarrow \text { determines } \gamma_ {L}. \tag {3.22}
$$

Equations (3.17) and (3.18) are global by construction andcan be used for computing the (generally nonlinear) modedispersion relation. The fact that Eqs. (3.17) and (3.18) followfrom a variational principle, at least in the linear limit, allowsevaluating $\delta \hat { W } _ { n f }$ and $\delta \hat { W } _ { n k }$ by trial function method, thus,even with realistic mode structures obtained numerically.Furthermore, $\Lambda _ { n }$ can generally be computed by solving anordinary (nonlinear) differential equation with outgoing waveboundary conditions, Eq. (2.37) [or Eq. (2.26) in the samelimit, accounting for full FLR effects (Connor, Tang, andTaylor, 1983)] for $\hat { \kappa } _ { \perp } ^ { 2 } = k _ { \perp } ^ { 2 } / k _ { \vartheta } ^ { 2 } \simeq s ^ { 2 } \vartheta ^ { 2 } | \boldsymbol { \nabla } r | ^ { 2 } \gg 1$ , which can¼ j jbe done analytically in many cases of practical interest (Zoncaand Chen, 2014b, 2014c), or numerically. The generality ofEqs. (3.17) and (3.18) makes them applicable to a variety ofMHD modes as well (Zonca and Chen, 2014b, 2014c), e.g.,internal and/or external kink modes by suitable extension of$\delta \hat { W } _ { n f }$ and $\delta \hat { W } _ { n k }$ expressions. Stability of these modes isexpected to be strongly influenced by plasma rotation, dueto the ideal MHD coupling with sound (Bondeson and Ward,1994; Betti, 1995) and Alfven waves ( ´ Gregoratto et al., 2001;Zheng, Kotschenreuther, and Chu, 2005), or due to resistivelayer (Finn, 1995; Gimblett and Hastie, 2000) and viscousboundary layer damping (Fitzpatrick and Aydemir, 1996).However, even stronger effects are expected when resonantinteractions are accounted for with thermal ions at the bounceor transit frequencies (Bondeson and Chu, 1996; Liu et al.,2004), or with either trapped thermal ions or electrons at theprecession frequency (Hu and Betti, 2004). Experimentalevidence also suggests the existence of EP-driven externalkink modes (Heidbrink et al., 2011; Okabayashi et al., 2011),which are the EPM counterpart of the resistive wall mode(RWM) (Pfirsch and Tasso, 1971). Recent reviews of thephysics of internal kink (sawtooth) stabilization (Chapmanet al., 2007; Graves et al., 2010, 2012) and analyses of high-βregimes for the demonstration power plant (DEMO)

(Chapman, Kemp, and Ward, 2011) confirm the necessity ofthorough kinetic models for the description of the plasmaoperation control in burning plasmas.

For short-wavelength SAW with radially localized modestructures, the mode structure decomposition of Eq. (3.9)reduces to the ballooning representation

$$
\begin{array}{l} f (r, \theta , \zeta) = \sum_ {m, n \in \mathbb {Z}} A _ {n} (r) e ^ {i n \zeta - i m \theta} \int e ^ {i (m - n q) \vartheta} \hat {f} _ {0 n} (r, \vartheta) d \vartheta \\ = \sum_ {m, n \in \mathbb {Z}} A _ {n} (r) e ^ {i n \zeta - i m \theta} \int e ^ {i (m - n q) \vartheta} \mathcal {P} _ {B n} (r, \vartheta) [ f _ {0 n} ] d \vartheta , \\ \end{array}
$$

where $\mathcal { P } _ { B n } ( r , \vartheta ) : f _ { 0 n } ( r ; n q - m ) \mapsto \hat { f } _ { 0 n } ( r , \vartheta )$ and the func-tions $f _ { 0 n } ( r ; n q - m )$ ð Þ ð Þare nearly invariant under radial trans-ð Þlations by multiples of $( n q ^ { \prime } ) ^ { - 1 }$ , while the radial envelopefunctions $A _ { n } ( r )$ ð Þhave characteristic spatial dependences onð Þmesoscales, intermediate between the perpendicular wavelengthand the equilibrium scale length (Zonca and Chen, 1993; Zonca,1993a). Because of the spatial scale separation among$f _ { 0 n } ( r ; n q - m ) , A _ { n } ( r )$ , and equilibrium nonuniformities, it isð Þ ð Þpossible to use the eikonal ansatz $A _ { n } ( r ) \sim \exp [ i \int n q ^ { \prime } \theta _ { k } ( r ) d r ]$ð Þ ½(Dewar et al., 1981, 1982). Thus, Eq. (3.10) becomes

$$
\boldsymbol {\nabla} _ {\perp} \mapsto i k _ {\vartheta} \boldsymbol {\nabla} r (s \vartheta - s \theta_ {k}) + i n \boldsymbol {\nabla} \zeta + i k _ {\vartheta} r \boldsymbol {\nabla} \theta \tag {3.24}
$$

and Eq. (2.37) can be rewritten as

$$
\left(\frac {\partial^ {2}}{\partial \vartheta^ {2}} - \frac {\partial_ {\vartheta} ^ {2} \hat {\kappa} _ {\perp}}{\hat {\kappa} _ {\perp}}\right) \delta \hat {\Psi} _ {n} - \frac {\mathcal {J} ^ {2} B _ {0} ^ {2}}{v _ {A} ^ {2}} \frac {\partial}{\partial t} \left[ \frac {\partial}{\partial t} + i \omega_ {* p i} - \frac {3}{4} k _ {\vartheta} ^ {2} \rho_ {i} ^ {2} \hat {\kappa} _ {\perp} ^ {2} \left(\frac {\partial}{\partial t} + i \omega_ {* p i} + i \omega_ {* T i}\right) \right] \delta \hat {\Phi} _ {n}
$$

$$
- \frac {4 \pi \mathcal {J} ^ {2} B _ {0}}{c k _ {\hat {g}} ^ {2} \hat {\kappa} _ {\perp}} \boldsymbol {b} \times \boldsymbol {\kappa} \cdot \nabla \sum \left\langle m (\mu B _ {0} + v _ {\parallel} ^ {2}) J _ {0} \frac {\partial}{\partial t} \delta \hat {g} _ {n} \right\rangle_ {v} + [ \text { nonlinear   terms } ] = 0. \tag {3.25}
$$

Here we introduced the notation $\delta \hat { \Phi } _ { n } \equiv \hat { \kappa } _ { \perp } \delta \hat { \phi } _ { n }$ , as inEq. (3.12), and $\omega _ { * p i } = \omega _ { * n i } + \omega _ { * T i } .$ , with

$$
\omega_ {* n i} = \left(\frac {T _ {0} c}{e n _ {0} B _ {0}}\right) _ {i} (\boldsymbol {b} \times \nabla n _ {0 i}) \cdot \boldsymbol {k} _ {\perp},
$$

$$
\omega_ {* T i} = \left(\frac {c}{e B _ {0}}\right) _ {i} (\boldsymbol {b} \times \nabla T _ {0 i}) \cdot \boldsymbol {k} _ {\perp}, \tag {3.26}
$$

for Maxwellian thermal plasma ions, and $k _ { \perp } = - i \pmb { \nabla } _ { \perp }$ .¼Furthermore, we have omitted the kink drive, for it scalesas $n ^ { - 1 }$ (cf. Sec. II.C), and the nonlinear terms, since they areanalyzed specifically in Sec. IV.C. Equations (3.13) and(3.16) meanwhile become

$$
\begin{array}{l} \delta I = \frac {2 \pi^ {2} c ^ {2}}{| \omega | ^ {2}} \sum_ {n \in \mathbb {Z}} \int_ {0} ^ {a} d r \frac {\left| k _ {\vartheta} \right| ^ {2} (d \psi / d r)}{\mathcal {J} B _ {0} ^ {2}} \Bigg | _ {\vartheta = 0} \\ \times (\delta \hat {\Psi} _ {- n 0 ^ {+}} ^ {\dagger} \delta \hat {\Psi} _ {n 0 ^ {+}}) i \Lambda_ {n}, \tag {3.27} \\ \end{array}
$$

$$
\delta W = \frac {2 \pi^ {2} c ^ {2}}{| \omega | ^ {2}} \sum_ {n \in \mathbb {Z}} \int_ {0} ^ {a} d r \frac {\left| k _ {\vartheta} \right| ^ {2} (d \psi / d r)}{\mathcal {J} B _ {0} ^ {2}} \Bigg | _ {\vartheta = 0}
$$

$$
\times \left(\delta \hat {\Psi} _ {- n 0 ^ {+}} ^ {\dagger} \delta \hat {\Psi} _ {n 0 ^ {+}}\right) \delta \bar {W} _ {n}, \tag {3.28}
$$

$\delta \bar { W } _ { n }$ expressed as, noting that,$\delta { \hat { \Psi } } _ { - n 0 ^ { + } } ^ { \dagger } \delta { \hat { \Psi } } _ { n 0 ^ { + } } = \delta { \hat { \Phi } } _ { - n 0 ^ { + } } ^ { \dagger } \delta { \hat { \Phi } } _ { n 0 ^ { + } } ^ { \dagger }$

$$
\begin{array}{l} \delta \bar {W} _ {n} = \delta \bar {W} _ {n f} + \delta \bar {W} _ {n k} \\ = (\delta \hat {\Phi} _ {- n 0 ^ {+}} ^ {\dagger} \delta \hat {\Phi} _ {n 0 ^ {+}}) ^ {- 1} \frac {1}{2} \int_ {- \infty} ^ {\infty} \left[ \left(\frac {\partial}{\partial \vartheta} \delta \hat {\Phi} _ {- n}\right) ^ {\dagger} \left(\frac {\partial}{\partial \vartheta} \delta \hat {\Phi} _ {n}\right) + \frac {\partial_ {\vartheta} ^ {2} \hat {\kappa} _ {\perp}}{\hat {\kappa} _ {\perp}} \delta \hat {\Phi} _ {- n} ^ {\dagger} \delta \hat {\Phi} _ {n} + \delta \hat {\Phi} _ {- n} ^ {\dagger} \frac {\mathcal {J} ^ {2} B _ {0} ^ {2}}{v _ {A} ^ {2}} \frac {\partial}{\partial t} \left(\frac {\partial}{\partial t} + i \omega_ {* p i}\right) \delta \hat {\Phi} _ {n} \right. \\ \left. + \delta \hat {\Phi} _ {- n} ^ {\dagger} \frac {4 \pi \mathcal {J} ^ {2} B _ {0}}{c k _ {\vartheta} ^ {2} \hat {\kappa} _ {\perp}} \boldsymbol {b} \times \boldsymbol {\kappa} \cdot \nabla \sum \left\langle m \left(\mu B _ {0} + v _ {\parallel} ^ {2}\right) J _ {0} \frac {\partial}{\partial t} \delta \hat {g} _ {n} \right\rangle_ {v} \right] d \vartheta . \tag {3.29} \\ \end{array}
$$

Here $\Lambda _ { n } , \delta \bar { W } _ { n }$ , and other physical quantities are dependenton r, due to the global equilibrium profile variations. Forvery localized modes, whose radial envelope variation$A _ { n } ( r )$ on mesoscales can be ignored, a direct comparisonð Þof Eqs. (3.16) and (3.28) yields $\delta { \hat { W } } _ { n } = | s | \delta { \bar { W } } _ { r }$ n and the¼ j jGFLDR becomes a local dispersion relation.

In the more general case, where global plasma nonun-iformities play important roles, the GFLDR can be cast as

$$
\begin{array}{l} [ i \Lambda_ {n} - (\delta \bar {W} _ {f} + \delta \bar {W} _ {k}) _ {n} ] A _ {n} (r) = D _ {n} (r, \theta_ {k}, \omega) A _ {n} (r) \\ = 0, \tag {3.30} \\ \end{array}
$$

with $D _ { n } ( r , \theta _ { k } , \omega )$ playing the role of a local dispersionð Þfunction. This equation can be generally solved using the factthat $\omega = \omega _ { 0 } + i \partial _ { t }$ , with $\omega _ { 0 }$ the typical (linear) mode frequency¼ þ(cf. Sec. II.C). In fact, we can describe the spatiotemporalevolution of SAW wave packets in toroidal plasmas expandingthe solutions of Eq. (3.30) about the characteristics

$$
D _ {n} (r, \theta_ {k 0} (r), \omega_ {0}) = 0. \tag {3.31}
$$

Then, letting $A _ { n } ( r ) = \exp ( - i \omega _ { 0 } t ) A _ { n 0 } ( r , t )$ , with $\partial _ { t } A _ { n 0 } ( r , t ) \sim$$\gamma _ { L } A _ { n 0 } ( r , t ) \sim \tau _ { N L } ^ { - 1 } A _ { n 0 } ( r , t )$ ð Þ ð Þ(cf. Secs. II.C and $\mathrm { I V . A } )$ ð Þ, the spa-ð Þ ð Þtiotemporal evolution equation for $A _ { n 0 } ( r , t )$ is

$$
\begin{array}{l} \frac {\partial D _ {n}}{\partial \omega_ {0}} \left(i \frac {\partial}{\partial t}\right) A _ {n 0} + \frac {\partial D _ {n}}{\partial \theta_ {k 0}} \left(- \frac {i}{n q ^ {\prime}} \frac {\partial}{\partial r} - \theta_ {k 0}\right) A _ {n 0} \\ + \frac {1}{2} \frac {\partial^ {2} D _ {n}}{\partial \theta_ {k 0} ^ {2}} \left[ \left(- \frac {i}{n q ^ {\prime}} \frac {\partial}{\partial r} - \theta_ {k 0}\right) ^ {2} A _ {n 0} - \frac {i}{n q ^ {\prime}} \frac {\partial \theta_ {k 0}}{\partial r} A _ {n 0} \right] \\ = S _ {n} (r, t). \tag {3.32} \\ \end{array}
$$

The $S _ { n } ( r , t )$ on the right-hand side can represent either a sourceð Þterm or nonlinear interactions (cf. Sec. IV.A). The solution ofEq. (3.32) identifies important time scales, such as the inverselinear growth time $\gamma _ { L } ^ { - 1 }$ and the formation time of the globaleigenmode structure $\tau _ { A }$ , which is of the order of the wave-packet bounce time between WKB turning points (Zonca,Chen, and White, 2004). It can be shown that the global modedispersion relation is (Zonca and Chen, 1993; Zonca, 1993a,1993b)

$$
\Phi_ {0} (\omega_ {0}) = \oint n q ^ {\prime} \theta_ {k 0} d r - k \pi = 2 \ell \pi , \quad \ell \in \mathbb {N}. \tag {3.33}
$$

Here k 0 or k 1, respectively, for librations or rotations of$\theta _ { k 0 }$ ¼ ¼characteristics of Eq. (3.31).

Detailed applications of the GFLDR theoretical frameworkto various branches of the SAW spectrum in toroidal plasmas(cf. Sec. III.B) and their experimental observations are givenby Zonca and Chen (2014c). In this work, we are mainlyinterested in the extensions of those analyses to nonlinearphenomena (cf. Sec. IV).

# IV. NONLINEAR ALFVEN WAVE BEHAVIOR ´AND SELF-CONSISTENT INTERACTIONSWITH ENERGETIC PARTICLES

The ordering estimates of the vorticity equation in Sec. II.Cintroduce two different nonlinear dynamic regimes in thelong-wavelength limit. For $\epsilon _ { \omega } > \epsilon _ { \perp } ^ { 2 }$ , nonlinear wave-waveinteractions are determined by the polarization (inertia) non-linearity and the MHD plasma description is reasonablyaccurate. Meanwhile, for $\epsilon _ { \omega } < \epsilon _ { \perp } ^ { 2 }$ , Maxwell stress and pres-sure stress tensor nonlinearity become dominant and kinetictheory becomes necessary at increasingly shorter wave-lengths. Thus, the nonlinear dynamics of Alfven waves ´crucially depends on the existence of the so-called Alfvenic ´state (cf. Sec. II.C), where Reynolds and Maxwell stressescancel exactly and large amplitude SAW can be supported.Consequently, physics processes that are responsible forbreaking the Alfvenic state are of great importance for the´nonlinear evolution of the SAW spectrum.

As anticipated in Sec. III, the GFLDR theoretical frame-work provides a useful starting point for our analyses ofnonlinear physics of SAW, DAW, and EPs in burning plasmas.Section IV.A discusses the general theoretical approachadopted here, which is formulated as a NLSE with integro-differential nonlinear terms. That equation is then used in latersections to investigate nonlinear processes affecting DAWbehavior.

Many of these issues can be analyzed and illuminated inuniform plasmas and are presented in Sec. IV.B, where thefinite ion compressibility effect (polarization nonlinearity) isanalyzed in the long-wavelength limit, showing that it yieldsthe decay of a SAW into another SAW and an ISW (Sagdeevand Galeev, 1969) (cf. Sec. IV.B.1). However, for sufficientlyshort wavelength there is a transition to nonlinear behaviordominated by Reynolds and Maxwell stresses, which requiresaccounting for wavelengths comparable with the ion Larmorradius (Hasegawa and Chen, 1975, 1976). In this case, KAWsbreak the ideal Alfvenic state and the three-wave SAW decay ´is taken over by the three-wave KAW decay (Hasegawa andChen, 1976). Such a transition has important consequences onplasma transport, since SAW decay preserves the anisotropyof the initial $k _ { \perp }$ spectrum, while KAW decay tends to make itisotropic (cf. Sec. IV.B.2). These findings, thus, demonstratethat, in general, it may be necessary to adopt the kineticdescription in the study of DAW turbulence. The breaking ofthe Alfvenic state by KAWs also affects the nonlinear ´excitation of convective cells, as shown in Sec. IV.B.3.Convective cells are the uniform plasma counterpart of zonalflows and fields in toroidal systems. Studying convective cellsthus provides useful insights to understanding the morecomplex nonlinear interplay between Alfven waves and zonal´structures (ZS) (cf. Sec. II.D), which will be further discussedlater in this section and in Sec. VI within a broader physicsframework.

In Sec. IV.C, we show how geometry of the plasmaequilibrium and spatial nonuniformities affect, both qualita-tively and quantitatively, the nonlinear processes discussedpreviously. The tokamak counterpart of the SAW decayprocess in a uniform plasma is TAE frequency cascadingvia nonlinear Landau damping (Hahm and Chen, 1995),discussed in Sec. IV.C.1. At shorter wavelengths, as in theKAW decay, polarization nonlinearity becomes subdominant,and Maxwell stress and pressure stress tensor (includingReynolds stress; cf. Secs. II.B and II.D) nonlinear termsdetermine the cross section of TAE frequency cascading. Thisanalysis, however, remains to be carried out. In Sec. IV.C.2,we also discuss the generation of ZS by finite-amplitude TAE(Spong, Carreras, and Hedrick, 1994; Todo, Berk, andBreizman, 2010; Chen and Zonca, 2012) as the toroidalgeometry analog of the generation of convective cells byKAW. These various processes may by themselves yield toTAE or AE saturation levels that possibly explain someexperimental observations. More generally, however, satura-tion levels $( | \delta B _ { r } / B _ { 0 } | \sim 1 0 ^ { - 3 } )$ expected for the individualj jnonlinear interactions are larger than observed values$( | \delta B _ { r } / B _ { 0 } | \lesssim 5 \times 1 0 ^ { - 4 } )$ [see, e.g., Heidbrink et al. (2008)]. Itj jis nonetheless important to identify and keep these processesin account, especially in conditions where a number ofnonlinear interactions may be simultaneously active andultimately determine the AE fluctuation amplitude. In additionto regulating turbulence intensity and plasma transport,coherent nonlinear interaction of AE and ZS may influencefine structures of the AE frequency spectrum (cf. Sec. IV.C.2),as is the case of modulation interactions due to wave-particlenonlinear dynamics (Fasoli et al., 1998) (cf. Sec. IV.D.3 andrelated discussion in Sec. IV.D.6). Finally, we analyze the AEnonlinear interplay with the SAW continuous spectrum innonuniform systems, which may yield either enhanced con-tinuum damping (Vlad et al., 1992; Zonca et al., 1995; Chenet al., 1998) (cf. Sec. IV.C.3) or nonlinear instability, as in thecase with finite-amplitude MHD activity (Biancalani et al.,2010a, 2010b, 2011) (cf. Sec. IV.C.4).

The nonlinear wave-particle interaction of AEs and EPMswith EPs is discussed in Sec. IV.D. We start from the analysisof the nonlinear dynamics of a nearly monochromatic ener-getic electron beam in a 1D plasma (O’Neil, Winfrey, andMalmberg, 1971; O’Neil and Winfrey, 1972), given inSec. IV.D.1, for this is the classical problem on which themode dispersion relation and nonlinear behavior in a beam-plasma system were formulated and understood for the firsttime. The 1D beam-plasma problem is also important forunderstanding aspects of the nonlinear interaction of AE withEPs. In fact, there are currently two paradigms for discussingthese physics. One is the bump-on-tail paradigm, which isbased on wave trapping in uniform plasma, including effectsof source and dissipation,12 that occurs due to wave-particle“resonance detuning.” This paradigm was extensively devel-oped by Berk and Breizman (1990a, 1990b, 1990c) andapplied to explain experimental observations [see Breizmanand Sharapov (2011) for a recent review]. The other paradigmmay be called the fishbone paradigm (Chen and Zonca, 2013;Zonca et al., 2015b) in which the role of magnetic fieldgeometry and plasma nonuniformity is crucial, and wave-particle interaction may be limited due to the finite radiallocalization of the mode structures, i.e., “radial decoupling”(Chen, White, and Rosenbluth, 1984; Briguglio, Zonca, andVlad, 1998; Zonca et al., 2005). Furthermore, the self-consistent interplay of instabilities and EP transport may leadto secular EP losses due to phase locking of fluctuations andresonant particles via frequency sweeping (White et al.,1983).

The nonlinear physics of the bump-on-tail paradigm areanalyzed in Sec. IV.D.2, stemming from the original works byBerk and Breizman (1990a, 1990b, 1990c). Its applications toAE experimental observations are discussed in Sec. IV.D.3,which also addresses its underlying assumptions and itsconsequent validity limits. Some of these limitations can beovercome by approximate numerical simulation models,based on perturbative treatment of EPs, which are presentedin Sec. IV.D.4. The bump-on-tail paradigm applies sufficientlyclose to marginal stability, when fluctuation-induced radialparticle excursions are smaller than the mode radial wave-length. For sufficiently strong external power inputs and,therefore, EP power density sources, nonlinear EP excursionsexplore regions of radially varying mode structures and thus atransition typical of nonuniform plasmas is expected in the AEnonlinear dynamics (Zonca et al., 2005), while EP redistrib-utions occur on mesoscales. The general theoretical frame-work, formulated in Sec. IV.D.5, allows one to describe thetransition from uniform to nonuniform plasma behavior,illuminated by recent numerical simulation results (Wang etal., 2012; Zhang, Lin, and Holod, 2012; Briguglio et al.,2014) and to unify bump-on-tail and fishbone paradigms(Zonca et al., 2015b). Effects of such a transition becomemore important as drive strength increases and are mostapparent for EPMs (cf. Sec. IV.D.6) and fishbones(cf. Sec. IV.D.7), which are characterized by the nonpertur-bative interplay of nonlinear mode dynamics and EP transportprocesses.

Further remarks and discussion related to the generaltheoretical formulation of Sec. IV.A are presented inSec. IV.E, where possible interesting connections to otherfields of physics research are also discussed.

# A. General theoretical approach

Here we further elaborate on the GFLDR theoreticalframework and derive a general form of governing equationsfor addressing nonlinear physics of SAW, DAW, and EPs inburning plasmas. Equation (3.32) describes the spatiotemporalevolution of DAW wave packets in toroidal plasmas due to theinfluence of external sources and/or nonlinear dynamics.From Eq. (3.30), a useful formal interpretation of the left-hand side is obtained isolating linear terms in the localdispersion function $D _ { n } ( r , \theta _ { k 0 } ( r ) , \omega _ { 0 } )$ , while nonlinear andð Þexternal source terms are collected on the right-hand side.Thus,

$$
\begin{array}{l} S _ {n} (r, t) = - D _ {n} ^ {N L} + S _ {n} ^ {\text { ext }} (r, t) \\ = (\delta \bar {W} _ {f} ^ {N L} + \delta \bar {W} _ {k} ^ {N L}) _ {n} - i \Lambda_ {n} ^ {N L} + S _ {n} ^ {\mathrm{ext}} (r, t), \tag {4.1} \\ \end{array}
$$

where $S _ { n } ^ { \mathrm { e x t } } ( r , t )$ explicitly denotes external sources, the super-ð Þscript NL stands for nonlinear, and the definition of thevarious terms follows from Eqs. (3.13), (3.16), (3.27), and(3.28). In general, $S _ { n } ( r , t )$ can be written symbolically, inð Þterms of amplitude expansion, as (Chen, Zonca, and Lin,2005; Zonca et al., 2006)

$$
\begin{array}{l} S _ {n} (r, t) - S _ {n} ^ {\text { ext }} (r, t) = \left(C _ {n, 0} + C _ {0, n}\right) \circ A _ {n 0} (r, t) A _ {z 0} (r, t) \\ + \sum_ {n ^ {\prime} + n ^ {\prime \prime} = n} ^ {n ^ {\prime}, n ^ {\prime \prime} \neq n} C _ {n ^ {\prime}, n ^ {\prime \prime}} \circ A _ {n ^ {\prime} 0} (r, t) A _ {n ^ {\prime \prime} 0} (r, t), \tag {4.2} \\ \end{array}
$$

where $C _ { n ^ { \prime } , n ^ { \prime \prime } }$ are generally integrodifferential operators, whichimply nonlocal interactions in the n toroidal mode numberspace and whose composition with (action on) $A _ { z 0 } , A _ { n 0 }$ isdenoted by $^ { 6 6 } \mathrm { o } , \vec { \upsilon } \mathrm { ~  ~ \Omega ~ }$ and $A _ { z 0 }$ and $A _ { n 0 }$ are, respectively, the radialenvelope functions of the zonal and $n \neq 0$ components. Herewe included nonlinear dynamics that modify the $n = 0$“zonal” particle distribution function $\delta { \bar { F } } _ { z } ,$ ¼ given byEq. (2.22) (Zonca et al., 2000). Therefore, $A _ { z 0 }$ not onlyrepresents the amplitude of ZS, but it also symbolicallyindicates the nonlinear distortion of the equilibrium particledistribution function. This distortion effect enters Eq. (4.1)through velocity-space integrals, implying that $A _ { z 0 } ,$ whenaccounting for interactions with $\delta { \bar { F } } _ { z } ,$ is by itself a nonlinearfunction of $A _ { n 0 }$ and that the dependence is quadratic,$A _ { z 0 } \propto | A _ { n 0 } | ^ { 2 }$ . As explained in Sec. IV.D.5.b, we refer to thesej jcontributions as phase-space ZS (Zonca et al., 2013, 2015b).Thus, the source term in Eq. (4.1) is intended to contain acubic nonlinearity with respect to the envelope function

$A _ { n 0 } ( r , t )$ . The last term in Eq. (4.2) accounts for three-waveð Þinteractions and, in general, nonlocal spectral transfers.Combining all the various terms, Eq. (3.32) can be cast inthe form of a NLSE with integrodifferential terms

$$
\begin{array}{l} \frac {\partial D _ {n} ^ {L}}{\partial \omega_ {0}} \left(i \frac {\partial}{\partial t}\right) A _ {n 0} (r, t) + \frac {\partial D _ {n} ^ {L}}{\partial \theta_ {k 0}} \left(- \frac {i}{n q ^ {\prime}} \frac {\partial}{\partial r} - \theta_ {k 0}\right) A _ {n 0} (r, t) \\ + \frac {1}{2} \frac {\partial^ {2} D _ {n} ^ {L}}{\partial \theta_ {k 0} ^ {2}} \left[ \left(- \frac {i}{n q ^ {\prime}} \frac {\partial}{\partial r} - \theta_ {k 0}\right) ^ {2} - \frac {i}{n q ^ {\prime}} \frac {\partial \theta_ {k 0}}{\partial r} \right] A _ {n 0} (r, t) \\ = S _ {n} ^ {\mathrm{ext}} (r, t) + \left(C _ {n, 0} + C _ {0, n}\right) \circ A _ {n 0} (r, t) A _ {z 0} (r, t) \\ + \sum_ {n ^ {\prime} + n ^ {\prime \prime} = n} ^ {n ^ {\prime}, n ^ {\prime \prime} \neq n} C _ {n ^ {\prime}, n ^ {\prime \prime}} \circ A _ {n ^ {\prime} 0} (r, t) A _ {n ^ {\prime \prime} 0} (r, t). \tag {4.3} \\ \end{array}
$$

Note that Eq. (4.3) describes both short-wavelength modes,for which Eq. (3.32) was derived, and global long-wavelengthmodes with one isolated singular layer. The argument yieldingEq. (4.3) from Eqs. (3.30) and (3.32) can be repeated for theGFLDR in the form of Eq. (3.17). As a result, one obtainsEq. (4.3) again, provided that $\theta _ { k 0 } = \partial / \partial r = 0$ is assumed,i.e., considering $A _ { n 0 }$ ¼ ¼as the amplitude of the n mode at thesingular layer (cf. Sec. IV.D.7). The same also applies for thevanishing magnetic shear case, Eq. (3.18). Thus, we mayconsider Eq. (4.3) as the general form of governing equationsfor addressing nonlinear physics of Alfven waves and EPs in ´burning plasmas. Expressions of the nonlinear-coupling oper-ators $C _ { n ^ { \prime } , n ^ { \prime \prime } }$ depend on the specific nonlinear interactions, andsome examples are discussed in the remainder of this section.

Equation (4.3) demonstrates that observations of the EP-driven DAW spectrum are expected to be largely described bylinear physics, as noted experimentally by Van Zeeland et al.(2006), while nonlinear dynamics can be understood ascoupling of relevant degrees of freedom on a time scale $\tau _ { N L } \sim$$\gamma _ { L } ^ { - 1 }$ [cf. Sec. II.C and Zonca and Chen (2014b), and Zonca etal. (2015a, 2015b) for an in-depth discussion of this point].Furthermore, Eq. (4.3) allows us to readily recognize thevarious spatiotemporal scales for the nonlinear dynamicevolution of DAWs. In addition to the inverse linear growthrate $\gamma _ { L } ^ { - 1 }$ and the formation time of the global eigenmodestructure $\tau _ { A } \ ( \mathrm { Z o n c a } .$ , Chen, and White, 2004) (cf. Sec. III.C), infact, one can identify nonlinear processes and correspondingtime scales separating ideal region response from singularlayer dynamics, as suggested by Eq. (4.1). Recalling that$\tau _ { N L } \sim \gamma _ { L } ^ { - 1 }$ , different behavior is expected for $\tau _ { A } < \tau _ { N L } \sim \gamma _ { L } ^ { - 1 }$ ,typical of AE, and for $\tau _ { A } \sim \tau _ { N L } \sim \gamma _ { L } ^ { - 1 }$ , which generally appliesfor EPM.

Equation (4.3) is also a useful starting point for constructingreduced nonlinear dynamic models with various levels ofapproximation for understanding selected aspects of theprocesses under investigation. Different terms enteringEq. (4.3) can be evaluated either analytically or with sim-plified numerical descriptions, helping, thus, building modelswith reliable predictive capabilities. Three-wave couplingsmodify the nonlinear dynamics via the processes discussed inSecs. IV.B and IV.C, which are the dominant nonlineardynamics of the DAW spectrum caused by the core plasmacomponent (cf. Sec. II.E) and directly affecting fluctuation-induced transport of the thermal plasma. Meanwhile, for aspectrum of low-amplitude fluctuations, $\lvert \delta B _ { \perp } / B _ { 0 } \rvert \sim 1 0 ^ { - 4 }$with $| \gamma _ { L } / \omega _ { 0 } | \sim | \omega _ { 0 } \tau _ { N L } | ^ { - 1 } \ll 1$ j jas in the case of DAWs excitedj j j jby EPs (cf. Sec. II.E), transport processes are dominated bywave-particle resonant interactions (White et al., 1983, 2010a,2010b) and by the evolution of phase-space ZS (cf. Sec. IV.D).Nonlinear wave-wave couplings and wave-particle inter-actions for DAW excited by EPs are historically consideredseparately, for simplicity and clarity of the analysis. However,noting that the existence of the SAW continuous spectrumcould lead to the excitation of short-wavelength modes viaresonant mode conversion of longer scale lengths excited byEPs, EPs could then act as mediators of cross-scale couplings(Zonca, 2008; Zonca and Chen, 2008) 13 and play a unique rolein determining complex behavior in burning plasmas (see alsoSecs. IV.E and VI.B). Thus, a comprehensive understandingof the nonlinear physics of DAW instabilities excited by EPswould require a self-consistent treatment of both nonlinearwave-wave and wave-particle interactions and is beyond thescope of this review. Here, we mainly focus on nonlineardynamics of single-n modes14 and separate the analysis ofwave-wave and wave-particle nonlinear interactions in orderto delineate more clearly the underlying physics mechanisms.

# B. Nonlinear shear Alfven waves in uniform plasmas ´

Let us first explore the simple limit of an infinite, uniformplasma with $\pmb { { B } _ { 0 } } = B _ { 0 } \hat { z }$ . Within the generally valid approxi-¼mation of the quasineutrality condition and $m _ { i } \gg m _ { e } ,$ , we havethe following one-fluid equation of motion:

$$
\varrho_ {m} (\partial_ {t} + \boldsymbol {u} \cdot \nabla) \boldsymbol {u} = - \nabla \cdot \boldsymbol {P} + \boldsymbol {j} \times \boldsymbol {B} / c, \tag {4.4}
$$

where $\begin{array} { r } { Q _ { m } = \sum _ { j } n _ { j } m _ { j } \simeq n _ { i } m _ { i } } \end{array}$ and $\mathbf { \nabla } \mathbf { u } \simeq \mathbf { u } _ { i } .$ . Equation (4.4) is¼readily obtained from Eq. (2.14) decomposing the stresstensor as pressure and Reynolds stress, as usual, i.e., defining$\mathcal { P } \equiv P + \varrho _ { m } \pmb { u } \pmb { u }$ . Letting $\pmb { u } = \pmb { u } _ { 0 } + \delta \pmb { u }$ , etc., and noting$\pmb { u } _ { 0 } = j _ { 0 } = 0$ ¼, Eq. (4.4) becomes

$$
(\varrho_ {m 0} + \delta \varrho_ {m 0}) (\partial_ {t} + \delta \boldsymbol {u} \cdot \nabla) \delta \boldsymbol {u} = - \nabla \cdot \delta \boldsymbol {P} + \delta \boldsymbol {j} \times \boldsymbol {B} / c. \tag {4.5}
$$

We further assume that SAW and CAW frequencies are wellseparated $( | \nabla _ { \perp } | \gg | \nabla _ { \| } | )$ and $\beta \ll 1$ . Thus, Eqs. (2.7) and (2.8)j j j japply and only dynamics of SAW and ISW are kept. If we nowfurther make the crucial assumption that all the interactingwaves are SAWs, which are nearly incompressible, we thenhave $\nabla \cdot \delta \pmb { u } \simeq 0$ and $\delta \boldsymbol { Q } _ { m } \simeq 0$ , $\delta P \simeq 0$ . Then, Eq. (4.5)becomes

$$
\varrho_ {m 0} \partial_ {t} \delta \boldsymbol {u} = \boldsymbol {F} _ {p} ^ {(2)} + \delta \boldsymbol {j} \times \boldsymbol {B} _ {0} / c, \tag {4.6}
$$

where the nonlinear ponderomotive force $F _ { p } ^ { ( 2 ) }$ is defined as

$$
\boldsymbol {F} _ {p} ^ {(2)} = \delta \boldsymbol {j} \times \delta \boldsymbol {B} / c - \varrho_ {m 0} \delta \boldsymbol {u} \cdot \nabla \delta \boldsymbol {u} = - \nabla (\delta B) ^ {2} / (8 \pi) - \boldsymbol {M x} - \boldsymbol {R e},
$$

and

$$
\boldsymbol {M} \boldsymbol {x} = - (\delta \boldsymbol {B} \cdot \nabla) \delta \boldsymbol {B} / (4 \pi) \simeq - (\delta \boldsymbol {B} _ {\perp} \cdot \nabla) \delta \boldsymbol {B} _ {\perp} / (4 \pi),
$$

$$
\boldsymbol {R e} = \varrho_ {m 0} (\delta \boldsymbol {u} \cdot \nabla) \delta \boldsymbol {u} \simeq \varrho_ {m 0} (\delta \boldsymbol {u} _ {\perp} \cdot \nabla) \delta \boldsymbol {u} _ {\perp}, \tag {4.7}
$$

are, respectively, the divergence of Maxwell and Reynoldsstresses. The approximations are justified since $\beta \ll 1$ and$| \nabla _ { \perp } | \gg | \nabla _ { \| } | ;$ both $\delta B _ { \parallel }$ and $\delta u _ { \parallel }$ are, hence, suppressed here.Equation (4.6) may be regarded as the basic equation for SAWinteractions subject to the above constraints.

Equation (4.6) gives $\delta \pmb { j } _ { \bot }$ as

$$
\delta \boldsymbol {j} _ {\perp} = \delta \boldsymbol {j} _ {\perp} ^ {(1)} + \delta \boldsymbol {j} _ {\perp} ^ {(2)}, \tag {4.8}
$$

where $\delta \pmb { j } _ { \perp } ^ { ( 1 ) } = ( c / B _ { 0 } ) \pmb { b } \times \varrho _ { m 0 } \partial _ { t } \delta \pmb { u } _ { \perp }$ is the polarization current,and $\delta \mathbf { j } _ { \perp } ^ { ( 2 ) }$ ¼ ð Þis the nonlinear current

$$
\delta \boldsymbol {j} _ {\perp} ^ {(2)} = - (c / B _ {0}) \boldsymbol {b} \times \boldsymbol {F} _ {p} ^ {(2)}. \tag {4.9}
$$

For SAW dynamics, Eqs. (2.12) and (2.13), $\nabla ^ { 2 } \delta A _ { \parallel } \simeq$$\nabla _ { \perp } ^ { 2 } \delta A _ { \parallel } = - ( 4 \bar { \pi / \epsilon } ) \delta j _ { \parallel } .$ yield the following vorticity equation:

$$
(\boldsymbol {b} \cdot \nabla) (- c / 4 \pi) \nabla_ {\perp} ^ {2} \delta A _ {\parallel} + \nabla_ {\perp} \cdot \delta \boldsymbol {j} _ {\perp} = 0, \tag {4.10}
$$

where $\delta { \pmb B } = \nabla \times \delta { \pmb A }$ , $\delta \pmb { { \cal E } } = - ( \nabla \delta \phi + \partial _ { t } \delta \pmb { { \cal A } } / c )$ , and $\delta A \simeq$$\delta A _ { | | } \pmb { b } .$ ¼ ¼ Thus, we have $\delta E _ { \perp } \simeq - \nabla _ { \perp } \delta \phi$ Þand $\delta E _ { \parallel } =$$- \pmb { b } \cdot \nabla \delta \phi - \partial _ { t } \delta A _ { \parallel } / c$ ¼. Adopting the flux function δψ definedin Eq. (2.31), Eq. (4.10) can be written as

$$
(c ^ {2} / 4 \pi) (\boldsymbol {b} \cdot \nabla) ^ {2} \nabla_ {\perp} ^ {2} \delta \psi + \partial_ {t} (\nabla_ {\perp} \cdot \delta \boldsymbol {j} _ {\perp}) = 0. \tag {4.11}
$$

We now make the final MHD approximations,

$$
\delta \boldsymbol {u} _ {\perp} \simeq (c / B _ {0}) \delta \boldsymbol {E} _ {\perp} \times \boldsymbol {b} = (c / B _ {0}) \boldsymbol {b} \times \nabla_ {\perp} \delta \phi , \tag {4.12}
$$

and

$$
\delta E _ {\parallel} = - \boldsymbol {b} \cdot \nabla (\delta \phi - \delta \psi) \simeq 0. \tag {4.13}
$$

Equation (4.11) then becomes

$$
c ^ {2} [ (\boldsymbol {b} \cdot \nabla) ^ {2} - v _ {A} ^ {- 2} \partial_ {t} ^ {2} ] \nabla_ {\perp} ^ {2} \delta \phi + 4 \pi \partial_ {t} [ \nabla \cdot \delta \boldsymbol {j} _ {\perp} ^ {(2)} ] = 0, \tag {4.14}
$$

and

$$
\nabla \cdot \delta \boldsymbol {j} _ {\perp} ^ {(2)} = - (c / B _ {0}) \boldsymbol {b} \cdot \nabla \times (\boldsymbol {R e} + \boldsymbol {M x}). \tag {4.15}
$$

Equation (4.15) has the interesting properties that $\nabla _ { \perp } \cdot \delta \pmb { j } _ { \perp } ^ { ( 2 ) } = 0$if $R e + M x = 0$ or

$$
\delta \boldsymbol {u} _ {\perp w} / v _ {A} = \pm \delta \boldsymbol {B} _ {\perp w} / B _ {0}. \tag {4.16}
$$

Equation (4.16) is the Walen relation ( ´ Walen, 1944 ´ ). In termsof δϕ and $\delta A _ { \parallel } .$ , we have

$$
\delta \phi_ {w} / v _ {A} = \pm \delta A _ {\| w} / c
$$

or

$$
\partial_ {t} (\delta \phi_ {w} / v _ {A}) = \mp (\boldsymbol {b} \cdot \nabla) \delta \psi_ {w} = \mp (\boldsymbol {b} \cdot \nabla) \delta \phi_ {w}. \tag {4.17}
$$

Equation (4.17) thus demonstrates that given the Walen´relation, Eq. (4.16),

$$
[ (\boldsymbol {b} \cdot \nabla) ^ {2} - v _ {A} ^ {- 2} \partial_ {t} ^ {2} ] \delta \phi_ {w} = 0, \tag {4.18}
$$

and Eq. (4.14) is self-consistently satisfied regardless of themagnitude of $\delta \phi _ { w }$ and $\delta A _ { w }$ or $\delta \pm _ { \perp \nu }$ and $\delta B _ { \perp w } .$ This is thecelebrated Alfvenic state ( ´ Alfven, 1942 ´ , 1950; Walen, 1944 ´ ;Elsasser, 1956; Hasegawa and Sato, 1989). That is, apurely copropagating $[ \partial _ { t } + ( \pmb { b } \cdot \nabla ) ] \delta \phi _ { w + } = 0$ or counterpro-pagating $[ \partial _ { t } - ( \pmb { b } \cdot \nabla ) ] \bar { \delta } \phi _ { w - } = 0$ Þ þ ¼finite-amplitude SAW is a½ ð Þ ¼self-consistent solution to the nonlinear SAW equation (4.14).Nonlinear interactions thus can occur only among oppositelypropagating SAWs. There exists a vast amount of literature[see, e.g., Biskamp (1993)] investigating the consequences ofsuch interactions within the incompressibility and ideal MHDassumptions, and we will not go into details here. Instead, thispaper focuses on effects relevant to fusion plasmas, whichbreak the constraints leading to the existence of Alfvenic ´states. More specifically, in the following sections, we inves-tigate nonlinear SAW dynamics including effects of finitecompressibility, ion Larmor radii, and geometries.

# 1. Effects of finite ion compressibility

By relaxing the incompressibility constraints, it was firstshown by Sagdeev and Galeev (1969) that a SAW canparametrically decay into an ISW and a backscatteredSAW. Specifically, let us consider the three-wave interactionsamong the pump SAW $\Omega _ { 0 } = ( \omega _ { 0 } , k _ { 0 } )$ , the daughter ISW$\boldsymbol { \Omega } _ { s } = \left( \omega _ { s } , \boldsymbol { k } _ { s } \right)$ ¼ ð Þ, and the lower-sideband SAW $\Omega _ { - } = ( \omega _ { - } , k _ { - } ) ,$¼where $\omega _ { - } = \omega _ { s } - \omega _ { 0 }$ and $\pmb { k } _ { - } = \pmb { k } _ { s } - \pmb { k } _ { 0 }$ ¼ ð. Note that, in the $\Omega _ { s }$¼ ¼mode, the dynamics is predominantly along $\mathbf { { \cal B } } _ { 0 } .$ One can thenshow that the dominant nonlinear effect of SAW on the $\Omega _ { s }$mode enters via the parallel ponderomotive force, i.e.,

$$
\begin{array}{l} \boldsymbol {b} \cdot (\delta \boldsymbol {j} _ {\perp} \times \delta \boldsymbol {B} _ {\perp}) _ {s} / c = - \nabla_ {\parallel} (\delta B _ {\perp} ^ {2}) _ {s} / (8 \pi) \\ = - n _ {0} e \nabla_ {\parallel} \delta \phi_ {p s}, \tag {4.19} \\ \end{array}
$$

$\begin{array} { r } { \delta \pmb { B } _ { \perp } = \sum _ { \pmb { k } } \delta \pmb { B } _ { \pmb { k } \perp } \exp ( - i \omega _ { \pmb { k } } t + i \pmb { k } \cdot \pmb { x } ) , ( \delta \pmb { B } _ { \perp } ^ { 2 } ) _ { s } = \delta \pmb { B } _ { 0 \perp } \cdot \delta \pmb { B } _ { - \perp } , } \end{array}$and $\delta \phi _ { p s }$ ð þ Þ ð Þ ¼is the corresponding ponderomotive potential.That is,

$$
\varrho_ {m 0} (- i \omega_ {s}) \delta u _ {\parallel s} = - i k _ {s \parallel} (\delta P _ {s} + \delta \boldsymbol {B} _ {0 \perp} \cdot \delta \boldsymbol {B} _ {- \perp} / 8 \pi). \tag {4.20}
$$

Applying the equation of state, we have $\delta P _ { s } = $$( \gamma _ { e } T _ { e } + \gamma _ { i } T _ { i } ) \delta n _ { s } \equiv T \delta n _ { s }$ . ¼ The continuity equation$n _ { 0 } k _ { s \parallel } \delta u _ { \parallel s } = \omega _ { s } \delta n _ { s }$ then yields

$$
\omega_ {s} ^ {2} \epsilon_ {s} \delta \varrho_ {m s} = k _ {s \parallel} ^ {2} \delta \boldsymbol {B} _ {0 \perp} \cdot \delta \boldsymbol {B} _ {- \perp} / (8 \pi) \tag {4.21}
$$

and, with $c _ { s } ^ { 2 } \equiv T / m _ { i } .$

$$
\epsilon_ {s} = 1 - k _ {s \parallel} ^ {2} c _ {s} ^ {2} / \omega_ {s} ^ {2}. \tag {4.22}
$$

As to the $\Omega _ { - }$ − SAW sideband, the dominant coupling effectto $\Omega _ { s }$ is via $\delta Q _ { m s }$ in the polarization current, i.e.,

$$
\begin{array}{l} \delta \boldsymbol {j} _ {\perp -} ^ {(2)} = (c / B _ {0}) \boldsymbol {b} \times [ \delta \varrho_ {m s} \partial_ {t} \delta \boldsymbol {u} _ {\perp} ] _ {-} \\ = (c / B _ {0}) \delta \varrho_ {m s} (i \omega_ {0}) \boldsymbol {b} \times \delta \boldsymbol {u} _ {\perp 0} ^ {*}. \tag {4.23} \\ \end{array}
$$

The vorticity equation (4.14), for the $\Omega _ { - }$ mode, then becomes

$$
\epsilon_ {A -} k _ {- \perp} ^ {2} \delta \phi_ {-} = (\delta \varrho_ {m s} / \varrho_ {m 0}) (k _ {0 \perp} \cdot k _ {- \perp}) \delta \phi_ {0} ^ {*}, \tag {4.24}
$$

where

$$
\epsilon_ {A -} = 1 - k _ {- \parallel} ^ {2} v _ {A} ^ {2} / \omega_ {-} ^ {2}, \tag {4.25}
$$

and we noted $\delta \phi _ { 0 , - } \simeq \delta \psi _ { 0 , - }$ . Equation (4.21) along withEq. (4.24) then yields the following parametric dispersionrelation:

$$
\epsilon_ {s} \epsilon_ {A -} = \frac {1}{2} k _ {0 \perp} ^ {2} \rho_ {s} ^ {2} \cos^ {2} \theta_ {c} \left(\frac {k _ {- \parallel}}{k _ {0 \parallel}}\right) | \Phi_ {0} | ^ {2}, \tag {4.26}
$$

where $\Phi _ { 0 } = e \delta \phi _ { 0 } / T , \rho _ { s } = c _ { s } / \Omega _ { i }$ , and $\theta _ { c }$ is the angle between$k _ { 0 \perp }$ and $k _ { - \bot } .$ ¼. For resonant decays, we have $\omega _ { s } = i \gamma + \omega _ { s r } ,$$\omega _ { s r } = k _ { s \parallel } c _ { s } , \omega _ { - } = i \gamma + ( \omega _ { s r } - \omega _ { 0 } ) , \omega _ { 0 } - \omega _ { s r } = | k _ { - \parallel } | v _ { A } .$ , and¼ ¼ þ ðEq. (4.26) then reduces to

$$
\frac {\gamma^ {2}}{\omega_ {0} \omega_ {s r}} = \frac {1}{8} k _ {0 \perp} ^ {2} \rho_ {s} ^ {2} \cos^ {2} \theta_ {c} \left(\frac {k _ {- \parallel}}{k _ {0 \parallel}}\right) | \Phi_ {0} | ^ {2}. \tag {4.27}
$$

Equation (4.27) shows that instability sets in when$k _ { 0 \parallel } / k _ { - \parallel } > 0$ . Since $| \omega _ { 0 } | \gg | \omega _ { s } | ,$ we have $| \omega _ { - } | \simeq \omega _ { 0 }$ ,$k _ { - \parallel } = k _ { s \parallel } - k _ { 0 \parallel } \simeq k _ { 0 \parallel } .$ j j, or $k _ { s \parallel } \simeq 2 k _ { 0 \parallel } ,$ j j and meanwhile,$\omega _ { - } / k _ { - \parallel } \simeq - v _ { A } ,$ i.e., the parallel phase velocity of thelower-sideband SAW is opposite to that of the pump wave.Equation (4.27) also shows that the parametric instabilitymaximizes around $\theta _ { c } = 0 $ , i.e., $k _ { - \bot }$ aligns with $k _ { 0 \perp }$ . This¼carries a significant implication to the transport processinduced by the SAW turbulence (cf. Sec. IV.B.2). Note alsothat including damping of the SAW sideband and ISW inEq. (4.27) would lead to a threshold in $| \Phi _ { 0 } |$ .

For fusion plasmas, we have typically $T _ { e } \sim T _ { i }$ and the ISWbecomes a quasimode due to significant ion Landau damping.In this case, we need to treat ions kinetically and thecorresponding parametric decay process becomes a nonreso-nant decay via nonlinear ion Landau damping (Sagdeev andGaleev, 1969; Cohen and Dewar, 1974; Kulsrud, 1978). Sincenonlinearities enter via ion dynamics only, for the $\Omega _ { s }$ ionsound wave, we have $\delta n _ { s e } / n _ { 0 } = e \delta \phi _ { s } / T _ { \epsilon }$ e with $\delta \phi .$ s being the¼self-consistent electrostatic potential, and

$$
\delta n _ {s i} / n _ {0} = - e \chi_ {i s} (\delta \phi_ {s} + \delta \phi_ {p s}). \tag {4.28}
$$

Here $\delta \phi _ { p s }$ is given by Eq. (4.19) and

$$
\begin{array}{l} \chi_ {i s} = (1 / T _ {i}) \left\langle F _ {0 i} k _ {s \|} v _ {\|} / \left(k _ {s \|} v _ {\|} - \omega_ {s}\right) \right\rangle_ {v} \\ = (1 / T _ {i}) [ 1 + \xi_ {s} Z (\xi_ {s}) ], \tag {4.29} \\ \end{array}
$$

$\langle \cdots \rangle _ { \imath }$ v denotes $\int d \pmb { \nu } ( \cdot \cdot \cdot ) , F _ { 0 i }$ is taken to be Maxwellian, $Z ( \xi _ { s } )$h- - -i ð- - -Þis the plasma dispersion function [see, $\mathrm { e . g . }$ ð Þ, Stix (1992)],$\xi _ { s } = \omega _ { s } / | k _ { s \parallel } | v _ { t i }$ and $v _ { t i } = ( 2 T _ { i } / m _ { i } ) ^ { 1 / 2 }$ . The quasineutrality¼ j jcondition then gives

$$
\epsilon_ {s k} \delta \phi_ {s} = - T _ {e} \chi_ {i s} \delta \phi_ {p s}, \tag {4.30}
$$

where

$$
\epsilon_ {s k} = 1 + T _ {e} \chi_ {i s}. \tag {4.31}
$$

Equations (4.19) and (4.30) then yield

$$
\epsilon_ {s k} \frac {\delta \varrho_ {m s}}{\varrho_ {m 0}} = - \frac {\chi_ {i s}}{8 \pi n _ {0}} \delta \boldsymbol {B} _ {0 \perp} \cdot \delta \boldsymbol {B} _ {- \perp}. \tag {4.32}
$$

Note that for $\lvert \omega _ { s } \rvert \gg \lvert k _ { s \parallel } v _ { t i } \rvert$ Eq. (4.32) recovers the fluidj j jresult of Eq. (4.21) with $\dot { c } _ { s } ^ { 2 } = T _ { e } / m _ { i }$ .

¼Substituting Eq. (4.32) into Eq. (4.24), with $\Phi _ { 0 } \equiv e \delta \phi _ { 0 } / T _ { e } ,$and proceeding as in the previous one-fluid analysis, onereadily derives the following parametric decay dispersionrelation:

$$
\epsilon_ {s k} \epsilon_ {A -} = - \frac {1}{2} T _ {e} \chi_ {i s} k _ {0 \perp} ^ {2} \rho_ {s} ^ {2} \cos^ {2} \theta_ {c} \left(\frac {k _ {- \parallel}}{k _ {0 \parallel}}\right) | \Phi_ {0} | ^ {2}. \tag {4.33}
$$

While $\Omega _ { s }$ is a quasimode since $\vert \mathrm { I m } \epsilon _ { s k } \vert \sim O ( 1 )$ , Ω− remains anormal mode. Thus, let $\omega _ { - } = \omega _ { - r } + i \gamma$ and $\omega _ { - r } =$$\omega _ { s r } - \omega _ { 0 } = | k _ { - \parallel } | v _ { A } ;$ ¼ þ ¼ the imaginary part of Eq. (4.33) then¼ jyields, noting $T _ { e } \chi _ { i s } = \epsilon _ { s k } - 1$ ,

$$
\frac {2 \gamma}{\omega_ {0}} = \frac {1}{2} k _ {0 \perp} ^ {2} \rho_ {s} ^ {2} \cos^ {2} \theta_ {c} \left(\frac {k _ {- \parallel}}{k _ {0 \parallel}}\right) \frac {T _ {e} \mathbb {I m} \chi_ {i s}}{\left| \epsilon_ {s k} \right| ^ {2}} | \Phi_ {0} | ^ {2}, \tag {4.34}
$$

where, from Eq. (4.29),

$$
\begin{array}{l} \mathbb {I} \mathrm{m} \chi_ {i s} = (1 / T _ {i}) \mathbb {I} \mathrm{m} [ \xi_ {s} Z (\xi_ {s}) ] \\ \simeq (\pi / T _ {i}) \omega_ {s r} \langle F _ {0 i} \delta (k _ {s \parallel} v _ {\parallel} - \omega_ {s r}) \rangle_ {v}. \tag {4.35} \\ \end{array}
$$

Thus, the nonresonant decay maximizes around $| \omega _ { s r } | =$$| \omega _ { 0 } + \omega _ { - r } | \approx | k _ { s \parallel } v _ { t i } | = | k _ { 0 \parallel } + k _ { - \parallel } | v _ { t i }$ . Since $| \omega _ { 0 } | \simeq | \omega _ { - r } | \gg$$| k _ { \parallel } v _ { t i } | _ { 0 , - } ,$ j j j ¼ j þ j maximal interaction requires $k _ { 0 \parallel } k _ { - \parallel } > 0$ j, i.e.,$k _ { - \parallel } \simeq k _ { 0 \parallel } , k _ { s \parallel } \simeq 2 k _ { 0 \parallel }$ , and $\omega _ { - } / k _ { - \parallel } \simeq - v _ { A } ,$ similar to resonantdecay. Furthermore, from Eqs. (4.34) and (4.35), the decayinstability $( \gamma > 0 )$ occurs when $\omega _ { s r } > 0 .$ , i.e., $| \omega _ { - r } | =$$| \omega _ { s r } - \omega _ { 0 } | < \omega _ { 0 } ;$ Þ j j ¼; that is, the parametrically excited lower-j jsideband SAW has a real frequency lower than $\omega _ { 0 } ,$$\left| \omega _ { - r } \right| \simeq \omega _ { 0 } - 2 k _ { 0 \parallel } v _ { t i } ,$ and a parallel phase velocity oppositej jto that of the pump wave. Again, including finite damping ofthe SAW sideband and ISW would lead to a threshold in $| \Phi _ { 0 } |$ .

j jWe note that the current analysis has assumed (Chen andZonca, 2011, 2013)

$$
\left| k _ {\perp} \rho_ {s} \right| _ {0, -} ^ {2} <   \left| \omega_ {0} / \Omega_ {i} \right| \ll 1. \tag {4.36}
$$

Equation (4.36) is the same condition derived in Sec. II.C,discussing the transition between nonlinear (MHD) dynamicsdominated by the polarization response to a regime wheredominant nonlinear (gyrokinetic) interactions are due to thepressure stress tensor (cf. the introduction to Sec. IV) andMaxwell stress. Thus, for SAWs with $| k _ { \perp } \rho _ { s } | > | \omega _ { 0 } / \Omega _ { i } | ^ { 1 / 2 }$ ∼$\mathcal { O } ( 1 0 ^ { - 1 } )$ j j j jtypically we need to employ the nonlinear gyroki-ð Þnetic equation (2.23), and the parametric decay processes aresignificantly altered both quantitatively and qualitatively(cf. Sec. IV.B.2).

# 2. Parametric decays of kinetic Alfven waves ´

We now consider three-wave interactions among $\Omega _ { 0 } , \Omega _ { s }$ ,and Ω− with $\beta \ll 1$ as in Sec. IV.B.1, but $| k _ { \perp } \rho _ { i } |$ formally of$\mathcal { O } ( 1 )$ j j. Here we sketch only the derivations and refer to Chenð Þand Zonca (2011) for details. Following Frieman and Chen(1982), we can adopt the nonlinear gyrokinetic theoreticalframework of Sec. II.D. Thus, assuming that both electronsand ions have $\bar { F } _ { 0 } = F _ { M } \equiv n _ { 0 } F _ { 0 }$ , with $F _ { 0 }$ taken to be¼Maxwellian, Eq. (2.21) yields

$$
\delta f = - (e / T) F _ {M} \delta \phi + \exp (- \boldsymbol {\rho} \cdot \nabla) \delta g, \tag {4.37}
$$

while Eq. (2.23) for δg becomes

$$
(\partial_ {t} + v _ {\parallel} \boldsymbol {b} \cdot \nabla + \langle \delta \boldsymbol {u} _ {E g} \rangle \cdot \nabla) \delta g = (e / T) F _ {M} \partial_ {t} \langle \delta L _ {g} \rangle . \tag {4.38}
$$

Here we introduced the notation $\langle \delta { \pmb u } _ { E q } \rangle = ( c / B _ { 0 } ) { \pmb b } \times { \pmb \nabla } \langle \delta L _ { g } \rangle$ .h i ¼ ð Þ h iIn terms of Fourier modes, Eq. (4.38) can be expressed as

$$
i (k _ {\parallel} v _ {\parallel} - \omega_ {k}) \delta g _ {k} - (c / B _ {0}) \Lambda_ {k ^ {\prime}} ^ {k ^ {\prime \prime}} [ \langle \delta L _ {g} \rangle_ {k ^ {\prime}} \delta g _ {k ^ {\prime \prime}} - \langle \delta L _ {g} \rangle_ {k ^ {\prime \prime}} \delta g _ {k ^ {\prime}} ]
$$

$$
= - i \omega_ {k} (e / T) F _ {M} \langle \delta L _ {g} \rangle_ {k}, \tag {4.39}
$$

where $\Lambda _ { k ^ { \prime } } ^ { k ^ { \prime \prime } } \equiv b \cdot ( k _ { \perp } ^ { \prime } \times k _ { \perp } ^ { \prime \prime } )$ . Meanwhile, the quasineutralityð Þcondition, Eq. (2.28), becomes

$$
(1 + T _ {i} / T _ {e}) \delta \phi_ {k} = (T _ {i} / n _ {0} e) \langle J _ {k} \delta g _ {k i} - \delta g _ {k e} \rangle_ {\nu}, \tag {4.40}
$$

where e stands for the (positive) electron charge, and thevorticity equation (2.26) can be written as

$$
\begin{array}{l} i k _ {\parallel} \delta j _ {\parallel k} - i \frac {c ^ {2}}{4 \pi} \frac {\omega_ {k} k _ {\perp} ^ {2}}{v _ {A} ^ {2} b _ {k}} (1 - \Gamma_ {k}) \delta \phi_ {k} \\ = - \Lambda_ {k ^ {\prime}} ^ {k ^ {\prime \prime}} \left(\delta A _ {\parallel k ^ {\prime}} \frac {\delta j _ {\parallel k ^ {\prime \prime}}}{B _ {0}} - \delta A _ {\parallel k ^ {\prime \prime}} \frac {\delta j _ {\parallel k ^ {\prime}}}{B _ {0}}\right) \\ + \frac {e c}{B _ {0}} \Lambda_ {k ^ {\prime}} ^ {k ^ {\prime \prime}} \left\langle \left[ \left(J _ {k} J _ {k ^ {\prime}} - J _ {k ^ {\prime \prime}}\right) \delta L _ {k ^ {\prime}} \delta g _ {k ^ {\prime \prime} i} \right. \right. \\ \left. - \left(J _ {k} J _ {k ^ {\prime \prime}} - J _ {k ^ {\prime}}\right) \delta L _ {k ^ {\prime \prime}} \delta g _ {k ^ {\prime} i} \right] \rangle_ {\nu}, \tag {4.41} \\ \end{array}
$$

with $\delta j _ { \parallel \boldsymbol { k } } = ( c / 4 \pi ) k _ { \perp } ^ { 2 } \delta A _ { \parallel \boldsymbol { k } }$ . Here $\langle \delta L _ { g } \rangle _ { k } { = } J _ { k } ( \delta \phi { - } v _ { \parallel } \delta A _ { \parallel } / c ) _ { k } { \equiv }$$J _ { k } \delta L _ { k } , J _ { k } = J _ { 0 } ( k _ { \perp } \rho )$ , and $\pmb { k } = \pmb { k } ^ { \prime } + \pmb { k } ^ { \prime \prime }$ ð. Furthermore, $b _ { k } =$$k _ { \perp } ^ { 2 } \rho _ { i } ^ { 2 } = k _ { \perp } ^ { 2 } ( T _ { i } / m _ { i } ) / \Omega _ { i } ^ { 2 } , \Gamma _ { k } = \langle J _ { k } ^ { 2 } F _ { 0 i } \rangle _ { \nu } = I _ { 0 } ( b _ { k } ) \exp ( - b _ { k } ) , I _ { 0 }$¼ ð Þ ¼ his the modified Bessel function, and $| k _ { \perp } \rho _ { e } | \ll 1$ Þ ð Þwas assumed.j jOn the right-hand side of Eq. (4.41) the first term represents theusual Maxwell stress, whereas the second term reduces to thewell-known Reynolds stress for k $\perp \rho _ { i } \ll 1$ . Noting the ordering$\lvert k _ { \parallel } v _ { t e } \rvert \gg \lvert \omega _ { k } \rvert \gg \lvert k _ { \parallel } v _ { t i } \rvert .$ , with $v _ { t e }$ and $v _ { t i }$ denoting electron andj j j j j jion thermal velocities, and defining $\delta \psi _ { k } = ( \omega \delta A _ { \parallel } / c k _ { \parallel } ) _ { k }$ from¼ ð ÞEq. (2.31), we can readily recover the following linear KAWresults (Hasegawa and Chen, 1975, 1976):

$$
\delta \psi_ {k} \simeq [ 1 + \tau (1 - \Gamma_ {k}) ] \delta \phi_ {k} \equiv \sigma_ {k} \delta \phi_ {k}, \tag {4.42}
$$

where $\begin{array} { r } { \tau = T _ { e } / T _ { i } , } \end{array}$ and the KAW linear dispersion relation¼(cf. Sec. III.A)

$$
\omega^ {2} / (k _ {\parallel} ^ {2} v _ {A} ^ {2}) \simeq \sigma_ {k} b _ {k} / (1 - \Gamma_ {k}). \tag {4.43}
$$

As to the excitation of ISW, $\Omega _ { s } .$ , by the two $\mathrm { K A W s } , \Omega _ { 0 }$ and$\Omega _ { - } ,$ we note that due to the frequency ordering discussed inSec. IV.B.1 Ω is predominantly an electrostatic mode.Equation (4.39) can then be used to calculate linear andnonlinear responses of $\delta g _ { s }$ for both electrons and ions.Substituting these results into the quasineutrality condi-tion (4.40), we then obtain

$$
\epsilon_ {s K} \delta \phi_ {s} = - i (c / B _ {0} \omega_ {-}) \Lambda_ {0} ^ {s} \beta_ {1} \delta \phi_ {-} \delta \phi_ {0}, \tag {4.44}
$$

where

$$
\epsilon_ {s K} = 1 + \tau + \tau \Gamma_ {s} \xi_ {s} Z (\xi_ {s}), \tag {4.45}
$$

$$
\beta_ {1} = \tau F _ {1} [ 1 + \xi_ {s} Z (\xi_ {s}) ] + \sigma_ {-} \sigma_ {0}, \tag {4.46}
$$

$\epsilon _ { s K }$ is the short-wavelength extension of $\epsilon _ { s k }$ introduced inEq. (4.31), $F _ { 1 } = \langle J _ { s } J _ { 0 } J _ { - } F _ { 0 i } \rangle _ { \nu } , J _ { s } , J _ { 0 } , J _ { - }$ stand for $J _ { 0 } ( k _ { \perp } \rho )$computed at $k _ { \perp s } , k _ { \perp 0 } , k _ { \perp - } ,$ respectively, and we applied thecorresponding linear KAW wave properties, noting that $\Omega _ { 0 }$and $\Omega _ { - }$ are normal modes.

Since $\Omega _ { s }$ could be a heavily damped quasimode(cf. Sec. IV.B.1), we need to include both linear and nonlinearresponses of $\delta g _ { s }$ in its coupling to Ω− via $\Omega _ { 0 } .$ . The corre-sponding quasineutrality condition (4.40) then becomes

$$
\delta \psi_ {-} = [ \sigma_ {-} + \sigma_ {-} ^ {(2)} ] \delta \phi_ {-} + D _ {1} \delta \phi_ {s} \delta \phi_ {0} ^ {*}, \tag {4.47}
$$

where $\sigma _ { - }$ is defined in Eq. (4.42),

$$
\sigma_ {-} ^ {(2)} = \left(\frac {c}{B _ {0} \omega_ {-}} \Lambda_ {0} ^ {s}\right) ^ {2} \left[ \tau \left[ 1 + \xi_ {s} Z \left(\xi_ {s}\right) \right] \left\langle J _ {0} ^ {2} J _ {-} ^ {2} \right\rangle_ {i} - \frac {k _ {\parallel 0}}{k _ {\parallel -}} \sigma_ {0} ^ {2} \sigma_ {-} \right] | \delta \phi_ {0} | ^ {2} \tag {4.48}
$$

and

$$
D _ {1} = - i (c / B _ {0} \omega_ {-}) \Lambda_ {0} ^ {s} \tau [ 1 + \xi_ {s} Z (\xi_ {s}) ] F _ {1}. \tag {4.49}
$$

Proceeding in the same way, we may compute Eq. (4.41) forthe KAW sideband. In this case, the Maxwell stress does notcontribute to the nonlinear dynamics for $\Omega _ { s }$ is a predominantlyelectrostatic mode. Thus, the parametric decay is mediated bythe generalized Reynolds’ stress in Eq. (4.41). Applying theresults of $\delta g _ { s }$ derived earlier, we can obtain

$$
\begin{array}{l} k _ {\perp -} ^ {2} [ (1 - \Gamma_ {-} + \alpha_ {-} ^ {(2)}) b _ {-} ^ {- 1} \delta \phi_ {-} - (k _ {\parallel} ^ {2} v _ {A} ^ {2} / \omega^ {2}) _ {-} \delta \psi_ {-} ] \\ = (D _ {2} / \rho_ {s} ^ {2}) \delta \phi_ {s} \delta \phi_ {0} ^ {*}, \tag {4.50} \\ \end{array}
$$

where $\rho _ { s } ^ { 2 } = \tau \rho _ { i } ^ { 2 }$ and $\alpha _ { - } ^ { ( 2 ) }$ and $D _ { 2 }$ are due to the nonlinear ionresponse

$$
\alpha_ {-} ^ {(2)} = (c / B _ {0} \omega_ {-}) ^ {2} \Lambda_ {0} ^ {s 2} [ 1 + \xi_ {s} Z (\xi_ {s}) ] [ \langle J _ {0} ^ {2} J _ {-} ^ {2} F _ {0 i} \rangle_ {\nu} - F _ {1} ] | \delta \phi_ {0} | ^ {2}, \tag {4.51}
$$

$$
D _ {2} = i (c / B _ {0} \omega_ {-}) \Lambda_ {0} ^ {s} \tau \{[ 1 + \xi_ {s} Z (\xi_ {s}) ] F _ {1} - \xi_ {s} Z (\xi_ {s}) \Gamma_ {s} - \Gamma_ {0} \}. \tag {4.52}
$$

Combining Eqs. (4.47) and (4.50), we then obtain thefollowing equation for the Ω− KAW modified by the nonlinearcoupling between $\Omega _ { s }$ and $\Omega _ { 0 }$ modes:

$$
b _ {s -} (\epsilon_ {A K -} + \epsilon_ {A K -} ^ {(2)}) \delta \phi_ {-} = i (c / B _ {0} \omega_ {-}) \Lambda_ {0} ^ {s} \beta_ {2} \delta \phi_ {s} \delta \phi_ {0} ^ {*}, \tag {4.53}
$$

where $b _ { s - } = \tau b _ { - }$ ,

$$
\epsilon_ {A K -} = \left[ (1 - \Gamma_ {-}) / b _ {-} - (k _ {\parallel} ^ {2} v _ {A} ^ {2} / \omega^ {2}) _ {-} \sigma_ {-} \right] \tag {4.54}
$$

is the short-wavelength extension of Eq. (4.25),

$$
\epsilon_ {A K -} ^ {(2)} = [ \alpha_ {-} ^ {(2)} / b _ {-} - (k _ {\parallel} ^ {2} v _ {A} ^ {2} / \omega^ {2}) _ {-} \sigma_ {-} ^ {(2)} ], \tag {4.55}
$$

and

$$
\begin{array}{l} \beta_ {2} = \left(\frac {F _ {1}}{\Gamma_ {s}}\right) \left(\epsilon_ {s K} - \sigma_ {s}\right) \left[ 1 - \left(\frac {k _ {\parallel} ^ {2} v _ {A} ^ {2}}{\omega^ {2}}\right) _ {-} b _ {s -} \right] - \epsilon_ {s K} + \sigma_ {0} \\ = \left[ \left(\epsilon_ {s K} - \sigma_ {s}\right) F _ {1} / \Gamma_ {s} + \sigma_ {-} \left(\sigma_ {0} - \sigma_ {s}\right) \right] / \sigma_ {-} \\ = \beta_ {1} / \sigma_ {-} - \epsilon_ {s K}. \tag {4.56} \\ \end{array}
$$

Combining Eqs. (4.44) and (4.53), the resultant parametricinstability dispersion relation becomes

$$
\epsilon_ {s K} (\epsilon_ {A K -} + \Delta_ {A -} ^ {(2)} + \chi_ {A -} ^ {(2)}) = C _ {k} | \Phi_ {0} | ^ {2}, \tag {4.57}
$$

where $\Phi _ { 0 } = e \delta \phi _ { 0 } / T _ { e } , C _ { k } = ( \lambda H ) ^ { 2 }$ ,

$$
\begin{array}{l} \Delta_ {A -} ^ {(2)} = \left[ \left(\sigma_ {s} / \Gamma_ {s}\right) \left(F _ {1} ^ {2} / \Gamma_ {s} - G\right) + \left(\sigma_ {-} - 2 F _ {1} / \Gamma_ {s} - \sigma_ {0} k _ {\| 0} / k _ {\| _ {-}}\right) \sigma_ {0} \sigma_ {-} \right. \\ \left. + \sigma_ {0} ^ {2} \sigma_ {-} ^ {2} k _ {\| 0} / k _ {\| -} \right] \lambda^ {2} \left| \Phi_ {0} \right| ^ {2}, \tag {4.58} \\ \end{array}
$$

$$
\chi_ {A -} ^ {(2)} = \epsilon_ {s K} (\lambda^ {2} / \Gamma_ {s}) G | \Phi_ {0} | ^ {2}, \tag {4.59}
$$

$$
\lambda^ {2} = (\Omega_ {i} / \omega_ {0}) ^ {2} \rho_ {s} ^ {4} \Lambda_ {0} ^ {s 2} / (\sigma_ {-} b _ {s -}), \tag {4.60}
$$

$$
G = \left\langle J _ {0} ^ {2} J _ {-} ^ {2} F _ {0 i} \right\rangle_ {\nu} - F _ {1} ^ {2} / \Gamma_ {s}, \tag {4.61}
$$

and

$$
H = (\sigma_ {0} \sigma_ {-} - F _ {1} \sigma_ {s} / \Gamma_ {s}). \tag {4.62}
$$

Note also that, in Eq. (4.61), $G \geq 0$ from Schwartz inequality.On the left-hand side of Eq. (4.57), the ${ \Delta } _ { A - } ^ { ( 2 ) }$ termdescribes the nonlinear frequency shift only, while the con-tribution $\chi _ { A - } ^ { ( 2 ) }$ accounts for processes involving resonant wave-particle interactions due to low-frequency nonlinear thermalion response to $\Omega _ { 0 }$ and Ω− KAW modes. Therefore, thisprocess involves spectral transfer of fluctuation energy towardthe low-frequency region and is generally referred to as

nonlinear ion Compton scattering (Sagdeev and Galeev,1969). Meanwhile, the nonresonant scatterings of $\Omega _ { 0 }$ offthe fluctuations due to the $\Omega _ { s }$ mode are described by the right-hand side, which thus accounts for shielded-ion scatterings.Ignoring nonlinear frequency shift and keeping terms relevantto the stability analysis, the resultant parametric dispersionrelation becomes

$$
\epsilon_ {s K} (\epsilon_ {A K -} + \chi_ {A -} ^ {(2)}) = C _ {k} | \Phi_ {0} | ^ {2}. \tag {4.63}
$$

The term χ ð2ÞA− $\chi _ { A - } ^ { ( 2 ) }$ in Eq. (4.63) is absent in the previous drift-kinetic analysis (Hasegawa and Chen, 1975, 1976). This canbe understood, since $| G | \sim \mathcal { O } ( k _ { \perp } ^ { 4 } \rho _ { i } ^ { 4 } )$ for $\left| k _ { \perp } \rho _ { i } \right| \ll 1$ and thej j ð Þ jdrift-kinetic analysis formally keeps only $\mathcal { O } ( k _ { \perp } ^ { 2 } \rho _ { i } ^ { 2 } )$ terms.Meanwhile, for ${ \left| k _ { \perp } \rho _ { i } \right| } \ll 1 , ~ H \simeq \tau ( b _ { 0 } + b _ { - } + \tau \bar { b } _ { 0 } \dot { b } _ { - } - b _ { s } )$ ,j j ð þand the drift-kinetic results are recovered.

For $T _ { e } \gtrsim 5 T _ { i } .$ , both $\Omega _ { s }$ and Ω are weakly damped normalmodes, and Eq. (4.63) yields the following resonant-decaydispersion relation:

$$
(\gamma + \gamma_ {d A -}) (\gamma + \gamma_ {d s}) = (\lambda H | \Phi_ {0} |) ^ {2} \left[ - \frac {\partial \epsilon_ {s K r}}{\partial \omega_ {s r}} \frac {\partial \epsilon_ {A K - r}}{\partial \omega_ {A - r}} \right] ^ {- 1}, \tag {4.64}
$$

where $\gamma$ is the parametric growth rate, $\gamma _ { d A } .$ − and $\gamma _ { d s }$ are,respectively, the linear damping rates of the KAW sidebandand ISW, and $\omega _ { A - r }$ and $\omega _ { s r }$ are the corresponding normalmode frequencies, i.e., $\epsilon _ { A K - r } ( \omega _ { A - r } ) = 0$ and $\epsilon _ { s K r } ( \omega _ { s r } ) = 0 .$$- \partial \epsilon _ { A K - r } / \partial \omega _ { A - r } \simeq 2 ( 1 - \Gamma _ { - } ) / ( \omega _ { 0 r } b _ { - } )$ and $\partial \epsilon _ { s K r } / \partial \omega _ { s r } \simeq$$2 \sigma _ { s } / \omega _ { s r } .$ ð Þ ð Þ. Note that, similar to the Sec. IV.B.1 analysis forSAW, KAW parametric decay instability requires $\omega _ { 0 r } \omega _ { s } > 0$ ,$\mathrm { i . e . , } - \omega _ { 0 r } < \omega _ { A - r } < 0$ , having chosen $\omega _ { 0 r } > 0$ without loss ofgenerality.

For $T _ { e } \sim T _ { i } , \Omega _ { s }$ becomes a quasimode, while $\Omega _ { - } \simeq - \Omega _ { A } \equiv$$- ( \omega _ { A } , \pmb { k } _ { A } )$ remains a KAW normal mode. The growth rate ofð Þthe parametric decay instability is then given by

$$
\begin{array}{l} \left(\gamma + \gamma_ {d A -}\right) \left(- \frac {\partial \epsilon_ {A K - r}}{\partial \omega_ {A - r}}\right) = \mathbb {I} \mathrm{m} \left[ \chi_ {A -} ^ {(2)} - \frac {C _ {k}}{\epsilon_ {s K}} | \Phi_ {0} | ^ {2} \right] \\ = \left| \lambda \Phi_ {0} \right| ^ {2} \left[ G / \Gamma_ {s} + H ^ {2} / \left| \epsilon_ {s K} \right| ^ {2} \right] \mathbb {I} \mathrm{m} \epsilon_ {s K}, \tag {4.65} \\ \end{array}
$$

where again $G \geq 0 ,$

$$
\mathbb {I} \mathrm{m} \epsilon_ {s K} = \tau \Gamma_ {s} \mathbb {I} \mathrm{m} [ \xi_ {s} Z _ {s} (\xi_ {s}) ], \tag {4.66}
$$

and $\xi _ { s } = ( \omega _ { 0 } - \omega _ { A r } ) / | k _ { \parallel 0 } - k _ { \parallel A } | v _ { t i } .$ . In Eq. (4.65), the $G$ and$H ^ { 2 }$ ¼ ð Þ j jterms correspond, respectively, to the nonlinear ionCompton and shielded-ion scatterings. Note that for$\left| k _ { \perp } \rho _ { i } \right| \sim \mathcal { O } ( 1 ) , G \sim H ^ { 2 } \sim \left| \epsilon _ { s K } \right|$ , the two scattering processesj j ð Þ j jare additive and have comparable magnitudes. Similar toprevious studies (Sagdeev and Galeev, 1969; Hasegawa andChen, 1976), Eq. (4.66) indicates that the scattering ismaximized when $k _ { \parallel 0 } k _ { \parallel A } < 0$ , i.e., the backscattered KAWdaughter wave (since $\omega _ { 0 r } \omega _ { A r } > 0 )$ , and $\gamma > 0$ requires $\xi _ { s } > 0 ,$i.e., $\omega _ { 0 } > \omega _ { A r }$ , or the parametric decay process leads tocascading in KAW frequencies. Note also that, while for$| k _ { \perp } \rho _ { i } | \ll 1 ,$ , γ increases with $| k _ { \perp } |$ , it decreases as $| k _ { \perp } \rho _ { i } | ^ { - 1 }$ for$| k _ { \perp } \rho _ { i } | \gg 1$ , and, thus, the decay processes tend to maximizej jaround $\left| k _ { \perp } \rho _ { i } \right| \sim \mathcal { O } ( 1 )$ .

j j ð ÞIt is illuminating to compare the present results with thosederived in Sec. IV.B.1. In fact, if in Eq. (4.63)

$$
C _ {k} = (\Omega_ {i} / \omega_ {0}) ^ {2} (\tau b _ {0} / \sigma_ {-}) H ^ {2} \sin^ {2} \theta_ {c} \tag {4.67}
$$

is replaced by

$$
C _ {I} = \left[ \tau b _ {0} / (\gamma_ {e} + \gamma_ {i} T _ {i} / T _ {e}) \right] \cos^ {2} \theta_ {c}, \tag {4.68}
$$

one readily recovers Eq. (4.26) in the MHD limit. For$k _ { \perp } \rho _ { i } \sim \mathcal { O } ( 1 )$ , H ∼ O 1 , and $| C _ { k } | / | C _ { I } | \sim \mathcal { O } ( \Omega _ { i } ^ { 2 } / \omega _ { 0 } ^ { 2 } ) \gg 1$ .ðIn fact, for $| k _ { \perp } \rho _ { i } | < 1 , \sigma _ { - } \simeq 1 , H \sim k _ { \perp } ^ { 2 } \rho _ { i } ^ { 2 } \tau$ ð, and $| C _ { k } | / | C _ { I } | \sim$$( \Omega _ { i } / \omega _ { 0 } ) ^ { 2 } ( k _ { \perp } \rho _ { i } ) ^ { 4 } ,$ j j j j j, that is, consistent with the general discus-ð Þ ð Þsion of Sec. II.C, the kinetic process dominates for $k _ { \perp } ^ { 2 } \rho _ { i } ^ { 2 } >$$\left. \omega _ { 0 } / \Omega _ { i } \right. \sim 1 0 ^ { - 2 }$ typically. Thus, while the ideal MHD theoryj jholds for $k _ { \perp } ^ { 2 } \rho _ { i } ^ { 2 } \ll 1$ 1 in the linear physics description, it breaksdown much earlier in nonlinear physics applications.Furthermore, $C _ { k }$ and $C _ { I }$ peak, respectively, at $\theta _ { c } = \pi / 2$and $\theta _ { c } = 0$ ¼. Thus, while the ideal MHD results predict¼KAWs are excited with $k _ { - \bot }$ parallel to the pump $k _ { 0 \perp }$ , thekinetic excitation process shows that $k _ { - \bot }$ is predominantlyperpendicular to $k _ { 0 \perp }$ . This difference has significant qualita-tive implications to plasma transport induced by KAWs. Morespecifically, let the pump KAW be excited via resonant modeconversion and thus $\pmb { k } _ { 0 \perp } \simeq k _ { 0 r } \pmb { \nabla } r$ . Ideal MHD theory wouldpredict the KAW spectrum peaks along $k _ { r }$ with little $k _ { \theta }$components in the $\pmb { b } \times \pmb { \nabla } r$ direction and, hence, little radialtransport. On the other hand, the kinetic theory predicts theKAW spectrum with significant $k _ { \theta }$ components and, hence,significant radial plasma transport. These findings thus ques-tion the applicability of MHD based theories for realisticcomparisons with experimental measurements and observa-tions of Alfvenic fluctuation spectra and related transport even ´more severely than those stemming from accurate linearphysics descriptions.

# 3. Nonlinear excitation of convective cellsby kinetic Alfven waves´

Zonal structures, such as zonal flows, are known to playcrucial roles in dynamically regulating plasma transport intokamak plasmas. The analogs in uniform plasma are theconvective cells, which have been extensively studied in the1970s (Taylor and McNamara, 1971; Okuda and Dawson,1973; Chu, Chu, and Ohkawa, 1978; Lin, Dawson, andOkuda, 1978) in the context of cross-field transport (Shuklaet al., 1984), especially with regard to potential applications tospace plasmas. In particular, it is worthwhile mentioning theextensive studies of convective cells excitation by KAW in thecontext of the generation of turbulence flows in the upperionosphere (Sagdeev, Shapiro, and Shevchenko, 1978).

As can be anticipated from previous discussions on theAlfvenic state, since SAWs participating in the ZS nonlinear ´generation are copropagating along $B _ { 0 } ,$ , nontrivial finite non-linear couplings have long been known to rely on deviationsfrom the ideal MHD approximations. Nonetheless, previoustheoretical analyses often rely on two limiting assumptions:(i) neglecting FLR corrections to the Reynolds stress, and(ii) decoupling between the electrostatic (ESCC, described by$\delta \phi _ { ; }$ z only) and the magnetostatic (MSCC, described by $\delta A _ { \parallel z }$only) convective cells. Both assumptions, as will be shown,could lead to erroneous conclusions on the spontaneousexcitation of convective cells by $\mathrm { K A W } . ^ { 1 5 }$ The details of theanalysis are complicated and, in the following, we simplydemonstrate that one needs to employ the nonlinear gyroki-netic equation in order to properly account for the finitenonideal effects.

Let $\Omega _ { 0 } = ( \omega _ { 0 } , \pmb { k } _ { 0 } )$ be the pump KAW, $\Omega _ { z } = ( \omega _ { z } , \pmb { k } _ { z } )$ be the¼ ðzonal mode, and $\Omega _ { + } = ( \omega _ { + } , k _ { + } )$ and $\Omega _ { - } = ( \omega _ { - } , k _ { - } )$ Þ be theþ ¼ ð þ þÞ ¼ ð Þupper- and lower-sideband KAWs, respectively. Here we notethat $| \omega _ { z } | \simeq 0 , \boldsymbol { k } _ { z } \cdot \boldsymbol { b } = 0$ , and $\omega _ { \pm } = \omega _ { z } \pm \omega _ { 0 } , k _ { \pm } = k _ { z } \pm k _ { 0 } .$j jWe also assume $k _ { z } \bot k _ { 0 \bot }$  ¼   ¼ , which maximizes the nonlinearcoupling. Let us first consider how the zonal mode isgenerated by KAWs. The vorticity equation (4.10) for the$\Omega _ { z }$ mode is given by $\begin{array} { r } { \nabla _ { \perp } \cdot \delta \pmb { j } _ { z \perp } = 0 , } \end{array}$ or

$$
- i \omega_ {z} \frac {c ^ {2}}{B _ {0} ^ {2}} \varrho_ {m 0} k _ {z} ^ {2} \delta \phi_ {z} = - \left\langle \nabla_ {\perp} \cdot \delta \mathbf {j} _ {\perp} ^ {(2)} \right\rangle_ {z}, \tag {4.69}
$$

where in terms of Fourier modes $\delta \phi _ { k }$ and $\delta \psi _ { k } \equiv$$( k _ { \parallel } c / \omega _ { k } ) \delta A _ { \parallel k }$ Eq. (4.15) becomes (Chen and Zonca, 2013)

$$
\begin{array}{l} \langle \nabla \cdot \delta \boldsymbol {j} _ {\perp} ^ {(2)} \rangle_ {z} = - \frac {1}{2} \left(\frac {c}{B _ {0}}\right) ^ {3} \varrho_ {m 0} \sum_ {\boldsymbol {k} ^ {\prime} + \boldsymbol {k} ^ {\prime \prime} = \boldsymbol {k} _ {z}} \Lambda_ {\boldsymbol {k} ^ {\prime}} ^ {k ^ {\prime \prime}} (k _ {\perp} ^ {\prime \prime 2} - k _ {\perp} ^ {\prime 2}) \\ \times \left[ G _ {k ^ {\prime}} G _ {k ^ {\prime \prime}} \delta \phi_ {k ^ {\prime}} \delta \phi_ {k ^ {\prime \prime}} - \left(\frac {k _ {\parallel} ^ {\prime} v _ {A}}{\omega_ {k ^ {\prime}}}\right) \left(\frac {k _ {\parallel} ^ {\prime \prime} v _ {A}}{\omega_ {k ^ {\prime \prime}}}\right) \delta \psi_ {k ^ {\prime}} \delta \psi_ {k ^ {\prime \prime}} \right], \tag {4.70} \\ \end{array}
$$

$\Lambda _ { k ^ { \prime } } ^ { k ^ { \prime \prime } } = ( k _ { \perp } ^ { \prime } \times k _ { \perp } ^ { \prime \prime } )$ · b was defined in Sec. IV.B.2 and in the¼ ð ÞReynolds stress, Eq. (4.7), we have

$$
\delta \boldsymbol {u} _ {\perp k} = i \frac {c}{B _ {0}} (\boldsymbol {b} \times \boldsymbol {k} _ {\perp}) G _ {k} \delta \phi_ {k}, \tag {4.71}
$$

with $G _ { k }$ accounting for the ion FLR effects. In the small $b _ { k }$limit, $G _ { k ^ { \prime } } G _ { k ^ { \prime \prime } } \simeq 1 - ( 3 / 4 ) ( b _ { k ^ { \prime } } + b _ { k ^ { \prime \prime } } )$ , having used theð Þð þ Þnotations of Sec. IV.B.2. Equation (4.70) provides thefollowing illuminating perspectives in the long-wavelength$( | k _ { \perp } \rho _ { i } | , | k _ { \perp } \rho _ { s } |  0 ^ { + } )$ limit. First, we have $G _ { k } \to 1$ , and$\delta E _ { \parallel { k } } \to 0$ j Þfor KAW, such that $\delta \phi _ { k } = \delta \psi _ { k }$ . Meanwhile,$| \omega _ { k } |  | k _ { \parallel } v _ { A } |$ ¼. The same limiting behaviors apply for KAWpump and sideband modes. Now with $k _ { \parallel } ^ { \prime \prime } = k _ { z \parallel } - k _ { \parallel } ^ { \prime } , k _ { z \parallel } = 0$ ,$\omega _ { k ^ { \prime \prime } } = \omega _ { z } - \omega _ { k ^ { \prime } }$ , and $| \omega _ { z } | \ll | \omega _ { k } |$ , we have $k _ { \parallel } ^ { \prime \prime } = - k _ { \parallel } ^ { \prime }$ and$\omega _ { k ^ { \prime \prime } } \simeq - \omega _ { k ^ { \prime } }$ , and thus, $\langle \boldsymbol { \nabla } \cdot \delta \boldsymbol { j } _ { \perp } ^ { ( 2 ) } \rangle _ { z } \to 0$ in this limit. This, inh ifact, can be expected since, in the $\left| k _ { \perp } \rho _ { i } \right| \to 0$ limit, k0 and $k ^ { \prime \prime }$j jmodes reduce to copropagating ideal MHD SAWs, which donot interact nonlinearly.

It is, therefore, clear that in order to nonlinearly generate$\delta \phi _ { z }$ in uniform plasmas, one needs to introduce finite $| k _ { \perp } \rho _ { i } |$effects, which, in turn, induce finite $\langle \nabla \cdot \delta j _ { \perp } \rangle _ { \perp }$ j jz by modifyingh ithe various terms mentioned previously. To properly take intoaccount FLR corrections to the Reynolds stress, one needs toemploy the nonlinear gyrokinetic equation. Noting that, forthe KAWs, we have $v _ { e } \gg | \omega _ { k } / k _ { \parallel } | \gg v _ { i }$ and $\left| \delta \psi _ { k } \right| \sim \left| \delta \phi _ { k } \right|$ ,jEq. (4.41) for the scalar potential $\delta \phi _ { z }$ j j j jthen becomes, in the$b _ { k } \ll 1$ limit,

$$
\begin{array}{l} - i \omega_ {z} b _ {z} \delta \phi_ {z} = \frac {c}{2 B _ {0}} \rho_ {i} ^ {2} \sum_ {\boldsymbol {k} ^ {\prime} + \boldsymbol {k} ^ {\prime \prime} = \boldsymbol {k} _ {z}} \Lambda_ {k ^ {\prime}} ^ {k ^ {\prime \prime}} (k _ {\perp} ^ {\prime \prime 2} - k _ {\perp} ^ {\prime 2}) \\ \times \left\{\delta \phi_ {k ^ {\prime}} \delta \phi_ {k ^ {\prime \prime}} \left[ 1 - \frac {3}{4} (b _ {k ^ {\prime}} + b _ {k ^ {\prime \prime}}) \right] \right. \\ \left. - \left(\frac {k _ {\parallel} ^ {\prime} v _ {A}}{\omega_ {k ^ {\prime}}}\right) \left(\frac {k _ {\parallel} ^ {\prime \prime} v _ {A}}{\omega_ {k ^ {\prime \prime}}}\right) \delta \psi_ {k ^ {\prime}} \delta \psi_ {k ^ {\prime \prime}} \right\}, \tag {4.72} \\ \end{array}
$$

where the $b _ { k }$ terms inside the angle bracket may be regardedas the ion FLR corrections to the Reynolds stress. Meanwhile,the equation governing the vector potential $\delta A _ { z \parallel }$ can bederived from Eq. (2.30) and is given by

$$
\delta A _ {z \parallel} = (i / 2) \sum_ {\boldsymbol {k} ^ {\prime} + \boldsymbol {k} ^ {\prime \prime} = \boldsymbol {k} _ {z}} \Lambda_ {k ^ {\prime}} ^ {k ^ {\prime \prime}} (\delta A _ {k ^ {\prime} \parallel} \delta A _ {k ^ {\prime \prime} \parallel} / k _ {\parallel} ^ {\prime} B _ {0}). \tag {4.73}
$$

For the KAW sidebands $\Omega _ { + }$ and $\Omega _ { - }$ we have, fromEq. (4.40), noting $| \omega _ { k } / k _ { \parallel } | \ll v _ { e }$ þand again $b _ { k } \ll 1$ ,

$$
\begin{array}{l} (1 + \tau b _ {k}) \delta \phi_ {k} - \delta \psi_ {k} = - i (c / B _ {0}) \Lambda_ {k _ {z}} ^ {k ^ {\prime \prime}} (\delta \phi_ {k ^ {\prime \prime}} / \omega_ {k ^ {\prime \prime}}) \\ \times (1 + \tau b _ {0}) (\delta \phi_ {z} - \delta \psi_ {z}), \tag {4.74} \\ \end{array}
$$

where $k = k _ { \pm } , k ^ { \prime \prime } = \pm k _ { 0 } , k = k ^ { \prime \prime } + k _ { z }$ , and $\delta \psi _ { z } \equiv \omega _ { 0 } \delta A _ { z \parallel } / c k _ { 0 \parallel }$ .¼  ¼  ¼ þFurthermore, Eq. (4.41) can be shown to become

$$
\begin{array}{l} k _ {\perp} ^ {2} \left[ \left(1 - 3 b _ {k} / 4\right) \delta \phi_ {k} - \left(k _ {\parallel} ^ {2} v _ {A} ^ {2} / \omega_ {k} ^ {2}\right) \delta \psi_ {k} \right] \\ = i (c / B _ {0}) \Lambda_ {k _ {z}} ^ {k ^ {\prime \prime}} \left(k _ {\perp} ^ {\prime \prime 2} - k _ {z} ^ {2}\right) \left(\delta \phi_ {k ^ {\prime \prime}} / \omega_ {k}\right) \\ \times \left[ (1 - 3 b _ {0} / 4) (\delta \phi_ {z} - \delta \psi_ {z}) - (3 / 4) b _ {z} \delta \phi_ {z} \right]. \tag {4.75} \\ \end{array}
$$

Equations (4.72)–(4.75) are the desired set of equations for$\Omega _ { + } , \Omega _ { - }$ , and $\Omega _ { z }$ coupled via $\Omega _ { 0 }$ .

þTo analyze the modulational stability properties of $\Omega _ { z }$ , wefirst note that $\Omega _ { 0 }$ is a normal KAW mode and thus $\epsilon _ { A K 0 } = 0$ ,where, consistent with Eq. (4.54),

$$
\epsilon_ {A K k} = 1 - (3 / 4) b _ {k} - (k _ {\parallel} ^ {2} v _ {A} ^ {2} / \omega_ {k} ^ {2}) (1 + \tau b _ {k}) \tag {4.76}
$$

is the KAW linear dielectric constant in the $b _ { k } \ll 1$ limit.Letting $\omega _ { z } = i \gamma _ { z }$ , we then have

$$
\begin{array}{l} \epsilon_ {A K \pm} \simeq \pm [ 2 \omega_ {0} / (\omega_ {0} \pm i \gamma_ {z}) ^ {2} ] [ 1 - (3 / 4) (b _ {0} + b _ {z}) ] \\ \times (i \gamma_ {z} \mp \Delta \mp \gamma_ {z} ^ {2} / 2 \omega_ {0}), \tag {4.77} \\ \end{array}
$$

where $\Delta \simeq ( \omega _ { 0 } / 2 ) ( \tau + 3 / 4 ) b _ { \mathrm { \scriptsize { ; } } }$ z is the frequency mismatchbetween $\omega _ { 0 }$ ð Þð þ Þand the normal mode frequency of $\Omega _ { + }$ and$\Omega _ { - }$ þ. Substituting Eqs. (4.74) and (4.75) into Eq. (4.72), takingEq. (4.77) into account and noting that on the right-hand sideof Eq. (4.72) $\pmb { k } ^ { \prime } = \pmb { k } .$ − and $k ^ { \prime \prime } = k _ { 0 }$ as well as $\pmb { k } ^ { \prime } = \pmb { k } _ { - }$ and$k ^ { \prime \prime } = - k _ { 0 }$ ¼, we have

$$
\delta \phi_ {z} = - \alpha_ {\phi} (\delta \phi_ {z} - \delta \psi_ {z}) / (\gamma_ {z} ^ {2} + \Delta^ {2}), \tag {4.78}
$$

where

$$
\alpha_ {\phi} = \left| \frac {c k _ {z} k _ {0 \perp} \delta \phi_ {0}}{B _ {0}} \right| ^ {2} \frac {b _ {0} [ (\tau + 3 / 4) (2 b _ {0} + b _ {z}) ]}{b _ {0} + b _ {z}}. \tag {4.79}
$$

Similarly, Eq. (4.73) reduces to

$$
\delta \psi_ {z} = - \alpha_ {\psi} (\delta \phi_ {z} - \delta \psi_ {z}) / (\gamma_ {z} ^ {2} + \Delta^ {2}), \tag {4.80}
$$

where

$$
\alpha_ {\psi} = \left| \frac {c k _ {z} k _ {0 \perp} \delta \phi_ {0}}{B _ {0}} \right| ^ {2} \frac {b _ {0} b _ {z} (\tau + 3 / 4)}{b _ {0} + b _ {z}}. \tag {4.81}
$$

Equations (4.78) and (4.81) then yield the followingdispersion relation for the modulational excitation of the $\Omega _ { z }$zonal mode:

$$
1 = - (\alpha_ {\phi} - \alpha_ {\psi}) / (\gamma_ {z} ^ {2} + \Delta^ {2}). \tag {4.82}
$$

Note that $\alpha _ { \phi } - \alpha _ { \psi } > 0$ . Hence, $\gamma _ { z } ^ { 2 } = - \omega _ { z } ^ { 2 } < 0$ and KAW¼cannot spontaneously excite convective cells or zonal struc-tures in the $b _ { k } \ll 1$ limit regardless of the $\tau = T _ { e } / T _ { i }$ value¼(Chen and Zonca, 2013), consistent with some of the recentresults by Zhao et al. (2011) and in contrast with the analysesof Onishchenko et al. (2004), Pokhotelov et al. (2004), andMikhailovskii et al. (2007).

Equations (4.78) and (4.80) are, respectively, the generatingequations for ESCC and MSCC. Thus, it is readily notedthat they are excited by KAW simultaneously as$| \delta \psi _ { z } / \delta \phi _ { z } | = \mathcal { O } ( 1 )$ . Artificially assuming that $\delta \psi _ { z }$ is sup-j j ¼ ð Þpressed yields the incorrect ESCC dispersion relation,Eq. (4.82) with $\alpha _ { \psi } = 0 $ , but still the correct qualitative¼conclusion that ESCCs are not spontaneously excited byKAW in the long-wavelength limit. However, the analogousassumption that $\delta \phi _ { z }$ is suppressed delivers the erroneousMSCC dispersion relation, Eq. (4.82) with $\alpha _ { \phi } = 0$ , as well as¼the erroneous claim that MSCC can be spontaneously excitedby KAW for $b _ { k } \ll 1$ [see, e.g., the discussion given by Zhaoet al. (2011)].

# C. Nonlinear mode coupling of shear Alfven waves ´in toroidal plasmas

In this section, we illustrate how equilibrium geometry andplasma nonuniformity can contribute to breaking the Alfvenic ´state. As a counterpart of a “pump” SAW exciting a lowerfrequency “daughter” SAW via nonlinear Landau damping ina uniform plasma (cf. Sec. IV.B.1), Sec. IV.C.1 discusses TAEfrequency cascading (Hahm and Chen, 1995). Similarly,Sec. IV.C.2 addresses the generation of ZS by finite-amplitudeTAE (Spong, Carreras, and Hedrick, 1994; Todo, Berk, andBreizman, 2010; Chen and Zonca, 2012) as a toroidalgeometry analog of convective cells generated by KAW(cf. Sec. IV.B.3). Particular emphasis is given on the impor-tance of spontaneous versus forced generation of ZS(Chen and Zonca, 2012), given their potentially importantself-regulatory roles on Alfvenic oscillations and, more ´broadly, on DAW turbulence.

As geometry effects importantly affect the SAW continuousspectrum (cf. Sec. III.B), Sec. IV.C.3 discusses how AEnonlinear effects modify the SAW continuum and, thereby,lead to enhanced continuum damping (Vlad et al., 1992;Zonca et al., 1995; Chen et al., 1998). Finite-amplitude MHDactivity can also yield to deformation of the SAW continuum,as illustrated in Sec. IV.C.4. However, due to a quasistatichelical deformation of the axisymmetric tokamak equilibrium,this effect may be destabilizing for BAEs (Marchenko andReznik, 2009; Biancalani et al., 2010a, 2010b, 2011).

# 1. Toroidal Alfven eigenmode frequency cascading via´nonlinear ion Landau damping

In uniform plasmas (Sec. IV.B), a pump SAW can para-metrically excite a daughter SAW with a lower frequency andopposite parallel phase velocity via nonlinear ion Landaudamping. Hahm and Chen (1995) applied this frequencycascading mechanism to the nonlinear saturation of TAE withhigh-n toroidal mode numbers. Because of realistic equilib-rium profile variations, there in general exists $O ( n q _ { a } )$ TAEswith the same toroidal mode number n. Here $q _ { a }$ ð Þis the safetyfactor at the outmost flux surface. Thus, for $| n q _ { a } | \gg 1 / \epsilon =$$R _ { 0 } / r$ j j ¼, many TAEs with different mode frequencies may existwithin the frequency gaps.

Following Hahm and Chen (1995), let $k ^ { \prime }$ be the pump wave,k be the decay wave, and $\pmb { k } ^ { \prime \prime } = \pmb { k } - \pmb { k } ^ { \prime }$ be the ISW and applying¼the parametric decay dispersion relation (4.34) to the waveintensity $I _ { k } = \overline { { | \nabla _ { \perp } \phi _ { k } | ^ { 2 } } }$ , where $\overline { { ( \cdots \cdot ) } }$ denotes appropriateaveraging of $( \cdot \cdot \cdot )$ j ð- - -Þ over the radial TAE mode structure, we- - -can obtain the following wave-kinetic equation:

$$
\frac {\partial}{\partial t} I _ {k} = \gamma_ {L} (\boldsymbol {k}) I _ {k} - \sum_ {\boldsymbol {k} ^ {\prime}} M _ {k, k ^ {\prime}} I _ {k ^ {\prime}} I _ {k}, \tag {4.83}
$$

where

$$
M _ {k, k ^ {\prime}} = \frac {\omega^ {\prime}}{2} \frac {\mathbb {I m} \chi_ {i s}}{\left| \epsilon_ {s k} \right| ^ {2}} \frac {m _ {i}}{B _ {0} ^ {2}} \equiv \omega^ {\prime} V _ {s}, \tag {4.84}
$$

$\chi _ { i s }$ and $\epsilon _ { s k }$ are defined by, respectively, Eqs. (4.29) and (4.31),with $\omega _ { s r } = \omega - \omega ^ { \prime }$ and $k _ { s \parallel } = k _ { \parallel } - k _ { \parallel } ^ { \prime }$ , and we summed overall the $k ^ { \prime }$ pump modes. Now $M _ { k , k ^ { \prime } }$ has a maximum frequencyinteraction width $\left| \omega - \omega ^ { \prime } \right| \simeq \left| 2 k _ { \parallel } ^ { \prime } v _ { t i } \right| \sim v _ { t i } / q R _ { 0 }$ and thus if theadjacent TAE’s frequency difference $\left| \Delta \omega \right| \sim \left| v _ { A } / ( n q ^ { 2 } R _ { 0 } ) \right|$ issmaller than $v _ { t i } / q R _ { 0 }$ or $\beta ^ { 1 / 2 } \gg | 1 / n q |$ , we can replace thesum over $k ^ { \prime }$ j jby an integral over ω0 ; that is, Eq. (4.83) becomes

$$
\frac {\partial}{\partial t} I (\omega) = \gamma_ {L} (\omega) I (\omega) - I (\omega) \int_ {\omega} ^ {\omega_ {M}} d \omega^ {\prime} I (\omega^ {\prime}) \omega^ {\prime} V _ {s} (\omega - \omega^ {\prime}). \tag {4.85}
$$

Here $I ( \omega ^ { \prime } )$ is the continuum version of $\sum _ { k ^ { \prime } } I _ { k ^ { \prime } } \delta ( \omega ^ { \prime } - \omega _ { k ^ { \prime } } )$ ,$\omega _ { M } \simeq \omega _ { u }$ Þ ð Þ, the upper TAE gap accumulation point frequency,corresponds to the highest frequency of linearly unstableTAEs. Noting that $I ( \omega )$ has a frequency width typically of theð Þorder of the frequency gap, ${ \sim } \epsilon v _ { A } / q R _ { 0 } .$ , and $V _ { s } ( \omega ^ { \prime \prime } = \omega - \omega ^ { \prime } )$being an odd function in $\omega ^ { \prime \prime }$ ð ¼ Þwith an interacting width${ \sim } v _ { t i } / q R _ { 0 }$ , we can expand the integrand about ω, assuming$\epsilon v _ { A } / q R _ { 0 } > v _ { t i } / q R _ { 0 } \mathrm { o r } \epsilon > \beta _ { i } ^ { 1 / 2 }$ , and render Eq. (4.85) into thefollowing differential equation:

$$
\frac {\partial}{\partial t} I (\omega) = \gamma_ {L} (\omega) I (\omega) + I (\omega) U _ {1} (\omega) \frac {\partial}{\partial \omega} (\omega I), \tag {4.86}
$$

where (Hahm and Chen, 1995)

$$
U _ {1} (\omega) = \int_ {\omega_ {M} - \omega} ^ {\omega - \omega_ {1}} \left(\omega - \omega^ {\prime}\right) V _ {s} \left(\omega - \omega^ {\prime}\right) d \omega^ {\prime} \simeq \int_ {- \infty} ^ {\infty} \omega^ {\prime \prime} V _ {s} \left(\omega^ {\prime \prime}\right) d \omega^ {\prime \prime}
$$

$$
= \frac {\pi}{2} [ (1 + \tau) B _ {0} q R _ {0} ] ^ {- 2} \equiv \bar {U} _ {1}. \tag {4.87}
$$

Here $\tau \equiv T _ { e } / T _ { i }$ and $\omega _ { 1 } \approx \omega _ { \ell }$ , the lower TAE gap accumu-lation point frequency, corresponds to the low-frequency endof I ω . Note that $\gamma _ { L } \big ( \omega _ { 1 } \big ) < 0$ and $I ( \omega _ { 1 } ) \simeq 0$ . At saturation,$\partial I / \partial t = 0 ;$ ð Þ Eq. (4.86) then yields

$$
I (\omega) \simeq (1 / \omega) \int_ {\omega} ^ {\omega_ {M}} [ \gamma_ {L} (\omega^ {\prime}) / \bar {U} _ {1} ] d \omega^ {\prime}. \tag {4.88}
$$

Here the spectral transfer of the wave energy is toward thelower frequency, and we let $I ( \omega ) \simeq 0$ at the highest frequencyend $\omega _ { M } .$ ð Þ, i.e., I ω tends to peak away from $\omega _ { M }$ . Theð Þcorresponding overall magnetic fluctuation level $| \delta B _ { r } / B _ { 0 } | \simeq$$\vert c k _ { \theta } \delta \phi / B _ { 0 } v _ { A } \vert$ is then given by

$$
\left| \frac {\delta B _ {r}}{B _ {0}} \right| ^ {2} \simeq \left(\frac {k _ {\theta}}{k _ {r}}\right) ^ {2} (1 + \tau) ^ {2} \frac {2 / \pi}{\omega_ {A} ^ {2}} \int_ {\omega_ {1}} ^ {\omega_ {M}} \gamma_ {L} (\omega) \ln \left(\frac {\omega}{\omega_ {1}}\right), \tag {4.89}
$$

where $\omega _ { A } = v _ { A } / q R _ { 0 }$ . Expanding $\omega = \omega _ { 1 } + \left( \omega - \omega _ { 1 } \right)$ ,¼Eq. (4.89) gives the following estimate:

$$
\left| \frac {\delta B _ {r}}{B _ {0}} \right| ^ {2} \sim \frac {1}{2 \pi} (1 + \tau) ^ {2} \left(\frac {\bar {\gamma} _ {L}}{\omega_ {A}}\right) \epsilon^ {2} \epsilon_ {\text { eff }} ^ {2}, \tag {4.90}
$$

with $\epsilon _ { \mathrm { e f f } } = 1 - \omega _ { 1 } / \omega _ { M } , \bar { \gamma } _ { L }$ is a typical value of $\gamma _ { L } ( \omega )$ and¼having noted $| k _ { \theta } / k _ { r } | \sim \epsilon$ ð Þ. Quantitatively, with the estimate$\lvert \bar { \gamma } _ { L } / \omega _ { A } \rvert \lesssim O ( 1 0 ^ { - 2 } )$ , $\epsilon _ { \mathrm { e f f } } \sim \epsilon \sim 1 0 ^ { - 1 }$ , and $\tau \lesssim 1 .$ , Eq. (4.90)j j ð Þyields a saturation amplitude at $\left| \delta B _ { r } / B _ { 0 } \right| \lesssim 1 0 ^ { - 3 }$ .

# 2. Nonlinear excitation of zonal structures by toroidal Alfven´eigenmodes

Since ZS varies predominantly only radially, the self-regulation of DWT and DAW is achieved via spontaneousexcitations of modulational instabilities, and consequently thedamping of the driving instabilities via scatterings to the short-radial wavelength stable domain (Chen, Lin, and White,2000). However, while zonal electric fields and correspondingzonal flows are widely measured in experiments with proper-ties that are consistent with the general theoretical framework(Diamond et al., 2005), zonal magnetic fields and currentspredicted theoretically (Chen et al., 2001; Guzdar, Kleva, Das,and Kaw, 2001; Gruzinov et al., 2002; Diamond et al., 2005)have only recently been observed in experiments in thecompact helical system (CHS) (Fujisawa et al., 2007).

As TAE plays crucial roles in the SAW instabilities inburning fusion plasmas, it is thus important to understand andassess the possible roles of ZS on the nonlinear dynamics of

TAE. First numerical analyses of this problem were reportedby Spong, Carreras, and Hedrick (1994). More recently,numerical simulation results by Todo, Berk, and Breizman(2010) showed that ZS may be force driven by finite-amplitude TAE, while the importance of spontaneous versusforced generation of ZS was emphasized by Chen and Zonca(2012) (cf. Sec. IV).

We follow the theoretical approach of Chen, Lin, and White(2000) and Chen et al. (2001), which is also adopted inSec. IV.B for our treatment of convective cells generated byKAWs in uniform plasmas. Thus, we consider the nonlinearcouplings among the pump TAE $\Omega _ { 0 } .$ , the upper- and lower-sideband TAEs $\Omega _ { + }$ and $\Omega _ { - } .$ , and the zonal mode $\Omega _ { z }$ . Weþthen have, for example, $\delta \phi = \delta \phi _ { A } + \delta \phi _ { \ l }$ z and $\delta \phi _ { A } =$$\delta \phi _ { 0 } + \delta \phi _ { + } + \delta \phi .$ − .

þ þ þAssuming $| \dot { k } _ { \perp } \rho _ { i } | ^ { 2 } \sim | k _ { z } \rho _ { s } | ^ { 2 } < \epsilon = r _ { 0 } / R _ { 0 } < 1$ , we adoptj j j j ¼the ideal MHD approximation and obtain from the vorticityequation of the $\Omega _ { z }$ mode Eq. (4.72),

$$
- i \omega_ {z} \chi_ {i z} \delta \phi_ {z} = - \frac {c}{B _ {0}} k _ {z} k _ {\theta} k _ {z} ^ {2} \rho_ {i} ^ {2} \left\langle \left(1 - \frac {k _ {0 \parallel} ^ {2} v _ {A} ^ {2}}{\omega_ {0} ^ {2}}\right) \right\rangle_ {x} (A _ {0} ^ {*} A _ {+} - A _ {0} A _ {-}), \tag {4.91}
$$

where $\chi _ { i z } \simeq 1 . 6 q ^ { 2 } \epsilon ^ { - 1 / 2 } k _ { z } ^ { 2 } \rho _ { i } ^ { 2 }$ corresponds to the trapped-ionenhanced polarizability (Rosenbluth and Hinton, 1998), $k _ { \parallel } =$$\begin{array} { r } { ( x - j ) / q R _ { 0 } , \langle \cdot \cdot \cdot \rangle _ { x } \equiv \int d x | \Phi _ { 0 } | ^ { 2 } ( \cdot \cdot \cdot ) , \langle 1 \rangle _ { x } = 1 , \Phi _ { 0 } ( x - j ) = } \end{array}$$\delta \phi _ { n 0 } ( r ; n q - m )$ - -i j j ð- - -Þ h i ¼ ð Þ ¼describes the radial dependence of the mthð Þpoloidal harmonics [cf. Eq. (3.23)], and $A _ { 0 }$ and $A _ { \pm }$ are,respectively, amplitudes of the pump and sidebands. Notingthat $| \Phi _ { 0 } | ^ { 2 } ( x )$ is localized at and even16 with respect to $| x | =$$1 / 2$ j j ð Þwith a width $\Delta _ { x } \sim O ( \epsilon )$ , Eq. (4.91) becomes

$$
- i \omega_ {z} \chi_ {i z} \delta \phi_ {z} = - (c / B _ {0}) k _ {z} k _ {\theta} k _ {z} ^ {2} \rho_ {i} ^ {2} (1 - \omega_ {A} ^ {2} / 4 \omega_ {0} ^ {2}) (A _ {0} ^ {*} A _ {+} - A _ {0} A _ {-}), \tag {4.92}
$$

where $\omega _ { A } = v _ { A } / q R _ { 0 } . \delta A _ { z \parallel } \ \mathrm { o r } \ \delta \psi _ { z } \equiv \omega _ { 0 } \delta A _ { z \parallel } / c k _ { 0 \parallel }$ is given by¼the weighted averaging $\langle \cdots \rangle _ { x }$ of Eq. (4.73),

$$
\delta \psi_ {z} = i (c k _ {z} k _ {\theta} / \omega_ {0} B _ {0}) (A _ {0} ^ {*} A _ {+} + A _ {0} A _ {-}). \tag {4.93}
$$

Including the nonlinear correction to ideal MHD Ohm’slaw, the nonlinear vorticity equations for the $\Omega _ { \pm }$ sidebands canbe rendered into a set of differential-difference equations(Chen and Zonca, 2012), which after weighted averagingyields

$$
A _ {\pm} \epsilon_ {A \pm} b _ {\pm} = - 2 i \frac {c}{B _ {0}} k _ {\theta} k _ {z} \omega_ {0} b _ {0} \binom {A _ {0}} {A _ {0} ^ {*}} (\delta \phi - \delta \psi) _ {z}, \tag {4.94}
$$

where $b _ { 0 } = \rho _ { i } ^ { 2 } \langle | \nabla _ { 0 } \Phi _ { 0 } | ^ { 2 } \rangle _ { x } , \quad b _ { + } = \rho _ { i } ^ { 2 } \langle | \nabla _ { + } \Phi _ { 0 } | ^ { 2 } \rangle = b _ { 0 } + b _ { z }$ ,$b _ { z } = k _ { z } ^ { 2 } \rho _ { i } ^ { 2 }$ ¼, and $b _ { - } = b _ { + }$ j i þ ¼. Meanwhile,

$$
\epsilon_ {A \pm} = \left(\frac {\omega_ {A} ^ {4}}{\epsilon_ {0} \omega^ {2}} \Lambda_ {T 0} (\omega) D _ {0} (\omega , k _ {z})\right) _ {\omega = \omega_ {\pm}}, \tag {4.95}
$$

with $\epsilon _ { 0 } = 2 ( r / R _ { 0 } + \Delta ^ { \prime } )$ , Δ is the radial derivative of the¼ ð þShafranov shift, $D _ { 0 } ( \omega , k _ { z } ) = - 2 \Gamma _ { - } D ( \omega , k _ { z } ) , \Gamma _ { \pm } =$$( \omega ^ { 2 } / \omega _ { A } ^ { 2 } ) ( 1 \pm \epsilon _ { 0 } ) - 1 / 4 .$ ð, and $D ( \omega , k _ { z } )$ ð Þ  ¼is the TAE dispersionð Þð  Þ ð Þfunction consistent with Eq. (3.30) in the notations introducedin Sec. III.C. Meanwhile, $\Lambda _ { T 0 } = - 2 \Gamma _ { - } \Lambda _ { T } = ( - \Gamma _ { + } \Gamma _ { - } ) ^ { 1 / 2 }$ ,consistent with Eq. $( 3 . 1 4 ) . ^ { 1 7 }$ ¼Solutions of $D _ { 0 } ( \omega , k _ { z } ) = 0$ are$\omega = \pm \omega _ { T } ( k _ { z } )$ ð Þ ¼, with the pump TAE frequency given by$\omega _ { 0 } = \omega _ { T } ( k _ { z } = 0 )$ . In light of the general discussion of¼ ð ¼ ÞSec. IV.A and Eq. (4.95), Eq. (4.94) can be considered asthe implicit definition of ∝ $\bar { \Lambda _ { n } ^ { N L } }$ term in Eq. (4.1), showingthat the effect of ZS on TAE nonlinear dynamics results in arenormalization of the (sideband) inertia. This, in general, isalso the case for other types of AEs (cf. Sec. IV.D.7).

Combining Eq. (4.94) with Eqs. (4.92) and (4.93) andletting $- i \omega _ { z } = \gamma _ { z }$ yield

$$
\begin{array}{l} \delta \phi_ {z} = 2 i \left(\frac {c}{B _ {0}} k _ {\theta} k _ {z}\right) ^ {2} \frac {b _ {z}}{\chi_ {i z}} \left(1 - \frac {\omega_ {A} ^ {2}}{4 \omega_ {0} ^ {2}}\right) \\ \times \frac {\omega_ {0} b _ {0}}{\gamma_ {z} b _ {+}} | A _ {0} | ^ {2} \left(\frac {1}{\epsilon_ {A +}} - \frac {1}{\epsilon_ {A -}}\right) (\delta \phi - \delta \psi) _ {z}, \tag {4.96} \\ \end{array}
$$

$$
\delta \psi_ {z} = 2 \left(\frac {c}{B _ {0}} k _ {\theta} k _ {z}\right) ^ {2} \frac {b _ {0}}{b _ {+}} | A _ {0} | ^ {2} \left(\frac {1}{\epsilon_ {A +}} + \frac {1}{\epsilon_ {A -}}\right)
$$

$$
\times (\delta \phi - \delta \psi) _ {z}. \tag {4.97}
$$

Noting that $D _ { 0 } ( \omega _ { \pm } , k _ { z } ) = \pm ( \partial D _ { 0 } / \partial \omega _ { 0 } ) ( i \gamma _ { z } \mp \Delta _ { T } )$ , with$\Delta _ { T } \equiv \omega _ { T } ( k _ { z } ) - \omega _ { 0 } .$  Þ ¼ ð Þð Þ, Eqs. (4.96) and (4.97) further reduce to,ð Þin analogy with Eqs. (4.78) and (4.80),

$$
\begin{array}{l} \delta \phi_ {z} = 2 \left(\frac {c}{B _ {0}} k _ {\theta} k _ {z} | A _ {0} |\right) ^ {2} \left(\frac {\omega_ {0} ^ {2}}{\omega_ {A} ^ {2}} - \frac {1}{4}\right) \left(\frac {b _ {z}}{\chi_ {i z}}\right) \frac {b _ {0}}{b _ {+}} \frac {\epsilon_ {0}}{\Lambda_ {T 0} (\omega_ {0})} \\ \times \frac {2 \omega_ {0} / \omega_ {A} ^ {2}}{\partial D _ {0} / \partial \omega_ {0}} \frac {(\delta \phi - \delta \psi) _ {z}}{\gamma_ {z} ^ {2} + \Delta_ {T} ^ {2}} \\ \equiv - \alpha_ {\phi T} \frac {(\delta \phi - \delta \psi) _ {z}}{\gamma_ {z} ^ {2} + \Delta_ {T} ^ {2}}, \tag {4.98} \\ \end{array}
$$

$$
\begin{array}{l} \delta \psi_ {z} = - 2 \left(\frac {c}{B _ {0}} k _ {\theta} k _ {z} | A _ {0} |\right) ^ {2} \left(\frac {b _ {0}}{b _ {+}}\right) \left(\frac {\Delta_ {T}}{\omega_ {0}}\right) \frac {\epsilon_ {0} \omega_ {0} ^ {2} / \omega_ {A} ^ {2}}{\Lambda_ {T 0} (\omega_ {0})} \\ \times \frac {2 \omega_ {0} / \omega_ {A} ^ {2}}{\partial D _ {0} / \partial \omega_ {0}} \frac {(\delta \phi - \delta \psi) _ {z}}{\gamma_ {z} ^ {2} + \Delta_ {T} ^ {2}} \\ \equiv - \alpha_ {\psi T} \frac {(\delta \phi - \delta \psi) _ {z}}{\gamma_ {z} ^ {2} + \Delta_ {T} ^ {2}}. \tag {4.99} \\ \end{array}
$$

Equations (4.98) and (4.99) then yield the following desireddispersion relation:

$$
\gamma_ {z} ^ {2} = \alpha_ {\psi T} - \alpha_ {\phi T} - \Delta_ {T} ^ {2}, \tag {4.100}
$$

i.e., instability will set in when

$$
\begin{array}{l} \left(\frac {c}{B _ {0} \omega_ {0}} k _ {\theta} k _ {z} | A _ {0} |\right) ^ {2} \frac {b _ {0}}{b _ {+}} \frac {\epsilon_ {0} \omega_ {0} ^ {2} / \omega_ {A} ^ {2}}{\Lambda_ {T 0} (\omega_ {0})} \frac {4 \omega_ {0} / \omega_ {A} ^ {2}}{\partial D _ {0} / \partial \omega_ {0}} \\ \times \left[ \frac {\Delta_ {T}}{\omega_ {0}} + \frac {b _ {z}}{\chi_ {i z}} \left(1 - \frac {\omega_ {A} ^ {2}}{4 \omega_ {0} ^ {2}}\right) \right] > \left(\frac {\Delta_ {T}}{\omega_ {0}}\right) ^ {2}. \tag {4.101} \\ \end{array}
$$

Note that $\left. \Delta _ { T } / \omega _ { 0 } \right. \sim O ( \epsilon _ { 0 } )$ and $| b _ { z } ( 1 - \omega _ { A } ^ { 2 } / 4 \omega _ { 0 } ^ { 2 } ) / \chi _ { i z } | \sim$$O ( \epsilon _ { 0 } ^ { 3 / 2 } / q ^ { 2 } )$ j j ð Þ j ð. Meanwhile, we typically have $\omega _ { 0 } ( \partial D _ { 0 } / \partial \omega _ { 0 } ) > 0$ð Þ ð(Chen and Zonca, 2012). Thus, Eq. (4.101) becomes

$$
\Delta_ {T} / \omega_ {0} > 0 \tag {4.102}
$$

and

$$
\left(\frac {c}{B _ {0} \omega_ {0}} k _ {\theta} k _ {z} | A _ {0} |\right) ^ {2} \frac {b _ {0}}{b _ {+}} \frac {\epsilon_ {0} \omega_ {0} ^ {2} / \omega_ {A} ^ {2}}{\Lambda_ {T 0} (\omega_ {0})} \frac {4 \omega_ {0} / \omega_ {A} ^ {2}}{\partial D _ {0} / \partial \omega_ {0}} > \frac {\Delta_ {T}}{\omega_ {0}}. \tag {4.103}
$$

This inequality essentially determines the condition for thespontaneous excitation of the zonal field $\delta \psi _ { z }$ , given byEq. (4.99), which dominates over the usual zonal flow $\delta \phi _ { z }$because of the enhanced trapped-ion polarizability. The signof $\Delta _ { T } / \omega _ { 0 }$ depends on the specific equilibria and plasmaparameters and must be computed for individual cases. For thecase of nearly circular plasmas with monotonic q profiles,$\Delta _ { T } / \omega _ { 0 } < 0$ (Zonca and Chen, 1993; Zonca, 1993a), so thatEq. (4.102) is violated. However, Eq. (4.101) can still besatisfied for mode frequencies in the upper TAE gap,$\omega _ { 0 } ^ { 2 } > \omega _ { A } ^ { 2 } / 4$ , and small $\lvert \Delta _ { T } / \omega _ { 0 } \rvert$ , with $\delta \phi _ { z }$ z dominating overj jδψ . Note that, especially when strongly driven by EPs, TAEmodes tend to be characterized by $\dot { \omega _ { 0 } ^ { 2 } } < \omega _ { A } ^ { 2 } / 4 .$ This mayprovide a plausible explanation for the numerical simulationresults by Todo, Berk, and Breizman (2010), where the ZSresponse to TAE is found to be force driven rather thanspontaneously excited (cf. Secs. IV.C.3 and IV.D.4).

In order to give a quantitative estimate for the onsetcondition of the modulational instability, Eq. (4.101), werecall that TAE linear stability analysis yields (Chen andZonca, 2012)

$$
\frac {\epsilon_ {0} \omega_ {0} ^ {2} / \omega_ {A} ^ {2}}{\Lambda_ {T 0} (\omega_ {0})} \frac {4 \omega_ {0} / \omega_ {A} ^ {2}}{\partial D _ {0} / \partial \omega_ {0}} \sim 1.
$$

Thus, considering $b _ { z } \lesssim k _ { \theta } ^ { 2 } \rho _ { i } ^ { 2 } \sim \epsilon _ { 0 } b _ { 0 }$ and $2 q R _ { 0 } k _ { \parallel 0 } \simeq 1$ , thethreshold condition for spontaneous excitation of the mostunstable zonal mode with $b _ { 0 } \sim \epsilon _ { 0 }$ becomes

$$
\begin{array}{l} \left(\frac {c}{B _ {0} \omega_ {0}} k _ {\theta} k _ {z} | A _ {0} |\right) ^ {2} \sim \left| \frac {\Delta_ {T}}{\omega_ {0}} \right| \sim \epsilon_ {0} \frac {b _ {z}}{k _ {\theta} ^ {2} \rho_ {i} ^ {2}} \sim \frac {b _ {z}}{\epsilon_ {0}}, \\ \Leftrightarrow \left| \frac {\delta B _ {r}}{B _ {0}} \right| _ {\text { th }} ^ {2} \sim \frac {\rho_ {i} ^ {2}}{4 \epsilon_ {0} q ^ {2} R _ {0} ^ {2}}. \tag {4.104} \\ \end{array}
$$

For some typical tokamak parameters, this estimate yields$| \delta B _ { r } / B _ { 0 } | _ { \mathrm { t h } } ^ { 2 } \sim \mathcal { O } ( 1 0 ^ { - 8 } )$ , suggesting that spontaneous excitationj j ð Þof ZS may be a process effectively competing with othernonlinear dynamics in determining the saturation level of TAEand other AE modes if constraints specified below Eq. (4.103)can be satisfied.

Coherent nonlinear interactions of AE and ZS if sponta-neously excited, in addition to playing important self-regulatory roles in AE nonlinear dynamics, could also influ-ence fine structures of the AE frequency spectrum. Thesefeatures in experimental observations [see, e.g., Fasoli et al.(1998) and the review by Breizman and Sharapov (2011)] aregenerally interpreted as evidence of modulation interactionsdue to wave-particle nonlinear dynamics (cf. Sec. IV.D.3). Inprinciple, it should be possible to discriminate these differentunderlying nonlinear physics processes on the basis, e.g., of thedifferent scaling of the frequency splitting with the “pump $\mathbf { A E } ^ { \prime \prime }$amplitude, given by Eq. (4.100) in the case of modulationinteractions of TAE and ZS.

# 3. Toroidal Alfven eigenmode saturation via nonlinear´modification of local continuum

Since the difference between TAE frequency and the loweror upper SAW continuum accumulation frequencies is rela-tively small, $\left| \Delta \omega \right| \lesssim \epsilon v _ { A } / q R _ { 0 }$ with $\epsilon \equiv r / R _ { 0 }$ , an efficientj jnonlinear saturation mechanism is via nonlinear modificationof the local SAW continuum structures, such that the fre-quency difference $\Delta \omega$ vanishes due to the correspondingnonlinear frequency shift. Within the general theoreticalframework of Sec. IV.A, this process is accounted for bythe ∝ $\Lambda _ { n } ^ { N L }$ term in Eq. (4.1). As the TAE frequency gap is dueto the coupling of $( m \pm 1 , n )$ and m; n modes, the con-tribution to $\bar { \Lambda _ { n } ^ { N L } }$ ð  Þ ð Þmay be produced by $( m = \pm 1 , n = 0 )$components of $\delta E \times b$ flow and $\delta \pmb { B } _ { \perp }$ ð ¼  ¼ Þfield line bending, ratherthan by the generation of ZS discussed in Sec. IV.C.2. So fartwo such mechanisms have been proposed. One depends onthe nonlinear modification in the magnetic surface structure(Zonca et al., 1995) and the other depends on the nonlinearmodification in the density structures (Chen et al., 1998).Although of different underlying nature, these two processesare described by essentially the same nonlinear equations.Therefore, we discuss in some detail only the former.

In general, mechanisms for nonlinear modification of thelocal SAW continuum structures at short-radial scales men-tioned previously yield mode saturation above a criticalamplitude threshold because of the appearance of fine scalesin the mode structure, i.e., of enhanced mode damping in thepresence of finite dissipation. This phenomenon may bephysically interpreted as mode conversion to short scaledamped oscillations, produced by the TAE modes due tothe nonlinear SAW continuum distortion. Note that thismechanism is different from that discussed by Todo, Berk,and Breizman (2010, 2012a, 2012b), which is connected withpower transfer to nonlinear driven oscillations, which aredamped possibly through the fine structures connected withresonant excitation of higher toroidal mode-number continu-ous spectra (cf. Sec. IV.D.4).

Let us consider a local TAE structure that consists oftoroidal mode number n and poloidal mode numbers m and$m + 1$ , with given frequency $\omega _ { 0 } .$ . The dominant nonlinearþinteractions yield a low-frequency fluctuation with $( m = 1$ ;$n = 0 )$ and a $( 2 m + 1 , 2 n )$ component at $2 \omega _ { 0 }$ ð ¼, which can beexpressed as (Vlad et al., 1992, 1995; Zonca et al., 1995;Vlad, Zonca, and Briguglio, 1999)

$$
\delta \phi_ {1, 0} = - \frac {c k _ {\theta 0}}{\omega_ {0} B _ {0}} \frac {\partial}{\partial r} (\delta \phi_ {m, n} ^ {*} \delta \phi_ {m + 1, n}),
$$

$$
\delta A _ {\parallel 1, 0} = \frac {c ^ {2} k _ {\theta 0}}{\omega_ {0} B _ {0} v _ {A}} \left(\delta \phi_ {m, n} ^ {*} \frac {\partial}{\partial r} \delta \phi_ {m + 1, n} - \delta \phi_ {m + 1, n} \frac {\partial}{\partial r} \delta \phi_ {m, n} ^ {*}\right), \tag {4.105}
$$

$$
\begin{array}{l} \frac {\partial}{\partial r} \delta \phi_ {2 m + 1, 2 n} = \frac {c k _ {\theta 0}}{\omega_ {0} B _ {0}} \left(2 \frac {\partial}{\partial r} \delta \phi_ {m, n} \frac {\partial}{\partial r} \delta \phi_ {m + 1, n} \right. \\ \left. - \delta \phi_ {m, n} \frac {\partial^ {2}}{\partial r ^ {2}} \delta \phi_ {m + 1, n} - \delta \phi_ {m + 1, n} \frac {\partial^ {2}}{\partial r ^ {2}} \delta \phi_ {m, n}\right), \\ \delta A _ {\parallel 2 m + 1, 2 n} = - \frac {c ^ {2} k _ {\theta 0}}{\omega_ {0} B _ {0} v _ {A}} \left(\delta \phi_ {m + 1, n} \frac {\partial}{\partial r} \delta \phi_ {m, n} \right. \\ \left. - \delta \phi_ {m, n} \frac {\partial}{\partial r} \delta \phi_ {m + 1, n}\right). \tag {4.106} \\ \end{array}
$$

These equations can be derived from Eqs. (2.35) and (2.37),neglecting thermal ion compressions and EP contribution inthe singular layer (cf. Sec. III). Furthermore, we have assumed$| n | \gg 1$ for simplicity and defined $k _ { \theta 0 } = - m / r _ { 0 } ,$ with $r _ { 0 }$ thej j ¼radial position of the considered local TAE frequency gap. Inparticular, in Eq. (4.105), we have also neglected the effect ofthermal ion Landau damping, considering a very narrow TAEspectrum centered at $\omega _ { 0 }$ . The effect of ion Landau dampingmay become important for a broader TAE frequency spectrumand can be included in the present analysis following thederivations of Secs. IV.B and IV.C.1. It is also worthwhilenoting that due to toroidal geometry 2m; 2n and$( 2 m + 2 , 2 n )$ ð ÞFourier modes are nonlinearly driven at $2 \omega _ { 0 }$ð þ Þin addition to the 2m  1; 2n harmonic given by Eq. (4.106).ð þ ÞThese modes may locally interact with the SAW continuumsince the frequency gap at ${ \simeq } v _ { A } / q R _ { 0 }$ is very narrow fortoroidal equilibria with circular flux surfaces (Zheng andChen, 1998a, 1998b). In this case, the effect of the 2nnonlinear mode can be significant and contribute to thesaturation of the pump TAE mode (Todo, Berk, andBreizman, 2012b). More generally, however, the 2m; 2nand 2m  2; 2n modes at $2 \omega _ { 0 }$ ð Þdo not locally interact with theð þ ÞSAW continuum, due to the frequency gap at ${ \simeq } v _ { A } / q R _ { 0 }$produced by finite magnetic flux surface ellipticity (Bettiand Freidberg, 1991). Therefore, in the typical case ofelongated plasmas, the effect of 2m; 2n and 2m  2; 2nðresults in a nonlinear frequency shift $\mathcal { O } ( \epsilon )$ ð þ Þsmaller than thatð Þdue to the 2m  1; 2n harmonic given in Eq. (4.106), andð þ Þthus can be neglected (Vlad et al., 1992, 1995; Zoncaet al., 1995).

Adopting the general notation of Eq. (3.23) for thefluctuating fields structure, let us define

$$
U = 8 \sqrt {2} m q s \left(\frac {R _ {0}}{r _ {0}}\right) \left(\frac {\beta b _ {s}}{\epsilon_ {0} ^ {3}}\right) ^ {1 / 2} \frac {e}{T _ {e} + T _ {i}} \delta \phi_ {0 n} (r; n q - m),
$$

$$
V = 8 \sqrt {2} m q s \left(\frac {R _ {0}}{r _ {0}}\right) \left(\frac {\beta b _ {s}}{\epsilon_ {0} ^ {3}}\right) ^ {1 / 2} \frac {e}{T _ {e} + T _ {i}} \delta \phi_ {0 n} (r; n q - m - 1), \tag {4.107}
$$

where $b _ { s } = k _ { \theta 0 } ^ { 2 } ( T _ { e } + T _ { i } ) / m _ { i } \Omega _ { i } ^ { 2 }$ . Meanwhile, the dimension-¼ ð þ Þless time can be defined as $\tau \equiv \epsilon _ { 0 } v _ { A } t / 4 q R _ { 0 } .$ , and thecorresponding dimensionless radial coordinate is $x \equiv$$( 4 / \epsilon _ { 0 } ) ( n q - m - 1 / 2 )$ . The effect of the nonlinearly driven$( m = 1 , n = 0 )$ and $( 2 m + 1 , 2 n )$ components on the pumpð ¼ ¼ Þ ð þ ÞTAE mode is obtained by direct substitution of Eqs. (4.105)and (4.106) into the coupled vorticity equations for m; n and$( m + 1 , n )$ modes near $r _ { 0 }$ ð Þ(cf. Sec. II). The final governingequations are

$$
(i \partial_ {\tau} - x) \partial_ {x} U + \partial_ {x} V - \partial_ {x} ^ {2} | V | ^ {2} \partial_ {x} U = \bar {A},
$$

$$
(i \partial_ {\tau} + x) \partial_ {x} V + \partial_ {x} U - \partial_ {x} ^ {2} | U | ^ {2} \partial_ {x} V = - \bar {A}. \tag {4.108}
$$

Here A¯ and $\bar { B }$ are defined as

$$
\binom {\bar {A}} {\bar {B}} = \frac {8}{\sqrt {\pi}} m q \left(\frac {R _ {0}}{r _ {0}}\right) \left(\frac {\beta b _ {s}}{\epsilon_ {0} ^ {3}}\right) ^ {1 / 2} \frac {e}{T _ {e} + T _ {i}} \binom {A (0)} {B (0)}, \tag {4.109}
$$

where $A ( 0 ) \equiv A ( \theta = 0 )$ and $B ( 0 ) \equiv B ( \theta = 0 )$ , given theð Þ ð ¼ Þ ð Þ ð ¼ Þrepresentation of the TAE fluctuation field as $\delta \hat { \Phi } _ { n } = $$A ( \theta ) \cos ( \theta / 2 ) + B ( \theta ) \sin ( \theta / 2 )$ ¼(cf. Sec. III) (Cheng, Chen,ð Þ ð Þ þ ð Þ ð Þand Chance, 1985). The local TAE dispersion relation in theform of the GFLDR (cf. Secs. III.C and IV.C.2) is obtainedfrom the solutions of Eq. (4.108) with the matching condition

$$
\int_ {- \infty} ^ {\infty} \partial_ {x} U d x = - \int_ {- \infty} ^ {\infty} \partial_ {x} V d x = - \pi \bar {B}. \tag {4.110}
$$

Since the ratio $\bar { B } / \bar { A }$ depends only on $\delta \hat { W } _ { f }$ in the absence ofEPs, Eq. (4.110) describes the nonlinear frequency shift withrespect to $\omega _ { 0 } ,$ , produced by the finite TAE amplitude. It can beshown that, above a certain critical $\bar { \boldsymbol { A } } = \bar { \boldsymbol { A } } _ { c } \big ( \delta \hat { \boldsymbol { W } } _ { f } \big )$ , the sol-¼ ð Þutions of Eq. (4.108) start producing fine radial structuresdue to enhanced interaction with the local continuous spec-trum. The critical fluctuation level for this to occur can beestimated as

$$
\begin{array}{l} \left(\frac {\delta B _ {r}}{B _ {0}}\right) _ {c} \sim \frac {1}{8 | s | m q} \frac {r _ {0}}{R _ {0}} \epsilon_ {0} ^ {3 / 2} | U | \\ \sim \frac {1}{4 | s | m q} \left(\frac {r _ {0}}{R _ {0}}\right) ^ {5 / 2} \bar {A} _ {c} (\delta \hat {W} _ {f}) \lesssim 1 0 ^ {- 3} \bar {A} _ {c} (\delta \hat {W} _ {f}). \tag {4.111} \\ \end{array}
$$

As $\bar { A } _ { c } ( \delta \hat { W } _ { f } ) \ll 1$ for some choice of plasma equilibriumð Þprofiles (nonlinear) enhanced continuum damping may effec-tively yield mode saturation.

Again we note that the local SAW continuum may also bemodified via nonlinear density changes (Chen et al., 1998).The corresponding critical fluctuation level for enhancedcontinuum damping is given by

$$
\left(\frac {\delta B _ {r}}{B _ {0}}\right) _ {c} \sim (\beta \epsilon_ {0} ^ {3}) ^ {1 / 2} \bar {\mathcal {A}} _ {c} (\delta \hat {W} _ {f}) \lesssim 1 0 ^ {- 2} \bar {\mathcal {A}} _ {c} (\delta \hat {W} _ {f}). \tag {4.112}
$$

The critical amplitude in Eq. (4.112) is typically larger thanthat in Eq. (4.111). That is, the dominant mechanism fornonlinearly enhanced continuum damping is expected to bedue to the nonlinear modification in the magnetic surfacestructure and plasma flow.

# 4. Alfven eigenmodes in the presence of a finite-size ´magnetic island

Theoretical analyses of Alfvenic fluctuations in the pres- ´ence of a finite-size magnetic island were originally motivatedby the experimental observation of BAEs in Frascati TokamakUpgrade (FTU) (Annibaldi, Zonca, and Buratti, 2007), wherethey are excited without EP drive but in the presence of asufficiently large magnetic island (Buratti et al., 2005), as alsoreported in the Tokamak EXperiment for Technology OrientedResearch (TEXTOR) (Zimmermann et al., 2005) and theChinese Toroidal Device–2A (HL-2A) (Chen et al., 2011).

Theoretically, the low-frequency magnetic island can beconsidered as a nonaxisymmetric distortion of the tokamakequilibrium, and a detailed analysis was given by Biancalaniet al. (2010a, 2010b, 2011). This situation has evidentanalogies with the formation of frequency gaps in the SAWcontinuous spectrum in helical devices [see, e.g.,Kolesnichenko et al. (2011) and Toi et al. (2011)]. A caseof particular interest is when the toroidal periodicity of thesingular perturbations representing the SAW continuum coin-cides with that of the magnetic island, assumed to have$\left( m _ { 0 } , n _ { 0 } \right)$ poloidal and toroidal mode numbers. In this case, theð ÞSAW continuous spectrum is qualitatively modified(Biancalani et al., 2011). In particular, the BAE frequencyis upshifted by the finite-size magnetic island to

$$
\omega_ {B A E} = \omega_ {B A E 0} \left[ 1 + \frac {n _ {0} ^ {2} s ^ {2} q _ {0} ^ {2}}{4} \frac {W _ {i s l} ^ {2}}{r _ {0} ^ {2}} \frac {\omega_ {A} ^ {2}}{\omega_ {B A E - C A P} ^ {2}} \right] ^ {1 / 2}. \tag {4.113}
$$

Here $\omega _ { B A E 0 }$ is the BAE frequency in the reference axisym-metric tokamak equilibrium without magnetic island, $W _ { i s l }$stands for the magnetic island (half) width, $\omega _ { B A E - C A P }$ denotesthe BAE continuum accumulation point frequency defined as$\Lambda _ { n } ^ { 2 } ( \omega _ { B A E - C A P } ) = 0 , \ \omega _ { A } = v _ { A } / q _ { 0 } R _ { 0 } , \ q _ { 0 } = m _ { 0 } / n _ { 0 } , \ r _ { 0 }$ is theð Þ ¼ ¼ ¼island O-point position, and s is the magnetic shear.Equation (4.113) has been successfully tested against FTUexperimental observations for sufficiently small magneticisland width (Tuccillo et al., 2011).

The actual physics determining the threshold in magneticisland size for BAE excitation has not been fully clarified.Two possible mechanisms have been proposed so far: (i) thecore plasma profiles, modified inside the finite-size magneticisland, along with the modified SAW continuum structures,may alter the stability properties of BAE modes and even-tually excite them even in the absence of EPs (Biancalaniet al., 2011); and (ii) the island-induced modification of thethermal ion equilibrium distribution function (Smolyakov,Garbet, and Ottaviani, 2007) may be sufficient to yield achange in sign of ion Landau damping and cause modeexcitation (Marchenko and Reznik, 2009).

# D. Nonlinear wave-particle dynamics

As remarked in the introduction to Sec. IV, there arecurrently two paradigms for discussing nonlinear interactionsof Alfvenic fluctuations with EPs in fusion plasmas (´ Chen andZonca, 2013; Zonca et al., 2015b): the bump-on-tail and thefishbone paradigms. It is possible to adopt the former oneprovided that the system is sufficiently close to marginalstability. In particular, the nonlinear modification of resonantEP orbits must be small compared with the characteristicfluctuation wavelength (Berk and Breizman, 1990b, 1990c).Thus, this model can account only for local EP transport in thepresence of an isolated resonance, i.e., unless the threshold isexceeded for the onset of stochasticity in the particle phasespace due to resonance overlap (cf. Secs. V.A and VI.A). Theessential physics of the bump-on-tail paradigm are the same asthose originally introduced in the analysis of the temporalevolution of a small cold electron beam interacting with aplasma in a 1D system (Al’tshul’ and Karpman, 1965;Mazitov, 1965; O’Neil, 1965; O’Neil, Winfrey, andMalmberg, 1971) and are discussed in Sec. IV.D.1. Therewe also give the self-consistent nonlinear solution for the low-frequency beam distribution function in the presence of aperiodic fluctuation, as derived by Al’tshul’ and Karpman(1965). In fact, this is the solution of the Dyson equation for a1D uniform plasma, which is the starting point for itsextension to nonuniform systems (Zonca et al., 2005) andprovides the theoretical basis for the construction of thefishbone paradigm later on. The dynamics of the nonlinearbeam-plasma system with sources and collisions are analyzedin Sec. IV.D.2, based on the original works by Berk andBreizman (1990a, 1990b, 1990c). These include steady-stateand bursting behaviors (periodic and chaotic) (Berk,Breizman, and Ye, 1992a; Breizman, Berk, and Ye, 1993;Berk, Breizman, and Pekker, 1996; Breizman et al., 1997), theformation of hole and clump pairs in the resonant particlephase space (Berk, Breizman, and Petiashvili, 1997; Breizmanet al., 1997; Berk et al., 1999), and the existence of subcriticalstates (Berk et al., 1999). Applications of the 1D bump-on-tailparadigm to AE experimental observations are discussed inSec. IV.D.3, with notable examples being fine structures(frequency splitting) of AE spectral lines (Fasoli et al.,1998) as well as AE adiabatic frequency chirping (Pincheset al., 2004; Vann, Dendy, and Gryaznevich, 2005;Gryaznevich and Sharapov, 2006), where the mode frequencysweeping rate is much less than the wave-particle trappingfrequency $| \dot { \omega } | \ll \omega _ { B } ^ { 2 } .$ . Section IV.D.3 also addresses thej jassumptions underlying the 1D bump-on-tail paradigm andanalyzes its validity limits.

One approximate method for analyzing finite AE modewidth effects is based on perturbative treatment of EPs andprescribed AE structures, which ultimately yields AE nonlineardynamics in terms of time evolution of wave amplitudes andphases (Chen and White, 1997). Numerical simulation resultsusing this approach are presented in Sec. IV.D.4. In fusionplasmas, however, EP effects are generally nonperturbative andmodify the plasma dielectric response as well as the fluctuationstructure and frequency. This behavior is related to equilibriumgeometry and plasma nonuniformity effects via EP resonanceconditions, which depend on EP constants of motion and viafinite mode structures, which affect wave-EP interactions.These issues are analyzed in Sec. IV.D.5. First theoreticallyyielding an estimate of $| \gamma _ { L } / \omega |$ for the transition from localj jredistributions to mesoscales EP transport and the correspond-ing shift from the bump-on-tail to the fishbone paradigm. Thenthese physics are illustrated by numerical simulation results(Briguglio, Zonca, and Vlad, 1998; Briguglio, 2012; Wanget al., 2012; Zhang, Lin, and Holod, 2012; Briguglio and Wang,2013). Finally, Sec. IV.D.5 derives the general equations for thenonlinear dynamics of phase-space ZS (PSZS) within thetheoretical framework of Sec. IV.A, yielding the generalizationof the Dyson equation introduced in Sec. IV.D.1 (Al’tshul’ andKarpman, 1965) to nonuniform plasmas with the addition ofsources and collisions. This result is then used to discuss theunification of bump-on-tail and fishbone paradigms (Zoncaet al., 2015b).

In general, the Dyson equation approach of Sec. IV.D.5provides an exact description of nonlinear wave-particleinteractions for which a numerical solution is necessary. Innonuniform plasmas, with the mode frequency set by thenonlinear dispersion relation, the nonlinear mode evolution isdominated by resonant EPs whose phase is locked with thewave, since these maximize wave-EP power exchange whileat the same time are most efficiently displaced by the mode.Depending on the wave dispersive properties, the mode cannonlinearly modify its structure to further enhance the wave-EP power exchange by tapping the steeper spatial gradientregions due to phase-locked resonant EPs. When the mode canreadily respond by readapting its frequency and/or modestructure to the modified EP distribution, resonant EP radialmotion is secular as long as wave-particle phase locking ismaintained, as theoretically predicted (White et al., 1983) andobserved experimentally (Duong et al., 1993; Heidbrink,2008). This process, called “mode-particle pumping” in theoriginal work by White et al. (1983), was introduced toexplain EP losses due to fishbones in PDX (McGuire et al.,1983). It applies to nonlinear dynamics of radially extendedEPM (cf. Sec. IV.D.6) and fishbones (cf. Sec. IV.D.7) and isaccompanied by fast nonadiabatic frequency chirping $| \dot { \omega } | \sim$$\omega _ { B } ^ { 2 }$ with $\omega _ { B }$ j jthe wave-particle trapping frequency for fixed ωthat suppresses wave-particle trapping as shown inSec. IV.D.5. The ability to adapt and “follow” phase-lockedEPs is characteristic of EPMs, of which fishbones are the firstand one well-known example (Chen and Zonca, 2007a), and itis borne in the mode dispersion relation. In fact, nonadiabaticchirping and phase locking can be preserved through thenonlinear phase because nonlinear wave-EP power transferbalances the linear diffusive or dispersive response.Meanwhile, assuming phase locking and additional approx-imations (to be verified a posteriori) allows us to furthersimplify and solve the Dyson equation for the cases of EPM(Sec. IV.D.6) as well as fishbones (Sec. IV.D.7). For EPM, inparticular, Sec. IV.D.6 demonstrates that the general NLSEwith integrodifferential nonlinear terms of Sec. IV.A reducesto a special case of the complex Ginzburg-Landau equation(van Saarloos and Hohenberg, 1992; Conte and Musette,1993), for which the convectively amplified EPM wave packetconstitutes an attractor. Section IV.D.6 furthermore discussesthe radial modulation effects of the self-consistent interplay ofAE and EPM mode structures and EP transport, which are theanalogs of the modulation interaction of AE with ZS(Sec. IV.C.2) extended to generally include wave-particleresonance effects in the case of PSZS and, in general, caninfluence fine features of the AE abd EPM frequency spectra(Sec. IV.D.3).

More generally, the study of convectively amplified EPMwave packets as solitonlike solutions of a complex NLSEintroduces analogies with research fields other than plasmaphysics (cf. Sec. IV.D.6). These include possible formulationsof fractional-derivative extensions of the NLSE as well as theFokker-Planck equation, based on a first-principle physicsmodel derived from general equations governing the nonlinearevolution of a nonuniform plasma system with wave-particleresonant interactions that are responsible for nonlocal spatio-temporal behavior. Further discussion of general implicationsof the theoretical framework introduced in Sec. IV.A is givenin Sec. IV.E.

# 1. The physics of the collisionless nonlinear beam-plasma system

The temporal evolution of a small cold electron beaminteracting with a plasma in a 1D system was described byO’Neil, Winfrey, and Malmberg (1971). Following thelinear analysis of O’Neil and Malmberg (1968), let usconsider a uniform 1D beam-plasma system, where elec-trons have density n and are Maxwellian, with a thermalspeed $v _ { T }$ significantly lower than the electron beamdrifting speed $v _ { D }$ such that thermal electron Landaudamping is negligible. Beam electrons of density $n _ { B } \ll n$have a Lorentzian distribution with velocity spread $v _ { B } ,$while thermal ions are considered as a fixed neutralizingbackground.

The most unstable wave is a beam mode, which is nearlydegenerate with the Langmuir wave, i.e., $\omega = \omega _ { 0 } + \delta \omega$ and$k = k _ { 0 } + \delta k$ , with $\omega _ { 0 } = \omega _ { p }$ and $k _ { 0 } = \omega _ { p } / v _ { D }$ ¼ þ. More precisely,¼ þintroducing $x = ( \delta k / k _ { 0 } ) ( 2 \ ' n / n _ { B } ) ^ { 1 / 3 } , y = ( \delta \omega / \omega _ { 0 } ) ( 2 \bar { n } / n _ { B } ) ^ { 1 / 3 }$ ,and $s = ( v _ { B } / v _ { D } ) ( 2 n / n _ { B } ) ^ { 1 / 3 }$ Þ ¼ ð Þð Þ, the most unstable mode for$s = 0$ ¼ ðhas $x = 0 , \ y = - 1 / 2 + i \sqrt { 3 } / 2$ and group velocity$\partial \omega / \partial k = ( 2 / 3 ) v _ { D }$ ¼ þ. The half-width Δk of the linear¼ ð Þgrowth rate spectrum is $\Delta k = ( 3 / 2 ) k _ { 0 } ( n _ { B } / 2 n ) ^ { 1 / 3 }$ . For$( n _ { B } / 2 n ) ^ { 1 / 3 } \ll 1$ ¼ ð Þ ð Þ, beam electrons are moving locally over að Þsingle wave with relative velocity $\Delta v \sim ( n _ { B } / n ) ^ { 1 / 3 } v _ { D }$ . Whenðthe wave grows to an amplitude such that $\phi \sim m \Delta v ^ { 2 } / e \sim$$( n _ { B } / n ) ^ { 2 / 3 } { \overline { { m } } } v _ { D } ^ { 2 } / e$ , the wave saturates and starts oscillatingð Þ(O’Neil, Winfrey, and Malmberg, 1971). Meanwhile, thenonlinear evolution takes place in two stages (Shapiro,1963): first, the beam-plasma interaction heats the beam, asthe nonlinear $\Delta v \gtrsim v _ { B } ;$ second, the beam distribution ismodified (flattened by phase mixing) in velocity space bynonlinear interactions.

Following O’Neil, Winfrey, and Malmberg (1971),we consider $\begin{array} { r } { \delta \phi = \delta \phi _ { 0 } ( t ) \exp ( i k _ { 0 } x ) + \mathrm { c . c . } , x = z - v _ { D } t , } \end{array}$ and$\omega _ { 0 } = \omega _ { p } . \mathrm { ~ A ~ }$ ¼ ð Þ ð Þ þ ¼ general direct solution of the Poisson’s equation¼can be obtained assuming that in one wavelength $2 \pi / k _ { 0 }$ thebeam spatial charge is made of $i = 1 , 2 , 3 , . . . , M$ charge sheetslocated at $x _ { j }$ with charge $- 2 \pi e n _ { B } / M k _ { 0 }$ . Thus, recalling thatthe plasma can be treated as a linear dielectric medium andthat the wave is nearly monochromatic and introducing thenormalized quantities $\xi _ { j } ( \tau ) = k _ { 0 } x _ { j } ( t ) , \tau = \omega _ { 0 } t ( n _ { B } / 2 n ) ^ { 1 / 3 }$ ,and $\Phi ( \tau ) = - ( 2 n / n _ { B } ) ^ { 2 / 3 } e \delta \phi _ { 0 } ( t ) / \acute { m } v _ { D } ^ { 2 }$ ,

$$
\dot {\Phi} (\tau) = \frac {- i}{M} \sum_ {j = 1} ^ {M} \exp [ - i \xi_ {j} (\tau) ], \tag {4.114}
$$

$$
\ddot {\xi} _ {j} (\tau) = - i \Phi (\tau) \exp [ i \xi_ {j} (\tau) ] + \text { c.c. }, \tag {4.115}
$$

are, respectively, the evolution equation for $\Phi ( \tau ) =$$\begin{array} { r } { \Phi ( 0 ) \exp \left[ - i \int _ { 0 } ^ { \tau } y ( \tau ^ { \prime } ) d \tau ^ { \prime } \right] } \end{array}$ ð Þ ¼, with y the normalized frequencyð Þ ½ ð Þ variable introduced earlier, and the equation of motion for theelectron beam charge sheets. Equations (4.114) and (4.115)recover the linear dispersion relation $y ^ { 3 } = 1$ for the most¼unstable beam mode in the cold beam case. They describe theearly nonlinear evolution of the most unstable beam-plasmawave under the single-mode assumption. The numericalsolution shows that the fastest growing mode dominates thedynamics and grows until electrons are trapped and beginsloshing back and forth in the wave. Then the wave stopsgrowing and begins oscillating about a mean value due toenergy exchange between electrons and the wave itself. Thisprocess is similar to the oscillatory behavior observed with anexternally launched large amplitude wave (Mazitov, 1965;O’Neil, 1965). Equations (4.114) and (4.115) can be seen as adynamical system and are formally obtained in the frameworkof Hamiltonian system theory (Mynick and Kaufman, 1978;Tennyson, Meiss, and Morrison, 1994; Antoni, Elskens, andEscande, 1998). An interesting aspect of this description isthat it results in a self-consistent Hamiltonian formulation,which is formally equivalent to that of the free-electron laserdynamics (Antoniazzi et al., 2008). Using the same formu-lation, it was recently shown (Carlevaro et al., 2014) that thesuprathermal electron distribution function in the quasista-tionary states (intermediate out-of-equilibrium states) pro-duced by the nonlinear evolution of the beam-plasma systemare accurately predicted by the maximum entropy principleproposed by Lynden-Bell (Lynden-Bell, 1967; Antoni,Elskens, and Escande, 1998).

Momentum and energy conservation can be derived fromEqs. (4.114) and (4.115), respectively, as

$$
| \Phi (\tau) | ^ {2} + \frac {1}{M} \sum_ {j = 1} ^ {M} \dot {\xi} _ {j} (\tau) = 0, \tag {4.116}
$$

$$
\mathbb {R} \mathrm{ey} | \Phi (\tau) | ^ {2} + \frac {1}{4 M} \sum_ {j = 1} ^ {M} \dot {\xi} _ {j} ^ {2} (\tau) = 0, \tag {4.117}
$$

yielding $\mathbb { R } \mathrm { e } y ( \tau ) = ( 1 / 4 ) { \sum _ { j } } \dot { \xi } _ { j } ^ { 2 } ( \tau ) / { \sum _ { j } } \dot { \xi } _ { j } ( \tau )$ . Noting thatImy $\begin{array} { r } { \mathbf { \Psi } ( \tau ) = ( 1 / 2 ) ( d / d \tau ) | \Phi ( \tau ) | ^ { 2 } / | \Phi ( \tau ) | ^ { 2 } } \end{array}$ by definition, the non-ð Þ ¼ ð Þð Þj ð Þj j ð Þjlinear frequency oscillation is always downward as shown byEq. (4.117), and it occurs with a frequency which is twice thatof $| \Phi ( \tau ) |$ oscillations and maximum negative excursionsj ð Þjcorresponding to the minima of fluctuation intensity. Theexcursions of both Rey τ and Imy τ are O 1 as can beð Þestimated from the optimal ordering $\dot { \omega } \sim k _ { 0 } \dot { v } \sim \omega _ { B } ^ { 2 }$ .

On long time scales, the wave cannot be consideredmonochromatic any longer and the total energy dependenceof the particle trapping period causes the particle distributionfunction inside the separatrix to smooth out the increasinglyfiner structures by phase mixing. This is the coarse-graineddistribution function (Sagdeev and Galeev, 1969) and when itis asymptotically formed on long time scales the modeamplitude reaches a steady state (Mazitov, 1965; O’Neil,1965).18 Considering $E _ { z } = E _ { z 0 }$ sin ξ in the wave moving¼frame, the particle motion is described by

$$
\dot {\xi} ^ {2} = (4 \omega_ {B} ^ {2} / \kappa^ {2}) [ 1 - \kappa^ {2} \sin^ {2} (\xi / 2) ], \tag {4.118}
$$

where $\omega _ { B } ^ { 2 } = | e k E _ { z 0 } / m |$ is the trapping frequency of deeply¼ jtrapped particles, $\kappa ^ { 2 } = 2 e E _ { z 0 } / ( k W + e E _ { z 0 } )$ , and W is the total¼ ð þ Þenergy. This is the equation of a nonlinear pendulum with$\kappa ^ { 2 } < 1$ describing rotations, $\kappa ^ { 2 } > 1$ denoting oscillations orlibrations, and $\bar { \kappa } ^ { 2 } = 1$ defining the separatrix. Defining$\Delta W = ( \partial W / \partial v ) \Delta v = \mathrm { c o n s t }$ , the coarse-grained distribution¼ ð Þ ¼function is given by (O’Neil, 1965; Sagdeev and Galeev,1969)

$$
\begin{array}{l} [ f ] = \frac {\oint F _ {0} (v) \Delta v d \xi}{\oint \Delta v d \xi} \\ \simeq F _ {0} (\omega_ {0} / k _ {0}) + \frac {\partial F _ {0} (\omega_ {0} / k _ {0})}{\partial v} \frac {\oint d \xi / k _ {0}}{\oint d \xi / \dot {\xi}}, \tag {4.119} \\ \end{array}
$$

where $[ f ] = ( 2 \pi ) ^ { - 1 } \oint f d \xi$ . For $\kappa ^ { 2 } > 1$ , i.e., for trapped par-½  ¼ ð Þticles, it can be noted that $[ f ] = F _ { 0 } ( \omega _ { 0 } / k _ { 0 } )$ . Thus, the timeasymptotic coarse-grained distribution function takes up theconstant value corresponding to the equilibrium particledistribution at resonance. Meanwhile, for circulating particles,$\kappa ^ { 2 } < 1$ ,

$$
[ f ] = F _ {0} (\omega_ {0} / k _ {0}) + \frac {\partial F _ {0} (\omega_ {0} / k _ {0})}{\partial v} \frac {\pi \omega_ {B} / k _ {0}}{\kappa \mathbb {K} (\kappa)}, \tag {4.120}
$$

with $\mathbb { K } ( \kappa )$ the complete elliptic integral of the first kind.ð ÞNote that the coarse-grained distribution is continuous atthe separatrix $\kappa ^ { 2 } = 1$ but has discontinuous derivatives. The¼flattened coarse-grained particle distribution function in theresonance region explains why the nonlinear oscillationseventually fade away due to phase mixing. This is exactlythe same time asymptotic state reached when a large ampli-tude plasma wave is externally driven at a fluctuation levelcorresponding to $\omega _ { B } \gg \gamma _ { L }$ , i.e., the Landau damping due toresonant wave-particle interactions (Mazitov, 1965; O’Neil,1965). The main difference is in the relative value offluctuation amplitude oscillations. In the case of a largeamplitude wave, the amplitude undergoes small oscillationsabout an essentially constant value. Meanwhile, for the beam-plasma system, the amplitude is fluctuating by an O 1ð Þquantity about the mean value as the system evolves fromthe initial exponential growth, with $\omega _ { B } \ll \gamma _ { L }$ , to the saturationphase, with $\omega _ { B } \sim \gamma _ { L }$ (Onishchenko et al., 1970a, 1970b;O’Neil, Winfrey, and Malmberg, 1971; Shapiro andShevchenko, 1971; O’Neil and Winfrey, 1972). After resonantelectrons get trapped and begin sloshing back and forth in thewave, O 1 amplitude oscillations at $\omega _ { B }$ and harmonicseventually fade away with the wave amplitude reaching aconstant level at $\omega _ { B } \simeq 3 \gamma _ { L }$ (Levin et al., 1972).

A different approach to the beam-plasma problem wasgiven by Al’tshul’ and Karpman (1965) based on the generalsolution of the nonlinear Poisson equation

$$
E _ {k z} = - \frac {4 \pi}{k} i \delta \hat {\varrho} _ {k} = \frac {4 \pi}{k} i e \int d v \delta f _ {k}, \tag {4.121}
$$

with $\delta f _ { k }$ obtained from the Vlasov equation

$$
(\partial_ {t} + i k v) \delta f _ {k} = - \frac {e}{m} \sum_ {q} i (k - q) \delta \phi_ {k - q} \frac {\partial}{\partial v} f _ {q}, \tag {4.122}
$$

solved for assuming a monochromatic wave. This approach isrelevant for the issues dealt with in Secs. IV.D.2–IV.D.7 and isvalid in the early nonlinear saturation phase. Furthermore, ittouches important aspects of the theory of nonlinearoscillations in collisionless plasmas. Here we sketch itsderivations and summarize the main results. Recalling thatthe thermal plasma is a linear dielectric medium and ω$\omega _ { k _ { 0 } } + i \partial _ { t }$ for a nearly monochromatic wave, $( \omega _ { k _ { 0 } } , k _ { 0 } ) =$$\left( \omega _ { p } , k _ { 0 } \right)$ , Eq. (4.121) can be cast as

$$
\frac {2}{\omega_ {p}} \frac {\partial}{\partial t} \delta \phi_ {k _ {0}} = \frac {4 \pi}{k _ {0} ^ {2}} i e \int d v \delta f _ {E k _ {0}}, \tag {4.123}
$$

where ${ \sim } e ^ { - i \omega _ { p } t }$ time dependences are extracted, and the sub-script E stands for energetic beam electrons (cf. Sec. II.E) andis dropped in the following for simplicity of notation.Introducing the standard definition

$$
\delta f _ {k} (t) = \int_ {- \infty} ^ {+ \infty} e ^ {- i \omega t} \delta \hat {f} _ {k} (\omega) d \omega , \tag {4.124}
$$

$$
\delta \hat {f} _ {k} (\omega) = \frac {1}{2 \pi} \int_ {0} ^ {+ \infty} e ^ {i \omega t} \delta f _ {k} (t) d t
$$

for the Laplace transform, the solution of Eq. (4.122) for$k = 0$ is readily obtained as

$$
\begin{array}{l} \hat {f} _ {0} (\omega) = \frac {i}{2 \pi \omega} F _ {0} + \frac {e}{m} \frac {k _ {0}}{\omega} \int_ {- \infty} ^ {+ \infty} \left[ \delta \hat {\phi} _ {k _ {0}} \left(\omega^ {\prime}\right) \frac {\partial}{\partial v} \delta \hat {f} _ {- k _ {0}} \left(\omega - \omega^ {\prime}\right) \right. \\ \left. - \delta \hat {\phi} _ {- k _ {0}} (\omega^ {\prime}) \frac {\partial}{\partial v} \delta \hat {f} _ {k _ {0}} (\omega - \omega^ {\prime}) \right] d \omega^ {\prime}. \tag {4.125} \\ \end{array}
$$

Meanwhile, assuming vanishing initial conditions for $\delta f _ { k _ { 0 } }$ and$u \equiv v - \omega _ { p } / k _ { 0 } .$ ,

$$
\delta \hat {f} _ {k _ {0}} (\omega) = \frac {e}{m} \frac {k _ {0}}{\omega - k _ {0} u} \int_ {- \infty} ^ {+ \infty} \delta \hat {\phi} _ {k 0} (\omega^ {\prime}) \frac {\partial}{\partial u} \hat {f} _ {0} (\omega - \omega^ {\prime}) d \omega^ {\prime}. \tag {4.126}
$$

By direct substitution of Eq. (4.126) into Eqs. (4.123) and(4.125), one readily obtains, respectively,

$$
\begin{array}{l} \frac {2}{\omega_ {p}} \frac {\partial}{\partial t} \delta \phi_ {k _ {0}} = \frac {\omega_ {p} ^ {2}}{n k _ {0}} i \int d v \iint_ {- \infty} ^ {+ \infty} e ^ {- i \omega t} \frac {\delta \hat {\phi} _ {k 0} (\omega^ {\prime})}{\omega - k _ {0} u} \\ \times \frac {\partial}{\partial u} \hat {f} _ {0} (\omega - \omega^ {\prime}) d \omega d \omega^ {\prime}, \tag {4.127} \\ \end{array}
$$

$$
\begin{array}{l} \hat {f} _ {0} (\omega) = \frac {i}{2 \pi \omega} F _ {0} \\ - \frac {e ^ {2}}{m ^ {2}} \frac {k _ {0} ^ {2}}{\omega} \iint_ {- \infty} ^ {+ \infty} \left[ \delta \hat {\phi} _ {k _ {0}} (\omega^ {\prime}) \delta \hat {\phi} _ {- k _ {0}} (\omega^ {\prime \prime}) \right. \\ \times \frac {\partial}{\partial u} \left(\frac {1}{\omega - \omega^ {\prime} + k _ {0} u} \frac {\partial}{\partial u} \hat {f} _ {0} (\omega - \omega^ {\prime} - \omega^ {\prime \prime})\right) \\ + \delta \hat {\phi} _ {- k _ {0}} (\omega^ {\prime}) \delta \hat {\phi} _ {k _ {0}} (\omega^ {\prime \prime}) \\ \left. \times \frac {\partial}{\partial u} \left(\frac {1}{\omega - \omega^ {\prime} - k _ {0} u} \frac {\partial}{\partial u} \hat {f} _ {0} \left(\omega - \omega^ {\prime} - \omega^ {\prime \prime}\right)\right) \right] d \omega^ {\prime} d \omega^ {\prime \prime}. \tag {4.128} \\ \end{array}
$$

This last equation is the analog of the Dyson’s equation [see,e.g., Kaku (1993)] in quantum field theory as noted byAl’tshul’ and Karpman (1965). The physics processesdescribed by Eqs. (4.127) and (4.128) are schematicallydepicted in Fig. 1. When Eq. (4.128) is solved by formalexpansion in the field amplitudes, the lowest order solution is$\hat { f } _ { 0 } ( \omega ) = i F _ { 0 } / ( 2 \pi \omega )$ . Assuming that

$$
\delta \hat {\phi} _ {k _ {0}} (\omega) = \frac {i}{2 \pi} \frac {\delta \phi_ {k _ {0}}}{\omega - \omega_ {k _ {0}}}, \tag {4.129}
$$

with $\delta \phi _ { k _ { 0 } }$ being the $k _ { 0 }$ field in the linear approximation, thesubsequent steps in the iterative solution of the $\mathrm {  { ~ \hat { ~ } { ~ D ~ y s o n ~ } ^ { * } } }$equation (4.128) will have a second order pole at $\omega = 0 ,$ ,¼corresponding to a secular term ∝ t in the t representation andto the second order diagram in Fig. 1(b), etc. Similarly, in thesolution of Eq. (4.127), a second order pole at $\omega = \omega _ { k _ { 0 } }$ in the¼nonlinear expression on the right-hand side corresponds to asecular term $\mathbf { \nabla } \times t \exp ( - i \omega _ { k _ { 0 } } t )$ , etc. Even accounting for acomplex frequency $\omega _ { k _ { 0 } }$ Þwould replace the secular terms ∝ $t ^ { \ell }$with terms $\propto ( \mathbb { R } \mathrm { e } \omega _ { k _ { 0 } } / \mathbb { I } \mathrm { m } \omega _ { k _ { 0 } } ) ^ { \ell } \gg 1$ (Montgomery, 1963;ð  ÞAl’tshul’ and Karpman, 1965). For this reason, it is crucialto take into account all terms in the Dyson series as shown inFig. 1 (c) bottom frame. In general, Eqs. (4.127) and (4.128)can be written for a generic fluctuation spectrum of waves with$| \mathbb { I } \mathrm { m } \omega _ { k _ { 0 } } / \mathbb { R } \mathrm { e } \omega _ { k _ { 0 } } | \ll 1$ assuming that the evolution of the fluc-j jtuating fields is dominated by the nonlinear modification of$\hat { \ b { f } } _ { 0 } ( \omega )$ , Eq. (4.128), rather than by the generation of nonlinearð Þharmonics in the fields and the distribution function. For thecase of many waves with overlapping resonances, Al’tshul’ andKarpman (1965) have demonstrated that Eqs. (4.127) and(4.128) reduce to the well-known quasilinear limit (Vedenov,Velikhov, and Sagdeev, 1961; Drummond and Pines, 1962). Inthis sense, they can be referred to as generalized quasilinearequations (Galeev, Karpman, and Sagdeev, 1965). Meanwhile,in the case of a nearly monochromatic wave with constantamplitude in time, Eq. (4.129), Al’tshul’ and Karpman (1965)showed that Eq. (4.128) admits a solution which oscillatesaround the coarse-grained distribution in the resonant region,with a frequency spectrum given by the wave-particle trappingfrequency $\omega _ { B }$ and harmonics. More specifically,

![](images/39fe5a1a880bdf0ac114156ada038f9533d98fd803b24c36a9ac76428714a123.jpg)


![](images/5f6810bc94b7ac38bff4e28fd7660c71af86df089da9bfe350b4026978075772.jpg)


![](images/e0358c962c60de7bf40962ea2ec2792d559e3b59e790fa574905f5beefc76086.jpg)



FIG. 1. (a) The generation of the distribution $\delta f _ { k }$ due to the interaction of $f _ { 0 }$ with the field $\delta \phi _ { k }$ , corresponding to the solution ofEq. (4.126). (b) Nonlinear distortion of $f _ { 0 }$ due to emission and absorption of the field $\delta \phi _ { k }$ . (c) The process is defined in the top frame,while the solution of the Dyson equation (4.128) corresponds to the summation of all terms in the Dyson series (bottom) (Al’tshul’ andKarpman, 1965).


$$
\begin{array}{l} F _ {0} (u, t) = F _ {0} (0) + \frac {\alpha}{k _ {0}} \sum_ {\ell = 0} ^ {\infty} \frac {\beta_ {\ell}}{(2 \ell + 1)} \frac {d}{d u} \psi_ {\ell} \left(\frac {k _ {0} u}{\alpha}\right) \\ \times \left[ 1 - \cos \left(\sqrt {2 \ell + 1} \alpha t\right) \right], \tag {4.130} \\ \end{array}
$$

with the notation $\alpha ^ { 2 } \equiv \sqrt { 2 } | e k _ { 0 } E _ { k _ { 0 } } / m | = \sqrt { 2 } \omega _ { B } ^ { 2 } , x = k _ { 0 } u / \alpha ,$and $\psi _ { \ell } ( x ) \equiv ( 2 ^ { \ell } \ell ! \pi ^ { 1 / 2 } ) ^ { - 1 / 2 } e ^ { - x ^ { 2 } / 2 } H _ { \ell } ( x )$ with $H _ { \ell } ( x )$ theð Þ ð ÞHermite polynomials, and $\begin{array} { r } { \beta _ { \ell } \equiv \int _ { - \infty } ^ { \infty } [ d F _ { 0 } ( 0 ) / d x ] \psi _ { \ell } ( x ) d x . } \end{array}$½ ð Þ  ð ÞNote that Eq. (4.130) describes the oscillations of particlestrapped in the wave, which, however, do not decay in time asexpected from phase mixing. It was pointed out by O’Neil(1965) that this is due to the assumption of the negligibleharmonic generation at $k = \ell k _ { 0 } \ ( \ell \geq 2 )$ in both $\delta \phi _ { k }$ and $\delta f _ { k }$ ,¼ ð Þwhich breaks down on long time scales.

# 2. The nonlinear beam-plasma system with sources and collisions

In a series of papers in the 1990s, Berk and Breizman(1990a, 1990b, 1990c) reconsidered the nonlinear beam-plasma problem (cf. Sec. IV.D.1) including sources andcollisions and applied it to the description of nonlineardynamics of AEs near marginal stability. In this case (Berkand Breizman, 1990a), the coarse-grained distribution func-tion, Eq. (4.119), maintains a residual slope (Zakharov andKarpman, 1962) inside the separatrix including the phasespace of wave-trapped resonant particles, so that a steady statecan be reached when the residual nonlinear drive balances thebackground dissipation. The extension of this analysis toelectrostatic waves in a plasma slab with a sheared equilibriummagnetic field $B _ { 0 } ,$ destabilized by an EP beam with a spatialgradient transverse to $B _ { 0 } .$ , was discussed by Berk andBreizman (1990b). Meanwhile, Berk and Breizman (1990c)further extended the same approach to AEs destabilized bynonuniform EP sources. Assumptions of these analysesgenerally involve (i) one single low-amplitude wave, suchthat mode structures can be neglected,19 (ii) finite backgrounddissipation independent of the finite-amplitude wave, and(iii) wave dispersiveness set by the background plasma andindependent of the EP dynamics.

# a. Steady-state saturation of the collisional beam-plasma system

A steady-state saturation level is reached when backgrounddissipation balances wave drive reduced by nonlinear inter-actions (cf. Sec. IV.D.1), i.e.,

$$
\begin{array}{l} \frac {d}{d t} T = \frac {n m}{2} \int d v v ^ {2} \frac {\partial}{\partial t} [ f ] \simeq \frac {n m}{2} \frac {\omega_ {0} ^ {2}}{k _ {0} ^ {2}} \int d v \frac {\partial}{\partial t} [ f ] \\ = - 2 \gamma_ {d} \mathcal {W}. \tag {4.131} \\ \end{array}
$$

With a source term $Q ( v )$ and particle annihilation at a rate$\nu ( v )$ ð Þ, the Vlasov equation is

$$
\partial_ {t} f + v \partial_ {x} f + \dot {v} \partial_ {v} f = - \nu (v) f + Q (v). \tag {4.132}
$$

For $\nu \ll \omega _ { B } ,$ the lowest order time asymptotic f is still given½ by the coarse-grained distribution function, Eqs. (4.119) and(4.120), which is readily obtained with $F _ { 0 } ( v ) = Q ( v ) / \nu ( v )$ .At next order in $\nu / \omega _ { B } ,$ ð Þ ¼ ð Þ ð Þ, the small but finite residual slopewithin the wave-particle trapping region maintains a residualdrive with respect to the linear expression $( d T / d t ) _ { L }$ , which isgiven by (Berk and Breizman, 1990a)

$$
d T / d t = 1. 9 (\nu / \omega_ {B}) (d T / d t) _ {L}. \tag {4.133}
$$

Thus, noting $( d T / d t ) _ { L } = - 2 \gamma _ { L } \mathcal { W } _ { : }$ , Eqs. (4.131) and (4.133)ð Þ ¼readily yield the saturation level $\omega _ { B } \simeq 1 . 9 ( \nu / \gamma _ { d } ) \gamma _ { L }$ .

ð ÞIn order to emulate a beam slowing down, Berk andBreizman (1990a) also considered the case of a source atfixed velocity $v _ { 0 }$ and particle drag

$$
\begin{array}{l} \partial_ {t} f + v \partial_ {x} f + \dot {v} \partial_ {v} f = - \nu (v) f + Q _ {0} \delta (v - v _ {0}) \\ + a \partial_ {v} f. \tag {4.134} \\ \end{array}
$$

Denoting the Heaviside step function as H, the correspondingequilibrium steady-state solution is $F _ { 0 } = \left( Q _ { 0 } / a \right) \times$$\exp [ ( \nu / a ) ( v - v _ { 0 } ) ] H ( v _ { 0 } - v )$ ¼ ð Þ, which again yields the lowest½ð Þð Þ ð Þorder time asymptotic f in terms of the coarse-grained½ distribution function given by Eqs. (4.119) and (4.120). For$\omega _ { B } ^ { 2 } > k a , \mathrm { i . e . }$ , for a sufficiently large perturbation, the rate atwhich particles cross a separatrix width in velocity spacebecause of drag is $\nu _ { \mathrm { e f f } } = k a \omega _ { B } ^ { - 1 } \sim \nu ( \omega / \omega _ { B } )$ . Thus, $\omega _ { B } >$$\nu _ { \mathrm { e f f } } \gg \nu$ ¼ ð Þand for adiabatically growing wave amplitude trap-ping regions cannot be filled by drag, so that the distributionfunction eventually vanishes because of particle annihilation.In this scenario, a discontinuity is expected in the particledistribution function near the separatrix and the residualnonlinear drive is enhanced

$$
d T / d t = (1 6 / \pi^ {2}) (\nu_ {\mathrm{eff}} ^ {2} / \nu^ {2}) (\nu / \omega_ {B}) (d T / d t) _ {L}. \tag {4.135}
$$

Using this expression, the steady-state saturation level can becomputed as for Eqs. (4.131) and (4.133).

In a more realistic description with sources and sinks, theVlasov equation is (Berk and Breizman, 1990b)

$$
\begin{array}{l} d _ {t} f = \nu_ {d} \partial_ {\lambda} (1 - \lambda^ {2}) \partial_ {\lambda} f + (\nu / v ^ {2}) \partial_ {v} [ (v ^ {3} + v _ {c} ^ {3}) f ] \\ + (4 \pi v _ {0} ^ {2}) ^ {- 2} Q \delta (v - v _ {0}), \tag {4.136} \\ \end{array}
$$

where the term ∝ $\nu _ { d }$ on the right-hand side accounts for pitchangle scattering, with $\lambda = \pmb { \nu } \cdot \pmb { B } _ { 0 } / v B _ { 0 }$ . Depending on therelative ordering of ν and $\nu _ { d } ,$ , three different regimes can beidentified: (i) $\nu _ { d } ( \omega ^ { 2 } / \omega _ { B } ^ { 2 } ) \ll \nu ,$ , where particles slow downð Þcompletely, without appreciable pitch angle scattering;(ii) $\nu _ { d } ( \omega / \omega _ { B } ) \ll \nu < \nu _ { d } ( \omega ^ { 2 } / \omega _ { B } ^ { 2 } )$ , where particles slow downð Þ ð Þone separatrix width without appreciable diffusion; and(iii) $\nu \ll \nu _ { d } ( \omega / \omega _ { B } )$ , where particles are pitch angle scatteredð Þbefore they slow down one separatrix width. The regime to beexpected in fusion plasmas is (iii), for which the residualnonlinear drive, with $\nu _ { \mathrm { e f f } } = \nu _ { d } ( \omega ^ { 2 } / \omega _ { B } ^ { 2 } ) \ll \omega _ { B }$ , is given by¼(Berk and Breizman, 1990b)

$$
d T / d t \sim (\nu_ {\text { eff }} / \omega_ {B}) (d T / d t) _ {L}, \tag {4.137}
$$

which with the help of Eq. (4.131) yields the respectivesaturation level.

b. Collisional beam-plasma system with periodic and chaoticpulsations

Steady-state solutions with constant amplitude are not theonly possibility for nonlinear dynamics of the beam-plasmasystem. Different scenarios are possible depending on therelative ordering of $\gamma _ { L } , \ \nu _ { \mathrm { e f f } } \sim \nu _ { d } ( \omega ^ { 2 } / \omega _ { B } ^ { 2 } )$ , and $\gamma _ { d }$ (Berk,ð ÞBreizman, and Ye, 1992a; Breizman, Berk, and Ye, 1993).In Sec. IV.D.1, it was shown that in a region of width $\Delta v \sim$$\omega _ { B } / k _ { 0 }$ near an isolated resonance a finite-amplitude waveeventually yields to flattening of the coarse-grained distribu-tion function by phase mixing. Meanwhile, the distributionfunction is reconstructed at a rate $\nu _ { \mathrm { e f f } }$ , while energy isdissipated at a rate $\gamma _ { d } .$ . Thus, for $\gamma _ { d } < \nu _ { \mathrm { e f f } } ,$ , the predictedsteady-state level trapping frequency is larger than the lineardrive $\omega _ { B } \sim \gamma _ { L } \nu _ { \mathrm { e f f } } / \gamma _ { d }$ and steady-state solutions can be sus-tained (cf. Sec. IV.D.2.a). Conversely, for $\gamma _ { d } > \nu _ { \mathrm { e f f } } ,$ thebackground distribution is not effectively reconstructed andafter saturation at $\omega _ { B } \sim \gamma _ { L }$ (cf. Sec. IV.D.1) the modeamplitude decays at rate $\gamma _ { d } ,$ so that fluctuation bursting canbe expected. The typical interval between bursts scales as${ \sim } 1 / \nu _ { \mathrm { e f f } } .$ . Meanwhile, the transition between steady-state andbursting behaviors takes place when $\omega _ { B } \sim \gamma _ { L }$ and $\nu _ { \mathrm { e f f } } =$$\nu _ { \mathrm { e f f } 0 } = \nu _ { d } \omega ^ { 2 } / \gamma _ { L } ^ { 2 } \simeq \gamma _ { d }$ ¼(Berk, Breizman, and Ye, 1992a;

Breizman, Berk, and Ye, 1993). Numerical particle-in-cell(PIC) simulations of a single Langmuir wave excited by aninverted gradient $F _ { 0 } ( v ) = Q ( v ) / \nu ( v )$ confirm analytical pre-ð Þ ¼ ð Þ ð Þdictions about bursting versus steady-state saturation for thebump-on-tail problem (Berk, Breizman, and Pekker, 1995).

Changing the externally imposed dissipation for fixed $\gamma _ { L }$changes the qualitative features of numerical solutions of theVlasov-Poisson system obtained for a monochromatic wave(Berk, Breizman, and Pekker, 1996). In particular, $\omega _ { B } =$$\alpha ( \gamma _ { L } - \gamma _ { d } )$ ¼at the maximum oscillation amplitude, with αð Þvarying from $\alpha = 3 . 2$ to 2.9 when $\gamma _ { d } / \gamma _ { L }$ is varied from$\gamma _ { d } / \gamma _ { L } = 0$ ¼to 0.6. More importantly, however, when$\gamma \equiv \gamma _ { L } - \gamma _ { d }$ is reduced to a sufficiently low level, theamplitude of the system oscillates rather than decays at arate ${ \sim } \gamma _ { d }$ after reaching the peak amplitude at $\omega _ { B } \sim \gamma$ . Toinvestigate this phenomenology near marginal stability, thePoisson’s equation (4.121) can be replaced by (Berk,Breizman, and Pekker, 1996)

$$
\partial_ {t} E _ {k z} = 4 \pi e \int d v v \delta f _ {k} - \gamma_ {d} E _ {k z}, \tag {4.138}
$$

in order to introduce an imposed extrinsic damping.Equation (4.138) can be reduced to

$$
\frac {2}{\omega_ {p}} \frac {\partial}{\partial t} \delta \phi_ {k _ {0}} = \frac {4 \pi}{k _ {0} ^ {2}} i e \int d v \delta f _ {E k _ {0}} - \frac {2 \gamma_ {d}}{\omega_ {p}} \delta \phi_ {k _ {0}}, \tag {4.139}
$$

i.e., Eq. (4.123) adding an ad hoc background dissipation.Meanwhile, the Vlasov equation (4.122) is modified toaccount for source, sink, and collision terms on the right-hand side in the form of one of the models discussedpreviously, e.g., Eq. (4.132). Introducing $E = E _ { 0 } ( t )$ cos ξ with$\xi = k _ { 0 } z - \omega _ { p } t = k _ { 0 } x$ ¼ ð Þ(cf. Sec. IV.D.1), and dropping sub-¼scripts $k _ { 0 }$ ¼and E in Eq. (4.139), the solution of Eq. (4.132) canbe cast as

$$
f = f _ {0} + \sum_ {n = 1} ^ {\infty} \delta f _ {n} e ^ {i n \xi} + \text { c.c. }, \tag {4.140}
$$

$$
\partial_ {t} f _ {0} + \nu f _ {0} = Q (v) - \omega_ {B} ^ {2} (t) \partial_ {u} \mathbb {R e} \delta f _ {1}, \tag {4.141}
$$

$$
\partial_ {t} \delta f _ {1} + i u \delta f _ {1} + \nu \delta f _ {1} = - (1 / 2) \omega_ {B} ^ {2} (t) \partial_ {u} (f _ {0} + \delta f _ {2}), \tag {4.142}
$$

etc. Here $\omega _ { B } ^ { 2 } ( t ) = e k _ { 0 } E _ { 0 } ( t ) / m$ and $u = k _ { 0 } v - \omega _ { p }$ , whileð Þ ¼Eq. (4.139) becomes

$$
\frac {d}{d t} \omega_ {B} ^ {2} = - \frac {\omega_ {p} ^ {2}}{n _ {0}} \frac {\omega_ {0}}{k _ {0}} \int_ {- \infty} ^ {\infty} \mathbb {R e} \delta f _ {1} d u - \gamma_ {d} \omega_ {B} ^ {2}. \tag {4.143}
$$

For monochromatic fluctuations (dropping $\delta f _ { 2 } ) ,$Eqs. (4.141)–(4.143) are the t representation ofEqs. (4.126)–(4.129) with the addition of finite $\nu , \ Q ,$ and$\gamma _ { d } .$ . Near marginal stability $f _ { 0 } = F _ { 0 } + \delta f _ { 0 } ,$ , with $F _ { 0 } =$$Q ( v ) / \nu ( v )$ ¼ þ ¼, and the problem can be solved iteratively withð Þ ð Þa perturbative asymptotic expansion based on the ordering$\gamma \equiv \gamma _ { L } - \gamma _ { d } \sim \nu \sim | u | \ll \gamma _ { L }$ and expansion parameter $\omega _ { B } ^ { 2 } / \nu ^ { 2 } \sim$$\omega _ { B } ^ { 2 } / u ^ { 2 } \sim \omega _ { B } ^ { 2 } / \gamma ^ { 2 } \sim ( \gamma / \gamma _ { L } ) ^ { 1 / 2 }$ , which applies for $\omega _ { B } t \ll 1$ð Þ(Berk, Breizman, and Pekker, 1996). The iterative solutioncorresponds to

$$
\delta f _ {0} = - \int_ {0} ^ {t} e ^ {- \nu (t - t _ {1})} \omega_ {B} ^ {2} (t _ {1}) \partial_ {u} \mathbb {R e} (\delta f _ {1 L} + \dots) d t _ {1}, \tag {4.144}
$$

$$
\delta f _ {1} = - (1 / 2) \int_ {0} ^ {t} e ^ {- (\nu + i u) (t - t _ {1})} \omega_ {B} ^ {2} (t _ {1}) \partial_ {u} f _ {0} d t _ {1},
$$

where $\delta f _ { 1 L }$ is the linearized form of $\delta f _ { 1 }$ obtained for$f _ { 0 } \to F _ { 0 } = Q ( v ) / \nu ( v )$ . Introducing $\tau = ( \gamma _ { L } - \gamma _ { d } ) t , \hat { \nu } =$$\nu / ( \gamma _ { L } - \gamma _ { d } )$ ð, and $A ( \tau ) = ( \omega _ { B } ^ { 2 } / \gamma ^ { 2 } ) \gamma _ { L } ^ { 1 / 2 } / \gamma ^ { 1 / 2 }$ ¼ ð Þ ¼, the validity limitsð Þ ð Þ ¼ ð Þof the asymptotic analysis impose $\tau \ll ( \gamma / \gamma _ { L } ) ^ { - 1 / 4 }$ (from$\omega _ { B } t \ll 1 )$ and $A \sim \hat { \nu } \sim 1$ ð Þ. Meanwhile, the iterative solutionof Eqs. (4.143) and (4.144) yields

$$
\begin{array}{l} \frac {d}{d \tau} A = A - \frac {1}{2} \int_ {0} ^ {\tau / 2} z ^ {2} A (\tau - z) d z \\ \times \int_ {0} ^ {\tau - 2 z} A (\tau - z - x) A (\tau - 2 z - x) e ^ {- \hat {\nu} (2 z + x)} d x. \tag {4.145} \\ \end{array}
$$

Here the occurrence of the secular term $\propto z ^ { 2 }$ in the normalizedtime variable is due to the truncation of the Dyson series(cf. Fig. 1), as discussed below Eq. (4.129). Equation (4.145)admits a fixed point solution $A _ { 0 } = 2 \sqrt { 2 } \hat { \nu } ^ { 2 }$ which is stable for$\hat { \nu } > \hat { \nu } _ { c r } \simeq 4 . 3 8$ . For $\hat { \nu } < \hat { \nu } _ { c r } , \ A ( \tau )$ first oscillates and forð Þfurther decreasing νˆ it loses the periodic behavior, enteringa chaotic regime (Breizman et al., 1997). Meanwhile, forsufficiently low values of νˆ the system exhibits a finite timesingularity which is unphysical and again due to the truncationof the Dyson series.

The work of Berk, Breizman, and Pekker (1996) wasgeneralized by Breizman et al. (1997) [see also Berk,Breizman, and Pekker (1997)] to the generic case of weaklyunstable modes excited by resonant wave-particle inter-actions, for which

$$
\begin{array}{l} \frac {d}{d \tau} A = A - e ^ {i \phi} \int_ {0} ^ {\tau / 2} z ^ {2} A (\tau - z) d z \\ \times \int_ {0} ^ {\tau - 2 z} A (\tau - z - x) A ^ {*} (\tau - 2 z - x) e ^ {- \hat {\nu} (2 z + x)} d x. \tag {4.146} \\ \end{array}
$$

Here the factor $e ^ { i \phi }$ depends on the linear physics of theunderlying mode. Breizman et al. (1997) also investigated theeffect of replacing the source or collisional terms $- \nu ( f - F _ { 0 } )$and $F _ { 0 } = { Q ( v ) } / { \nu ( v ) }$ ð Þwith a diffusivelike collision operator$\nu _ { \mathrm { e f f } } ^ { 3 } ( \partial ^ { 2 } / \partial \Omega ^ { 2 } ) ( f - \dot { F _ { 0 } } )$ , with $\Omega = \dot { \xi } = \partial H / \partial I$ and $( I , \xi )$ theaction-angle coordinates of the relevant wave-particle reso-nance. Thus, $\exp [ - \hat { \nu } ( 2 z + x ) ]$ in Eq. (4.146) is replaced by$\exp [ - \hat { \nu } ^ { 3 } z ^ { 2 } ( 2 z / 3 + \stackrel { . } { x } ) ]$ ð þwith $\hat { \nu } = \nu _ { \mathrm { e f f } } / \gamma ,$ , yielding

$$
\begin{array}{l} \frac {d}{d \tau} A = A - e ^ {i \phi} \int_ {0} ^ {\tau / 2} z ^ {2} A (\tau - z) d z \\ \times \int_ {0} ^ {\tau - 2 z} A (\tau - z - x) A ^ {*} (\tau - 2 z - x) e ^ {- \hat {\nu} ^ {3} z ^ {2} (2 z / 3 + x)} d x. \tag {4.147} \\ \end{array}
$$

Similar to Eq. (4.145), Eqs. (4.146) and (4.147) also admit afixed point for $\hat { \nu } > \hat { \nu } _ { c r } . \mathrm { A t } \hat { \nu } = \hat { \nu } _ { c r }$ a first bifurcation occursand $A ( \tau )$ ¼has a solution in the form of a limit cycle, which thenð Þgoes through subsequent period doubling bifurcations for

further decreasing νˆ and eventually becomes chaotic(Breizman et al., 1997; Fasoli et al., 1998; Heeter, Fasoli,and Sharapov, 2000). In the case of Eq. (4.147), $\hat { \nu } _ { c r } \simeq 2 . 0 5$ for$\vert \phi \vert \ll 1$ (Breizman et al., 1997).

jSystematic numerical investigations of the Vlasov-Poissonsystem were carried out (Vann et al., 2003; Vann, Dendy, andGryaznevich, 2005; Lesur, Idomura, and Garbet, 2009) inorder to characterize the fully nonlinear solutions ofEq. (4.138) and of the Vlasov equation for monochromaticwaves with different source, sink, and collisionality models. Inparticular, Lesur, Idomura, and Garbet (2009) and morerecently Lesur and Idomura (2012) adopted a model collisionterm in the form of Eq. (4.132) and carefully discussed thevalidity limits of the aforementioned analytical works com-paring where appropriate fully nonlinear solutions withanalytic ones. It was shown that there are conditions wherethe thermal plasma does not respond as a linear dielectricmedium, e.g., when the resonance involves a finite amount ofthermal electrons. The bifurcation diagram in the $( \gamma _ { d } , \nu )$ð Þparameter space, similar to that discussed by Vann et al.(2003), confirms that at fixed $\gamma _ { d }$ and for decreasing values of νnumerical solutions are damped, converge to a steady state(cf. Sec. IV.D.2.a), are periodic, or chaotic, or characterized byfrequency sweeping phase-space structures. This latterbehavior is discussed in Sec. IV.D.2.c and corresponds tothe parameter regime, where the analytic solutions ofEqs. (4.145)–(4.147) exhibit finite time singularity.Furthermore, Lesur, Idomura, and Garbet (2009) demonstratedthe existence of subcritical states, consistent with formernumerical results that nonlinear excitation of phase-spacestructures is possible if fluctuation is initialized at sufficientlylarge amplitude, $\omega _ { B } ^ { 2 } \sim ( \nu + \gamma ) ^ { 5 / 2 } ( \gamma _ { L } ) ^ { - 1 / 2 }$ (Berk et al., 1999).ð þ Þ ð ÞMetastable kinetic modes were also investigated by Nguyen,Lütjens et al. (2010), where it was shown that purely nonlinearsteady-state regimes are found by numerical simulations,when the nonlinear reduction of the resonant damping ratedue to thermal plasma is larger than the correspondingreduction of the EP drive. Such processes may be relevantfor BAE nonlinear dynamics, for which purely nonlinearsteady-state regimes could exist for typical tokamak equilib-rium conditions (Nguyen, Garbet et al., 2010). Nonlinearinstabilities of phase-space structures in both marginallyunstable and linearly stable (subcritical) regimes were recentlydiscussed by Lesur and Diamond (2013).

# c. Nonlinear dynamics of phase-space holes and clumps

For sufficiently small νˆ, Eqs. (4.146) and (4.147) exhibitthe same finite time singularity of Eq. (4.145) due to theunphysical truncation of the Dyson series (cf. Fig. 1). Thisbehavior suggests the existence of a fourth dynamic regimeof Eqs. (4.145)–(4.147), in addition to steady-state(cf. Sec. IV.D.2.a), periodic, and chaotic regimes(cf. Sec. IV.D.2.b). It was investigated by numerically solvingEq. (4.139) and the Vlasov equation with a variety of source,sink, and collision models (Berk, Breizman, and Pekker,1997; Berk, Breizman, and Petiashvili, 1997; Breizmanet al., 1997; Berk et al., 1999). In particular, it was foundthat numerical solutions are characterized by the formation ofpairs of phase-space holes (Berk, Nielson, and Roberts, 1970;

Dupree, 1982; Berman, Tetreault, and Dupree, 1983;Tetreault, 1983) and clumps (Dupree, 1970, 1972, 1982;Berman, Tetreault, and Dupree, 1983; Tetreault, 1983).After formation, holes and clumps move away from theoriginal resonance in velocity space, corresponding to energyextraction from the particle distribution function and to,respectively, upward (hole) and downward (clump) frequencysweeping phase-space structures, which can be viewed asBernstein-Greene-Kruskal (BGK) modes (Bernstein, Greene,and Kruskal, 1957). Since the work by Breizman et al. (1997),the steady-state, periodic, and chaotic regimes of the solutionof the Vlasov-Poisson system are referred to as “soft” non-linear behavior, to discriminate them from the “hard” non-linear regime where hole and clump structures are formed. Thedefinition of a hard nonlinear regime is justified by noting thatfor fixed $\nu _ { \mathrm { e f f } }$ sufficiently low νˆ can be achieved for sufficientlystrong net drive $\gamma = \gamma _ { L } - \gamma _ { d } .$ In the work by Berk et al. (1999),¼it was noted that this hard regime is not observed for$\gamma _ { d } / \gamma _ { L } \lesssim 0 . 4$ . On the other hand, Lesur, Idomura, andGarbet (2009) showed that frequency chirping is observedin numerical simulations for $\gamma _ { d } / \gamma _ { L }$ as low as $\gamma _ { d } / \gamma _ { L } = 0 . 2$ . In¼fact, Lilley and Nyqvist (2014) recently demonstrated thatholes and clumps may be generated with any small amount ofbackground dissipation, provided that a phase-space plateau isformed by phase mixing and dissipative damping of anunstable kinetic resonance. More precisely, in this case holesand clumps are negative energy waves that grow because ofbackground dissipation.

Equations (4.141)–(4.143) were reconsidered by Lilley,Breizman, and Sharapov (2009) with a model collision term inthe form

$$
d _ {t} f = (\nu^ {3} k _ {0} ^ {- 2} \partial_ {v} ^ {2} + \alpha^ {2} k _ {0} ^ {- 1} \partial_ {v} - \beta) (f - F _ {0}), \tag {4.148}
$$

where $F _ { 0 }$ is the equilibrium distribution function and $\nu , \alpha ,$ and$\beta$ control, respectively, velocity-space diffusion, dynamicalfriction, and particle annihilation rate. Equations. (4.145)–(4.147) are then generalized to

$$
\begin{array}{l} \frac {d}{d \tau} A = A - \frac {1}{2} \int_ {0} ^ {\tau / 2} z ^ {2} A (\tau - z) d z \int_ {0} ^ {\tau - 2 z} A (\tau - z - x) \\ \times A ^ {*} (\tau - 2 z - x) e ^ {- \hat {\nu} ^ {3} z ^ {2} (2 z / 3 + x) - \hat {\beta} (2 z + x) + i \hat {\alpha} ^ {2} z (z + x)} d x, \tag {4.149} \\ \end{array}
$$

with $\hat { \boldsymbol { \nu } } = \nu / \gamma , \hat { \boldsymbol { \alpha } } = \alpha / \gamma , \hat { \boldsymbol { \beta } } = \beta / \gamma .$ , and $\gamma = \gamma _ { L } - \gamma _ { d } .$ For$\hat { \boldsymbol { \nu } } = \hat { \boldsymbol { \beta } } = 0 .$ ¼ ¼ ¼, i.e., with dominant dynamical friction,¼ ¼Eq. (4.149) always exhibits finite time singularity, in contrastto Eqs. (4.145)–(4.147), whose evolutions exhibit both softand hard nonlinear dynamic behaviors (cf. Sec. IV.D.2.b).This result is confirmed by numerical solutions of Eqs. (4.139)and (4.148), which show frequency sweeping holes andclumps when dynamical friction is the dominant collisionalprocess (Lilley, Breizman, and Sharapov, 2010).

The first analytical theory of hole-clump frequency sweep-ing was proposed by Berk, Breizman, and Petiashvili (1997)and Berk et al. (1999). There one assumes that the frequencyseparation of holes and clumps is larger than $\gamma _ { L }$ and $\omega _ { B } .$ , sothat they are treated independently as isolated structures.Furthermore, both mode amplitude and frequency arepostulated to evolve adiabatically, i.e., $| \dot { \omega } | \ll \omega _ { B } ^ { 2 } , | \dot { \omega } _ { B } | \ll \omega _ { B } ^ { 2 }$ ,etc. Defining $\begin{array} { r } { \omega = \omega _ { 0 } + \delta \omega ( t ) , q = \xi - \int _ { 0 } ^ { t } \delta \omega ( t ^ { \prime } ) d t ^ { \prime } . } \end{array}$ j j, and usingthe generating function $\begin{array} { r } { F _ { 2 } = [ p + \delta \omega ( t ) ] [ \xi - \int _ { 0 } ^ { t } \delta \omega ( t ^ { \prime } ) d t ^ { \prime } ] . } \end{array}$with $p = \Omega - \omega _ { 0 } - \delta \omega ( t )$ and $\Omega = { \dot { \xi } } ,$ the Hamiltonian is¼(Berk et al., 1999)

$$
\mathcal {H} = p ^ {2} / 2 - \delta \omega^ {2} / 2 - \omega_ {B} ^ {2} \cos q + q \delta \dot {\omega}. \tag {4.150}
$$

Meanwhile, Eq. (4.139) becomes

$$
\begin{array}{l} \left(\frac {d}{d t} + \gamma_ {d}\right) A (t) \\ = - \frac {i}{\pi^ {2}} \frac {\gamma_ {L}}{\partial F _ {0} / \partial \Omega} \int d q d p e ^ {- i q - i \int_ {0} ^ {t} \delta \omega (t ^ {\prime}) d t ^ {\prime}} f (q, p, t). \tag {4.151} \\ \end{array}
$$

Since wave amplitude and frequency change slowly, thereexists an adiabatic action invariant and at lowest order particleresponse is independent of the corresponding angle. Thus, fslightly deviates from the coarse-grained distribution(cf. Sec. IV.D.1) and inside the separatrix $f = F _ { 0 } + g$ andat the lowest order

$$
g \simeq g _ {0} = F _ {0} (\omega_ {0}) - F _ {0} (\omega_ {0} + \delta \omega). \tag {4.152}
$$

Furthermore, the dynamics is adiabatic and maintains nearmarginal stability at every instant. Therefore, frequencysweeping is obtained from the condition of balancing back-ground dissipation with power released by hole and clumpmotion in phase space (Berk et al., 1999). By means ofEqs. (4.151) and (4.152), it is possible to show that

$$
\frac {\omega_ {B}}{\gamma_ {L}} = \frac {1 6}{3 \pi^ {2}}, \quad \text { and } \quad \frac {\delta \omega}{\gamma_ {L}} = \frac {1 6}{3 \pi^ {2}} \sqrt {\frac {2}{3}} (\gamma_ {d} t) ^ {1 / 2}, \tag {4.153}
$$

having assumed $\hat { g } ( x ) = [ F _ { 0 } ( \omega _ { 0 } + x ) - F _ { 0 } ( \omega _ { 0 } ) ] / F _ { 0 } ^ { \prime } ( \omega _ { 0 } ) x \simeq 1$ .ð Þ ¼ ½ ð þ Þ ð Þ ð ÞThis result consistently describes the adiabatic evolutionof hole and clump structures for times $| \omega _ { B } t | \gg 1$ . Note thislimit is opposite to the $| \omega _ { B } t | \ll 1$ j jassumption underlyingEqs. (4.145)–(4.147).

The theory of adiabatic frequency chirping of hole andclump structures in phase space for the bump-on-tail problemnear marginal stability was investigated by Breizman (2010).This work further extends the water bag model of drivencontinuously phase-locked coherent structures in uniformunmagnetized plasmas and of the associated BGK modes(Khain and Friedland, 2007; Barth, Friedland, and Shagalov,2008). The theoretical analysis assumes the backgroundplasma as a linear dielectric medium (cf. Sec. IV.D.1) andsolves Poisson’s equation for the BGK mode in terms of theself-similar scalar potential

$$
\delta \phi_ {k _ {0}} \equiv - (1 / e) U [ z - s (t); t ], \tag {4.154}
$$

where $U [ z - s ( t ) ; t ]$ is a periodic function of $z - s ( t )$ and a½ ð Þ  ð Þslowly varying function of t. The wave phase velocity$\propto \dot { s } = d s ( t ) / d t .$ with $\dot { s } _ { 0 } = \omega _ { 0 } / k _ { 0 }$ at the initial time, is¼ ð Þ ¼determined by the condition that the power released by thephase-space structure motion balances collisional dissipationdue to the friction force exerted by bulk plasma electrons.The exact nonlinear solution of this problem shows that$U [ z - s ( t ) ; t ]$ depends on the narrow depletion (hole) or½ ð Þ protrusion (clump) inside the separatrix, i.e., on$F _ { 0 } ( { \dot { s } } ) - F _ { 0 } ( { \dot { s } } _ { 0 } )$ . Meanwhile, assuming that the motion isð Þ ð Þadiabatic and maintained near marginal stability, the predictedtime evolution of the BGK mode recovers Eq. (4.153) in theearly stage, where $\dot { s } \simeq \dot { s } _ { 0 } .$ It, however, can significantly departfrom that at later times due to significant deviations of s_ from${ \dot { s } } _ { 0 } .$ . In this respect, this model can describe long-rangefrequency sweeping events (cf. also Sec. IV.D.3), providedthat the thermal plasma response remains a linear dielectricmedium. For a more detailed description, see the originalwork (Breizman, 2010) [see also Breizman (2011) andBreizman and Sharapov (2011)].

The first evidence of long-range frequency sweeping wasreported in numerical simulations of Eqs. (4.138) and (4.148)with $\alpha = \nu = 0$ (Vann, Berk, and Soto-Chavez, 2007). The¼ ¼simulations investigated the nonlinear behavior of stronglydriven 1D bump-on-tail systems with comparable values ofthe thermal plasma and beam densities as well as velocityspread. In these simulations, upward frequency sweepingholes are preferentially formed, connected with strong non-linear distortions of both thermal and energetic-particle dis-tribution functions (cf. Sec. IV.D.1). Meanwhile, only thetime-averaged particle distribution function is maintained nearmarginal stability. As expected for strongly nonlinear burstingbehavior, a structure more stable than the marginal distributionfunction exists, following which the distribution function isslowly rebuilt by external sources.

For significantly less strong drive and near mode marginalstability, numerical simulation results of Eqs. (4.139) and(4.148) confirm the existence of the long-range frequencysweeping events described by Breizman (2010, 2011) andBreizman and Sharapov (2011), which correspond to con-vective particle transport in buckets via the adiabatic evolutionof the underlying BGK modes. The frequency sweepingphase-space structures described by Lilley, Breizman, andSharapov (2010) move upward (holes) and downward(clumps) until the nonlinear frequency shift exceeds thefrequency width of the linear unstable spectrum, which ismuch smaller than the frequency of the initial linear instabilityas assumed in the adopted model.20 Thus, holes and clumpseventually “stuck $\boldsymbol { \mathrm { u p } } ^ { \prime }$ and, by resonance overlap, cause arelaxation of the particle distribution function to a plateauextending throughout the linearly unstable region (Lilley,Breizman, and Sharapov, 2010), leading to maximized energyextraction from fast particle phase space. This extendedflattening was recently shown to be more important nearmarginal stability than quasilinear diffusion in the presence ofmany modes (Lilley and Breizman, 2012). Long-range chirp-ing also occurs in the collisionless limit, near marginalstability. In this case, the continuous generation of hole andclump pairs is due to the steepening of the ambientdistribution function in the wake of such structures (Lilley,Breizman, and Sharapov, 2010). In fact, phase-space holesand clumps can be generated close as well as far frominstability threshold (Lilley and Nyqvist, 2014). However,for increasing instability drive the bump-on-tail paradigm willultimately break down and one needs to adopt the fishboneparadigm when mesoscale EP physics becomes important(cf. Sec. IV.D.5).

# 3. The bump-on-tail problem as paradigm for Alfven eigenmodes ´near marginal stability

A detailed discussion of applications of the bump-on-tailparadigm to AE nonlinear dynamics was given in Breizmanand Sharapov (2011). Here we present only the main findingsand discuss the underlying physics basis for such applications.

The first application of the bump-on-tail paradigm toexperimental observations is the interpretation of the pitchforksplitting of TAE spectral lines in JET during ion cyclotronresonance heating (ICRH) (Fasoli et al., 1998; Heeter, Fasoli,and Sharapov, 2000) as manifestation of the soft nonlinearregime discussed in Sec. IV.D.2. More precisely, Fasoli et al.(1998) used the frequency spectrum of the limit cycle solutionof Eq. (4.147) at the bifurcation point, i.e., with $\hat { \nu } = \hat { \nu } _ { c r } \simeq 2 . 0 5$¼for ϕ ≪ 1, and compared it with high resolution measure-j jments of TAE frequency. This work motivated further analysesaimed at providing information on the values of $\gamma _ { L } , \gamma _ { d } ,$ and $\nu _ { \mathrm { e f f } }$from MHD spectroscopy (Fasoli et al., 2002; Pinches et al.,2004; Pinches, Berk et al., 2004) with the advantage ofinterpreting some features of AE experimental observationsand inferring local kinetic plasma parameters, which areotherwise difficult to obtain. Pinches et al. (2004) also notedthat the frequency chirping expression from Eq. (4.153) agreeswith the experimentally observed chirping in experimentaldevices near marginal stability. Meanwhile, Vann, Dendy, andGryaznevich (2005) interpreted the observation of frequencychirping AEs in the Mega Ampere Spherical Tokamak (MAST)(Gryaznevich and Sharapov, 2004; Pinches et al., 2004) asevidence of the hard nonlinear regime of the bump-on-tailnonlinear dynamics (Breizman et al., 1997).

The different types of chirping modes observed in MAST(Gryaznevich and Sharapov, 2006; Gryaznevich et al., 2008)have recently attracted significant interest due to the differentdynamic behaviors that are predicted by the 1D bump-on-tailparadigm with different collision models and EP sources(Lilley, Breizman, and Sharapov, 2009, 2010). In particular,special emphasis was given to numerical solutions ofEqs. (4.143) and (4.148) showing that frequency sweepingholes and clumps are the only type of nonlinear behavior whendynamical friction dominates (cf. Sec. IV.D.2.c). Thesefindings were proposed by Lilley, Breizman, and Sharapov(2009, 2010) as a possible explanation of why soft nonlinearbehavior is expected for ICRH heated plasmas, with prevail-ing velocity-space diffusion, whereas neutral beam injection(NBI), mostly affected by dynamical friction, generally yieldshard nonlinear regimes.21

As application of the numerical method by Lesur, Idomura,and Garbet (2009) with a model collision term in the form ofEq. (4.148), Lesur et al. (2010) analyzed experimentalmeasurements of quasiperiodic chirping TAE in JT-60U(Oyama, 2009) and developed a fitting procedure for calcu-lating $\gamma _ { L } , \gamma _ { d } .$ , and collision frequencies from the frequencyspectrum provided by Mirnov coil measurements.Reconstructed drive and damping rates are in qualitativeand quantitative agreement with experimental findings asare the reconstructed collision frequencies compared withvalues from experimental equilibrium data. Furthermore,dynamical friction and velocity-space diffusion are found tobe essential to reproduce nonlinear features observed inexperiments, with dynamical friction playing a crucial rolein the asymmetry between hole and clump chirping (Lesuret al., 2010; Lesur and Idomura, 2012), as also noted by Lilley,Breizman, and Sharapov (2009, 2010). These analyses (Lesuret al., 2010) clarify that TAE in JT-60U typically exist inregimes away from marginal stability and that frequencysweeping events are generally nonadiabatic.

As noted earlier, the applicability of the bump-on-tailparadigm to AE nonlinear dynamics requires, in particular,the fluctuation-induced EP excursions be small comparedwith the radial wavelength (Berk and Breizman, 1990b,1990c). This allows assuming constant mode amplitude inthe radial direction as implicitly required by the formalequivalence r↔v. Quantitative discussions on its applicabilityregime are presented in Sec. IV.D.5. In general, it depends onthe type of resonant EPs as well as on the wave dispersiveproperties and mode structures. For circulating resonant EPs,the validity limits are least stringent and the upper bound onthe drive strength is in the range $\gamma _ { L } / \omega _ { 0 } \lesssim 1 0 ^ { - 2 }$ . Meanwhile,for EPMs (Chen, 1994) the bump-on-tail paradigm is notapplicable, since mode structure and frequency depend on EPsand the frequency-dependent background damping is due tothe SAW continuous spectrum (cf. Secs. III and IV.D.6). Theapplicability conditions also imply that small EP redistrib-utions are expected in the case of an isolated resonance.Meanwhile, by exchanging $r  v ,$ the long-range frequencysweeping events (Breizman, 2010, 2011; Lilley, Breizman,and Sharapov, 2010; Breizman and Sharapov, 2011; Lilleyand Breizman, 2012) correspond to local radial perturbationsin the EP distribution function propagating across $\pmb { { \cal B } } _ { 0 }$ for adistance comparable to the EP equilibrium profile scalelength. Thus, the absence of mode structures and plasmanonuniformities in this model renders its generalization toeither AE or EPM nonlinear dynamics in toroidal plasmasdubious (cf. Sec. IV.D.5). The original 1D bump-on-tailparadigm was significantly extended by Wang and Berk(2012) and Wang (2013), taking into account the localTAE radial mode structure near one radially isolated gap inthe SAW continuous frequency spectrum, but preserving theansatz of proximity to marginal stability and perturbative EPdynamics (Wang, 2013). Time evolution of the local TAEmode structure is demonstrated to be crucial for describingchirping events with nonlinear frequency shifts comparablewith the distance of linear mode frequency from the SAWcontinuum accumulation point (Wang, 2013), consistent withthe results of prior theoretical analyses (Zonca et al., 2000,2005) and of hybrid MHD-gyrokinetic simulations (Briguglio,Zonca, and Vlad, 1998; Briguglio et al., 2002; Zonca et al.,2002; Vlad et al., 2004; Wang et al., 2012). In this way, it wasshown that the predicted chirping may be nonadiabatic,$| \dot { \omega } | \lesssim \omega _ { B } ^ { 2 } ,$ , thereby, challenging the self-consistency ofj jassumptions made for the derivation of model equations(Wang and Berk, 2012; Wang, 2013). These works, nonethe-less, suggest that nonadiabatic chirping is naturally developedin nonlinear dynamics of phase-space holes and clumps, asanticipated by Gorelenkov et al. (2000), Zonca and Chen(2000), and Zonca et al. (2005). Furthermore (Wang, 2013),extended model equations predict the possible penetration ofdownward frequency sweeping TAE clumps into the lowerSAW continuum similar to the long-range chirping modebehavior observed in MAST (Gryaznevich and Sharapov,2006). As the mode structure evolves into that of an EPM, wenote that a nonperturbative treatment of EP nonlinear dynam-ics becomes, however, in general necessary (cf. Sec. IV.D.6).

Frequency sweeping is an important phenomenon, asrecognized since early experimental observations of chirpingAEs and EPMs (Heidbrink, 1995; Bernabei et al., 1999;Kramer et al., 1999; McClements et al., 1999; Takechi et al.,1999; Wong, 1999; Gorelenkov et al., 2000) and the firsttheoretical analyses of these phenomena (Berk and Breizman,1996) emphasizing that wave-particle energy exchange can beenhanced by resonance sweeping. In particular, Berk andBreizman (1996) showed that this enhancement is higher foradiabatic than for nonadiabatic frequency chirping. This resultis consistent with the phenomenology of autoresonance(Meerson and Friedland, 1990), discussed in Sec. IV.E, whereadiabatic chirping of a phase-locked resonance structure isimposed externally for optimized energy extraction from theparticle phase space. When the system dynamically evolvessufficiently near marginal stability (Sec. IV.D.2.c), the coarse-grained particle distribution function (cf. Sec. IV.D.1) in thehole and clump resonance region preserves its value at theinitial linear resonance and its adiabatic dynamics is set bythe balance between the power extraction from the particlephase space and the energy dissipation rate (Breizman, 2010).However, for sufficiently strong drive that radial modestructures as well as plasma nonuniformity and equilibriumgeometry become important, nonadiabatic frequency sweep-ing via phase locking becomes the condition for maximizedwave-particle power exchange (cf. Sec. IV.D.5) and isassociated with rapid EP profile redistributions (Gorelenkovet al., 2000; Zonca and Chen, 2000). For EPM, furthermore,new distinctive features and nonadiabatic bursting behavior(cf. Sec. IV.D.6) are expected due to the interplay amongnonlinear dynamics, mode structures, and EP transport.

Deviation from adiabatic frequency sweeping for suffi-ciently strong drive is also expected in the solutions of the 1Dbump-on-tail problem. This is observed by numerical simu-lations of Eqs. (4.138) and (4.148) with $\alpha = \nu = 0$ , showing¼ ¼nonperturbative and fast chirping events with frequencysweeping ∝ t rather than $\propto \dot { t } ^ { 1 / 2 }$ (Vann, Berk, and Soto-Chavez, 2007). These are qualitatively similar to EPM intheir general phenomenological features as they involvebursting behavior of a strongly driven nonlinear system.

Nonadiabatic processes also underlie the formation ofphase-space structures, such as clumps and holes. In fact,phase-space structures can be formed only for $\omega _ { B } t \sim 1$(Briguglio et al., 2014; Zonca et al., 2015b). This is themechanism underlying the continuous generation of hole andclump pairs in the collisionless 1D bump-on-tail problem nearmarginal stability (Lilley, Breizman, and Sharapov, 2010)(cf. Sec. IV.D.2.c) with similarities to what occurs in the caseof EPM nonlinear dynamics (Zonca et al., 2005; Briguglio,2012; Briguglio et al., 2014) (cf. Sec. IV.D.5). However, theabsence of an intrinsic interplay between mode structures andparticle transport in the 1D bump-on-tail problem remains acrucial and fundamental difference.

We now briefly remark on the case of many modes, which isless explored than the single-mode case discussed previously.The role of radial mode structures is more subtle in the case ofthe dense spectrum of AEs characterizing burning plasmas(Chen and Zonca, 2007a) (cf. Sec. III.B), where resonanceoverlap (Chirikov, 1979) of finite-size phase-space islands canyield enhanced stochastic transport (Hsu and Sigmar, 1992;Sigmar et al., 1992; Breizman, Berk, and Ye, 1993). Thequalitative scenario of the onset of stochastic transport withinthe 1D bump-on-tail paradigm was recently reviewed byBreizman (2011) and Breizman and Sharapov (2011), andthe implications of quasilinear diffusion in the presence ofmany modes were discussed by Lilley and Breizman (2012).Sufficiently above the stochasticity threshold and for asufficiently dense and broad AE spectrum, finite radial modestructures and thus plasma nonuniformities are not expected tosignificantly affect diffusive transport. Nonetheless, equilib-rium geometry will still play important roles in setting thewave-particle decorrelation time via wave-particle resonanceconditions as noted by Zhang et al. (2010) on EP turbulenttransport (cf. Sec. V.C) and as it more generally applies toturbulent transport [see, e.g., Lin et al. (2007) and Feng, Qiu,and Sheng (2013)]. The detailed mechanisms by which a 1Duniform plasma in the presence of many modes reaches theonset condition for diffusive transport by stochastization ofparticle orbits in the phase space due to resonance overlap(Chirikov, 1979) have been addressed by Breizman, Berk, andYe (1993). The onset of stochasticity is rarely global in phasespace (Lichtenberg and Lieberman, 1983, 2010) and actuallythe energy release from the particle distribution function in theconsidered phase-space region affected by diffusive transportmay induce the growth of additional fluctuations, otherwisedisallowed, in adjacent phase-space domains, where localgradients are enhanced as predicted by Eqs. (4.119) and(4.120). This “domino effect” (Berk, Breizman, Fitzpatrick,and Wong, 1995; Berk et al., 1996) qualitatively resemblesthat of avalanches in sandpile systems involving self-organized criticality (SOC) (Bak, Tang, and Wiesenfeld,1987), i.e., of “chain reactions” of transport events. Forinvestigating this process applied to multiple toroidalmode-number AEs, Berk, Breizman, Fitzpatrick, and Wong(1995) introduced a “line-broadened quasilinear burst model”for treating resonance overlap of modes with bursting behav-ior and applied it to characterize the nonlinear response ofdriven systems in weak turbulence theory (Berk et al., 1996).It may be expected that near the onset of stochasticityequilibrium geometry and nonuniformity of plasma profilessignificantly affect nonlinear dynamics through radial modestructures and their influence on nonlinear particle orbits,whose typical size is of the order of the radial width of thesingle poloidal Fourier harmonics [see Eq. (3.9)] for typicalvalues of the linear mode growth rate (cf. Sec. IV.D.5). This issupported by recent findings of test-particle simulationsof EP transport in DIII-D (White et al., 2010a, 2010b)showing that the stochastic threshold depends on modelingdetails (cf. Sec. V.A). These issues are further discussed inSec. VI.A.

# 4. Numerical simulations of perturbative excitationof Alfven eigenmodes´

For numerical investigation of AE nonlinear dynamicsdriven by EPs, simplification is possible by consideringperturbative EP dynamics.22 The mode structures meanwhileare computed from a linear stability analysis and taken to befixed. More specifically, the EP distribution function com-puted in the given AE fields taking into account sources andcollisions yields the corresponding EP currents, which areused to obtain the time evolution of wave amplitudes andphases (Chen and White, 1997). This approach is veryefficient and can provide an accurate description of AEnonlinear evolution even in the presence of many modes,provided that the predicted nonlinear frequency shifts areconsistent with the fixed radial structure of the single poloidalFourier harmonics [see Eq. (3.9)].23 For practical applicationsand comparisons with experimental observations, however,further simplifications are often employed. In fact, test-particle analyses are often adopted (cf. Sec. V.A), wherenot only AE mode structures are assumed, but also modeamplitude and phases are given from experimental data.

Perturbative EP numerical analyses were adopted by Wu,Cheng, and White (1994) for investigating the effect of asingle TAE mode in typical TFTR and ITER plasmas and byWu et al. (1995), where the saturation level of the bump-on-tail problem in the absence of collisions and backgrounddissipation was found to be $\omega _ { B } \simeq 3 . 3 \gamma _ { L }$ , consistent with Levinet al. (1972), while the saturation of a n 3 TAE mode inITER was estimated to scale as $\omega _ { B } \simeq 4 \gamma _ { L }$ . With a similarapproach, Candy et al. (1997) developed a Lagrangianrepresentation for AEs time evolution weakly driven by aperturbative EP population. Meanwhile, introducing collisionsby Eq. (4.132), Wong and Berk (1998) verified the scaling ofthe steady-state TAE saturation amplitude predicted byEq. (4.133) and for decreasing collisionality the existenceof amplitude fluctuations, whose downshifted and upshiftedfrequency components are compatible with the ∝ $t ^ { 1 / 2 }$ scalingof Eq. (4.153). A more systematic theoretical framework forhandling collisions as in Eq. (4.136) was presented by Chenand White (1997), by means of which Chen et al. (1999)verified the theoretically predicted scaling of the saturationamplitude with linear growth rate and collision rate as derivedfrom Eq. (4.137). This approach was used to predict thesaturation levels of TAE excited by fusion alpha particles inTFTR and to successfully compare theoretical predictions withexperimental observations (Gorelenkov et al., 1999). The sameapproach was used by Bergkvist and Hellsten (2004) to showthat ICRH can also have an effect similar to the pitch anglescattering term in Eq. (4.136), pointing out that both processeshave a diffusive nature in velocity space, but Coulombcollisions are more effective at low energies while ICRHinteractions are more effective at high energies. In plasmascenarios typical for JET and accounting for collisions andICRH on the same footing, Bergkvist et al. (2005) showed thattime evolution of TAE amplitude computed with the perturba-tive analysis of Chen and White (1997) and Chenet al. (1999) is consistent with experimental observationsand typically dominated by the effect of ICRH. For example,accounting for ICRH effects improves the comparison of thecomputed numerical TAE spectrum with the observed splittingof TAE spectral lines (Fasoli et al., 1998; Heeter, Fasoli, andSharapov, 2000). Furthermore, due to the fact that ICRH acts asan effective resonance broadening (Bergkvist, Hellsten,andHolmström, 2007), ICRH is expected to be important in theonset of stochasticity in phase space and enhanced fluctuation-induced transport in the case of resonance overlap due to manymodes (cf. Secs. V.A and VI.A). Recently, Fu et al. (2010) andLang and Fu (2011) discussed plasma microturbulence as apossible mechanism to enhance EP phase-space diffusion(cf. Sec. V.C). In particular, letting Dr be the EP radial diffusioncoefficient, it was argued that the pitch angle scattering part ofthe collision operator in Eq. (4.136) near a resonance$\Omega = \omega - k _ { \parallel } v _ { \parallel } = 0$ can be rewritten as

$$
\nu_ {d} (1 - \lambda^ {2}) (\partial_ {\lambda} \Omega) ^ {2} \partial_ {\Omega} ^ {2} f, \tag {4.155}
$$

while the effect of turbulence driven radial diffusion becomes

$$
D _ {r} (\partial_ {r} \Omega) ^ {2} \partial_ {\Omega} ^ {2} f, \tag {4.156}
$$

to be added on the right-hand side. By comparisons ofEqs. (4.155) and (4.156), Fu et al. (2010) and Lang and Fu(2011) concluded that turbulence-induced radial diffusionmight be more important than collisional effects in determiningthe saturation level of EP-driven AEs near marginal stability inburning-plasma experiments.

Hybrid MHD-gyrokinetic codes (Park et al., 1992)(cf. Sec. II.E) were also adopted for the investigation ofEP-driven TAE nonlinear dynamics near marginal stability.Simulation results showed the expected scaling $| \delta { B _ { \perp } } / B _ { 0 } | \sim$$( \gamma _ { L } / \omega _ { 0 } ) ^ { 2 }$ j jat saturation (Fu and Park, 1995; Todo et al., 1995;ð ÞPark et al., 1999). Deviations from this scaling were shown tooccur in hybrid MHD-gyrokinetic numerical simulations ofTAEs with increasing EP drive, when the nonlinear EP radialdisplacement was comparable with the characteristic radialwavelength of the mode (Briguglio, Zonca, and Vlad, 1998)(cf. Sec. IV.D.5). EP losses were also observed in early hybridMHD-gyrokinetic simulations in the presence of multipleTAEs (Todo and Sato, 1998). Fokker-Planck collision modelswith source terms were implemented in hybrid MHD-gyrokinetic simulations (Todo et al., 2001; Lang, Fu, andChen, 2010) and applied to verification of theoretical

predictions (Berk et al., 1999) (cf. Sec. IV.D.2) based onthe bump-on-tail paradigm (Lang, Fu, and Chen, 2010), aswell as to the investigation of recurrent TAE bursts observedin TFTR NBI heated plasmas (Todo, Berk, and Breizman,2003), for which the numerical repetition time of subsequentTAE bursts is close to experimental values. Neglecting mode-mode nonlinear couplings, the stored beam energy is found tobe ∼40% of that expected in the absence of fluctuations,although the predicted saturation level of $| \delta B _ { \perp } / B _ { 0 } | \simeq 2 \times$$1 0 ^ { - 2 }$ j jis significantly larger than that observed experimentally,$\lvert \delta B _ { \perp } / B _ { 0 } \rvert \sim 1 0 ^ { - 3 }$ . Meanwhile, particle phase-space mappingj jshowed that EP redistributions are due to both resonanceoverlap of different eigenmodes and stochastization of particleorbits due to secondary and higher order resonances of asingle eigenmode. The same numerical simulation wasrepeated recently (Todo, Berk, and Breizman, 2012a), withthe inclusion of MHD mode-mode couplings, finding lowerTAE saturations levels and two possible scenarios, i.e., TAEsteady-state saturation at $| \delta B _ { \perp } / B _ { 0 } | \simeq 2 \times 1 0 ^ { - 3 }$ for low MHDj jdissipation coefficients and TAE bursting with peak fluc-tuation levels at $| \delta B _ { \perp } / B _ { 0 } | \simeq 5 \times 1 0 ^ { - 3 }$ for the higher dissipa-j jtion case. The lower saturation level in the former case isattributed to the enhanced effective dissipation due to thenonlinearly driven modes, with both $n = 0$ and $n \neq 0 ,$¼possibly through the fine structures connected with resonantexcitation of higher toroidal mode-number continuous spectra(Todo, Berk, and Breizman, 2010, 2012b). Thus, it is differentfrom the enhanced nonlinear coupling with the SAW con-tinuum or the spontaneous generation of ZS, analyzed inSecs. IV.C.2 and IV.C.3, which are collisionless processes andare expected to play important roles in high temperatureburning plasmas.

Model Fokker-Planck collision terms in the form ofEq. (4.136) were also implemented in gyrokinetic codes forinvestigating nonlinear TAE dynamics as, e.g., by Chen andParker (2011). There it was shown that an n 15 TAE in¼ITER, found to be the most unstable mode from previouslinear stability analyses of the considered reference scenario(Chen et al., 2010) [see also Gorelenkov et al. (2003) andVlad et al. (2006)], nonlinearly evolves up to a peakfluctuation amplitude, consistent with $\omega _ { B } \sim \gamma _ { L } .$ , and thendecays to a steady-state saturation level, which scales as$\nu _ { d } ^ { 2 / 3 }$ , consistent with Eq. (4.137) and is typically dominated bypitch angle scattering (Chen and Parker, 2011).

Gyrokinetic and extended hybrid MHD-gyrokinetic codesare becoming of routine use for linear AE and EPM stabilitystudies and comparisons with experimental observations [seeLauber (2013) for an extended and recent review]. Linearspectra and mode structures are then used for perturbative EPtransport analyses, as described previously, in present experi-ments (Schneller et al., 2013) as well as in ITER (Lauber,2015; Schneller, Lauber, and Briguglio, 2016) (cf. Sec. VI).

# 5. Nonlinear dynamics of Alfvenic fluctuations in nonuniform ´toroidal plasmas

Nonlinear wave-particle interactions are significantly modi-fied by geometry of the plasma equilibrium and spatialnonuniformities. In this section, we first present a qualitativediscussion of these modifications and the necessarycorresponding deviations from marginal stability. We thengive a quantitative and formal description of the samephenomena, based on numerical simulation results and thegeneral theoretical framework introduced in Sec. IV.A. Thisallows us to ultimately derive general equations for thenonlinear dynamics of PSZS and to demonstrate the uni-fication of bump-on-tail and fishbone paradigms.

A detailed analysis of resonant wave-particle interactions in2D toroidal plasmas was given by Zonca et al. (2013, 2015b),using the general time-scale ordering $| \omega _ { 0 } \tau _ { N L } | ^ { - 1 } \sim | \gamma _ { L } / \omega _ { 0 } | \gg$$\epsilon _ { \omega } \sim \mathcal { O } ( \omega / \Omega _ { i } )$ j j j j(Sec. II.D). Thus, the effect of nonlinearð Þdynamics is sufficiently small that wave-particle resonancesyield cumulative effects of bounce and transit-averagedprocesses on unperturbed particle motion. The resonantparticle response to a fluctuating field $f ( r , \theta , \zeta )$ , representedas in Eq. (3.8), can then be written as

$$
f (r, \theta , \zeta) = \sum_ {m, n, \ell} e ^ {i (n \bar {\omega} _ {d} + \ell \omega_ {b}) \tau + i \Theta_ {n, m, \ell}} \mathcal {P} _ {m, n, \ell^ {\circ}} f _ {m, n} (\bar {r} + \Delta r), \tag {4.157}
$$

where $\Theta _ { m , n , \ell }$ and $\Delta r$ are, respectively, the nonlinear wave-particle phase shift and radial displacement, and $\mathcal { P } _ { m , n , \ell ^ { \circ } } f _ { m , n }$stand for “push-forward” operators to magnetic-drift orbitcenters (Brizard and Hahm, 2007). This represents a lifting of$f ( r , \theta , \zeta )$ to the particle phase space in action-angle coor-ð Þdinates given by $\left( c m ^ { 2 } \mu / e , \alpha \right)$ , with $\mu = v _ { \perp } ^ { 2 } / ( 2 B _ { 0 } ) + \cdot \cdot \cdot$ theð Þ ¼ ð Þ þmagnetic moment (see Sec. II) and α the gyrophase, $( P _ { \varphi } , \varphi )$ ,with the canonical toroidal angular momentum $P _ { \varphi }$ Þat theleading order

$$
P _ {\phi} = \frac {e}{c} \left(F (\psi) \frac {v _ {\parallel}}{\Omega} - \psi\right), \tag {4.158}
$$

and by $( J , \theta _ { c } )$ , with J the “second invariant” and $\theta _ { c }$ theð Þrespective conjugate canonical angle24

$$
J = m \oint v _ {\parallel} d l, \quad \theta_ {c} = \omega_ {b} \int_ {0} ^ {\theta} d \theta^ {\prime} / \dot {\theta} ^ {\prime}. \tag {4.159}
$$

Here $d l$ is the arc length along the particle orbit and weintroduced the unified notation of $\omega _ { b } ( \mu , J , P _ { \phi } )$ ,

$$
\omega_ {b} (\mu , J, P _ {\phi}) = 2 \pi \left(\oint d \theta / \dot {\theta}\right) ^ {- 1}, \tag {4.160}
$$

for bounce and transit frequency of trapped and circulatingparticles, respectively. Note that guiding-center equations ofmotion include first order corrections due to $\pmb { { \cal B } } _ { 0 }$ nonuniform-ity, which are conceptually important for the construction ofproper adiabatic invariants and for the accuracy of numericalcodes (Brizard and Tronko, 2012). As a consequence, leadingorder expressions of phase-space actions given earlier may befound to “oscillate” along the particle orbits, especially forEPs in spherical tori (Belova, Gorelenkov, and Cheng, 2003).

For given $( \mu , J , P _ { \phi } )$ , the particle coordinates $( r , \theta , \zeta )$ areð Þparametrized as (Zonca et al., 2015b)

$$
r = \bar {r} + \tilde {\rho} (\theta_ {c}), \tag {4.161}
$$

$$
\theta = \tilde {\Theta} _ {c} (\theta_ {c}), \tag {4.162}
$$

$$
\zeta = \bar {\omega} _ {d} \tau + \bar {q} \theta + \tilde {\Xi} (\theta_ {c}), \tag {4.163}
$$

for magnetically trapped particles, while for circulatingparticles Eq. (4.162) is substituted by

$$
\theta = \theta_ {c} + \tilde {\Theta} _ {c} (\theta_ {c}). \tag {4.164}
$$

Here $\bar { r } , \tilde { \rho } ( \theta _ { c } ) , \tilde { \Theta } _ { c } ( \theta _ { c } ) , \tilde { \Xi } ( \theta _ { c } )$ , and

$$
\bar {q} \equiv \oint q d \theta / \oint d \theta \tag {4.165}
$$

are also functions of $( \mu , J , P _ { \phi } )$ , which can be computed fromð Þequations of motion in the equilibrium $\scriptstyle B _ { 0 } .$ . Furthermore, thetilde $\tilde { ( ) }$ denotes a generic harmonic function in $\theta _ { c }$ with zeroaverage, while the toroidal precessional frequency

$$
\bar {\omega} _ {d} (\mu , J, P _ {\phi}) = (2 \pi) ^ {- 1} \omega_ {b} \oint (\dot {\zeta} - q \dot {\theta}) d \theta / \dot {\theta}. \tag {4.166}
$$

In Eq. (4.157), $\ell \in \mathbb { Z }$ stands for the “bounce harmonic,”while the $\mathcal { P } _ { m , n , \ell ^ { \circ } } f _ { m , n }$ functions are defined as

$$
\begin{array}{l} \mathcal {P} _ {m, n, \ell} \circ f _ {m, n} = (2 \pi) ^ {- 1} \lambda_ {m, n} \oint \exp \{i n \tilde {\Xi} (\theta_ {c}) \\ + i [ n \bar {q} (\bar {r}) - m ] \tilde {\Theta} _ {c} (\theta_ {c}) \} f _ {m, n} (\bar {r} + \tilde {\rho} (\theta_ {c})) e ^ {- i \ell \theta_ {c}} d \theta_ {c}, \tag {4.167} \\ \end{array}
$$

with $\lambda _ { m , n } = 1$ for trapped particles while for circulating¼particles, parametrizing $\theta _ { c } = \omega _ { b } \tau$ ,

$$
\lambda_ {m, n} = \exp \left\{i [ n \bar {q} (\bar {r}) - m ] \omega_ {b} \tau \right\}. \tag {4.168}
$$

Furthermore, in Eq. (4.157), $\Delta r =  { \mathrm { J } _ { 0 } } ^ { \tau }$ δrd_ τ0 and (Zonca et al.,2013, 2015b)

$$
\begin{array}{l} \Theta_ {n, m, \ell} = n \Delta \zeta - m \Delta \theta + n \left(\frac {\partial \bar {\omega} _ {d}}{\partial P _ {\phi}} \int_ {0} ^ {\tau} \delta P _ {\phi} d \tau^ {\prime} + \frac {\partial \bar {\omega} _ {d}}{\partial J} \int_ {0} ^ {\tau} \delta J d \tau^ {\prime}\right) \\ + \ell \left(\frac {\partial \omega_ {b}}{\partial P _ {\phi}} \int_ {0} ^ {\tau} \delta P _ {\phi} d \tau^ {\prime} + \frac {\partial \omega_ {b}}{\partial J} \int_ {0} ^ {\tau} \delta J d \tau^ {\prime}\right) - \int_ {0} ^ {\tau} \delta \omega d \tau^ {\prime} \\ + \left[ n \bar {q} (\bar {r}) - m \right] \left(\frac {\partial \omega_ {b}}{\partial P _ {\phi}} \int_ {0} ^ {\tau} \delta P _ {\phi} d \tau^ {\prime} + \frac {\partial \omega_ {b}}{\partial J} \int_ {0} ^ {\tau} \delta J d \tau^ {\prime}\right) \\ + n \omega_ {b} \frac {d \bar {q}}{d \bar {r}} \int_ {0} ^ {\tau} \delta r d \tau^ {\prime}. \tag {4.169} \\ \end{array}
$$

Here $\Delta \zeta$ and $\Delta \theta$ are the cumulative nonlinear shifts in $\zeta$ and $\theta ,$while $\delta P _ { \phi } , \delta J$ , and $\delta r = r - { \bar { r } } { \mathrm { a r e } }$ , respectively, the nonlinear¼deviations from particle constants of motions and theradial nonlinear deviation, and integrations are along unper-turbed orbits. Meanwhile, the nonlinear frequency shift$\delta \omega = \omega ( \tau ) - \omega _ { 0 }$ is explicitly taken into account, leaving¼ ð Þimplicit only the $\sim e ^ { - i \omega _ { 0 } t }$ dependence of the reference linearinstability. Note that the last two lines of Eq. (4.169) apply tocirculating particles only and are the nonlinear extensionof $\left( - i \ln \lambda _ { m , n } \right)$ .

ðAssuming $\Theta _ { n , m , \ell } = 0 , \Delta r = 0$ , and $f ( r , \theta , \zeta ) \sim \exp ( - i \omega _ { 0 } t )$ ,¼ ¼ ð Þ ð Þthe linear resonance condition may be derived fromEq. (4.157) and yields

$$
\omega_ {0} = \omega (\mu , J, P _ {\phi}) = n \bar {\omega} _ {d} + \ell \omega_ {b} \tag {4.170}
$$

for magnetically trapped particles, while for circulatingparticles,

$$
\omega_ {0} = \omega (\mu , J, P _ {\phi}) = n \bar {\omega} _ {d} + \ell \omega_ {b} + [ n \bar {q} (\bar {r}) - m ] \omega_ {b}. \tag {4.171}
$$

In the presence of fluctuations, Eq. (4.157) accounts for theircumulative effects on multiple bounce and transit periods,discriminating between resonance detuning $\sim \exp ( i \Theta _ { n , m , \ell } )$and radial decoupling ${ \sim } \mathcal { P } _ { m , n , \ell } \circ f _ { m , n } ( \bar { r } + \Delta r )$ ð Þ(Zonca et al.,ð þ Þ2013; 2015b; Zonca and Chen, 2014a). Wave-particle inter-actions are thus characterized by finite interaction length $\Delta r _ { L }$and finite interaction time $\tau _ { N L } , \mathrm { i . e . }$ , the typical spatial and timescales required for particles to effectively lose the resonancecondition. Noting that $\Delta r / r \sim \Delta P _ { \phi } / P _ { \phi } \sim ( \omega _ { * E P } / \omega _ { 0 } ) \Delta \mathcal { E } / \mathcal { E }$ð  Þ(cf. Sec. II) (Chen, Vaclavik, and Hammett, 1988), with$\omega _ { * E P }$ the EP diamagnetic frequency and that typically$| \omega _ { * E P } / \omega _ { 0 } | \gg 1$ for SAW and DAW in fusion plasmas, it isj  jpossible to simplify Eq. (4.169) and show, for shifted circularmagnetic flux surfaces,

$$
\dot {\Theta} _ {n, m, \ell} \simeq (n \partial_ {\bar {r}} \bar {\omega} _ {d} + \ell \partial_ {\bar {r}} \bar {\omega} _ {b}) \Delta r - \delta \omega , \tag {4.172}
$$

$$
\dot {\Theta} _ {n, m, \ell} \simeq n (d _ {\bar {r}} \bar {q}) \omega_ {t} \Delta r - \delta \omega ,
$$

for magnetically trapped and circulating EPs, respectively.Here we denoted EP transit frequency with $\omega _ { t }$ for clarity. Ingeneral, we may estimate $\omega _ { B } \sim \dot { \Theta } _ { m , n , \ell }$ and, since SAW andDAW are resonantly excited by EPs, $\tau _ { N L } \sim ( 3 \gamma _ { L } ) ^ { - 1 }$ (Zoncaet al., 2015b) (cf. Secs. IV.D.2 and IV.D.4).

Near marginal stability and for adiabatic frequency sweep-ing, $\tau _ { N L } \sim \bar { \omega _ { B } ^ { - 1 } } \sim ( 3 \gamma _ { L } ) ^ { - 1 }$ at saturation. However, Eq. (4.172)ð Þsuggests that there always exists a special class of“phase-locked” resonant EPs, for which $\omega _ { B } \tau _ { N L } \ll 1$ if$\dot { \Theta } _ { m , n , \ell }$ is minimized for a proper combination of $\Delta r$ andδω, yielding nonadiabatic frequency sweeping $( \dot { \omega } \sim \omega _ { B } ^ { 2 } ,$cf. Sec. IV.D.5.a). Below we show that important qualitativeand quantitative changes take place in the wave-particlenonlinear dynamics when the effect of phase-locked particlesis nonperturbative. When fluctuations maintain the wave-particle resonance condition via phase locking through thenonlinear evolution, the chirping rate is proportional to themode amplitude as observed experimentally by Heidbrink(2008) and Podestà et al. (2011), and in numerical simulationsof nonlinear EPM evolutions (Briguglio, Zonca, and Vlad,1998; Vlad, Zonca, and Briguglio, 1999; Briguglio et al.,2002, 2014; Zonca et al., 2002; Vlad et al., 2004) as well asnonlinear fishbone dynamics (Fu et al., 2006; Vlad et al.,2012, 2013). This behavior is also demonstrated analyticallyfor nonlinear EPM dynamics (Zonca et al., 2005). Meanwhile,resonant particle motion is secular and corresponding trans-port is ballistic and/or convective: this particular nonlineardynamic regime has been called mode-particle pumping inthe original work (White et al., 1983), where it was proposedfor interpreting EP transport caused by fishbones(cf. Sec. IV.D.7).

Phase locking can be accounted for by means of ${ \epsilon _ { \dot { \omega } } \leq 1 }$ ,defined such that $\dot { \Theta } _ { m , n , \ell } \equiv \epsilon _ { \dot { \omega } } \dot { \Theta } _ { m , n , \ell } ( \delta \omega = 0 )$ (Zonca et al.,2015b). Thus, $\epsilon _ { \dot { \omega } } = 1$ ð ¼ Þfor fixed frequency or adiabatic chirp-ing modes, while ${ \epsilon _ { \dot { \omega } } } \ll 1$ for phase-locked fluctuations. Theexpression of $\Delta r _ { L }$ is then concisely given as

$$
\Delta r _ {L} / r \sim 3 \epsilon_ {\dot {\omega}} ^ {- 1} \lambda_ {n} ^ {- 1} (\gamma_ {L} / \omega), \tag {4.173}
$$

where $\lambda _ { n } = | n r q ^ { \prime } |$ for circulating EPs and $\lambda _ { n } = 1$ for trapped¼ j jEPs, respectively. This expression for $\Delta r _ { L } / r$ implies thatcirculating EP transport is expected to be mostly diffusive inthe presence of many high-n modes, typical of ITER con-ditions (cf. Secs. V.A and VI.A). On the contrary, magneti-cally trapped EP transport may be affected by convective(ballistic) processes (cf. Sec. IV.D.6) with intrinsically non-local features (Briguglio, Zonca, and Vlad, 1998; Vlad,Zonca, and Briguglio, 1999; Briguglio et al., 2002; Vladet al., 2004), i.e., characterized by mesoscales larger than$| n q ^ { \prime } | ^ { - 1 }$ , with analogies to electron behavior in gyrokineticj jnumerical simulations of collisionless trapped electron modeturbulence (Xiao and Lin, 2011). For moderate or low-nfluctuations, more typical of present day tokamaks, thesituation is less well defined and requires more articulationas shown hereafter.25

# a. From local to mesoscale energetic-particle redistributions

In nonuniform plasmas, Eq. (4.173) should be comparedwith the characteristic scale of $\mathcal { P } _ { m , n , \ell } \circ f _ { m , n } ( \bar { r } + \Delta r )$ , $\Delta r _ { d } ,$ð þ Þi.e., with radial decoupling due to nonlinear wave-particledynamics. From Eq. (3.23), one can readily write

$$
\Delta r _ {d} / r \sim \epsilon_ {\Delta} | n r q ^ {\prime} | ^ {- 1}, \tag {4.174}
$$

where $\epsilon _ { \Delta } < 1$ controls the perpendicular fluctuation scale(Zonca and Chen, 2014c; Zonca et al., 2015b). FromEqs. (4.173) and (4.174) it is clear that “radial decoupling”becomes just as or more significant than “radial detuning”when

$$
\gamma_ {L} / \omega \gtrsim \lambda_ {n} | n r q ^ {\prime} | ^ {- 1} \epsilon_ {\dot {\omega}} \epsilon_ {\Delta} / 3. \tag {4.175}
$$

This condition, which depends on mode dispersive propertiesvia $\epsilon _ { \dot { \omega } } \epsilon _ { \Delta }$ and on the type of resonance via $\lambda _ { n } ,$ can also beconsidered as criterion for estimating the validity limits of thebump-on-tail paradigm. In addition, since significant EP radialredistributions take place on the characteristic fluctuationlength scale, both the mode dispersiveness and structuresmay be affected for nonperturbative EPs, when this conditionis satisfied. Equation (4.175) is most restrictive for circulatingEPs, for which $\lambda _ { n } = | n r q ^ { \prime } |$ and the condition for radial¼ j jdecoupling to become important is

$$
\gamma_ {L} / \omega \gtrsim \epsilon_ {\dot {\omega}} \epsilon_ {\Delta} / 3 \sim 3 \times 1 0 ^ {- 2} \tag {4.176}
$$

as an upper bound, having assumed $\epsilon _ { \dot { \omega } } \epsilon _ { \Delta } \lesssim 1 0 ^ { - 1 }$ . Meanwhile,for magnetically trapped EPs, the corresponding condition is$\gamma _ { L } / \omega \stackrel { \textstyle > } { \sim } 1 0 ^ { - 2 }$ for moderate mode numbers and $\gamma _ { L } / \omega \gtrsim 1 0 ^ { - 3 }$for the high-n modes expected in ITER.

Once the condition of Eq. (4.175) is exceeded, effects ofmode structures become increasingly more important andeventually give rise to novel behavior due to the interplaybetween mode structures and EP transport (Zonca et al.,2005). This transition can also be understood in terms of EPredistributions, which for isolated resonances change in naturefrom the local character connected with the short-radial scaleof AEs as upper bound to mesoscale features $\gtrsim | n r q ^ { \prime } | ^ { - 1 }$(Zonca and Chen, 2014c; Zonca et al., 2015b).

In general, the threshold condition given by Eq. (4.175) canbe exceeded in situations of practical interest for trappedas well as circulating particles. In fact, the short timescale $( \tau _ { N L } ^ { - 1 } \sim \gamma _ { L }$ , cf. Secs. II.C, II.D, and IV.A) EP powerdensity is linearly proportional to time and injected power(cf. Sec. IV.D.7). Thus, the effective strength of EP drive isdirectly controlled by additional power input, which may betuned equally well to achieve plasma conditions either withAEs excited near marginal stability (cf. Secs. IV.D.3 andIV.D.4) or with strongly driven AE and EPM, as routinelyobserved in experiments with strong ICRH (Bernabei et al.,1999, 2001; Nabais et al., 2005; Zonca et al., 2009) andneutral NBI (Gryaznevich and Sharapov, 2004, 2006; Lesuret al., 2010; Podestà et al., 2011). It is also interesting to notethat the threshold condition can be exceeded nonlinearly, dueto the combined effect of different fluctuations. Experimentalevidence for this case was given by “TAE avalanches” inNSTX (Fredrickson et al., 2009; Podestà et al., 2009), wheresignificant rapid EP losses occur in bursts of nonadiabaticfrequency sweeping modes (Podestà et al., 2011, 2012),which are consistent with the general features of EPMsand cause up to ∼30% EP losses, following the activityof quasiperiodic TAE fluctuations with limited frequencychirping (Fredrickson et al., 2009; Podestà et al., 2009)(cf. Sec. V.B).

The transition from local to mesoscale nonlinear EPredistributions was investigated numerically for the first timeby Briguglio, Zonca, and Vlad (1998) for the case of TAE andEPM. In this work, linear TAE and EPM regimes wereidentified from the behavior of the mode growth rate versusthe EP energy density. In the same work it was also shown thatTAE to EPM transition is properly described only with a fullynonperturbative treatment of the EPs.

The work by Briguglio, Zonca, and Vlad (1998) confirmedthat nonlinear saturation of TAE modes occurs because ofwave-particle trapping, as noted earlier (Fu and Park, 1995;Todo et al., 1995). However, for increasing growth rate, EPredistributions by finite-amplitude TAE affect an increasinglybroader radial region, which eventually becomes of thesame order of the characteristic fluctuations length scale(cf. Sec. IV.D.5.a). This is also visible in the scaling ofTAE saturation amplitude versus $\gamma _ { L }$ shown in Fig. 2(a). Whenthe radial width of the wave-particle resonant region becomescomparable with the finite mode width, the saturation ampli-tude deviates from the simple scaling $| \delta B _ { \perp } / B _ { 0 } | \sim ( \gamma _ { L } / \overset { \cdot } { \omega } ) ^ { 2 }$j j ð Þ(cf. Secs. IV.D.1 and IV.D.4) and eventually becomes inde-pendent of the linear drive. For this case of TAE excited byEPs via transit resonance, the $| \delta B _ { \perp } / B _ { 0 } | \sim ( \gamma _ { L } / \omega ) ^ { 2 }$ behaviorholds for $\gamma _ { L } / \omega \lesssim 1 0 ^ { - 2 }$ j j ð Þconsistent with the criterion ofEq. (4.176). The same type of behavior was recently observedin BAE hybrid MHD-gyrokinetic simulations and is reportedin Fig. 2(b). The mechanism by which radial decouplingchanges the scaling of the saturation amplitude with $\gamma _ { L } / \omega _ { 0 }$was also explained by Wang et al. (2012) in terms of asimplified analytical model, which incorporates the wave-particle resonance as well as the finite interaction lengthdue to mode localization. The observed deviation of themode saturation amplitude from the ${ \sim } ( \gamma _ { L } / \omega ) ^ { 2 }$ scaling insimulations (Briguglio, 2012; Briguglio et al., 2012, 2014;Wang et al., 2012; Zhang, Lin, and Holod, 2012) is thusindicative of the increasing importance of radial decouplingwith respect to resonance detuning.

Another important aspect of the transition from local tomesoscale EP redistributions is that the system is not nearmarginal stability, as discussed in Secs. IV.D.2 and IV.D.3,and its dynamics is nonadiabatic. This is due to the non-perturbative power exchange between waves and EPs under-going an O 1 variation on the characteristic time $\tau _ { N L }$ð Þ(cf. Sec. IV.D.5.a). These physics are demonstrated in recentnumerical simulations of BAE nonlinear dynamics with bothgyrokinetic (Zhang, Lin, and Holod, 2012) and hybrid MHD-gyrokinetic (Wang et al., 2012) approaches. In the work byZhang, Lin, and Holod (2012), BAE was excited predomi-nantly by trapped EPs via precession resonance and thenonlinear mode evolution is characterized by continuousbursting without EP sources or sinks and with EPs assumedto initially have an isotropic Maxwellian distribution function.In the growth phase of the BAE mode, the frequency sweepsdownward consistently with the mode dispersion relation,while outward-moving EPs continue driving the mode viamaintaining the following phase locking condition fromEqs. (4.172):

$$
\delta \dot {\omega} \simeq (n \partial_ {\bar {r}} \bar {\omega} _ {d} + \ell \partial_ {\bar {r}} \bar {\omega} _ {b}) \Delta \dot {r}. \tag {4.177}
$$

EPs that are moving inward and damp the mode are also moreeasily detuned from resonance. Thus, power transfer from EPsto the wave is maximized as well as are EP nonlinear radialdisplacement and mode growth. Similar behavior wasobserved by Wang et al. (2012), where BAE is destabilizedby EPs via transit resonance and nonlinear mode dynamics isproduced uniquely by wave-EP interaction as the thermal ionkinetic response is linearized. In this case, the frequencysweeps upward in the growth phase of the BAE mode,consistent with the mode dispersion relation (Wang et al.,2012). Thus, from Eqs. (4.172) the phase locking condition,

$$
\delta \dot {\omega} \simeq n (d _ {\bar {r}} \bar {q}) \omega_ {t} \Delta \dot {r}, \tag {4.178}
$$

is more easily maintained for outward-moving instability-driving EPs with positive parallel velocities. This thus leads tosymmetry breaking in $v _ { \parallel }$ for the wave-particle powerexchange as well as EP transport.

In both these recent works on nonlinear BAE dynamics, therole of EPs is nonperturbative and results in nonadiabaticfrequency chirping $\dot { \omega } \sim \omega _ { B } ^ { 2 }$ , while dominant wave-EP reso-nant interactions satisfy phase locking as expressed byEqs. (4.177) and (4.178). This can be understood from theestimate $\Delta \dot { r } \sim \delta \dot { \bar { X } } _ { \perp }$ (cf. Sec. II.D), with

$$
\omega_ {B} ^ {2} \simeq \lambda_ {n} | (\omega / r) \delta \dot {\bar {X}} _ {\perp} | \simeq \lambda_ {n} | (\omega / r) (n q / r) (c / B _ {0}) \delta \phi |. \tag {4.179}
$$

These results furthermore confirm that PSZS formation andevolution occur on a time scale $\omega _ { B } t \sim 1$ , as anticipated inSec. IV.D.3. Recent and detailed theoretical as well asnumerical analyses of these issues were given by Briguglioet al. (2014) and Zonca et al. (2015a, 2015b).

b. Nonlinear equations for energetic-particle phase-space zonalstructures

The self-consistent and generally nonadiabatic nonlinearevolution of Alfvenic fluctuations and resonant EP PSZS is ´analyzed here allowing the investigation of the transition fromlocal to mesoscale EP redistributions (cf. Sec. IV.D.5.a). Thedenomination of PSZS follows by analogy that of ZS inconfiguration space (cf. Secs. IV.A, IV.B.3, and IV.C.2), and,as $n = m = 0$ low-frequency structures in the phase space,¼ ¼they set the dominant nonlinear time scale in resonant wave-particle interactions (Zonca et al., 2015b). As a particular caseof theoretical and practical interest, we discuss the fishboneparadigm illustrating the behavior of a magnetized toroidalplasma as a nonautonomous 1D nonuniform system. Then weshow that this paradigm reduces to the bump-on-tail paradigmin the proper limit. Thus, phase-space holes and clumpsare particular cases of PSZS, where time-scale separationapplies between their long characteristic dynamic nonlinearevolution and the much shorter wave-particle trapping time(cf. Secs. IV.D.2 and IV.D.3), and nonlinear particle displace-ment is small compared with the fluctuation length scale.

For low-frequency fluctuations, the nonlinear description ofEP PSZS is obtained from the nonlinear gyrokinetic equations(Frieman and Chen, 1982), i.e., from Eq. (2.21):

$$
\begin{array}{l} \delta f _ {z} = \sum_ {m} \{\mathcal {P} _ {m, 0, 0} \circ [ J _ {0} (\lambda) \delta g ] _ {m, 0} \} - \left[ J _ {0} (\lambda) \left(\frac {e}{m} \frac {1}{B _ {0}} \frac {\partial \bar {F} _ {0}}{\partial \mu} \langle \delta L _ {g} \rangle\right) \right] _ {0, 0} \\ + \frac {e}{m} \left[ \frac {\partial \bar {F} _ {0}}{\partial \mathcal {E}} \delta \phi + \frac {1}{B _ {0}} \frac {\partial \bar {F} _ {0}}{\partial \mu} \delta L \right] _ {0, 0}, \tag {4.180} \\ \end{array}
$$

where the projection operator $\mathcal { P } _ { m , 0 , 0 }$ is a particular case, whichstands here as the “pullback” operator from magnetic-driftorbit centers (Brizard and Hahm, 2007) of $\mathcal { P } _ { m , n , \ell }$ defined inEq. (4.167) and used in the nonlinear representation ofEq. (4.157). Meanwhile, the evolution equation for the zonalcomponent of δg is obtained from Eq. (2.23) (Zonca et al.,2015b). Assuming that $| k _ { \parallel } | \ll | k _ { \perp } |$ (cf. Sec. II.A), it can bej jcast as (Zonca et al., 2005)

$$
\begin{array}{l} \frac {\partial \delta g _ {z}}{\partial t} = - \mathcal {P} _ {0, 0, 0 ^ {\circ}} \left(\frac {e}{m} \frac {\partial}{\partial t} \langle \delta L _ {g} \rangle_ {z} \frac {\partial \bar {F} _ {0}}{\partial \mathcal {E}}\right) _ {0, 0} \\ + i \sum_ {m} \mathcal {P} _ {m, 0, 0 ^ {\circ}} \frac {c}{d \psi / d r} \frac {\partial}{\partial r} \sum_ {n} n \left(\delta g _ {n} \left\langle \delta L _ {g} \right\rangle_ {- n}\right) _ {m, 0}, \tag {4.181} \\ \end{array}
$$

where $\textstyle \sum _ { n }$ stands for a summation on toroidal mode numbers,specified as a subscript of fluctuating fields where needed. Inturn, the evolution equation for $\delta g _ { n }$ is

$$
\begin{array}{l} \left(\frac {\partial}{\partial t} - \frac {i n c}{d \psi / d r} \langle \delta L _ {g} \rangle_ {z} \frac {\partial}{\partial r} + v _ {\parallel} \nabla_ {\parallel} + \boldsymbol {v} _ {d} \cdot \boldsymbol {\nabla} _ {\perp}\right) \delta g _ {n} \\ = i \frac {e}{m} \left(Q \bar {F} _ {0} - \frac {n B _ {0}}{\Omega d \psi / d r} \mathcal {P} _ {0, 0, 0} \circ \frac {\partial \delta g _ {z}}{\partial r}\right) \langle \delta L _ {g} \rangle_ {n}. \tag {4.182} \\ \end{array}
$$

Here $Q { \bar { F } } _ { 0 }$ is defined as

$$
i Q \bar {F} _ {0} = - \frac {\partial \bar {F} _ {0}}{\partial \mathcal {E}} \frac {\partial}{\partial t} + \frac {\boldsymbol {b} \times \nabla \bar {F} _ {0}}{\Omega} \cdot \nabla , \tag {4.183}
$$

the contribution ∝ $\langle \delta L _ { g } \rangle$ on the left-hand side represents theh iDoppler-shifted mode frequency due to ZS, while the term∝ $\partial _ { r } \delta g$ on the right-hand side accounts for the “radialcorrugation” effect of PSZS (cf. Secs. IV.A, IV.D.6,and IV.D.7).

Equations (4.181) and (4.182) along with the field equa-tions for Alfvenic fluctuations, i.e., Eq. ´ (4.3) without themultiple-n coupling term, and Eqs. (2.26) and (2.30) for $\delta \phi _ { z }$and $\delta A _ { \parallel z }$ , respectively, fully characterize the short time-scalenonlinear evolution of DAWs and EPs. They are hence therelevant equations for the self-consistent evolution of PSZSexcited by EPs and related transport. These equations have sofar been investigated only in simplified limits, i.e., eitherdropping the contribution of wave-particle resonances (Chen,Lin, and White, 2000; Chen et al., 2001; Chen and Zonca,2007b, 2012, 2013; Guo, Chen, and Zonca, 2009)(cf. Sec. IV.C) or neglecting the effect of ZS, $\langle \delta L _ { g } \rangle _ { z }$h i(Zonca et al., 2000, 2005, 2006, 2007b). Thus, the simplifiedevolution equations for PSZS excited by EPs and relatedtransport, used hereafter, are the NLSE, Eq. (4.3), without themultiple-n coupling term, i.e., the Gross-Pitaevsky (Gross,1961; Pitaevskii, 1961) or Zakharov (Zakharov, 1968) equa-tion. The NLSE in turn is closed by Eqs. (4.181) and (4.182),rewritten as

$$
\frac {\partial F _ {0}}{\partial t} = i \mathcal {P} _ {0, 0, 0} \circ \sum_ {m} \mathcal {P} _ {m, 0, 0} \circ \frac {c}{d \psi / d r} \frac {\partial}{\partial r} \sum_ {n} n (\delta g _ {n} \langle \delta L _ {g} \rangle_ {- n}) _ {m, 0}, \tag {4.184}
$$

and

$$
\left(\frac {\partial}{\partial t} + v _ {\parallel} \nabla_ {\parallel} + \boldsymbol {v} _ {d} \cdot \boldsymbol {\nabla} _ {\perp}\right) \delta g _ {n} = i \frac {e}{m} Q F _ {0} \langle \delta L _ {g} \rangle_ {n}. \tag {4.185}
$$

Here $F _ { 0 } \equiv \bar { F } _ { 0 } + \mathcal { P } _ { 0 . 0 , 0 } \circ \varPhi g _ { \mathrm { : } }$ z. Furthermore, we note that for EPswith $\left| \omega _ { * E } \right| \gg \left| \omega _ { 0 } \right|$ Eq. (4.182) reduces to Eq. (4.185) exceptj  j j jfor an higher order term. These equations may be used toinvestigate a number of nonlinear dynamics problems involv-ing a generic DAW spectrum with ${ | \gamma _ { L } / \omega _ { 0 } | } \sim { | \omega _ { 0 } \tau _ { N L } | ^ { - 1 } } \ll 1$ ,j j j jaccounting the reaction of waves on the particle distributionfunction.

In order to simplify the present analysis further, we restrictEqs. (4.184) and (4.185) to precessional resonance withmagnetically trapped EPs while neglecting finite orbit widtheffects. Assuming $\left| \partial _ { t } \right| \sim n \bar { \omega } _ { d } \ll \omega _ { b } ,$ the second invariant $J ,$defined in $\operatorname { E q . }$ j j(4.159), becomes a constant of motion as $\mu .$Then the “bounce averaged” dynamics of magnetized toroidalplasma reduces to that of a nonautonomous 1D nonuniformsystem, i.e., to the model description adopted in the fishboneparadigm (Zonca et al., 2015b) and used hereafter to dem-onstrate that in the uniform plasma limit it reduces to thebump-on-tail paradigm. Using Eq. (4.157), we can write $\delta { \bar { g } } _ { n }$ ,the bounce averaged expression of $\delta g _ { n } .$ , as

$$
\delta \bar {g} _ {n} = e ^ {i n (\zeta - q \theta)} \sum_ {m} \mathcal {P} _ {m, n, 0} \circ \delta g _ {m, n}. \tag {4.186}
$$

Meanwhile,

$$
\delta \bar {\phi} _ {n} = e ^ {i n (\zeta - q \theta)} \sum_ {m} \mathcal {P} _ {m, n, 0} \circ \delta \phi_ {m, n} = e ^ {- i n q \theta} \overline {{e ^ {i n q \theta} \delta \phi_ {n}}}, \tag {4.187}
$$

with $\overline { { ( \cdot \cdot \cdot ) } } = \tau _ { b } ^ { - 1 } \oint ( \cdot \cdot \cdot ) d \theta / \dot { \theta }$ denoting bounce averaging.ð- - -Þ ¼ ð- - -ÞFurthermore, introducing the definition

$$
\delta g \equiv \delta K + i (e / m) Q \bar {F} _ {0} \partial_ {t} ^ {- 1} \langle \delta \psi_ {g} \rangle \tag {4.188}
$$

and adopting the notation of Eq. (4.124) for the Fourier-Laplace transform, Eq. (4.184) can be solved as

$$
\begin{array}{l} \hat {F} _ {0} (\omega) = \frac {i}{\omega} \mathrm{St} \hat {F} _ {0} (\omega) + \frac {i}{\omega} \hat {S} _ {0} (\omega) + \frac {i}{2 \pi \omega} \bar {F} _ {0} (0) \\ + \frac {n c}{\omega (d \psi / d r)} \frac {\partial}{\partial r} \int_ {- \infty} ^ {\infty} [ \delta \hat {\bar {\phi}} _ {k} (y) \delta \hat {\bar {K}} _ {- k} (\omega - y) \\ \left. - \delta \hat {\bar {\phi}} _ {- k} (y) \delta \hat {\bar {K}} _ {k} (\omega - y) \right] d y. \tag {4.189} \\ \end{array}
$$

Here we neglected the higher order contribution of reversibleprocesses [see Zonca et al. (2015b) for details]. We alsoincluded the effect of collisions, formally denoted by $\mathrm { S t } \hat { F } _ { 0 } ( \omega )$ ,and of an external source term $\hat { \boldsymbol S } _ { 0 } ( \omega )$ , while $\bar { F } _ { 0 } ( 0 )$ denotes theinitial value of $F _ { 0 }$ at $t = 0$ ð Þ ð Þ. Moreover, for clarity, we explicitly¼indicated dependences on ω only (and y as a dummyintegration frequency variable), and the summation on modenumbers has been replaced by an implicit summation on thesubscript k, which from now on will be short notation for$( m , n )$ . Meanwhile, for EP precessional resonance we readilyð Þobtain

$$
\delta \hat {\bar {K}} _ {k} (\omega) = \frac {e}{m} \int_ {- \infty} ^ {+ \infty} \frac {\hat {\omega} _ {d k}}{y} \frac {Q _ {k , y} \hat {F} _ {0} (\omega - y)}{n \bar {\omega} _ {d k} - \omega} \delta \hat {\bar {\phi}} _ {k} (y) d y, \tag {4.190}
$$

where the subscripts in $Q _ { k , y } \hat { F } _ { 0 }$ denote wave number andfrequency at which the operator defined by Eq. (4.183) mustbe evaluated; we introduced the definition

$$
e ^ {- i n q \theta} \overline {{e ^ {i n q \theta} \omega_ {d} \delta \phi_ {n}}} \equiv \hat {\omega} _ {d k} \delta \hat {\bar {\phi}} _ {k}. \tag {4.191}
$$

It can be verified that Eq. (4.190) gives the linear limit for$\hat { F } _ { 0 } ( \omega ) = ( 2 \pi \omega ) ^ { - 1 } i \bar { F } _ { 0 } ( 0 )$ . Substituting $\operatorname { E q } .$ . (4.190) intoð Þ ¼ ð Þ ð ÞEq. (4.189), one obtains

$$
\begin{array}{l} \hat {F} _ {0} (\omega) = \frac {i}{\omega} \operatorname{St} \hat {F} _ {0} (\omega) + \frac {i}{\omega} \hat {S} (\omega) + \frac {i}{2 \pi \omega} \bar {F} _ {0} (0) \\ + \frac {e}{m} \frac {n c}{\omega (d \psi / d r)} \frac {\partial}{\partial r} \iint_ {- \infty} ^ {\infty} \left[ \delta \hat {\bar {\phi}} _ {k} (y) \frac {\hat {\omega} _ {d - k}}{y ^ {\prime}} \right. \\ \times \frac {Q _ {- k , y ^ {\prime}} \hat {F} _ {0} (\omega - y - y ^ {\prime})}{- n \bar {\omega} _ {d - k} + y - \omega} \delta \hat {\bar {\phi}} _ {- k} (y ^ {\prime}) \\ \left. - \delta \hat {\bar {\phi}} _ {- k} (y) \frac {\hat {\omega} _ {d k}}{y ^ {\prime}} \frac {Q _ {k , y ^ {\prime}} \hat {F} _ {0} \left(\omega - y - y ^ {\prime}\right)}{n \bar {\omega} _ {d k} + y - \omega} \delta \hat {\bar {\phi}} _ {k} \left(y ^ {\prime}\right) \right] d y d y ^ {\prime}. \tag {4.192} \\ \end{array}
$$

This equation is the analog of Eq. (4.128), i.e., Dyson’sequation in quantum field theory, extended to the case ofnonuniform toroidal plasmas under investigation with theaddition of sources and collisions. Following Al’tshul’ andKarpman (1965) it is possible to show that in the case of manywaves with overlapping resonances Eq. (4.192) reduces to thequasilinear theory of a weakly turbulent plasma (Vedenov,Velikhov, and Sagdeev, 1961; Drummond and Pines, 1962), asnoted already for Eqs. (4.127) and (4.128). Similar toEq. (4.128), Eq. (4.192) can also be considered as a gener-alized quasilinear equation (Galeev, Karpman, and Sagdeev,1965) (cf. Sec. IV.D.1), including effects of equilibriumgeometries and plasma nonuniformity. It thus addressesresonance detuning and radial decoupling in wave-particleinteractions on the same footing, and the present approachmay be used to explore the transition of EP transport throughstochasticity threshold with all the necessary physicsingredients for a realistic comparison with experimentalobservations.

In Secs. IV.D.6 and IV.D.7, we focus on the case where theDAW spectrum is very narrow, e.g., the case of a periodicfluctuation (cf. Sec. IV.D.1), whose frequency may be slowlyevolving in time, $| \dot { \omega } _ { k } | \ll | \gamma _ { L k } \omega _ { k } |$ . Therefore, this case includesboth adiabatic $( | \dot { \omega } _ { k } | \ll \omega _ { B } ^ { 2 } )$ j and nonadiabatic $( | \dot { \omega } _ { k } | \lesssim \omega _ { B } ^ { 2 } )$ 号j j j jfrequency sweeping and may well represent the nonlineardynamic evolution of a single toroidal mode-number AE orEPM.26 Using the representation

$$
\delta \hat {\bar {\phi}} _ {k} (\omega) = \frac {i}{2 \pi} \frac {\delta \bar {\phi} _ {k 0} (r , \tau)}{\omega - \omega_ {k} (\tau)}, \tag {4.193}
$$

$$
\delta \hat {\bar {\phi}} _ {- k} (\omega) = \frac {i}{2 \pi} \frac {\delta \bar {\phi} _ {- k 0} (r , \tau)}{\omega + \omega_ {k} ^ {*} (\tau)},
$$

Equation (4.192) may be reduced to the following form:

$$
\begin{array}{l} \hat {F} _ {0} (\omega) = \frac {i}{\omega} \mathrm{St} \hat {F} _ {0} (\omega) + \frac {i}{\omega} \hat {S} (\omega) + \frac {i}{2 \pi \omega} \bar {F} _ {0} (0) \\ + \frac {e}{m} \frac {n c}{\omega (d \psi / d r)} \frac {\partial}{\partial r} \left\{\left[ \frac {Q _ {k , \omega_ {k} (\tau)} ^ {*}}{\omega_ {k} ^ {*} (\tau)} \frac {\hat {F} _ {0} (\omega - 2 i \gamma (\tau))}{\omega - \omega_ {k} (\tau) + n \bar {\omega} _ {d k}} \right. \right. \\ \left. \left. + \frac {Q _ {k , \omega_ {k} (\tau)}}{\omega_ {k} (\tau)} \frac {\hat {F} _ {0} (\omega - 2 i \gamma (\tau))}{\omega + \omega_ {k} ^ {*} (\tau) - n \bar {\omega} _ {d k}} \right] \hat {\omega} _ {d k} | \delta \bar {\phi} _ {k 0} (r, \tau) | ^ {2} \right\}. \tag {4.194} \\ \end{array}
$$

Here we explicitly denoted the slow time dependence of$\omega _ { k } ( \tau )$ , i.e., $| \dot { \omega } _ { k } | \ll | \gamma _ { L k } \omega _ { k } |$ . Furthermore, we kept the $( r , \tau )$ð Þ j j j jdependences explicit only in $\delta \bar { \phi } _ { 0 k }$ ð Þ, as they emphasize theimportant role of radial mode structures, which may changein time along with the particle distribution function.Meanwhile, $\gamma _ { k } ( \tau ) \equiv \mathbb { I m } [ \omega _ { k } ( \tau ) ]$ , $( - n ) \bar { \omega } _ { d - k } = - n \bar { \omega } _ { d k } , \hat { \omega } _ { d - k } =$$- \hat { \omega } _ { d k } , ~ Q _ { - k , - \omega _ { k } ^ { * } ( \tau ) } = - Q _ { k , \omega _ { k } ( \tau ) } ^ { * }$ Þ ð Þ ¼ ¼, and Eq. (4.193) is the analogð Þof Eq. (4.129) for frequency sweeping modes.

Equations (4.192) and (4.194) are the general formulationfor nonlinear DAW interactions with EPs adopting the fish-bone paradigm and thus may be used to demonstrate itsunification with the bump-on-tail paradigm (Zonca et al.,2015b). More specifically, the correspondence to the non-linear beam-plasma system (cf. Sec. IV.D.1) can be readilyestablished ignoring the effect of plasma nonuniformities andgeometry. That is, postulating constant $\delta \hat { \bar { \phi } } _ { k } ( \omega )$ fluctuations,and letting

$$
k _ {0} \frac {\partial}{\partial u} \leftrightarrow - \frac {m}{e} \frac {n c}{d \psi / d r} \frac {\partial}{\partial r}, \tag {4.195}
$$

and $n \bar { \omega } _ { d k } - \omega _ { k } \simeq n \bar { \omega } _ { d k 0 } ( r - r _ { 0 } ) / L _ { d k 0 } {  } k _ { 0 } u .$ , with $L _ { d k 0 }$ theð Þcharacteristic length of variation of $\bar { \omega } _ { d k } , ^ { 2 7 }$ one can draw aone-to-one correspondence between Eqs. (4.126) and (4.190)as well as between Eqs. (4.128) and (4.192), which becomeidentically the same. This also holds for the reduced forms,e.g., Eq. (4.194), once Eqs. (4.129) and (4.193) are intro-duced, respectively. As pointed out earlier and by Zonca et al.(2015b), this reduction of the general formulation illuminatesboth the validity limits of the bump-on-tail paradigm and itsapplicability conditions, as well as the qualitative and quanti-tative differences introduced by equilibrium geometry andplasma nonuniformity.

To be more precise, consider the uniform plasma limit as inEq. (4.195). Introducing a simple Krook collision operator,Eq. (4.192) then becomes

$$
\begin{array}{l} (- i \omega + \nu) \delta \hat {f} _ {0} (\omega) \\ = i \frac {e ^ {2} k _ {0} ^ {2}}{m ^ {2}} \frac {\partial}{\partial u} \iint_ {- \infty} ^ {\infty} \left[ \delta \hat {\phi} _ {k _ {0}} (y) \frac {- \partial_ {u} \hat {F} _ {0} (\omega - y - y ^ {\prime})}{y - k _ {0} u - \omega - i \nu} \delta \hat {\phi} _ {- k _ {0}} (y ^ {\prime}) \right. \\ \left. - \delta \hat {\phi} _ {- k _ {0}} (y) \frac {\partial_ {u} \hat {F} _ {0} \left(\omega - y - y ^ {\prime}\right)}{y + k _ {0} u - \omega - i \nu} \delta \hat {\phi} _ {k _ {0}} \left(y ^ {\prime}\right) \right] d y d y ^ {\prime}, \tag {4.196} \\ \end{array}
$$

when expressed for the nonlinear deviation $\delta \hat { f } _ { 0 } ( \omega )$ ofð Þthe particle distribution function from the equilibrium (initial)value $F _ { 0 } ( 0 ) = Q ( v ) / \nu ( v )$ (cf. Sec. IV.D.2.b). Theð Þ ¼ ð Þ ð Þiterative solution of Eq. (4.144) corresponds to taking$\hat { F } _ { 0 } ( \omega - y - y ^ { \prime } ) = i ( 2 \pi ) ^ { - 1 } \bar { F } _ { 0 } ( 0 ) ( \omega - y - y ^ { \prime } ) ^ { - 1 }$ in Eq. (4.196),ð Þ ¼ ð Þ ð Þð Þi.e., to considering only the first loop in the Dyson seriesschematically shown in Fig. 1. Moving to the t representation,the recursive solution of Eq. (4.196) is then obtained as

$$
\begin{array}{l} \left(\frac {\partial}{\partial t} + \nu\right) \delta f _ {0} \\ = i \frac {e ^ {2} k _ {0} ^ {2}}{m ^ {2}} \frac {\partial}{\partial u} \iint_ {- \infty} ^ {\infty} e ^ {- i (y + y ^ {\prime}) t} \left[ \delta \hat {\phi} _ {k _ {0}} (y) \frac {\partial_ {u} F _ {0} (0)}{y ^ {\prime} + k _ {0} u + i \nu} \delta \hat {\phi} _ {- k _ {0}} (y ^ {\prime}) \right. \\ \left. + \delta \hat {\phi} _ {- k _ {0}} (y) \frac {\partial_ {u} F _ {0} (0)}{y ^ {\prime} - k _ {0} u + i \nu} \delta \hat {\phi} _ {k _ {0}} \left(y ^ {\prime}\right) \right] d y d y ^ {\prime}, \tag {4.197} \\ \end{array}
$$

which is readily cast as

![](images/e78f30119f18df1bfc5f2eee7fa1e460638e0da044fc27cbfa77d15867d4cfa7.jpg)



FIG. 3. Radial profiles of $\beta _ { E }$ and $( m , n = 2 )$ Fourier components of the EPM scalar potential fluctuations during the linear growthð ¼ Þ(left), the end of the EPM avalanche (middle), and saturation phase (right). Time normalization is $\omega _ { A } t ,$ with $\omega _ { A } = v _ { A } / R _ { 0 }$ computed atthe magnetic axis. From Vlad et al., 2004.


$$
\begin{array}{l} \left(\frac {\partial}{\partial t} + \nu\right) \delta f _ {0} = \frac {\omega_ {B} ^ {2} (t)}{4} \frac {\partial}{\partial k _ {0} u} \int_ {0} ^ {t} \left[ e ^ {- (\nu + i k _ {0} u) (t - t ^ {\prime})} + \mathrm{c.c.} \right] \omega_ {B} ^ {2} (t ^ {\prime}) \\ \times \frac {\partial F _ {0} (0)}{\partial k _ {0} u} d t ^ {\prime}. \tag {4.198} \\ \end{array}
$$

This equation coincides with Eq. (4.144) noting that here$\omega _ { B } ^ { 4 } \equiv \bar { 4 ( \boldsymbol { e } / m ) ^ { 2 } } k _ { 0 } ^ { 4 } | \delta \phi _ { k _ { 0 } } | ^ { 2 }$ , in order to preserve the same nor-ð Þ j jmalizations of Fourier amplitudes used in Sec. IV.D.2.b. Thus,this is proof that the fishbone paradigm reduces to the bump-on-tail paradigm in the uniform plasma limit.

Finally, as elucidation of Eq. (4.194) in the uniform plasmacase, we follow Al’tshul’ and Karpman (1965) and assumethat the periodic fluctuation of Eq. (4.193) is weakly growing$( \gamma _ { L } \ll \omega _ { B } )$ such that Eq. (4.194), with no sources andcollisions and accounting for Eq. (4.195), yields the solutionof Eq. (4.130). Here we remind one that Eq. (4.130) describesthe oscillations of particles that are trapped in the wave, which,however, do not decay in time as expected as a consequence ofphase mixing. This limitation is not significant for theanalyses of Secs. IV.D.6 and IV.D.7, since phase lockingmakes wave-particle trapping essentially ineffective; de factosuppressing harmonic generation.

# 6. Nonlinear dynamics of energetic-particle modes andavalanches

The novel feature of EPM nonlinear dynamics in contrast tothat of AEs is the interplay between EP transport and modestructure evolution, which is crucially influenced by thestructure of the SAW continuous spectrum (Briguglio,Zonca, and Vlad, 1998) [see also Vlad, Zonca, andBriguglio (1999), Briguglio et al. (2002, 2007), Vlad et al.(2004, 2006, 2009), and Bierwage et al. (2011, 2012)].

The first analysis of EPM nonlinear behavior was given byBriguglio, Zonca, and Vlad (1998), reporting numericalresults from hybrid MHD-gyrokinetic simulations. In thatwork, it was shown that unlike in the TAE case EPMsaturation occurs because of “macroscopic outward displace-ment of the energetic-ion population,” which is characterizedby a convective secular process. There it was also shown thatMHD nonlinearities weakly affect the EPM evolution bydirect comparison of two different simulations, carried outwithout and with MHD mode-mode couplings. These resultsare consistent with theoretical analyses showing the funda-mental role played by EPs in determining EPM dispersiveproperties and threshold conditions (Chen, 1994; Chen andZonca, 1995; Zonca and Chen, 1996) as well as radial modestructure and spatial localization (Zonca and Chen,1996, 2000).

Most of the distinctive features of low mode-number EPMsare the same as those typical of fishbone modes(cf. Sec. IV.D.7). However, the nonperturbative interplay ofEP transport with mode structures is peculiar to EPM and ismost evident as well as relevant for high mode numberstypical of ITER (Briguglio et al., 2002; Vlad et al., 2004;Zonca et al., 2005), since the characteristic scales of EPprofiles are longer than the typical mode width (Zonca andChen, 2000). In these conditions and for sufficiently strongwave-particle power exchange, EP transport occurs in ava-lanches (Zonca et al., 2015a, 2015b), i.e., as a secular lossprocess accompanied by a convectively amplified EPM wavepacket (Briguglio et al., 2002; Vlad et al., 2004; Zonca et al.,2005) and a local gradient steepening of the EP pressureprofile, followed by a relaxation phase (Zonca et al., 2006).This mechanism was demonstrated with hybrid MHD-gyrokinetic numerical simulation results by Vlad et al.

(2004), investigating the EPM nonlinear dynamics in theITER-FEAT (the refined design of the Fusion EnergyAdvanced Reactor) reversed-shear scenario (see Sec. V.Bfor more details). The simulation results are summarized inFig. 3, where $\beta _ { E }$ radial profiles are shown along with m; nð ÞFourier components of the EPM scalar potential fluctuationsduring the linear growth (left), the end of the EPM avalanche(middle), and saturation phase (right). Meanwhile, Fig. 4 givesevidence of the peak EP pressure gradient value steepening atthe location where the EPM wave packet is localized (Zoncaand Chen, 2000; Zonca et al., 2005). Thus, an EPM avalancheconsists of an unstable wave packet that is convectivelyamplified as it radially propagates outward, in phase withthe strengthening EP free-energy source (pressure gradient).This process continues as long as the EPM wave packet can beamplified by resonant wave-particle interactions. Eventually,the mode saturates due to radial decoupling and relativestrengthening of background damping due to plasma non-uniformity. EP transport meanwhile becomes diffusive and thepressure gradient relaxes (Zonca et al., 2006) as shown inFig. 4. Similar results were obtained by Briguglio et al. (2002)studying EP transport in hollow current profile plasmas andshowing that the minimum-q magnetic surface is the naturallocation, where the radial propagations of EPM induced EPavalanches are expected to stop.

These characteristic EPM nonlinear dynamics werestudied analytically by Zonca et al. (2005) in connectionwith the transition from local to mesoscale EP redistributions(cf. Sec. IV.D.5). For simplicity, we analyze EPM excitationby precessional resonance with EPs adopting the fishboneparadigm (cf. Sec. IV.D.5.b). We also in order to compareanalytic theory with hybrid MHD-gyrokinetic simulations ofEPM avalanches assume the following initial (equilibrium) EPisotropic slowing down distribution function:

$$
\bar {F} _ {0} = \frac {3 P _ {0 E}}{4 \pi E _ {F}} \frac {H (E _ {F} / m _ {E} - \mathcal {E})}{(2 \mathcal {E}) ^ {3 / 2} + (2 E _ {c} / m _ {E}) ^ {3 / 2}}. \tag {4.199}
$$

Here H denotes the Heaviside step function and the normali-zation condition is chosen such that the EP energy density is$( 3 / 2 ) P _ { 0 E }$ for $E _ { F } \gg E _ { c } .$ This condition also implies that EPð Þenergy is predominantly transferred to thermal electrons bycollisional friction (Stix, 1972) as it occurs for α particles infusion plasmas. Furthermore, we ignore source and collisionterms in Eq. (4.194). The analysis consequently is thenreduced to computing the nonlinear contribution to $\delta \bar { W } _ { n k } .$which considering Eq. (3.29) together with Eq. (4.190) can bewritten as

$$
\begin{array}{l} \delta \bar {W} _ {n k} = \int \mathcal {E} d \mathcal {E} d \lambda \sum_ {v _ {\parallel} / | v _ {\parallel} | = \pm} \frac {\pi^ {2} q R _ {0}}{c ^ {2} k _ {\vartheta} ^ {2} | s |} \frac {e ^ {2}}{m} \left(\frac {\tau_ {b} n ^ {2} \bar {\omega} _ {d n} ^ {2}}{\omega (\tau)}\right) \\ \times \int_ {- \infty} ^ {+ \infty} \frac {\omega + \omega (\tau)}{n \bar {\omega} _ {d n} - \omega (\tau) - \omega} e ^ {- i \omega t} Q _ {k, \omega (\tau)} \hat {F} _ {0} (\omega) d \omega , \tag {4.200} \\ \end{array}
$$

where $\tau _ { b } = 2 \pi / \omega _ { b }$ . Note that here $\omega ( \tau ) = \omega _ { 0 } ( \tau ) + i \gamma ( \tau )$ is¼ ð Þ ¼ ð Þ þ ð Þthe slowly changing frequency of the periodic EPM allowingnonadiabatic frequency chirping. With the notations ofSec. IV.A and the use of Eq. (4.194), the nonlinear contri-bution to $\delta \hat { W } _ { n k }$ can be written as

$$
\begin{array}{l} \delta \bar {W} _ {n k} ^ {N L} \simeq i \int \mathcal {E} d \mathcal {E} d \lambda \sum_ {v _ {\parallel} / | v _ {\parallel} | = \pm} \frac {\pi^ {2} q R _ {0}}{c ^ {2} k _ {\vartheta} ^ {2} | s |} \frac {e ^ {2}}{m} \left(\frac {\tau_ {b} n ^ {2} \bar {\omega} _ {d n} ^ {2}}{\omega (\tau)}\right) k _ {\vartheta} ^ {2} v _ {E} ^ {2} \rho_ {L E} ^ {2} \\ \times \partial_ {t} ^ {- 2} \frac {\partial^ {2}}{\partial r ^ {2}} \left[ \left(\int_ {- \infty} ^ {+ \infty} \frac {n \bar {\omega} _ {d n} (\gamma - i \omega) e ^ {- i \omega t} Q _ {k , \omega (\tau)} \hat {F} _ {0} (\omega)}{(n \bar {\omega} _ {d n} - \omega_ {0}) ^ {2} + (\gamma - i \omega) ^ {2}} d \omega\right) \right. \\ \left. \times \left| \frac {e _ {E}}{T _ {E}} \delta \bar {\phi} _ {n} (r, t) \right| ^ {2} \right], \tag {4.201} \\ \end{array}
$$

where $v _ { E } ^ { 2 } = T _ { E } / m _ { E } , T _ { E } = E _ { F } / m _ { E } , \rho _ { L E } ^ { 2 } = v _ { E } ^ { 2 } / \Omega _ { E } ^ { 2 }$ , and $\partial _ { t } ^ { - 2 }$¼denotes the action of $- ( \omega + 2 i \gamma ) ^ { - 2 }$ ¼under the integration inð þ Þdω. Meanwhile, the fluctuation intensity in Eq. (4.201) can berewritten as

$$
\begin{array}{l} \left| \frac {e _ {E}}{T _ {E}} \delta \bar {\phi} _ {n} (r, t) \right| ^ {2} = (2 \pi) ^ {2} \left| \frac {e _ {E}}{T _ {E}} A _ {n} (r, t) \right| ^ {2} \\ \times \sum_ {\ell , \ell^ {\prime}} e ^ {- 2 \pi i n q \ell^ {\prime}} \overline {{\left. \frac {\delta \hat {\Phi} _ {- n} ^ {\dagger}}{\hat {\kappa} _ {\perp}} \right| _ {\vartheta = 2 \pi (\ell - \ell^ {\prime})}}} \overline {{\left. \frac {\delta \hat {\Phi} _ {n}}{\hat {\kappa} _ {\perp}} \right| _ {\vartheta = 2 \pi \ell}}} \cdot \tag {4.202} \\ \end{array}
$$

Here we used the mode structure decomposition and notationsof Eqs. (3.23) and (4.187). Equation (4.202) demonstrates theexistence of fine radial structures of the order of or less than$| n q ^ { \prime } | ^ { - 1 }$ , due to nonlinear modulations via wave-particlej jinteractions of the EP radial profiles. While such finestructures are visible in mode structures shown in Fig. 3,they are smoothed out in the pressure profiles due to velocity-space integration. These features are very general and wererecently observed in gyrokinetic numerical simulationsaddressing the effect of ion temperature gradient turbulencedriven zonal flows on nonlinear SAW dynamics excited by

EPs (Bass and Waltz, 2010) (cf. Sec. VI.B). These finestructures were demonstrated to be modulationally stablebelow a critical threshold amplitude of the driving modes(Zonca et al., 2000). For this reason, we consider for now onlythe $\ell ^ { \prime } = 0$ component in Eq. (4.202). We will later discuss the¼conditions under which radial corrugations in the EP profilesare produced spontaneously. Thus, Eq. (4.202) can be rewrit-ten as (cf. Sec. III.C)

$$
\begin{array}{l} \left| \frac {e _ {E}}{T _ {E}} \delta \bar {\phi} _ {n} (r, t) \right| ^ {2} \simeq \frac {2 \pi^ {2}}{| s |} (\delta \hat {\Phi} _ {- n 0} ^ {\dagger} \delta \hat {\Phi} _ {n 0}) \left| \frac {e _ {E}}{T _ {E}} A _ {n} (r, t) \right| ^ {2} \\ \equiv | \bar {A} _ {n} (r, t) | ^ {2}, \tag {4.203} \\ \end{array}
$$

where normalizations are consistent with those of Zoncaet al. (2005).

Equation (4.201) can be used to formally write the EPMnonlinear equation (Zonca et al., 2005, 2006)

$$
D _ {n} (x, - i \partial_ {x}, \omega_ {0} (t) + i \partial_ {t}) \bar {A} _ {n 0} (x, t) = \delta \bar {W} _ {n k} ^ {N L} \bar {A} _ {n 0} (x, t), \tag {4.204}
$$

where the fast time dependence has been isolated and$\bar { A } _ { n } ( r , t ) \equiv \bar { A } _ { n 0 } ( x , t ) \exp [ - i \int ^ { t } \omega _ { 0 } ( t ^ { \prime } ) d t ^ { \prime } ]$ . Equations (4.201)ð Þ ð Þ ½ ð Þ and (4.204) are closed by the leading order evolution equationfor $F _ { 0 } ( t )$ , i.e.,

$$
\frac {\partial}{\partial t} F _ {0} (t) \simeq 2 k _ {\vartheta} ^ {2} v _ {E} ^ {2} \rho_ {L E} ^ {2} \left(\frac {n \bar {\omega} _ {d n}}{\omega_ {0}}\right)
$$

$$
\times \frac {\partial}{\partial r} \left[ \left(\int_ {- \infty} ^ {+ \infty} \frac {(\gamma - i \omega)}{(n \bar {\omega} _ {d n} - \omega_ {0}) ^ {2} + (\gamma - i \omega) ^ {2}} \right. \right.
$$

$$
\left. \times e ^ {- i \omega t} \frac {\partial \hat {F} _ {0} (\omega)}{\partial r} d \omega\right) | \bar {A} _ {n 0} (r, t) | ^ {2} ]. \tag {4.205}
$$

Note that here we ignored terms $\propto \ S \mathrm { t } \hat { F } _ { 0 } ( \omega )$ and $\propto \hat { S } ( \omega )$ inð Þ ð ÞEq. (4.194), which, however, can be readily included(cf. Sec. IV.D.7). Furthermore, as in the case ofEq. (4.201), $\partial _ { t } ^ { - 1 }$ formally applied on the right-hand sidewhen explicitly integrating Eq. (4.205) denotes the action of$( - i \omega + 2 \gamma ) ^ { - 1 }$ under the integration in dω.

þ ÞThe complex features of EPM nonlinear dynamics andmore generally of DAW resonantly excited by EPs are visiblefrom the structure of Eq. (4.205). For sufficiently strong(nonperturbative) EP drive, as in the case of EPM, radialstructures of $\hat { F } _ { 0 } ( \omega )$ and $\left| { \bar { A } } _ { n 0 } \right|$ vary self-consistently and favorð Þ j jthe most unstable growing mode, i.e., the maximization ofwave-particle power exchange. Therefore, the mode fre-quency continuously readjusts to the resonance conditiondue to mode dispersive properties and radial envelope struc-tures. In turn, particles are most effectively transported out-ward as they amplify the mode. In Eq. (4.205), phase lockingand frequency chirping ensure that $\propto ( n \bar { \omega } _ { d n } - \omega _ { 0 } ) ^ { 2 }$ in theð Þdenominator is essentially vanishing for resonant particles.Thus, the nature of Eq. (4.205) could change from parabolic tohyperbolic for phase-locked particles that play a crucial role inthe EPM avalanche of Fig. 3. The hyperbolic nature isintrinsically connected with ballistic resonant particletransport.

The solution of Eqs. (4.201), (4.204), and (4.205) in theearly phase of the EPM wave-packet convective amplification(Zonca et al., 2005) is summarized hereafter in order toillustrate the underlying physics (Zonca et al., 2015b). Weassume that the nonlinear distortion of the EP distributionfunction is sufficiently small that $\hat { F } _ { 0 } ( \omega )$ in Eq. (4.201) takeson its equilibrium value, i.e., $\hat { F } _ { 0 } ( \omega ) = ( 2 \pi \omega ) ^ { - 1 } i \bar { F } _ { 0 } ( 0 )$ , with$\bar { F } _ { 0 } ( 0 )$ ð Þchosen as in Eq. (4.199) and

$$
\alpha_ {E} = \alpha_ {E 0} \exp \left(- \frac {(r - r _ {0}) ^ {2}}{L _ {p E} ^ {2}}\right) \simeq \alpha_ {E 0} \left(1 - \frac {x ^ {2} / s ^ {2}}{k _ {\vartheta} ^ {2} L _ {p E} ^ {2}}\right), \tag {4.206}
$$

with $\alpha _ { E } = - 8 \pi R _ { 0 } q ^ { 2 } P _ { 0 E } ^ { \prime } / B _ { 0 } ^ { 2 } , \alpha _ { E 0 } = \alpha _ { E } ( r = r _ { 0 } )$ , and $x =$$\lvert s k _ { \vartheta } \rvert ( r - r _ { 0 } )$ ¼ ð ¼ Þ ¼. Assuming that the resonant EPs are deeplyj jð Þmagnetically trapped, $\delta { \bar { W } } _ { n k } ^ { N L }$ can be reduced to

$$
\delta \bar {W} _ {n k 0} ^ {N L} \simeq \frac {3 \pi (r / R _ {0}) ^ {1 / 2} \alpha_ {E}}{8 \sqrt {2} | s |} i \pi \frac {\omega_ {0}}{\bar {\omega} _ {d F}} k _ {\vartheta} ^ {2} v _ {E} ^ {2} \rho_ {L E} ^ {2} \partial_ {t} ^ {- 2} \frac {\partial^ {2}}{\partial r ^ {2}} | \bar {A} _ {n 0} | ^ {2}, \tag {4.207}
$$

where $\bar { \omega } _ { d F } \equiv n \bar { \omega } _ { d n } ( E = E _ { F } )$ , and we assumed that the radialscale of $\alpha _ { E }$ ð ¼ Þis longer than that of $\vert \bar { A } _ { n 0 } \vert .$ . In Eq. (4.207), it isj jcrucial to note that the entire right-hand side is computed atthe instantaneous frequency $\omega _ { 0 }$ and at the radial location of theEPM wave packet. With $\delta \hat { W } _ { n k 0 } ^ { N L }$ replacing $\delta \hat W _ { n k } ^ { N L }$ , Eq. (4.204)recovers the nonlinear EPM envelope equation of Zonca et al.(2005), whose solution can be expressed as the convectivelyamplified propagating (self-similar) wave packet

$$
\bar {A} _ {n 0} (\xi , t) = \bar {U} (\xi) e ^ {\int_ {0} ^ {t} \gamma (t ^ {\prime}) d t ^ {\prime}}, \tag {4.208}
$$

with ξ given by

$$
\begin{array}{l} \xi - \xi_ {0} \equiv \frac {k _ {n 0}}{| s k _ {\vartheta} |} (x - x _ {0}) \\ \equiv \frac {k _ {n 0}}{| s k _ {\vartheta} |} \left(x - | s k _ {\vartheta} | \int_ {0} ^ {t} v _ {g} (t ^ {\prime}) d t ^ {\prime}\right), \tag {4.209} \\ \end{array}
$$

$k _ { n 0 }$ denoting the nonlinear wave vector, and $v _ { g }$ denoting thenonlinear group velocity. Adopting the usual procedure, onefirst balances the nonlinear term in Eq. (4.204), for$\delta \bar { W } _ { n k } ^ { N L } \to \delta \bar { W } _ { n k 0 } ^ { N L }$ , with the linear dispersiveness in $D _ { n } .$ , whichfor moderate values of $\left( s , \alpha = - R _ { 0 } q ^ { 2 } \beta ^ { \prime } \right)$ is given by

$$
D _ {n} \simeq i \Lambda_ {T} - \frac {| s | \pi}{8} \left(1 + 2 \kappa (s) - \frac {\alpha}{\alpha_ {c r}}\right) - \frac {| s | \pi}{8} \kappa (s) \frac {\partial^ {2}}{\partial x ^ {2}}
$$

$$
- \frac {3 \pi (r / R _ {0}) ^ {1 / 2}}{8 \sqrt {2} | s |} \alpha_ {E 0} \left(1 - \frac {x ^ {2} / s ^ {2}}{k _ {\vartheta} ^ {2} L _ {p E} ^ {2}}\right)
$$

$$
\times \left\{1 + \frac {\omega}{\bar {\omega} _ {d F}} \left[ \ln \left(\frac {\bar {\omega} _ {d F}}{\omega} - 1\right) + i \pi \right] \right\}. \tag {4.210}
$$

Here $D _ { n } = i \Lambda _ { T } - ( \delta \bar { W } _ { n f } ^ { L } + \delta \bar { W } _ { n k } ^ { L } )$ as in Eq. (3.30), $\Lambda _ { T } =$$( 1 / 2 ) ( \Gamma _ { + } / \Gamma _ { - } ) ^ { 1 / 2 }$ (cf. Sec. IV.C.2), $\alpha _ { c r } = s ^ { 2 } / ( 1 + | s | )$ , and$\kappa ( s ) \simeq ( 1 / 2 ) ( 1 + 1 / | s | ) e ^ { - 1 / | s | }$ ¼ ð þ j jÞ(Zonca and Chen, 1992, 1993;ð Þ ð Þð þ j jÞChen and Zonca, 1995). This optimal balance gives (Zoncaet al., 2015b)

$$
v _ {g} = \lambda_ {g} \hat {v} _ {E \times B}, \quad k _ {n 0} ^ {2} = \frac {k _ {\vartheta} ^ {2}}{\lambda_ {g} ^ {2}} \frac {s ^ {2} \mathbb {I m} \delta \bar {W} _ {n k} ^ {L} (\omega_ {0})}{\partial^ {2} D _ {n} / \partial \theta_ {k 0} ^ {2}}, \tag {4.211}
$$

where $\hat { v } _ { E \times B } = ( - k _ { \vartheta } c / B _ { 0 } )$ max $\left[ \delta \bar { \phi } _ { n } ( \boldsymbol { r } , t ) \right]$ is the EP peakradial $\mathbfcal { E } \times \mathbfcal { B }$ ¼ ðvelocity, $\theta _ { k 0 } \equiv - i \partial _ { x } ,$ ð Þ, and $\lambda _ { g }$ is a controlparameter to be determined as specified by Eq. (4.215).Meanwhile,

letting $\bar { U } ( \xi ) \equiv e ^ { i \epsilon _ { g } \xi } U ( \xi )$ , with $U ( \xi ) \equiv e ^ { i \varphi ( \xi ) } W ( \xi )$ and $\epsilon _ { g } \equiv$$\lambda _ { g } ^ { 2 } k _ { n 0 } v _ { g } ( \mathbb { I m } \delta \bar { W } _ { n k } ^ { L } ) ^ { - 1 } \partial \mathbb { R e } \delta \bar { W } _ { n k } ^ { L } / \partial \omega _ { 0 } , U ( \xi )$ ð Þsatisfies the follow-ing nonlinear Zonca-Chen equation:

$$
\partial_ {\xi} ^ {2} U = (\lambda_ {0} - \epsilon_ {g} ^ {2}) U - 2 i U | U | ^ {2}, \tag {4.212}
$$

which is a particular case of the complex Ginzburg-Landauequation (van Saarloos and Hohenberg, 1992; Conte andMusette, 1993). The solution of Eq. (4.212), discussed byZonca et al. (2015b) in the limit $\epsilon _ { g }  0 \ :$ , is shown inFig. 5 and is given by $W ( \xi ) = \mathrm { s e c h } [ ( \sqrt { 2 } / 3 ) ^ { 1 / 2 } \xi ] , ~ \varphi ( \xi ) =$$- { \sqrt { 2 } }$ ln cosh $[ ( { \sqrt { 2 } } / 3 ) ^ { 1 / 2 } \xi ]$ ð Þ ¼ ½ð Þ, for the value of $\lambda _ { 0 } - \epsilon _ { g } ^ { 2 } =$$- \sqrt { 2 } / 3 + i ( 4 / 3 ) \simeq - 0 . 4 7 + i 1 . 3 3$ , which corresponds toþ ð Þ þthe ground state of the corresponding complex nonlinearoscillator. Using Eqs. (4.210)–(4.212), the mode frequencyand growth rate are then defined by the dispersion relation(computed at $x = x _ { 0 } )$ 号

$$
\left. D _ {n} ^ {L \ell} (\omega) \right| _ {x = x _ {0}} - \frac {\lambda_ {0}}{2 \lambda_ {g} ^ {2}} \mathbb {I} \mathrm{m} \delta \bar {W} _ {n k} ^ {L} \left(\omega_ {0}\right) | _ {x = x _ {0}} = 0, \tag {4.213}
$$

where

$$
D _ {n} ^ {L \ell} (\omega) = i [ \Lambda_ {T} (\omega_ {0}) - \mathbb {I m} \delta \bar {W} _ {n k} ^ {L} (\omega_ {0}) ] - [ \delta \bar {W} _ {n f} ^ {L} + \mathbb {R e} \delta \bar {W} _ {n k} ^ {L} (\omega_ {0}) ]
$$

$$
- \left(\omega_ {0} \frac {\partial \mathbb {R e} \delta \bar {W} _ {n k} ^ {L} (\omega_ {0})}{\partial \omega_ {0}}\right) i \frac {\gamma}{\omega_ {0}} \tag {4.214}
$$

is the local linear EPM dispersion relation obtained fromEq. (4.210) neglecting the linear dispersiveness term $\propto \partial _ { x } ^ { 2 }$ .Equation (4.213) through the ∝ $\lambda _ { g } ^ { - 2 }$ term is the nonlinearextension of the linear EPM dispersion relation (Zonca and

Chen, 2000). It describes a one-parameter family $\lambda _ { g }$ of EPMwave packets that are convectively amplified as they radiallypropagate with group velocity $\sim \hat { v } _ { E \times B } .$ The value of $\lambda _ { g } ^ { 2 }$ for thedominant mode is determined by maximizing the wave-particle power transfer in the phase locking regime, i.e.,

$$
\frac {d \gamma}{d \lambda_ {g} ^ {2}} = \frac {\partial \gamma}{\partial \lambda_ {g} ^ {2}} + \frac {\partial \gamma}{\partial \omega_ {0}} \frac {d \omega_ {0}}{d \lambda_ {g} ^ {2}} = 0. \tag {4.215}
$$

This equation has a solution $\lambda _ { g } ^ { 2 } \lesssim 1$ due to the optimal orderingin the nonlinear dispersion relation and to the fact that$d \gamma / d \lambda _ { g } ^ { 2 } > 0$ for $\lambda _ { g } ^ { 2 } \to 0 .$ , while $d \gamma / d \lambda _ { g } ^ { 2 } < 0$ for $\lambda _ { g } ^ { 2 } \to \infty$ . Fortypical tokamak parameters, one obtains $\lambda _ { g } \simeq 0 . 5 - 0 . 6$ with aspread $\Delta \lambda _ { g } \simeq \Delta \lambda _ { g } ^ { 2 } \simeq \gamma ^ { 1 / 2 } [ - d ^ { 2 } \gamma / ( d \lambda _ { g } ^ { 2 } ) ^ { 2 } ] ^ { - 1 / 2 } \sim 0 . 1$ . This isreadily verified to yield phase locking of the EPM wavepacket with the dominant resonant particle fraction contrib-uting to wave-particle power exchange (Zonca et al., 2015b).

In the initial EPM avalanche phase, characterized by phaselocking and wave-packet convective amplification,Eq. (4.213) yields a frequency shift Δω relative to the “linear”(initial) mode frequency $\omega _ { 0 L }$ (Zonca et al., 2005),

$$
\frac {\Delta \omega}{\omega_ {0 L}} \simeq (s - 1) \frac {x _ {0}}{| s k _ {\vartheta} r _ {0} |} = \frac {s - 1}{r _ {0}} \int_ {0} ^ {t} v _ {g} (t ^ {\prime}) d t ^ {\prime}, \tag {4.216}
$$

i.e., a frequency chirping rate that is proportional to the modeamplitude, as discussed at the beginning of Sec. IV.D.5.Meanwhile, Eq. (4.213) also shows that the EPM wave packetcan be convectively amplified, yielding the avalanchingprocess of Fig. 3, as long as the strengthening of the modedrive, due to pressure gradient steepening, compensates thereduced drive, due to equilibrium nonuniformities.Equilibrium geometry and plasma nonuniformities influencethe wave-packet propagation speed and characteristic width aswell. Because of its form, the intensity of the convectivelyamplified wave packet grows as the square of the distance inanalogy with the superradiance (Dicke, 1954) operationregime of a free-electron laser (FEL), where the peak poweralso increases as the square of the distance along the undulator(Bonifacio et al., 1990, 1994; Giannessi, Musumeci, andSpampinati, 2005; Watanabe et al., 2007). The mechanism bywhich EPs eventually lose resonance by residual resonancedetuning and are substituted by new resonant EPs reinforcesthis analogy (Zonca et al., 2015b). The EPM wave-packetpropagation could generally be in either radial directions.However, outward propagation is favored as the moving wavepacket can more easily maintain the phase locking conditionwith the larger fraction of EPs that are transported outwardwhile driving the mode, due to the conservation of theHamiltonian in the extended phase space. Another importantfactor that may break the symmetry in the radial propagationdirection is equilibrium nonuniformity, associated with bothEP profiles and continuum damping. Thus, unless radialnonuniformity inhibits outward propagation, frequency chirp-ing is predicted to be generally downward for EPM avalancheevents, since characteristic EP resonant frequencies areradially decreasing for typical equilibrium radial profiles.

As a final point, we analyze the conditions under whichradial corrugations in the EP profiles, discussed in connectionwith Eq. (4.202), are excited spontaneously (Zonca et al.,

2000). Following the same procedure introduced inSec. IV.C.2, the nonlinear dispersion relation for the EPMmodulational instability can be written as

$$
\begin{array}{l} \left| \frac {\partial D _ {0}}{\partial \omega_ {0}} \right| ^ {2} [ \Delta_ {T} ^ {2} - (\omega_ {z} + i \gamma_ {d}) ^ {2} ] \\ + \frac {4 i \gamma_ {M} ^ {2}}{(\omega_ {z} + 2 i \gamma) ^ {2}} \left((\omega_ {z} + i \gamma_ {d}) \frac {\partial \mathbb {R e} D _ {0}}{\partial \omega_ {0}} - i \Delta_ {T} \frac {\partial \mathbb {I m} D _ {0}}{\partial \omega_ {0}}\right) \\ + \frac {3 \gamma_ {M} ^ {4}}{(\omega_ {z} + 2 i \gamma) ^ {4}} = 0. \tag {4.217} \\ \end{array}
$$

Here $D _ { 0 }$ stands for $D _ { n }$ of the EPM pump, $\gamma _ { d }$ is the sidebanddamping, and $\Delta _ { T }$ the frequency mismatch, while

$$
\gamma_ {M} ^ {2} = \frac {3 \pi^ {2} (r / R _ {0}) ^ {1 / 2} \alpha_ {E}}{8 \sqrt {2} | s |} \frac {\omega_ {0}}{\bar {\omega} _ {d F}} k _ {g} ^ {2} \rho_ {L E} ^ {2} k _ {z} ^ {2} v _ {E} ^ {2} | \bar {A} _ {0} | ^ {2}. \tag {4.218}
$$

Equation (4.217) shows common features with the dispersionrelation of ZS induced by finite-amplitude TAE, discussedin Sec. IV.C.2. The novel element here is that resonantwave-particle interactions typically produce modulationalinstability of the EP pressure profile (Vlad et al., 2004;Zonca et al., 2006) characterized by both finite growth rateand real frequency shift (Zonca et al., 2000). As pointed out inSec. IV.C.2, all physical processes yielding fluctuation ampli-tude modulation may result in nonlinear splitting of thecorresponding spectral lines. From ordering considerations,it is evident that the onset condition for the EPM inducedmodulational instability gives $\left| \omega _ { z } \right| \sim \epsilon _ { 0 } \omega _ { 0 } \sim \gamma _ { d } \sim \gamma \sim$$\gamma _ { M } / | \Delta _ { T } / \omega _ { 0 } | ^ { 1 / 2 }$ , with $\Delta _ { T } \sim \epsilon _ { 0 } \omega _ { 0 }$ j j(Zonca et al., 2000; Zoncaj jand Chen, 2014c). Thus, using Eq. (4.203) the thresholdcondition for $| \delta B _ { r } / B _ { 0 } |$ in this case is, respectively, ${ \sim } \epsilon _ { 0 } ^ { 1 / 4 } \alpha _ { E } ^ { - 1 / 2 }$and ${ \sim } { \epsilon } _ { 0 } ^ { 1 / 2 } q ^ { - 1 } \alpha _ { E } ^ { - 1 / 2 }$ j j−1α−1=2E higher than when TAE induced ZS aredominated by the zonal current or zonal flows(cf. Sec. IV.C.2). These results suggest that for sufficientlystrong EP drive, i.e., sufficiently high $\alpha _ { E } ,$ , ZS are expected tonot significantly modify the nonlinear EPM dynamics(Zonca et al., 2000). In particular, when analyzing themodulational instability of EPM driven by EP transit reso-nance, the criterion for neglecting the effect of zonal flowsbecomes $\alpha _ { E } \gg \epsilon _ { 0 } ^ { 3 / 2 } / q ^ { 2 }$ , as the EPM drive is not reduced bythe trapped particle fraction. This is consistent with theempirical scaling $\alpha _ { E } > \beta _ { e } q ^ { 2 } , \beta _ { e }$ being the thermal electronplasma β, obtained from numerical gyrokinetic simulationresults (Bass and Waltz, 2010).

Finally, it is worthwhile to make some further generalremarks and comments on this analysis. Note that Eq. (4.212)is similar to that of a nonlinear oscillator in the so-called“Sagdeev potential” $\begin{array} { r } { V = ( - U ^ { 2 } + U ^ { 4 } ) / 2 } \end{array}$ , which generates theequation of motion

$$
\partial_ {\xi} ^ {2} U = U - 2 U ^ {3}, \tag {4.219}
$$

and gives $U = \operatorname { s e c h } ( \xi )$ . This form appears in solitonlike¼ ð Þsolutions of NLSE, e.g., the Gross-Pitaevsky equation(Gross, 1961; Pitaevskii, 1961) describing the ground stateof a quantum system of identical bosons using thepseudopotential interaction model, as well as the envelopeof modulated water wave groups, as demonstrated byZakharov (1968). The same form was also more recentlyshown to appear in the propagation of the short optical pulseof a FEL in the superradiant regime (Bonifacio et al., 1990,1994; Giannessi, Musumeci, and Spampinati, 2005) discussedearlier, as well as in the radial spreading of drift wave–zonalflow turbulence via soliton formation (Guo, Chen, and Zonca,2009). The complex nature of Eq. (4.212), however, is noveland connected with the unique role of wave-particle reso-nances, which dominate the nonlinear dynamics of EPMs viaresonant wave-particle power exchange. Maximization ofsuch power exchange yields two effects: (i) the mode radiallocalization, similar to the analogous mechanism discussed forthe linear EPM mode structure (Zonca and Chen, 2000,2014c); and (ii) the strengthening of the mode drive$( \mathbb { I m } \lambda _ { 0 } > 0 )$ , connected with the steepening of the pressuregradient, convectively propagating with the EPM wavepacket. These two effects are consistent with and clearlyillustrated by the numerical simulation results of Fig. 3 (Zoncaet al., 2005).

More generally, Eqs. (4.201), (4.204), and (4.205) are ofintegrodifferential nature and thus they describe processescharacterized by nonlocality in space and time connected withwave-particle resonant interactions. This case can be appre-ciated from the structure of Eq. (4.201) and the operator$\partial _ { t } ^ { - 2 } \partial _ { r } ^ { 2 }$ . Assuming that Eq. (4.204) admits a self-similarsolution in the form $\bar { A } _ { n 0 } ( \xi )$ , as in Eq. (4.208), and that theradial profile of $\hat { F } _ { 0 } ( \omega )$ ð Þcan be described by a stretchedð ÞGaussian distribution ∝ exp $[ - | \xi - \xi _ { 0 } | ^ { \mu } ]$ , with some fractional$\mu \in ( 1 , 2 ) , \delta { \bar { W } } _ { n k } ^ { N L } { \bar { A } } _ { n 0 }$ ½ j j can be rewritten in terms of fractional-μð Þ derivative operators (Zonca et al., 2006), ∝ $\partial _ { \xi } ^ { 2 - \mu } | \bar { A } _ { n 0 } | ^ { 2 }$ , with

$$
\partial_ {\xi} ^ {2 - \mu} \Psi \equiv \frac {1}{\Gamma (\mu - 1)} \frac {\partial}{\partial \xi} \int_ {- \infty} ^ {\xi} \frac {\Psi (\xi^ {\prime})}{(\xi - \xi^ {\prime}) ^ {2 - \mu}} d \xi^ {\prime}, \tag {4.220}
$$

corresponding to the Weyl definition of fractional derivative[see, e.g., Metzler and Klafter (2000)]. Its appearance in thenonlinear evolution equation (4.204) reminds one of fractionalgeneralizations of the Ginzburg-Landau and NLSE [(Weitznerand Zaslavsky, 2003; Milovanov and Rasmussen, 2005),reviewed by Zelenyi and Milovanov (2004)], characterizedby a competition between a weak nonlinearity and space-timenonlocal properties. Indeed, equations built on fractional-derivative operators incorporate in a natural, unified way thekey features of non-Gaussianity and long-range dependencethat often break down the restrictive assumptions of localityand lack of correlations underlying the conventional statisticalmechanical paradigm [see Metzler and Klafter (2004) for areview of this subject]. It is worthwhile noting that, followingEq. (4.220) and Zonca et al. (2006), when the free-energysource function in Eq. (4.201) is taken to be Gaussian, i.e.,$\hat { F } _ { 0 } ( \omega ) \propto \exp { [ - ( \xi - \xi _ { 0 } ) ^ { 2 } ] }$ , Eq. (4.204) can be reduced to theð Þ ½ ð Þ canonical form of the Ginzburg-Landau equation (Lifshitz andPitaevsky, 1980), which finds many applications other thanfusion plasma physics. Fractional time derivatives can also beintroduced for the description of Eq. (4.205) nonlocality intime (and correspondingly in space), which is intrinsicallyconnected with ballistic resonant particle transport but moregenerally may describe a wider class of behaviors aswell. Doing so naturally yields fractional Fokker-Planckequations and thus applications of general interest [see,e.g., the recent work by Górska et al. (2012)] with theirfurther extension to nonlinear problems [cf. Eq. (4.205)]. Thisshows the special role of EPs in fusion plasmas, whichintroduce a completely novel class of nonlinear behaviorsdue to the existence of the SAW continuous spectrum, and theproperty of EPMs to lock onto the proper resonance formaximizing wave-particle power exchange and particle trans-port (Zonca et al., 2006; Chen and Zonca, 2007a; Chen, 2008)due to phase locking.

# 7. The fishbone burst cycle

The observation of fishbone oscillations (McGuire et al.,1983), interpreted as bursts of internal kink modes resonantlyexcited by EPs via precessional resonance (Chen, White, andRosenbluth, 1984; Coppi and Porcelli, 1986), is the first keyexperimental evidence of the rich nonlinear dynamics involv-ing the interaction of EPs with MHD and Alfvenic fluctua- ´tions. Nonlinear fishbone dynamics is determined by bothnonlinear wave-wave (MHD) and wave-particle interactions.However, the key role played by EPs was clear from the earlyexperimental evidence that fluctuations are locked onto thecharacteristic EP (precessional) frequency, while they aretransported out preserving the resonance condition (Whiteet al., 1983). Thus, it is intuitive that for sufficiently strongpower input fishbone dynamics should be dominated bywave-particle nonlinear interactions.

Early analyses of the fishbone burst cycle relied onsimplified predator-prey models (Chen, White, andRosenbluth, 1984; Coppi and Porcelli, 1986; Coppi,Migliuolo, and Porcelli, 1988) on which more detaileddiscussion is given below. Fishbone induced EP transportstudies and comparisons with experimental observations weremeanwhile based on test-particle numerical simulations(White et al., 1983) (cf. Secs. V and V.A). The first nonlinearnumerical studies of fishbone excitation by nonperturbativewave-EP interactions were reported by Candy et al. (1999),assuming a linear MHD description and mode structure givenby a rigid $( m , n ) = ( 1 , 1 )$ radial displacement. The nonlinearð Þ ¼ ð ÞEP kinetic response is computed numerically as a contributionto the potential energy in a kinetic energy principle, i.e.,Eq. (3.17) with a simplified form of the inertia enhancement(Glasser, Green, and Johnson, 1975). Their results reproducethe dynamics of a fishbone burst, with downward frequencychirping and mode saturation at a level ∼10 smaller than thedimensional estimate $| \delta \pmb { \xi } _ { r } / r _ { s } | \sim 1$ with $\delta \pmb { \xi } _ { r }$ and $r _ { s }$ being,j jrespectively, the radial displacement and the $q = 1$ radial¼position. They also estimate that in their case the condition forneglecting MHD nonlinearity is marginally satisfied. Therelative role of MHD and EP nonlinearities can, however, bemore precisely estimated on the basis of Eq. (3.17), bycomparing ΛNLn with δWˆ NLnk $\Lambda _ { n } ^ { \bar { N } L }$ $\delta \hat { W } _ { n k } ^ { N L }$ nk due to EPs. Ödblom $e t$ al.(2002) demonstrated that $\ddot { \Lambda } _ { n } ^ { N L }$ is predominantly determinedby ZS (flows and currents), generated self-consistently by thedominant $( m , n ) = ( 1 , 1 )$ component of the fishbone fluc-ð Þ ¼ ð Þtuation. The MHD model employed by Ödblom et al. (2002)ignores kinetic thermal ion and geometry effects and yields

$$
\Lambda^ {N L} \sim \frac {\left| \delta \boldsymbol {\xi} _ {r 0} \right| ^ {2}}{\Delta^ {2}} \Lambda \sim \frac {\left| \delta \boldsymbol {\xi} _ {r 0} \right| ^ {2}}{r _ {s} ^ {2} (\gamma_ {L} / \omega_ {0}) ^ {2}} \frac {s ^ {2}}{\Lambda}, \tag {4.221}
$$

where we dropped the $n = 1$ subscript, $\delta \pmb { \xi } _ { r 0 }$ is the constantvalue of $\delta \pmb { \xi } _ { r } , \Delta \sim r _ { s } ( \Lambda / s ) ( \gamma _ { L } / \omega _ { 0 } )$ is the inertial layer width, sð Þðis the magnetic shear at the $q = 1$ surface, and Λ can be¼estimated at its typical linear value. Including inertia enhance-ment, Eq. (4.221) still applies but a realistic estimate yields$| \Lambda | \sim | s |$ (Zonca et al., 2007b). Meanwhile, the estimate for$\dot { \delta W } _ { n k } ^ { N L }$ j jcan be obtained as [cf. Eq. (4.231) and Sec. IV.D.5]

$$
\delta \hat {W} _ {k} ^ {N L} \sim \mathbb {I m} \delta \hat {W} _ {k} ^ {L} \frac {\left| \delta \boldsymbol {\xi} _ {r 0} \right| ^ {2}}{r _ {s} ^ {2} (\gamma_ {L} / \omega_ {0}) ^ {2}}, \tag {4.222}
$$

where Imδ $\hat { W } _ { k } ^ { L } \sim ( R _ { 0 } / r _ { s } ) \beta _ { E r }$ , with $\beta _ { E r }$ being the $\beta _ { E }$ value ofð Þresonant EPs. Thus, noting Eqs. (3.17), (4.221), and (4.222),one can conclude that EP nonlinearities dominate the preces-sional fishbone for $\beta _ { E r } \gg | s | ^ { 3 } ( r _ { s } / R _ { 0 } ) | \Lambda | ^ { - 1 }$ . However, for$| \Lambda | \sim | s |$ j j ð Þj jand near marginal stability, both nonlinear effectsj j j jmust be kept on the same footing. Here we focus on stronglydriven fishbones, where wave-wave (MHD) nonlinearities canbe neglected.

Comprehensive numerical fishbone simulations based onthe hybrid MHD-gyrokinetic model (cf. Sec. II) are morerecent (Fu et al., 2006; Vlad et al., 2012, 2013). Fishbonelinear stability analyses based on the same approach werereported by Park et al. (1999). Meanwhile, the first nonlinearsimulation of a fishbone burst cycle was given by Fu et al.(2006), where it was shown that mode saturation andfrequency chirping are connected with the secular outwardmotion of resonant EPs, as depicted in Fig. 6. More specifi-cally, Fig. 6 shows both frequency variation in time and thechange in the resonant EP distribution function for $v / v _ { A 0 } =$0.8 and $\mu B _ { 0 } / \mathcal { E } = 1$ (cf. Sec. II.D), with $v _ { A 0 }$ ¼the Alfven speed ´¼on magnetic axis. The normalization of $P _ { \phi }$ is such that $P _ { \phi } =$−0.42 corresponds to the plasma center and $P _ { \phi } = 0$ ¼to the¼plasma boundary. In these numerical simulations, MHDnonlinearities are found to reduce the mode saturation level,but not drastically, showing that EPs dominate nonlineardynamics, consistent with Eqs. (4.221) and (4.222).

Further demonstration of the nonlinear physics underlyingthe fishbone burst cycle was recently provided for “electronfishbones” (e-fishbones) (Vlad et al., 2012, 2013), due toprecessional resonance with suprathermal electrons (Wonget al., 2000; Ding et al., 2002; Zonca et al., 2007a). Theirsimulation results are consistent with those of Fu et al. (2006)and demonstrate that nonlinear mode saturation is accompa-nied by downward frequency chirping. In addition, theyilluminate and further clarify the nonlinear fishbone dynamicsby means of the phase-space numerical diagnostics introducedby Briguglio (2012) and Briguglio and Wang (2013); see Vladet al. (2012, 2013) for further details. The convective resonantparticle motion yielding mode saturation by radial decouplingis demonstrated by a time sequence of kinetic Poincare plots ´(White, 2012), which show EPs moving outward at essentiallyconstant wave-particle phase and the formation of a steepergradient region that is also outward moving. At the same time,a flatter region in the EP particle distribution is formed atsmaller radii, which extends further inward as more EPs areconvectively pumped outward. Meanwhile, as resonant EPsare convected outward and their $\bar { \omega } _ { d }$ decreases, the mode chirpsdownward as shown in Fig. 7(a), which illustrates the timeevolution of $\bar { \omega } _ { D }$ and $\delta \omega _ { D }$ . Here $\bar { \omega } _ { D }$ is the average of $\bar { \omega } _ { d }$ ofsimulation particles weighted by the wave-particle powerexchange in the linear phase, and $\delta \omega _ { D }$ is the correspondingspread from $\bar { \omega } _ { D }$ . One can similarly define $\bar { \dot { \Theta } }$ and $\delta \dot { \Theta }$ as well asr¯ and δr, shown, respectively, in Figs. 7(b) and 7(c). Inparticular, Fig. 7(b) shows that frequency chirping is due tophase locking (black line) and maximization of wave-particlepower exchange, and that, with no frequency chirpingaccounted for, $\bar { \Theta } | _ { \omega = \mathrm { c o n s t } }$ (red line) would yield rapid resonancej ¼detuning. Saturation of the fishbone burst instead is due toradial decoupling, as illustrated in Fig. 7(c), showing the timeevolution of r¯ (middle, black line) and $\bar { \boldsymbol { r } } \pm \delta \boldsymbol { r }$ (top and bottom,red lines), referred to the linear mode structure (in arbitraryunits) $| ( m / r ) \delta \phi _ { m , n } | \propto | \delta \xi _ { r m , n } |$ .

jð Þ j j jThe above nonlinear fishbone simulation results may beunderstood within the theoretical framework introduced inSec. IV.D.5. Assuming deeply trapped EPs as in Sec. IV.D.6and considering a rigid plasma displacement,28 we have

$$
\begin{array}{l} \delta \hat {W} _ {k} = 2 \frac {\pi^ {2}}{B _ {0} ^ {2}} m \Omega^ {2} \frac {R _ {0}}{r _ {s} ^ {2}} \int_ {0} ^ {r _ {s}} \frac {r ^ {3}}{q} d r \int \mathcal {E} d \mathcal {E} d \lambda \\ \times \sum_ {v _ {\parallel} / | v _ {\parallel} | = \pm 1} \frac {\tau_ {b} \bar {\omega} _ {d} ^ {2}}{\omega (\tau)} \int_ {- \infty} ^ {\infty} \frac {\omega + \omega (\tau)}{\bar {\omega} _ {d} - \omega (\tau) - \omega} \\ \times e ^ {- i \omega t} Q _ {k, \omega (\tau)} \hat {F} _ {0} (\omega) d \omega , \tag {4.223} \\ \end{array}
$$

where as in Eq. (4.200) $\omega ( \tau ) = \omega _ { 0 } ( \tau ) + i \gamma ( \tau )$ is the timeð Þ ¼ ð Þ þ ð Þevolving complex frequency. The evolution equation for $F _ { 0 } ( t )$is also obtained from Eq. (4.194):

$$
\begin{array}{l} \frac {\partial}{\partial t} F _ {0} (t) \simeq \operatorname{St} F _ {0} (t) + S (t) + 2 \left(\frac {\bar {\omega} _ {d}}{\omega_ {0} (\tau)}\right) \\ \times \frac {\partial}{\partial r} \left[ \left(\int_ {- \infty} ^ {+ \infty} \frac {(\gamma - i \omega) - (\bar {\omega} _ {d} - \omega_ {0}) \gamma / \omega_ {0}}{(\bar {\omega} _ {d} - \omega_ {0}) ^ {2} + (\gamma - i \omega) ^ {2}} \right. \right. \\ \left. \times e ^ {- i \omega t} \frac {\partial \hat {F} _ {0} (\omega)}{\partial r} | \omega_ {0} (\tau) | ^ {2} | \delta \boldsymbol {\xi} _ {r 0} | ^ {2} d \omega\right) \Bigg ]. \tag {4.224} \\ \end{array}
$$

Equation (4.224) is the analog of $\operatorname { E q . }$ . (4.205) havingmaintained an explicitly external source and collision termsas well as the next order correction terms in the asymptoticexpansion in $\gamma / \omega _ { 0 }$ . With $\delta \hat { W } _ { k }$ given by Eqs. (4.223) and(4.224), the GFLDR Eq. (3.17) provides a description of thefishbone burst cycle dominated by EP nonlinearity (Zoncaet al., 2007b), reducing to the case investigated numericallyby Candy et al. (1999) if the core plasma response isdescribed by ideal MHD (Glasser, Green, and Johnson,1975). Because of the global nature of the fishbone modestructures, these equations generally require a numericalsolution, which is not given in the literature except that inthe MHD limit considered by Candy et al. (1999). However,further analytic progress is possible if one introducessubsidiary approximations, which help to elucidate thenature of the saturation process and EP transport due tofishbone bursts (Zonca et al., 2007b).

Let us consistent with Fig. 7 assume that $\delta \hat { W } _ { k }$ is predomi-nantly provided by a localized radial region inside $r _ { s } .$ . Usingthe formal decomposition $\delta \hat { W } _ { k } \equiv \delta \hat { W } _ { k } ^ { L } + \delta \hat { W } _ { k } ^ { N L }$ as inþSec. IV.D.6, it can be readily verified that $\mathbb { R } { \mathrm { e } } \delta { \hat { W } } _ { k } \simeq$$\mathbb { R } \mathrm { e } \delta \hat { W } _ { k } ^ { L }$ at the leading order of the asymptotic expansion in$\gamma / \omega _ { 0 }$ . For radially localized EP response,

$$
[ \bar {\omega} _ {d} - \omega (\tau) - \omega ] ^ {- 1} \simeq \tilde {\omega} _ {d} ^ {- 1} [ \mathcal {E} - \mathcal {E} _ {0} - i (\gamma - i \omega) / \tilde {\omega} _ {d} ] ^ {- 1}, \tag {4.225}
$$

with $\bar { \omega } _ { d } ( \bar { \boldsymbol { r } } ) \equiv \tilde { \omega } _ { d } \mathcal { E }$ and $\omega _ { 0 } \equiv \tilde { \omega } _ { d } \mathcal { E } _ { 0 }$ . Meanwhile, noting that$\tau _ { b } = 2 \pi q R _ { 0 } \mathcal { E } ^ { - 1 / 2 } ( R _ { 0 } / r ) ^ { 1 / 2 }$ for deeply trapped particles, as¼well as $k _ { \vartheta } \propto - n q / r , \bar { \omega } _ { d } ^ { 2 } \propto \tilde { \omega } _ { d } ^ { 2 } \propto ( n q / r ) ^ { 2 }$ , and $| \omega _ { * E } | \gg | \omega ( \tau ) |$ ,we can write

$$
\begin{array}{l} \mathbb {R} \mathrm{e} \delta \hat {W} _ {k} \simeq \mathbb {R} \mathrm{e} \delta \hat {W} _ {k} ^ {L} \\ = - \frac {R _ {0}}{r _ {s}} \int_ {0} ^ {r _ {s}} q ^ {2} \frac {r}{r _ {s}} \left(\frac {R _ {0}}{r}\right) ^ {1 / 2} \\ \times \frac {\partial}{\partial r} \left[ \left(\frac {r}{R _ {0}}\right) ^ {1 / 2} \hat {\beta} _ {E} (r; \omega_ {0} (\tau)) \right] d r, \tag {4.226} \\ \end{array}
$$

where

$$
\begin{array}{l} \hat {\beta} _ {E} (r; \omega_ {0} (\tau)) = 2 \frac {\pi^ {2}}{B _ {0} ^ {2}} m | \Omega | \frac {r}{q ^ {2}} \int \mathcal {E} d \mathcal {E} d \lambda \\ \times \sum_ {v _ {\parallel} / | v _ {\parallel} | = \pm 1} \tau_ {b} \bar {\omega} _ {d} ^ {2} \int_ {- \infty} ^ {\infty} \frac {(\bar {\omega} _ {d} - \omega_ {0})}{(\bar {\omega} _ {d} - \omega_ {0}) ^ {2} + (\gamma - i \omega) ^ {2}} \\ \times e ^ {- i \omega t} \hat {F} _ {0} (\omega) d \omega . \tag {4.227} \\ \end{array}
$$

This definition assumes that modes have positive frequencywhen rotating in the EP diamagnetic direction; i.e., n  1 for¼energetic ions and n  −1 for energetic electrons. The

expression for $\hat { \beta } _ { E }$ depends only on the ratio $\omega _ { 0 } / \bar { \omega } _ { d F }$ , with$\bar { \omega } _ { d F }$ being the characteristic EP precessional frequency.In the case considered in Sec. IV.D.6, it is the precessionalfrequency at the injection energy of the EP beam. Thus,Eq. (3.17) yields

$$
\delta \hat {W} _ {f} + \mathbb {R e} \delta \hat {W} _ {k} ^ {L} \simeq 0, \tag {4.228}
$$

and Eq. (4.226) shows that the fishbone frequency is set by thecondition $\omega _ { 0 } / \bar { \omega } _ { d F } \simeq \mathrm { c o n s t } .$ , to be computed at the position ofthe radial shell where the most significant EP contribution islocalized. Meanwhile, we can write29

$$
\begin{array}{l} \mathbb {I} \mathrm{m} \delta \hat {W} _ {k} = - \frac {R _ {0}}{r _ {s}} \int_ {0} ^ {r _ {s}} q ^ {2} \frac {r}{r _ {s}} \left(\frac {R _ {0}}{r}\right) ^ {1 / 2} \frac {\partial}{\partial r} \left[ \left(\frac {r}{R _ {0}}\right) ^ {1 / 2} \beta_ {E r} (r; \omega_ {0} (\tau)) \right] d r \\ = \frac {R _ {0}}{r _ {s}} \int_ {0} ^ {r _ {s}} \left[ - r q ^ {2} \frac {\partial \beta_ {E r}}{\partial r} - q ^ {2} \frac {\beta_ {E r}}{2} \right] \frac {d r}{r _ {s}}, \tag {4.229} \\ \end{array}
$$

where the resonant EP $\beta _ { E }$ is defined as

$$
\begin{array}{l} \beta_ {E r} (r; \omega_ {0} (\tau)) = 2 \frac {\pi^ {2}}{B _ {0} ^ {2}} m | \Omega | \frac {r}{q ^ {2}} \int \mathcal {E} d \mathcal {E} d \lambda \\ \times \sum_ {v _ {\parallel} / | v _ {\parallel} | = \pm 1} \tau_ {b} \bar {\omega} _ {d} ^ {2} \int_ {- \infty} ^ {\infty} \frac {\gamma - i \omega}{(\bar {\omega} _ {d} - \omega_ {0}) ^ {2} + (\gamma - i \omega) ^ {2}} \\ \times e ^ {- i \omega t} \hat {F} _ {0} (\omega) d \omega . \tag {4.230} \\ \end{array}
$$

Substituting the formal solution of Eq. (4.224) intoEq. (4.229), it is possible to obtain

$$
\begin{array}{l} \beta_ {E r} = \partial_ {t} ^ {- 1} (\dot {\beta} _ {E r S} - \nu_ {\text { ext }} \beta_ {E r}) + \partial_ {t} ^ {- 2} \left(\frac {R _ {0}}{r}\right) ^ {1 / 2} \\ \left. \times \left\{\frac {q}{r} \frac {\partial}{\partial r} \left[ \frac {r}{q} \left| \omega_ {0} \right| ^ {2} \mid \delta \boldsymbol {\xi} _ {r 0} \right| ^ {2} \frac {\partial}{\partial r} \left(\left(\frac {r}{R _ {0}}\right) ^ {1 / 2} \beta_ {E r}\right) \right] \right\}. \tag {4.231} \\ \end{array}
$$

Together with $\operatorname { E q . }$ (4.229) this equation justifies the estimatefor $\delta \hat { W } _ { k } ^ { N L }$ given in Eq. (4.222), which yields the optimalordering for the saturation amplitude as $\lvert \delta \pmb { \xi } _ { r 0 } \rvert \sim r _ { s } \lvert \gamma _ { L } / \omega _ { 0 } \rvert$ ,j j j jconsistent with simulation results (Vlad et al., 2013). Here wehave also introduced the effects of sources and collisions onthe resonant EP population using the definitions

$$
\begin{array}{l} \dot {\beta} _ {E r S} \equiv 2 \frac {\pi^ {2}}{B _ {0} ^ {2}} m | \Omega | \frac {r}{q ^ {2}} \int \mathcal {E} d \mathcal {E} d \lambda \\ \times \sum_ {v _ {\parallel} / | v _ {\parallel} | = \pm 1} \tau_ {b} \bar {\omega} _ {d} ^ {2} \frac {\gamma}{(\bar {\omega} _ {d} - \omega_ {0}) ^ {2} + \gamma^ {2}} S (t), \tag {4.232} \\ \end{array}
$$

$$
\begin{array}{l} \nu_ {\mathrm{ext}} \beta_ {E r} \equiv - 2 \frac {\pi^ {2}}{B _ {0} ^ {2}} m | \Omega | \frac {r}{q ^ {2}} \int \mathcal {E} d \mathcal {E} d \lambda \\ \times \sum_ {v _ {\parallel} / | v _ {\parallel} | = \pm 1} \tau_ {b} \bar {\omega} _ {d} ^ {2} \frac {\gamma}{(\bar {\omega} _ {d} - \omega_ {0}) ^ {2} + \gamma^ {2}} \operatorname{St} F _ {0} (t), \tag {4.233} \\ \end{array}
$$

which explicitly separate these contributions as suggestedby White (2010) in order to emphasize their different rolesin the dynamics of the fishbone burst cycle on time scaleslonger than $\tau _ { N L } \sim \gamma _ { L } ^ { - 1 }$ (see the following discussion).Finally, the system of Eqs. (4.226)–(4.233) is closed bythe evolution equation for $\left| \delta \pmb { \xi } _ { r 0 } \right| ;$ ; i.e.,

$$
\begin{array}{l} \frac {\partial}{\partial t} \ln | \delta \boldsymbol {\xi} _ {r 0} | ^ {2} = \frac {2 (R _ {0} / r _ {s})}{- \partial \mathbb {R e} \delta \hat {W} _ {k} ^ {L} / \partial \omega_ {0}} \left\{- \int_ {0} ^ {r _ {s}} q ^ {2} \frac {r}{r _ {s}} \left(\frac {R _ {0}}{r}\right) ^ {1 / 2} \right. \\ \times \frac {\partial}{\partial r} \left[ \left(\frac {r}{R _ {0}}\right) ^ {1 / 2} \beta_ {E r} (r; \omega_ {0} (\tau)) \right] d r \\ \left. - \left(\frac {r _ {s}}{R _ {0}} | s | \Lambda \left(\omega_ {0}\right)\right) \right\}. \tag {4.234} \\ \end{array}
$$

Without sources and collisions, and assumingq ∼ const as well as $\omega _ { 0 } / \bar { \omega } _ { d F } \sim$ const, Eq. (4.231) describesthe propagation of $( r / R _ { 0 } ) ^ { 1 / 2 } \beta _ { E r }$ as a function of$r ^ { 2 } - 2 r | \omega _ { 0 } | | \delta \pmb { \xi } _ { r 0 } |$ ð Þ, and resonant EP compression propagatesjwith speed $\dot { r } \simeq | \omega _ { 0 } | | \delta \pmb { \xi } _ { r 0 } |$ , which is a function of r. This isj jthe mechanism of mode-particle pumping (White et $a l .$ ,1983) that yields mode saturation by ejection of resonantparticles from the $r = r _ { s }$ surface when the ejection rate${ \sim } | \omega _ { 0 } | | \delta \pmb { \xi } _ { r 0 } | / r _ { s }$ ¼balances the growth rate ${ \sim } \gamma _ { L } .$ . Thus, asj jresonant EPs are convected outward and the mode growthrate decreases, the downward frequency shift by phaselocking can be computed by Eq. (4.216), with$v _ { g } = | \omega _ { 0 } | | \delta \pmb { \xi } _ { r 0 } |$ . This picture is consistent with simulation¼ j jresults of Fig. 7(c) and is in essence similar to that ofnonlinear EPM dynamics (cf. Sec. IV.D.6) with, however,different underlying mode structures. When EPs that mostefficiently provide mode drive are transported sufficientlyoutward that radial decoupling becomes important, they aregradually replaced by lower energy particles, which res-onate at smaller $r$ value and continue driving the mode(White, 2000). In this way, particles can be extracted fromincreasingly lower energies and inner regions of theplasma core and be pumped outward, far beyond the $r _ { s }$surface and up to the plasma boundary (White et $a l . ,$1983). Proceeding further in the $\gamma / \omega _ { 0 }$ asymptotic expan-sion, the frequency sweeping rate can be determined with abetter precision than based on the simple expression$\omega _ { 0 } / \bar { \omega } _ { d F } \sim$ const.

Equations (4.231) with sources and collisions and(4.234) can be used to derive reduced nonlinearmodels for the fishbone burst cycle. Without the nonlinearterm, Eq. (4.231) gives the asymptotic solution$\beta _ { E r } = \beta _ { E r 0 } = \dot { \beta } _ { E r S } / \nu _ { \mathrm { e x t } }$ . For strongly driven fishbones, we¼ ¼may consider βEr0 significantly larger than the thresholdcondition $\beta _ { E r } = \beta _ { c }$ , around which $\beta _ { E r }$ is linearly increasing¼in time due to $\dot { \beta } _ { E r S }$ . Formally acting with $\partial _ { t }$ onEq. (4.231), estimating $\partial _ { r } ^ { 2 } \sim - 1 / r _ { s } ^ { 2 }$ , and considering theremaining $\partial _ { t } ^ { - 1 } \sim \tau _ { N L } \sim r _ { s } / | \omega _ { 0 } | | \delta \pmb { \xi } _ { r 0 } |$ , Eqs. (4.231) and(4.234) can be modeled as

$$
d \beta / d \tau = S - A \beta_ {c},
$$

$$
d A / d \tau = \gamma_ {0} (\beta / \beta_ {c} - 1) A, \tag {4.235}
$$

where we dropped the subscript in $\beta _ { E r }$ and used notationsby White (1989), τ is a normalized time, $A = | \delta \pmb { \xi } _ { r 0 } | / r _ { s }$ isthe normalized fishbone amplitude, and $\gamma _ { 0 }$ ¼ j jis a measure ofthe linear growth rate. Equations (4.235) [cf. problem # 3on p. 280 of White (1989)] are the same as those originallyproposed by Chen, White, and Rosenbluth (1984). 30 Asnoted by Chen, White, and Rosenbluth (1984) and White(1989), the solution of Eqs. (4.235) is cyclic; i.e., it can begenerally written as $F ( A , { \boldsymbol { \beta } } ) = \operatorname { c o n s t }$ , where $F ( A , \beta )$ has að Þ ¼maximum at the fixed point position $\beta = \beta _ { c }$ , and$A = S / \beta _ { c }$ ¼. A crucial feature of Eqs. (4.235) is the linear¼dependence on A of the loss term in the $\beta$ evolutionequation. From Eq. (4.231), this is readily recognized to bea consequence of the $\partial _ { t } ^ { - 2 }$ operator acting on the nonlinearresponse, which is the manifestation of secular resonant EPlosses by mode-particle pumping (White et al., 1983). Thisterm constitutes the fundamental difference of the Chen,White, and Rosenbluth (1984) approach with respect to thepredator-prey model discussed by Coppi and Porcelli(1986) and Coppi, Migliuolo, and Porcelli (1988), whichadopts a loss term ∝ $A ^ { 2 }$ .

In the form of Eqs. (4.235), the temporal nonlocality builtin Eq. (4.231) and more generally in Eq. (4.224) is lost.However, it was recently proposed in the context ofpredator-prey modeling of TAE bursting behavior(Heidbrink, Duong et al., 1993) that nonlocal time behaviormay be accounted for by introducing a time delay in thewave-particle power exchange and in the phase-spaceisland-induced particle diffusion (Parker and White,2010). Another worthwhile remark concerns the role ofthe collision term $\propto - \nu _ { \mathrm { e x t } } \beta _ { E r }$ in Eq. (4.231). By definition,$\nu _ { \mathrm { e x t } }$ reduces to the well-known (linear) effective collisionfrequency only in the weakly nonlinear case. For sufficientlystrong nonlinear distortions, $\nu _ { \mathrm { e x t } }$ may even change sign and,therefore, modify the nonlinear behavior of the dynamicsystem of Eqs. (4.235) with a formal substitution$S \to S + \nu \beta \to \nu \beta ,$ as hinted at by Zonca et al. (2007b),þwhile the loss term may become $\sim - A \beta$ for large fluctua-tions. Both the time delay and the nonlinear $\nu _ { \mathrm { e x t } }$ models,however, have not yet been fully explored.

Much richer physics is expected to become increasinglymore relevant as plasma conditions approach marginal sta-bility; e.g., MHD nonlinearities cannot be neglected (Ödblomet al., 2002). Correspondingly, more theory and simulationstudies are needed to fully understand and explain the diverseexperimental evidence recently reported and summarized byGuimarães-Filho et al. (2012) for the specific case of electronfishbones. In general, the present understanding of wave-particle and wave-wave nonlinear effects calls for a compre-hensive treatment addressing these physics on the samefooting, while accounting for kinetic core plasma responsein realistic toroidal geometry.

# E. Further remarks on general theoretical issues and broaderimplications

By construction, Eq. (4.3) is inapplicable to investigationsof broadband plasma turbulence. However, it has been usedsuccessfully to investigate nonlinear processes in DWT, wheretime-scale separation may be systematically applied.Examples are the excitation of ZS by coherent wave-waveinteractions (Chen, Lin, and White, 2000; Chen et al., 2001;Guzdar, Kleva, and Chen, 2001), turbulence spreading (Linet al., 2002; Hahm et al., 2004; Lin and Hahm, 2004)enhanced by DW-zonal flow interaction (Chen, White, andZonca, 2004; Zonca, White, and Chen, 2004; White, Chen,and Zonca, 2005; Guo, Chen, and Zonca, 2009), andsaturation of electron temperature gradient driven turbulencedue to inverse cascade via scatterings off driven low mode-number quasimodes (Chen, Zonca, and Lin, 2005; Lin, Chen,and Zonca, 2005). Equation (4.3) can also be used foraddressing spatiotemporal cross-scale couplings betweenDAWs and EP dynamics and DWT and turbulent transport(cf. Sec. VI.B). Thus, the formal separation of nonlinearinteraction with ZS on the right-hand side of Eq. (4.3) capturestwo different processes, i.e., the coherent nonlinear interactionwith the ZS generated by the fluctuation itself (self-interaction) and the incoherent interaction with ZS generatedby other fluctuating fields, including DWT (Zonca et al.,2015a). Assuming, for illustration, nondispersive waves alongwith local nonlinear interactions in n space, the form ofEq. (4.3) becomes that of a discrete Anderson NLSEwith randomness (Shepelyansky, 1993; Pikovsky andShepelyansky, 2008; Iomin, 2010; Krivolapov, Fishman,and Soffer, 2010):

$$
i \hbar \frac {\partial}{\partial t} \psi_ {n} = \hat {H} _ {L} \psi_ {n} + \zeta | \psi_ {n} | ^ {2} \psi_ {n}, \tag {4.236}
$$

where $\hat { H } _ { L }$ is the Hamiltonian of the linear problem, account-ing for the random transitions between nearest-neighbor states(Anderson, 1958). An important feature which arises in theanalysis of Eq. (4.236) as well as Eq. (4.3) is competitionbetween nonlinearity and randomness. It has been argued thatwhen the nonlinearity parameter ζ is sufficiently small therandom properties play the dominant role through the dynam-ics [see, e.g., Wang and Zhang (2009) and Krivolapov,Fishman, and Soffer (2010)], thus sustaining the phenomenaof Anderson localization as in the linear case (Anderson,1958). That means that the diffusion is suppressed and aninitially localized wave packet will not spread to infinity.Despite this evidence, direct numerical simulations show thatthe phenomena of Anderson localization are destroyed abovea certain critical strength of repulsive $( \zeta > 0 )$ nonlinearity(Pikovsky and Shepelyansky, 2008; Flach, Krimer, andSkokos, 2009), and an unlimited subdiffusive spreading ofthe wave field across the lattice occurs. This can be explainednoting that the loss of Anderson localization in the presence ofnonlinearity is a critical phenomenon (Milovanov and Iomin,2012), and that the delocalization occurs spontaneously abovea threshold value of $\zeta ,$ similarly to the percolation transition inrandom lattices. Meanwhile, soliton solutions of Eq. (4.236)are typically found for attractive nonlinearity (ζ < 0) (Zelenyiand Milovanov, 2004). Similarities with DWT spreading dueto coherent DW-ZS interaction again become evident, con-sidering that the zonal flow self-interaction term is attractive(Chen, White, and Zonca, 2004) and, therefore, that turbu-lence spreading may occur via soliton structure formation(Guo, Chen, and Zonca, 2009).

The theoretical analysis of Sec. IV.D.2 suggests a clearconnection between AE nonlinear dynamics near marginalstability and autoresonance in driven 1D Vlasov-Poissonsystems. Autoresonance (Meerson and Friedland, 1990) isthe phenomenon of a nonlinear pendulum that can be driven tolarge amplitude, which evolves in time to instantaneouslymatch the nonlinear frequency to that of an external drive withsufficiently slow downward frequency sweeping. This phe-nomenon is common in many fields of physics and “was firstobserved in particle accelerators, and has since been noted inatomic physics, fluid dynamics, plasmas, nonlinear waves,and planetary dynamics” (Fajans and Friedland, 2001). Infusion plasmas, the idea of autoresonance and resonantparticle transport in buckets was proposed by Mynick andPomphrey (1994) for removing helium ash from the plasmacore and other possible applications, such as burn control,profile control, and diagnostic tool. The same notion has clearanalogies to the idea of affecting the direct coupling of fusionalpha particle power, known as “alpha channeling” (Fisch andRax, 1992) (cf. Sec. VI). Autoresonance is a process with acritical threshold in the amplitude of the external drive, whichscales as ${ \sim } \dot { \omega } ^ { 3 / 4 }$ and was observed in experiments with trappedelectron clouds (Fajans, Gilson, and Friedland, 1999).Electron phase-space holes were formed and controlled in aplasma by adiabatic nonlinear phase locking (autoresonance)with a chirped frequency driving wave via Cherenkov-typeresonance (Friedland, Khain, and Shagalov, 2006), for whicha kinetic theory interpretation was given by Khain andFriedland (2007). As noted by Friedland, Khain, andShagalov (2006), one important difference emerges whenBGK structures (Bernstein, Greene, and Kruskal, 1957) areformed by instabilities, as they are poorly controllable. Aslong as the effect of EP transport on the plasma dielectricresponse can be considered small (cf. Secs. IV.D.1 andIV.D.2), the connection between autoresonance and thehole-clump nonlinear dynamics in the 1D beam-plasmaproblem with sources and sinks (Berk, Breizman, andPetiashvili, 1997; Berk et al., 1999) is preserved. In theformer case, the frequency sweeping is imposed by theexternal drive; in the latter one, chirping is set by balancingthe rate of energy extraction of hole-clump dynamics in phasespace with dissipation. However, when EP response is non-perturbative, resonant particle radial motion is secular as longas phase locking is maintained and frequency chirping isnonadiabatic, as discussed in Sec. IV.D.5 and, respectively, inSec. IV.D.6 for EPMs and Sec. IV.D.7 for fishbones. Thesecular EP loss, predicted theoretically (White et al., 1983)and observed experimentally (Duong et al., 1993), may alsobe considered an autoresonant effect, spontaneously driven byEP transport for sufficiently strong drive. In between these twolimiting behaviors there is a transition where the role ofequilibrium geometry and plasma nonuniformity becomesincreasingly more important for increasing mode drive (Wanget al., 2012; Zhang, Lin, and Holod, 2012; Briguglio et al.,

2014). These physics, embedded in Eq. (4.3) by the inte-grodifferential nature of nonlinear terms and, more specifi-cally, by the renormalized solution for the EP distributionfunction, Eqs. (4.192) and (4.194) (Dyson equation), suggest anumber of possible model NLSEs, possibly with fractionalpartial derivatives, to be used for the description of multispatiotemporal scale dynamics (cf. Secs. IV.D.6 and IV.D.7).

# V. ENERGETIC-PARTICLE TRANSPORT IN FUSIONPLASMAS

One fundamental issue in studies of collective modeexcitation by EPs in burning plasmas is to assess whethersignificant degradation in the plasma performance could occurdue to SAW fluctuations and what level of wall loading anddamaging of plasma facing materials can be caused by energyand momentum fluxes due to collective fast particle losses.Losses up to 70% of the entire EP population have been bothpredicted theoretically and found experimentally (Duonget al., 1993; Strait et al., 1993; Heidbrink and Sadler, 1994).

The simplest prediction of fusion alpha density profiles inITER is based on marginal stability arguments. This wasproposed by Angioni et al. (2009), based on the assumptionthat fusion alpha transport from short-wavelength DWT is“stiff”; i.e., the profiles are maintained close to marginalstability to be computed by realistic linear gyrokineticsimulations. This work was recently extended by Waltz andBass (2014) to include marginal stability transport due tolong-wavelength AEs. In light of results discussed in thisreview, these predictions can capture only the averaged alphadensity profiles on sufficiently long spatiotemporal scales,while more detailed investigations are needed to predictfluctuations about averaged profiles of EP density, temper-ature, etc., and to describe nonlinear dynamics of correspond-ing transport events (Chen and Zonca, 2007a, 2013; Zoncaet al., 2015a) [see also the recent reviews by Gorelenkov,Pinches, and Toi (2014) and Pinches et al. (2015)].

The standard approach to modeling EP losses due to a givenspectrum of SAW fluctuations (AEs and EPMs) is based ontest-particle transport studies. These are expected to wellrepresent the actual transport phenomena provided thattransport processes themselves do not significantly modifythe fluctuation spectrum. It thus cannot describe the transitionto secular transport phenomena, where the interplay of non-linear mode dynamics and transport processes themselves isintrinsically nonperturbative as in the case of EPM avalanchesdiscussed in Sec. IV.D.6 (cf. also Sec. VI.A). One important“exception” is the case of fishbones, where nonlinear transportprocesses do not significantly modify the MHD modestructure,31 but predominantly causes the mode frequencyto rapidly chirp downward (cf. Secs. IV.D.7 and V.B). In thiscase test-particle transport studies give good agreementbetween simulation results and experimental measurementsof EP redistributions even assuming that the mode frequencyis fixed. This is because the particle excursion in the radialcoordinate is comparable to the machine size, due to the weakradial dependence of the precessional frequency (White et al.,1983). Thus, accounting for the observed frequency sweepingis not crucial for EPs to be pumped out of the system. In manycases of practical interest, however, test-particle transportimproves accuracy in comparisons of simulation resultsagainst experimental observations when the measured fre-quency sweeping is accounted for [see, e.g., Fredrickson et al.(2009) as well as Perez von Thun et al. (2011, 2012)]. Thisimportant point was noted in the early test-particle simulationsof EPs by fast frequency chirping modes (White, 2000).

# A. Suprathermal test-particle transport

The test-particle loss mechanism is essentially of two types(Hsu and Sigmar, 1992; Sigmar et al., 1992): (1) transientlosses, which scale linearly $( \approx \delta B _ { r } / B )$ with the mode amplitude,due to resonant drift motion across the orbit-loss boundaries inthe EP phase space; and (2) diffusive losses, which scale as${ \approx } ( \delta B _ { r } / B ) ^ { 2 }$ , due to EP stochastic diffusion and eventuallyð Þtransport across the orbit-loss boundaries. Both mechanismswere observed experimentally [see, e.g., García-Muñoz et al.(2011)], as the result of accurate diagnostics for measurementof internal EP redistributions, the fast-ion D-alpha (FIDA)spectroscopy (Heidbrink et al., 2004), and global losses byscintillator based fast-ion loss detectors (FILDs) (García-Muñoz, Fahrbach, and Zohm, 2009). Because of the largesystem size, mainly stochastic losses are expected to play asignificant role in ITER, while the dominant loss mechanismbelow stochastic threshold is expected to be that of scattering ofbarely counterpassing particles into unconfined “fat” bananaorbits (Hsu and Sigmar, 1992; Sigmar et al., 1992).32 After thefirst work on fishbone induced EP losses (White et al., 1983),numerical simulations of test-particle transport were success-fully adopted for investigating alpha-particle redistributions byMHD activity in TFTR (Zweben et al., 1999), beam iontransport during tearing modes in the DIII-D tokamak(Carolipio et al., 2002), EP confinement in the presence ofstochastic magnetic fields in the Madison symmetric torusreversed field pinch (Fiksel et al., 2005), and more recently tomodel neoclassical tearing mode induced EP losses in ASDEXUpgrade (García-Muñoz et al., 2007).

Suprathermal particle transport by AEs has been addressedin many works (Sigmar et al., 1992; Appel et al., 1995; Todoand Sato, 1998; Candy et al., 1999; Carolipio et al., 2001;Todo, Berk, and Breizman, 2003; Pinches et al., 2006), allyielding the similar conclusion that appreciable losses (abovethe stochastic threshold) require mode amplitudes on the orderof $\delta B _ { r } / B \sim 1 0 ^ { - 3 }$ , when single-n (toroidal mode number)modes are considered. An actual quantitative estimate ofthe stochastic threshold in the multiple-n modes case dependson the specific features of the system being considered (see thefollowing discussion), although it has been shown that themultiple-mode stochastic threshold may be greatly reduced$( \delta B _ { r } \bar { / } B \lesssim 1 0 ^ { - 4 } )$ with respect to the single-n mode case (Hsuð Þand Sigmar, 1992; Sigmar et al., 1992). The critical aspectsconnected with the stochastic threshold for EP transport werediscussed in a pair of recent works (White et al., 2010a,2010b), which analyzed the modification of deuterium beamdistribution in DIII-D plasmas due to the interaction with AEs(TAE and RSAE). The main finding of test-particle transportanalyses is that observed fluctuation levels are slightly abovethe stochastic threshold of the system, making simulation verysensitive not only to mode amplitudes but also to other smalleffects: e.g., omitting the scalar potential fluctuations com-ponent of the magnetic perturbations while retaining all otherrelevant features in the modeling “leads to beam transportmore than an order of magnitude too small to explain theobserved profile flattening.” Near the onset of local stochas-ticity in the particle phase space (Chirikov, 1979; Lichtenbergand Lieberman, 1983, 2010), transport events due to reso-nance overlap of different-n AEs (Breizman, Berk, and Ye,1993; Berk, Breizman, Fitzpatrick, and Wong, 1995; Berket al., 1996) (avalanches) may exhibit characteristic aspects ofsandpile physics and were observed in numerical simulationsof ITER plasmas (Candy et al., 1997), showing negligible α-particle transport due to weakly damped core-localizedmodes, and of TAE mode bursting in a TFTR-like plasmaduring NBI (Candy et al., 1999). These issues are closelyconnected with the crucial roles played by equilibriumgeometry and plasma nonuniformity in the nonlinear EPphase-space dynamics and the onset of stochasticity.

Multimode hybrid MHD-gyrokinetic simulations were alsoused to analyze central flattening of the EP profile in reversed-shear DIII-D discharges, assuming an initial EP profile com-puted from classical NBI deposition (Vlad et al., 2009).Simulation results show good agreement of the relaxed EPprofile due to fast growing n  1 and 2 EPMs with experiments¼measured with the FIDA diagnostics. Furthermore, in the EPMsaturated phase, EPMs are transformed to weak RSAE modes,also in good agreement with experimental measurements inboth frequency and radial localization. After the initial non-linear evolution, simulation results for EP redistributions areremarkably consistent with those obtained by test-particletransport (White et al., 2010a, 2010b). This suggests that withan adequate modeling of the EP source nonlinear gyrokinetic orequivalent numerical simulations (cf. Sec. II) have the capabil-ity of analyzing EP transport in the presence of multiple AEs,and the results may be comparable to test-particle transportcalculations, if particle redistributions and nonlinear modedynamics are not strongly interlinked.

# B. Self-consistent nonperturbative energetic-particle transport

When the interplay of nonlinear mode dynamics and EPtransport processes is intrinsically nonperturbative(cf. Secs. IV.D and VI.A), test-particle transport simulationsmay not reflect the underlying physics of EP redistributions.The first evidence of secular EP transport by EPM was givenby Briguglio, Zonca, and Vlad (1998), showing that modesaturation occurs when the finite radial mode structurecharacteristic scale is comparable to the fluctuation-inducedEP displacement (cf. Sec. IV.D.5).

Hybrid MHD-gyrokinetic simulations have confirmedthe fact that rapid EP transport is expected when thesystem is significantly above marginal stability and thatfast radial particle redistributions lead to fishbone modesaturation and downward frequency chirping (Fu et al.,2006; Vlad et al., 2012). Simulation results also indicatethat fluid nonlinearities do not qualitatively alter thedynamics of the fishbone burst cycle and EP transport(Fu et al., 2006).

Dramatic transport events, such as those observed infishbones and EPMs, occur on time scales of a few inverselinear growth rates (generally, 100–200 Alfven times) and ´have a ballistic character (White et al., 1983) that differ-entiates them from the diffusive multiple-n AE inducedtransport. Experimental observations in the JT-60U tokamakhave also confirmed macroscopic and rapid EP radial redis-tributions in connection with the so-called ALEs (Shinoharaet al., 2001). Numerical simulations of an n  1 EPM¼burst (Briguglio et al., 2007) show that radial profiles ofEPs, computed before and after the EPM induced particleredistributions, agree qualitatively and quantitatively withexperimental measurements (Shinohara et al., 2004). Goodagreement is also obtained on the burst duration. The EPtransport meanwhile also explains the saturation of the ALEburst. These simulation results have been recently confirmedby further numerical studies of ALE nonlinear dynamics, withdetailed investigations of the importance of equilibriumgeometry (Bierwage et al., 2011) and plasma compressibilityeffects (Bierwage et al., 2012). Hybrid MHD-gyrokineticsimulations of single-n modes were also used to comparelinear and nonlinear dynamics of Alfvenic oscillations in´ITER burning plasma scenarios (Gorelenkov et al., 2003;Vlad et al., 2006).

In experimental conditions of practical interest, AE andEPM may coexist and be interlinked by nonlinear transportprocesses. This is the case of slow upward sweeping ACsobserved in JET together with repeated rapid down-sweepingmodes (Pinches et al., 2004). This observation as suggested byhybrid MHD-gyrokinetic simulations of JET experimentalconditions (Zonca et al., 2002) may be explained in terms ofearly resonant excitation of a EPM within the q-minimumsurface and followed later, due to nonlinear dynamic evolutionof the fluctuations, by the formation of a cascade mode at theq-minimum surface. Similar coexistence of TAE and EPM arethe plausible interpretation of TAE avalanches in NSTX(Fredrickson et al., 2009, 2013; Podestà et al., 2009,2011), where the activity of quasiperiodic TAE fluctuationswith limited frequency chirping is followed by the so-calledTAE avalanche. Such phenomenon causes EP losses of up to∼30% over 1 ms and manifests itself as a larger burstamplitude with nonadiabatic frequency sweeping. Test-particle transport simulations show reasonable agreement ofpredicted particle losses with experimental observations,whose features are consistent with the onset of stochasticdiffusion discussed by Berk, Breizman, Fitzpatrick, and Wong(1995) and Berk et al. (1996). On the other hand, the evidenceof nonadiabatic frequency chirping suggests that resonanceoverlap may enhance the free-energy source in the firstphase of quasiperiodic TAE fluctuations with limitedfrequency chirping. Once the EPM excitation threshold isexceeded,33 EPMs, characterized by nonadiabatic frequencysweeping and rapid secular particle redistributions, as dis-cussed in Sec. IV.D.5, may then be triggered. Furtherindications of interesting nonlinear interplay between modestructures and EP transport in the case of TAE avalanches(Fredrickson et al., 2009) come from the experimental growthrates ${ \sim } 1 0 ^ { - 1 } ( \omega _ { 0 } / 2 \pi )$ (Podestà et al., 2011) that are typicallyð Þlarger than those computed from linear stability analyses${ \sim } 1 0 ^ { - 2 } ( \omega _ { 0 } / 2 \pi )$ and from the mode structures that are notð Þalways the same as those reconstructed from reflectometrymeasurements (Podestà et al., 2009). More recent analyses ofthese phenomena are given by Fredrickson et al. (2013).

The synergy between AE and MHD activity, notablysawteeth, is also connected with nonperturbative redistribu-tions of EPs. In the case of DIII-D, the use of high harmonicICRH generates an EP population that transiently stabilizesthe sawtooth instability but destabilizes TAEs (Heidbrinket al., 1999). In the further evolution of the plasma discharge,saturation of the central heating correlates with the onset of theTAEs, while sawtooth crash is eventually caused by thecontinued expansion of the $q = 1$ surface radius. Similar¼observations are made in TFTR plasmas (Bernabei et al.,2000, 2001), where the eventual crash of long-period sawteethis explained in terms of the loss of the stabilizing effect of EPsthat are transported outward by EPM from within the $q = 1$¼surface. An effect similar to that of EPM on sawteeth can alsobe induced by TAEs when, with high values of the safetyfactor at the plasma boundary, their mode structures areshifted deeper into the plasma core, where they can causesufficient EP redistributions to affect sawtooth stabilization.Meanwhile, in some TFTR discharges, it has been demon-strated that the loss of ICRH efficiency may be due to thecombined effect of EPM and TAE, which eventually redis-tribute EPs in a broader region of the plasma volume and mayeven cause global particle losses (Bernabei et al., 1999). Morerecent analyses of the impact of strongly driven fishbones andAEs on EP losses in JET are given by Nabais et al. (2010),while comparisons of numerical simulations and fast-ion lossdetector measurements for fishbones are discussed by Perezvon Thun et al. (2011, 2012).

# C. Transport of energetic particles by microscopic turbulence

The problem of EP transport by microscopic turbulence wasaddressed in the early work by Belikov, Kolesnichenko, andYavorskij (1976), discussing the energy spectrum of α particlesescaping from a plasma as a result of turbulent diffusion. Alater and more systematic theoretical description of the fusionα-particle confinement in tokamaks was provided by Whiteand Mynick (1989), demonstrating that suprathermal particleconfinement is much less deteriorated by microturbulencethan that of thermal plasma, due to orbit averaging and wave-particle decorrelation effects. This picture was also confirmedby numerical simulations of test-particle transport in strongelectrostatic drift wave turbulence (Manfredi and Dendy,1996) and more recently by numerical simulation of turbulenttransport of a slowing down distribution of suprathermalparticles with high birth energy compared to the thermalplasma energy (Angioni and Peeters, 2008; Zhang, Lin, andChen, 2008; Angioni et al., 2009). Experimental observationsconfirmed these general expectations and quantitatively esti-mated the turbulent diffusivity of EPs to be 1 order ofmagnitude less than that of thermal ions for particle energies$E / T _ { c } \gtrsim 1 0$ (Heidbrink and Sadler, 1994; Zweben et al.,2000), with $T _ { c }$ standing for the core plasma thermal energy.Significant interest in this topic was revived more recently byexperimental observations in plasmas with NBI, showingevidence of anomalies in EP transport in AUG (Günteret al., 2007), JT-60U (Suzuki et al., 2008), and DIII-D(Heidbrink, Murakami et al., 2009; Heidbrink, Park et al.,2009), which might have raised concerns about the negativeNBI efficiency in ITER. These observations were connectedwith theoretical (Vlad and Spineanu, 2005) and numericalsimulation analyses (Estrada-Mila, Candy, and Waltz, 2005,2006; Albergante et al., 2009; Angioni et al., 2009), support-ing the fact that a significant level of EP transport could bedriven by microturbulence. This discrepancy between exper-imental measurements and neoclassical predictions of cross-field diffusion of EPs was clarified by Heidbrink, Murakamiet al. (2009) and Heidbrink, Park et al. (2009) looking atDIII-D plasmas, where EP diffusivity was dominated by iontemperature gradient (ITG) driven turbulence, and showing thatanomalies were more pronounced at low $E / T _ { c } ,$ where the effectof microturbulence is strongest. Numerical simulation results(Zhang et al., 2010) demonstrated that EP diffusivities areconsistent with quasilinear predictions (Chen, 1999), confirm-ing the conclusions of original theoretical and numerical works.Thus, EP transport by microturbulence in reactor relevantconditions and above the critical energy (at which plasma ionsand electrons are heated at equal rates by EPs) is negligible andEP turbulent diffusivities have intrinsic interest mostly in presentday experiments with low characteristic values of $E / T _ { c }$ . Thepotential problem of EP transport due to magnetic fluctuations inITER (Hauff et al., 2009), as also reported by Breizman andSharapov (2011), is resolved by these findings (Heidbrink,Murakami et al., 2009; Heidbrink, Park et al., 2009; Zhang et al.,2010), and is further confirmed in dedicated numerical simu-lations (Albergante et al., 2010, 2011, 2012) as well asexperimental studies in DIII-D, supported by numerical andanalytic modeling (Pace et al., 2013). The main possible concernremains as the increased suprathermal particle diffusivities thatmay be expected in DEMO, due to the significantly largeroperation temperature and consequently lower value of $E / T _ { c }$(Albergante et al., 2012).

# VI. CONCLUDING REMARKS AND OUTLOOKS

This work addressed a wide range of linear and nonlinearphysics issues related to SAWs and EPs in burning plasmaswithout, however, the intention of being comprehensive.

Among the physics issues addressed in this work, thetheoretical formulation of the GFLDR provides a unifiedframework for linear as well as nonlinear physics studies andmay serve as a useful interpretative tool for numericalsimulation results and experimental observations. Linearstability problems essentially require the use of alreadyavailable comprehensive gyrokinetic (or equivalent) codesalong with careful modeling of realistic plasma equilibria andphysical boundary conditions. The many benchmarkingactivities in progress worldwide give confidence that suchpredictions on linear physics will be available in the nearfuture. As to nonlinear physics, we have shown that thegoverning equation for the fluctuation radial envelope has thetheoretical structure of a NLSE with integrodifferential non-linear terms. In simplified examples, this equation is shown toyield convective amplification of radially outward-movingEPM wave packets, accompanied by secular displacement ofresonant EPs, as well as a fishbone burst cycle. Comparisonsamong reduced nonlinear theoretical models, numerical sim-ulations, and experimental observations in present toroidaldevices have already started providing new insight into thefundamental issues underlying these processes. Current theo-retical understanding of nonlinear physics have, in particular,indicated the crucial importance of equilibrium geometry,plasma nonuniformities, radial mode structures, and kineticprocesses. Simplified descriptions based on the analogy of theresonant excitation of SAWs by EPs with the 1D bump-on-tailproblem are capable of capturing some of the importantnonlinear dynamics near marginal stability, but, however,do not address the important roles of radial mode structuresand plasma nonuniformities. Nonlinear physics thereforerequire substantially more significant effort to reach the levelof maturity for reliable predictions of Alfvenic fluctuation and ´related transport in reactor relevant conditions. The rapiddevelopment of impressive diagnostics systems and numericalsimulation capabilities renders it feasible that one can expectrapid advance in this important area.

The intended scope of this review has left out severalimportant topics. For example, high-frequency fluctuations$( | \omega | \gtrsim \Omega _ { i } )$ have been neglected, although there is evidence ofj jfusion alpha-particle driven ion cyclotron emission [see, e.g.,Cauffman et al. (1995)], interpreted as resonantly excitedcompressional Alfven eigenmodes (CAEs) ( ´ Belikov,Kolesnichenko, and Silivra, 1995; Gorelenkov and Cheng,1995a, 1995b; Fülöp et al., 1997). The CAE phenomenologyhas been widely studied in NSTX (Fredrickson et al., 2002;Fredrickson, Gorelenkov, and Menard, 2004). Another impor-tant aspect involving the interaction of EPs with waves in thehigh radio-frequency (rf) range is the so-called alpha chan-neling (Fisch and Rax, 1992; Fisch, 2006, 2010, 2012), i.e.,“the diversion of energy from energetic alpha particles towaves” (Fisch, 2000), as an “attempt at detailed control overplasma behavior” to facilitate the development of an eco-nomical fusion reactor. The use of bucket transport in fusionplasmas for removing helium ash from the plasma core as wellas burn control, profile control, and diagnostic tool wasproposed by Mynick and Pomphrey (1994) (cf. Sec. IV.E).Kolesnichenko, Yakovenko, and Lutsenko (2010) andKolesnichenko, Yakovenko, Lutsenko, White, and Weller(2010) pointed out that DAW may channel the energy andmomentum of EPs to different spatial regions, where wavesare absorbed. In this way, EP-driven instabilities may notaffect only the EP radial profiles, but alter thermal plasmatransport as well, notably, the electron heat transport across theequilibrium magnetic field and the plasma rotation profile,consistent with observations in NSTX (Stutman et al., 2009)and W7-AS (Kolesnichenko et al., 2005). Furthermore, it isworthwhile mentioning that Wong et al. (2005) showed thepossibility of producing an internal transport barrier, inducedby radial redistribution of EPs due to Alfvenic instabilities. ´Finally, this review has not addressed important issues relatedto the intrinsic 3D nature of all real systems, including“axisymmetric” toroidal devices. For issues such as toroidalfield ripple induced transport (Goldston and Towner, 1981;Goldston, White, and Boozer, 1981), which arise from thebreaking of axisymmetry in 2D toroidal system, see thecomprehensive ITER summaries (ITER Physics ExpertGroup on Energetic Particles, Heating and Current Drive,1999; Fasoli et al., 2007) and recent reviews by Gorelenkov,Pinches, and Toi (2014) and Pinches et al. (2015). Here weemphasized that AEs may cause global EP losses throughinduced ripple trapping, as discussed by White et al. (1995).For the similarities and differences between tokamaks andstellarators, recent and comprehensive reviews are given byKolesnichenko et al. (2011) and Toi et al. (2011).

Looking beyond, we note that there are two issues whichhave received increasing attention within the fusion commu-nity. One deals with EP transport in the presence of manymodes as expected in ITER. The other deals with theinvestigation of burning fusion plasmas as complex systems,with many interacting degrees of freedom, where the longtime-scale behavior will ultimately determine the reactorperformance. These two interlinked issues are further articu-lated in Secs. VI.A and VI.B, which then conclude this review.

# A. Energetic-particle transport in the presence of many modes

Collective oscillations excited by EPs in burning plasmasare characterized by a dense spectrum of modes withcharacteristic frequencies and spatial locations (Chen andZonca, 2007a; Chen, 2008). One crucial issue, as noted at thebeginning Sec. V, remains the realistic prediction of globaltransport of EPs and fusion products and their impact on thesystem material walls. While quasilinear theory is suited forexplaining EP transport by plasma turbulence (cf. Sec. V), itwas argued that the onset of phase-space stochasticity may bedescribed by a “line-broadened” quasilinear model (Berk,Breizman, Fitzpatrick, and Wong, 1995), accounting for adiscrete spectrum of overlapping modes in the case of multipleAEs (Berk et al., 1996) and which was recently extended andapplied to the analysis of beams interacting with AEs in DIII-D (Ghantous et al., 2012). A detailed discussion of modelassumptions and validity limits was given by Ghantous, Berk,and Gorelenkov (2014). The actual transition to stochasticbehavior in realistic systems, however, depends on the detailsof plasma nonuniformities and equilibrium geometries viaresonance conditions and finite mode structures (cf. Sec. V),as recently shown by White et al. (2010a, 2010b). For thisreason, the only presently viable modeling of EP losses bymultiple AEs is test-particle transport or more sophisticatednonlinear simulations with gyrokinetic or equivalent codes(cf. Sec. II). Simulations along these lines, using linearfluctuation spectra and mode structures, were carried outfor ASDEX Upgrade (Schneller et al., 2013) and are beingpursued for ITER (Lauber, 2015; Schneller, Lauber, andBriguglio, 2016) (cf. Sec. IV.D.4). Other reduced nonlineardynamic descriptions are possible as discussed in Secs. IV.Aand IV.D.5, which may offer a useful tool for gaining deeperinsights into the underlying physics.

The DAW spectrum in present day experiments is, ingeneral, significantly different from that expected of burningplasmas (much lower mode numbers, corresponding to muchlarger relative EP orbits compared with machine size). Thesame holds for the associated kinetic processes and cross-scalecouplings yielding to complex behavior, which will be furtherdiscussed in Sec. VI.B. Nonetheless, some aspects of complexbehavior may still be addressed in existing machines, provid-ing precious feedbacks for theory and modeling. One exampleis the analysis of EP transport during TAE avalanches inNSTX, where multiple modes are excited and the resultant EPredistributions are so far not completely understood(cf. Sec. V). Nonlinear simulation tools may be needed toyield more reliable interpretations of these observations(Fredrickson et al., 2009, 2013).

# B. Complex behavior in burning plasmas

A burning plasma is a complex self-organized system,where among the crucial processes to understand there are(turbulent) transport and fast-ion–fusion product inducedcollective effects (Zonca et al., 2006). Complexity and self-organization are intrinsic to the very nature of burningplasmas, where the self-sustainment of fusion reactions forefficient power production requires that stationary conditionsare achieved when in D-T plasmas almost the whole powerdensity balance to compensate losses is provided by heatingfrom fusion alphas. Meanwhile, fast ions in the same MeVenergy range, produced mainly by ICRH and negative NBI(NNBI), will be used to heat and fuel the thermal plasma,provide rotation, and drive current. Together with fusionproduced alpha particles, these fast ions are a potentialfree-energy source for driving collective plasma oscillations,which may induce or enhance transport processes.Complexity and self-organization are consequences of theinteraction of EPs with plasma instabilities and turbulence; ofthe strong nonlinear coupling mediated by the EP populationthat will take place between fusion reactivity profiles, pressuredriven currents, MHD stability, transport, and plasma boun-dary interactions; and, finally, of the long time-scale nonlinear(complex) behavior that may affect the overall fusion perfor-mance and eventually pose issues for the stability and controlof the fusion burn. The role of EPs is also unique as mediatorsof cross-scale couplings, for they can drive instabilities on themesoscales, intermediate between the microscopic thermal ionLarmor radius and the macroscopic plasma equilibrium scalelength. EP-driven Alfvenic instabilities could also provide a ´nonlinear feedback onto the macroscale system via the inter-play of plasma equilibrium and fusion reactivity profiles, aswell as excite microscopic radial mode structures at SAWcontinuum resonances, which by mode conversion yieldfluctuations that may propagate and be absorbed elsewhere(Kolesnichenko, Yakovenko, and Lutsenko, 2010).Furthermore, noting that instabilities may also be excitedfrom microscales to mesoscales to macroscales (cf. Sec. III)has made the theoretical approach based on an extendedinertial range dubious for burning fusion plasmas.

These physics are unique to burning plasmas and require aconceptual shift with respect to the way phenomena arecurrently investigated in present day experiments. For exam-ple, EP power density profiles and characteristic wavelengthsof the collective modes in reactor relevant plasmas will bedifferent. MeV energy ion tails, meanwhile, will provide thedominant electron heating and, thereby, introduce differentweighting of the electron driven microturbulence.Furthermore, plasma operation scenarios will reflect differentplasma edge conditions and plasma wall interactions at highdensity and low collisionality. For these reasons, importantroles will be played by predictive capabilities based onnumerical simulations (Batchelor et al., 2007; Lauber,2013) as well as by fundamental theories for developingsimplified yet relevant models, to provide the necessaryinsight into the basic physics processes. Experiments in thisrespect have a key role in providing experimental evidence formodeling verification and validation. In the perspective ofITER (Tamabechi et al., 1991; Aymar et al., 1997), it is crucialto investigate these physics issues, exploiting positive feed-backs between experiment, numerical simulation, and theory,and integrating the largest number of aspects that are impor-tant for complexity in reactor relevant plasmas.

In addition to spontaneous generation by DWT, zonal flowsincluding the finite-frequency geodesic acoustic mode (GAM)(Winsor, Johnson, and Dawson, 1968) or more generally ZScan also be generated by nonlinear AE and EPM dynamics,depending on proximity to marginal stability (cf. Sec. IV.C).Meanwhile, strongly driven EPMs cause radial modulations inEP profiles, affecting thus the EP distribution function(cf. Secs. IV.D.5 and IV.D.6), which may produce similarstructures in the electron temperature profile and eventuallyalter the free-energy source driving DW turbulence andtransport. In general, the ZS evolution must be self-consistently determined with that of all other relevant non-linearly coupled degrees of freedom and could determine thelong time-scale nonlinear dynamics of burning plasmas and,thereby, the reactor fusion performance.

In this respect, one important issue is the determination ofhierarchy of relevant nonlinear time scales for the variouscross-scale couplings including realistic conditions, such asproper equilibrium geometry, spatial nonuniformity, andkinetic effects (Zonca, 2008; Zonca and Chen, 2008; Zoncaet al., 2013, 2015a). Numerical simulations as well asexperimental studies are beginning to address these issues.

# ACKNOWLEDGMENTS

We are grateful to many colleagues for their contributionsto this review: S. Bernabei, A. J. Brizard, A. Cardinali, N.Carlevaro, W. Chen, C. Z. Cheng, D. S. Darrow, G. Dattoli, J.Decker, R. O. Dendy, W. Deng, X. T. Ding, C. di Troia,J. Q. Dong, M. J. Engebretson, D. F. Escande, A. Fasoli,G. Fogaccia, G. Y. Fu, X. Garbet, L. Giannessi,

N. N. Gorelenkov, J. P. Graves, Z. O. Guimarães-Filho, Z. Guo,T. S. Hahm, P. Helander, C. Hidalgo, Ya. I. Kolesnichenko, A.Könies, M. Lesur, Y. Lin, Z. Lin, A. V. Melnikov, A. Merle, G.Montani, R. Nazikian, C. Nguyen, S. D. Pinches, B. D. Scott,K. Shinohara, P. K. Shukla, G. Sonnino, D. A. Spong, L.Stenflo, D. Testa, B. J. Tobias, Y. Todo, K. Toi, M. A. VanZeeland, R. E. Waltz, A. Weller, H. S. Zhang, and L. J. Zheng.In particular, we are indebted to in depth discussions with A.Biancalani, A. Bierwage, S. Briguglio, I. Chavdarovski, E. D.Fredrickson, W. W. Heidbrink, Ph. Lauber, Z. X. Lu, A. V.Milovanov, M. Podestà, Z. Y. Qiu, G. Vlad, X. Wang, and R. B.White. We are also grateful to S. Briguglio, G. Y. Fu, G. Vlad,and X. Wang for granting their permission for reproducing inthis review figures from their original works. This work wassupported by the US DOE, NSF, the National MagneticallyConfined Fusion Energy Research Program of China(NMCFERP-CN), and NSFC grants, and by EuratomCommunities under the contract of Association betweenEURATOM/ENEA. This work was also partly supported byEuropean Unions Horizon 2020 Research and InnovationProgram under Grant No. 633053 as Enabling ResearchProjects ER14-ENEA_Frascati-01 and ER15-ENEA-03.

# REFERENCES



Albergante, M., A. Fasoli, J. P. Graves, S. Brunner, and W. A.Cooper, 2012, Nucl. Fusion 52, 094016.





Albergante, M., J. P. Graves, A. Fasoli, F. Jenko, and T. Dannert,2009, Phys. Plasmas 16, 112301.





Albergante, M., J. P. Graves, A. Fasoli, M. Jucker, X. Lapillonne, andW. A. Cooper, 2011, Plasma Phys. Controlled Fusion 53, 054002.





Albergante, M., J. P. Graves, A. Fasoli, and X. Lapillonne, 2010,Nucl. Fusion 50, 084013.





Alfven, H., 1942, ´ Nature (London) 150, 405.





Alfven, H., 1950, ´ Cosmical Electrodynamics (Clarendon, Oxford, UK).





Al’tshul’, L. M., and V. I. Karpman, 1965, Zh. Eksp. Teor. Fiz. 49,515 [Sov. Phys. JETP 22, 361 (1966)].





Anderson, P. W., 1958, Phys. Rev. 109, 1492.





Angioni, C., and A. Peeters, 2008, Phys. Plasmas 15, 052307.





Angioni, C., A. G. Peeters, G. V. Pereverzev, A. Bottino, J. Candy, R.Dux, E. Fable, T. Hein, and R. E. Waltz, 2009, Nucl. Fusion 49,055013.





Annibaldi, S. V., F. Zonca, and P. Buratti, 2007, Plasma Phys.Controlled Fusion 49, 475.





Antoni, M., Y. Elskens, and D. F. Escande, 1998, Phys. Plasmas 5, 841.





Antoniazzi, A., R. S. Johal, D. Fanelli, and S. Ruffo, 2008, Commun.Nonlinear Sci. Numer. Simul. 13, 2.





Antonsen, T. M., and B. Lane, 1980, Phys. Fluids 23, 1205.





Antonsen, T. M., B. Lane, and J. J. Ramos, 1981, Phys. Fluids 24,1465.





Antonsen, T. M., and Y. C. Lee, 1982, Phys. Fluids 25, 132.





Appel, L. C., H. L. Berk, D. Borba, B. N. Breizman, T. C. Hender, G.T. A. Huysmans, W. Kerner, M. S. Pekker, S. D. Pinches, and S. E.Sharapov, 1995, Nucl. Fusion 35, 1697.





Appert, K., R. Gruber, F. Troyon, and J. Vaclavik, 1982, PlasmaPhys. 24, 1147.





Aymar, R., V. Chuyanov, M. Huguet, R. Parker, Y. Shimamura, andthe ITER Joint Central Team and Home Teams, 1997, in Proceed-ings of the 16th International Conference on Fusion Energy 1996,Vol. 1 (International Atomic Energy Agency, Vienna), p. 3.





Bak, P., C. Tang, and K. Wiesenfeld, 1987, Phys. Rev. Lett. 59, 381.





Barston, E. M., 1964, Ann. Phys. (N.Y.) 29, 282.





Barth, I., L. Friedland, and A. G. Shagalov, 2008, Phys. Plasmas 15,082110.





Bass, E., and R. E. Waltz, 2010, Phys. Plasmas 17, 112319.





Batchelor, D. A., et al., 2007, Plasma Sci. Technol. 9, 312.





Belikov, V. S., Ya. I. Kolesnichenko, and V. N. Oraevskij, 1968, Zh.Eksp. Teor. Fiz. 5, 2210 [Sov. Phys. JETP 28, 1172 (1969)].





Belikov, V. S., Ya. I. Kolesnichenko, and V. N. Oraevskij, 1974, Sov.Phys. JETP 39, 828.





Belikov, V. S., Ya. I. Kolesnichenko, and O. A. Silivra, 1995, Nucl.Fusion 35, 1603.





Belikov, V. S., Ya. I. Kolesnichenko, and V. A. Yavorskij, 1976, Nucl.Fusion 16, 783.





Belova, E. V., N. N. Gorelenkov, and C. Z. Cheng, 2003, Phys.Plasmas 10, 3240.





Bergkvist, T., and T. Hellsten, 2004, in Theory of Fusion Plasmas,edited by J. W. Connor, O. Sauter, and E. Sindoni (EditriceCompositori, Società Italiana di Fisica, Bologna, Italy), p. 123.





Bergkvist, T., T. Hellsten, and K. Holmström, 2007, Nucl. Fusion 47,1131.





Bergkvist, T., T. Hellsten, T. Johnson, and M. Laxåback, 2005, Nucl.Fusion 45, 485.





Berk, H. L., D. N. Borba, B. N. Breizman, S. D. Pinches, and S. E.Sharapov, 2001, Phys. Rev. Lett. 87, 185002.





Berk, H. L., C. J. Boswell, D. Borba, A. C. A. Figueiredo, T. Johnson,M. F. F. Nave, S. D. Pinches, S. E. Sharapov, and JET EFDAcontributors, 2006, Nucl. Fusion 46, S888.





Berk, H. L., and B. N. Breizman, 1990a, Phys. Fluids B 2, 2226.





Berk, H. L., and B. N. Breizman, 1990b, Phys. Fluids B 2, 2235.





Berk, H. L., and B. N. Breizman, 1990c, Phys. Fluids B 2, 2246.





Berk, H. L., and B. N. Breizman, 1996, Comments Plasma Phys.Control. Fusion 17, 129.





Berk, H. L., B. N. Breizman, J. Candy, M. Pekker, and N. V.Petiashvili, 1999, Phys. Plasmas 6, 3102.





Berk, H. L., B. N. Breizman, J. Fitzpatrick, M. S. Pekker, H. V.Wong, and K. L. Wong, 1996, Phys. Plasmas 3, 1827.





Berk, H. L., B. N. Breizman, J. Fitzpatrick, and H. V. Wong, 1995,Nucl. Fusion 35, 1661.





Berk, H. L., B. N. Breizman, and M. Pekker, 1995, Phys. Plasmas 2,3007.





Berk, H. L., B. N. Breizman, and M. Pekker, 1996, Phys. Rev. Lett.76, 1256.





Berk, H. L., B. N. Breizman, and M. S. Pekker, 1997, Plasma Phys.Rep. 23, 778.





Berk, H. L., B. N. Breizman, and N. V. Petiashvili, 1997, Phys. Lett.A 234, 213.





Berk, H. L., B. N. Breizman, and H. Ye, 1992a, Phys. Rev. Lett. 68,3563.





Berk, H. L., B. N. Breizman, and H. Ye, 1992b, Phys. Lett. A 162, 475.





Berk, H. L., R. R. Mett, and D. M. Lindberg, 1993, Phys. Fluids B 5,3969.





Berk, H. L., C. W. Nielson, and K. W. Roberts, 1970, Phys. Fluids 13,980.





Berk, H. L., M. N. Rosenbluth, R. H. Cohen, and W. M. Nevins,1985, Phys. Fluids 28, 2824.





Berk, H. L., J. W. Van Dam, D. Borba, J. Candy, G. T. A. Huysmans,and S. Sharapov, 1995, Phys. Plasmas 2, 3401.





Berman, R. H., D. J. Tetreault, and T. H. Dupree, 1983, Phys. Fluids26, 2437.





Bernabei, S., et al., 1999, Phys. Plasmas 6, 1880.





Bernabei, S., et al., 2000, Phys. Rev. Lett. 84, 1212.





Bernabei, S., et al., 2001, Nucl. Fusion 41, 513.





Bernstein, I. B., E. A. Frieman, M. D. Kruskal, and R. M. Kulsrud,1958, Proc. R. Soc. A 244, 17.





Bernstein, I. B., J. M. Greene, and M. D. Kruskal, 1957, Phys. Rev.108, 546.





Betti, R., 1995, Phys. Rev. Lett. 74, 2949.





Betti, R., and J. P. Freidberg, 1991, Phys. Fluids B 3, 1865.





Betti, R., and J. P. Freidberg, 1992, Phys. Fluids B 4, 1465.





Biancalani, A., L. Chen, F. Pegoraro, and F. Zonca, 2010a, Phys. Rev.Lett. 105, 095002.





Biancalani, A., L. Chen, F. Pegoraro, and F. Zonca, 2010b, Phys.Plasmas 17, 122106.





Biancalani, A., L. Chen, F. Pegoraro, and F. Zonca, 2011, PlasmaPhys. Controlled Fusion 53, 025009.





Bierwage, A., N. Aiba, Y. Todo, W. Deng, M. Ishikawa, G.Matsunaga, K. Shinohara, and M. Yagi, 2012, Plasma FusionRes. 7, 2403081.





Bierwage, A., Y. Todo, N. Aiba, K. Shinohara, M. Ishikawa, and M.Yagi, 2011, Plasma Fusion Res. 6, 2403109.





Biglari, H., and L. Chen, 1986, Phys. Fluids 29, 1760.





Biglari, H., and L. Chen, 1991, Phys. Rev. Lett. 67, 3681.





Biglari, H., F. Zonca, and L. Chen, 1992, Phys. Fluids B 4, 2385.





Biskamp, D., 1993, Nonlinear Magnetohydrodynamics (CambridgeUniversity Press, Cambridge, UK).





Bondeson, A., and M. S. Chu, 1996, Phys. Plasmas 3, 3013.





Bondeson, A., and D. J. Ward, 1994, Phys. Rev. Lett. 72, 2709.





Bonifacio, R., L. De Salvo, P. Pierini, and N. Piovella, 1990, Nucl.Instrum. Methods Phys. Res., Sect. A 296, 358.





Bonifacio, R., L. De Salvo, P. Pierini, N. Piovella, and C. Pellegrini,1994, Phys. Rev. Lett. 73, 70.





Boozer, A. H., 1981, Phys. Fluids 24, 1999.





Boozer, A. H., 1982, Phys. Fluids 25, 520.





Breizman, B. N., 2006, AIP Conf. Proc. 871, 15.





Breizman, B. N., 2010, Nucl. Fusion 50, 084014.





Breizman, B. N., 2011, Fusion Sci. Technol. 59, 549.





Breizman, B. N., H. L. Berk, M. Pekker, F. Porcelli, G. V. Stupakov,and K. L. Wong, 1997, Phys. Plasmas 4, 1559.





Breizman, B. N., H. L. Berk, and H. Ye, 1993, Phys. Fluids B 5,3217.





Breizman, B. N., and S. E. Sharapov, 2011, Plasma Phys. ControlledFusion 53, 054001.





Briguglio, S., 2012 (private communication).





Briguglio, S., G. Fogaccia, G. Vlad, F. Zonca, K. Shinohara, M.Ishikawa, and M. Takechi, 2007, Phys. Plasmas 14, 055904.





Briguglio, S., G. Vlad, X. Wang, and F. Zonca, 2012, in Report onbenchmark for nonlinear code, 8th Meeting of the ITPA EnergeticParticle Physics Topical Group, held in conjunction with the 19thmeeting of the ITPA MHD Stability Topical Group, Toki, Japan,March 5–9.





Briguglio, S., G. Vlad, F. Zonca, and G. Fogaccia, 2002, Phys. Lett.A 302, 308.





Briguglio, S., G. Vlad, F. Zonca, and C. Kar, 1995, Phys. Plasmas 2,3711.





Briguglio, S., and X. Wang, 2013 (private communication).





Briguglio, S., X. Wang, F. Zonca, G. Vlad, G. Fogaccia, C. Di Troia,and V. Fusco, 2014, Phys. Plasmas 21, 112301.





Briguglio, S., F. Zonca, and G. Vlad, 1998, Phys. Plasmas 5, 3287.





Brizard, A., 1994, Phys. Plasmas 1, 2460.





Brizard, A. J., 1989, J. Plasma Phys. 41, 541.





Brizard, A. J., 1990, Ph.D. thesis (Princeton University, Princeton,NJ).





Brizard, A. J., 1992, Phys. Fluids B 4, 1213.





Brizard, A. J., and T. S. Hahm, 2007, Rev. Mod. Phys. 79, 421.





Brizard, A. J., and N. Tronko, 2012, arXiv:1205.5772v1.





Buratti, P., P. Smeulders, F. Zonca, S. Annibaldi, M. De Benedetti, H.Kroegler, G. Regnoli, O. Tudisco, and the FTU-team, 2005, Nucl.Fusion 45, 1446.





Campbell, D. J., et al., 1988, Phys. Rev. Lett. 60, 2148.





Candy, J., H. L. Berk, B. N. Breizman, and F. Porcelli, 1999, Phys.Plasmas 6, 1822.





Candy, J., D. Borba, H. L. Berk, G. T. A. Huysmans, and W. Kerner,1997, Phys. Plasmas 4, 2597.





Candy, J., and M. N. Rosenbluth, 1993, Plasma Phys. ControlledFusion 35, 957.





Candy, J., and M. N. Rosenbluth, 1994, Phys. Plasmas 1, 356.





Carlevaro, N., D. Fanelli, X. Garbet, P. Ghendrih, G. Montani, and M.Pettini, 2014, Plasma Phys. Controlled Fusion 56, 035013.





Carolipio, E. M., W. W. Heidbrink, C. Z. Cheng, M. S. Chu, G. Y. Fu,D. A. Spong, A. D. Turnbull, and R. B. White, 2001, Phys. Plasmas8, 3391.





Carolipio, E. M., W. W. Heidbrink, C. B. Forest, and R. B. White,2002, Nucl. Fusion 42, 853.





Cary, J. R., and A. J. Brizard, 2009, Rev. Mod. Phys. 81, 693.





Catto, P. J., W. M. Tang, and D. E. Baldwin, 1981, Plasma Phys. 23,639.





Cauffman, S., R. Majeski, K. G. McClements, and R. O. Dendy,1995, Nucl. Fusion 35, 1597.





Chapman, I. T., R. Kemp, and D. J. Ward, 2011, Fusion Eng. Des. 86,141.





Chapman, I. T., et al., 2007, Plasma Phys. Controlled Fusion 49,B385.





Chavdarovski, I., and F. Zonca, 2009, Plasma Phys. ControlledFusion 51, 115001.





Chavdarovski, I., and F. Zonca, 2014, Phys. Plasmas 21, 052506.





Chen, L., 1988, in Theory of Fusion Plasmas, edited by J. Vaclavik,F. Troyon, and E. Sindoni (Association EURATOM, Bologna),p. 327.





Chen, L., 1994, Phys. Plasmas 1, 1519.





Chen, L., 1999, J. Geophys. Res. 104, 2421.





Chen, L., 2008, Plasma Phys. Controlled Fusion 50, 124001.





Chen, L., and A. Hasegawa, 1974a, Phys. Fluids 17, 1399.





Chen, L., and A. Hasegawa, 1974b, J. Geophys. Res. 79, 1024.





Chen, L., and A. Hasegawa, 1991, J. Geophys. Res. 96, 1503.





Chen, L., J. Y. Hsu, P. K. Kaw, and P. H. Rutherford, 1978, Nucl.Fusion 18, 1371.





Chen, L., Z. Lin, and R. B. White, 2000, Phys. Plasmas 7, 3129.





Chen, L., Z. Lin, R. B. White, and F. Zonca, 2001, Nucl. Fusion 41,747.





Chen, L., and S. T. Tsai, 1983, Plasma Phys. 25, 349.





Chen, L., J. Vaclavik, and G. W. Hammett, 1988, Nucl. Fusion 28,389.





Chen, L., R. B. White, G. Rewoldt, P. L. Colestock, P. H. Rutherford,M. N. Bussac, Y. P. Chen, F. J. Ke, and S. T. Tsai, 1989, inProceedings of the 12th International Conference on PlasmaPhysics and Controlled Nuclear Fusion Research, Nice(France), Vol. 2 (International Atomic Energy Agency, Vienna),p. 77.





Chen, L., R. B. White, and M. N. Rosenbluth, 1984, Phys. Rev. Lett.52, 1122.





Chen, L., R. B. White, and F. Zonca, 2004, Phys. Rev. Lett. 92,075004.





Chen, L., and F. Zonca, 1995, Phys. Scr. T60, 81.





Chen, L., and F. Zonca, 2007a, Nucl. Fusion 47, S727.





Chen, L., and F. Zonca, 2007b, Nucl. Fusion 47, 886.





Chen, L., and F. Zonca, 2011, Europhys. Lett. 96, 35001.





Chen, L., and F. Zonca, 2012, Phys. Rev. Lett. 109, 145002.





Chen, L., and F. Zonca, 2013, Phys. Plasmas 20, 055402.





Chen, L., F. Zonca, and Z. Lin, 2005, Plasma Phys. ControlledFusion 47, B71.





Chen, L., F. Zonca, R. A. Santoro, and G. Hu, 1998, Plasma Phys.Controlled Fusion 40, 1823.





Chen, W., et al., 2011, Nucl. Fusion 51, 063010.





Chen, Y., and S. E. Parker, 2011, Phys. Plasmas 18, 055703.





Chen, Y., S. E. Parker, J. Lang, and G.-Y. Fu, 2010, Phys. Plasmas 17,102504.





Chen, Y., and R. B. White, 1997, Phys. Plasmas 4, 3591.





Chen, Y., R. B. White, G.-Y. Fu, and R. Nazikian, 1999, Phys.Plasmas 6, 226.





Cheng, C. Z., L. Chen, and M. S. Chance, 1985, Ann. Phys. (N.Y.)161, 21.





Cheng, C. Z., G. Y. Fu, and J. W. Van Dam, 1988, in Theory ofFusion Plasmas, edited by J. Vaclavik, F. Troyon, and E. Sindoni(Association EURATOM, Bologna), p. 259.





Chirikov, B. V., 1979, Phys. Rep. 52, 263.





Chu, C., M.-S. Chu, and T. Ohkawa, 1978, Phys. Rev. Lett. 41, 653.





Chu, M. S., J. M. Greene, L. L. Lao, A. D. Turnbull, and M. S.Chance, 1992, Phys. Fluids B 4, 3713.





Chu, M. S., et al., 1993, in Plasma Physics and Controlled NuclearFusion Research 1992, Vol. I CN-56/D-2-3 (International AtomicEnergy Agency, Vienna), p. 855.





Cohen, R. H., and R. L. Dewar, 1974, J. Geophys. Res. 79, 4174.





Connor, J. W., R. J. Hastie, and J. B. Taylor, 1978, Phys. Rev. Lett.40, 396.





Connor, J. W., R. J. Hastie, and J. B. Taylor, 1979, Proc. R. Soc. A365, 1.





Connor, J. W., W. M. Tang, and J. B. Taylor, 1983, Phys. Fluids 26,158.





Conte, R., and M. Musette, 1993, Physica (Amsterdam) 69D, 1.





Coppi, B., 1977, Phys. Rev. Lett. 39, 939.





Coppi, B., R. J. Hastie, S. Migliuolo, F. Pegoraro, and F. Porcelli,1988, Phys. Lett. A 132, 267.





Coppi, B., S. Migliuolo, and F. Porcelli, 1988, Phys. Fluids 31, 1630.





Coppi, B., and F. Porcelli, 1986, Phys. Rev. Lett. 57, 2272.





Cox, M., and MAST Team, 1999, Fusion Eng. Des. 46, 397.





Curran, D., Ph. Lauber, P. J. Mc Carthy, S. da Graça, V. Igochine, andthe ASDEX Upgrade Team, 2012, Plasma Phys. Controlled Fusion54, 055001.





Dewar, R. L., J. Manickam, R. C. Grimm, and M. S. Chance, 1981,Nucl. Fusion 21, 493.





Dewar, R. L., J. Manickam, R. C. Grimm, and M. S. Chance, 1982,Nucl. Fusion 22, 307.





Diamond, P. H., S.-I. Itoh, K. Itoh, and T. S. Hahm, 2005, PlasmaPhys. Controlled Fusion 47, R35.





Dicke, R. H., 1954, Phys. Rev. 93, 99.





Ding, X. T., et al., 2002, Nucl. Fusion 42, 491.





D’Ippolito, D. A., and J. P. Goedbloed, 1980, Plasma Phys. 22, 1091.





Drummond, W. E., and D. Pines, 1962, Nucl. Fusion Suppl. Pt. 3,1049.





Dubin, D., J. A. Krommes, C. Oberman, and W. W. Lee, 1983, Phys.Fluids 26, 3524.





DuBois, D. F., and M. V. Goldman, 1965, Phys. Rev. Lett. 14, 544.





DuBois, D. F., and M. V. Goldman, 1967, Phys. Rev. Lett. 19, 1105.





Duong, H. H., W. W. Heidbrink, E. J. Strait, T. W. Petrie, R. Lee, R.A. Moyer, and J. G. Watkins, 1993, Nucl. Fusion 33, 749.





Dupree, T. H., 1970, Phys. Rev. Lett. 25, 789.





Dupree, T. H., 1972, Phys. Fluids 15, 334.





Dupree, T. H., 1982, Phys. Fluids 25, 277.





Edery, D., X. Garbet, J. Roubin, and A. Samain, 1992, Plasma Phys.Controlled Fusion 34, 1089.





Elsasser, W. M., 1956, Rev. Mod. Phys. 28, 135.





Engebretson, M. J., L. J. Zanetti, T. A. Potemra, W. Baumjohann, H.Lühr, and M. H. Acuna, 1987, J. Geophys. Res. 92, 10053.





Estrada-Mila, C., J. Candy, and R. E. Waltz, 2005, Phys. Plasmas 12,022305.





Estrada-Mila, C., J. Candy, and R. E. Waltz, 2006, Phys. Plasmas 13,112303.





Fajans, J., and L. Friedland, 2001, Am. J. Phys. 69, 1096.





Fajans, J., E. Gilson, and L. Friedland, 1999, Phys. Rev. Lett. 82,4444.





Fasoli, A., B. N. Breizman, D. Borba, R. F. Heeter, M. S. Pekker, andS. E. Sharapov, 1998, Phys. Rev. Lett. 81, 5564.





Fasoli, A., D. Testa, S. Sharapov, H. L. Berk, B. Breizman, A.Gondhalekar, R. F. Heeter, M. Mantsinen, and contributors to theEFDA-JET Workprogramme, 2002, Plasma Phys. ControlledFusion 44, B159.





Fasoli, A., et al., 2007, Nucl. Fusion 47, S264.





Feng, Z., Z. Qiu, and Z. Sheng, 2013, Phys. Plasmas 20, 122309.





Fiksel, G., B. Hudson, D. J. Den Hartog, R. M. Magee, R. OConnell,S. C. Prager, A. D. Beklemishev, V. I. Davydenko, A. A. Ivanov,and Yu. A. Tsidulko, 2005, Phys. Rev. Lett. 95, 125001.





Finn, J., 1995, Phys. Plasmas 2, 198.





Fisch, N., 2000, Nucl. Fusion 40, 1095.





Fisch, N. J., 2006, Phys. Rev. Lett. 97, 225001.





Fisch, N. J., 2010, J. Plasma Phys. 76, 627.





Fisch, N. J., 2012, Internal Report PPPL-4766 (PPL, Princeton, NJ).





Fisch, N. J., and J. M. Rax, 1992, Phys. Rev. Lett. 69, 612.





Fitzpatrick, R., and A. Y. Aydemir, 1996, Nucl. Fusion 36, 11.





Flach, S., D. O. Krimer, and Ch. Skokos, 2009, Phys. Rev. Lett. 102,024101.





Fredrickson, E. D., N. N. Gorelenkov, and J. Menard, 2004, Phys.Plasmas 11, 3653.





Fredrickson, E. D., et al., 2002, Phys. Plasmas 9, 2069.





Fredrickson, E. D., et al., 2009, Phys. Plasmas 16, 122505.





Fredrickson, E. D., et al., 2013, Nucl. Fusion 53, 013006.





Freidberg, J. P., 1987, Ideal Magnetohydrodynamics (Plenum Press,New York/London).





Friedland, L., P. Khain, and A. G. Shagalov, 2006, Phys. Rev. Lett.96, 225001.





Frieman, E. A., and L. Chen, 1982, Phys. Fluids 25, 502.





Fu, G. Y., 1995, Phys. Plasmas 2, 1029.





Fu, G. Y., 2008, Phys. Rev. Lett. 101, 185002.





Fu, G. Y., and C. Z. Cheng, 1992, Phys. Fluids B 4, 3722.





Fu, G. Y., J. Lang, Y. Chen, H. L. Berk, E. Fredrickson,N. Gorelenkov, and M. Podestà, 2010, in Proceedings of the23rd International Conference on Fusion Energy 2010(International Atomic Energy Agency, Vienna), CD-ROM fileTHW/2-2Rb.





Fu, G. Y., and W. Park, 1995, Phys. Rev. Lett. 74, 1594.





Fu, G. Y., W. Park, H. R. Strauss, J. Breslau, J. Chen, S. Jardin, andL. E. Sugiyama, 2006, Phys. Plasmas 13, 052517.





Fu, G. Y., and J. W. Van Dam, 1989a, Phys. Fluids B 1, 1949.





Fu, G. Y., and J. W. Van Dam, 1989b, Phys. Fluids B 1, 2404.





Fu, G. Y., et al., 1989, in Plasma Physics and Controlled NuclearFusion Research 1988, Nice, Vol. 1 (International Atomic EnergyAgency, Vienna), p. 291.





Fujisawa, A., et al., 2007, Phys. Rev. Lett. 98, 165001.





Fülöp, T., Ya. I. Kolesnichenko, M. Lisak, and D. Anderson, 1997,Nucl. Fusion 37, 1281.





Furth, H. P., J. Killeen, M. N. Rosenbluth, and B. Coppi, 1965, inPlasma Physics and Controlled Nuclear Fusion Research 1964,Vol. I (IAEA, Vienna), p. 103.





Galeev, A. A., V. I. Karpman, and R. Z. Sagdeev, 1965, Sov. Phys.Dokl. 9, 681.





García-Muñoz, M., H.-U. Fahrbach, H. Zohm, and the ASDEXUpgrade Team, 2009, Rev. Sci. Instrum. 80, 053503.





García-Muñoz, M., P. Martin, H.-U. Fahrbach, M. Gobbin, S. Günter,M. Maraschek, L. Marrelli, H. Zohm, and the ASDEX UpgradeTeam, 2007, Nucl. Fusion 47, L10.





García-Muñoz, M., et al., 2011, Nucl. Fusion 51, 103013.





Gerjuoy, E., A. Rau, and L. Spruch, 1983, Rev. Mod. Phys. 55, 725.





Ghantous, K., H. L. Berk, and N. N. Gorelenkov, 2014, Phys.Plasmas 21, 032119.





Ghantous, K., N. N. Gorelenkov, H. L. Berk, W. W. Heidbrink, andM. A. V. Zeeland, 2012, Phys. Plasmas 19, 092511.





Giannessi, L., P. Musumeci, and S. Spampinati, 2005, J. Appl. Phys.98, 043110.





Gibson, A., and the JET Team, 1998, Phys. Plasmas 5, 1839.





Gimblett, C. G., and R. J. Hastie, 2000, Phys. Plasmas 7, 258.





Glasser, A. H., 1977, in Finite Beta Theory Workshop, Varenna,1977, Vol. CONF-7709167 (U.S. Department of Energy,Washington, DC), p. 55.





Glasser, A. H., J. M. Green, and J. L. Johnson, 1975, Phys. Fluids 18,875.





Goedbloed, J. P., 1984, Physica (Amsterdam) 12D, 107.





Goldston, R. J., and H. H. J. Towner, 1981, J. Plasma Phys. 26, 283.





Goldston, R. J., R. B. White, and A. H. Boozer, 1981, Phys. Rev.Lett. 47, 647.





Gorelenkov, N. N., H. L. Berk, R. Budny, C. Z. Cheng, G. Fu, W. W.Heidbrink, G. J. Kramer, D. Meade, and R. Nazikian, 2003, Nucl.Fusion 43, 594.





Gorelenkov, N. N., H. L. Berk, E. Fredrickson, S. E. Sharapov, andJET EFDA Contributors, 2007, Phys. Lett. A 370, 70.





Gorelenkov, N. N., Y. Chen, R. B. White, and H. L. Berk, 1999, Phys.Plasmas 6, 629.





Gorelenkov, N. N., and C. Z. Cheng, 1995a, Phys. Plasmas 2, 1961.





Gorelenkov, N. N., and C. Z. Cheng, 1995b, Nucl. Fusion 35, 1743.





Gorelenkov, N. N., and W. W. Heidbrink, 2002, Nucl. Fusion 42,150.





Gorelenkov, N. N., S. D. Pinches, and K. Toi, 2014, Nucl. Fusion 54,125001.





Gorelenkov, N. N., M. A. Van Zeeland, H. L. Berk, N. A. Crocker, D.Darrow, E. Fredrickson, G. Fu, W. W. Heidbrink, J. Menard, and R.Nazikian, 2009, Phys. Plasmas 16, 056107.





Gorelenkov, N. N., et al., 2000, Nucl. Fusion 40, 1311.





Gorelenkov, N. N., et al., 2007, Plasma Phys. Controlled Fusion 49,B371.





Górska, K., K. A. Penson, D. Babusci, G. Dattoli, and G. H. E.Duchamp, 2012, Phys. Rev. E 85, 031138.





Grad, H., 1969, Phys. Today 22, No. 12, 34.





Graves, J. P., I. T. Chapman, S. Coda, M. Lennholm, M. Albergante,and M. Jucker, 2012, Nat. Commun. 3, 624.





Graves, J. P., et al., 2010, Nucl. Fusion 50, 052002.





Greene, J. M., and J. L. Johnson, 1968, Plasma Phys. 10, 729.





Gregoratto, D., A. Bondeson, M. S. Chu, and A. M. Garofalo, 2001,Plasma Phys. Controlled Fusion 43, 1425.





Gross, E. P., 1961, Nuovo Cimento 20, 454.





Grossman, W., and J. Tataronis, 1973, Z. Phys. 261, 217.





Grove, D. J., and D. M. Meade, 1985, Nucl. Fusion 25, 1167.





Gruzinov, I., A. Das, P. H. Diamond, and A. Smolyakov, 2002, Phys.Lett. A 302, 119.





Gryaznevich, M. P., and S. E. Sharapov, 2004, Plasma Phys. Con-trolled Fusion 46, S15.





Gryaznevich, M. P., and S. E. Sharapov, 2006, Nucl. Fusion 46,S942.





Gryaznevich, M. P., et al., 2008, Nucl. Fusion 48, 084003.





Guimarães-Filho, Z. O., et al., 2012, Nucl. Fusion 52, 094009.





Günter, S., et al., 2007, Nucl. Fusion 47, 920.





Guo, Z., L. Chen, and F. Zonca, 2009, Phys. Rev. Lett. 103, 055002.





Guzdar, P. N., R. G. Kleva, and L. Chen, 2001, Phys. Plasmas 8, 459.





Guzdar, P. N., R. G. Kleva, A. Das, and P. K. Kaw, 2001, Phys. Rev.Lett. 87, 015001.





Hahm, T. S., 1988, Phys. Fluids 31, 2670.





Hahm, T. S., and L. Chen, 1995, Phys. Rev. Lett. 74, 266.





Hahm, T. S., P. H. Diamond, Z. Lin, K. Itoh, and S.-I. Itoh, 2004,Plasma Phys. Controlled Fusion 46, A323.





Hahm, T. S., W. W. Lee, and A. J. Brizard, 1988, Phys. Fluids 31,1940.





Hasegawa, A., 1976, J. Geophys. Res. 81, 5083.





Hasegawa, A., C. G. Maclennan, and Y. Kodama, 1979, Phys. Fluids22, 2122.





Hasegawa, A., and K. Mima, 1978, J. Geophys. Res. 83, 1117.





Hasegawa, A., and T. Sato, 1989, Space Plasma Physics—StationaryProcesses, Vol. 1 (Springer, New York).





Hasegawa, H., and L. Chen, 1974, Phys. Rev. Lett. 32, 454.





Hasegawa, H., and L. Chen, 1975, Phys. Rev. Lett. 35, 370.





Hasegawa, H., and L. Chen, 1976, Phys. Fluids 19, 1924.





Hastie, R. J., T. C. Hender, B. A. Carreras, L. A. Charlton, and J. A.Holmes, 1987, Phys. Fluids 30, 1756.





Hauff, T., M. J. Pueschel, T. Dannert, and F. Jenko, 2009, Phys. Rev.Lett. 102, 075004.





Hazeltine, R. D., D. A. Hitchcock, and S. M. Mahajan, 1981, Phys.Fluids 24, 180.





Heeter, R. F., A. F. Fasoli, and S. E. Sharapov, 2000, Phys. Rev. Lett.85, 3177.





Heidbrink, W. W., 1995, Plasma Phys. Controlled Fusion 37, 937.





Heidbrink, W. W., 2002, Phys. Plasmas 9, 2113.





Heidbrink, W. W., 2008, Phys. Plasmas 15, 055501.





Heidbrink, W. W., K. H. Burrell, Y. Luo, N. A. Pablant, and E.Ruskov, 2004, Plasma Phys. Controlled Fusion 46, 1855.





Heidbrink, W. W., H. H. Duong, J. Manson, E. Wilfrid, C. Oberman,and E. J. Strait, 1993, Phys. Fluids B 5, 2176.





Heidbrink, W. W., E. D. Fredrickson, T. K. Mau, C. C. Petty, R. I.Pinsker, M. Porkolab, and B. W. Rice, 1999, Nucl. Fusion 39, 1369.





Heidbrink, W. W., M. Murakami, J. M. Park, C. C. Petty, M. A. VanZeeland, J. H. Yu, and G. R. McKee, 2009, Plasma Phys. Con-trolled Fusion 51, 125001.





Heidbrink, W. W., J. M. Park, M. Murakami, C. C. Petty, C.Holcomb, and M. A. Van Zeeland, 2009, Phys. Rev. Lett. 103,175001.





Heidbrink, W. W., and G. J. Sadler, 1994, Nucl. Fusion 34, 535.





Heidbrink, W. W., E. J. Strait, M. S. Chu, and A. D. Turnbull, 1993,Phys. Rev. Lett. 71, 855.





Heidbrink, W. W., E. J. Strait, E. Doyle, and R. Snider, 1991, Nucl.Fusion 31, 1635.





Heidbrink, W. W., et al., 2008, Nucl. Fusion 48, 084001.





Heidbrink, W. W., et al., 2011, Plasma Phys. Controlled Fusion 53,085028.





Hinton, F. L., and R. D. Hazeltine, 1976, Rev. Mod. Phys. 48, 239.





Hsu, C., and D. Sigmar, 1992, Phys. Fluids B 4, 1492.





Hu, B., and R. Betti, 2004, Phys. Rev. Lett. 93, 105002.





Iomin, A., 2010, Phys. Rev. E 81, 017601.





Ionson, J. A., 1982, Astrophys. J. 254, 318.





ITER Physics Expert Group on Energetic Particles, Heating andCurrent Drive and ITER Physics Basis Editors, 1999, Nucl. Fusion39, 2471.





Jaun, A., A. Fasoli, and W. W. Heidbrink, 1998, Phys. Plasmas 5,2952.





Jaun, A., A. Fasoli, J. Vaclavik, and L. Villard, 2000, Nucl. Fusion40, 1343.





Kaku, M., 1993, Quantum Field Theory: A Modern Introduction(Oxford University Press, Inc., New York).





Kaw, P. K., and J. M. Dawson, 1969, Phys. Fluids 12, 2586.





Khain, P., and L. Friedland, 2007, Phys. Plasmas 14, 082110.





Kieras, C. E., and J. A. Tataronis, 1982, J. Plasma Phys. 28, 395.





Kimura, H., et al., 1998, Nucl. Fusion 38, 1303.





Kittel, C., 1971, Introduction to Solid State Physics, 4th ed. (Wiley,New York).





Kolesnichenko, Ya. I., 1980, Nucl. Fusion 20, 727.





Kolesnichenko, Ya. I., V. V. Lutsenko, A. Weller, A. Werner, H.Wobig, Yu. V. Yakovenko, J. Geiger, and S. Zegenhagen, 2011,Plasma Phys. Controlled Fusion 53, 024007.





Kolesnichenko, Ya. I., V. V. Lutsenko, and R. B. White, 2010, Nucl.Fusion 50, 084017.





Kolesnichenko, Ya. I., and V. N. Oraevskij, 1967, At. Energ. 23, 289.





Kolesnichenko, Ya. I., Yu. V. Yakovenko, and V. V. Lutsenko, 2010,Phys. Rev. Lett. 104, 075001.





Kolesnichenko, Ya. I., Yu. V. Yakovenko, V. V. Lutsenko, R. B.White, and A. Weller, 2010, Nucl. Fusion 50, 084017.





Kolesnichenko, Ya. I., Yu. V. Yakovenko, A. Weller, A. Werner, J.Geiger, V. V. Lutsenko, and S. Zegenhagen, 2005, Phys. Rev. Lett.94, 165004.





Kotschenreuther, M., 1986, Phys. Fluids 29, 2898.





Kramer, G. J., C. Z. Cheng, G. Y. Fu, Y. Kusama, R. Nazikian, T.Ozeki, and K. Tobita, 1999, Phys. Rev. Lett. 83, 2961.





Kramer, G. J., and G. Y. Fu, 2006, Plasma Phys. Controlled Fusion48, 1285.





Kramer, G. J., G. Y. Fu, R. Nazikian, R. V. Budny, C. Z. Cheng, N. N.Gorelenkov, S. D. Pinches, S. E. Sharapov, K. Zastrow, and JET-EFDA Contributors, 2008, Plasma Phys. Controlled Fusion 50,082001.





Kramer, G. J., S. E. Sharapov, R. Nazikian, N. N. Gorelenkov, andR. V. Budny, 2004, Phys. Rev. Lett. 92, 015001.





Kramer, J. G., G. Y. Fu, R. Nazikian, M. A. Van Zeeland, R. K.Fisher, W. W. Heidbrink, L. Chen, and D. C. Pace, 2011, Bull. Am.Phys. Soc. 56, 98 [http://meetings.aps.org/Meeting/DPP11/Session/GO4.12].





Krivolapov, Y., S. Fishman, and A. Soffer, 2010, New J. Phys. 12,063035.





Kruskal, M., 1962, J. Math. Phys. (N.Y.) 3, 806.





Kruskal, M. D., and C. R. Oberman, 1958, Phys. Fluids 1, 275.





Kulsrud, R. M., 1978, in Important Advances in Twentieth CenturyAstronomy, anniversary volume for Bengt Stromgren (CopenhagenUniversity Observatory, Copenhagen), pp. 317–325.





Kulsrud, R. M., 1983, in Basic Plasma Physics, Vol. I, edited byA. A. Galeev and R. N. Sudan (North-Holland, Amsterdam),pp. 115–146.





Lang, J., and G. Y. Fu, 2011, Phys. Plasmas 18, 055902.





Lang, J. Y., G. Y. Fu, and Y. Chen, 2010, Phys. Plasmas 17, 042309.





Lashmore-Davies, C. N., and R. O. Dendy, 1989, Phys. Fluids B 1,1565.





Lauber, Ph., 2013, Phys. Rep. 533, 33.





Lauber, Ph., 2015, Plasma Phys. Controlled Fusion 57, 054011.





Lauber, Ph., M. Brüdgam, D. Curran, V. Igochine, K. Sassenberg, S.Günter, M. Maraschek, M. García-Muñoz, N. Hicks, and theASDEX Upgrade Team, 2009, Plasma Phys. Controlled Fusion51, 124009.





Lauber, Ph., I. G. J. Classen, D. Curran, V. Igochine, B. Geiger, S. daGraça, M. García-Muñoz, M. Maraschek, P. J. McCarthy, and theASDEX Upgrade Team, 2012, Nucl. Fusion 52, 094007.





Lee, Y. C., and J. W. Van Dam, 1977, in Finite Beta TheoryWorkshop, Varenna, 1977, Vol. CONF-7709167 (U.S. Departmentof Energy, Washington, DC), p. 93.





Lesur, M., and P. H. Diamond, 2013, Phys. Rev. E 87, 031101.





Lesur, M., and Y. Idomura, 2012, Nucl. Fusion 52, 094004.





Lesur, M., Y. Idomura, and X. Garbet, 2009, Phys. Plasmas 16,092305.





Lesur, M., Y. Idomura, K. Shinohara, X. Garbet, and the JT-60 Team,2010, Phys. Plasmas 17, 122311.





Levin, M. B., M. G. Lyubarskii, I. N. Onishchenko, V. D. Shapiro,and V. I. Shevchenko, 1972, Zh. Eksp. Teor. Fiz. 62, 1725 [Sov.Phys. JETP 35, 898 (1972)] [http://jetp.ac.ru/cgi‑bin/dn/e_035_05_0898.pdf].





Li, Y. M., S. M. Mahajan, and D. W. Ross, 1987, Phys. Fluids 30,1466.





Lichtenberg, A. J., and M. A. Lieberman, 1983, Regular andStochastic Motion (Springer, Verlag).





Lichtenberg, A. J., and M. A. Lieberman, 2010, Regular and ChaoticDynamics, 2nd ed. (Springer, Verlag).





Lifshitz, E. M., and L. P. Pitaevsky, 1980, Statistical Physics. Pt. 2.Theory of Condensed Matter (Pergamon Press, Oxford, UK).





Liljeström, M., and J. Weiland, 1992, Phys. Fluids B 4, 630.





Lilley, M. K., and B. N. Breizman, 2012, Nucl. Fusion 52, 094002.





Lilley, M. K., B. N. Breizman, and S. E. Sharapov, 2009, Phys. Rev.Lett. 102, 195003.





Lilley, M. K., B. N. Breizman, and S. E. Sharapov, 2010, Phys.Plasmas 17, 092305.





Lilley, M. K., and R. M. Nyqvist, 2014, Phys. Rev. Lett. 112, 155002.





Lin, A. T., J. M. Dawson, and H. Okuda, 1978, Phys. Rev. Lett. 41,753.





Lin, Z., L. Chen, and F. Zonca, 2005, Phys. Plasmas 12, 056125.





Lin, Z., S. Ethier, T. S. Hahm, and W. Tang, 2002, Phys. Rev. Lett.88, 195004.





Lin, Z., and T. S. Hahm, 2004, Phys. Plasmas 11, 1099.





Lin, Z., I. Holod, L. Chen, P. H. Diamond, T. S. Hahm, and S. Ethier,2007, Phys. Rev. Lett. 99, 265003.





Littlejohn, R. G., 1982, J. Math. Phys. (N.Y.) 23, 742.





Liu, Y. Q., A. Bondeson, Y. Gribov, and A. Polevoi, 2004, Nucl.Fusion 44, 232.





Lu, Z. X., F. Zonca, and A. Cardinali, 2012, Phys. Plasmas 19,042104.





Lynden-Bell, D., 1967, Mon. Not. R. Astron. Soc. 136, 101.





Mahajan, S. M., 1995, Phys. Scr. T60, 160.





Mahajan, S. M., W. Ross, and G. L. Chen, 1983, Phys. Fluids 26,2195.





Manfredi, G., and R. O. Dendy, 1996, Phys. Rev. Lett. 76, 4360.





Marchenko, V. S., and S. N. Reznik, 2009, Nucl. Fusion 49, 022002.





Mazitov, R. K., 1965, Zh. Prikl. Mekh. Tekh. Fiz. 1, 27 [J. Appl.Mech. Tech. Phys. 1, 22 (1965)].





McClements, K. G., M. P. Gryaznevich, S. E. Sharapov, R. J. Akers,L. C. Appel, G. F. Counsell, C. M. Roach, and R. Majeski, 1999,Plasma Phys. Controlled Fusion 41, 661.





McGuire, K., et al., 1983, Phys. Rev. Lett. 50, 891.





Meerson, B., and L. Friedland, 1990, Phys. Rev. A 41, 5233.





Mett, R. R., and S. M. Mahajan, 1992a, Phys. Fluids B 4, 2885.





Mett, R. R., and S. M. Mahajan, 1992b, in Theory of Fusion Plasmas,edited by J. Vaclavik, F. Troyon, and E. Sindoni (EditriceCompositori, Società Italiana di Fisica, Bologna), p. 243.





Metzler, R., and J. Klafter, 2000, Phys. Rep. 339, 1.





Metzler, R., and J. Klafter, 2004, J. Phys. A 37, R161.





Mikhailovskii, A. B., 1975, Zh. Eksp. Teor. Fiz. 68, 1772 [Sov. Phys.JETP 41, 890 (1975)] [http://www.jetp.ac.ru/cgi‑bin/e/index/e/41/5/p890?a=list].





Mikhailovskii, A. B., E. A. Kovalishen, M. S. Shirokov, A. I.Smolyakov, V. S. Tsypin, and R. M. Galvao, 2007, Plasma Phys.Rep. 33, 117.





Mikhailovskii, A. B., and L. I. Rudakov, 1963, Sov. Phys. JETP 17,621 [http://www.jetp.ac.ru/cgi‑bin/e/index/e/17/3/p621?a=list].





Mikhailovskii, A. B., and S. E. Sharapov, 1999a, Plasma Phys. Rep.25, 803 [http://adsabs.harvard.edu/abs/1999PlPhR..25..803M].





Mikhailovskii, A. B., and S. E. Sharapov, 1999b, Plasma Phys. Rep.25, 838 [http://adsabs.harvard.edu/abs/1999PlPhR..25..838M].





Mikhailovskii, A. B., M. S. Shirokov, S. V. Konovalov, and V. S.Tsypin, 2004, Dokl. Phys. 49, 505.





Mikhailowskii, A. B., 1973, Nucl. Fusion 13, 259.





Milovanov, A. V., and A. Iomin, 2012, Europhys. Lett. 100, 10006.





Milovanov, A. V., and J. J. Rasmussen, 2005, Phys. Lett. A 337, 75.





Montgomery, D., 1963, Phys. Fluids 6, 1109.





Mynick, H. E., and A. N. Kaufman, 1978, Phys. Fluids 21, 653.





Mynick, H. E., and N. Pomphrey, 1994, Nucl. Fusion 34, 1277.





Nabais, F., D. Borba, M. García-Muñoz, T. Johnson, V. G. Kiptily, M.Reich, M. F. F. Nave, S. D. Pinches, S. E. Sharapov, and JET-EFDAcontributors, 2010, Nucl. Fusion 50, 115006.





Nabais, F., D. Borba, M. Mantsinen, M. F. F. Nave, S. E. Sharapov,and Joint European Torus-European Fusion Development Agree-ment JET-EFDA Contributors, 2005, Phys. Plasmas 12, 102509.





Nazikian, R., et al., 2006, Phys. Rev. Lett. 96, 105006.





Nguyen, C., X. Garbet, V. Grandgirard, J. Decker, Z. Guimarães-Filho, M. Lesur, H. Lütjens, A. Merle, and R. Sabot, 2010, PlasmaPhys. Controlled Fusion 52, 124034.





Nguyen, C., H. Lütjens, X. Garbet, V. Grandgirard, and M. Lesur,2010, Phys. Rev. Lett. 105, 205002.





Nishikawa, K., 1968, J. Phys. Soc. Jpn. 24, 916.





Northrop, T. G., 1963, Adiabatic Motion of Charged Particles(Wiley, New York).





Ödblom, A., B. N. Breizman, S. E. Sharapov, T. C. Hender, and V. P.Pastukhov, 2002, Phys. Plasmas 9, 155.





Okabayashi, M., et al., 2011, Phys. Plasmas 18, 056112.





Okuda, H., and J. M. Dawson, 1973, Phys. Fluids 16, 408.





O’Neil, T. M., 1965, Phys. Fluids 8, 2255.





O’Neil, T. M., and J. H. Malmberg, 1968, Phys. Fluids 11, 1754.





O’Neil, T. M., and J. H. Winfrey, 1972, Phys. Fluids 15, 1514.





O’Neil, T. M., J. H. Winfrey, and J. H. Malmberg, 1971, Phys. Fluids14, 1204.





Onishchenko, I. N., A. R. Linetskii, N. G. Matsiborko, V. D. Shapiro,and V. I. Shevchenko, 1970a, Zh. Eksp. Teor. Fiz. Pis’ma Red. 12,407.





Onishchenko, I. N., A. R. Linetskii, N. G. Matsiborko, V. D. Shapiro,and V. I. Shevchenko, 1970b, JETP Lett. 12, 281.





Onishchenko, O. G., O. A. Pokhotelov, R. Z. Sagdeev, L. Stenflo, R.A. Treumann, and M. A. Balikhin, 2004, J. Geophys. Res. 109,A03306.





Ono, M., et al., 2000, Nucl. Fusion 40, 557.





Oyama, N., and the JT-60 Team, 2009, Nucl. Fusion 49, 104007.





Pace, D. C., R. K. Fisher, M. García-Muñoz, W. W. Heidbrink, andM. A. Van Zeeland, 2011, Plasma Phys. Controlled Fusion 53,062001.





Pace, D. C., et al., 2013, Phys. Plasmas 20, 056108.





Park, W., E. V. Belova, G. Y. Fu, X. Z. Tang, H. R. Strauss, and L. E.Sugiyama, 1999, Phys. Plasmas 6, 1796.





Park, W., et al., 1992, Phys. Fluids B 4, 2033.





Parker, J. B., and R. B. White, 2010, Bull. Am. Phys. Soc. 55,BP9.117 [http://meetings.aps.org/Meeting/DPP10/Session/BP9.117].





Pegoraro, F., and T. J. Schep, 1978, in Plasma Physics and Con-trolled Nuclear Fusion Research, Vol. 1 (IAEA, Vienna), p. 507.





Perez von Thun, C., et al., 2011, Nucl. Fusion 51, 053003.





Perez von Thun, C., et al., 2012, Nucl. Fusion 52, 094010.





Pfirsch, D., and H. Tasso, 1971, Nucl. Fusion 11, 259.





Pikovsky, A. S., and D. L. Shepelyansky, 2008, Phys. Rev. Lett. 100,094101.





Pinches, S. D., H. L. Berk, M. P. Gryaznevich, S. E. Sharapov, andJET-EFDA Contributors, 2004, Plasma Phys. Controlled Fusion 46,S47.





Pinches, S. D., I. T. Chapman, Ph. W. Lauber, H. J. C. Oliver, S. E.Sharapov, K. Shinohara, and K. Tani, 2015, Phys. Plasmas 22,021807.





Pinches, S. D., V. G. Kiptily, S. E. Sharapov, D. S. Darrow, L. G.Eriksson, H. U. Fahrbach, M. García-Muñoz, M. Reich, E. Strum-berger, A. Werner, ASDEX Upgrade Team, and JET-EFDAContributors, 2006, Nucl. Fusion 46, S904.





Pinches, S. D., et al., 2004, Plasma Phys. Controlled Fusion 46,B187.





Pitaevskii, L. P., 1961, Sov. Phys. JETP 13, 451 [http://www.jetp.ac.ru/cgi‑bin/e/index/e/13/2/p451?a=list].





Podestà, M., 2012 (private communication).





Podestà, M., R. E. Bell, N. A. Crocker, E. D. Fredrickson, N. N.Gorelenkov, W. W. Heidbrink, S. Kubota, B. P. LeBlanc, and H.Yuh, 2011, Nucl. Fusion 51, 063035.





Podestà, M., et al., 2009, Phys. Plasmas 16, 056104.





Podestà, M., et al., 2012, Nucl. Fusion 52, 094001.





Pogutse, O. P., and E. I. Yurchenko, 1978, Nucl. Fusion 18, 1629.





Pokhotelov, O. A., O. G. Onishchenko, R. Z. Sagdeev, M. A. Bali-khin, and L. Stenflo, 2004, J. Geophys. Res. 109, A03305.





Porcelli, F., and M. N. Rosenbluth, 1998, Plasma Phys. ControlledFusion 40, 481.





Qin, H., and W. M. Tang, 2004, Phys. Plasmas 11, 1052.





Qin, H., W. M. Tang, and W. W. Lee, 2000, Phys. Plasmas 7, 4433.





Qin, H., W. M. Tang, W. W. Lee, and G. Rewoldt, 1999, Phys.Plasmas 6, 1575.





Qin, H., W. M. Tang, and G. Rewoldt, 1998, Phys. Plasmas 5, 1035.





Qin, H., W. M. Tang, and G. Rewoldt, 1999, Phys. Plasmas 6, 2544.





Qiu, Z., F. Zonca, and L. Chen, 2012, Phys. Plasmas 19, 082507.





Rebut, P. H., R. J. Bickerton, and B. E. Kenn, 1985, Nucl. Fusion 25,1011.





Rewoldt, G., and W. M. Tang, 1984, Nucl. Fusion 24, 1573.





Rosenbluth, M. N., 1982, Phys. Scr. T2A, 104.





Rosenbluth, M. N., and F. L. Hinton, 1998, Phys. Rev. Lett. 80, 724.





Rosenbluth, M. N., and N. Rostoker, 1959, Phys. Fluids 2, 23.





Rosenbluth, M. N., and P. H. Rutherford, 1975, Phys. Rev. Lett. 34,1428.





Ross, W., G. L. Chen, and S. M. Mahajan, 1982, Phys. Fluids 25,652.





Rutherford, P. H., and E. A. Frieman, 1968, Phys. Fluids 11, 569.





Sagdeev, R. Z., and A. A. Galeev, 1969, Nonlinear Plasma Theory(W. A. Benjamin Inc., New York).





Sagdeev, R. Z., V. D. Shapiro, and V. I. Shevchenko, 1978a, Zh.Eksp. Teor. Fiz. Pis’ma Red. 27, 361 [Sov. Phys. JETP 27, 340(1978)].





Schneller, M., Ph. Lauber, and S. Briguglio, 2016, Plasma Phys.Controlled Fusion 58, 014019.





Schneller, M., Ph. Lauber, R. Bilato, M. García-Muñoz, M.Brüdgam, S. Günter, and the ASDEX Upgrade Team, 2013, Nucl.Fusion 53, 123003.





Scott, B. D., 1997, Plasma Phys. Controlled Fusion 39, 1635.





Sedláček, Z., 1971, J. Plasma Phys. 5, 239.





Shapiro, V. D., 1963, Zh. Eksp. Teor. Fiz. 44, 613 [Sov. Phys. JETP17, 416 (1963)] [http://www.jetp.ac.ru/cgi‑bin/r/index/e/17/2/p416?a=list].





Shapiro, V. D., and V. I. Shevchenko, 1971, Zh. Eksp. Teor. Fiz. 60,1023 [Sov. Phys. JETP 33, 555 (1971)] [http://www.jetp.ac.ru/cgi‑bin/r/index/e/33/3/p555?a=list].





Sharapov, S. E., D. Borba, A. Fasoli, W. Kerner, L.-G. Eriksson, R. F.Heeter, G. T. A. Huysmans, and M. J. Mantsinen, 1999, Nucl.Fusion 39, 373.





Sharapov, S. E., A. B. Mikhailovskii, and G. T. A. Huysmans, 2004,Phys. Plasmas 11, 2286.





Sharapov, S. E., D. Testa, B. Alper, D. N. Borba, A. Fasoli, N. C.Hawkes, R. F. Heeter, M. Mantsinen, M. G. Von Hellermann,and contributors to the EFDA-JET work-programme, 2001, Phys.Lett. A 289, 127.





Sharapov, S. E., et al., 2013, Nucl. Fusion 53, 104022.





Shepelyansky, D. L., 1993, Phys. Rev. Lett. 70, 1787.





Shinohara, K., et al., 2001, Nucl. Fusion 41, 603.





Shinohara, K., et al., 2004, Plasma Phys. Controlled Fusion 46, S31.





Shukla, P. K., M. Y. Yu, H. U. Rahman, and K. H. Spatschek, 1984,Phys. Rep. 105, 227.





Sigmar, D. J., C. T. Hsu, R. B. White, and C. Z. Cheng, 1992, Phys.Fluids B 4, 1506.





Smolyakov, A. I., X. Garbet, and M. Ottaviani, 2007, Phys. Rev. Lett.99, 055002.





Spong, D. A., B. A. Carreras, and C. L. Hedrick, 1994, Phys. Plasmas1, 1503.





Spong, D. A., D. J. Sigmar, W. A. Cooper, D. E. Hastings, and K. T.Tsang, 1985, Phys. Fluids 28, 2494.





Stix, T. H., 1972, Plasma Phys. 14, 367.





Stix, T. H., 1992, Waves in Plasmas (AIP, New York).





Strait, E. J., W. W. Heidbrink, A. D. Turnbull, M. S. Chu, and H. H.Duong, 1993, Nucl. Fusion 33, 1849.





Stutman, D., L. Delgado-Aparicio, N. Gorelenkov, M. Finkenthal, E.Fredrickson, S. Kaye, E. Mazzucato, and K. Tritz, 2009, Phys. Rev.Lett. 102, 115002.





Suzuki, T., et al., 2008, Nucl. Fusion 48, 045002.





Takechi, M., et al., 1999, Phys. Rev. Lett. 83, 312.





Takechi, M., et al., 2002, in Proceedings of the 19th InternationalConference on Fusion Energy 2002 (International Atomic EnergyAgency, Vienna), CD-ROM file EX/W-6, http://www.iaea.org/programmes/ripc/physics/fec2002/html/fec2002.htm.





Tamabechi, K., J. R. Gilleland, Y. A. Sokolov, R. Toschi, and ITERTeam, 1991, Nucl. Fusion 31, 1135.





Tang, J. T., and N. C. Luhmann, Jr., 1976, Phys. Fluids 19, 1935.





Tang, W. M., J. W. Connor, and R. J. Hastie, 1980, Nucl. Fusion 20,1439.





Tataronis, J., 1975, J. Plasma Phys. 13, 87.





Taylor, J. B., 1967, Phys. Fluids 10, 1357.





Taylor, J. B., and R. J. Hastie, 1965, Phys. Fluids 8, 323.





Taylor, J. B., and R. J. Hastie, 1968, Plasma Phys. 10, 479.





Taylor, J. B., and B. McNamara, 1971, Phys. Fluids 14, 1492.





Tennyson, J. L., J. D. Meiss, and P. J. Morrison, 1994, Physica(Amsterdam) 71D, 1.





Tetreault, D. J., 1983, Phys. Fluids 26, 3247.





Todo, Y., H. L. Berk, and B. N. Breizman, 2003, Phys. Plasmas 10, 2888.





Todo, Y., H. L. Berk, and B. N. Breizman, 2010, Nucl. Fusion 50,084016.





Todo, Y., H. L. Berk, and B. N. Breizman, 2012a, Nucl. Fusion 52,033003.





Todo, Y., H. L. Berk, and B. N. Breizman, 2012b, Nucl. Fusion 52,094018.





Todo, Y., and T. Sato, 1998, Phys. Plasmas 5, 1321.





Todo, Y., T. Sato, K. Watanabe, T. H. Watanabe, and R. Horiuchi,1995, Phys. Plasmas 2, 2711.





Todo, Y., T.-H. Watanabe, H.-B. Park, and T. Sato, 2001, Nucl.Fusion 41, 1153.





Toi, K., K. Ogawa, M. Isobe, M. Osakabe, D. A. Spong, and Y. Todo,2011, Plasma Phys. Controlled Fusion 53, 024008.





Tsai, S., and L. Chen, 1993, Phys. Fluids B 5, 3284.





Tsai, S. T., J. W. Van Dam, and L. Chen, 1984, Plasma Phys.Controlled Fusion 26, 907.





Tsang, K. T., D. J. Sigmar, and J. C. Whitson, 1981, Phys. Fluids 24,1508.





Tuccillo, A. A., et al., 2011, Nucl. Fusion 51, 094015.





Turnbull, A. D., E. J. Strait, W. W. Heidbrink, M. S. Chu, J. M.Greene, L. L. Lao, T. S. Taylor, and S. J. Thompson, 1993, Phys.Fluids B 5, 2546.





Van Dam, J. W., and M. N. Rosenbluth, 1998, Bull. Am. Phys. Soc.43, 1753 [http://flux.aps.org/meetings/YR98/BAPSDPP98/abs/S3100034.html].





Van Dam, J. W., M. N. Rosenbluth, and Y. C. Lee, 1982, Phys. Fluids25, 1349.





Vann, R. G. L., H. L. Berk, and A. R. Soto-Chavez, 2007, Phys. Rev.Lett. 99, 025003.





Vann, R. G. L., R. O. Dendy, and M. P. Gryaznevich, 2005, Phys.Plasmas 12, 032501.





Vann, R. G. L., R. O. Dendy, G. Rowlands, T. D. Arber, and N.d’Ambrumenil, 2003, Phys. Plasmas 10, 623.





van Saarloos, W., and P. C. Hohenberg, 1992, Physica (Amsterdam)56D, 303.





Van Zeeland, M. A., G. J. Kramer, M. E. Austin, R. L. Boivin, W. W.Heidbrink, M. A. Makowski, G. R. McKee, R. Nazikian, W. M.Solomon, and G. Wang, 2006, Phys. Rev. Lett. 97, 135001.





Vedenov, A. A., E. P. Velikhov, and R. Z. Sagdeev, 1961, Nucl.Fusion 1, 82.





Vlad, G., S. Briguglio, G. Fogaccia, and F. Zonca, 2004, PlasmaPhys. Controlled Fusion 46, 1051.





Vlad, G., S. Briguglio, G. Fogaccia, F. Zonca, C. Di Troia, V. Fusco,and X. Wang, 2012, in Proceedings of the 24th InternationalConference on Fusion Energy (International Atomic EnergyAgency, Vienna), http://www‑naweb.iaea.org/napc/physics/FEC/FEC2012/papers/77_THP603.pdf.





Vlad, G., S. Briguglio, G. Fogaccia, F. Zonca, C. Di Troia, W. W.Heidbrink, M. A. Van Zeeland, A. Bierwage, and X. Wang, 2009,Nucl. Fusion 49, 075024.





Vlad, G., S. Briguglio, G. Fogaccia, F. Zonca, V. Fusco, and X.Wang, 2013, Nucl. Fusion 53, 083008.





Vlad, G., S. Briguglio, G. Fogaccia, F. Zonca, and M. Schneider,2006, Nucl. Fusion 46, 1.





Vlad, G., S. Briguglio, C. Kar, F. Zonca, and F. Romanelli, 1992, inTheory of Fusion Plasmas, edited by E. Sindoni and J. Vaclavik(Editrice Compositori Società Italiana di Fisica, Bologna), p. 361.





Vlad, G., C. Kar, F. Zonca, and F. Romanelli, 1995, Phys. Plasmas 2, 418.





Vlad, G., F. Zonca, and S. Briguglio, 1999, Riv. Nuovo Cimento22, 1.





Vlad, M., and F. Spineanu, 2005, Plasma Phys. Controlled Fusion 47,281.





Walen, C., 1944, Ark. Mat. Astron. Fys. ´ 30A, 1.





Waltz, R. E., and E. M. Bass, 2014, Nucl. Fusion 54, 104006.





Wang, Ge, 2013, Ph.D. thesis (University of Texas, Austin, TX).





Wang, Ge, and H. L. Berk, 2012, Nucl. Fusion 52, 094003.





Wang, W.-M., and Z. Zhang, 2009, J. Stat. Phys. 134, 953.





Wang, X., S. Briguglio, L. Chen, C. Di Troia, G. Fogaccia, G. Vlad,and F. Zonca, 2011, Phys. Plasmas 18, 052504.





Wang, X., S. Briguglio, L. Chen, C. Di Troia, G. Fogaccia, G. Vlad,and F. Zonca, 2012, Phys. Rev. E 86, 045401(R).





Wang, X., F. Zonca, and L. Chen, 2010, Plasma Phys. ControlledFusion 52, 115005.





Watanabe, T., X. J. Wang, J. B. Murphy, J. Rose, Y. Shen, T. Tsang,L. Giannessi, P. Musumeci, and S. Reiche, 2007, Phys. Rev. Lett.98, 034802.





Weiland, J., and L. Chen, 1985, Phys. Fluids 28, 1359.





Weiland, J., M. Lisak, and H. Wilhelmsson, 1987, Phys. Scr. T16, 53.





Weitzner, H., and G. M. Zaslavsky, 2003, Commun. Nonlinear Sci.Numer. Simul. 8, 273.





White, R., L. Chen, and F. Zonca, 2005, Phys. Plasmas 12, 057304.





White, R., and H. Mynick, 1989, Phys. Fluids B 1, 980.





White, R. B., 1989, Theory of Tokamak Plasmas (North-Holland,Amsterdam).





White, R. B., 2000 (private communication).





White, R. B., 2010 (private communication).





White, R. B., 2012, Commun. Nonlinear Sci. Numer. Simul. 17,2200.





White, R. B., L. Chen, F. Romanelli, and R. Hay, 1985, Phys. Fluids28, 278.





White, R. B., R. J. Goldston, K. McGuire, A. H. Boozer, D. A.Monticello, and W. Park, 1983, Phys. Fluids 26, 2958.





White, R. B., N. Gorelenkov, W. W. Heidbrink, and M. A.Van Zeeland, 2010a, Phys. Plasmas 17, 056107.





White, R. B., N. Gorelenkov, W. W. Heidbrink, and M. A.Van Zeeland, 2010b, Plasma Phys. Controlled Fusion 52, 045012.





White, R. B., F. Romanelli, and M. N. Bussac, 1990, Phys. Fluids B2, 745.





White, R. B., P. H. Rutherford, P. Colestock, and M. N. Bussac, 1988,Phys. Rev. Lett. 60, 2038.





White, R. B., et al., 1995, Nucl. Fusion 35, 1707.





Winsor, N., J. L. Johnson, and J. M. Dawson, 1968, Phys. Fluids 11,2448.





Wong, H. V., and H. L. Berk, 1998, Phys. Plasmas 5, 2781.





Wong, K. L., W. W. Heidbrink, E. Ruskov, C. C. Petty, C. M.Greenfield, R. Nazikian, and R. Budny, 2005, Nucl. Fusion 45, 30.





Wong, K. L., et al., 1991, Phys. Rev. Lett. 66, 1874.





Wong, K.-L., 1999, Plasma Phys. Controlled Fusion 41, R1.





Wong, K.-L., et al., 2000, Phys. Rev. Lett. 85, 996.





Wu, D., 2012, Kinetic Alfven Wave: Theory, Experiment and ´Application (Scientific Press, Beijing).





Wu, Y., C. Z. Cheng, and R. B. White, 1994, Phys. Plasmas 1, 3369.





Wu, Y., R. B. White, Y. Chen, and M. N. Rosenbluth, 1995, Phys.Plasmas 2, 4555.





Xiao, Y., and Z. Lin, 2011, Phys. Plasmas 18, 110703.





Yi, L., et al., 2012, Nucl. Fusion 52, 074008.





Zakharov, V. E., 1968, J. Appl. Mech. Tech. Phys. 9, 190.





Zakharov, V. E., and V. I. Karpman, 1962, Zh. Eksp. Teor. Fiz. 43,490 [Sov. Phys. JETP 16, 351 (1963)].





Zelenyi, L. M., and A. V. Milovanov, 2004, Phys. Usp. 47, 749.





Zhang, H. S., Z. Lin, and I. Holod, 2012, Phys. Rev. Lett. 109,025001.





Zhang, W., V. Decyk, I. Holod, Y. Xiao, Z. Lin, and L. Chen, 2010,Phys. Plasmas 17, 055902.





Zhang, W., Z. Lin, and L. Chen, 2008, Phys. Rev. Lett. 101, 095001.





Zhao, J. S., D. J. Wu, J. Y. Lu, L. Yang, and M. Y. Yu, 2011, New J.Phys. 13, 063043.





Zheng, L.-J., and L. Chen, 1998a, Phys. Plasmas 5, 444.





Zheng, L.-J., and L. Chen, 1998b, Phys. Plasmas 5, 1056.





Zheng, L.-J., M. Kotschenreuther, and M. S. Chu, 2005, Phys. Rev.Lett. 95, 255003.





Zimmermann, O., H. R. Koslowski, A. Krämer-Flecken, Y. Liang, R.Wolf, and TEC-team, 2005, in Proceedings of the 32nd EPSConference on Plasma Physics, Tarragona, Spain, 27 June–1 July,(2005), ECA, Vol. 29C (EPS), CD-ROM file P4.059.





Zonca, F., 1993a, Plasma Phys. Controlled Fusion 35, B307.





Zonca, F., 1993b, Ph.D. thesis (Princeton University, Princeton, NJ).





Zonca, F., 2008, Int. J. Mod. Phys. A 23, 1165.





Zonca, F., A. Biancalani, I. Chavdarovski, L. Chen, C. Di Troia, andX. Wang, 2010, J. Phys. Conf. Ser. 260, 012022.





Zonca, F., S. Briguglio, L. Chen, S. Dettrick, G. Fogaccia, D. Testa,and G. Vlad, 2002, Phys. Plasmas 9, 4939.





Zonca, F., S. Briguglio, L. Chen, G. Fogaccia, T. S. Hahm, A. V.Milovanov, and G. Vlad, 2006, Plasma Phys. Controlled Fusion 48,B15.





Zonca, F., S. Briguglio, L. Chen, G. Fogaccia, and G. Vlad, 2000, inTheory of Fusion Plasmas, edited by J. W. Connor, O. Sauter, andE. Sindoni (SIF, Bologna), p. 17.





Zonca, F., S. Briguglio, L. Chen, G. Fogaccia, and G. Vlad, 2005,Nucl. Fusion 45, 477.





Zonca, F., S. Briguglio, L. Chen, G. Fogaccia, G. Vlad, and X. Wang,2013, in Proceedings of the 6th IAEA Technical Meeting on“Theory of Plasmas Instabilities” (IAEA, Vienna, Austria).





Zonca, F., and L. Chen, 1992, Phys. Rev. Lett. 68, 592.





Zonca, F., and L. Chen, 1993, Phys. Fluids B 5, 3668.





Zonca, F., and L. Chen, 1996, Phys. Plasmas 3, 323.





Zonca, F., and L. Chen, 2000, Phys. Plasmas 7, 4600.





Zonca, F., and L. Chen, 2006, Plasma Phys. Controlled Fusion 48,537.





Zonca, F., and L. Chen, 2007, in Proceedings of the 34th EPSConference on Plasma Physics, Warsaw, Poland, 2–6 July, (2007),ECA, Vol. 31F, CD–ROM file P4.071.





Zonca, F., and L. Chen, 2008, in Frontiers in Modern PlasmaPhysics, Vol. CP1061, edited by P. K. Shukla, B. Eliasson, and L.Stenflo (AIP, New York), p. 34.





Zonca, F., and L. Chen, 2014a, AIP Conf. Proc. 1580, 5.





Zonca, F., and L. Chen, 2014b, Phys. Plasmas 21, 072120.





Zonca, F., and L. Chen, 2014c, Phys. Plasmas 21, 072121.





Zonca, F., L. Chen, A. Botrugno, P. Buratti, A. Cardinali, R. Cesario,V. P. Ridolfini, and JET-EFDA contributors, 2009, Nucl. Fusion 49,085009.





Zonca, F., L. Chen, S. Briguglio, G. Fogaccia, A. V. Milovanov, Z.Qiu, G. Vlad, and X. Wang, 2015a, Plasma Phys. Controlled Fusion57, 014024.





Zonca, F., L. Chen, S. Briguglio, G. Fogaccia, G. Vlad, and X. Wang,2015b, New J. Phys. 17, 013052.





Zonca, F., L. Chen, J. Q. Dong, and R. A. Santoro, 1999, Phys.Plasmas 6, 1917.





Zonca, F., L. Chen, and R. A. Santoro, 1996, Plasma Phys.Controlled Fusion 38, 2011.





Zonca, F., L. Chen, R. A. Santoro, and J. Q. Dong, 1998, PlasmaPhys. Controlled Fusion 40, 2009.





Zonca, F., L. Chen, and R. B. White, 2004, in Theory of FusionPlasmas, edited by J. W. Connor, O. Sauter, and E. Sindoni(Editrice Compositori, Società Italiana di Fisica, Bologna, Italy),p. 3.





Zonca, F., F. Romanelli, G. Vlad, and C. Kar, 1995, Phys. Rev. Lett.74, 698.





Zonca, F., R. B. White, and L. Chen, 2004, Phys. Plasmas 11, 2488.





Zonca, F., et al., 2007a, Nucl. Fusion 47, 1588.





Zonca, F., et al., 2007b, arXiv:0707.2852v1.





Zweben, S. J., R. V. Budny, D. S. Darrow, S. S. Medley, R. Nazikian,B. C. Stratton, E. J. Synakowski, and G. Taylor for the TFTRGroup, 2000, Nucl. Fusion 40, 91.





Zweben, S. J., D. S. Darrow, E. D. Fredrickson, G. Taylor, S. vonGoeler, and R. B. White, 1999, Nucl. Fusion 39, 1097.

