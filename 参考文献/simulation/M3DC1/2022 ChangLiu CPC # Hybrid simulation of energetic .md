# Hybrid simulation of energetic particles interacting withmagnetohydrodynamics using a slow manifold algorithm and GPUacceleration ✩

![](images/9b419ac785d22dbcb45a830a2c10fa2bc60468d4173982e55e62edeb1e21d1f0.jpg)


Chang Liu a,∗, Stephen C. Jardin a, Hong Qin a, Jianyuan Xiao b, Nathaniel M. Ferraro a,Joshua Breslau a

a Princeton Plasma Physics Laboratory, Princeton, NJ, 08540, USA

b University of Science and Technology of China, Hefei, 230026, China

# a r t i c l e i n f o

Article history:

Received 2 August 2021

Received in revised form 22 January 2022

Accepted 10 February 2022

Available online 18 February 2022

Keywords:

Plasma physics

Magnetohydrodynamics

Energetic particle

Slow manifold

GPU acceleration

# a b s t r a c t

The hybrid method combining particle-in-cell and magnetohydrodynamics can be used to studythe interaction between energetic particles and global plasma modes. In this paper we introducethe M3D-C1-K code, which is developed based on the M3D-C1 finite element code solving themagnetohydrodynamics equations, with a newly developed kinetic module simulating energetic particles.The particle pushing is done using a new algorithm by applying the Boris pusher to the classical Pauliparticles to simulate the slow-manifold of particle orbits, with long-term accuracy and fidelity. Theparticle pushing can be accelerated using GPUs with a significant speedup. The moments of the particlesare calculated using the δ f method, and are coupled into the magnetohydrodynamics simulation throughpressure or current coupling schemes. Several linear simulations of magnetohydrodynamics modes drivenby energetic particles have been conducted using M3D-C1-K with the δ f method, including fishbone,toroidal Alfvén eigenmodes and reversed shear Alfvén eigenmodes. Good agreement with previous resultsfrom other eigenvalue, kinetic and hybrid codes have been achieved.

© 2022 Elsevier B.V. All rights reserved.

# 1. Introduction

The physics of enegetic particles (EPs) is an important areaof plasma physics and their confinement is critical to the suc-cess of International Thermonuclear Experimental Reactor (ITER)and future fusion reactors. EPs can interact with the bulk plasmaand drive magnetohydrodynamics (MHD) instabilities, which cancause significant transport of EPs. These physics problems mustbe simulated comprehensively as there are strong kinetic effectsassociated with EPs. A widely used strategy to study EPs is the hy-brid simulation, which combines the particle-in-cell (PIC) and theMHD simulations. In this method, EPs are described with mark-ers carrying density and momentum, and are pushed followingthe equation of motion of the EPs with the electromagnetic fieldsfrom the MHD simulations. The moments of EPs are calculated us-ing the obtained distribution function, where the δ f method canbe used to reduce the noise. The moments are then coupled intothe MHD equations, which characterizes the energy and momen-

tum exchange between the EPs and the bulk plasmas. With sucha coupling scheme in the simulation, when the motion of EPs isin resonance with some MHD modes, the EP distribution can besignificantly altered near the resonance region and can give strongfeedback to the modes. Compared to fully kinetic simulations inwhich both the EPs and the bulk plasmas are described using par-ticles, the hybrid approach can save substantial simulation timewhile still keeping the essential physics related to EP-MHD inter-action.

In most of the previously developed hybrid simulation codes,including MEGA [1], M3D-K [2], NIMROD [3], JOREK [4], XTOR-K[5], HMGC [6], and CLT-K [7], particle pushing is done followingthe guiding center equations of motion in order to reduce theparticle phase space dimension and allow the usage of timestepslarger than the gyro period. It has been observed [8] that advanc-ing guiding center equations using explicit integration methodslike the Runge-Kutta method can lead to breakdown of energy andmomentum conservation and large deviation of particle orbits forlong time simulations due to the accumulation of numerical er-ror. Recently, a series of methods for pushing the slow manifold ofmagnetized particles have been developed [9]. In those methods,the mirror force was treated as an additional conservative force,which enabled people to use full orbit particle pushing algorithmslike the Boris algorithm with timesteps larger than the gyro pe-riod while still keeping the simplicity and the structure preservingproperty of the algorithm.

In order to perform long time hybrid simulations to study thephysics of EPs, we have developed a new hybrid code M3D-C1-K,in which we have implemented one of the slow manifold algo-rithms introduced in [9], whose essence is to use the Boris algo-rithm to push the slow manifold of classical Pauli particle orbits.The code is based on the M3D-C1 code [10], which solves theMHD equations as an initial value problem using high order 3Dfinite elements. The code can do both linear and nonlinear simula-tions, and the MHD equations can be integrated using fully implicitor semi-implicit methods [11]. The particle pushing is developedwith particle based parallelization, and can run on graphics pro-cessing units (GPUs) with significant speedup compared to runningon central processing units (CPUs). In addition to particle pushing,M3D-C1-K also includes the calculation of the particle distributionfunction evolution using the $\delta f$ method, and the particle weightis used to calculate the perturbed moments. The moments of theparticle distribution function are coupled with the MHD equationsusing one of two schemes, pressure coupling or current coupling,which utilize different orders of moments but are physically equiv-alent. This new code has been tested with a number of linearsimulation problems including the excitation of Alfvén eigenmodesand fishbone modes, and the results agree well with those of othercodes. Compares to the previous kinetic-MHD codes, M3D-C1-Kis better optimized for heterogeneous CPU+GPU computing and issuitable for simulation of long-time nonlinear MHD phenomena in-volving kinetic effects.

This paper is organized as follows: in Sec. 2 we introduce thenew slow manifold Boris algorithm used in this code, including atest run showing its conservation property. In Sec. 3 we introducethe δ f method and how we calculate the particle weights thatare used for deposition. In Sec. 4 we discuss the pressure couplingand current coupling schemes and how they are implemented inM3D-C1-K. In Sec. 5 we show how the code utilizes GPUs to real-ize particle based parallelization, and how the data is transferredbetween CPUs and GPUs. We also present a comparison of the par-ticle pushing code running on CPUs and GPUs. In Sec. 6, we show aseries of simulation results using this new code, and a comparisonwith results from other codes. In Sec. 7 we conclude.

# 2. Particle pushing with slow manifold algorithm

In M3D-C1-K, a hybrid model is utilized to simulate the physicsof the bulk plasma and the EPs. The bulk plasma is describedby the MHD equations which are solved using the finite elementmethod. EPs are represented by markers and advanced using theparticles’ equations of motion, which are calculated using the elec-tromagnetic field information obtained from the MHD equations.Then the EP information is coupled back into the MHD equationsby depositing moment information onto the finite element mesh.This is similar to a PIC simulation. The difference between this andfully kinetic or gyrokinetic PIC simulation is that in a fully kineticsimulation, particle density and current are used in the Poisson’sequation and the Ampere’s law to calculate the electromagneticfields. But in a hybrid model we use the pressure or current fromthe EPs and insert them into the MHD equations.

In previously developed hybrid codes like M3D-K [2] and NIM-ROD [3], the orbits of marker particles follow the drift or gyrokinetic equations. For example, the particles’ equations of motionimplemented in M3D-K can be written as

$$
\frac {d \mathbf {X}}{d t} = \frac {1}{B ^ {\star}} \left[ v _ {\parallel} \mathbf {B} ^ {\star} - \mathbf {b} \times \left(\mathbf {E} - \frac {\mu}{q} \nabla B\right) \right], \tag {1}
$$

$$
m \frac {d v _ {\parallel}}{d t} = \frac {1}{B ^ {\star}} \mathbf {B} ^ {\star} \cdot (q \mathbf {E} - \mu \nabla B), \tag {2}
$$

where

$$
\mathbf {B} ^ {\star} = \mathbf {B} + \frac {m v _ {\parallel}}{q} \nabla \times \mathbf {b}, \tag {3}
$$

$$
B ^ {\star} = \mathbf {B} ^ {\star} \cdot \mathbf {b}. \tag {4}
$$

Here E is the electric field, B is the magnetic field, $\mathbf { b } = \mathbf { B } / | B |$ is theunit vector in the direction of B, X is the guiding center location,$\nu _ { \parallel }$ is the parallel velocity, μ is the magnetic moment, and m andq are the mass and charge of particles.

The equations of motion are derived from a Lagrangian writtenin guiding center coordinates following the variational principle[12]. We can see that in this model, the gyro phase angle is anignorable coordinate which reduces the explicit phase space from6D to 5D. The timestep for calculating the equations of motioncan be chosen based on the particles’ drift motion, and can bemuch larger than the gyro period (2π /,  is the particle gyrofrequency) and can thus save considerable computation time.

The guiding center equations of motion can be calculated usingan explicit integration method like 4th order Runge-Kutta (RK4).Although RK4 minimizes the numerical error at every step, it hasbeen shown that the error can accumulate and lead to nonphysicalresults in long time simulations [8]. For example, for a collisionlessparticle moving in a static magnetic field in tokamak geometry,the toroidal angular momentum $\begin{array} { r } { ( P _ { \phi } = q \psi + m \nu _ { \parallel } R B _ { \phi } / B , } \end{array}$ ψ is thepoloidal field flux and $\phi$ is the toroidal direction) and kinetic en-ergy $( E = ( 1 / 2 ) m \nu _ { \parallel } ^ { 2 } + \mu B )$ will not be conserved if using RK4for particle pushing, leading to the particle orbit deviating fromits original drift motion surface [13]. This problem can be moreserious for particles with large parallel momentum such as ener-getic particles generated in fusion reactions or energetic electronssuch as runaway electrons. To resolve this problem, symplectic al-gorithms [8,14] and structure-preserving methods [15] have beendeveloped, which were designed to preserve physical Casimir in-variants when integrating the equations of motion.

In this regard, in M3D-C1-K, in addition to RK4 integrationof guiding center equations, we have implemented an alternativemethod for particle pushing, which is a volume-preserving slowmanifold Boris algorithm. The Boris algorithm has been widelyused for pushing particles in magnetic fields. It has been shownto have excellent long time accuracy [16]. Since it was developedfor integration of full orbits of magnetized particles, the timestepis chosen to be much smaller than the gyroperiod. However, ithas been shown [9] that by introducing a mirror force term whichbehaves like an effective electric force, one can use the Boris algo-rithm to calculate the slow manifold of a magnetized particle’s or-bit. Slow manifold provides a novel way to understand the conceptof “guiding center” that does not involve complicated coordinatetransformation or introduce non locality in phase space [17,18].The mirror force term will give the effect of the gradient drift,while the curvature drift will be given by the Boris algorithm it-self. The algorithm can be described as

$$
\frac {\mathbf {X} _ {l} - \mathbf {X} _ {l - 1}}{\Delta t} = \mathbf {V} _ {l - 1 / 2}, \tag {5}
$$

$$
\frac {m}{q} \frac {\mathbf {V} _ {l + 1 / 2} - \mathbf {V} _ {l - 1 / 2}}{\Delta t} = \mathbf {E} ^ {\dagger} (\mathbf {X} _ {l}) + \frac {\mathbf {V} _ {l + 1 / 2} + \mathbf {V} _ {l - 1 / 2}}{2} \times \mathbf {B} (\mathbf {X} _ {l}) \tag {6}
$$

where $\mathbf { E } ^ { \dagger } = \mathbf { E } - \mu \nabla B$ , and Xl and $\mathbf { V } _ { l - 1 / 2 }$ characterize the locationand velocity of the slow manifold at l and $l - 1 / 2$ timestep. ThoughEq. (6) looks like an implicit form with $\mathbf { { v } } _ { l + 1 / 2 }$ appearing on bothsides, it can be calculated explicitly as shown in [16].

As discussed in [9], by including the mirror force in $\mathbf { E } ^ { \dagger } ,$ , the al-gorithm can be used to push particles with timesteps larger than

2π $/ \Omega ,$ , as long as particles stay close to the slow manifold.1 Notethat in the Boris algorithm, X and V lie on different times with adifference of $1 / 2 \Delta t$ , which is like the leapfrog integration method.To bootstrap the Boris algorithm at the initial timestep, we use RK4to advance the guiding center equations of motion (Eqs. (1)–(4)from $\mathbf { X } _ { 0 }$ to $\mathbf { X } _ { 1 }$ , and then use $( { \bf X } _ { 1 } - { \bf X } _ { 0 } ) / \Delta t$ as $\mathbf { V } _ { 1 / 2 }$ , to ensures thatmarkers stay close to the slow manifold of particle motion.

To check the conservation property of the slow manifold Borisalgorithm, we did a test run to push particles in a static magneticfield without an electric field. The simulation is set up in a DIII-Dtokamak like geometry, with minor radius a = 0.67 m, major ra-dius $R = 1 . 6 7 ~ \mathrm { m }$ , and on-axis magnetic field $B = 2$ T. Two particleswere tested. One is a passing particle with $\nu _ { \parallel } = 2 . 4 \times 1 0 ^ { 6 }$ m/s and$\nu _ { \perp } = 7 \times 1 0 ^ { 5 }$ m/s. The other is a trapped particle with $\nu _ { \parallel } = 7 \times 1 0 ^ { 5 }$m/s and $\nu _ { \perp } = 2 . 4 \times 1 0 ^ { 6 }$ m/s. Both are initialized at the low fieldside. For the integration of the guiding center equations with RK4we use a timestep $\Delta t = 3 . 2 \times 1 0 ^ { - 7 } \ s \approx 5 / ( 2 \pi / \Omega )$ , and for the slowmanifold Boris algorithm we use a smaller timestep $\Delta t ^ { \prime } = 1 / 4 \Delta t$which gives a similar total computation time as RK4. Fig. 1 showsthe error of the particles’ toroidal angular momentum $P _ { \phi }$ and en-ergy E using the two methods. We can see that the numericalerror of RK4 will accumulate and reach a significant level for longtime simulation, while the error of the Boris algorithm is alwaysbounded. The Boris algorithm shows a better long time conserva-tion property for both $P _ { \phi }$ and E, especially for passing particleswith large $\nu _ { \parallel } .$ , though the benefit is only significant for long timesimulations $( t > 5 0 0 ~ \mathrm { m s } )$ . For short time simulations, the error ofRK4 is smaller as it is derived from a higher order integrationmethod.

The simulation result indicates that, though the conservativeproperty of the slow manifold Boris algorithm is more attractivefor long-time simulation, for most of the to-date kinetic-MHD sim-ulations with fast ions, this advantage is not significant. Neverthe-less, we have demonstrated [19] that for high-energy electron sim-ulation, the benefit can be more significant, and we will presentthis using M3D-C1-K in future publications. In addition, the slowmanifold Boris algorithm can give a speedup relative to RK4 whenused in M3D-C1-K, which will be discussed in Sec. 5.

# 3. δ f method and particle weight calculation

The moments of kinetic particles are calculated using their dis-tribution function. In order to reduce the numerical noise, we usethe $\delta f$ method to calculate the change of the EP distribution func-tion, meaning that for each marker, in addition to its coordinates,we also need to calculate the evolution of the value of $\delta f = f - f _ { 0 }$or particle weight $w = \delta f / f$ during the particle pushing. Here f0is the equilibrium EP distribution function. The $\delta f$ method can beapplied to linear simulations, or nonlinear simulations if the per-turbed quantities are not far from their equilibrium values. This isthe case, for example, in the Alfvén wave frequency chirping simu-lations. However, for nonlinear simulations with significant changeof quantities, there are no benefits to using this and a full-f methodshould be used instead.

The evolution of $\delta f$ can be written as

$$
\frac {d \delta f}{d t} = - \frac {d f _ {0}}{d t}, \tag {7}
$$

which is derived from the particle Vlasov equation $d f / d t = 0 .$ .Eq. (7) can also be written as the evolution of w as

$$
\frac {d w}{d t} = - (1 - w) \frac {1}{f _ {0}} \frac {d f _ {0}}{d t}. \tag {8}
$$

In the particle simulation the $d w / d t$ term represents the change ofparticle weight following its trajectory, and can be calculated dur-ing particle pushing. When doing linear simulations, the particletrajectory is calculated using the equilibrium field only. In addition,the $( 1 - w )$ term in Eq. (8) will be replaced by 1, so that Eq. (8)only includes linear terms. For nonlinear simulations, the particletrajectory calculation includes both the equilibrium and the per-turbed fields.

In the above equations, $d f _ { 0 } / d t$ represents the change of theequilibrium distribution by the perturbed fields, since $d f _ { 0 } / d t = 0$with the equilibrium fields only. Given that there is no electricfield in the equilibrium, $P _ { \phi } , ~ E$ and $\mu$ are constants of motion inthe absence of perturbations. The time derivative of $f _ { 0 }$ can thenbe written as

$$
\frac {d f _ {0}}{d t} = \frac {d P _ {\phi}}{d t} \frac {\partial f _ {0}}{\partial P _ {\phi}} + \frac {d E}{d t} \frac {\partial f _ {0}}{\partial E}, \tag {9}
$$

and $\partial f _ { 0 } / \partial P _ { \phi }$ and $\partial f _ { 0 } / \partial E$ can be calculated from the analyticalexpression of $f _ { 0 }$ using the chain rule. Here we assume μ will notchange with perturbed fields following the approximation of guid-ing center. Since $P _ { \phi }$ and E will only be changed by the perturbedfields, their time derivatives can be expressed as

$$
\frac {d P _ {\phi}}{d t} = \left(\frac {d \mathbf {X}}{d t}\right) _ {1} \cdot \nabla \psi + \left(\frac {d v _ {\parallel}}{d t}\right) _ {1} m R B _ {\phi} / B, \tag {10}
$$

$$
\frac {d E}{d t} = q \mathbf {v} \cdot \mathbf {E} _ {1} + \mu \frac {\partial B _ {1 \parallel}}{\partial t}. \tag {11}
$$

In a linear simulation, the $( \ldots ) _ { 1 }$ terms can be expressed as

$$
\left(\frac {d \mathbf {X}}{d t}\right) _ {1} = \frac {\mathbf {E} _ {1} \times \mathbf {B} _ {0}}{B _ {0} ^ {2}} + v _ {\parallel} \frac {\mathbf {B} _ {1}}{B _ {0}}, \tag {12}
$$

$$
\left(\frac {d v _ {\parallel}}{d t}\right) _ {1} = q \mathbf {E} \cdot \mathbf {B} / B - \mathbf {b} _ {0} \cdot \mu \nabla B _ {1 \parallel}, \tag {13}
$$

where $\mathbf { E } _ { 1 }$ and ${ \bf B } _ { 1 }$ are the perturbed electric and magnetic fields,and $B _ { 1 , \parallel } = \mathbf { b } _ { 0 } \cdot \mathbf { B } _ { 1 }$ . These equations are derived from guiding-center equations of motion, and are used in linear simulation toreduce numerical error. For a nonlinear simulation, $( d \mathbf { X } / d t ) _ { 1 }$ and$\left( d \nu _ { \parallel } / d t \right) _ { 1 }$ can be obtained by calculating the difference between$d \mathbf { X } / d t$ and $d \nu _ { \parallel } / d t$ from the Boris algorithm including all the per-turbed fields, with $( d \mathbf { X } / d t ) _ { 0 }$ and $( d \nu _ { \parallel } / d t ) _ { 0 }$ using only the equi-librium fields following the guiding center equation, in order toinclude all the nonlinear contributions. $\partial B _ { 1 \parallel } / \partial t$ and $\nabla B _ { 1 \parallel }$ are cal-culated similarly by taking the difference of the results with andwithout perturbed fields.

To include the finite Larmor radius (FLR) effect related tophysics on small spatial scales comparable to the gyroradius, onecan use orbit-averaged fields $\langle \mathbf { E } _ { 1 } \rangle , \langle \mathbf { B } _ { 1 } \rangle$ in the above equations toreplace the fields $\mathbf { E } _ { 1 } , \mathbf { B } _ { 1 }$ evaluated at the guiding center, like

$$
\begin{array}{l} \langle \mathbf {E} _ {1} \rangle (\mathbf {X}) = \frac {1}{2 \pi} \int \mathbf {E} _ {1} (x) \delta (\mathbf {x} - \mathbf {X} - \pmb {\rho} _ {L}) d \mathbf {x} d \theta , \\ \approx \frac {1}{4} \sum_ {j = 1} ^ {4} \mathbf {E} _ {1} \left(\mathbf {X} + \boldsymbol {\rho} _ {L, j}\right). \tag {14} \\ \end{array}
$$

Here ${ \pmb \rho } _ { L } = { \pmb v } _ { \perp } \times { \pmb b } / \Omega$ is the gyro radius vector, $\mathbf { v } _ { \perp }$ is the particle ve-locity perpendicular to the magnetic field calculated from $\mu ,$ and θis the gyro phase angle. The integration can be approximately cal-culated using the 4-point averaging scheme [20,21], where $\pmb { \rho } _ { L , j }$ are4 vectors with length $| \rho _ { L } |$ and are uniformly distributed in $\theta .$ Inaddition, for the $B _ { \parallel }$ terms associated with the particles’ magneticmoment, the gyroaverage should be taken at an effective Larmorradius $\pmb { \rho } _ { L } / \sqrt { 2 } ,$ , as discussed in [22]. These terms include the sec-ond term in Eq. (11) and the second term in Eq. (13), and themirror force term used in the calculation of the effective electricfield in the Boris algorithm when doing nonlinear simulation.

The calculation of the change in particle weights needs par-ticle’s v and x (required for field evaluation) at the same time.When pushing particles using the Boris algorithm, we take $\mathbf { v } _ { l } =$$\left( { \bf { v } } _ { l - 1 / 2 } + { \bf { v } } _ { l + 1 / 2 } \right) / 2$ , and use xl and $\mathbf { v } _ { l }$ in the integration of theweight equation.

After obtaining $\delta f$ or w, the moments can be calculated fromthem. The parallel and perpendicular pressure can be calculated as

$$
\begin{array}{l} \delta P _ {\parallel} (\mathbf {x}) = \int m v _ {\parallel} ^ {2} w f B ^ {*} d v _ {\parallel} d \mu d \theta , \\ \approx \sum_ {k} m v _ {\parallel} ^ {2} w _ {k} \frac {f _ {k}}{g _ {k}} B ^ {*} S \left(\mathbf {x} - \mathbf {x} _ {k}\right), \tag {15} \\ \end{array}
$$

$$
\delta P _ {\perp} (\mathbf {x}) = \int \mu B \left(w + \frac {B _ {1 \parallel}}{B _ {0}}\right) f B ^ {*} d v _ {\parallel} d \mu d \theta ,
$$

$$
= \sum_ {k} \mu B \left(w _ {k} + \frac {B _ {1 \parallel}}{B _ {0}}\right) \frac {f _ {k}}{g _ {k}} B ^ {*} S (\mathbf {x} - \mathbf {x} _ {k}). \tag {16}
$$

Here $\textstyle \sum _ { k }$ is the summation of all the particle markers, $B ^ { * }$ charac-terizes the phase space volume and is used as the Jacobian for thephase space integral, and S is the shape function used for particledeposition. In the calculation of $\delta P _ { \perp }$ the change of perpendicu-lar pressure due to the variation of $B _ { \parallel }$ is taken into account. Hereg represents the distribution of loaded makers, which depends onhow the markers are initialized. If the makers are initialized uni-formly in phase space, then $g = B ^ { * }$ and the summation shouldinclude f in the summation, or include an additional $f / g$ term inthe weight evolution equation like in M3D-K [2]. In M3D-C1-K, weinitialize the markers following the same distribution function $f _ { 0 }$using the Monte Carlo method in order to reduce the total numberof markers while keeping a low noise level. With this implemen-tation, the marker distribution will then follow the evolution of$B ^ { * } f$ during the simulation, and the $f / g$ term in the summationsof Eqs. (15) and (16) can be ignored.

Note that according to Eqs. (15) and (16) the change of integra-tion Jacobian $B ^ { * }$ can also affect the particle moments. For example,when affected by a compressing magnetic field $( \nabla \times \mathbf { E } \neq 0 )$ , theparticle distribution which is initially homogeneous in space andenergy can be compressed by the $\mathbf { E } \times \mathbf { B }$ velocities and form a gra-dient. This effect can be captured by the particle pushing since itis equivalent to solving a continuity equation as pointed out by[20], so that $g = B ^ { * } f$ can be kept. However, it cannot be capturedby the $d f _ { 0 } / d t$ term as there is no gradient in the initial particledistribution function. To address this issue, we can follow the dis-cussion in [23] and use $d = w + ( 1 - w ) B _ { 1 } ^ { * } / B ^ { * }$ to replace w inthe summation in Eqs. (15) and (16), which was also used in theM3D-K implementation. For a linear simulation, the definition ofd is $d = w + B _ { 1 } ^ { * } / B ^ { * }$ which only keeps the linear terms. Note thatwith this additional term and the $B _ { 1 \parallel } / B _ { 0 }$ term in Eq. (16), EPs canbehave like plasma with heat capacity ratio $\gamma = 2$ in the perpen-dicular direction.

In a finite-element representation, the summations in Eqs. (15)and (16) can be calculated using the Galerkin method to obtain theparticle pressure fields, by multiplying with a test function ν andintegrate in the elements. This can be written as

$$
\int \nu_ {i} \delta P _ {\parallel} J d \mathbf {x} = \sum_ {k} w _ {k} m v _ {k, \parallel} ^ {2} \int \nu_ {i} (\mathbf {x}) J (\mathbf {x}) S (\mathbf {x} - \mathbf {x} _ {k}) d \mathbf {x}, \tag {17}
$$

$$
\int \nu_ {i} \delta P _ {\perp} J d \mathbf {x} = \sum_ {k} w _ {k} \mu_ {k} B (\mathbf {x} _ {k}) \int \nu_ {i} (\mathbf {x}) J (\mathbf {x}) S (\mathbf {x} - \mathbf {x} _ {k}) d \mathbf {x}. \tag {18}
$$

The polynomial coefficients can be obtained by solving the massmatrix. If we take S as a δ-function, the integral can be re-duced and the whole calculation is significantly simplified. How-ever, since in M3D-C1 high order polynomials are used for thetest functions, the obtained pressure fields can be spiky. One canuse a different S like a tent function with a finite width to geta smoother result, but this means that we also need to use afinite-width shape function when evaluating the field at the parti-cle’s location to make the whole scheme self-consistent, which cancomplicate the particle pushing and slow down the computation.For the linear simulations discussed in Sec. $6 ,$ we use δ-function asthe particle shape function.

When performing simulations including the FLR effect, thepressure deposition should be calculated through pull-back trans-formation and follow the orbit average scheme with 4-point av-eraging. Tplaced by $1 / 4 \textstyle \sum _ { i = 1 } ^ { 4 } S \left( \mathbf { x } - \mathbf { X } _ { k } - { \pmb \rho } _ { i } \right)$ $S \left( \mathbf { x } - \mathbf { x } _ { k } \right)$ qs. (17) and (18) should be re-, which means that each parti-orbit. This implementation is consistent with the field evaluationin Eq. (14).

# 4. Coupling to MHD equations

In the calculation of the contribution of EPs to the MHD equa-tions, we assume that the density of energetic particles $\left( n _ { h } \right)$ issmall compared to the bulk ion density (n). In this case, the majorcontribution of EPs lies in the MHD momentum equation. Follow-ing different assumptions on the meaning of the MHD momentumequation, one can use either pressure coupling or current couplingschemes to represent this contribution.

If we assume that the MHD momentum equation describes thechange of total momentum including both the energetic particlesand the rest of the ions and electrons (bulk plasma), the terms re-lated to the EP momentum change and forces should be included.In that case, the MHD momentum equation can be written as

$$
\rho \left(\frac {\partial \mathbf {V}}{\partial t}\right) + \rho (\mathbf {V} \cdot \nabla \mathbf {V}) + \frac {\partial \mathbf {K} _ {h}}{\partial t} = \mathbf {J} \times \mathbf {B} - \nabla p - \nabla \cdot \mathbf {P} _ {h}, \tag {19}
$$

where $\rho$ is the bulk plasma density, V is the bulk plasma velocity.$\mathbf { J } = \nabla \times \mathbf { B }$ is the total current, $p$ is the bulk plasma pressure, and$\mathbf { P } _ { h } = P _ { \| } \mathbf { b } \mathbf { b } + P _ { \perp } \left( \mathbf { I } - \mathbf { b } \mathbf { b } \right)$ is the total EP pressure tensor. To use theresult of the $\delta f$ method, one can subtract the equilibrium forcebalance equation

$$
\mathbf {J} _ {0} \times \mathbf {B} _ {0} = \nabla p _ {0} + \nabla p _ {\mathrm{h} 0}, \tag {20}
$$

to only calculate the evolution of the perturbed field. Here weassume that the EP equilibrium pressure is isotropic.2 The momen-tum equation then becomes

$$
\begin{array}{l} \rho \left(\frac {\partial \mathbf {V}}{\partial t}\right) + \rho (\mathbf {V} \cdot \nabla \mathbf {V}) + \frac {\partial \mathbf {K} _ {h}}{\partial t} = \mathbf {J} _ {0} \times \mathbf {B} _ {1} + \mathbf {J} _ {1} \times \mathbf {B} _ {0} + \mathbf {J} _ {1} \times \mathbf {B} _ {1} \\ - \nabla \delta p - \nabla \cdot \delta \mathbf {P} _ {h}, \tag {21} \\ \end{array}
$$

where ${ \bf J } _ { 1 } = \nabla \times { \bf B } _ { 1 }$ and $\delta \mathbf { P } _ { h }$ is calculated from $\delta f$ like in Eqs. (15)and (16). This method is called “pressure coupling” and is imple-mented in M3D-K [2]. Note that in M3D-K, the $\partial { \bf K } _ { h } / \partial t$ term isignored assuming the EP momentum is small compared to the bulkmomentum.

If we assume that the MHD momentum equation describes themomentum change of bulk plasma only and does not include theEPs, then it should be instead written as

$$
\rho \left(\frac {\partial \mathbf {V}}{\partial t}\right) + (\mathbf {V} \cdot \nabla \mathbf {V}) = (\mathbf {J} - \mathbf {J} _ {h}) \times \mathbf {B} - \nabla p \tag {22}
$$

where ${ \bf J } _ { h }$ is the EP current, and ${ \bf J } - { \bf J } _ { h }$ is the current from thebulk plasma. Here EP is coupled into the MHD equation through${ \bf J } _ { h }$ rather than ${ \bf { P } } _ { h } .$ , therefore this method is called “current cou-pling”. Note that in this equation we do not include the electricforce on the bulk plasma −qnhE, which was present in the currentcoupling scheme in [24,25] due to the fact that the bulk plasmais non-neutral. The reason is that this term will cancel part of the${ \bf J } _ { h } \times { \bf B }$ term which is due to the $\mathbf { E } \times \mathbf { B }$ drift of EPs, since the $\mathbf { E } \times \mathbf { B }$drift will cause both ions and electron to move at the same veloc-ity with their currents canceling [26].

${ \bf J } _ { h }$ includes currents from the parallel motion $( J _ { h , \parallel } ) ,$ , the cur-rent due to the drift motion $\left( \mathbf { J } _ { h , D } \right)$ , and the magnetization cur-rent which is due to the gyro motion of EPs $\left( \mathbf { J } _ { h , M } \right)$ . The first twokinds of current can be calculated using the result of $d \mathbf { X } / d t$ fromthe guiding center equation of motion or the slow manifold Borismethod after pull-back transformation [27]. Note that $J _ { h , \| }$ will notcontribute to the $\mathbf { J } \times \mathbf { B }$ force in the momentum equation. Jh,M canbe calculated as [27]

$$
\begin{array}{l} \mathbf {J} _ {h, M} (x) = \int \dot {\boldsymbol {\rho}} \delta (\mathbf {X} + \boldsymbol {\rho} - \mathbf {x}) f B ^ {*} d ^ {3} \mathbf {X} d v _ {\parallel} d \mu d \theta , \\ = \nabla \times \mathbf {M}, \tag {23} \\ \end{array}
$$

where $\mathbf { M } = P _ { \perp } \mathbf { b } / B$ . If we take the drift kinetic limit and choose asimple representation of drift velocity including the curvature andgradient drifts,

$$
\mathbf {v} _ {D} = \frac {m v _ {\parallel} ^ {2}}{q B} \nabla \times \mathbf {b} + \frac {\mu}{q B} \mathbf {b} \times \nabla B, \tag {24}
$$

then ${ \bf J } _ { h } \times { \bf B }$ can be simplified as

$$
\mathbf {J} _ {h} \times \mathbf {B} = \left[ q \int \mathbf {v} _ {D} f d ^ {3} \mathbf {v} + \nabla \times \mathbf {M} \right] \times \mathbf {B},
$$

$$
= P _ {\parallel} \mathbf {b} \cdot \nabla \mathbf {b} - P _ {\perp} \nabla \ln B \times \mathbf {b} \times \mathbf {b} - \nabla \times \left(\frac {P _ {\perp}}{B} \mathbf {b}\right) \times \mathbf {B},
$$

$$
= \left[ \nabla P _ {\perp} + \nabla \cdot \left[ \left(P _ {\parallel} - P _ {\perp}\right) \mathbf {b b} \right] \right] \times \mathbf {b} \times \mathbf {b}, \tag {25}
$$

which is close to the $\nabla \cdot \mathbf { P } _ { h }$ term in the pressure coupling scheme,except that here the component parallel to b is eliminated by theb b operator. This means that we can use the result of $\mathbf { P } _ { \parallel }$ and${ \bf P } _ { \perp }$ calculated from Eqs. (15) and (16) for both pressure and cur-rent coupling schemes, rather than calculating ${ \bf J } _ { h }$ separately. Thestrategy for current coupling is the same as the method used inMEGA [1]. For simulation including FLR, this relationship is stillvalid as both ${ \bf J } _ { h }$ and ${ \bf P } _ { h }$ should be calculated by doing pull-backtransformation.

When doing a δ f simulation, one should subtract the equilib-rium force balance equation like in Eq. (21),

$$
\begin{array}{l} \rho \left(\frac {\partial \mathbf {V}}{\partial t}\right) + \rho (\mathbf {V} \cdot \nabla \mathbf {V}) = (\mathbf {J} _ {0} - \mathbf {J} _ {h 0}) \times \mathbf {B} _ {1} + (\mathbf {J} _ {1} - \delta \mathbf {J} _ {h}) \times (\mathbf {B} _ {0} + \mathbf {B} _ {1}) \\ - \nabla \delta p. \tag {26} \\ \end{array}
$$

The pressure terms in Eq. (25) should be replaced by $\delta P _ { \parallel }$ and $\delta P _ { \perp }$to give the result of $\delta { \bf J } _ { h } \times ( { \bf B } _ { 0 } + { \bf B } _ { 1 } )$ . Assuming that the equilibriumEP current Jh0 is perpendicular to B0 and satisfies the force balance$\mathbf { J } _ { h 0 } \times \mathbf { B } _ { 0 } = \nabla p _ { h 0 }$ , this force of ${ \bf J } _ { h , 0 } \times { \bf B } _ { 1 }$ can be written as

$$
\mathbf {J} _ {h, 0} \times \mathbf {B} _ {1} = \mathbf {b} _ {0} \frac {\mathbf {B} _ {1}}{B _ {0}} \cdot \nabla p _ {h 0}. \tag {27}
$$

This simplified current coupling scheme was also implemented inthe MEGA code [1].

Note that in the pressure coupling scheme in [25], only theperpendicular part of $\nabla \cdot \mathbf { P } _ { h }$ is added in the momentum equation,which is exactly the same as the result in Eq. (25) and is equiva-lent to the simplified current coupling scheme. The reason for onlyincluding the perpendicular part is that, assuming the perpendic-ular motion of both bulk plasma and EPs are dominated by $\mathbf { E } \times \mathbf { B }$drifts, then $\mathbf { K } _ { h }$ in the perpendicular direction is much smaller com-pared to $\rho \mathbf { v }$ as $n _ { h } \ll n$ and can be safely neglected. However, inthe parallel direction $\partial { \bf K } _ { h } / \partial t$ cannot be ignored, and the momen-tum evolution of the bulk plasma and EPs should be calculatedseparately. In the pressure coupling scheme implemented in M3D-C1-K, we still include all the components of the $\nabla \cdot \mathbf { P } _ { h }$ term andignore the $\partial { \bf K } _ { h } / \partial t$ in all directions to follow the implementationin M3D-K. We find that for all the simulations we have conducted,the two coupling schemes give almost the same results, with nodifference on numerical stability, which will be discussed in Sec. 6.These results indicate that the EP parallel momentum term doesnot affect much the final results in those cases.

# 5. GPU acceleration of particle pushing

The M3D-C1 code was developed using the distributed memoryparallelization model with Message Passing Interface (MPI). Thewhole 3D mesh is decomposed into the same number of subdo-mains as the number of CPU processes. Each process is responsiblefor calculating the elements of the MHD equation matrices forone subdomain, and only manages the memory of fields withinit. This is called “domain-based parallelization”. When developingthe particle pushing code for M3D-C1-K, we used a hybrid par-allelization model, which employs “particle-based parallelization”and “shared memory model” for particle pushing. We find that ifwe stuck with the domain-based model, the code would then needto take care of particles moving from one subdomain to another,which would involve frequent communication between differentprocesses or threads that can significantly slow down the com-putation. In the particle-based parallelization, each parallel threadtakes care of pushing one particle for several timesteps indepen-dent of other threads. The field information is duplicated across allthe GPUs. Therefore this model is suitable for large-scale parallelcomputing using GPUs. This strategy of particle-based paralleliza-tion is also used in many gyrokinetic codes like GTC [28] and GTS.

In the development of M3D-C1-K, we utilized GPUs to accel-erate particle pushing and particle weight calculation, which isthe most time-consuming part of the kinetic module. The particlepushing code is developed using OpenACC. OpenACC is a codingstandard similar to OpenMP, which provides a list of directives tohelp write parallel computing code and simplify data communi-cation operations between hosts and accelerator devices (such asGPUs). We also implement the multi-thread parallelization of par-ticle pushing on multi-core CPUs using OpenMP, so that the codecan run on just CPUs or with GPUs by setting compilation direc-tives. The calculation of the MHD equation finite element matrixand the matrix solving is still done by the M3D-C1 code usingCPUs.

In the implementation of particle-based parallelization, eachparticle pushing thread must have access to the electromagneticfield information in the whole mesh, so that the particle can moveto an arbitrary location in the mesh without performing extracommunication. This means that the field information must becollected from each CPU processes after the MHD calculation anduploaded to the shared memory of each GPU. For most modernGPUs, the memory is large enough to store the field information ofthe whole 3D mesh. The data collection on CPU processes is doneutilizing the MPI Shared Memory (SHM) model introduced in MPI-3, which can accelerate the communication between processes onthe same computation node. For communication between differentnodes, the classical message communication interface is used. Af-ter the pushing, the particle information needs to be downloadedfrom GPUs and distributed into the distributed memory of eachMPI processes. The data distribution work and the calculation of$P _ { \| }$ and $P _ { \perp }$ for pressure or current coupling is done using CPUs.

The fields and particles are evolved separately in M3D-C1-K.The field is evolved according to the MHD equations and is in-tegrated using the implicit or semi-implicit method [11]. In thesimulation we find that the MHD timestep is not limited by theCourant–Friedrichs–Lewy (CFL) condition just like in semi-implicitmethod, even if the EP calculation is explicit. This means that thesemi-implicit operator [29] is powerful enough to suppress the nu-merical instabilities brought by the explicit methods in particlepushing. The particle pushing and weight calculation are done be-tween the integral of two adjacent MHD timesteps. It has subcyclesfor particle pushing in order to increase the accuracy of particle or-bit calculation. The transfer of field information is done before thebeginning of the particle pushing subcycles, which can save timefor communication between CPUs and GPUs. During the subcycles,the fields are assumed to be static.

The performance benchmark of the particle pushing code inM3D-C1-K on CPUs and GPUs is shown in Fig. 2. After porting thecode to GPUs without any modification to the algorithm, we getabout 11 times speed up when pushing 16 million particles for 50steps using RK4. The benchmark was done on the Summit clusterusing four nodes. The CPU run utilizes 8 IBM POWER9 CPUs with22 SIMD Multi-Core (SMC) on each processor. The GPU run utilizes24 NVIDIA Tesla V100 GPUs. The simulation is set in a 3D meshwith a DIII-D like geometry, with 4 toroidal planes and 5679 ele-ments per plane. The particles are uniformly distributed in the 3Dmesh with a Maxwellian distribution.

It is also shown in Fig. 2 that there is a speedup when usingthe slow manifold Boris algorithm for 200 steps and timestep 1/4of that of RK4 on GPUs. This speedup is brought by the simplifi-cation of the field evaluation in the Boris algorithm. In M3D-C1-K,the electromagnetic fields are represented using scalar and vec-tor potentials (φ, A). When evaluating the fields (E, B) at a specificpoint during particle pushing, the derivatives of the polynomi-als are needed. Thus if calculating terms like the magnetic fieldcurvature term in the guiding center equations, one needs to cal-culate the second order derivatives of the polynomials, which canbe time-consuming when using a 3D mesh. After profiling theparticle pushing code using RK4, it was found that most of thetime is spent in the evaluation of the second order derivatives ofpolynomials. When using the Boris algorithm, the magnetic fieldcurvature term is not needed, and the gradient term ∇ B can beeasily calculated by treating B as an additional scalar field, thusonly the first order derivative of the polynomials is needed.

More speedup can be achieved by further optimization, for ex-ample, by improving the coalescence of the GPU memory accessand using single-precision floating-point arithmetic. For simula-tions shown in this paper with energetic ions, it is found thatthe computation time for particle pushing is already close to thecomputation time spent on the CPU for the MHD calculation, thusfurther optimization on particle pushing is not critical to the over-all performance. For future simulations with higher energy ions orrunaway electrons, the optimization on particle pushing is still im-portant.

# 6. Simulation results

In this section we show the linear simulation results of M3D-C1-K, including fishbone, toroidal Alfvén eigenmode (TAE), andreversed shear Alfvén eigenmode (RSAE). The results are com-pared with those from other codes, including the mode frequency,growth rate, and structure.

# 6.1. Linear fishbone simulation

For the linear fishbone simulation we followed the setup in[2], which includes a benchmark study of linear fishbone simula-tions between M3D-K and NOVA-K in a large aspect ratio circulartokamak. The setup was also used for a benchmark between NIM-ROD and M3D-K in [3]. A circular tokamak with R 1 m and$a = 0 . 3 6 1 9 2 5$ m was chosen for the test. The plasma consists ofhydrogen ions whose density is uniform with $n _ { 0 } = 2 . 4 8 9 \times 1 0 ^ { 2 0 }$ $\mathrm { m } ^ { - 3 }$ . The total pressure profile is $p ( \psi ) = p _ { 0 } \exp ( - \psi / 0 . 2 5 )$ , whereψ is the normalized poloidal flux ranging from 0 at the magneticaxis to 1 at the boundary. The central pressure $p _ { 0 } = 1 6 3 3 5$ Pa andthe central total plasma beta $\beta _ { t o t a l }$ is 8%. The toroidal field at themagnetic axis is $B _ { T } = 1$ T. The safety factor (q) profile is given byan analytical expression,

$$
q = q _ {0} + \psi \left[ q _ {1} - q _ {0} + \left(q _ {1} ^ {\prime} - q _ {1} + q _ {0}\right) \frac {(1 - \psi_ {s}) (\psi - 1)}{\psi - \psi_ {s}} \right], \tag {28}
$$

where $q _ { 0 } = 0 . 6$ and $q _ { 0 } ^ { \prime } = 0 . 7 8$ are the value and derivative of q at$\psi = 0 , q _ { 1 } = 2 . 5$ and $q _ { 1 } ^ { \prime } = 5 . 0$ are the value and derivative of q at$\psi = 1 . ~ \psi _ { s } = \left( q _ { 1 } ^ { \prime } - q _ { 1 } + q _ { 0 } \right) / \left( q _ { 0 } ^ { \prime } + q _ { 1 } ^ { \prime } - 2 q _ { 1 } + 2 q _ { 0 } \right)$ .

The density profile of EPs has the same shape as the plasmapressure profile. In momentum space it follows an isotropic slow-ing down distribution given by

$$
f (v) = \frac {H (v _ {0} - v)}{v ^ {3} + v _ {c} ^ {3}}, \tag {29}
$$

where $\nu _ { 0 } = 3 . 9 \times 1 0 ^ { 6 }$ m/s is the maximum velocity of EPs and$\nu _ { c } = 0 . 5 8 \nu _ { 0 }$ is the critical velocity. The same value of $\nu _ { 0 }$ and $\nu _ { c }$ isused for all flux surfaces. Since the EP density and pressure followthe same spatial profile as the plasma pressure, we can vary thevalue of the EP density and the bulk plasma pressure to changethe ratio of $\beta _ { h } / \beta _ { t o t a l } ~ ( \beta _ { h }$ is the EP pressure beta) while keepingthe total pressure profile fixed. Note that when initializing the EPdistribution we did not consider the average value of ψ for passingand trapped particles like the calculation in [2]. Instead, we justused the local value of $\psi$ for EP initialization. In order to satisfythe very small value of normalized Larmor radius used in [2], $\rho _ { L } =$$\nu _ { 0 } / \left( \Omega a \right) = 0 . 0 1 2 5$ , we use a reduced EP ion mass $m _ { E P } = 0 . 1 1 m _ { H }$(m is the hydrogen mass). This can help reduce the finite orbitwidth (FOW) effect of EPs.

The results of a linear simulation with toroidal mode numbern 1 are shown in Fig. 3, including simulations using pressurecoupling and current coupling schemes. The FLR effect was not in-cluded in the simulation. We can see that both the growth rate $( \gamma )$ and the real frequency (ω) agree well with the M3D-K and NIM-ROD results, except for the mode real frequency at large $\beta _ { h } / \beta _ { t o t a l } .$ .When $\beta _ { h } / \beta _ { t o t a l }$ increases from 0 to 0.75, the mode changes froman ideal MHD kink mode to a fishbone mode with a finite realfrequency due to the response of EPs. The mode growth rate de-creases as $\beta _ { h } / \beta _ { t o t a l }$ changes from 0 to 0.25, and then increases as$\beta _ { h } / \beta _ { t o t a l }$ changes from 0.25 to 0.75. The real frequency is zero with$\beta _ { h } = 0$ and increases almost linearly as $\beta _ { h }$ increases. The results ofsimulations using pressure coupling and current coupling schemesare almost identical.

The mode structure of the perturbed poloidal flux (δψ), theperturbed EP parallel pressure $( \delta p _ { \parallel } )$ and the difference betweenthe perturbed parallel and perpendicular EP pressure $( \delta p _ { \perp } - \delta p _ { \parallel } )$ for a linear n = 1 simulation with $\beta _ { h } / \beta _ { t o t a l } = 0 . 5$ are shown inFig. 4. Note that the non-adiabatic response of EP pressure $( \delta p _ { \perp } -$$\delta p _ { \parallel } )$ is localized at the low-field-side, indicating that this pressureperturbation mostly comes from trapped particles through reso-nance with the fishbone mode. The particle pressure results havesome noise because of the usage of the δ particle shape functionand high-order polynomials as test functions. The mode structureresults are consistent with the NIMROD simulation results in [3].

# 6.2. TAE simulation

For TAE linear simulation we used the setup in [30], which wasalso used for a NIMROD TAE simulation in [31]. The simulationwas done in a large aspect ratio tokamak $( R = 1 0 \ \mathrm { m } , a = 1 \ \mathrm { m } )$ . Themagnetic field on axis is $B _ { T } = 3 \ \mathrm { T } .$ . The bulk ions are hydrogen witha uniform density of $n _ { 0 } = 2 \times 1 0 ^ { 1 9 } ~ \mathrm { m } ^ { - 3 }$ . The bulk plasma pressureis set to be constant to avoid pressure gradient driven modes, $p =$6408 Pa. The safety factor profile is $q ( r ) = 1 . 7 1 + 0 . 1 6 ( r / a ) ^ { 2 }$ . Notethat at r 0.5a there is a rational surface q 1.75.

The energetic ions are deuterium and have a density profilegiven by

$$
n (s) = n _ {0} c _ {3} \exp (- \frac {c _ {2}}{c _ {1}} \tanh \frac {\sqrt {s} - c _ {0}}{c _ {2}}), \tag {30}
$$

where $s = \psi _ { t } / \psi _ { t } ( a )$ is the normalized toroidal flux. $n _ { 0 } = 1 . 4 4 3 1 \times$$1 0 ^ { 1 7 } ~ \mathrm { m } ^ { - 3 }$ is the EP density at s = 0. The coefficients $c _ { 0 } = 0 . 4 9 1 2 3$ ,$c _ { 1 } = 0$ .298228, $c _ { 2 } = 0 . 1 9 8 7 3 9$ and $c _ { 3 } = 0 . 5 2 1 2 9 8$ . This EP densityprofile has a large gradient at the rational surface $q = 1 . 7 5$ , whichcan drive TAE. The EPs are initialized with a Maxwellian distribu-tion in velocity space with a uniform temperature $T _ { f }$ .

The linear TAE simulation was done for n  6. The growth ratesand frequencies of TAEs as functions of EP temperature from theM3D-C1-K simulations are shown in Fig. 5, including the resultsin the zero Larmor radius (ZLR) limit, and the results includingFLR effect by taking 4-point gyro-averages. The results are plottedalong with the simulation results from other codes which werebenchmarked in [30]. We can see that the M3D-C1-K results areclose to the results from gyrokinetic, hybrid-MHD and eigenvaluecodes. After including the FLR effect, the mode growth rates dropsignificantly for high $T _ { f }$ cases as the EP Larmor radius is largefor those cases. The TAE frequencies also drop slightly with theFLR effect. We have done the simulations using both pressure andcurrent coupling, and the results of mode growth rates and fre-quencies are equal.

The mode structure of the perturbed poloidal vorticity (δφ)from the M3D-C1-K simulation for $T _ { f } = 4 0 0$ keV including FLReffects is shown in Fig. 6. The radial structure indicates that themode is localized near the r 0.5a rational surface and is domi-nated by m 10 and m 11 harmonics, which is consistent withthe fact that the mode lies at the rational surface $q = 1 . 7 5 =$$0 . 5 \times ( 1 0 + 1 1 ) / n$ .

# 6.3. RSAE simulation

We also performed linear RSAE simulations in M3D-C1-K. Forthose simulations we used real tokamak geometry with plasmaequilibrium and EP distribution from experimental diagnostics. Theequilibrium is obtained from DIII-D shot #159243 at 805 ms, dur-ing which the deuterium NBI is activated and a series of RSAEswere excited and measured [32,33]. The simulation follows thesetup in [34], in which a number of eigenvalue, gyrokinetic andhybrid-MHD codes participated in a linear benchmark. The equilib-

rium fields, including the pressure profile, were read from the re-sult of the equilibrium code kinetic EFIT, which takes into accountthe kinetic ion contribution in calculating the Grad-Shafranov (G-S) equation. As shown in Fig. 3 in [34], the safety factor q profilehas a minimum point $( q _ { m i n } = 2 . 9 4 )$ at $\rho = 0 . 4 ~ ( \rho$ is the normal-ized square root of toroidal flux). The EP distribution is approxi-mated by an isotropic Maxwellian distribution. Here we used theEP density and temperature profile from kinetic EFIT, where theEP pressure was estimated by subtracting the measured thermalpressure from the computed total pressure using the equilibriumreconstruction. The density and temperature profiles of both bulkplasma and fast ions used in the M3D-C1-K simulation have beencarefully compared with the data used in [34] to make sure theyare in good agreement.

Using this equilibrium, we did linear simulations using M3D-C1-K for $n = 3 - 6$ . The results of the RSAE real frequencies andgrowth rates are plotted in Fig. 7 along with the results from othercodes presented in [34]. The M3D-C1-K results agree well with re-sults from the other initial value MHD and gyrokinetic codes. Themode frequencies increase as the n number, while the growth rateis largest for n 4 and 5. For those simulations we include theFLR effect, and we found that FLR can lead to a decrease of themode growth rate similar to what we found for the TAE simula-tion. The mode structure of the n 4 RSAE simulation is shown inFig. 8, including the radial structure of different m harmonics of $\delta \phi$and the 2D poloidal structure. The perturbed field is localized nearthe $q = q _ { m i n }$ flux surface and is dominated by the $m = 1 2$ compo-nent, which is consistent with the RSAE physics $( q _ { m i n } \approx m / n )$ andin agreement with the results in [34] from the other codes.

# 7. Conclusions

In this paper we have introduced the new code M3D-C1-K,which was developed based on the M3D-C1 MHD code with parti-cle simulation for the kinetic effects. The particles are describedusing markers, which are pushed using a new slow manifoldBoris algorithm. This new algorithm can provide good conservationproperties for long time simulations. In addition, it can simplify thefield evaluation calculation and speed up the particle pushing. Theparticle simulation is interfaced with the MHD code by calculat-ing the moments of the particles using the $\delta f$ method, and thencoupled into the MHD equations through pressure or current. Theparticle pushing code has been ported to run on GPUs, which givesa 11 times speed up compared to the CPU version. Both the linearfishbone simulations and the linear Alfvén mode simulations, in-cluding TAE and RSAE, have been conducted, and the results agreewell with previous results from other codes.

M3D-C1-K is based on M3D-C1, which utilizes the semi-implicitmethod to do MHD calculations with large timesteps. To fit the ki-netic part into this framework, we integrate the MHD and particleequations separately, and introduce subcycles for particle push-ing. Given that the MHD equations are still evolved using a largetimestep which is not limited by the CFL condition, and particlepushing on GPUs is very fast, we believe that M3D-C1-K is suitablefor simulation of long-time MHD phenomena involving kinetic ef-fects, including the nonlinear evolution of EP-driven Alfvén modeswith frequency chirping and mode coupling, and kink or tearingmodes interacting with EPs. For those simulations, the compu-tation time spent on the MHD calculation on CPUs and particlepushing on GPUs are comparable. For phenomena involving wave-particle interaction over short timescales, such as global Alfvéneigenmodes (GAEs) or compressional Alfvén eigenmodes (CAEs),small MHD timesteps are required which can make the MHD cal-culation take most of the computation time. In order to bettersimulate these kinds of problems, we plan to further optimize theMHD calculation and have it utilize GPUs.

The new slow manifold Boris algorithm used in the code wasoriginally developed to preserve physical structures and conserveconstants of motion, which can improve the credibility of longtime simulations. As discussed in Sec. 2, this advantage is notsignificant for a typical EP simulation of only hundreds of millisec-onds as RK4 can provide similar order of absolute numerical error.For longer time simulations the benefit of the Boris algorithm canbe more significant. In addition, this advantage can be more im-portant for simulating particles with large parallel velocities suchas high energy electrons. These electrons can be generated throughinductive electric fields as runaway electrons, or through exter-nal current drive with plasma waves, and can interact with MHDmodes. Given that the high-energy electrons can have velocitiesclose to the speed of light, it is important to have a particle push-ing algorithm that can conserve the toroidal momentum and keepthe shape of the particle’s orbit, as discussed in [35,19]. The slowmanifold Boris algorithm therefore is a good candidate for doingnonlinear MHD simulation with energetic electrons. Nevertheless,the particle pushing algorithm can still be further optimized andcombined with the field evolution to improve numerical stability,like in [36], which will be done in future work.

# Declaration of competing interest

The authors declare that they have no known competing finan-cial interests or personal relationships that could have appeared toinfluence the work reported in this paper.

# Acknowledgements

We would like to thank Yasushi Todo, Andreas Bierwage, ElenaBelova, Nikolai Gorelenkov, Xin Wang, Roscoe White, Jin Chen, Zhi-hong Lin and Amitava Bhattacharjee for fruitful discussion. Wewould like to thank Seegyoung Seol and Mark Shephard of the Sci-entific Computation Research Center (SCOREC) group at RensselaerPolytechnic Institute (RPI) for the implementation and support ofunstructured meshing capabilities in M3D-C1. This work was sup-ported by U.S. Department of Energy grant DE-AC02-09CH11466.This research used the Traverse cluster at Princeton University andAiMOS cluster of Center for Computational Innovations (CCI) atRPI. It also used the Summit cluster of the Oak Ridge LeadershipComputing Facility at the Oak Ridge National Laboratory, which issupported by U.S. Department of Energy under Contract No. DE-AC05-00OR22725.

# References



[1] Y. Todo, T. Sato, Phys. Plasmas 5 (5) (1998) 1321–1327.





[2] G.Y. Fu, W. Park, H.R. Strauss, J. Breslau, J. Chen, S. Jardin, L.E. Sugiyama, Phys.Plasmas 13 (5) (2006) 052517.





[3] C.C. Kim the NIMROD Team, Phys. Plasmas 15 (7) (2008) 072507.





[4] G.T.A. Huysmans, O. Czarny, Nucl. Fusion 47 (7) (2007) 659–666.





[5] H. Lütjens, J.-F. Luciani, J. Comput. Phys. 227 (14) (2008) 6944–6966.





[6] S. Briguglio, G. Vlad, F. Zonca, C. Kar, Phys. Plasmas 2 (10) (1995) 3711–3723.





[7] J. Zhu, Z.W. Ma, S. Wang, Phys. Plasmas 23 (12) (2016) 122506.





[8] H. Qin, X. Guan, Phys. Rev. Lett. 100 (3) (2008) 035006.





[9] J. Xiao, H. Qin, Comput. Phys. Commun. 265 (2021) 107981.





[10] N.M. Ferraro, S.C. Jardin, J. Comput. Phys. 228 (20) (2009) 7742–7770.





[11] S.C. Jardin, N. Ferraro, J. Breslau, J. Chen, Comput. Sci. Discov. 5 (1) (2012)014002.





[12] R.G. Littlejohn, J. Plasma Phys. 29 (01) (1983) 111–125.





[13] H. Qin, X. Guan, W.M. Tang, Phys. Plasmas 16 (4) (2009) 042510.





[14] C.L. Ellison, J.M. Finn, J.W. Burby, M. Kraus, H. Qin, W.M. Tang, Phys. Plasmas25 (5) (2018) 052502.





[15] J. Liu, Y. Wang, H. Qin, Nucl. Fusion 56 (6) (2016) 064002.





[16] H. Qin, S. Zhang, J. Xiao, J. Liu, Y. Sun, W.M. Tang, Phys. Plasmas 20 (8) (2013)084503.





[17] J.W. Burby, J. Math. Phys. 61 (1) (2020) 012703.





[18] J.W. Burby, E. Hirvijoki, J. Math. Phys. 62 (9) (2021) 093506.





[19] C. Liu, C. Zhao, S.C. Jardin, N. Ferraro, C. Paz-Soldan, Y. Liu, B.C. Lyons, PlasmaPhys. Control. Fusion (2021).





[20] W.W. Lee, J. Comput. Phys. 72 (1) (1987) 243–269.





[21] W.X. Wang, Z. Lin, W.M. Tang, W.W. Lee, S. Ethier, J.L.V. Lewandowski, G. Re-woldt, T.S. Hahm, J. Manickam, Phys. Plasmas 13 (9) (2006) 092505.





[22] L. Chen, Y. Lin, X.Y. Wang, J. Bao, Plasma Phys. Control. Fusion 61 (3) (2019)035004.





[23] E.V. Belova, R.E. Denton, A.A. Chan, J. Comput. Phys. 136 (2) (1997) 324–336.





[24] W. Park, S. Parker, H. Biglari, M. Chance, L. Chen, C.Z. Cheng, T.S. Hahm, W.W.Lee, R. Kulsrud, D. Monticello, L. Sugiyama, R. White, Phys. Fluids, B PlasmaPhys. 4 (7) (1992) 2033–2037.





[25] W. Park, E.V. Belova, G.Y. Fu, X.Z. Tang, H.R. Strauss, L.E. Sugiyama, Phys. Plas-mas 6 (5) (1999) 1796–1803.





[26] C. Zhao, C. Liu, S.C. Jardin, N.M. Ferraro, Nucl. Fusion 60 (12) (2020) 126017.





[27] H. Qin, W.M. Tang, Phys. Plasmas 11 (3) (2004) 1052–1063.





[28] W. Zhang, W. Joubert, P. Wang, B. Wang, W. Tang, M. Niemerg, L. Shi, S.Taimourzadeh, J. Bao, Z. Lin, in: International Workshop on Accelerator Pro-gramming Using Directives, Springer, 2018, pp. 3–21.





[29] D.D. Schnack, D.C. Barnes, Z. Mikic, D.S. Harned, E.J. Caramana, J. Comput. Phys.70 (2) (1987) 330–354.





[30] A. Könies, S. Briguglio, N. Gorelenkov, T. Fehér, M. Isaev, P. Lauber, A.Mishchenko, D.A. Spong, Y. Todo, W.A. Cooper, R. Hatzky, R. Kleiber, M. Bor-chardt, G. Vlad, A. Biancalani, A. Bottino, ITPA EP TG, Nucl. Fusion 58 (12)(2018) 126027.





[31] Y. Hou, P. Zhu, C.C. Kim, Z. Hu, Z. Zou, Z. Wang, Phys. Plasmas 25 (1) (2018)012501.





[32] C.S. Collins, W.W. Heidbrink, M.E. Austin, G.J. Kramer, D.C. Pace, C.C. Petty, L.Stagner, M.A. Van Zeeland, R.B. White, Y.B. Zhu, Phys. Rev. Lett. 116 (9) (2016)095001.





[33] W.W. Heidbrink, C.S. Collins, M. Podestà, G.J. Kramer, D.C. Pace, C.C. Petty, L.Stagner, M.A. Van Zeeland, R.B. White, Y.B. Zhu, Phys. Plasmas 24 (5) (2017)056109.





[34] S. Taimourzadeh, E.M. Bass, Y. Chen, C. Collins, N.N. Gorelenkov, A. Könies, Z.X.Lu, D.A. Spong, Y. Todo, M.E. Austin, J. Bao, A. Biancalani, M. Borchardt, A. Bot-tino, W.W. Heidbrink, R. Kleiber, Z. Lin, A. Mishchenko, L. Shi, J. Varela, R.E.Waltz, G. Yu, W.L. Zhang, Y. Zhu, Nucl. Fusion 59 (6) (2019) 066006.





[35] X. Guan, H. Qin, N.J. Fisch, Phys. Plasmas 17 (9) (2010) 092502.





[36] Z.X. Lu, G. Meng, M. Hoelzl, P. Lauber, J. Comput. Phys. 440 (2021) 110384.

