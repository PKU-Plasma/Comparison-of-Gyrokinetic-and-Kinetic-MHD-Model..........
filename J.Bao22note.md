# Derivation of gyrokinetic vorticity equation

J. Bao, W. L. Zhang, D. Li and Z. Lin

Institute of Physics, Chinese Academy of Sciences

May 16, 2022

In this note, we finalize the simulation model for our drift-MHD eigen-value code.

# 1 Linear gyrokinetic model

The gyrokinetic Vlasov equation in 5-dimensional space $\left( \boldsymbol { X } , \mu , v _ { | | } \right)$ is

$$
L f (\boldsymbol {R}, \boldsymbol {\mu}, v _ {| |}, t) = 0 \tag {1}
$$

We split the propagator and distribution into equilibrium and perturbed parts as $L = L _ { 0 } + \delta L ^ { L } , f =$$f _ { 0 } \left( \boldsymbol { R } , \mu , v _ { | | } \right) + \delta f \left( \boldsymbol { R } , \mu , v _ { | | } , t \right) . \mathbf { \delta } \boldsymbol { R } , \mu , v _ { | | }$ are the gyrocenter position, magnetic moment, and gyrocenter parallelvelocity.

The equilibrium and perturbed propagators are:

$$
L _ {0} = \frac {\partial}{\partial t} + \left(v _ {| |} \pmb {b _ {0}} + \pmb {v _ {d}}\right) \cdot \nabla - \frac {\mu}{m _ {s} B _ {0}} \pmb {B _ {0} ^ {*}} \cdot \nabla B _ {0} \frac {\partial}{\partial v _ {| |}},
$$

$$
\delta L ^ {L} = \left(v _ {| |} \frac {\langle \pmb {\delta B} \rangle}{B _ {0}} + \langle \pmb {v _ {E}} \rangle\right) \cdot \nabla - \left[ \frac {\mu}{m _ {s} B _ {0}} \langle \pmb {\delta B} \rangle \cdot \nabla B _ {0} + \frac {Z _ {s}}{m _ {s}} \left(\frac {\pmb {B _ {0} ^ {*}}}{B _ {0}} \cdot \nabla \langle \phi \rangle + \frac {1}{c} \frac {\partial \langle \delta A _ {| |} \rangle}{\partial t}\right) \right] \frac {\partial}{\partial v _ {| |}},
$$

where $\Omega _ { s } = Z _ { s } B _ { 0 } / \left( c m _ { s } \right)$ , and the subscript $\mathit { \Pi } ^ { \prime } s ^ { \prime }$ represents particle species. $\langle \delta B \rangle = \nabla \times \left( \langle \delta A _ { | | } \rangle \pmb { b _ { 0 } } \right)$ , and$\begin{array} { r } { B _ { \bf 0 } ^ { * } = B _ { \bf 0 } + \frac { B _ { 0 } v _ { | | } } { \Omega _ { s } } \nabla \times { \bf b _ { 0 } } \mathrm { . ~ } \left. \cdots \right. = \left( 1 / 2 \pi \right) \int d { \bf x } d \xi \left( \cdots \right) \delta \left( { \bf R } + { \boldsymbol \rho } _ { s } - { \bf x } \right) } \end{array}$ ||  represents the gyrophase average, ξ is$\rho _ { s } = b _ { 0 } \times v _ { \perp } / \Omega _ { s }$and $E \times B$ drift are:

$$
\pmb {v} _ {\pmb {d}} = \frac {\mu}{m _ {s} \Omega_ {s}} \pmb {b _ {0}} \times \nabla B _ {0} + \frac {v _ {| |} ^ {2}}{\Omega_ {s}} \pmb {b _ {0}} \times \pmb {b _ {0}} \cdot \nabla \pmb {b _ {0}},
$$

$$
\langle \pmb {v} _ {\pmb {E}} \rangle = \frac {c \pmb {b _ {0}} \times \nabla \langle \phi \rangle}{B _ {0}}
$$

Please note that $\delta L ^ { L }$ represents the linear propagator, and we omit the second order nonlinear propagatorassociated with nonlinear ponderomotive potential and force $\begin{array} { r } { \delta L ^ { N L } = \langle \pmb { v } _ { N L } \rangle \cdot \nabla - \frac { Z _ { s } } { m _ { s } B _ { 0 } } \langle \pmb { \delta B } \rangle \cdot \nabla \langle \phi \rangle \frac { \partial } { \partial v _ { | | } } - } \end{array}$ 0 ⟨δB⟩ · ∇⟨ϕ⟩ ∂∂vZsm B∗0B · ∇⟨ψNL⟩ ∂∂v , $\begin{array} { r } { \frac { Z _ { s } } { m _ { s } } \frac { B _ { 0 } ^ { * } } { B _ { 0 } } \cdot \nabla \langle \psi _ { N L } \rangle \frac { \partial } { \partial \boldsymbol { v } _ { | | } } } \end{array}$ where ZsψNL = µ2B | $\begin{array} { r } { Z _ { s } \psi _ { N L } = \frac { \mu } { 2 B _ { 0 } } | \delta B | ^ { 2 } - \frac { m _ { s } } { 2 } | \pmb { v } _ { E } + v _ { | | } \frac { \delta B } { B _ { 0 } } | ^ { 2 } } \end{array}$ m s |vE + v|| δBB | , and $\begin{array} { r } { v _ { N L } = \frac { c b _ { 0 } \times \nabla \psi _ { N L } } { B _ { 0 } } } \end{array}$ ×∇B0 .

The linearized gyrokinetic Vlasov equation for ’s’ species is:

$$
L _ {0} \delta f _ {s} + \delta L ^ {L} f _ {s 0} = 0 \tag {2}
$$

The gyrokinetic Poisson’s equation is:

$$
\sum_ {s} \frac {Z _ {s} ^ {2} n _ {s 0}}{T _ {s 0}} (\phi - \widetilde {\phi} _ {s}) = \sum_ {s} Z _ {s} \langle \delta n _ {s} \rangle , \tag {3}
$$

where $\begin{array} { r } { n _ { s 0 } = \int f _ { s 0 } d v } \end{array}$ , and $\begin{array} { r } { \int d \pmb { v } = ( 2 \pi B _ { 0 } / m _ { s } ) \int d \pmb { v } _ { | | } d \mu . \ \widetilde { \phi } _ { s } } \end{array}$ and $ \left. \delta n _ { s } \right.$ represent the double gyrophase averageand gyrocenter density in particle coordinates, which are given by:

$$
\widetilde {\phi} _ {s} (\boldsymbol {x}, t) = \frac {1}{n _ {s 0}} \int f _ {s 0} (\boldsymbol {R}, \mu , v _ {| |}) \left\langle \phi (\boldsymbol {x}, t) \right\rangle d \boldsymbol {v} d \boldsymbol {R} d \xi \delta (\boldsymbol {R} + \boldsymbol {\rho} _ {s} - \boldsymbol {x}) / (2 \pi)
$$

$$
\langle \delta n _ {s} (\boldsymbol {x}, t) \rangle = \int \delta f _ {s} (\boldsymbol {R}, \mu , v _ {| |}, t) d \boldsymbol {v} d \boldsymbol {R} d \xi \delta (\boldsymbol {R} + \boldsymbol {\rho} _ {s} - \boldsymbol {x}) / (2 \pi)
$$

The parallel Ampere’s law is:

$$
\nabla_ {\perp} ^ {2} A _ {| |} = - \frac {4 \pi}{c} \sum_ {s} \langle J _ {| | s} \rangle , \tag {4}
$$

where $\langle J _ { | | s } \rangle$ is the parallel current for $\mathrm { \ ' _ { s } } ,$ species given by:

$$
\left\langle J _ {| | s} (\boldsymbol {x}, t) \right\rangle = Z _ {s} \int v _ {| |} \delta f _ {s} (\boldsymbol {R}, \mu , v _ {| |}, t) d \boldsymbol {v} d \boldsymbol {R} d \xi \delta (\boldsymbol {R} + \boldsymbol {\rho_ {s}} - \boldsymbol {x}) / (2 \pi)
$$

Eqs. (2), (3) and (4) consist of a closed linear gyrokinetic systerm for drift-Alfvénic modes calculation.

# 2 Vorticity equation

In this section, we derive the Vorticity equation for the eigenvalue code by using Eqs. (2), (3) and (4).

For shifted Maxwellian distribution:

$$
F _ {s 0} = n _ {s 0} \left(\frac {m _ {s}}{2 \pi T _ {s 0}}\right) ^ {3 / 2} \exp \left(- \frac {m _ {s} \left(v _ {| |} - u _ {s | | 0}\right) ^ {2} + 2 \mu B _ {0}}{2 T _ {s 0}}\right), \tag {5}
$$

where we have $u _ { | | s 0 } \ll v _ { t h , s } = \sqrt { T _ { s } / m _ { s } } .$ . By applying $\mu$ and $v _ { | | }$ as independent variables, the space derivativeis:

$$
\left. \nabla F _ {s 0} \right| _ {\mu} = \frac {\nabla n _ {s 0}}{n _ {s 0}} F _ {s 0} + \left(\frac {m v _ {| |} ^ {2} + 2 \mu B _ {0}}{2 T _ {s 0}} - \frac {3}{2}\right) \frac {\nabla T _ {s 0}}{T _ {s 0}} F _ {s 0} - \frac {\mu \nabla B _ {0}}{T _ {s 0}} F _ {s 0} + \frac {m _ {s} (v _ {| |} - u _ {| | s 0}) \nabla u _ {| | s 0}}{T _ {s}} F _ {s 0} \tag {6}
$$

Here we explicitly write down the $\operatorname { E q } .$ . (2) as:

$$
\frac {\partial \delta f _ {s}}{\partial t} + \left(v _ {| |} \boldsymbol {b} _ {\boldsymbol {0}} + \boldsymbol {v} _ {\boldsymbol {d}}\right) \cdot \nabla \delta f _ {s} + \left(\boldsymbol {v} _ {\boldsymbol {E}} + \frac {v _ {| |}}{B _ {0}} \delta \boldsymbol {B}\right) \cdot \nabla F _ {s 0} + \left\langle \dot {v} _ {| |} \frac {\partial \left(F _ {s 0} + \delta f _ {s}\right)}{\partial v _ {| |}} \right\rangle_ {v} = 0 \tag {7}
$$

where

$$
\begin{array}{l} \left\langle v _ {| |} \frac {\partial (F _ {s 0} + \delta f _ {s})}{\partial v _ {| |}} \right\rangle_ {v} = - \frac {1}{m _ {s} B _ {0}} \left(\boldsymbol {B _ {0}} + \frac {B _ {0} v _ {| |}}{\Omega_ {s}} \nabla \times \boldsymbol {b _ {0}}\right) \cdot \mu \nabla B _ {0} \frac {\partial \delta f _ {s}}{\partial v _ {| |}} \\ - \frac {1}{m _ {s}} \left[ \frac {\mu}{B _ {0}} \pmb {\delta} \pmb {B} \cdot \nabla B _ {0} + \frac {Z _ {s}}{B _ {0}} \left(\pmb {B _ {0}} + \frac {B _ {0} v _ {| |}}{\Omega_ {s}} \nabla \times \pmb {b _ {0}}\right) \cdot \nabla \phi + \frac {Z _ {s}}{c} \frac {\partial \delta A _ {| |}}{\partial t} \right] \frac {\partial F _ {s 0}}{\partial v _ {| |}} \\ \end{array}
$$

We further define transverse potential $\delta \psi$ to represent $\delta A _ { | | }$ as:

$$
\frac {\partial \delta A _ {| |}}{\partial t} = - c \boldsymbol {b} _ {\mathbf {0}} \cdot \nabla \delta \psi . \tag {8}
$$

The perturbed gyrocenter distribution is consist of potential part and kinetic part as:

$$
\begin{array}{l} \delta f _ {s} = \delta f _ {s} ^ {A} + \delta K _ {s} \\ = - \frac {Z _ {s}}{T _ {s 0}} \left(\phi - \delta \psi\right) J _ {0} \left(k _ {\perp} \rho_ {s}\right) F _ {s 0} - \frac {1}{\omega} \frac {Z _ {s} \delta \psi}{m _ {s} \Omega_ {s}} J _ {0} \left(k _ {\perp} \rho_ {s}\right) \pmb {k} \times \pmb {b _ {0}} \cdot \left(\nabla F _ {s 0} \big | _ {\mu} + \frac {\mu \nabla B _ {0}}{T _ {s 0}} F _ {s 0}\right) + \delta K _ {s} \\ = - \frac {Z _ {s}}{T _ {s 0}} (\phi - \delta \psi) J _ {0} (k _ {\perp} \rho_ {s}) F _ {s 0} - \frac {Z _ {s}}{T _ {s 0}} \delta \psi J _ {0} (k _ {\perp} \rho_ {s}) \frac {\omega_ {* n s}}{\omega} \left[ 1 + \eta_ {s} \left(\frac {m v _ {| |} ^ {2} + 2 \mu B _ {0}}{2 T _ {s 0}} - \frac {3}{2}\right) \right] F _ {s 0} + \delta K _ {s}, \tag {9} \\ \end{array}
$$

$$
\begin{array}{l} \delta f _ {s} = \delta f _ {s} ^ {A} + \delta K _ {s} \\ = - \frac {Z _ {s}}{T _ {s 0}} (\phi - \delta \psi) J _ {0} (k _ {\perp} \rho_ {s}) F _ {s 0} - \frac {Z _ {s}}{T _ {s 0}} \delta \psi J _ {0} (k _ {\perp} \rho_ {s}) \frac {\omega_ {* n s}}{\omega} \left[ 1 + \eta_ {s} \left(\frac {m v _ {| |} ^ {2} + 2 \mu B _ {0}}{2 T _ {s 0}} - \frac {3}{2}\right) \right] F _ {s 0} + \delta K _ {s}, \tag {10} \\ \end{array}
$$

where

$$
\omega_ {* n s} = \frac {c T _ {s 0}}{Z _ {s} B _ {0}} \boldsymbol {k} \times \boldsymbol {b _ {0}} \cdot \frac {\nabla n _ {s 0}}{n _ {s 0}}, \tag {11}
$$

$$
\omega_ {* T s} = \frac {c T _ {s 0}}{Z _ {s} B _ {0}} \boldsymbol {k} \times \boldsymbol {b _ {0}} \cdot \frac {\nabla T _ {s 0}}{T _ {s 0}}, \tag {12}
$$

and $\eta _ { s } = \left( \nabla T _ { s 0 } / T _ { s 0 } \right) / \left( \nabla n _ { s 0 } / n _ { s 0 } \right)$ . Please note that the convective effect is also isolated to the wave togetherwith adiabatic response in $\delta f _ { s } ^ { A }$ , and $\delta K _ { s }$ represent the kinetic response.

Now we integrate the linearized Vlasov equation Eq. (7) over the velocity space to the zeroth order(continuity equation) term by term:

$$
\frac {\partial \left\langle \delta f _ {s} \right\rangle_ {v}}{\partial t} = \frac {\partial \left\langle \delta n _ {s} \right\rangle}{\partial t}, \tag {13}
$$

where $\begin{array} { r } { { \langle { \bf \cdot \cdot } \cdot { \bf \rangle } } _ { v } = \int \cdot \cdot \cdot d v d R d \xi \delta \left( R + \rho _ { s } - x \right) / \left( 2 \pi \right) } \end{array}$ is the pull back operation plus integration.

$$
\left\langle v _ {| |} \boldsymbol {b} _ {\mathbf {0}} \cdot \nabla \delta f _ {s} \right\rangle_ {v} = \boldsymbol {B} _ {\mathbf {0}} \cdot \nabla \left(\frac {1}{Z _ {s}} \frac {\left\langle J _ {| | s} \right\rangle}{B _ {0}}\right), \tag {14}
$$

$$
\begin{array}{l} \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \delta f _ {s} ^ {A} = \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \left[ - \frac {Z _ {s} \phi}{T _ {s 0}} J _ {0} (k _ {\perp} \rho_ {s}) F _ {s 0} \right] \\ + \pmb {v _ {d}} \cdot \nabla \left[ \frac {Z _ {s} \delta \psi}{T _ {s 0}} J _ {0} (k _ {\perp} \rho_ {s}) F _ {s 0} - \frac {Z _ {s} \delta \psi}{T _ {s 0}} J _ {0} (k _ {\perp} \rho_ {s}) \frac {\omega_ {* n s}}{\omega} \left[ 1 + \eta_ {s} \left(\frac {m v _ {| |} ^ {2} + 2 \mu B _ {0}}{2 T _ {s 0}} - \frac {3}{2}\right) \right] F _ {s 0} \right], \\ \end{array}
$$

$$
\begin{array}{l} \left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \delta f _ {s} ^ {A} \right\rangle_ {v} = \left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \left[ - \frac {Z _ {s} \phi}{T _ {s 0}} J _ {0} \left(k _ {\perp} \rho_ {s}\right) F _ {s 0} \right] \right\rangle_ {v} + \underbrace {\left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \left[ \frac {Z _ {s} \delta \psi}{T _ {s 0}} J _ {0} \left(k _ {\perp} \rho_ {s}\right) F _ {s 0} \right] \right\rangle_ {v}} _ {I} \\ \underbrace {+ \left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \left[ - \frac {Z _ {s} \delta \psi}{T _ {s 0}} J _ {0} \left(k _ {\perp} \rho_ {s}\right) \frac {\omega_ {* n s}}{\omega} F _ {s 0} \right] \right\rangle_ {v}} _ {I I} + \underbrace {\left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \left[ \frac {Z _ {s} \delta \psi}{T _ {s 0}} J _ {0} \left(k _ {\perp} \rho_ {s}\right) \frac {3}{2} \frac {\omega_ {* T s}}{\omega} F _ {s 0} \right] \right\rangle_ {v}} _ {I I I} \\ \underbrace {+ \left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \left[ - \frac {Z _ {s} \delta \psi}{T _ {s 0}} J _ {0} \left(k _ {\perp} \rho_ {s}\right) \frac {m _ {s} v _ {| |} ^ {2} + 2 \mu B _ {0}}{2 T _ {s 0}} \frac {\omega_ {* T s}}{\omega} F _ {s 0} \right] \right\rangle_ {v}} _ {I V}, \tag {15} \\ \end{array}
$$

where in Eqs. (15)

$$
T e r m \{I \} = - \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\pmb {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \left[ - \Gamma_ {0} (b _ {s}) - (1 - b _ {s}) \Gamma_ {0} (b _ {s}) - b _ {s} \Gamma_ {1} (b _ {s}) \right]
$$

$$
T e r m \{I I \} = - \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\omega_ {* n s}}{\omega} \frac {\pmb {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi [ \Gamma_ {0} (b _ {s}) + (1 - b _ {s}) \Gamma_ {0} (b _ {s}) + b _ {s} \Gamma_ {1} (b _ {s}) ]
$$

$$
\text { Term } \{I I \} = - \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\omega_ {* T s}}{\omega} \frac {\boldsymbol {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \left[ - \frac {3}{2} \Gamma_ {0} (b _ {s}) - \frac {3}{2} (1 - b _ {s}) \Gamma_ {0} (b _ {s}) - \frac {3}{2} b _ {s} \Gamma_ {1} (b _ {s}) \right]
$$

$$
T e r m \{I V \} = - \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\omega_ {* T s}}{\omega} \frac {\pmb {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \left[ 5 \Gamma_ {0} (b _ {s}) - \frac {1 1}{2} b _ {s} \Gamma_ {0} (b _ {s}) + \frac {9}{2} b _ {s} \Gamma_ {1} (b _ {s}) + 2 b _ {s} ^ {2} (\Gamma_ {0} (b _ {s}) - \Gamma_ {1} (b _ {s})) \right],
$$

where $b _ { s } = k _ { \perp } ^ { 2 } \rho _ { t h , s } ^ { 2 }$ and $\rho _ { t h , s } = \sqrt { T _ { s 0 } / m _ { s } } / \Omega _ { s }$

Thus, the interchange term due to adiabatic gyrocenter response, i.e., Eq.(15) can be evaluated as:

$$
\begin{array}{l} \left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \delta f _ {s} ^ {A} \right\rangle_ {v} \\ = \left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \left[ - \frac {Z _ {s} \phi}{T _ {s 0}} J _ {0} \left(k _ {\perp} \rho_ {s}\right) F _ {s 0} \right] \right\rangle_ {v} \underbrace {- 2 \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \frac {\omega_ {* p s}}{\omega}} _ {\text {Interchange}} + \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \left[ 2 \Gamma_ {0} + b _ {s} \left(\Gamma_ {1} - \Gamma_ {0}\right) \right] \\ - \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \left\{\frac {\omega_ {* n s}}{\omega} [ 2 (\Gamma_ {0} - 1) + b _ {s} (\Gamma_ {1} - \Gamma_ {0}) ] + \frac {\omega_ {* T s}}{\omega} [ 2 (b _ {s} - 1) ^ {2} \Gamma_ {0} - 2 + b _ {s} \Gamma_ {1} (3 - 2 b _ {s}) ] \right\}, \tag {16} \\ \end{array}
$$

where $\omega _ { * p s } = \omega _ { * n s } + \omega _ { * T s }$ , and $\Gamma _ { 0 , 1 }$ in $\operatorname { E q } .$ . (16) represents $\Gamma _ { 0 , 1 } \left( b _ { s } \right)$ for simplicity.

$$
\begin{array}{l} \left. \langle \pmb {v} _ {\pmb {E}} \rangle \cdot \nabla F _ {0} \right| _ {\mu} = \frac {i c \pmb {b _ {0}} \times \pmb {k} \langle \phi \rangle}{B _ {0}} \cdot \left[ \frac {\nabla n _ {s 0}}{n _ {s 0}} + \left(\frac {m v _ {| |} ^ {2} + 2 \mu B _ {0}}{2 T _ {s 0}} - \frac {3}{2}\right) \frac {\nabla T _ {s 0}}{T _ {s 0}} - \frac {\mu \nabla B _ {0}}{T _ {s 0}} \right] F _ {s 0} \\ = - i \frac {Z _ {s 0} \phi}{T _ {s 0}} J _ {0} (k _ {\perp} \rho_ {s}) \omega_ {* n s} \left[ 1 + \eta_ {s} \left(\frac {m v _ {| |} ^ {2} + 2 \mu B _ {0}}{2 T _ {s 0}} - \frac {3}{2}\right) \right] F _ {s 0} + i \frac {Z _ {s} \phi}{T _ {s 0}} J _ {0} (k _ {\perp} \rho_ {s}) \frac {\mu \pmb {b _ {0}} \times \nabla B _ {0}}{m _ {s} \Omega_ {s}} \cdot \pmb {k} F _ {s 0} \\ \end{array}
$$

$$
\left\langle \boldsymbol {v} _ {\boldsymbol {E}} \cdot \nabla F _ {s 0} \mid_ {\mu} \right\rangle_ {v} = - i \frac {Z _ {s} \phi}{T _ {s 0}} n _ {s 0} \omega_ {* n s} \Gamma_ {0} (b _ {s}) + i \frac {Z _ {s} \phi}{T _ {s 0}} n _ {s 0} \omega_ {* T s} [ b _ {s} \Gamma_ {0} (b _ {s}) - b _ {s} \Gamma_ {1} (b _ {s}) ] / Z _ {s} \phi = \dots , \quad \text {with} \tag {17}
$$

$$
+ \left\langle i \frac {Z _ {s} \phi}{T _ {s 0}} J _ {0} (k _ {\perp} \rho_ {s}) \frac {\mu \boldsymbol {b _ {0}} \times \nabla B _ {0}}{m _ {s} \Omega_ {s}} \cdot \boldsymbol {k} F _ {s 0} \right\rangle_ {v},
$$

$$
\left\langle v _ {| |} \frac {\delta \boldsymbol {B}}{B _ {0}} \cdot \nabla F _ {s 0} \right| _ {\mu} \Bigg \rangle_ {v} = \delta \boldsymbol {B} \cdot \nabla \left(\frac {1}{Z _ {s}} \frac {\left\langle J _ {| | s 0} \right\rangle}{B _ {0}}\right), \tag {18}
$$

$$
\left\langle \dot {v} _ {| |} \frac {\partial \left(F _ {s 0} + \delta f _ {s}\right)}{\partial v _ {| |}} \right\rangle_ {v} = - \left\langle \left(F _ {s 0} + \delta f _ {s}\right) \frac {\partial \dot {v} _ {| |}}{\partial v _ {| |}} \right\rangle_ {v} = \left\langle F _ {s 0} \frac {Z _ {s}}{m _ {s}} \frac {\nabla \times \boldsymbol {b _ {0}}}{\Omega_ {s}} \cdot \nabla \phi J _ {0} \left(k _ {\perp} \rho_ {s}\right) \right\rangle_ {v}, \tag {19}
$$

Thus, the continuity equation can be written as:

$$
\frac {\partial \langle \delta n _ {s} \rangle}{\partial t} \underbrace {+ \boldsymbol {B _ {0}} \cdot \nabla \left(\frac {1}{Z _ {s}} \frac {\langle J _ {| | s} \rangle}{B _ {0}}\right)} _ {\text {Fieldline bending}} \underbrace {- 2 \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \frac {\omega_ {* p s}}{\omega}} _ {\text {Interchange}} + \underbrace {\frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi [ 2 \Gamma_ {0} + b _ {s} (\Gamma_ {1} - \Gamma_ {0}) ]} _ {\text {Interchange(high order)}}
$$

$$
\underbrace {- \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \left\{\frac {\omega_ {* n s}}{\omega} \left[ 2 \left(\Gamma_ {0} - 1\right) + b _ {s} \left(\Gamma_ {1} - \Gamma_ {0}\right) \right] + \frac {\omega_ {* T s}}{\omega} \left[ 2 \left(b _ {s} - 1\right) ^ {2} \Gamma_ {0} - 2 + b _ {s} \Gamma_ {1} \left(3 - 2 b _ {s}\right) \right] \right\}} _ {\text {Interchange(high order)}}
$$

$$
\underbrace {- i \frac {Z _ {s} \phi}{T _ {s 0}} n _ {s 0} \omega_ {* n s} \Gamma_ {0} + i \frac {Z _ {s} \phi}{T _ {s 0}} n _ {s 0} \omega_ {* T s} \left[ b _ {s} \Gamma_ {0} - b _ {s} \Gamma_ {1} \right]} _ {\text {Diamagnetic drift}} \underbrace {+ \delta \boldsymbol {B} \cdot \nabla \left(\frac {1}{Z _ {s}} \frac {\langle J _ {| | s 0} \rangle}{B _ {0}}\right)} _ {\text {Kink}}
$$

$$
\underbrace {+ \left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \delta K _ {s} \right\rangle_ {v}} = 0.
$$

Nonadiabatic response

(20)

Note that

$$
\frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\pmb {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \frac {\omega_ {* p s}}{\omega} = \frac {c ^ {2} n _ {s 0} T _ {s 0}}{Z _ {s} B _ {0} ^ {3} \omega} \pmb {b _ {0}} \times \nabla B _ {0} \cdot \nabla \delta \psi \left[ \pmb {k} \times \pmb {b _ {0}} \cdot \left(\frac {\nabla n _ {s 0}}{n _ {s 0}} + \frac {\nabla T _ {s 0}}{T _ {s 0}}\right) \right],
$$

$$
\frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\pmb {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \frac {\omega_ {* n s}}{\omega} = \frac {c ^ {2} n _ {s 0} T _ {s 0}}{Z _ {s} B _ {0} ^ {3} \omega} \pmb {b _ {0}} \times \nabla B _ {0} \cdot \nabla \delta \psi \left[ \pmb {k} \times \pmb {b _ {0}} \cdot \frac {\nabla n _ {s 0}}{n _ {s 0}} \right],
$$

$$
\frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\pmb {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \frac {\omega_ {* T s}}{\omega} = \frac {c ^ {2} n _ {s 0} T _ {s 0}}{Z _ {s} B _ {0} ^ {3} \omega} \pmb {b _ {0}} \times \nabla B _ {0} \cdot \nabla \delta \psi \left[ \pmb {k} \times \pmb {b _ {0}} \cdot \frac {\nabla T _ {s 0}}{T _ {s 0}} \right],
$$

$$
\frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\pmb {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi = \frac {c n _ {s 0}}{B _ {0} ^ {2}} \pmb {b _ {0}} \times \nabla B _ {0} \cdot \nabla \delta \psi ,
$$

Eq. (20) can be rewritten as:

$$
\begin{array}{l} \frac {\partial \langle \delta n _ {s} \rangle}{\partial t} \underbrace {+ \boldsymbol {B _ {0}} \cdot \nabla \left(\frac {1}{Z _ {s}} \frac {\langle J _ {| | s} \rangle}{B _ {0}}\right)} _ {\text {Fieldline bending}} \underbrace {- 2 \frac {c ^ {2} n _ {s 0} T _ {s 0}}{Z _ {s} B _ {0} ^ {3} \omega} \boldsymbol {b _ {0}} \times \nabla B _ {0} \cdot \nabla \delta \psi \left[ \boldsymbol {k} \times \boldsymbol {b _ {0}} \cdot \left(\frac {\nabla n _ {s 0}}{n _ {s 0}} + \frac {\nabla T _ {s 0}}{T _ {s 0}}\right) \right]} _ {\text {Interchange}} \\ \underbrace {+ \frac {c n _ {s 0}}{B _ {0} ^ {2}} \boldsymbol {b _ {0}} \times \nabla B _ {0} \cdot \nabla \delta \psi \left[ 2 \Gamma_ {0} + b _ {s} \left(\Gamma_ {1} - \Gamma_ {0}\right) \right]} _ {\text { Interchange(high   order })} \\ \underbrace {- \frac {c ^ {2} n _ {s 0} T _ {s 0}}{Z _ {s} B _ {0} ^ {3} \omega} \boldsymbol {b _ {0}} \times \nabla B _ {0} \cdot \nabla \delta \psi \left(\boldsymbol {k} \times \boldsymbol {b _ {0}}\right) \cdot \left\{\frac {\nabla n _ {s 0}}{n _ {s 0}} \left[ 2 \left(\Gamma_ {0} - 1\right) + b _ {s} \left(\Gamma_ {1} - \Gamma_ {0}\right) \right] + \frac {\nabla T _ {s 0}}{T _ {s 0}} \left[ 2 \left(b _ {s} - 1\right) ^ {2} \Gamma_ {0} - 2 + b _ {s} \Gamma_ {1} \left(3 - 2 b _ {s}\right) \right] \right\}} _ {\text {Interchange(high order)}} \\ \underbrace {- i \frac {Z _ {s} \phi}{T _ {s 0}} n _ {s 0} \omega_ {* n s} \Gamma_ {0} + i \frac {Z _ {s} \phi}{T _ {s 0}} n _ {s 0} \omega_ {* T s} \left[ b _ {s} \Gamma_ {0} - b _ {s} \Gamma_ {1} \right]} _ {\text {Diamagnetic drift}} \underbrace {+ \delta \boldsymbol {B} \cdot \nabla \left(\frac {1}{Z _ {s}} \frac {\langle J _ {| | s 0} \rangle}{B _ {0}}\right)} _ {\text {Kink}} \\ \underbrace {+ \left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \delta K _ {s} \right\rangle_ {v}} = 0. \\ \end{array}
$$

(21)

From Eqs. (4) and (8), we have:

$$
\sum_ {s} \frac {\left\langle J _ {| | s} \right\rangle}{B _ {0}} = i \frac {c ^ {2}}{4 \pi \omega} \frac {1}{B _ {0}} \nabla_ {\perp} ^ {2} \left(\boldsymbol {b} _ {\mathbf {0}} \cdot \nabla \delta \psi\right). \tag {22}
$$

Eqs. (3), (21) and (22) give the vorticity equation as:

$$
\underbrace {\boldsymbol {B _ {0}} \cdot \nabla \left[ \frac {1}{B _ {0}} \nabla_ {\perp} ^ {2} \left(\boldsymbol {b _ {0}} \cdot \nabla \delta \psi\right) \right]} _ {\text {Fieldline bending}} \underbrace {- \frac {\omega^ {2}}{V _ {A} ^ {2}} \left[ \frac {1}{\rho_ {t h i} ^ {2}} \frac {n _ {i 0}}{n _ {0}} \left(1 - \Gamma_ {0} \left(b _ {i}\right)\right) + \frac {1}{\rho_ {t h f} ^ {2}} \frac {m _ {f}}{m _ {i}} \frac {n _ {f 0}}{n _ {0}} \left(1 - \Gamma_ {0} \left(b _ {f}\right)\right) \right] \phi} _ {\text {Inertia}}
$$

$$
\underbrace {- \frac {\omega^ {2}}{V _ {A} ^ {2}} \left[ \frac {1}{\rho_ {t h i} ^ {2}} \frac {n _ {i 0}}{n _ {0}} \frac {\omega_ {* n i}}{\omega} \Gamma_ {0} (b _ {i}) - \frac {1}{\rho_ {t h i} ^ {2}} \frac {n _ {i 0}}{n _ {0}} \frac {\omega_ {* T i}}{\omega} (b _ {i} \Gamma_ {0} (b _ {i}) - b _ {i} \Gamma_ {1} (b _ {i})) \right]} _ {\text {Thermal ion diamagnetic drift}} \phi \underbrace {- \frac {\omega^ {2}}{V _ {A} ^ {2}} \frac {1}{\rho_ {s} ^ {2}} \frac {m _ {p}}{m _ {i}} \frac {\omega_ {* n e}}{\omega} \phi} _ {\text {Electron diamagnetic drift}}
$$

$$
\underbrace {- \frac {\omega^ {2}}{V _ {A} ^ {2}} \left[ \frac {1}{\rho_ {t h f} ^ {2}} \frac {m _ {f}}{m _ {i}} \frac {n _ {f 0}}{n _ {0}} \frac {\omega_ {* n f}}{\omega} \Gamma_ {0} (b _ {f}) - \frac {1}{\rho_ {t h f} ^ {2}} \frac {m _ {f}}{m _ {i}} \frac {n _ {f 0}}{n _ {0}} \frac {\omega_ {* T f}}{\omega} (b _ {f} \Gamma_ {0} (b _ {f}) - b _ {f} \Gamma_ {1} (b _ {f})) \right] \phi} _ {E P d i a m a g n e t i c d r i f t}
$$

$$
\underbrace {- \frac {4 \pi i \omega}{c B _ {0}} \boldsymbol {b} _ {\boldsymbol {0}} \times \boldsymbol {\kappa} \cdot \nabla \delta \psi \left\{Z _ {i} n _ {i 0} \left[ 2 \Gamma_ {0} \left(b _ {i}\right) + b _ {i} \left(\Gamma_ {1} \left(b _ {i}\right) - \Gamma_ {0} \left(b _ {i}\right)\right) \right] + Z _ {f} n _ {f 0} \left[ 2 \Gamma_ {0} \left(b _ {f}\right) + b _ {f} \left(\Gamma_ {1} \left(b _ {f}\right) - \Gamma_ {0} \left(b _ {f}\right)\right) \right] - 2 e n _ {0} \right\}} _ {\text {Interchange with adiabatic pressure(only FLR effect)}}
$$

$$
\underbrace {+ \frac {8 \pi}{B _ {0} ^ {2}} \boldsymbol {b} _ {\mathbf {0}} \times \boldsymbol {\kappa} \cdot \nabla (\nabla \delta \psi \times \boldsymbol {b} _ {\mathbf {0}} \cdot \nabla \mathbb {P} _ {0})} _ {\text {Interchange}} \underbrace {- \frac {4 \pi}{c} \nabla (\boldsymbol {b} _ {\mathbf {0}} \cdot \nabla \delta \psi) \times \boldsymbol {b} _ {\mathbf {0}} \cdot \nabla \left(\frac {J _ {| | 0}}{B _ {0}}\right)} _ {\text {Kink}} \underbrace {- \frac {4 \pi i \omega}{c ^ {2}} \sum_ {s} Z _ {s} \left\langle J _ {0} \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \delta K _ {s} \right\rangle_ {v}} _ {\text {Nonadiabatic effect}} = 0, \tag {23}
$$

where $\begin{array} { r } { \rho _ { t h i } = \sqrt { T _ { i } / m _ { i } } / \left( \frac { Z _ { i } B _ { 0 } } { c m _ { i } } \right) } \end{array}$ and $\begin{array} { r } { \rho _ { t h f } = \sqrt { T _ { f } / m _ { f } } / \left( \frac { Z _ { f } B _ { 0 } } { c m _ { f } } \right) } \end{array}$ cmf are the thermal ion and EP thermal cyclotronradius respectively, and $\begin{array} { r } { \rho _ { s } = \sqrt { T _ { e } / m _ { p } } / \left( \frac { e B _ { 0 } } { c m _ { p } } \right) } \end{array}$ is the proton cyclotron radius.

Considering the quasi-neutrality condition $Z _ { i } n _ { i 0 } + Z _ { f } n _ { f 0 } - e n _ { 0 } = 0$ , the electron drift term cancels with

part of thermal ion and EP drifts, thus Eq.(23) can be simplified as:

$$
\begin{array}{l} \underbrace {\boldsymbol {B _ {0}} \cdot \nabla \left[ \frac {1}{B _ {0}} \nabla_ {\perp} ^ {2} \left(\boldsymbol {b _ {0}} \cdot \nabla \delta \psi\right) \right]} _ {\text {Fieldline bending}} \underbrace {- \frac {\omega^ {2}}{V _ {A} ^ {2}} \left[ \frac {1}{\rho_ {t h i} ^ {2}} \frac {n _ {i 0}}{n _ {0}} \left(1 - \Gamma_ {0} \left(b _ {i}\right)\right) + \frac {1}{\rho_ {t h f} ^ {2}} \frac {m _ {f}}{m _ {i}} \frac {n _ {f 0}}{n _ {0}} \left(1 - \Gamma_ {0} \left(b _ {f}\right)\right) \right] \phi} _ {\text {Inertia}} \\ \underbrace {- \frac {\omega^ {2}}{V _ {A} ^ {2}} \left[ \frac {1}{\rho_ {t h i} ^ {2}} \frac {n _ {i 0}}{n _ {0}} \frac {\omega_ {* n i}}{\omega} \left(\Gamma_ {0} (b _ {i}) - 1\right) - \frac {1}{\rho_ {t h i} ^ {2}} \frac {n _ {i 0}}{n _ {0}} \frac {\omega_ {* T i}}{\omega} (b _ {i} \Gamma_ {0} (b _ {i}) - b _ {i} \Gamma_ {1} (b _ {i})) \right] \phi} _ {\text {Thermal ion diamagnetic drift(only FLR effect)}} \\ \underbrace {- \frac {\omega^ {2}}{V _ {A} ^ {2}} \left[ \frac {1}{\rho_ {t h f} ^ {2}} \frac {m _ {f}}{m _ {i}} \frac {n _ {f 0}}{n _ {0}} \frac {\omega_ {* n f}}{\omega} \left(\Gamma_ {0} \left(b _ {f}\right) - 1\right) - \frac {1}{\rho_ {t h f} ^ {2}} \frac {m _ {f}}{m _ {i}} \frac {n _ {f 0}}{n _ {0}} \frac {\omega_ {* T f}}{\omega} \left(b _ {f} \Gamma_ {0} \left(b _ {f}\right) - b _ {f} \Gamma_ {1} \left(b _ {f}\right)\right) \right] \phi} _ {E P d i a m a g n e t i c d r i f t (o n l y F L R e f f e c t)} \\ \underbrace {- \frac {4 \pi i \omega}{c B _ {0}} \boldsymbol {b} _ {\boldsymbol {0}} \times \boldsymbol {\kappa} \cdot \nabla \delta \psi \left\{Z _ {i} n _ {i 0} \left[ 2 \left(\Gamma_ {0} \left(b _ {i}\right) - 1\right) + b _ {i} \left(\Gamma_ {1} \left(b _ {i}\right) - \Gamma_ {0} \left(b _ {i}\right)\right) \right] + Z _ {f} n _ {f 0} \left[ 2 \left(\Gamma_ {0} \left(b _ {f}\right) - 1\right) + b _ {f} \left(\Gamma_ {1} \left(b _ {f}\right) - \Gamma_ {0} \left(b _ {f}\right)\right) \right] \right\}} _ {\text {Interchange with adiabatic pressure(only FLR effect)}} \\ \underbrace {+ \frac {8 \pi}{B _ {0} ^ {2}} \boldsymbol {b} _ {\mathbf {0}} \times \boldsymbol {\kappa} \cdot \nabla (\nabla \delta \psi \times \boldsymbol {b} _ {\mathbf {0}} \cdot \nabla \mathbb {P} _ {0})} _ {\text { Interchange   with   convective   pressure }} \underbrace {- \frac {4 \pi}{c} \nabla (\boldsymbol {b} _ {\mathbf {0}} \cdot \nabla \delta \psi) \times \boldsymbol {b} _ {\mathbf {0}} \cdot \nabla \left(\frac {J _ {| | 0}}{B _ {0}}\right)} _ {\text { Kink }} \underbrace {- \frac {4 \pi i \omega}{c ^ {2}} \sum_ {s} Z _ {s} \left\langle J _ {0} \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \delta K _ {s} \right\rangle_ {v}} _ {\text { Nonadiabatic   effect }} = 0, \tag {24} \\ \end{array}
$$

where the generalized equilibrium pressure in GK framework is:

$$
\begin{array}{l} \nabla \mathbb {P} _ {0} = \nabla P _ {i 0} + T _ {i 0} \nabla n _ {i 0} \left[ \left(\Gamma_ {0} (b _ {i}) - 1\right) + \frac {1}{2} b _ {i} \left(\Gamma_ {1} (b _ {i}) - \Gamma_ {0} (b _ {i})\right) \right] + n _ {i 0} \nabla T _ {i 0} \left[ (b _ {i} - 1) ^ {2} \Gamma_ {0} (b _ {i}) - 1 + \frac {1}{2} b _ {i} \Gamma_ {1} (b _ {i}) (3 - 2 b _ {i}) \right] \\ + \nabla P _ {f 0} + T _ {f 0} \nabla n _ {f 0} \left[ (\Gamma_ {0} (b _ {f}) - 1) + \frac {b _ {f}}{2} (\Gamma_ {1} (b _ {f}) - \Gamma_ {0} (b _ {f})) \right] + n _ {f 0} \nabla T _ {f 0} \left[ (b _ {f} - 1) ^ {2} \Gamma_ {0} (b _ {f}) - 1 + \frac {b _ {f}}{2} \Gamma_ {1} (b _ {f}) (3 - 2 b _ {f}) \right] \\ + \nabla P _ {e 0}. \tag {25} \\ \end{array}
$$

The gyrokinetic equation for the non-adiabatic distribution function of $\mathrm { \ ' } _ { \mathrm { S } } \mathrm { \ ' }$ species is:

$$
\begin{array}{l} \frac {\partial \delta K _ {s}}{\partial t} + \left(v _ {| |} \mathbf {b} _ {\mathbf {0}} + \mathbf {v} _ {\mathbf {d}}\right) \cdot \nabla \delta K _ {s} = - i \frac {Z _ {s}}{T _ {s}} \omega (\delta \phi - \delta \psi) J _ {0} F _ {0} + i \frac {Z _ {s}}{T _ {s}} \omega_ {* p s} (\delta \phi - \delta \psi) J _ {0} F _ {0} \tag {26} \\ - \frac {Z _ {s}}{T _ {s}} \mathbf {v} _ {\mathbf {d}} \cdot \nabla \delta \psi J _ {0} F _ {0} + \frac {Z _ {s}}{T _ {s}} \frac {\omega_ {* p s}}{\omega} \mathbf {v} _ {\mathbf {d}} \cdot \nabla \delta \psi J _ {0} F _ {0}, \\ \end{array}
$$

$$
\delta K _ {s} = \frac {1}{\omega - k _ {| |} v _ {| |} - \omega_ {d}} \left[ \frac {Z _ {s}}{T _ {s}} \omega (\delta \phi - \delta \psi) J _ {0} F _ {0} - \frac {Z _ {s}}{T _ {s}} \omega_ {* p s} (\delta \phi - \delta \psi) J _ {0} F _ {0} - i \frac {Z _ {s}}{T _ {s}} \mathbf {v} _ {\mathbf {d}} \cdot \nabla \delta \psi J _ {0} F _ {0} + i \frac {Z _ {s}}{T _ {s}} \frac {\omega_ {* p s}}{\omega} \mathbf {v} _ {\mathbf {d}} \cdot \nabla \delta \psi J _ {0} F _ {0} \right] \tag {27}
$$

the KPC term in Eq. (24) is:

$$
- \frac {4 \pi i \omega}{c ^ {2}} \sum_ {s} Z _ {s} \left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \delta K _ {s} \right\rangle_ {v} \approx 4 \frac {v _ {t s} ^ {2}}{V _ {A} ^ {2}} \frac {n _ {s}}{n _ {0}} \frac {m _ {s}}{m _ {i}} \delta \psi \left(\frac {\mathbf {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla\right) ^ {2} \left[ \left(1 - \frac {\omega_ {* n s}}{\omega}\right) F - \frac {\omega_ {* T s}}{\omega} G \right], (2 8)
$$

where $\begin{array} { r } { v _ { t s } = \sqrt { T _ { s } / m _ { s } } , F = \xi ^ { 2 } \left( \xi ^ { 2 } + \frac { 3 } { 2 } \right) + \xi \left( \xi ^ { 4 } + \xi ^ { 2 } + \frac { 1 } { 2 } \right) Z \left( \xi \right) \mathrm { a n d } G = \xi ^ { 2 } \left( \xi ^ { 4 } + \xi ^ { 2 } + 2 \right) + \xi \left( \xi ^ { 6 } + \frac { 1 } { 2 } \xi ^ { 4 } + \xi ^ { 2 } + \frac { 3 } { 4 } \right) Z \left( \xi \right) . } \end{array}$

For thermal ions, $\xi _ { i } \gg 1$ , then $F \approx - { \frac { 7 } { 4 } }$ and $G \approx - \frac { 7 } { 2 }$ .

# 3 Simplified Vorticity Equation

We use Taylor expansion based on small parameter $b < 1$ to approximate the functions $\Gamma _ { 0 } \left( b \right) = I _ { 0 } \left( b \right) e ^ { - b }$ and$\Gamma _ { 1 } \left( b \right) = I _ { 1 } \left( b \right) e ^ { - b }$ as:

$$
\Gamma_ {0} (b) = I _ {0} (b) e ^ {- b} \approx \left(1 + \frac {1}{4} b ^ {2}\right) \left(1 - b + \frac {b ^ {2}}{2}\right) \approx 1 - b + \frac {3}{4} b ^ {2}, \tag {29}
$$

$$
\Gamma_ {1} (b) = I _ {1} (b) e ^ {- b} \approx \frac {b}{2} (1 - b) = \frac {b}{2} - \frac {b ^ {2}}{2}.
$$

Thus $\operatorname { E q . }$ (24) can be simplified as:

$$
\underbrace {\frac {\omega^ {2}}{V _ {A} ^ {2}} \left\{\frac {n _ {i 0}}{n _ {0}} \left[ 1 - \frac {\omega_ {* p i}}{\omega} + \frac {3}{4} b _ {i} \left(- 1 + \frac {\omega_ {* p i}}{\omega} + \frac {\omega_ {* T i}}{\omega}\right) \right] + \frac {m _ {f}}{m _ {i}} \frac {n _ {f 0}}{n _ {0}} \left[ 1 - \frac {\omega_ {* p f}}{\omega} + \frac {3}{4} b _ {f} \left(- 1 + \frac {\omega_ {* p f}}{\omega} + \frac {\omega_ {* T f}}{\omega}\right) \right] \right\} \nabla_ {\perp} ^ {2} \phi} _ {i n e r t i a}
$$

$$
\underbrace {+ \boldsymbol {B _ {0}} \cdot \nabla \left[ \frac {1}{B _ {0}} \nabla_ {\perp} ^ {2} (\boldsymbol {b _ {0}} \cdot \nabla \delta \psi) \right]} _ {\text {Fieldline bending}} \underbrace {+ \frac {8 \pi}{B _ {0} ^ {2}} \boldsymbol {b _ {0}} \times \boldsymbol {\kappa} \cdot \nabla (\nabla \delta \psi \times \boldsymbol {b _ {0}} \cdot \nabla \mathbb {P} _ {0})} _ {\text {Interchange with convective pressure}} \underbrace {- \frac {4 \pi}{c} \nabla (\boldsymbol {b _ {0}} \cdot \nabla \delta \psi) \times \boldsymbol {b _ {0}} \cdot \nabla \left(\frac {J _ {| | 0}}{B _ {0}}\right)} _ {\text {Kink}}
$$

$$
\underbrace {+ \frac {8 \pi i \omega}{c B _ {0}} \boldsymbol {b _ {0}} \times \boldsymbol {\kappa} \cdot \nabla \delta \psi \left(\frac {3}{2} b _ {i} Z _ {i} n _ {i 0} + \frac {3}{2} b _ {f} Z _ {f} n _ {f 0}\right)} = 0,
$$

| {z }Interchange with adiabatic pressure(only F LR ef f ect)

(30)

$$
\underbrace {\frac {\omega^ {2}}{V _ {A} ^ {2}} \left\{\frac {n _ {i 0}}{n _ {0}} \left[ 1 - \frac {\omega_ {* p i}}{\omega} + \frac {3}{4} b _ {i} \left(- 1 + \frac {\omega_ {* p i}}{\omega} + \frac {\omega_ {* T i}}{\omega}\right) \right] + \frac {m _ {f}}{m _ {i}} \frac {n _ {f 0}}{n _ {0}} \left[ 1 - \frac {\omega_ {* p f}}{\omega} + \frac {3}{4} b _ {f} \left(- 1 + \frac {\omega_ {* p f}}{\omega} + \frac {\omega_ {* T f}}{\omega}\right) \right] \right\} \nabla_ {\perp} ^ {2} \phi} _ {i n e r t i a}
$$

$$
\underbrace {+ \boldsymbol {B _ {0}} \cdot \nabla \left[ \frac {1}{B _ {0}} \nabla_ {\perp} ^ {2} \left(\boldsymbol {b _ {0}} \cdot \nabla \delta \psi\right) \right]} _ {\text {Fieldline bending}} \underbrace {- \frac {4 \pi}{c} \nabla \left(\boldsymbol {b _ {0}} \cdot \nabla \delta \psi\right) \times \boldsymbol {b _ {0}} \cdot \nabla \left(\frac {J _ {| | 0}}{B _ {0}}\right)} _ {\text {Kink}} \underbrace {+ \frac {8 \pi}{B _ {0} ^ {2}} \boldsymbol {b _ {0}} \times \boldsymbol {\kappa} \cdot \nabla \left(\nabla \delta \psi \times \boldsymbol {b _ {0}} \cdot \nabla \mathbb {P} _ {0}\right)} _ {\text {Interchange with convective pressure}}
$$

$$
- \frac {4 \pi i \omega}{c ^ {2}} \sum_ {s} Z _ {s} \left\langle J _ {0} \boldsymbol {v _ {d}} \cdot \nabla \delta K _ {s} \right\rangle_ {v} = 0,
$$

{zCompressible kinetic ef f ect

(31)

and $\nabla \mathbb { P } _ { 0 }$ is simplified as:

$$
\nabla \mathbb {P} _ {0} = \nabla P _ {i 0} + \nabla P _ {f 0} + \nabla P _ {e 0} - \frac {3}{2} b _ {i} (\nabla P _ {i 0} + n _ {i 0} \nabla T _ {i 0}) - \frac {3}{2} b _ {f} (\nabla P _ {f 0} + n _ {f 0} \nabla T _ {f 0}) \tag {32}
$$

# A Useful relations

$$
\int_ {0} ^ {\infty} x e ^ {- x ^ {2} / 2} J _ {p} ^ {2} \left(\sqrt {b _ {s}} x\right) d x = e ^ {- b _ {s}} I _ {p} \left(b _ {s}\right) \tag {33}
$$

$$
\int_ {0} ^ {\infty} x ^ {3} e ^ {- x ^ {2} / 2} J _ {p} ^ {2} \left(\sqrt {b _ {s}} x\right) d x = \underbrace {2 e ^ {- b _ {s}} \left[ \left(1 - b _ {s} + p\right) I _ {p} \left(b _ {s}\right) + b _ {s} I _ {p + 1} \left(b _ {s}\right) \right]} _ {G _ {p} \left(b _ {s}\right)} \tag {34}
$$

$$
\int_ {0} ^ {\infty} x ^ {5} e ^ {- x ^ {2} / 2} J _ {p} ^ {2} \left(\sqrt {b _ {s}} x\right) d x = 4 G _ {p} \left(b _ {s}\right) + 2 p G _ {p} \left(b _ {s}\right) - 4 b _ {s} \left[ \Gamma_ {p} \left(b _ {s}\right) - \Gamma_ {p + 1} \left(b _ {s}\right) \right] + 2 b _ {s} \left[ G _ {p + 1} \left(b _ {s}\right) - G _ {p} \left(b _ {s}\right) \right] \tag {35}
$$

$$
\delta f _ {s} = \underbrace {- \frac {Z _ {s}}{T _ {s 0}} (\phi - \delta \psi) J _ {0} (k _ {\perp} \rho_ {s}) F _ {s 0} - \frac {Z _ {s}}{T _ {s 0}} \delta \psi J _ {0} (k _ {\perp} \rho_ {s}) \frac {\omega_ {* n s}}{\omega} \left[ 1 + \eta_ {s} \left(\frac {m v _ {| |} ^ {2} + 2 \mu B _ {0}}{2 T _ {s 0}} - \frac {3}{2}\right) \right] F _ {s 0}} _ {\text {Adiabatic}} + \delta K _ {s}, \tag {36}
$$

# References



[1] Fulvio Zonca, Liu Chen and Robert A. Santoro, Kinetic theory of low-frequency Alfven modes in tokamaks,Plasma Phys. Control. Fusion 38, 2011-2028 (1996).





[2] Fulvio Zonca, Liu Chen, Robert A. Santoro and J. Q. Dong, Existence of discrete modes in an unstableshear Alfven continuous spectrum, Plasma Phys. Control. Fusion 40, 2009-2021 (1998).





[3] Fulvio Zonca, Liu Chen, J. Q. Dong and Robert A. Santoro, Existence of ion temperature gradient drivenshear Alfven instabilities in tokamaks, Phys. Plasmas 6, 5 (1999).





[4] I. Holod, W. L. Zhang, Y. Xiao and Z. Lin, Electromagnetic formulation of global gyrokinetic particlesimulation in toroidal geometry, Phys. Plasmas 16, 122307 (2009).





[5] W. Deng, Z. Lin and I. Holod, Gyrokinetic simulation model for kinetic magnetohydrodynamics proccessesin magnetized plasmas, Nucl. Fusion 52, 023005 (2012).

