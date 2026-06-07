# 2. GTC平行一阶矩动量方程 与 Park et.al(1999) 和 M3D-C1-K kinetic方程 对照

# GTC:

Final Momentum Equation (Bottom Right):

$$
\begin{array}{l} 0 = \frac {\partial}{\partial t} (m n _ {0} \delta u _ {\parallel}) + \nabla \cdot \left[ m n _ {0} u _ {\parallel} (\mathbf {V} _ {E} + \mathbf {V} _ {g}) + m n _ {0} (u _ {\parallel 0} + \delta u _ {\parallel}) (\mathbf {V} _ {E} + \mathbf {V} _ {b \parallel}) \right] \\ + \nabla \cdot \left[ \delta P _ {\perp} \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} + (P _ {\parallel 0} + \delta P _ {\parallel}) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \right] + \delta P _ {\perp} \mathbf {b} _ {0} \cdot \frac {\nabla B _ {0}}{B _ {0}} + (P _ {\perp 0} + \delta P _ {\perp}) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \frac {\nabla B _ {0}}{B _ {0}} \\ + Z \left(n _ {0} + \delta n\right) \mathbf {b} _ {0} \cdot \nabla \phi + Z \left(n _ {0} + \delta n\right) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \nabla \phi \\ + (P _ {\perp 0} + \delta P _ {\perp}) \mathbf {b} _ {0} \cdot \frac {\nabla \delta B _ {\parallel}}{B _ {0}} + (P _ {\perp 0} + \delta P _ {\perp}) \frac {\delta \mathbf {B} _ {\perp}}{B _ {0}} \cdot \frac {\nabla \delta B _ {\parallel}}{B _ {0}} + (n q \delta n) \frac {\partial A _ {\parallel}}{\partial t} \tag {15} \\ \end{array}
$$

Park et.al (1999) [44]:

AI识图

$$
\begin{array}{l} \rho \left[ \frac {\partial v _ {\parallel}}{\partial t} + (\boldsymbol {v} _ {\perp} + v _ {\parallel} \boldsymbol {b}) \cdot \nabla v _ {\parallel} \right] = - \nabla_ {\parallel} \cdot \left[ P _ {i \parallel} \boldsymbol {b b} + P _ {i \perp} (\boldsymbol {I} - \boldsymbol {b b}) \right] \\ - \nabla_ {\parallel} \cdot \left[ P _ {f \parallel} \boldsymbol {b b} + P _ {f \perp} (\boldsymbol {I} - \boldsymbol {b b}) \right] - \nabla_ {\parallel} p _ {e}. \tag {2.23} \\ \end{array}
$$

对比三种方案，考虑平行方向动量方程的压强耦合：

1. 已知在理想磁流体情况下Park et al. (1999) 中的压强耦合方案与M3D-C1-K的耦合方案是等价的(C.Liu 2022 JPP)

2. 不考虑修正项时Park et al. (1999) 与GTC平行一阶矩方程严格一致

3. GTC平行方向一阶矩方程包含了漂移、压强垂直磁场修正项和平行电场 M3D-C1-K kinetic方程中包含漂移和平行电场，Park(1999)都没有包含

M3D-C1-K:

$$
\boldsymbol {B} ^ {\star} = \boldsymbol {B} + \frac {m V _ {\parallel}}{q} \nabla \times \boldsymbol {b},
$$

$$
B ^ {\star} = B ^ {\star} \cdot b,
$$

$$
\frac {\mathrm{d} X}{\mathrm{d} t} = \frac {1}{B ^ {*}} \left[ V _ {\|} B ^ {*} - b \times \left(E - \frac {\mu}{q} \nabla B\right) \right]
$$

$$
m \frac {\mathrm{d} V _ {\parallel}}{\mathrm{d} t} = \frac {1}{B ^ {\star}} B ^ {\star} \cdot (q E - \mu \nabla B),
$$

$$
E ^ {\star} = E - \frac {1}{n _ {e} e} \nabla_ {\|} p _ {e}.
$$

$$
\frac {\mathrm{d} w}{\mathrm{d} t} = - \alpha \left[ \left(\frac {\mathrm{d} X}{\mathrm{d} t}\right) _ {1} \cdot \nabla + \left(\frac {\mathrm{d} \mathcal {E}}{\mathrm{d} t}\right) _ {1} \frac {\partial}{\partial \mathcal {E}} + \left(\frac {\mathrm{d} \xi}{\mathrm{d} t}\right) _ {1} \frac {\partial}{\partial \xi} \right] \ln f _ {0},
$$

$$
\delta n _ {i, f} (\boldsymbol {x}) = \sum_ {k _ {i, f}} \left(w _ {k _ {i, f}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {\star}}\right) S \left(\boldsymbol {x} - \boldsymbol {x} _ {k _ {i, f}}\right),
$$

$$
\delta \rho = m _ {i} \delta n _ {i} + m _ {f} \delta n _ {f},
$$

$$
\delta n _ {e} = Z _ {i} \delta n _ {i} + Z _ {f} \delta n _ {f},
$$

$$
\delta v _ {\parallel} (\boldsymbol {x}) = \frac {1}{n _ {e 0} + \delta n _ {e}} \left[ \sum_ {k _ {i}} Z _ {i} V _ {\parallel , k _ {i}} \left(w _ {k _ {i}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {*}}\right) S (\boldsymbol {x} - \boldsymbol {x} _ {k}) - Z _ {i} n _ {i 0} v _ {\parallel i, 0} \right.
$$

$$
\left. + \sum_ {k _ {f}} Z _ {f} V _ {\parallel , k _ {f}} \left(w _ {k _ {f}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {\star}}\right) S (\boldsymbol {x} - \boldsymbol {x} _ {k}) - Z _ {f} n _ {f 0} v _ {\parallel f, 0} \right],
$$

$$
\delta P _ {\parallel i, f} (\boldsymbol {x}) = \sum_ {k _ {i, f}} m _ {i, f} V _ {\parallel , k _ {i, f}} ^ {2} \left(w _ {k _ {i, f}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {\star}}\right) S \left(\boldsymbol {x} - \boldsymbol {x} _ {k _ {i, f}}\right),
$$

$$
\text {含} \delta P _ {\perp i, f} (\boldsymbol {x}) = \sum_ {k _ {i, f}} \mu_ {k _ {i, f}} B _ {0} \left(w _ {k _ {i, f}} + \frac {\delta B _ {\parallel}}{B _ {0} ^ {\star}} + \frac {\delta B _ {\parallel}}{B _ {0}}\right) S \left(\boldsymbol {x} - \boldsymbol {x} _ {k _ {i, f}}\right).
$$