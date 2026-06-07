Left Page: GTC Formulation & Momentum Equation Setup

GTC formulation:

$$
\frac {d}{d t} f _ {s} (\mathbf {X}, \mu , v _ {\parallel}, t) \equiv \left[ \frac {\partial}{\partial t} + \dot {\mathbf {X}} \cdot \nabla + \dot {v} _ {\parallel} \frac {\partial}{\partial v _ {\parallel}} \right] f _ {s} = 0
$$

Equations of Motion:

$$
\dot {\mathbf {X}} = v _ {\parallel} \frac {\mathbf {B} _ {0} ^ {*} + \left\langle \delta \mathbf {B} _ {\perp} \right\rangle}{B _ {\parallel} ^ {*}} + \frac {\mathbf {b} _ {0}}{B _ {\parallel} ^ {*}} \times \left[ \frac {\mu \nabla B _ {0}}{Z _ {s}} + \nabla \left(\left\langle \phi \right\rangle - \left\langle A _ {\parallel} \cdot v _ {\perp} \right\rangle + \psi_ {N L}\right) \right]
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

Term 1 (Time Derivative):

$$
\int v _ {\parallel} \frac {\partial}{\partial t} (B _ {\parallel} ^ {*} f) d \mu d v _ {\parallel} = \frac {\partial}{\partial t} \int B _ {\parallel} ^ {*} v _ {\parallel} f d \mu d v _ {\parallel} = \frac {\partial}{\partial t} [ m n _ {0} (u _ {\parallel 0} + \delta u _ {\parallel}) ]
$$

Term 2 (Divergence):

$$
\int v _ {\parallel} \nabla \cdot (\dot {\mathbf {X}} B _ {\parallel} ^ {*} f) d \mu d v _ {\parallel}
$$

$$
= \nabla \cdot \int \left[ v _ {\parallel} ^ {2} \left(\mathbf {B} _ {0} ^ {*} + \delta \mathbf {B} _ {\perp}\right) + \frac {v _ {\parallel} \mathbf {b} _ {0}}{Z _ {s}} \times \left[ \mu \nabla B _ {0} + Z _ {s} \nabla (\phi - A _ {\parallel} v _ {\perp}) \right] \right] f
$$

$$
= (P _ {\parallel 0} + \delta P _ {\parallel}) (\mathbf {b} _ {0} + \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}}) + m n _ {0} (u _ {\parallel 0} + \delta u _ {\parallel}) (\mathbf {V} _ {c} + \mathbf {V} _ {g} + \mathbf {V} _ {E} + \mathbf {V} _ {b _ {\parallel}}) \tag {9}
$$

Right Page: Expansion & Final Result

Integration by Parts on   $\dot{v}_{\parallel}$   term:

$$
\begin{array}{l} \int v _ {\parallel} \frac {\partial}{\partial v _ {\parallel}} (\dot {v} _ {\parallel} B _ {\parallel} ^ {*} f) d \mu d v _ {\parallel} = - \int \dot {v} _ {\parallel} B _ {\parallel} ^ {*} f d \mu d v _ {\parallel} (10) \\ = \int \frac {f}{m} \left(\left(\mathbf {B} _ {0} ^ {*} + \delta \mathbf {B} _ {\perp}\right) \cdot \left[ \mu \nabla B _ {0} + Z _ {s} \nabla \phi - \dots \right] + Z _ {s} B _ {\parallel} ^ {*} \frac {\partial A _ {\parallel}}{\partial t}\right) d \mu d v _ {\parallel} (11) \\ \end{array}
$$

(2) Using relations:  $(P_{\perp 0} + \delta P_{\perp})\mathbf{b}_0\cdot \frac{\nabla B_0}{B_0}$

Grouped Terms:

$$
\begin{array}{l} \int \frac {f}{m} \mathbf {B} _ {0} ^ {*} \cdot Z \nabla \phi d \mu d v _ {\parallel} \simeq \mathbf {b} _ {0} \cdot Z \nabla \phi \int \frac {B _ {\parallel} ^ {*}}{m} (f _ {0} + \delta f) d \mu d v _ {\parallel} (3) \\ = Z (n _ {0} + \delta n) \mathbf {b} _ {0} \cdot \nabla \phi (12) \\ \int \frac {f}{m} \delta \mathbf {B} _ {\perp} \cdot Z \nabla \phi d \mu d v _ {\parallel} \simeq \frac {\delta \mathbf {B} _ {\perp}}{B _ {\parallel} ^ {*}} \cdot Z \nabla \phi \int \frac {B _ {\parallel} ^ {*}}{m} (f _ {0} + \delta f) d \mu d v _ {\parallel} (4) \\ = Z (n _ {0} + \delta n) \frac {\delta \mathbf {B} _ {\perp}}{B _ {\parallel} ^ {*}} \cdot \nabla \phi (5) \\ \end{array}
$$

(6) Drift Velocity Definitions:

AI璇嗗浘

$$
\mathbf {v} _ {d} = \frac {v _ {\parallel} ^ {2}}{\Omega_ {s}} \mathbf {b} _ {0} \times (\mathbf {b} _ {0} \cdot \nabla \mathbf {b} _ {0}), \quad \int \frac {1}{B} (\mathbf {b} _ {0} \times \mu \nabla B _ {\parallel}) v _ {\parallel} (f _ {0} + \delta f) d \mu d v _ {\parallel} \tag {14}
$$

(7)

Final Momentum Equation (Bottom Right):

$$
\begin{array}{l} 0 = \frac {\partial}{\partial t} (m n _ {0} \delta u _ {\parallel}) + \nabla \cdot \left[ m n _ {0} u _ {\parallel} (\mathbf {V} _ {E} + \mathbf {V} _ {g}) + m n _ {0} (u _ {\parallel 0} + \delta u _ {\parallel}) (\mathbf {V} _ {E} + \mathbf {V} _ {b \parallel}) \right] \\ + \nabla \cdot \left[ \delta P _ {\perp} \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} + (P _ {\parallel 0} + \delta P _ {\parallel}) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \right] + \delta P _ {\perp} \mathbf {b} _ {0} \cdot \frac {\nabla B _ {0}}{B _ {0}} + (P _ {\perp 0} + \delta P _ {\perp}) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \frac {\nabla B _ {0}}{B _ {0}} \\ + Z (n _ {0} + \delta n) \mathbf {b} _ {0} \cdot \nabla \phi + Z (n _ {0} + \delta n) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \nabla \phi \\ + (P _ {\perp 0} + \delta P _ {\perp}) \mathbf {b} _ {0} \cdot \frac {\nabla \delta B _ {\parallel}}{B _ {0}} + (P _ {\perp 0} + \delta P _ {\perp}) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \frac {\nabla \delta B _ {\parallel}}{B _ {0}} + (n q \delta n) \frac {\partial A _ {\parallel}}{\partial t} \tag {15} \\ \end{array}
$$
