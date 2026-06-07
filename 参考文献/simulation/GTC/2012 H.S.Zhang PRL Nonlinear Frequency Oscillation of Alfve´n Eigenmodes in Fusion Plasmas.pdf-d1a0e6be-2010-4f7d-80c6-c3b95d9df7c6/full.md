# Nonlinear Frequency Oscillation of Alfve´n Eigenmodes in Fusion Plasmas

H. S. Zhang (张桦森),1,2 Z. Lin (林志宏),2,\* and I. Holod2

1 Fusion Simulation Center, Peking University, Beijing 100871, China

2 Department of Physics and Astronomy, University of California, Irvine, California 92697, USA (Received 18 April 2012; published 10 July 2012)

A nonlinear oscillation of frequency and amplitude is found by massively parallel gyrokinetic simulations of Alfve´n eigenmodes excited by energetic particles in toroidal plasmas. The fast and repetitive frequency chirping is induced by the evolution of coherent structures in the phase space. The dynamics of the coherent structures is controlled by the competition between the phase-space island formation due to the nonlinear particle trapping and the island destruction due to the free streaming. The chirping dynamics provides a conceptual framework for understanding nonlinear wave-particle interactions underlying the transport process in collisionless plasmas.

DOI: 10.1103/PhysRevLett.109.025001

PACS numbers: 52.55.Pi, 52.35.Bj, 52.35.Mw, 52.65.Tt

Energetic particles produced by fusion reactions and auxiliary heating can excite various Alfve´n eigenmodes in fusion experiments such as ITER [1]. Associated nonlinear wave-particle interactions can generate significantly enhanced levels of energetic particle transport that would degrade overall plasma confinement and damage fusion devices. Increased energetic particle transport by Alfve´n eigenmodes has been correlated [2] with a fast frequency oscillation (chirping) with a submillisecond period that has been observed in many experiments [2–6]. In previous studies, an analytic model for the chirping [7,8] based on the one-dimensional (1D) nonlinear wave-particle interaction near marginal stability has been constructed, and a single burst of chirping has been observed in hybrid magnetohydrodynamic simulations with sources and sinks [9]. Here we report the first dynamic observation of fast and repetitive frequency chirping by massively parallel, firstprinciples kinetic simulations without sources and sinks in a realistic toroidal geometry. The chirping dynamics provides a conceptual framework for understanding the nonlinear wave-particle interaction underlying transport processes in collisionless plasmas. The interaction of energetic particles such as cosmic rays with Alfve´n turbulence is also an important issue in space and astrophysical plasmas [10].

The current simulations using the gyrokinetic toroidal code (GTC) [11] find that the unstable beta-induced Alfve´n eigenmodes (BAE) [12] saturate due to nonlinear waveparticle interactions with both thermal and energetic particles. The wave frequency exhibits a fast, repetitive and mostly downward chirping with a submillisecond period and a 90 phase shift from the amplitude oscillation. These features have recently been observed in fusion experiments [2], possibly suggesting a universal dynamics. Analysis of wave-particle interactions shows that the frequency chirping is induced by the evolution of coherent structures in the energetic particle phase space. The dynamics of the coherent structures is controlled by the competition between the phase space island formation due to the nonlinear particle trapping and the island destruction due to the free streaming process. The nonlinear dynamics and chirping mechanism in the present studies could be applicable to other Alfve´n eigenmodes in toroidal geometry with radial variations of mode amplitude and radially asymmetric particle dynamics.

GTC simulation of BAE.—BAE exists inside a frequency gap of the toroidal Alfve´n continuum induced by the plasma beta (ratio of the plasma kinetic pressure to the magnetic pressure). BAE has been routinely observed [3,13–15] in fusion experiments with a significant energetic particle (EP) population. It has strong interactions with both thermal and energetic particles [16–18]. Linear GTC simulations of BAE [19] as well as toroidal and reversed shear Alfve´n eigenmodes [20–22] have been verified by theory-simulation comparisons and by benchmarks with hybrid and kinetic simulations. In the current nonlinear GTC simulations, BAE is excited in a tokamak by the EP density gradients near the safety factor $q = 2$ rational surface located at a minor radius $r _ { 0 } = 0 . 1 6 4 R _ { 0 }$ . Here $R _ { 0 }$ is the major radius, the electron density $n _ { 0 }$ is uniform, and the EP density at $r _ { 0 }$ is $n _ { h } = 0 . 0 1 n _ { 0 }$ . Both thermal and energetic ions are protons with a Maxwellian distribution, and the temperature is taken to be uniform for all species with $T _ { e } = 0$ and $T _ { h } = 2 5 T _ { i }$ . Typically $T _ { h } \sim 1 0 ^ { 5 } ~ \mathrm { e v }$ for the fast ions from the neutral beam injection (NBI) [2,3]. The thermal plasma beta at $r _ { 0 }$ is $\beta = 8 \pi n _ { 0 } T _ { i } / B _ { 0 } ^ { 2 } = 0 . 0 0 7 2$ with $B _ { 0 }$ being the on-axis magnetic field. A filter is applied to keep only a single toroidal mode number n ¼ 3 and the poloidal harmonics $m \in [ n q - 2 , n q + 2 ]$ . Both thermal and energetic ions are governed by nonlinear gyrokinetic equations [23], and electrons are collectively treated as a linear massless fluid [24]. Coulomb collisions are ignored, and the parallel electric field is set to zero. Numerical convergences with respect to number of particles, spatial grids, and time steps have been verified.

Nonlinear saturation and fast chirping.—The nonlinear simulation starts with the small amplitude noise. The BAE mode structure forms around the mode rational surface $r _ { 0 } .$ and the amplitude grows with a real frequency $\omega _ { \mathrm { B A E } } = 0 . 9 6 \omega _ { 0 }$ and a growth rate ffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffiffi $\gamma = 0 . 0 9 \omega _ { 0 }$ . Here, $\omega _ { 0 } = \sqrt { ( 7 T _ { i } / 2 + 2 T _ { e } ) / ( m _ { i } R _ { 0 } ^ { 2 } ) }$ is the geodesic acoustic mode frequency [16] with $m _ { i }$ being the proton mass. The linear frequency $\omega _ { \mathrm { B A E } }$ is slightly below $\omega _ { 0 }$ due to kinetic effects of thermal and energetic ions [19]. The mode amplitude saturates at $\begin{array} { r } { \big | \frac { e \delta \phi } { T _ { i } } \big | \sim 1 0 ^ { - 1 } } \end{array}$ and $\begin{array} { r } { \vert \frac { \delta B _ { r } } { B _ { 0 } } \vert \sim 1 0 ^ { - 4 } } \end{array}$ , where $\delta \varphi$ is the perturbed electrostatic potential and $\delta B _ { r }$ is the perturbed radial magnetic field. The mode amplitude exhibits a nonlinear oscillation (red curve in Fig. 1(a) for the $n = 3 , m = 6$ harmonic at $r _ { 0 } )$ with a period of about ten wave periods, i.e., less than 1 ms for typical experimental parameters. The time evolution of the wavelet power spectrum of the real part of $\delta \varphi$ in Fig. 1(b) exhibits a regular oscillation of wave frequency $\omega ,$ dominated by mostly downward chirping. For each time step in Fig. 1(b), the frequency with the highest power intensity is selected and plotted in Fig. 1(a) as the black curve. The frequency starts with the linear value of $\omega _ { \mathrm { B A E } }$ and chirps downward when the amplitude reaches a high level $( t \approx 6 0 )$ . Note that the steepest frequency descent occurs when the mode amplitude reaches the maximum, i.e., the amplitude oscillation has roughly a $9 0 ^ { \circ }$ phase lag behind the frequency oscillation. Then the amplitude decreases, and when it reaches a flattened region $( t \approx 9 3 )$ , the frequency starts to chirp upward. Since the mode amplitude is relatively low during the upward chirping, experimental measurements will mostly see the downward chirping. Overall, there is a small downshift of the wave frequency. All of these features from our simulations have recently being observed in the NSTX tokamak experiment [2].

The fast oscillations of wave frequency and amplitude persist without external sources and sinks to replenish the EP distribution function, and the EP density gradients change little after the mode saturation, suggesting the important roles of nonlinear wave and particle dynamics. To delineate the nonlinearity of thermal and energetic ions, two controlled simulations are performed. In one simulation with nonlinear thermal ions and linear energetic ions, the saturation amplitude is similar to Fig. 1, but no oscillations of frequency and amplitude are observed after an initial frequency downshift at the mode saturation. In another simulation with linear thermal ions and nonlinear energetic ions, the mode saturates at the amplitude 3 times of Fig. 1 and some oscillations of frequency and amplitude are observed. Therefore, the thermal ion nonlinearity is responsible for the BAE saturation and the initial frequency downshift, while the energetic ion nonlinearity is responsible for the frequency chirping.

![](images/d82b133e2c6cdcb14eaf4de340f01a7e3714b8e38c19659ccf74f09a80f0611f.jpg)

<details>
<summary>line</summary>

| t (1/ω₀) | Value (Red Line) | Value (Black Step) |
|----------|------------------|--------------------|
| 0        | 0.8              | 1.0                |
| 50       | 0.9              | 0.9                |
| 100      | 1.1              | 1.1                |
| 150      | 1.2              | 1.0                |
| 200      | 1.1              | 0.9                |
| 250      | 1.3              | 1.1                |
| 300      | 1.2              | 0.9                |
</details>

FIG. 1 (color). Time evolution of (a) BAE amplitude $| e \delta \varphi / T _ { i } |$ (red) and dominant frequency ! (black), and (b) frequency power spectrum. The y axis on the left is $\omega / \omega _ { 0 }$ . The unit of the power intensity in panel (b) is arbitrary.

We examine the mode structures in Fig. 2, which evolve from the linear stage before saturation (panel a), to the nonlinear stage after saturation [panels (b) and (c)], and back to the linearlike structure (panel d) when the mode amplitude starts to grow again. A prominent nonlinear feature is the appearance of fine scale structures in the radial direction, which may suggest an important role of mode coupling due to thermal ion nonlinearity in the saturation process [25]. The current simulations ignore coupling between different n modes, which is expected to be weaker (due to the lack of resonance condition) than self-coupling of a single n mode. Furthermore, the modes move slightly outward and the mode width decreases from a linear width of $0 . 0 4 7 R _ { 0 }$ (defined as full width at half maximum) to a nonlinear width of $0 . 0 3 1 R _ { 0 }$ . The downward frequency chirping enhances the Landau damping by the thermal ions, especially at the radial edge of the mode amplitude envelope. Therefore, thermal ions cannot be simply represented as a linear damping rate when describing the nonlinear BAE dynamics.

![](images/501e9ad39babcb4de57ecd8cfbbaad0e1a4f4056a41d9b90259be44a50d21c7b.jpg)

<details>
<summary>heatmap</summary>

| Panel | Value Range |
|-------|-------------|
| (a)   | -0.122 to 0.118 |
| (b)   | -0.144 to 0.139 |
| (c)   | -0.090 to 0.087 |
| (d)   | -0.075 to 0.072 |
</details>

FIG. 2 (color). Poloidal contour plots of electrostatic potential $( e \delta \varphi / T _ { i } )$ . The dotted circle is the $r _ { 0 }$ surface. The x axis is the major radius $R / R _ { 0 }$ and the y axis is the vertical distance from the midplane. Time steps (a)–(d) are labeled by (A)–(D) in Fig. 1.

Dynamics of phase-space structures.—We now examine linear and nonlinear interactions between EP and BAE to elucidate the chirping mechanism. The resonance condition [26] for a low-frequency wave in a general axisymmetric system is $\omega - k _ { | | } \nu _ { | | } - p \omega _ { t } = 0$ for passing particles, and $\omega - n \omega _ { \mathrm { p r e } } - p \omega _ { b } = 0$ for trapped particles. Here, p is an integer number, $\omega _ { t } , \omega _ { b } , \omega _ { \mathrm { p r e } }$ are guiding center transit, bounce, and precessional frequencies [27], respectively. The resonances induce locally large fluctuations of the perturbed distribution function $\delta f _ { h }$ in the phase space. The relative strength of resonances can be inferred [28] from the intensity of the EP entropy $\delta f _ { h } ^ { 2 }$ as a function of the equilibrium constants of motion $( E , \lambda )$ . Here, E is the guiding center kinetic energy and $\lambda = \mu B _ { 0 } / E$ is a pitch angle parameter with $\mu$ the magnetic moment. The trappedpassing boundary at $r _ { 0 }$ is $\lambda = 1 - r _ { 0 } / R _ { 0 }$ . Four resonances can be identified in both linear and nonlinear stages. The most prominent resonance is the precessional resonance $( \omega = \omega _ { d } \equiv n \omega _ { \mathrm { p r e } } )$ of deeply trapped particles. The others include the drift-bounce resonance $( \omega = \omega _ { d } + p \omega _ { b } )$ and the second harmonic resonance $( \omega = 2 \omega _ { d } )$ of trapped particles, and the transit resonance $( \omega = \omega _ { t } )$ of passing particles. From linear to nonlinear stage, all resonance regions move to the lower E while the change in  is much smaller. Variations of the resonance energy and radial excursions of resonant particles can modify $\omega _ { d }$ and may induce the wave frequency chirping through mode locking. The dominant radial excursions are associated with the nonlinear particle trapping as indicated by islandlike structures of $\delta f _ { h }$ at the nonlinear stage with pairs of positive and negative density perturbations.

The dynamics of the dominant precessional resonance can be simply described by a radially local model using canonical variables $( \zeta , \omega _ { d } )$ with $\zeta$ the toroidal angle. The evolution of $\delta f _ { h } / f _ { h 0 }$ in the $( \zeta , \omega _ { d } )$ phase space is shown in Fig. 3, which is plotted in the linear wave frame moving with an angular velocity of $\omega _ { \mathrm { B A E } } / n$ in the EP diamagnetic direction (negative $\zeta$ direction). At the linear stage (panel a), wave structures periodic in $\zeta$ but extended in $\omega _ { d }$ are formed. The primary precessional resonance appears as the dominant structure at $\omega _ { d } = \omega _ { \mathrm { B A E } }$ . A weaker structure at $2 \omega _ { d } = \omega _ { \mathrm { B A E } }$ indicates the second harmonic resonance. After the saturation (panel b), phase-space structures move downward in $\omega _ { d } ,$ , and consistently, to the positive $\zeta$ direction. Meanwhile, the regions of positive density perturbations (tracked by an $\mathbf { \vec { \Sigma } } ^ { 6 6 } \mathbf { X } ^ { 7 } )$ become isotropic and coherent. The regions of negative density perturbations are stretched. In panel (b), the positive regions reach the minimum in $\omega _ { d } ~ ( \approx 1 5 \%$ below $\omega _ { \mathrm { B A E } } )$ , consistent with the wave frequency ! chirping downward to the minimum $( \approx 1 5 \%$ below $\omega _ { \mathrm { B A E } } )$ . The negative regions then move upward in $\omega _ { d } .$ , i.e., to the negative $\zeta$ direction with respect to the positive regions, and the wave frequency thus starts to chirp upward. The positive regions continue to move to the positive $\zeta$ direction and fall below the negative regions (panel c). The mode amplitude now decreases due to a partial cancellation between positive and negative regions when integrating over the velocity space (i.e., phasemixing). The positive regions shrink in size and continue to move to the positive —direction. The mode amplitude then starts to increase as the positive regions pass the negative regions (panel d). When phase-space structures become similar to the linear stage, the mode amplitude reaches the maximum and the wave frequency chirps downward again. The repetitive bursts of mode amplitude and wave frequency chirping persist without external sources and sinks.

![](images/04178a4d949ddc69dbd377e38595e8ab7e4420b26c319e3ab976285781d4ec15.jpg)

<details>
<summary>heatmap</summary>

| Panel | x    | y    |
|-------|------|------|
| (a)   | 1.0  | 1.0  |
| (b)   | 1.0  | 1.0  |
| (c)   | 1.0  | 1.0  |
| (d)   | 1.0  | 1.0  |
</details>

FIG. 3 (color). Evolution of perturbed distribution function $\delta f _ { h } / f _ { h 0 }$ in $( \zeta , \ \omega _ { d } )$ phase space. The y axis is $\omega _ { d } / \omega _ { 0 }$ . The time evolution is tracked by X. Time steps (a)–(d) are labeled by (A)–(D) in Fig. 1.

The reduced description in Fig. 3 shows that the frequency chirping is induced by the evolution of coherent structures in the precessional resonance region of the $( \zeta , \ \omega _ { d } )$ phase space, which propagate at the local $\omega _ { d } .$ The contribution of other sideband resonances to the evolution of the coherent structures and the frequency chirping is subdominant. The $\omega _ { d }$ variations come from the changes in the kinetic energy E and the radial excursions of resonant particles. The phase-space coherent structures and the oscillations of the mode amplitude both indicate the onset of the nonlinear trapping of resonant particles [29].

However, the trapped particle dynamics in the current simulations is much more complex due to radial variations of mode amplitude and radially asymmetric particle dynamics in the toroidal geometry.

Nonlinear particle dynamics.—For the precessional resonance that preserves the magnetic moment and the longitudinal invariant in an axisymmetric toroidal system, the nonlinear dynamics of guiding centers can be completely described by a pair of action-angle variables $( \zeta , P _ { \zeta } )$ with $P _ { \zeta } = g \upsilon _ { | | } - \psi$ the normalized canonical angular momentum, 2-g the poloidal current [27], c the poloidal flux function labeling the radial position r. We examine the structure of the EP distribution function in the $( \zeta , P _ { \zeta } )$ space by tracking nonlinear orbits of deeply trapped particles. The particle positions are plotted in the $( \zeta , P _ { \zeta } )$ space with the color representing the initial $P _ { \zeta }$ values, which are approximately the radial position since $P _ { \zeta } \approx - \psi$ for deeply trapped particles.

In the linear phase, when BAE amplitude grows to an appreciable level, resonant particles are strongly perturbed around the mode rational surface (dashed line in Fig. 4). The EP distribution function thus develops a wavelike structure in $\zeta$ [panel (a)]. As particles move outward (inward) in the radial position $r ,$ the kinetic energy E decreases (increases) due to the constraint of the longitudinal invariant [30], and the precessional drift $\omega _ { d }$ decreases (increases) since $\omega _ { d } \sim E / r .$ . Therefore, the upper (lower) $P _ { \zeta }$ regions of the structures move to the right (left) and the structures steepen. When the upper $P _ { \zeta }$ regions move to the opposite phase of the wave, resonant particles originally moving outward are now convected inward and turn around to the left due to the increased $\omega _ { d }$ [panel (b)]. However, the resonant particles originally moving inward are not all convected outward. Most of them continue to move to the left with the local $\omega _ { d } ~ ( \mathrm { i } . \mathrm { e } .$ ., free-streaming) to form phase-mixing structures in the lower $P _ { \zeta }$ region. Therefore, the evolution of the mode structure and the onset of nonlinear particle trapping are not radially symmetric. Particles moving outward (red region in Fig. 4) create positive density perturbation, which form coherent structures (red region in Fig. 3) in the phase space since $\omega _ { d }$ decreases together with the wave frequency ! (i.e., phase locking). On the other hand, particles moving inward (blue region in Fig. 4) create negative density perturbation structures (blue region in Fig. 3), which are distorted quickly since $\omega _ { d }$ increases (i.e., detuning). This radially asymmetric particle dynamics explains the different evolution of the structures for positive and negative density perturbations in Fig. 3. As the wave frequency chirps downward, the dominant resonance regions in Fig. 4 and the mode structures in Fig. 2 moves outward.

![](images/9cabbe3f2e22ee18607e93c11295225046b5ff69c5cb72a7a1f1cbd2a400b136.jpg)

<details>
<summary>heatmap</summary>

| nζ/2π | (a) Value | (a) Color Intensity | (a) X Value | (a) Color Intensity | (c) Value | (c) Color Intensity |
|-------|-----------|---------------------|-------------|---------------------|-----------|---------------------|
| 0     | 0.6       | ~0.6                | ~0.2        | ~0.2                | ~0.2      | ~0.2                |
| 1     | 0.4       | ~0.4                | ~0.2        | ~0.2                | ~0.2      | ~0.2                |
| 2     | 0.2       | ~0.2                | ~0.2        | ~0.2                | ~0.2      | ~0.2                |
| 3     | 0.0       | ~0.0                | ~0.2        | ~0.2                | ~0.2      | ~0.2                |
</details>

![](images/814e0d072b978a6b9868d392facb5e4d1e87c5d0de25cf28adf79fa2ba3b9a6b.jpg)

<details>
<summary>text_image</summary>

(b)
X
(d)
0 1 2 3
nζ/2π
</details>

FIG. 4 (color). Evolution of distribution function in $( \zeta , P _ { \zeta } )$ space. Particle color represents initial $P _ { \zeta }$ (normalized by $- \psi _ { w } ) .$ Dashed line represents the mode rational surface. The evolution of an island is tracked by X. Time steps (a)–(d) are labeled by (A)–(D) in Fig. 1.

The phase-space islands are then formed and the tail of an island [blue region in panel (c) of Fig. 4] moves below another island to the negative $\zeta$ direction. The mode amplitude thus decreases and the $\omega _ { d }$ increases, i.e., up chirping of the wave frequency. The width of the islands is within the radial domain of $r / R _ { 0 } \sim [ 0 . 1 , 0 . 2 ]$ , which is comparable to the radial mode width in Fig. 2. Therefore the radial variations of the mode amplitude are important to the nonlinear dynamics of resonant particles. The $P _ { \zeta }$ variations of the coherent structures gives rise to large spreads in $\omega _ { d }$ that can easily induce the wave frequency chirping range of ${ \sim } 1 5 \%$ . Finally, the phase-space islands [29] in panel (c) quickly become anisotropic structures in panel (d) before trapped particles execute a full rotation. The parts of the islands far away from the mode rational surface are formed by resonant particles moving to the edge of the radial envelope of the mode amplitude. These particles now experience weaker ExB radial convection and thus propagate at the local $\omega _ { d } .$ . The spreads of $\omega _ { d }$ at each $\zeta$ location then stretches the islands into fragmented structures [panel (d)] due to the free streaming process. The associated linear phase-mixing effect is further enhanced by the dependence of the $\omega _ { d }$ variation rate $( d \omega _ { d } / d \psi )$ on the magnetic moment and the longitudinal invariant. These radially nonlocal and multidimensional effects lead to the fragmented structures in panel (d), which are drastically different from the picture of the 1D nonlinear Landau damping paradigm [29]. When the positive (negative) region of one structure reaches the positive (negative) region of another structure, the wave amplitude starts to increase to form new islands, which stretch and destroy the structures in panel (d). The cycle of the formation and destruction of coherent structures in the phase space (Fig. 3) thus persists without sources and sinks. The time it takes for an island to stretch in the $\zeta$ direction over a distance of the wavelength is the linear phase-mixing time, which defines the life time of the coherent structures and the nonlinear oscillation period of the wave frequency and amplitude. This linear phase-mixing time is typically shorter than the Coulomb collision or turbulence scattering time, which increases with the particle kinetic energy [31].

Finally, several GTC simulations have been performed to scan the deviation from the marginality. The saturation amplitude is proportional to the square of the growth rate for $\gamma / \omega _ { \mathrm { B A E } } < 0 . 0 5$ when the phase-space island size is smaller than the radial mode width. However, the amplitude is roughly independent of the growth rate for $\gamma / \omega _ { \mathrm { B A E } } > 0 . 0 8$ when the phase-space island size is limited by the radial mode width, as recently observed in NSTX tokamak experiments [32].

We acknowledge fruitful discussions with H. Berk, B. Breizman, L. Chen, W. Heidbrink, and F. Zonca. Work is supported by US DOE SciDAC GSEP Center, China Scholarship Council, and National Basic Research Program of China. Simulations were performed using supercomputers at ORNL and NERSC.

\*Author to whom correspondence should be addressed. zhihongl@uci.edu   
[1] A. Fasoli et al., Nucl. Fusion 47, S264 (2007).   
[2] M. Podesta, R. E. Bell, N. A. Crocker, E. D. Fredrickson, N. N. Gorelenkov, W. W. Heidbrink, S. Kubota, B. P. LeBlanc, and H. Yuh, Nucl. Fusion 51, 063035 (2011).   
[3] I. G. J. Classen et al., Plasma Phys. Controlled Fusion 53, 124018 (2011).   
[4] S. D. Pinches, H. L. Berk, M. P. Gryaznevich, S. E. Sharapov, and JET-EFDA Contributors, Plasma Phys. Controlled Fusion 46, S47 (2004).   
[5] M. P. Gryaznevich and S. E. Sharapov, Nucl. Fusion 46, S942 (2006).   
[6] W. W. Heidbrink, E. Ruskov, E. D. Fredrickson, N. Gorelenkov, S. S. Medley, H. L. Berk, and R. W. Harvey, Plasma Phys. Controlled Fusion 48, 1347 (2006).   
[7] H. L. Berk, B. N. Breizman, and H. Ye, Phys. Rev. Lett. 68, 3563 (1992).   
[8] B. N. Breizman and S. E. Sharapov, Plasma Phys. Controlled Fusion 53, 054001 (2011).   
[9] J. Y. Lang and G. Y. Fu, Phys. Plasmas 17, 042309 (2010).   
[10] J. Giacalone and J. R. Jokipii, Astrophys. J. 520, 204 (1999).

[11] Z. Lin, T. S. Hahm, W. W. Lee, W. M. Tang, R. B. White, Science 281, 1835 (1998).   
[12] A. D. Turnbull, E. J. Strait, W. W. Heidbrink, M. S. Chu, H. H. Duong, J. M. Greene, L. L. Lao, T. S. Taylor, and S. J. Thompson, Phys. Fluids B 5, 2546 (1993).   
[13] W. W. Heidbrink, E. J. Strait, M. S. Chu, and A. D. Turnbull, Phys. Rev. Lett. 71, 855 (1993).   
[14] W. Chen et al., Phys. Rev. Lett. 105, 185004 (2010).   
[15] Z. O. Guimaraes-Filho et al., Plasma Phys. Controlled Fusion 53, 074012 (2011).   
[16] F. Zonca, L. Chen, and R. A. Santoro, Plasma Phys. Controlled Fusion 38, 2011 (1996).   
[17] Ph. Lauber, M. Bru¨dgam, D. Curran, V. Igochine, K. Sassenberg, S. Gu¨nter, M. Maraschek, M. Garcı´a-Mun˜oz, N. Hicks, and the ASDEX Upgrade Team, Plasma Phys. Controlled Fusion 51, 124009 (2009).   
[18] C. Nguyen et al., Plasma Phys. Controlled Fusion 51, 095002 (2009).   
[19] H. S. Zhang, Z. Lin, I. Holod, X. Wang, Y. Xiao, and W. L. Zhang, Phys. Plasmas 17, 112505 (2010).   
[20] W. J. Deng, Z. Lin, I. Holod, X. Wang, Y. Xiao, and W. L. Zhang, Phys. Plasmas 17, 112504 (2010).   
[21] W. L. Zhang, I. Holod, Z. Lin, and Y. Xiao, Phys. Plasmas 19, 022507 (2012).   
[22] W. Deng, Z. Lin, I. Holod, Z. Wang, Y. Xiao, and H. Zhang, Nucl. Fusion 52, 043006 (2012).   
[23] A. J. Brizard and T. S. Hahm, Rev. Mod. Phys. 79, 421 (2007).   
[24] I. Holod, W. L. Zhang, Y. Xiao, and Z. Lin, Phys. Plasmas 16, 122307 (2009).   
[25] Y. Todo, H. L. Berk, and B. N. Breizman, Nucl. Fusion 50, 084016 (2010).   
[26] L. Chen, J. Geophys. Res. 104, 2421 (1999).   
[27] R. B. White, The Theory of Toroidally Confined Plasmas (Imperial College Press, London, 2006).   
[28] H. S. Zhang and Z. Lin, Phys. Plasmas 17, 072502 (2010).   
[29] T. O’Neil, Phys. Fluids 8, 2255 (1965).   
[30] Y. Xiao and Z. Lin, Phys. Plasmas 18, 110703 (2011).   
[31] W. L. Zhang, Z. Lin, and L. Chen, Phys. Rev. Lett. 101, 095001 (2008).   
[32] M. Podesta (private communication).