RESEARCH ARTICLE | FEBRUARY 25 2015

# Gyrokinetic particle simulation of microturbulence for general magnetic geometry and experimental profiles

![](images/bcc9063a3bc524ef48ae890fdb43aa40e5830758b694246f35ceb195b012fd89.jpg)

Yong Xiao; Ihor Holod; Zhixuan Wang ; Zhihong Lin ; Taige Zhang

![](images/34b82a3015dc04d7a4fac88ec06f5d9a899df5b16637d684d04e272f383bc41e.jpg)

Check for updates

Phys. Plasmas 22, 022516 (2015)

https://doi.org/10.1063/1.4908275

![](images/0600e908775b2f2a95f1ebc6adaadd1f99c7c3aa58f31d04bed1a410c9e02ab2.jpg)  
View Online

![](images/69b7d412b0298675a1bc38fe43d7c25220e894967c75d564316dd98da3f00e1c.jpg)  
Export Citation

# Articles You May Be Interested In

Scalings of energetic particle transport by ion temperature gradient microturbulence

Phys. Plasmas (May 2010)

E × B advection of trace ions in tokamak microturbulence

Phys. Plasmas (September 2007)

Transport and deceleration of fusion products in microturbulence

Phys. Plasmas (June 2016)

![](images/153856fe65a489f31c70de7e254f7d0767d21cfa727ab91c05b017bf3b0db84f.jpg)

<details>
<summary>natural_image</summary>

Abstract digital artwork with flowing blue light streaks on black background, no text or symbols present
</details>

# AIP Advances

# Why Publish With Us?

![](images/5a3ded4cdee48ce874dc04d7a713257d99167bd6f55b5f8f2aafa6511faef2c5.jpg)  
21DAYS average time to1st decision

![](images/2e25a118bc97bdff6a221bed3c84799f0d79afa9137506df3f7d7d3c3972b897.jpg)  
OVER 4 MILLION views in the last year

![](images/a457d0a18fcd5fc7dc5bae7f884268e0a24f68b36b33f3b6b55869a0fceb8066.jpg)  
INCLUSIVE scope

Learn More

![](images/d5e77f35821253468ccd71e43c140f63c2fe089db988970f6673300d219bf9c6.jpg)  
AIP Publishing

# Gyrokinetic particle simulation of microturbulence for general magnetic geometry and experimental profiles

Yong Xiao,1,2,a) Ihor Holod,2 Zhixuan Wang,2 Zhihong Lin,2,3 and Taige Zhang1

1 Institute for Fusion Theory and Simulation, Zhejiang University, Hangzhou 310027, China

2 Department of Physics and Astronomy, University of California, Irvine, California 92697, USA

3 Fusion Simulation Center, Peking University, Beijing 100871, China

(Received 25 August 2014; accepted 30 January 2015; published online 25 February 2015)

Developments in gyrokinetic particle simulation enable the gyrokinetic toroidal code (GTC) to simulate turbulent transport in tokamaks with realistic equilibrium profiles and plasma geometry, which is a critical step in the code–experiment validation process. These new developments include numerical equilibrium representation using B-splines, a new Poisson solver based on finite difference using field-aligned mesh and magnetic flux coordinates, a new zonal flow solver for general geometry, and improvements on the conventional four-point gyroaverage with nonuniform background marker loading. The gyrokinetic Poisson equation is solved in the perpendicular plane instead of the poloidal plane. Exploiting these new features, GTC is able to simulate a typical DIII-D discharge with experimental magnetic geometry and profiles. The simulated turbulent heat diffusivity and its radial profile show good agreement with other gyrokinetic codes. The newly developed nonuniform loading method provides a modified radial transport profile to that of the conventional uniform loading method. VC 2015 AIP Publishing LLC.

[http://dx.doi.org/10.1063/1.4908275]

# I. INTRODUCTION

A complete understanding of the physics of anomalous transport is critical for the design of future magnetic fusion reactors.1 It is generally believed that turbulence at the ion gyroradius scale (micro-scale) leads to the anomalous transport2 observed in experiments. For low-b (defined as the ratio of kinetic pressure to magnetic pressure) and high-temperature toroidal plasmas, electrostatic modes might provide the greatest contribution to turbulent transport. The ion temperature gradient (ITG) mode2,3 and collisionless trapped electron mode4 are two prominent candidates in accounting for ion and electron turbulent transport, respectively. After several decades’ development, massively parallel gyrokinetic simulation based on first-principles has emerged as a major tool in the investigation of the complex physics of turbulent transport.5

There are several stages to the code development for these large-scale gyrokinetic simulations. First, the code is implemented based on the gyrokinetic model and then verified by some analytical theory and other numerical codes to ensure that the code faithfully represents the simulation model.6,7 The next step is to use the existing code to study interesting but complex physics, such as the saturation and transport mechanisms of turbulence.8,9 The third step is called code validation,10–12 which is usually performed in parallel to the second stage. In this step, the gyrokinetic simulation is performed using realistic experimental parameters. The simulation results, such as the transport flux, and temporal and spatial characteristics of the turbulence, are compared with the experimental measurements not only to help explain the experimental observations, but also to verify whether the simulation model has captured the essential physics of the turbulent transport. Following the comprehensive comparisons between codes, simulation models, and experiments, the code is expected to have predictive power. The ultimate goal of gyrokinetic code development is to guide new campaigns of experiments and to help design the next generation of fusion devices.

Current efforts on gyrokinetic code development still focus on the first three stages and in particular, the code validation step is considered critical in this roadmap. The main purpose of this article is to report the recent progress of the global gyrokinetic toroidal code (GTC)5,13 in incorporating general equilibrium magnetic geometry and real experimental profiles to simulate turbulent transport in tokamak experiments. In fact, these new features reported in this work have already been used successfully to validate GTC simulations of Alfven eigenmodes14–16 in DIII-D experiments and to study the trapped electron mode instability in the pedestal of DIII-D H-mode plasmas.17 The general geometry capability can also be readily used in conjunction with recent upgrades of GTC physics models for global simulations of macroscopic MHD instabilities excited by equilibrium current18 and radio frequency waves in tokamaks.19

In this work, we develop a numerical scheme based on B-splines to calculate the equilibrium quantities on the computational grids and to evaluate the field quantities at the particle’s position. This new feature enables the use of the numerical magnetic equilibrium produced by MHD equilibrium codes such as EFIT,20,21 VMEC,22 and the transport code TRANSP.22,23 To accommodate the general magnetic geometry, we improve the conventional four-point average method24 to calculate the gyroaverage, and implement a new gyrokinetic Poisson solver based on the Pade approximation. As field-aligned magnetic coordinates are employed, we can solve the gyrokinetic Poisson equation in the perpendicular plane rather than the poloidal plane. This new Poisson solver in the GTC code is able to simulate small-aspect-ratio tokamaks such as the NSTX in addition to the conventional large-aspect-ratio tokamaks. A new zonal flow solver is developed for the general magnetic geometry. We also implement a nonuniform loading method for the background marker distribution in addition to the conventional uniform loading method.

We use DIII-D discharge #101391 as a benchmark case for these new developments in the GTC. In the simulation, we include kinetic electrons and find that this discharge is dominated by ITG instabilities. We compare the heat diffusivity for different gyrokinetic Poisson solvers and different marker loading methods. The new gyrokinetic Poisson solver provides about the same level of turbulent transport as the conventional four-point average method. In addition, the nonuniform loading method provides about the same volume-averaged turbulent transport as the conventional uniform loading. However, the radial profile of the turbulent transport is different for these two loading methods, which is attributed to the stabilizing effect of the gyroaverage, i.e., the finite Larmor radius (FLR) effect. The simulation results are compared with those from GYRO25,26 $\mathrm { G Y R O } ^ { 2 5 , 2 6 }$ and good agreement is obtained.

The remainder of this paper is organized as follows. In Sec. II, we introduce the numerical representation of equilibrium plasma quantities, especially the B-spline interpolation. In Sec. III, the perturbative df method used to solve the gyrokinetic equation and the particle-pushing scheme in general magnetic geometry are reviewed for completeness. We then explain how to use the Pade approximation to solve the gyrokinetic Poisson equation and the associated zonal flow component in Sec. III, where the conventional four-point average method is also improved. The finite difference scheme is used to discretize the Laplacian operator, and it is verified in Sec. IV. In Sec. V, based on these improvements, a gyrokinetic turbulence simulation by GTC is benchmarked with other code using the DIII-D experimental parameters. A summary and discussion are provided in Sec. VI.

# II. NUMERICAL REPRESENTATION OF EQUILIBRIUM PLASMA QUANTITIES

In plasma turbulence studies, we often divide the physical quantities into an equilibrium part and a fluctuating part. The equilibrium quantities obey the MHD equilibrium, i.e., the Grad–Shafranov equation, while the fluctuating part is driven by various instabilities that lead to turbulent transport. The equilibrium magnetic configurations used by the gyrokinetic simulation are either from analytic models such as the simple circular cross section or Miller equilibrium, or from other numeric equilibrium codes such as EFIT20,21 or VMEC.22 The equilibrium in tokamaks can be described better by magnetic flux coordinates rather than Cartesian coordinates, because most important equilibrium quantities, such as plasma temperature and density, can be shown to depend on the magnetic flux only. The GTC employs magnetic flux coordinates ðw; h; fÞ to represent the electromagnetic fields and plasma profiles, where w is the poloidal magnetic flux, h is the poloidal angle, and f is the toroidal angle. The equilibrium magnetic field can be represented either in the following covariant form:

$$
\mathbf {B} _ {0} = g \nabla \zeta + I \nabla \theta + \delta \nabla \psi , \tag {1}
$$

or in the contravariant form

$$
\mathbf {B} _ {0} = q \nabla \psi \times \nabla \theta + \nabla \zeta \times \nabla \psi . \tag {2}
$$

Then, the transformation Jacobian takes the following form:

$$
J ^ {- 1} \equiv \nabla \psi \times \nabla \theta \cdot \nabla \zeta = \frac {B _ {0} {} ^ {2}}{g q + I}. \tag {3}
$$

If the Jacobian is chosen properly such that $( \psi , \theta , \zeta )$ are the Boozer coordinates, the toroidal current 2pg and poloidal current 2pI can be represented by a sole function of w, i.e., $g = g ( \psi ) , I = I ( \psi )$ .

The GTC code inputs the numerical magnetic equilibrium and plasma profiles from EFIT/VMEC by transforming the equilibrium quantities defined in the toroidal coordinates ðR; Z; /Þ to those defined in the magnetic coordinates ðw; h; fÞ. However, the EFIT outputs only provide equilibrium quantities on a coarse mesh, which usually contains a few tens of grid points in the radial or poloidal direction, as shown in Fig. 1. This equilibrium mesh cannot be used to simulate micro-scale turbulence on the order of the ion gyroradius (q ), which requires a much denser mesh of grid points, e.g., hundreds to thousands of grid points in the radial and poloidal directions for the size of a realistic tokamak, as sketched by the unstructured computational grids in Fig. 2. Therefore, it is necessary to map the coarse experimental mesh to the fine computational mesh to achieve sufficient numerical accuracy. In the GTC code first-order continuous Bsplines are currently implemented for the 1D and 2D functions to interpolate the complicated magnetic geometry and plasma profiles which provide a good compromise between high numerical confidence and reasonable computation efficiency. Generally, two classes of function are involved in describing the magnetic geometry and plasma profiles in axisymmetric systems such as tokamaks: a 1D function $f ( \psi )$ to describe quantities such as the temperature profile $T ( \psi )$ , and a 2D function $f ( \psi , \theta )$ to describe quantities such as the equilibrium magnetic field $B ( \psi , \theta )$ . The detailed implementations of these functions are illustrated in Appendix A.

![](images/8d4e4be88f979c935d8bdadba6b975f08c4233191d78edb64a8cfd899e22543f.jpg)

<details>
<summary>radar</summary>

| Angle | Value |
|-------|-------|
| 0°    | 0.0   |
| 95°   | 0.0   |
| 190°  | 0.0   |
| 285°  | 0.0   |
| 380°  | 0.0   |
| 475°  | 0.0   |
| 570°  | 0.0   |
| 665°  | 0.0   |
| 760°  | 0.0   |
| 855°  | 0.0   |
| 950°  | 0.0   |
| 1045° | 0.0   |
| 1140° | 0.0   |
| 1235° | 0.0   |
| 1330° | 0.0   |
| 1425° | 0.0   |
| 1520° | 0.0   |
| 1615° | 0.0   |
| 1710° | 0.0   |
| 1805° | 0.0   |
| 1900° | 0.0   |
| 2005° | 0.0   |
| 2100° | 0.0   |
| 2205° | 0.0   |
| 2300° | 0.0   |
| 2405° | 0.0   |
| 2500° | 0.0   |
| 2605° | 0.0   |
| 2700° | 0.0   |
| 2805° | 0.0   |
| 2900° | 0.0   |
| 3005° | 0.0   |
| 3100° | 0.0   |
| 3205° | 0.0   |
| 3300° | 0.0   |
| 3405° | 0.0   |
| 3500° | 0.0   |
| 3605° | 0.0   |
| 3700° | 0.0   |
| 3805° | 0.0   |
| 3900° | 0.0   |
| 4005° | 0.0   |
| 4100° | 0.0   |
| 4205° | 0.0   |
| 4300° | 0.0   |
| 4405° | 0.0   |
| 4500° | 0.0   |
| 4605° | 0.0   |
| 4755° | 0.4   |
| 4855° | -1.4  |
| 4955° | -2.8  |
| 5855° | -4.2  |
| 6755° | -5.6  |
| 7655° | -7.0  |
| 8555° | -8.4  |
| 9455° | -9.8  |
| 10355°| -11.2 |
| 11255°| -12.6 |
| 12155°| -14.0 |
| 13155°| -15.4 |
| 14155°| -16.8 |
| 15155°| -18.2 |
| 16155°| -19.6 |
| 17155°| -21.0 |
| 18155°| -22.4 |
| 19155°| -23.8 |
| 20155°| -25.2 |
| Note: The angle values are evenly spaced between -1.4 and +1.4 degrees, but each row corresponds to a specific angle of the circle in the polar coordinate system (e.g., [a,b], [c,a]).
</details>

FIG. 1. Equilibrium mesh from EFIT data. The solid lines are drawn along constant w and h.

# III. GYROKINETIC EQUATION AND POISSON SOLVER IN GENERAL MAGNETIC GEOMETRY

The gyrokinetic particle simulation uses the particlein-cell method to solve the gyrokinetic equation, which is essentially a Monte-Carlo approach to solve the reduced dynamic equation in the 5D phase space of $( \psi , \zeta , \theta , \nu _ { \parallel } , \mu )$ , where $\mu = m { \nu _ { \perp } } ^ { 2 } / 2 B$ is the magnetic moment and $\nu _ { \parallel }$ is the parallel velocity for the particle. In the GTC turbulence simulation, we apply gyrokinetics for the ion and drift kinetics for the electron, because our focus is on the turbulence on the ion gyroradius scale. The ion distribution function $f _ { i } \approx f _ { M i } + \delta f _ { i }$ with the perturbed guiding center distribution function dfi satisfies the following gyrokinetic equation:27

$$
\begin{array}{l} \frac {d \delta f _ {i}}{d t} \equiv \left[ \frac {\partial}{\partial t} + \left(v _ {\parallel} \mathbf {b} + \mathbf {v} _ {d} + \langle \mathbf {v} _ {E} \rangle_ {\varphi}\right) \cdot \nabla \right. \\ \left. - \mathbf {b} ^ {*} \cdot \nabla \left(\mu B + Z _ {i} e \langle \phi \rangle_ {\varphi}\right) \frac {\partial}{m _ {i} \partial v _ {\parallel}} \right] \delta f _ {i} \\ = - f _ {M i} \left(\left\langle \mathbf {v} _ {E} \right\rangle_ {\varphi} \cdot \nabla \ln f _ {M i} - \mathbf {b} ^ {*} \cdot \nabla \left\langle \phi \right\rangle_ {\varphi} \frac {Z _ {i} e \partial}{m _ {i} \partial v _ {\parallel}} \ln f _ {M i}\right). \tag {4} \\ \end{array}
$$

In this equation, $\begin{array} { r } { { \bf { b } } ^ { * } = { \bf { b } } + \frac { m _ { i } c } { Z _ { i } e B } \nu _ { \parallel } \nabla \times { \bf { b } } , \mu = \frac { { m _ { i } } { \nu _ { \perp } } ^ { 2 } } { 2 B } , \left. { { \bf { v } } _ { E } } \right. _ { \varphi } = } \end{array}$ miv?2 cb-rh/iu $\frac { c \mathbf { b } \times \nabla \langle \phi \rangle _ { \varphi } } { B }$ with $\begin{array} { r } { \langle \phi \rangle _ { \varphi } = \frac { 1 } { 2 \pi } \int \phi ( \mathbf { x } ) \delta ( \mathbf { x } - \mathbf { R } - \mathbf { p } ) d \mathbf { x } d \varphi } \end{array}$ as the gyroaveraged electrostatic potential, and $\mathbf { v } _ { d } = \mathbf { v } _ { c } + \mathbf { v } _ { g }$ with $\mathbf { v } _ { c } = \frac { \nu _ { \parallel } ^ { 2 } } { \Omega _ { i } } \nabla \times \mathbf { b }$ and $\begin{array} { r } { { \bf v } _ { g } = \frac { \mu } { m _ { i } \Omega _ { i } } { \bf b } \times \nabla B } \end{array}$ . We decompose the electrostatic potential to a flux-surface averaged component (zonal component) and a fluctuating component, i.e., $\phi =$ $\langle \phi \rangle + \delta \phi$ with $\left. \delta \phi \right. = 0 .$ . The electrons might respond mostly to the fluctuating potential adiabatically because of their fast motion. Therefore, it is convenient to write the electron distribution function as $\begin{array} { r } { f _ { e } \approx f _ { M e } + \frac { e \delta \phi } { T _ { e } } f _ { M e } + \delta g _ { e } } \end{array}$ with $\begin{array} { r } { \frac { e \delta \phi } { T _ { e } } \ll 1 } \end{array}$ and $\delta g _ { \epsilon }$ e to satisfy the following drift kinetic equation: 28

$$
\begin{array}{l} \left[ \frac {\partial}{\partial t} + \left(v _ {\parallel} \mathbf {b} + \mathbf {v} _ {d} + \mathbf {v} _ {E}\right) \cdot \nabla - \mathbf {b} ^ {*} \cdot \nabla (\mu B - e \phi) \frac {\partial}{m _ {e} \partial v _ {\parallel}} \right] \delta g _ {e} \\ = - f _ {M e} \exp \left(\frac {e \delta \phi}{T _ {e}}\right) \left(\frac {\partial}{\partial t} \left(\frac {e \delta \phi}{T _ {e}}\right) + \delta \mathbf {v} _ {E} \cdot \nabla \ln f _ {M e} \right. \\ \left. - \left(\mathbf {v} _ {d} + \delta \mathbf {v} _ {E}\right) \cdot \nabla \left(\frac {e \langle \phi \rangle}{T _ {e}}\right)\right), \tag {5} \\ \end{array}
$$

where $\begin{array} { r } { \delta \mathbf { v } _ { E } = \frac { c \mathbf { b } \times \nabla \left. \delta \phi \right. _ { \varphi } } { B } } \end{array}$ cb-rhd/iu B

In the df algorithm, to minimize the Monte-Carlo noise caused by the particle method, the particle weight $w = \delta f / f$ is introduced as an additional attribute to the particles. The evolution of the particle weight is determined by the following equation:29

$$
\frac {d w}{d t} = \frac {1 - w}{F _ {M}} \frac {d \delta f}{d t}. \tag {6}
$$

The guiding centers follow equations of motion in the general magnetic geometry for tokamaks, which is discussed in Appendix B.

To close the preceding gyrokinetic equations, we need to solve the following gyrokinetic Poisson equation:

$$
\frac {Z _ {i} ^ {2} e n _ {0 i}}{T _ {i}} \big (\phi - \tilde {\phi} \big) = z _ {i} \bar {n} _ {i 1} - n _ {e 1}, \tag {7}
$$

with $\begin{array} { r } { \tilde { \phi } = \frac { 1 } { 2 \pi } \int \langle \phi \rangle _ { \varphi } ( R ) \delta ( \mathbf x - \mathbf R - \rho ) F _ { M i } \big ( \mathbf R , \mu , \nu _ { \parallel } \big ) d \mathbf R d ^ { 3 } \nu _ { \cdot } ^ { 3 0 } } \end{array}$ For perturbed electron density, it is convenient to write $n _ { e 1 } = ( 1 - \delta _ { m } ) n _ { e 0 } e \phi / T _ { e } + \delta n _ { e } { ^ { ( 1 ) } }$ with $\delta _ { m } = 0$ for the electrostatic case and $\delta _ { m } = 1$ for the electromagnetic case. Therefore, we obtain the following gyrokinetic Poisson equation:13,28,31

![](images/699a6b6f31601e762dae78e475a45b831e0baa57af85e5d57e6029dda6fd4cc4.jpg)

<details>
<summary>natural_image</summary>

3D wireframe model of a curved surface with two circular loops, no text or symbols present
</details>

FIG. 2. Unstructured mesh in GTC. Sketch of unstructured field-aligned mesh in GTC. The grids are usually set to make the radial and poloidal grid sizes equal.

![](images/40cdf65d75a0b893c5da53d4316676bd10e6ec739870e0fd23f7a1de90119627.jpg)

<details>
<summary>scatter</summary>

| x  | y  |
|----|----|
| -2 | 2  |
| -2 | 0  |
| -2 | -2 |
| 0  | 2  |
| 0  | -2 |
| 0  | 0  |
| 2  | 2  |
| 2  | -2 |
| 2  | 0  |
</details>

![](images/6efeafe46d11276a2aca70b3a99364f7dd4f8045ea5142dbf8065b8fb6a7704a.jpg)

<details>
<summary>text_image</summary>

(b)
</details>

FIG. 3. Four-point average revisited. (a) Eight extra points are required to compute /\~ based on the four-point gyroaverage method. (b) The points used to compute /\~ in the current GTC (bright red points) capture the global effect, while the points used conventionally (dark red points) are based on the local approximation.

$$
\left(\frac {z _ {i} ^ {2} e n _ {i 0}}{T _ {i}} + \frac {e n _ {e 0}}{T _ {e}} \delta m\right) \phi - \frac {Z _ {i} ^ {2} e n _ {i 0}}{T _ {i}} \tilde {\phi} = Z _ {i} \bar {n} _ {i 1} - \delta n _ {e} ^ {(1)}, \tag {8}
$$

with $\begin{array} { r } { \overline { { n _ { i 1 } } } = \int \delta ( { \mathbf X } - { \mathbf R } - \rho ) \delta f _ { i } d { \mathbf R } d ^ { 3 } \nu } \end{array}$ and $\delta n _ { e } ^ { ( 1 ) } = \int \delta ( { \bf X } - { \bf R }$ $- \rho ) \delta g _ { e } d \mathbf { R } d ^ { 3 } \nu .$ . There are two approaches to evaluate $\tilde { \phi } \colon$ the four-point average or Pade approximation. The four-point average method is illustrated in Ref. 32, as is shown schematically in Fig. 3(a). However, the four-point method that is conventionally implemented in GTC is only accurate when $r \gg \rho _ { i } ,$ since it only retains the leading order term in the $\rho _ { i } / r$ expansion and it becomes inaccurate when $r \sim \rho _ { i }$ . When approaching the magnetic axis, the flux surface becomes circular and the polar coordinates $( r , \theta )$ can be used to illustrate the improved four-point average method. Considering a particular point $( r , \theta )$ , the four points for the gyroaverage in the conventional four-point average method are $( r + \rho _ { i } , \theta )$ , $( r - \rho _ { i } , \theta )$ , $( r , \theta + \rho _ { i } / r )$ ; and $( r , \theta - \rho _ { i } / r )$ , as is shown by the dark red points in Fig. 3(b). To capture the global effects, we need to retain higher-order terms, e.g., the second-order correction. As shown by the bright red points in Fig. 3(b), the following four points $( r + \rho _ { i } , \theta ) , ( r - \rho _ { i } , \theta )$ , $( r + \rho _ { i } ^ { ~ 2 } / r , \theta + \rho _ { i } / r )$ , and $( r + \rho _ { i } ^ { ~ 2 } / r , \theta - \rho _ { i } / r )$ are chosen for the gyroaverage in the improved four-point average method. It becomes transparent that the change in the radial location for this new average method is of the order of ${ \rho _ { i } } ^ { 2 } / r ^ { 2 }$ . For the boundary conditions in the gyrokinetic Poisson equation, it is usually set as $\phi ( \psi = \psi _ { 0 } )$ $= \phi ( \psi = \psi _ { 1 } ) = 0$ because we do not want boundary effects to affect the turbulent transport in the central part of the simulation domain.

We note that in the long wavelength limit $\phi - \tilde { \phi }$  $- \rho _ { i } ^ { 2 } \nabla _ { \perp } { } ^ { 2 } \phi$ . Hence, one crucial step in verifying the improved four-point average method for the gyrokinetic Poisson equation is to show that it can be used to solve the Poisson problem $- \nabla _ { \perp } { } ^ { 2 } \phi = \delta n$ . In the high q limit, the toroidal effects can be ignored. Considering a tokamak with a mated as circular cross section, the Laplacian operator can be approxi- $\begin{array} { r } { \nabla _ { \perp } { } ^ { 2 } = \frac { 1 } { r } \frac { \partial } { \partial r } r \frac { \partial } { \partial r } + \frac { 1 } { r ^ { 2 } } \frac { \partial ^ { 2 } } { \partial \theta ^ { 2 } } } \end{array}$ ： . This Poisson problem essentially becomes a Bessel problem. Then, if we let $\begin{array} { r } { \delta n ( r , \theta ) = J _ { m } ( k _ { 0 } r ) - \frac { J _ { m } ( k _ { 0 } a _ { 1 } ) } { Y _ { m } ( k _ { 0 } a _ { 1 } ) } Y _ { m } ( k _ { 0 } r ) } \end{array}$ with $m = 6$ and $k _ { 0 }$ satisfying $J _ { m } ( k _ { 0 } a _ { 0 } ) Y _ { m } ( k _ { 0 } a _ { 1 } ) - J _ { m } ( k _ { 0 } a _ { 1 } ) Y _ { m } ( k _ { 0 } a _ { 0 } ) = 0 ,$ , the Poisson equation has an analytic solution $\phi = J _ { m } ( k _ { 0 } r )$ 号 $\begin{array} { r } { - \frac { J _ { m } ( k _ { 0 } a _ { 1 } ) } { Y _ { m } ( k _ { 0 } a _ { 1 } ) } Y _ { m } ( k _ { 0 } r ) } \end{array}$ under the boundary condition $\phi ( r = a _ { 0 } )$ $= \phi ( r = a _ { 1 } ) = 0$ . As shown in Fig. 4, the solid lines show the analytic solution, while the lines with different shapes show the different numbers of radial grids applied in the numeric calculation. Fig. 4(a) shows the solutions from the conventional local approximation for the four-point average method for different numbers of radial grids, while Fig. 4(b) shows the solution by adding higher-order global corrections to the four-point average method. As can be seen from these figures, the new implementation of the global correction makes the numeric solution closer to the analytic value.

![](images/036520e265e4d0dcaeda8a795951836ccb35aac7fc2d535dbed70ecf78aef257.jpg)

<details>
<summary>line</summary>

| Subplot | mpsi=150 (theory) | mpsi=150 (simulation) | mpsi=100 (theory) | mpsi=100 (simulation) | mpsi=50 (theory) | mpsi=50 (simulation) |
|---------|-------------------|------------------------|-------------------|------------------------|------------------|----------------------|
| (a)     | ~0.2              | ~0.2                   | ~0.2              | ~0.2                   | ~0.2             | ~0.2                 |
| (b)     | ~0.2              | ~0.2                   | ~0.2              | ~0.2                   | ~0.2             | ~0.2                 |
</details>

FIG. 4. Verification of four-point average. The four-point averages applied to compute the $\phi$ are verified in the Bessel problem for the following two cases: (a) with local approximation and (b) with global correction.

Next, we discuss the second method to evaluate $\tilde { \phi }$ , the Pade approximation, as demonstrated in the following:

$$
\tilde {\phi} = \frac {1}{1 - \rho_ {i} ^ {2} \nabla_ {\perp} {} ^ {2}} \phi . \tag {9}
$$

We decompose the electrostatic potential and density perturbation to a flux-surface averaged component (zonal component) and a fluctuating component, i.e., $\phi = \langle \phi \rangle + \delta \phi$ ; $n _ { 1 } = \left. n _ { 1 } \right. + \delta n$ with $\langle \delta n \rangle = \langle \delta \phi \rangle = 0$ . The flux-surface average is calculated by $\langle \phi \rangle \equiv \frac { \oint d \theta d \zeta J \phi } { \oint d \theta d \zeta J } .$ . Subtracting Eq. (7) by its flux-surface average gives

$$
\delta \phi - \tilde {\delta} \phi + \langle \tilde {\phi} \rangle - \langle \tilde {\phi} \rangle = \frac {T _ {i} e}{n _ {i} z _ {i} ^ {2}} (z _ {i} \delta \bar {n} _ {i} - \delta n _ {e}). \tag {10}
$$

In the large aspect ratio limit, the term $\langle \tilde { \phi } \rangle - \langle \tilde { \phi } \rangle$ in the preceding equation mainly represents the coupling between the equilibrium magnetic field and $\phi _ { n = 0 , m \neq 0 }$ harmonics, which is transparent in the long wavelength limit $\langle \tilde { \phi } \rangle - \langle \tilde { \phi } \rangle$ $= ( { k _ { r } } ^ { 2 } { \rho _ { i } } ^ { 2 } - \langle { k _ { r } } ^ { 2 } { \rho _ { i } } ^ { 2 } \rangle ) \langle \phi \rangle - \langle { k _ { \perp } } ^ { 2 } { \rho _ { i } } ^ { 2 } \delta \phi \rangle \approx - \langle { k _ { \perp } } ^ { 2 } { \rho _ { i } } ^ { 2 } \delta \phi \rangle$ . If we assume the equilibrium magnetic field takes the form $\begin{array} { r } { B = \sum _ { m = 0 } ^ { \infty } ( A _ { m } \varepsilon ^ { m } \cos ^ { m } \theta + B _ { m } \varepsilon ^ { m } \sin ^ { m } \theta ) } \end{array}$ with $\varepsilon = r / R _ { 0 }$ as the inverse aspect ratio, then it can be estimated with $( \langle \tilde { \phi } \rangle - \langle \tilde { \phi } \rangle ) _ { n = 0 . m \neq 0 } \sim \varepsilon ^ { m } \delta \phi _ { n = 0 , m \neq 0 } ,$ , which is usually much smaller than $( \delta \phi - \tilde { \delta } \phi ) _ { n = 0 , m \ne 0 }$ for tokamaks. Therefore, the following gyrokinetic Poisson equation can be used to compute the fluctuating potential with the requisite accuracy:

$$
\delta \phi - \tilde {\delta} \phi = \frac {T _ {i} e}{n _ {i} z _ {i} ^ {2}} (z _ {i} \delta \bar {n} _ {i} - \delta n _ {e}). \tag {11}
$$

The flux-surface averaged gyrokinetic Poisson equation using Eqs. (7) and (9) can be written as

$$
\left\langle \nabla_ {\perp} ^ {2} \phi \right\rangle = \left\langle \left(\frac {T _ {i}}{\rho_ {i} {} ^ {2} n _ {i} z _ {i} {} ^ {2}} - \frac {T _ {i}}{n _ {i} Z _ {i} {} ^ {2}} \nabla_ {\perp} ^ {2}\right) e (n _ {e 1} - Z _ {i} \bar {n} _ {i 1}) \right\rangle . \tag {12}
$$

Using Eq. (16), the flux-surface averaged perpendicular Laplacian $\langle \nabla _ { \perp } ^ { 2 } \phi \rangle$ in the preceding equation can be evaluated by

$$
\begin{array}{l} \langle \nabla_ {\perp} ^ {2} \phi \rangle = \frac {1}{J _ {0} (\psi)} \left[ \frac {\partial}{\partial \psi} \left(J _ {0} (\psi) \langle g ^ {\psi \psi} \rangle \frac {\partial \langle \phi \rangle}{\partial \psi}\right) \right. \\ \left. + \frac {\partial J _ {0} (\psi)}{\partial \psi} \left\langle g ^ {\psi \psi} \frac {\partial \delta \phi}{\partial \psi} \right\rangle + \frac {\partial J _ {0} (\psi)}{\partial \psi} \left\langle g ^ {\psi \theta} \frac {\partial \delta \phi}{\partial \theta} \right\rangle \right], \tag {13} \\ \end{array}
$$

where $\begin{array} { r } { J _ { 0 } ( \psi ) = \oint d \theta d \zeta J } \end{array}$ is the flux-surface averaged Jacobian. The ratio between the second and the first terms is $\varepsilon \delta \phi _ { m = 1 } / \langle \phi \rangle \ll 1$ , i.e., negligible in the largeaspect-ratio limit. The third term is even smaller than the second by the factor $g ^ { \psi \theta } / g ^ { \psi \psi }$ , where $g ^ { \psi \theta }$ measures the nonorthogonality of the magnetic coordinates $( \psi , \theta )$ , which might be small for most flux surfaces in a tokamak. Therefore, we only keep the first term on the right-hand side of Eq. (13). If we let $\rho _ { c } = e ( Z _ { i } \bar { n } _ { i 1 } - n _ { e 1 } )$ , then the gyrokinetic Poisson equation for the zonal potential h/i reads as follows:

$$
\begin{array}{l} \frac {\partial}{\partial \psi} \left(J (\psi) \langle g ^ {\psi \psi} \rangle \frac {\partial \langle \phi \rangle}{\partial \psi}\right) \\ = \left(- \frac {T _ {i}}{n _ {i} Z _ {i} ^ {2}} J (\psi) \left\langle \frac {1}{\rho_ {i} {} ^ {2}} \right\rangle + \frac {T _ {i}}{n _ {i} Z _ {i} {} ^ {2}} \frac {\partial}{\partial \psi} J (\psi) \left\langle g ^ {\psi \psi} \right\rangle \frac {\partial}{\partial \psi}\right) \left\langle \rho_ {c} \right\rangle . \tag {14} \\ \end{array}
$$

We integrate the preceding equation to obtain the zonal electric field

$$
\begin{array}{l} \frac {\partial \langle \phi \rangle}{\partial \psi} = - \frac {T _ {i}}{n _ {i} Z _ {i} ^ {2}} \frac {\partial \langle \rho_ {c} \rangle}{\partial \psi} - \frac {1}{J (\psi) \langle g ^ {\psi \psi} \rangle} \int_ {\psi_ {0}} ^ {\psi} d \psi \frac {T _ {i} J (\psi)}{n _ {i} Z _ {i} ^ {2}} \\ \times \left(\left\langle \frac {1}{\rho_ {i} ^ {2}} \right\rangle + \left\langle g ^ {\psi \psi} \right\rangle \frac {d \ln (T _ {i} / n _ {i})}{d \psi} \frac {\partial}{\partial \psi}\right) \left\langle \rho_ {c} \right\rangle . \tag {15} \\ \end{array}
$$

The preceding equation has been used in the GTC to calculate the zonal flow response for a given density perturbation, which has reproduced the Rosenbluth–Hinton residual level.3 3

# IV. LAPLACIAN OPERATOR AND GEOMETRICTENSOR

The inversion of the Laplacian operator plays a crucial role in computing perturbed electromagnetic fields. In this section, we study how to discretize the Laplacian operator in magnetic coordinates using the finite difference method. In the magnetic coordinate system, the Laplacian can be expressed as

$$
\nabla^ {2} f = \frac {1}{J} \frac {\partial}{\partial \xi^ {\alpha}} \left(J \nabla \xi^ {\alpha} \cdot \nabla \xi^ {\beta} \frac {\partial}{\partial \xi^ {\beta}} f\right),
$$

$$
\text { with } \alpha = 1, 2, 3, \text { and } \beta = 1, 2, 3, \tag {16}
$$

where $( \xi ^ { 1 } , \xi ^ { 2 } , \xi ^ { 3 } ) = ( \psi , \theta , \zeta )$ are the coordinates of the Jacobian $J = ( \nabla \psi \cdot \nabla \theta \times \nabla \zeta ) ^ { - 1 }$ . We define a contravariant geometric tensor $g ^ { \xi ^ { \alpha } \xi ^ { \beta } } \equiv \nabla \xi ^ { \alpha } \cdot \nabla \xi ^ { \beta }$ . For an axisymmetric system, the Laplacian can be explicitly expressed as

$$
\begin{array}{l} \nabla^ {2} f = g ^ {\psi \psi} \frac {\partial^ {2} f}{\partial \psi^ {2}} + 2 g ^ {\psi \theta} \frac {\partial^ {2} f}{\partial \psi \partial \theta} + g ^ {\theta \theta} \frac {\partial^ {2} f}{\partial \theta^ {2}} + g ^ {\zeta \zeta} \frac {\partial^ {2} f}{\partial \zeta^ {2}} \\ + \frac {1}{J} \left(\frac {\partial J g ^ {\psi \psi}}{\partial \psi} + \frac {\partial J g ^ {\psi \theta}}{\partial \theta}\right) \frac {\partial f}{\partial \psi} + \frac {1}{J} \left(\frac {\partial J g ^ {\psi \theta}}{\partial \psi} + \frac {\partial J g ^ {\theta \theta}}{\partial \theta}\right) \frac {\partial f}{\partial \theta}. \tag {17} \\ \end{array}
$$

To compute the above Laplacian, we first need to compute the contravariant geometric tensor $g ^ { \xi ^ { \alpha } \xi ^ { \beta } }$ . The B-spline representation of the magnetic field provides a transformation between two coordinate systems, i.e., $X = X ( \psi , \theta )$ and $Z = Z ( \psi , \theta )$ , where $( X , Z , \zeta )$ are the toroidal coordinates. The covariant geometric tensor $g _ { \xi ^ { \alpha } \xi ^ { \beta } }$ can be obtained by the following formula:

$$
g _ {\psi \psi} = \left(\frac {\partial X}{\partial \psi}\right) ^ {2} + \left(\frac {\partial Z}{\partial \psi}\right) ^ {2}, \tag {18}
$$

$$
g _ {\theta \theta} = \left(\frac {\partial X}{\partial \theta}\right) ^ {2} + \left(\frac {\partial Z}{\partial \theta}\right) ^ {2}, \tag {19}
$$

$$
g _ {\psi \theta} = \frac {\partial X}{\partial \psi} \frac {\partial X}{\partial \theta} + \frac {\partial Z}{\partial \psi} \frac {\partial Z}{\partial \theta}, \tag {20}
$$

and ghw ¼ gwh; gff ¼ X2. Using the identity gna nb gnbnc ¼ $g _ { \theta \psi } = g _ { \psi \theta } , g _ { \zeta \zeta } = X ^ { 2 }$ $g _ { \xi ^ { \alpha } \xi ^ { \beta } } g ^ { \xi ^ { \beta } \xi ^ { \gamma } } = \delta _ { \alpha } ^ { \gamma }$ we can find the transformation from the covariant to contravariant geometric tensor, i.e.,

$$
\left[ \begin{array}{c c c} g ^ {\psi \psi} & g ^ {\psi \theta} & 0 \\ g ^ {\theta \psi} & g ^ {\theta \theta} & 0 \\ 0 & 0 & g ^ {\zeta \zeta} \end{array} \right] = \left[ \begin{array}{c c c} g _ {\theta \theta} & - g _ {\psi \theta} & 0 \\ - g ^ {\theta \psi} & g _ {\psi \psi} & 0 \\ 0 & 0 & \Delta / g _ {\zeta \zeta} \end{array} \right] \frac {1}{\Delta}, \tag {21}
$$

with the determinant $\Delta = g _ { \psi \psi } g _ { \theta \theta } - g _ { \theta \psi } g _ { \psi \theta } .$

Closely related to the magnetic coordinates, the fieldaligned coordinates $\left( \psi , \theta _ { 0 } , \zeta _ { 0 } \right)$ are used in the GTC code to define the field-aligned mesh, which is essential for reducing the number of toroidal grids, where $\theta _ { 0 } = \theta - \zeta / q$ and $\zeta _ { 0 } = \zeta$ . Then, the Laplacian in this new coordinate system becomes

$$
\begin{array}{l} \nabla^ {2} f = g ^ {\psi \psi} \frac {\partial^ {2} f}{\partial \psi^ {2}} + 2 g ^ {\psi \theta} \frac {\partial^ {2} f}{\partial \psi \partial \theta_ {0}} + g ^ {\theta \theta} \frac {\partial^ {2} f}{\partial \theta_ {0} ^ {2}} + g ^ {\zeta \zeta} \left(\frac {\partial}{\partial \zeta_ {0}} - \frac {\partial}{q \partial \theta_ {0}}\right) ^ {2} f \\ + \frac {1}{J} \left(\frac {\partial J g ^ {\psi \psi}}{\partial \psi} + \frac {\partial J g ^ {\psi \theta}}{\partial \theta_ {0}}\right) \frac {\partial f}{\partial \psi} + \frac {1}{J} \left(\frac {\partial J g ^ {\psi \theta}}{\partial \psi} + \frac {\partial J g ^ {\theta \theta}}{\partial \theta_ {0}}\right) \frac {\partial f}{\partial \theta_ {0}}. \tag {22} \\ \end{array}
$$

Using the fact that the perpendicular scale length is much shorter than the parallel scale length, the perpendicular Laplacian can be obtained from the preceding equation:

$$
\begin{array}{l} \nabla_ {\perp} ^ {2} f = g ^ {\psi \psi} \frac {\partial^ {2} f}{\partial \psi^ {2}} + 2 g ^ {\psi \theta} \frac {\partial^ {2} f}{\partial \psi \partial \theta_ {0}} + \left(g ^ {\theta \theta} + g ^ {\zeta \zeta} / q ^ {2}\right) \frac {\partial^ {2} f}{\partial \theta_ {0} {} ^ {2}} \\ + \frac {1}{J} \left(\frac {\partial J g ^ {\psi \psi}}{\partial \psi} + \frac {\partial J g ^ {\psi \theta}}{\partial \theta_ {0}}\right) \frac {\partial f}{\partial \psi} + \frac {1}{J} \left(\frac {\partial J g ^ {\psi \theta}}{\partial \psi} + \frac {\partial J g ^ {\theta \theta}}{\partial \theta_ {0}}\right) \frac {\partial f}{\partial \theta_ {0}}. \tag {23} \\ \end{array}
$$

Next, we study how to discretize the preceding perpendicular Laplacian. In the GTC code, we use an unstructured mesh to ensure an approximately equal grid size in the radial and poloidal directions. The mesh grids are uniform in the $\theta _ { 0 }$ direction for each flux surface and nonuniform in the w direction. To evaluate the Laplacian numerically in Eq. (23), we need to discretize the following five operators: $\begin{array} { r } { \frac { \partial } { \partial \theta _ { 0 } } , \frac { \partial } { \partial \psi } . } \end{array}$ $\frac { \partial ^ { 2 } } { \partial \psi ^ { 2 } } , \frac { \partial ^ { 2 } } { \partial \psi \partial \theta _ { 0 } }$ , and @2@h 2. The discretization of these differential $\textstyle { \frac { \partial ^ { 2 } } { \partial \theta _ { 0 } { } ^ { 2 } } }$ operators using the finite difference method is shown in Appendix C. We note here that in the GTC code, the gyrokinetic Poisson equation is solved in the field-aligned coordinates, while the particles are pushed in magnetic coordinates, as shown in Appendix B. To evaluate the electric field in the particle-pushing procedure, we need to use the following transformation: $\begin{array} { r } { \frac { \partial \phi } { \partial \theta } = \frac { \partial \phi } { \partial \theta _ { 0 } } , \frac { \partial \phi } { \partial \zeta } = \frac { \partial \phi } { \partial \zeta _ { 0 } } - \frac { 1 } { q } \frac { \partial \phi } { \partial \theta _ { 0 } } . } \end{array}$ .

After discretizing each term in Eq. (23), we can convert the Poisson equation ${ \nabla _ { \perp } } ^ { 2 } \phi = \delta n ( \psi , \theta )$ to a big matrix equation and solve it parallelly using the software of $\mathrm { P E T S c . } ^ { 3 4 } \mathrm { ~ A ~ }$ numeric example is provided to verify the numerical Poisson solver. In the simple circular cross section limit, we assume the safety factor q ¼ const, then $g ^ { \psi \psi } = r ^ { 2 } / q ^ { 2 } , \ g ^ { \theta \theta } = 1 / r ^ { 2 }$ , $g ^ { \psi \theta } = 0$ , and $g ^ { \zeta \zeta } = 1 / X ^ { 2 }$ with $X = 1 + I$ r cos $\theta / R _ { 0 } .$ Then, the Laplace operator including the essential toroidal effect in the field-aligned coordinates becomes $\begin{array} { r } { \nabla _ { \perp } { } ^ { 2 } = \frac { \partial ^ { 2 } } { \partial r ^ { 2 } } + \Bigl ( \frac { 1 } { r } + \frac { \cos \theta _ { 0 } } { X } \Bigr ) } \end{array}$ $\begin{array} { r } { \frac { \partial } { \partial r } + \left( \frac { 1 } { r ^ { 2 } } + \frac { 1 } { q ^ { 2 } X ^ { 2 } } \right) \frac { \partial ^ { 2 } } { \partial \theta _ { 0 } { } ^ { 2 } } - \frac { \sin \theta _ { 0 } } { X r } \frac { \partial } { \partial \theta _ { 0 } } . } \end{array}$ . The source term in the Poisson equation is set as $\begin{array} { r } { \delta n ( r , \theta _ { 0 } ) = \nabla _ { \perp } { } ^ { 2 } \left[ \sin \left( 4 \pi \frac { r - a _ { 0 } } { a _ { 1 } - a _ { 0 } } \right) \right. } \end{array}$ $\cos ( m \theta _ { 0 } ) ]$ with $m = 6 ,$ which is shown in Fig. 5(a) in the 2D poloidal plane. Using the boundary condition $\phi ( r = a _ { 0 } ) =$ $\phi ( r = a _ { 1 } ) = 0$ and the new Poisson solver implemented in the GTC, we can find the numeric solution to the Poisson equation, as shown in Fig. 5(b). Then, we find the numeric values along the black solid line in Fig. 5(b) and compare them with those from the analytic solution. As shown in Fig. 5(c), the numeric solution almost overlaps the analytic solution, which verifies the effectiveness of this finite-differencebased Poisson solver.

![](images/5ab359daef8d7a604b383fea09f212dccbec61da65527573e5411626b5e101cd.jpg)

<details>
<summary>heatmap</summary>

| R    | Z     | δn(r,θ) |
|------|-------|---------|
| 0.7  | -0.3  | ~-6000  |
| 0.7  | -0.2  | ~-4000  |
| 0.7  | -0.1  | ~-2000  |
| 0.7  | 0.0   | ~0      |
| 0.7  | 0.1   | ~2000   |
| 0.7  | 0.2   | ~4000   |
| 0.7  | 0.3   | ~6000   |
| 0.8  | -0.3  | ~-6000  |
| 0.8  | -0.2  | ~-4000  |
| 0.8  | -0.1  | ~-2000  |
| 0.8  | 0.0   | ~0      |
| 0.8  | 0.1   | ~2000   |
| 0.8  | 0.2   | ~4000   |
| 0.8  | 0.3   | ~6000   |
| 0.9  | -0.3  | ~-6000  |
| 0.9  | -0.2  | ~-4000  |
| 0.9  | -0.1  | ~-2000  |
| 0.9  | 0.0   | ~0      |
| 0.9  | 0.1   | ~2000   |
| 0.9  | 0.2   | ~4000   |
| 0.9  | 0.3   | ~6000   |
| 1.0  | -0.3  | ~-6000  |
| 1.0  | -0.2  | ~-4000  |
| 1.0  | -0.1  | ~-2000  |
| 1.0  | 0.0   | ~0      |
| 1.0  | 0.1   | ~2000   |
| 1.0  | 0.2   | ~4000   |
| 1.0  | 0.3   | ~6000   |
| 1.1  | -0.3  | ~-6000  |
| 1.1  | -0.2  | ~-4000  |
| 1.1  | -0.1  | ~-2000  |
| 1.1  | 0.0   | ~0      |
| 1.1  | 0.1   | ~2000   |
| 1.1  | 0.2   | ~4000   |
| 1.1  | 0.3   | ~6000   |
| 1.2  | -0.3  | ~-6000  |
| 1.2  | -0.2  | ~-4000  |
| 1.2  | -0.1  | ~-2000  |
| 1.2  | 0.0   | ~0      |
| 1.2  | 0.1   | ~2000   |
| 1.2  | 0.2   | ~4000   |
| 1.2  | 0.3   | ~6000   |
| 1.3  | -0.3  | ~-6000  |
| 1.3  | -0.2  | ~-4000  |
| 1.3  | -0.1  | ~-2000  |
| 1.3  | 0.0   | ~-25%   |
| 1.3  | 25%   | ~-25%   |
| 1.3  | -25%   | ~-25%   |
| -25% | -25%   | ~-25%   |
| -25% | -45%   | ~-45%   |
| -25% | -65%   | ~-65%   |
The image displays a color-coded contour plot with color intensity based on the value of δn(r,θ). The x-axis represents R (ranging from -25% to +25%), and the y-axis represents Z (ranging from -3 to +3). The color scale ranges from blue (-65%) to red (+65%).
</details>

![](images/5cf3bd908f2d5d03575824929adddb0fe03f2a8c5b3b4012c1dc0250a0ed5a0e.jpg)

<details>
<summary>heatmap</summary>

| R    | Z     | φ(r,θ) |
|------|-------|--------|
| 0.7  | -0.3  | -1     |
| 0.7  | -0.2  | -0.8   |
| 0.7  | -0.1  | -0.6   |
| 0.7  | 0.0   | -0.4   |
| 0.7  | 0.1   | -0.2   |
| 0.7  | 0.2   | 0      |
| 0.7  | 0.3   | 0.2    |
| 0.8  | -0.3  | -0.8   |
| 0.8  | -0.2  | -0.6   |
| 0.8  | -0.1  | -0.4   |
| 0.8  | 0.0   | -0.2   |
| 0.8  | 0.1   | 0      |
| 0.8  | 0.2   | 0.2    |
| 0.8  | 0.3   | 0.4    |
| 0.9  | -0.3  | -1     |
| 0.9  | -0.2  | -0.8   |
| 0.9  | -0.1  | -0.6   |
| 0.9  | 0.0   | -0.4   |
| 0.9  | 0.1   | -0.2   |
| 0.9  | 0.2   | 0      |
| 0.9  | 0.3   | 0.2    |
| 1.0  | -0.3  | -1     |
| 1.0  | -0.2  | -0.8   |
| 1.0  | -0.1  | -0.6   |
| 1.0  | 0.0   | -0.4   |
| 1.0  | 0.1   | -0.2   |
| 1.0  | 0.2   | 0      |
| 1.0  | 0.3   | 0.2    |
| 1.1  | -0.3  | -1     |
| 1.1  | -0.2  | -0.8   |
| 1.1  | -0.1  | -0.6   |
| 1.1  | 0.0   | -0.4   |
| 1.1  | 0.1   | -0.2   |
| 1.1  | 0.2   | 0      |
| 1.1  | 0.3   | 0.2    |
| 1.2  | -0.3  | -1     |
| 1.2  | -0.2  | -0.8   |
| 1.2  | -0.1  | -0.6   |
| 1.2  | 0.0   | -0.4   |
| 1.2  | 0.1   | -0.2   |
| 1.2  | 0.2   | 0      |
| 1.2  | 0.3   | 0.2    |
| 1.3  | -0.3  | -1     |
| 1.3  | -0.2  | -0.8   |
| 1.3  | -0.1  | -0.6   |
| 1.3  | 0.0   | -0.4   |
| 1.3  | 0.1   | -0.2   |
| 1.3  | 0.2   | 0      |
| 1.3  | 0.3   | 0.2    |
(b) in legend: Color scale: -1 to +1
</details>

![](images/431ae3e796bf61f3a00d83243a2f8033160adf7de3229932430c933309d47fc6.jpg)

<details>
<summary>line</summary>

| r/R₀   | Numeric | Analytic |
|--------|---------|----------|
| 0.05   | 0.0     | 0.0      |
| 0.1    | -1.0    | -1.0     |
| 0.15   | 0.8     | 0.8      |
| 0.2    | -0.8    | -0.8     |
| 0.25   | 0.8     | 0.8      |
| 0.3    | -0.2    | -0.2     |
| 0.35   | 0.0     | 0.0      |
</details>

FIG. 5. Verification of Poisson solver. Verification of Poisson solver by solving Poisson equation ${ \nabla _ { \perp } } ^ { 2 } \phi =$ dn analytically and numerically. (a) 2D contour for the source term $\delta n ( r , \theta ) , ( \mathbf { b } )$ ) 2D contour for the numerical solution $\phi ( \boldsymbol r , \phi )$ to Poisson equation, (c) comparison between the numerical and analytical solutions along the black line in (b).

# V. SIMULATION FOR DIII-D EXPERIMENT

Next, we compile all the newly developed features in the GTC to simulate a real tokamak experiment based on the DIII-D discharge #101391.26 This low-b L-mode discharge has been carefully studied by the GYRO code.25 Therefore, the simulation of this particular discharge provides a useful benchmark case for the verification of the gyrokinetic codes through completely different approaches. To undertake a meaningful verification/validation, it is critical to compare the conventions used in these codes. We first compare the convention of the input physical quantities in the GTC with that of GYRO in Appendix D. Then, we use the GTC to perform an electrostatic turbulence simulation with kinetic electrons. The temperature and density profiles for ions and electrons are taken from the EFIT-produced iterdb file. Figure 6 shows the input profiles for the GTC simulation for the domain $r \subset [ 0 . 1 2 a , 0 . 8 2 a ]$ . As the zero boundary condition is assumed in the GTC simulation, we artificially flatten the plasma profiles at the two edges of the simulation domain to lower the turbulence drive in those regions.

Generally, in the PIC simulation, a limited number of particles are used to simulate a physical system; these particles are called “markers.” For the background marker loading at the beginning of the simulation, we apply two different methods: uniform and nonuniform loading. For the uniform loading method, the marker temperature and density are set to be uniform along the radial direction, which is equal to the value at reference point $r = r _ { r e f } .$ , while still maintaining the experimental temperature and density gradient profiles, as sketched in Figs. 7(a) and 7(b). For the nonuniform loading method, we choose the marker temperature and density to follow faithfully the input profiles and their gradients, as shown by Figs. 7(c) and 7(d). Conventionally, the GTC uses the uniform loading method because it has less Monte-Carlo noise than the nonuniform loading method for the same total number of particles in the simulation. As discussed in Sec. III, the gyrokinetic Poisson equation can also be solved using two approaches: the improved four-point average method or the Pade approximation method.

We show the time history of the volume-averaged ion heat diffusivity in Fig. 8, in which the red solid line denotes uniform loading and the line of red circles denotes nonuniform loading. In these two cases, the improved four-point average method is used to solve the gyrokinetic Poisson equation. The line of blue squares in Fig. 8 shows the time history of the ion heat diffusivity for nonuniform loading using the Pade approximation to solve the gyrokinetic Poisson equation. Each of these three methods provides the same level of turbulent transport, which indicates that the uniform loading method is a good approximation to the essential turbulent transport physics. Furthermore, it confirms that the Pade approximation is as good as the four-point average method in solving the gyrokinetic Poisson equation in the turbulence simulation.

Then, we focus on the gyrokinetic simulation using nonuniform marker loading and the improved four-point Poisson solver. The 3D global turbulence mode structure is displayed for the linear and nonlinear stages in Figs. 9(a) and 9(b), respectively. In the linear stage, an eigenmode structure forms along the radial direction. The real frequency of the eigenmode is in the ion diamagnetic direction, which shows that it is an ITG instability. In the nonlinear stage, because of the excitation of the zonal flow, the predominant linear radial structure is totally destroyed. This confirms that the zonal flow plays an important role in regulating turbulence for this particular case.

![](images/f4473e68d3c28c6b4495c59f7827ad356d1689c85e1f4b94f274923955fef170.jpg)

<details>
<summary>line</summary>

| r/a  | Te   | Ti   |
| ---- | ---- | ---- |
| 0.0  | 2.5  | 3.0  |
| 0.2  | 2.5  | 3.0  |
| 0.4  | 2.0  | 2.5  |
| 0.6  | 1.5  | 1.5  |
| 0.8  | 0.7  | 0.7  |
| 1.0  | 0.6  | 0.6  |
</details>

(a）

![](images/683c0c34aeb9154fa3613da31300b44e0ca52c5bc03207662192e4fee4c74a37.jpg)

<details>
<summary>line</summary>

| r/a  | a/L_Te | a/L_Π |
|------|--------|-------|
| 0.0  | 0.0    | 0.0   |
| 0.2  | 0.0    | 0.0   |
| 0.4  | 1.0    | 2.3   |
| 0.6  | 2.0    | 2.5   |
| 0.8  | 3.5    | 2.6   |
| 1.0  | 0.0    | 0.0   |
</details>

(b)

![](images/2074ba5ce8c36c360b293bcfe734b255ddcfc53f5e4b61aa068aa69c9a7fc531.jpg)

<details>
<summary>line</summary>

| r/a | n_e |
| --- | --- |
| 0.0 | 6.8 |
| 0.2 | 6.8 |
| 0.4 | 6.2 |
| 0.6 | 5.2 |
| 0.8 | 3.8 |
| 1.0 | 3.8 |
</details>

（c）

![](images/35c8b037ef18c4923df605ecaf322ce4c2bd8d5556f741c8e359509d4169200e.jpg)

<details>
<summary>line</summary>

| r/a  | a/L_ne |
| ---- | ------ |
| 0.0  | 0.0    |
| 0.2  | 0.0    |
| 0.4  | 0.6    |
| 0.6  | 1.0    |
| 0.8  | 1.3    |
| 1.0  | 0.0    |
</details>

(d）  
FIG. 6. Radial profiles for the DIII-D discharge #101391. Radial profiles from the GTC for the following equilibrium quantities: (a) electron and ion temperature, (b) electron and ion temperature gradient, (c) electron density, and (d) electron density gradient.

![](images/98acd9d2e3ff3babf3b16f37e883afcaab0b09fe28f3dcbfab270521d6f7460f.jpg)

<details>
<summary>text_image</summary>

uniform loading
T(r) or n(r)
r
(a)
</details>

![](images/8f6c6137e8114d892e8dc804373c9496ae38ad6b1ca28fb8d1802d68d2ec25be.jpg)

<details>
<summary>line</summary>

| r    | dlnT(r)/dr or dlnn(r)/dr |
| ---- | ------------------------ |
| 0    | 0                        |
| peak | uniform loading          |
| r    | 0                        |
</details>

![](images/5a727990c5b8c9ae007b9458a35a81dff9537b3e1efecd9ff619d960e27eb675.jpg)

<details>
<summary>line</summary>

| r     | T(r) or n(r) |
|-------|--------------|
| 0     | high         |
| r_ref | low          |
| >r_ref | <low         |
</details>

![](images/2c71773b0b4007c681b0a92bd700906629d5112c218ee7dd35ad6e9f1f989141.jpg)

<details>
<summary>line</summary>

| r    | dlnT(r)/dr or dlnn(r)/dr |
| ---- | ------------------------ |
| 0    | 0                        |
| peak | nonuniform loading      |
| r    | 0                        |
</details>

FIG. 7. Background plasma profile setting. Sketch of loading scheme of the background particle distribution in the GTC simulation: (a) and (b) uniform loading: uniform radial profiles for marker temperature and density with real/nonuniform temperature and density gradients to excite instability; (c) and (d) nonuniform loading: real/nonuniform radial profiles for marker temperature and density with real/ nonuniform temperature and density gradients to excite instability. For uniform loading, the temperature/density in (a) is set as the value at reference point $r = r _ { r e f }$ in (c).

The ion heat diffusivity is time-averaged during the nonlinear stage at each radial location, which gives the radial profile of the time-averaged ion heat diffusivity, as shown by the solid red line in Fig. 10. As a comparison, the ion heat diffusivity profile from the GYRO simulation is also represented by the dashed line in Fig. $1 0 . ^ { 2 6 }$ These two curves overlap each other very well, which provides good verification in the microturbulence simulation between the two different gyrokinetic codes.

![](images/2024b1d919102ce0bf35966c05fd86b9aff964ef1c34f9a4fceba50c39b6b617.jpg)

<details>
<summary>line</summary>

| time(μsec) | nonuni | nonuni pade | uniform |
| ---------- | ------ | ----------- | ------- |
| 0          | 0.0    | 0.0         | 0.0     |
| 25         | 8.0    | 7.5         | 8.0     |
| 50         | 4.0    | 3.5         | 4.0     |
| 75         | 8.5    | 8.0         | 8.5     |
| 100        | 7.0    | 6.5         | 7.0     |
| 125        | 8.0    | 7.5         | 8.0     |
| 150        | 7.5    | 7.0         | 7.5     |
</details>

FIG. 8. Time history of ion heat diffusivity. Time history of the ion heat diffusivity for three different cases. Uniform means uniform marker loading with improved four-point average method to solve gyrokinetic Poisson equation, nonuni means nonuniform marker loading with improved four-point average method, and nonuni pade means nonuniform marker loading with Pade approximation to solve gyrokinetic Poisson equation.

The results are then shown for the simulation that uses the Pade approximation to solve the gyrokinetic Poisson equation. The radial profiles of the time-averaged ion and electron heat diffusivity are shown by the dashed lines in Fig. 11. In this figure, the time-averaged ion and electron heat diffusivity from the improved four-point average method are also represented by the solid lines. These two different methods for solving the gyrokinetic equation provide approximately similar radial profiles for the ion and electron heat diffusivity. Therefore, either of these two methods would be applicable for a large aspect ratio tokamak. However, the four-point average method relies on the fact that the poloidal plane is very close to the perpendicular plane, which is valid only in the large aspect ratio tokamak. Therefore, the four-point average method might not be accurate for small aspect ratio tokamaks such as the NSTX, whereas the Pade approximation would remain applicable.

Next, we compare the radial profiles for the timeaveraged ion heat diffusivity for the two marker loading methods mentioned earlier. In Fig. 12, the solid line represents nonuniform loading and the dashed line stands for uniform loading. It can be seen that the ion heat diffusivity from uniform loading is larger on the inner side than that from nonuniform loading. However, on the outer side of the radius, the ion heat diffusivity for uniform loading is smaller. This phenomenon may be explained by the fact that on the inner side of the radius, the marker temperature and thus the ion gyroradius for nonuniform loading is larger than for uniform loading. Because of the stabilizing effect of the gyroaverage, i.e., the FLR effect, the linear drive and associated turbulent transport for nonuniform loading is smaller than for uniform loading on the inner side of the radius. The same argument could be applied to explain why the turbulent transport on the outer side is smaller for uniform loading than for nonuniform loading.

![](images/950b75b6efdd38cb159858375303e40c17c71a8dedb22efa444a1c47d7f3003f.jpg)  
FIG. 9. Three-dimensional contour of turbulence structure. Gyrokinetic simulation of the DIII-D discharge #101391 showing global mode structure in: (a) linear growth stage and (b) nonlinear stage.

![](images/29bc5d65583aa7c6e223cbfdbb83b714d6d34fc9249a53a384e1006a6a132b4c.jpg)

<details>
<summary>line</summary>

| r/a  | χ_i^gtc | χ_i^gyro |
|------|---------|----------|
| 0.0  | 0.0     | 0.0      |
| 0.2  | 0.0     | 0.0      |
| 0.4  | 8.0     | 7.5      |
| 0.6  | 12.5    | 12.0     |
| 0.8  | 9.0     | 8.5      |
| 1.0  | 0.0     | 0.0      |
</details>

FIG. 10. Radial profile of ion heat diffusivity. Comparison of radial profiles of ion heat diffusivity from the GTC and GYRO simulations.

# VI. SUMMARYAND DISCUSSION

In this paper, we extended the GTC code to import experimental profiles and magnetic geometry for the simulation of turbulent transport in general geometry using B-splines to interpolate the equilibrium data. A new Poisson solver based on flux coordinates and the finite difference scheme was designed and successfully implemented in the GTC, which can be used in conjunction with the Pade approximation to solve the gyrokinetic Poisson equation. This new Poisson solver could also be used for electromagnetic simulations. We also improved the conventional four-point average method to include higher-order global effects for the gyrokinetic Poisson equation. An electrostatic turbulence simulation was performed for the DIII-D discharge #101391 using these two different approaches for the gyrokinetic Poisson equation. The resultant turbulent transport levels were found to be consistent with each other. The radial profile of the heat diffusivity was compared with that from GYRO and good agreement was found. For the background marker loading, we developed and tested a nonuniform loading method and found only a small difference from the conventional uniform loading method for the volume-averaged turbulent transport. However, on the radial structure, there was a nontrivial difference between the different loading methods. This difference could be attributed to the stabilizing effect of the gyroaverage (FLR effect). The new algorithm for solving the Poisson equation using the flux coordinates could be used for electromagnetic simulations, where Ampere’s law has a similar Laplacian form. Another advantage of this new gyrokinetic Poisson solver is that it could be used to simulate small aspect ratio tokamaks, because the gyrokinetic Poisson equation is solved in the perpendicular plane rather than in the poloidal plane as in the conventional GTC simulation.

![](images/17c969f6fff95b85a19ff4e2e6a05b94883206a70b593762c99148d9bd92d290.jpg)

<details>
<summary>line</summary>

| r/a   | χ_i 4-ave | χ_i pade | χ_e 4-ave | χ_e pade |
|-------|-----------|----------|-----------|----------|
| 0.2   | 0.0       | 0.0      | 0.0       | 0.0      |
| 0.3   | 5.0       | 10.0     | 2.0       | 1.0      |
| 0.4   | 10.0      | 12.0     | 4.0       | 3.0      |
| 0.5   | 12.0      | 13.0     | 6.0       | 5.0      |
| 0.6   | 13.0      | 13.5     | 8.0       | 7.0      |
| 0.7   | 11.0      | 11.5     | 6.5       | 5.5      |
| 0.8   | 8.0       | 9.0      | 5.0       | 4.0      |
| 0.9   | 0.0       | 0.0      | 0.0       | 0.0      |
| 1.0   | 0.0       | 0.0      | 0.0       | 0.0      |
</details>

FIG. 11. Heat diffusivity radial profiles from four-point average method and Pade approximation. Time-averaged heat diffusivity radial profiles from four-point average (4-ave) method and Pade approximation.

![](images/506df7ac2df0cb3089890aea9fefeb40db7b9b03d71847cd71d3da2108cc3d21.jpg)

<details>
<summary>line</summary>

| r/a  | nonuni | uniform |
|------|--------|---------|
| 0.0  | 0.0    | 0.0     |
| 0.2  | 0.0    | 0.0     |
| 0.4  | 8.0    | 15.0    |
| 0.6  | 12.0   | 14.0    |
| 0.8  | 9.0    | 0.0     |
| 1.0  | 0.0    | 0.0     |
</details>

FIG. 12. Heat diffusivity radial profiles for the two methods of marker loading. Heat diffusivity radial profiles for the two different methods of marker loading. Uniform means uniform marker loading and nonuni means nonuniform marker loading.

# ACKNOWLEDGMENTS

This work was supported by the National Magnetic Confinement Fusion Science Program under Grant Nos. 2011GB105001, 2015GB110000, and 2013GB111000, China NSFC under Grant No. 91130031, the Recruitment Program of Global Youth Experts, U.S. DOE SciDac GSEP centers. One of the authors (Y. Xiao) would like to thank R. Waltz for providing the DIII-D data, and C. Holland and D. Liu for useful discussions.

# APPENDIX A: B-SPLINE INTERPOLATION

Generally, two classes of function are involved in describing the magnetic geometry and plasma profiles in axisymmetric systems such as tokamaks: a 1D function f ðwÞ and a 2D function. For the 1D function f ðwÞ, such as the ion temperature profile $T _ { i } ( \boldsymbol { \psi } )$ and toroidal current $g ( \psi )$ , we can use the following B-spline representation:

$$
f (\psi) = f (1, i) + f (2, i) h + f (3, i) h ^ {2}, \tag {A1}
$$

where $\psi _ { i } \leq \psi < \psi _ { i + 1 } , h = \psi _ { i + 1 } - \psi _ { i } , i = 0 , 1 , . . . , N ,$ , and $f ( 1 , i ) = f ( \psi _ { i } )$ . Here, we assume uniform grid size in the radial direction. The coefficients f ð2; iÞ and $f ( 3 , i )$ can be calculated from f ð1; iÞ. Using the zeroth and first-order continuous conditions for the 1D function f ðwÞ

$$
f (x _ {i} + h) = f (x _ {i + 1}), f ^ {\prime} (x _ {i} + h) = f ^ {\prime} (x _ {i + 1}), \tag {A2}
$$

we find that

$$
f (1, i + 1) = f (1, i) + f (2, i) h + f (3, h) h ^ {2}, \tag {A3}
$$

$$
f (2, i + 1) = f (2, i) + 2 f (3, i) h. \tag {A4}
$$

The preceding two iterative equations are used to obtain the B-spline coefficients: f ð2; iÞ and $f ( 3 , i )$ . However, the two initial values of f ð2; 1Þ and f ð3; 1Þ remain to be determined, which it relies on the specific features of the 1D function $f ( \psi )$ around the initial point $\psi _ { 0 } .$ . When $\psi \to \psi _ { 0 }$ , there are four relevant cases to be considered.

Case 1: $f ( \psi ) = a + b \Delta \psi$ ; where $\Delta \psi \equiv \psi - \psi _ { 0 }$ . In this case, the coefficients f ð2; 1Þ and f ð3; 1Þ are found to be

$$
f (2, 1) = [ f (1, 2) - f (1, 1) ] / h \tag {A5}
$$

and

$$
f (3, 1) = 0. \tag {A6}
$$

Case $2 \colon f ( \psi ) = a + b \Delta \psi ^ { 2 }$ , in which the coefficients f ð2; 1Þ and f ð3; 1Þ are found to be

$$
f (2, 1) = 0 \tag {A7}
$$

and

$$
f (3, 1) = [ f (1, 2) - f (1, 1) ] / h ^ {2}. \tag {A8}
$$

Case $3 { : } f ( \psi ) = a + b \Delta \psi + c \Delta \psi ^ { 2 }$ , in which the coefficients f ð2; 1Þ and f ð3; 1Þ are found to be

$$
f (2, 1) = [ 4 f (1, 2) - f (1, 3) - 3 f (1, 1) ] / (2 h) \tag {A9}
$$

and

$$
f (3, 1) = [ f (1, 2) - f (1, 1) - f (2, 1) h ] / h ^ {2}. \tag {A10}
$$

Case 4: $f ( x ) = a + b { \sqrt { \Delta \psi } } + c \Delta \psi$ . This case needs special care to find a smooth f ð1; iÞ and the iteration equations become

$$
f (2, i) = - f (2, i - 1) + 2 [ f (1, i) - f (1, i - 1) ] / h, \tag {A11}
$$

$$
f (1, i + 1) = f (2, i) / (2 h) + f (1, i + 2) / 4 + 3 f (1, i) / 4, \tag {A12}
$$

and

$$
f (3, i) = [ f (2, i + 1) - f (2, i) ] / 2 h. \tag {A13}
$$

To evolve the preceding equations, the initial coefficients f ð2; 1Þ and $f ( 3 , 1 )$ are found to be

$$
f (2, 1) = [ 2 f (1, 2) - f (1, 3) - f (1, 1) ] / \left[ (2 - \sqrt {2}) \sqrt {h} \right] \tag {A14}
$$

and

$$
f (3, 1) = \left[ f (1, 2) - f (1, 1) - f (2, 1) \sqrt {h} \right] / h, \tag {A15}
$$

and the initial coefficients f ð2; 2Þ and $f ( 3 , 2 )$ are found to be

$$
f (2, 2) = f (3, 1) + f (2, 1) / (2 \sqrt {h}) \tag {A16}
$$

and

$$
f (3, 2) = [ f (1, 3) - f (1, 2) - h f (2, 2) ] / h ^ {2}. \tag {A17}
$$

The end point also needs special treatment

$$
f (2, N - 1) = - f (2, N - 2) + 2 [ f (1, N - 1) - f (1, N - 2) ] / h. \tag {A18}
$$

We note that with the above settings, the inversion of these B-spline functions can also be obtained.

After constructing 1D B-splines, the derivative of the spline function can easily be found as

$$
f ^ {\prime} (\psi_ {i}) = f (2, i) + 2 h f (3, i). \tag {A19}
$$

This expression is useful for evaluating the temperature gradient $d T ( \psi ) / d \psi$ and density gradient $d n ( \psi ) / d \psi$ , which are the main instability drives for the microturbulence.

Once these 1D spline functions are constructed, we can proceed to construct the B-spline functions for one class of very useful 2D functions $\begin{array} { r } { f ( \psi , \theta ) = \sum _ { n } g _ { n } ( \psi ) h _ { n } ( \theta ) } \end{array}$ , which can be used to describe most tokamak equilibrium magnetic configurations. Each function $g _ { n } ( \psi )$ or $h _ { n } ( \theta )$ can be represented by the 1D B-splines, i.e., $g _ { n } ( \psi ) = g _ { n } ( i , 1 ) + g _ { n } ( i , 2 ) \Delta \psi$ $+ g _ { n } ( i , 3 ) \Delta \psi ^ { 2 }$ and $h _ { n } ( \psi ) = h _ { n } ( i , 1 ) + h _ { n } ( i , 2 ) \Delta \theta + h _ { n } ( i , 3 ) \Delta \theta ^ { 2 }$ . Then, the 2D function $f ( \psi , \theta )$ can be expressed by the following equation to the accuracy of the second order:

$$
\begin{array}{l} f (\psi , \theta) = f (1, i, j) + f (2, i, j) \Delta \psi + f (3, i, j) \Delta \psi^ {2} \\ + f (4, i, j) \Delta \theta + f (5, i, j) \Delta \psi \Delta \theta + f (6, i, j) \Delta \theta \Delta \psi^ {2} \\ + f (7, i, j) \Delta \theta^ {2} + f (8, i, j) \Delta \psi \Delta \theta^ {2} + f (9, i, j) \Delta \psi^ {2} \Delta \theta^ {2}, \tag {A20} \\ \end{array}
$$

where the coefficients $f ( m , i , j ) , m = 1 , . . . , 9$ , can be related by the spline coefficients $g _ { n } ( i , l )$ and $h _ { n } ( i , l )$ . The derivatives of $f ( \psi , \theta )$ on the grid points, to the accuracy of first order, can be found as

$$
\begin{array}{l} f _ {\psi} (\psi , \theta) = f (2, i, j) + f (5, i, j) \Delta \theta + f (8, i, j) \Delta \theta^ {2} \\ + 2 \Delta \psi [ f (3, i, j) + f (6, i, j) \Delta \theta + f (9, i, j) \Delta \theta^ {2} ], \tag {A21} \\ \end{array}
$$

$$
\begin{array}{l} f _ {\theta} (\psi , \theta) = f (4, i, j) + f (5, i, j) \Delta \psi + f (6, i, j) \Delta \psi^ {2} \\ + 2 \Delta \theta [ f (7, i, j) + f (8, i, j) \Delta \psi + f (9, i, j) \Delta \psi^ {2} ]. \tag {A22} \\ \end{array}
$$

These expressions are particularly useful for calculating relevant physical quantities such as $\partial B / \partial \psi$ and $\partial B / \partial \theta .$ , which will be used to compute the particle motion in the gyrokinetic simulation.

# APPENDIX B: EQUATION OF MOTION IN BOOZER COORDINATES

The original equation of motion in Boozer coordinates35 can be applied to the general magnetic geometry case. For completeness, we list these equations of motion implemented in the GTC for the electrostatic simulation

$$
\dot {\zeta} = \frac {\bar {\rho} _ {\parallel} \bar {B} ^ {2}}{\bar {D}} \left(q + \bar {\rho} _ {\parallel} \bar {I} ^ {\prime}\right) - \frac {1}{Z _ {\alpha}} \left(\bar {\mu} + \frac {Z _ {\alpha} {} ^ {2}}{\bar {m} _ {\alpha}} \bar {\rho} _ {\parallel} ^ {2} B\right) \frac {\bar {I}}{\bar {D}} \frac {\partial \bar {B}}{\partial \bar {\psi}} - \frac {\bar {I}}{\bar {D}} \frac {\partial \bar {\phi}}{\partial \bar {\psi}}, \tag {B1}
$$

$$
\dot {\theta} = \frac {\bar {\rho} _ {\parallel} \bar {B} ^ {2}}{\bar {D}} \left(1 - \bar {\rho} _ {\parallel} \bar {g} ^ {\prime}\right) + \frac {1}{Z _ {\alpha}} \left(\bar {\mu} + \frac {Z _ {\alpha} {} ^ {2}}{\bar {m} _ {\alpha}} \bar {\rho} _ {\parallel} ^ {2} \bar {B}\right) \frac {\bar {g}}{\bar {D}} \frac {\partial \bar {B}}{\partial \bar {\psi}} + \frac {\bar {g}}{\bar {D}} \frac {\partial \bar {\phi}}{\partial \bar {\psi}}, \tag {B2}
$$

$$
\begin{array}{l} \dot {\bar {\psi}} = - \frac {1}{Z _ {\alpha}} \frac {\bar {g}}{\bar {D}} \left(\bar {\mu} + \frac {Z _ {\alpha} ^ {2}}{\bar {m} _ {\alpha}} \bar {\rho} _ {\parallel} ^ {2} \bar {B}\right) \frac {\partial \bar {B}}{\partial \theta} \\ + \frac {1}{Z _ {\alpha}} \frac {\bar {I}}{\bar {D}} \left(\bar {\mu} + \frac {Z _ {\alpha} ^ {2}}{\bar {m} _ {\alpha}} \bar {\rho} _ {\parallel} ^ {2} \bar {B}\right) \frac {\partial \bar {B}}{\partial \zeta} + \frac {\bar {I}}{\bar {D}} \frac {\partial \bar {\phi}}{\partial \zeta} - \frac {\bar {g}}{\bar {D}} \frac {\partial \bar {\phi}}{\partial \bar {\psi}}, \tag {B3} \\ \end{array}
$$

$$
\begin{array}{l} \dot {\bar {\rho}} _ {\parallel} = - \frac {1}{Z _ {\alpha}} \frac {\left(1 - \bar {\rho} _ {\parallel} \bar {g} ^ {\prime}\right) \left(\bar {\mu} + \frac {Z _ {\alpha} {} ^ {2}}{\bar {m} _ {\alpha}} \bar {\rho} _ {\parallel} {} ^ {2} \bar {B}\right)}{\bar {D}} \frac {\partial \bar {B}}{\partial \theta} - \frac {\left(1 - \bar {\rho} _ {\parallel} \bar {g} ^ {\prime}\right)}{\bar {D}} \frac {\partial \bar {\phi}}{\partial \theta} \\ - \frac {\left(\bar {q} + \bar {\rho} _ {\parallel} \bar {I} ^ {\prime}\right)}{\bar {D}} \frac {\partial \bar {\phi}}{\partial \zeta} - \frac {1}{Z _ {\alpha}} \frac {\left(q + \bar {\rho} _ {\parallel} \bar {I} ^ {\prime}\right) \left(\bar {\mu} + \frac {Z _ {\alpha} {} ^ {2}}{m _ {\alpha}} \bar {\rho} _ {\parallel} {} ^ {2} \bar {B}\right)}{\bar {D}} \frac {\partial \bar {B}}{\partial \zeta}. \tag {B4} \\ \end{array}
$$

This set of equations is based on a Hamiltonian principle with the guiding center Hamiltonian $H = \bar { \rho } _ { \parallel } ^ { ~ 2 } \bar { B } ^ { 2 } / 2 + \bar { \mu } \bar { B }$ $+ \bar { \phi }$ , which is suitable for determining the motion of the guiding centers of both ions and electrons. The physical quantities in the preceding equations are all normalized quantities: $\begin{array} { r } { \bar { \psi } = \frac { \psi } { B _ { 0 } R _ { 0 } { } ^ { 2 } } , \bar { \rho } _ { \parallel } = \frac { \bar { \nu } _ { \parallel } } { \Omega _ { z } } = \frac { \nu _ { \parallel } } { R _ { 0 } \Omega _ { z } } , ~ \bar { D } = \frac { 1 } { B _ { 0 } R _ { 0 } } ( q g + I } \end{array}$ ¼ wB0R02 ; q- k ¼ Xa $\begin{array} { r } { + \hat { \rho } _ { \parallel } ( g I ^ { \prime } - I g ^ { \prime } ) ) , \hat { I } = \frac { I } { B _ { 0 } R _ { 0 } } , \hat { I } ^ { \prime } = \frac { d \hat { I } } { d \hat { \psi } } , \hat { g } = \frac { g } { B _ { 0 } R _ { 0 } } , \hat { g } ^ { \prime } = \frac { d \hat { g } } { d \hat { \psi } } , \hat { m } _ { z } = } \end{array}$ 1 ¼ gB0R0 ; g-0 ¼ $\begin{array} { r } { \frac { m _ { \alpha } } { m _ { H } } , \bar { \phi } = \frac { e \langle \phi \rangle _ { \varphi } } { m _ { H } R _ { 0 } 2 \Omega _ { 0 } 2 } , } \end{array}$ , where $m _ { H }$ the hydrogen mass, $\begin{array} { r } { \Omega _ { 0 } = \frac { e B _ { 0 } } { m _ { H } c } } \end{array}$ is hydrogen gyrofrequency, $R _ { 0 }$ is the tokamak major radius, and $B _ { 0 }$ is the magnetic field at the magnetic axis. However, we note in Ref. 35 that this set of equations is normalized by the particle gyrofrequency $\begin{array} { r } { \Omega _ { \alpha } = \frac { Z _ { \alpha } e B _ { 0 } } { m _ { \alpha } c } } \end{array}$ . With some minor modifications, these equations of motion can also be used to push particles in the presence of electromagnetic perturbations.13,35

# APPENDIX C: DISCRETIZATION OF DIFFERENTIALOPERATOR ON THE GTC UNSTRUCTURED MESH

As the grid size in the $\theta _ { 0 }$ is uniform for each flux surface, we can apply a simple algorithm to discretize $\frac { \partial } { \partial \theta _ { 0 } }$ to second-order accuracy

![](images/9750c3711598e28b07a6cab8f79df3dec3f636125ded5dbba774aa8fb5c1d56c.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph TD
    A["(i-1,j' + 2)"] --> B["(i-1,j'' + 1)"]
    B --> C["(i-1,j' + 1)"]
    C --> D["(i+1,j' + 1)"]
    D --> E["(i+1,j' + 2)"]
    E --> F["(i+1,j' + 1)"]
    F --> G["(i+1,j*)"]
    G --> H["(i+1,j')"]
    H --> I["(i+1,j')"]
    I --> J["(i+1,j'')"]
    J --> K["(i+1,j' - 1)"]
    K --> L["(i-1,j' - 1)"]
    L --> M["(i-1,j'')"]
    M --> N["(i-1,j*)"]
    N --> O["(i-1,j' + 1)"]
    O --> P["(i-1,j'' + 2)"]
    P --> Q["(i-1,j' + 2)"]
    Q --> R["(i+1,j' + 2)"]
    R --> S["(i+1,j' + 1)"]
    S --> T["(i+1,j*)"]
    T --> U["(i+1,j*)"]
```
</details>

FIG. 13. Laplacian discretization. Discretization of Laplacian at mesh point $( i , j )$ involves an additional 10 points around it.

$$
\left(\frac {\partial f}{\partial \theta_ {0}}\right) _ {i, j} = \frac {f _ {i , j + 1} - f _ {i , j - 1}}{2 (\Delta \theta_ {0}) _ {i}}, \tag {C1}
$$

where i is the index label for w and j is the index label for $\theta _ { 0 }$ , as shown in Fig. 13.

Then, we discretize $\textstyle { \frac { \partial } { \partial { \psi } } }$ to obtain

$$
\left(\frac {\partial f}{\partial \psi}\right) _ {i, j} = w _ {2} \frac {f _ {i + 1 , j *} - f _ {i , j}}{h _ {2}} + w _ {1} \frac {f _ {i , j} - f _ {i - 1 , j *}}{h _ {1}}, \tag {C2}
$$

with $h _ { 1 } = \psi _ { i } - \psi _ { i - 1 } $ , $h _ { 2 } = \psi _ { i + 1 } - \psi _ { i }$ and $w _ { 2 } = h _ { 1 } /$ $( h _ { 1 } + h _ { 2 } ) , w _ { 1 } = h _ { 2 } / ( h _ { 1 } + h _ { 2 } )$ . The value of $f _ { i + 1 , j ^ { * } }$ can be evaluated using the neighboring four points on the same flux surface $\psi _ { i + 1 }$ , as shown in Fig. 13, to second-order accuracy

$$
\begin{array}{l} f _ {i + 1, j *} = w _ {i + 1} f _ {i + 1, j ^ {\prime} + 1} + \lambda_ {i + 1} f _ {i + 1, j ^ {\prime}} + \frac {\lambda_ {i + 1} w _ {i + 1}}{2} \\ \left[ w _ {i + 1} f _ {i + 1, j ^ {\prime} + 1} + \lambda_ {i + 1} f _ {i + 1, j ^ {\prime}} - \frac {1}{3} (1 + w _ {i + 1}) f _ {i + 1, j ^ {\prime} + 2} \right. \\ \left. - \frac {1}{3} (1 - \lambda_ {i + 1}) f _ {i + 1, j ^ {\prime} - 1} \right], \tag {C3} \\ \end{array}
$$

where $w _ { i + 1 } = ( \theta - \theta _ { i + 1 , j ^ { \prime } } ) / \Delta \theta _ { i + 1 }$ and $\lambda _ { i + 1 } = 1 - w _ { i + 1 }$ . A similar expression can be found for the value $f _ { i - 1 , j ^ { * } }$ .

We continue to discretize $\frac { \partial ^ { 2 } } { \partial \theta _ { 0 } \partial \psi }$ to obtain

$$
\begin{array}{l} \left(\frac {\partial^ {2} f}{\partial \theta_ {0} \partial \psi}\right) _ {i, j} = \left(\frac {w _ {1}}{h _ {1}} - \frac {w _ {2}}{h _ {2}}\right) \frac {f _ {i , j + 1} - f _ {i , j - 1}}{2 \Delta \theta_ {i}} + \frac {w _ {2}}{h _ {2}} \frac {\partial f _ {i + 1 , j ^ {*}}}{\partial \theta_ {0}} \\ - \frac {w _ {2}}{h _ {2}} \frac {\partial f _ {i - 1 , j ^ {*}}}{\partial \theta_ {0}}. \tag {C4} \\ \end{array}
$$

Using the four neighboring points in the same flux surface, we can obtain

$$
\begin{array}{l} \frac {\partial f _ {i + 1 , j ^ {*}}}{\partial \theta_ {0}} = \frac {1}{2 \Delta \theta_ {i + 1}} \left[ \lambda_ {i + 1} (f _ {i + 1, j ^ {\prime} + 1} - f _ {i + 1, j ^ {\prime} - 1}) \right. \\ + w _ {i + 1} (f _ {i + 1, j ^ {\prime} + 2} - f _ {i + 1, j ^ {\prime}}) + \frac {1}{3} (1 + 3 \lambda_ {i + 1} w _ {i + 1}) \\ \left. \times \left(f _ {i + 1, j ^ {\prime} - 1} - 3 f _ {i + 1, j ^ {\prime}} + 3 f _ {i + 1, j ^ {\prime} + 1} - f _ {i + 1, j ^ {\prime} + 2}\right) \right]. \tag {C5} \\ \end{array}
$$

Similar expressiowith the operator $\textstyle { \frac { \partial ^ { 2 } } { \partial \psi ^ { 2 } } }$ can be written for @fiþ1; j  . Finally, we deal $\frac { \partial f _ { i + 1 , j ^ { * } } } { \partial \theta _ { 0 } }$

$$
\left(\frac {\partial^ {2} f}{\partial \psi^ {2}}\right) _ {i, j} = \frac {2}{h _ {1} h _ {2}} (w _ {1} f _ {i - 1, j ^ {*}} + w _ {2} f _ {i + 1, j ^ {*}} - f _ {i, j}), \tag {C6}
$$

where $f _ { i + 1 , j ^ { * } }$ can be evaluated by the four-point interpolation using Eq. (C3). A similar expression can be found for $f _ { i - 1 , j ^ { * } }$ .

# APPENDIX D: CONVENTION ISSUES FOR THE GTC AND GYRO

The DIII-D discharge #101391 serves as a concrete example to discuss the differences between the GTC and GYRO. The GTC can create an analytic equilibrium based on a circular cross-sectional model or input a numerical equilibrium from EFIT data; the latter is usually used for precise comparison of experiments. All figures relating to the DIII-D discharge #101391 in this paper are taken from the GTC’s output data and then translated to the GYRO convention if necessary. As shown in Fig. 14, each flux surface represents a particular value of the poloidal flux function $\psi = \psi ( R , Z )$ . The center of each flux surface w has the coordinates $( R _ { 0 } , Z _ { 0 } )$ Þ, where $Z _ { 0 } \equiv  \oint d Z R Z / \oint d Z R$ and $R _ { 0 } \equiv$ $( R _ { + } - R _ { - } ) / 2$ with R and $R _ { + }$ being the intersection points of the flux surface and the horizontal line $Z = Z _ { 0 }$ . As shown by Fig. 14(a), the levitation of the flux surface center $Z _ { 0 }$ is negligibly small for all flux surfaces. Starting from the flux surface center, we can define a set of new coordinates $( r , \theta )$ , as shown in Fig. 15, which leads to $R _ { + } = R _ { 0 } + r ( \psi , \theta = 0 )$ ; $R _ { - } = R _ { 0 } - r ( \psi , \theta = \pi )$ . Then, on the flux surface w, the effective radius in the GTC is set as $r \equiv r ( \psi , \theta = 0 )$ $= R _ { + } - R _ { 0 }$ , which becomes a flux surface function. In the GYRO code, the effective radius $r _ { g }$ is defined slightly differently, i.e., $r _ { g } \equiv [ r ( \psi , \theta = 0 ) \ + r ( \psi , \theta = \pi ) ] / 2 = ( R _ { + } - R _ { - } ) / 2$ . The effective radiuses $r _ { g t c }$ and $r _ { g y r o }$ are shown in Fig. 14(c) to vary with poloidal flux w. Another useful effective radial variable $\rho = \rho ( \psi )$ is also used in the GYRO code, which has the definition ${ \psi _ { T } } = { B _ { 0 } } \rho ^ { 2 } / 2$ , where $B _ { 0 }$ is the magnetic field at the magnetic axis. The toroidal magnetic flux $\psi _ { T }$ is related to the poloidal magnetic flux w by $d \psi _ { T } / d \psi = q ( \psi )$ , where q is the safety factor. The quantity $\rho d \rho / ( r _ { g } d r _ { g } )$ , as shown in Fig. 14(d) for DIII-D discharge #101391, is important for determininpoint, ized $\begin{array} { r } { \dot { B } _ { u n i t } = B _ { 0 } \frac { \rho d \rho } { r _ { o } d r _ { o } } . ^ { 2 5 } } \end{array}$ netic fieldRO conve, where erenceormal-, and $\rho _ { \ast } = \rho _ { s } / a .$ $\rho _ { s } = c _ { s } / \Omega _ { i } .$ $c _ { s } = \sqrt { T _ { e } / m _ { i } } .$ , and $\begin{array} { r } { \Omega _ { i } = \frac { q _ { i } B _ { u n i t } } { c m _ { i } } . } \end{array}$ . For the case of DIII-D discharge #101391, $R _ { 0 } ( 0 ) = 1 . 7 2 \mathrm { m }$ . According to Figs. 14 and $^ { 7 , }$ at the reference point $r _ { g y r o } / a = 0 . 6 0$ , $R _ { 0 } = 0 . 9 8 R _ { 0 } ( 0 )$ ¼ 1:69m. In Fig. 14, we see that $a = 0 . 3 6 2 R _ { 0 } ( 0 ) = 0 . 6 2 \mathrm { m }$ . We can obtain $T _ { e } = 1 . 2 \mathrm { k e v }$ at the reference point $r _ { g } / a$ ¼ 0:60 from Fig. 6(a). In this discharge, $B _ { 0 } { = } 2 . 1 0 6 T$ and at the reference point $B _ { u n i t } = 3 . 0 8 5 T$ . These parameters give $\rho _ { s } = 0 . 0 0 1 7 \mathrm { m }$ and then $\rho _ { s } / a = 0 . 0 0 2 7$ . This value is the same as in Ref. 26. For a better comparison, we list some key parameters in Table I for the GTC and $\mathrm { G Y R O } ^ { 2 5 , 2 6 }$ in the simulation of the DIII-D discharge #101391. As shown by Table I, the GTC parameters are very close to those of GYRO with some differences within only a few percent.

![](images/2ff26c236686c3b97be4a62db208aea56d72f729802d79ab558e34f75d61844c.jpg)

<details>
<summary>line</summary>

| ψ/ψ_w | Z_0 (x 10^4) |
|-------|--------------|
| 0.0   | -6.4         |
| 0.2   | -6.5         |
| 0.4   | -6.6         |
| 0.6   | -6.7         |
| 0.8   | -7.0         |
| 1.0   | -8.0         |
</details>

![](images/fdb00860ed796fb46f3cb837eac7b4c8f27d9be7e893e4f0652810ee45743a5e.jpg)

<details>
<summary>line</summary>

| ψ/ψ_w | R_o   |
|-------|-------|
| 0.0   | 1.000 |
| 0.1   | 0.998 |
| 0.2   | 0.996 |
| 0.3   | 0.994 |
| 0.4   | 0.992 |
| 0.5   | 0.990 |
| 0.6   | 0.988 |
| 0.7   | 0.986 |
| 0.8   | 0.984 |
| 0.9   | 0.982 |
| 1.0   | 0.980 |
</details>

![](images/46c8e91ce84a696eb0d51ac78370aa5482fe5eccc43c0bb48e90c1f61a0e1c67.jpg)

<details>
<summary>line</summary>

| ψ/ψ_W | effective radius (r) | effective radius (r_g) | effective radius (r(ψ,θ=0)) |
|-------|----------------------|------------------------|------------------------------|
| 0.0   | 0.05                 | 0.05                   | 0.05                         |
| 0.2   | 0.15                 | 0.15                   | 0.15                         |
| 0.4   | 0.22                 | 0.22                   | 0.22                         |
| 0.6   | 0.28                 | 0.28                   | 0.28                         |
| 0.8   | 0.32                 | 0.32                   | 0.32                         |
| 1.0   | 0.34                 | 0.34                   | 0.34                         |
</details>

（c）

![](images/670004246273baec1e8a52fb1d91f85327d28d15e2dd860e352fe336633803c6.jpg)

<details>
<summary>line</summary>

| r_g   | dp/dr_g |
|-------|---------|
| 0.00  | 1.15    |
| 0.05  | 1.16    |
| 0.10  | 1.17    |
| 0.15  | 1.20    |
| 0.20  | 1.25    |
| 0.25  | 1.35    |
| 0.30  | 1.45    |
| 0.35  | 1.60    |
| 0.37  | 1.75    |
| 0.38  | 1.80    |
</details>

FIG. 14. Radial coordinate conventions. In the case of the DIII-D discharge #101391: (a) $Z _ { 0 }$ in units of $R _ { 0 } ( 0 )$ varies with poloidal flux surface $\psi ; ( \mathsf { b } ) R _ { 0 }$ in units of $R _ { 0 } ( 0 )$ varies with poloidal flux surface w; (c) effective radius r (for ${ \mathrm { G T C } } ) , r _ { g }$ (for GYRO) and $r ( \psi , \theta = 0 )$ in unix surf $R _ { 0 } ( 0 )$ y withvaries $\frac { d \rho } { d r _ { g } }$ with $r _ { g }$ in units of $R _ { 0 } ( 0 ) { \mathrm { ; } }$ , which is used to calculate the effective magnetic field $B _ { u n i t } .$ .

The definition of heat diffusivity is another issue. The GTC employs heat flux $\vec { q }$ to compute heat diffusivity $\chi _ { g t c }$

$$
\vec {q} = \int d ^ {3} v \delta \vec {v} _ {E} \delta f \left(\frac {m v ^ {2}}{2} - \frac {3}{2} T\right), \tag {D1}
$$

$$
\chi_ {g t c} = \frac {\langle \vec {q} \cdot \nabla \psi \rangle}{n \langle | \nabla \psi | ^ {2} \rangle \frac {\partial T}{\partial \psi}}, \tag {D2}
$$

where the $\langle \rangle$ represent the flux surface average. However, the GYRO employs heat flux $\vec { Q }$ to compute heat diffusivity $\chi _ { g y r o }$

![](images/e262c1780b295e346cf3f21878ca783f2a579bbd4636ba48bf5bb63a52f4f138.jpg)

<details>
<summary>text_image</summary>

0.4
0.3
0.2
R
r
z
θ
R₀
R₊
-0.1
-0.2
-0.3
-0.4
-0.5
0.6
0.8
1.0
1.2
</details>

FIG. 15. Equilibrium flux surface for the DIII-D discharge # 101391. Equilibrium flux surface for the DIII-D discharge #101391 is demonstrated to show the coordinate definitions in the GTC and GYRO.

$$
\vec {Q} = \int d ^ {3} v \delta \vec {v} _ {E} \delta f \frac {m v ^ {2}}{2}, \tag {D3}
$$

$$
\chi_ {g y r o} = \frac {\langle \vec {Q} \cdot \nabla \psi \rangle}{n \langle | \nabla \psi | ^ {2} \rangle \frac {\partial T}{\partial \psi}}. \tag {D4}
$$

In principle, the symbol $\psi$ in Eqs. (D2) and (D4) could be any flux surface function such as $r _ { g t c } , r _ { g y r o } ,$ or $\rho .$ Here, the symbol $\psi$ refers specifically to the poloidal magnetic flux. The relationship between $\chi _ { g t c }$ and $\chi _ { g y r o }$ can be described by the following equation:

$$
\chi_ {g y r o} = \chi_ {g t c} + \frac {3}{2} \frac {T \partial n / \partial \psi}{n \partial T / \partial \psi} \frac {\langle \vec {\Gamma} \cdot \nabla \psi \rangle}{\langle | \nabla \psi | ^ {2} \rangle \partial n / \partial \psi}, \tag {D5}
$$

where the particle flux is defined as

$$
\vec {\Gamma} = \int d ^ {3} v \delta \vec {v} _ {E} \delta f. \tag {D6}
$$

TABLE I. Important equilibrium parameters at $r / a = 0 . 6$ for the DIII-D discharge #101391. The GYRO parameters are taken from Refs. 25 and 26. 

<table><tr><td></td><td>GTC</td><td>GYRO</td></tr><tr><td> $a$  (m)</td><td>0.62</td><td>0.63</td></tr><tr><td> $R_0$  (m)</td><td>1.69</td><td>1.69</td></tr><tr><td> $B_0$  (T)</td><td>2.11</td><td>2.1</td></tr><tr><td> $\rho *$ </td><td>0.0027</td><td>0.0026</td></tr><tr><td> $q$ </td><td>1.55</td><td>1.59</td></tr><tr><td> $T_e$  (kev)</td><td>1.28</td><td>1.25</td></tr><tr><td> $\chi_{GB}$  (m2/s)</td><td>1.14</td><td>1.02</td></tr></table>

1 E. J. Doyle, W. A. Houlberg, Y. Kamada, V. Mukhovatov, T. H. Osborne, A. Polevoi, G. Bateman, J. W. Connor, J. G. Cordey, T. Fujita, X. Garbet, T. S. Hahm, L. D. Horton, A. E. Hubbard, F. Imbeaux, F. Jenko, J. E. Kinsey, Y. Kishimoto, J. Li, T. C. Luce, Y. Martin, M. Ossipenko, V. Parail, A. Peeters, T. L. Rhodes, J. E. Rice, C. M. Roach, V. Rozhansky, F. Ryter, G. Saibene, R. Sartori, A. C. C. Sips, J. A. Snipes, M. Sugihara, E. J. Synakowski, H. Takenaga, T. Takizuka, K. Thomsen, M. R. Wade, and H. R. Wilson, ITPA Transport Physics Topical Group, ITPA Confinement Database and Modelling Topical Group and ITPA Pedestal and Edge Topical Group, “Plasma confinement and transport,” Nucl. Fusion 47(6), S18–S127 (2007).   
2 W. Horton, “Drift waves and transport,” Rev. Mod. Phys. 71(3), 735–778 (1999).   
3 J. Q. Li and Y. Kishimoto, “Gyrofluid simulation of ion-scale turbulence in tokamak plasmas,” Commun. Comput. Phys. 4(5), 1245–1257 (2008).   
4 D. W. Ross, W. M. Tang, and J. C. Adam, “Study of trapped electron instabilities driven by magnetic curvature drifts,” Phys. Fluids 20(4), 613–618 (1977).   
5 Z. Lin, T. S. Hahm, W. W. Lee, W. M. Tang, and R. B. White, “Turbulent transport reduction by zonal flows: Massively parallel simulations,” Science 281(5384), 1835–1837 (1998).   
6 A. M. Dimits, B. I. Cohen, W. M. Nevins, and D. E. Shumaker, “Parameter dependences of ion thermal transport due to toroidal ITG turbulence,” Nucl. Fusion 41(11), 1725–1732 (2001).   
7 Y. Xiao, P. J. Catto, and W. Dorland, “Effects of finite poloidal gyroradius, shaping, and collisions on the zonal flow residual,” Phys. Plasmas 14(5), 055910 (2007).   
8 Z. Lin, S. Ethier, T. S. Hahm, and W. M. Tang, “Size scaling of turbulent transport in magnetically confined plasmas,” Phys. Rev. Lett. 88(19), 195004 (2002).   
9 Y. Xiao and Z. Lin, “Convective motion in collisionless trapped electron mode turbulence,” Phys. Plasmas 18(11), 110703 (2011).   
10C. Holland, A. E. White, G. R. McKee, M. W. Shafer, J. Candy, R. E. Waltz, L. Schmitz, and G. R. Tynan, “Implementation and application of two synthetic diagnostics for validating simulations of core tokamak turbulence,” Phys. Plasmas 16(5), 052301 (2009).   
11T. L. Rhodes, C. Holland, S. P. Smith, A. E. White, K. H. Burrell, J. Candy, J. C. DeBoo, E. J. Doyle, J. C. Hillesheim, J. E. Kinsey, G. R. McKee, D. Mikkelsen, W. A. Peebles, C. C. Petty, R. Prater, S. Parker, Y. Chen, L. Schmitz, G. M. Staebler, R. E. Waltz, G. Wang, Z. Yan, and L. Zeng, “L-mode validation studies of gyrokinetic turbulence simulations via multiscale and multifield turbulence measurements on the DIII-D tokamak,” Nucl. Fusion 51(6), 063022 (2011).   
12C. Holland, L. Schmitz, T. L. Rhodes, W. A. Peebles, J. C. Hillesheim, G. Wang, L. Zeng, E. J. Doyle, S. P. Smith, R. Prater, K. H. Burrell, J. Candy, R. E. Waltz, J. E. Kinsey, G. M. Staebler, J. C. DeBoo, C. C. Petty, G. R. McKee, Z. Yan, and A. E. White, “Advances in validating gyrokinetic turbulence models against L- and H-mode plasmas,” Phys. Plasmas 18(5), 056113 (2011).   
13I. Holod, W. L. Zhang, Y. Xiao, and Z. Lin, “Electromagnetic formulation of global gyrokinetic particle simulation in toroidal geometry,” Phys. Plasmas 16(12), 122307 (2009).   
14W. Deng, Z. Lin, I. Holod, Z. Wang, Y. Xiao, and H. Zhang, “Linear properties of reversed shear Alfven eigenmodes in the DIII-D tokamak,” Nucl. Fusion 52(4), 043006 (2012).   
15D. A. Spong, E. M. Bass, W. Deng, W. W. Heidbrink, Z. Lin, B. Tobias, M. A. Van Zeeland, M. E. Austin, C. W. Domier, and N. C. Luhmann, Jr., “Verification and validation of linear gyrokinetic simulation of

Alfven eigenmodes in the DIII-D tokamak,” Phys. Plasmas 19(8), 082511 (2012).   
16Z. Wang, Z. Lin, I. Holod, W. W. Heidbrink, B. Tobias, M. Van Zeeland, and M. E. Austin, “Radial localization of toroidicity-induced Alfven eigenmodes,” Phys. Rev. Lett. 111(14), 145003 (2013).   
17D. P. Fulton, Z. Lin, I. Holod, and Y. Xiao, “Microturbulence in DIII-D tokamak pedestal. I. Electrostatic instabilities,” Phys. Plasmas 21(4), 042110 (2014).   
18J. McClenaghan, Z. Lin, I. Holod, and W. Deng, “Verification of gyrokinetic particle simulation of current-driven instability in fusion plasmas. I. Internal kink mode,” Phys Plasmas 21, 122519 (2014).   
19J. Bao, Z. Lin, A. Kuley, and Z. X. Lu, “Particle simulation of lower hybrid wave propagation in fusion plasmas,” Plasma Phys. Controlled Fusion 56, 95020 (2014).   
20Q. Ren, M. S. Chu, L. L. Lao, and R. Srinivasan, “High spatial resolution equilibrium reconstruction,” Plasma Phys. Controlled Fusion 53(9), 095009 (2011).   
21L. L. Lao, J. M. Greene, T. S. Wang, F. J. Helton, and E. M. Zawadzki, “3-dimensional toroidal equilibria and stability by a variational spectral method,” Phys. Fluids 28(3), 869–877 (1985).   
22S. P. Hirshman and J. C. Whitson, “Steepest-descent moment method for 3-dimensional magnetohydrodynamic equilibria,” Phys. Fluids 26(12), 3553–3568 (1983).   
23R. J. Goldston, D. C. McCune, H. H. Towner, S. L. Davis, R. J. Hawryluk, and G. L. Schmidt, “New techniques for calculating heat and particle source rates due to neutral beam injection in axisymmetric tokamaks,” J. Comput. Phys. 43(1), 61–78 (1981).   
24W. W. Lee, “Gyrokinetic particle simulation-model,” J. Comput. Phys. 72(1), 243–269 (1987).   
25R. E. Waltz, J. Candy, and M. Fahey, “Coupled ion temperature gradient and trapped electron mode to electron temperature gradient mode gyrokinetic simulations,” Phys. Plasmas 14(5), 056116 (2007).   
26J. Candy and R. E. Waltz, “Anomalous transport scaling in the DIII-D tokamak matched by supercomputer simulation,” Phys. Rev. Lett. 91(4), 045001 (2003).   
27T. S. Hahm, “Nonlinear gyrokinetic equations for tokamak microturbulence,” Phys. Fluids 31(9), 2670–2673 (1988).   
28Z. Lin, Y. Nishimura, Y. Xiao, I. Holod, W. L. Zhang, and L. Chen, “Global gyrokinetic particle simulations with kinetic electrons,” Plasma Phys. Controlled Fusion 49(12B), B163–B172 (2007).   
29S. E. Parker and W. W. Lee, “A fully nonlinear characteristic method for gyrokinetic simulation,” Phys. Fluids B 5(1), 77–86 (1993).   
30W. W. Lee, “Gyrokinetic approach in particle simulation,” Phys. Fluids 26(2), 556–562 (1983).   
31J. L. V. Lewandowski, G. Rewoldt, S. Ethier, W. W. Lee, and Z. Lin, “Global particle-in-cell simulations of microturbulence with kinetic electrons,” Phys. Plasmas 13(7), 072306 (2006).   
32Z. Lin and W. W. Lee, “Method for solving the gyrokinetic Poisson equation in general geometry,” Phys. Rev. E 52(5), 5646–5652 (1995).   
33H. S. Zhang and Z. Lin, “Trapped electron damping of geodesic acoustic mode,” Phys. Plasmas 17(7), 072502 (2010).   
34S. Balay, S. Abhyankar, M. F. Adams, J. Brown, P. Brune, K. Buschelman, V. Eijkhout, W. D. Gropp, D. Kaushik, M. G. Knepley, L. C. McInnes, K. Rupp, B. F. Smith, and H. Zhang, PETSc Web page, 2014; Available from: http://www.mcs.anl.gov/petsc.   
35R. B. White and M. S. Chance, “Hamiltonian guiding center drift orbit calculation for plasmas of arbitrary cross-section,” Phys. Fluids 27(10), 2455–2467 (1984).