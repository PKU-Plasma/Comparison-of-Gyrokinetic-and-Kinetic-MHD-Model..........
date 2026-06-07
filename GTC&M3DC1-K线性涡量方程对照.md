# 3.GTC线性涡量方程[J.Bao 22 Note]与M3D-C1-K垂直动量方程对照

# M3D-C1-K垂直动量方程对应涡量方程

Chang Liu et al. (2022) Eq. (2.1):

$$
\rho \left(\frac {\partial \pmb {v}}{\partial t} + \pmb {v} \cdot \nabla \pmb {v}\right) ^ {\boxed {\text {AI识图}} \searrow} = \pmb {J} \times \pmb {B} - \nabla \cdot \pmb {P} _ {t o t}
$$

$$
\underbrace {\nabla \cdot \left[ \frac {\rho_ {0}}{B _ {0} ^ {2}} \left(\frac {\partial}{\partial t} + \boldsymbol {v} _ {0} \cdot \nabla\right) \nabla_ {\perp} \phi \right]} _ {\text {1. Inertia + Doppler}} + \underbrace {\nabla \cdot \left[ \frac {\rho_ {0}}{B _ {0} ^ {2}} \boldsymbol {B} _ {0} \times (\boldsymbol {v} _ {E} \cdot \nabla \boldsymbol {v} _ {0}) \right]} _ {\text {2. Shear Flow (KH)}} + \underbrace {\boldsymbol {B} _ {0} \cdot \nabla \left(\frac {J _ {\parallel 1}}{B _ {0}}\right)} _ {\text {3. Field Line Bending}} + \underbrace {\nabla \cdot \left[ \frac {\boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \times (\boldsymbol {J} _ {0} \times \boldsymbol {B} _ {1}) \right]} _ {\text {4. Kink Drive}} + \underbrace {\nabla \cdot \left[ \frac {\boldsymbol {B} _ {0} \times \nabla \cdot \boldsymbol {P} _ {t o t , 1}}{B _ {0} ^ {2}} \right]} _ {\text {5. Pressure / Kinetic}} = 0
$$

结论3：对比GTC线性涡量方程[J.Bao 22 Note]，可以发现几点：

$$
\begin{array}{l} \frac {\partial \left\langle \delta n _ {s} \right\rangle}{\partial t} + \underbrace {+ \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {1}{Z _ {s}} \frac {\left\langle J _ {| | s} \right\rangle}{B _ {0}}\right)} _ {\text {Fieldline bending}} - \underbrace {- 2 \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b} _ {0} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \frac {\omega_ {* p s}}{\omega}} _ {\text {Interchange}} + \underbrace {+ \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b} _ {0} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi [ 2 \Gamma_ {0} + b _ {s} (\Gamma_ {1} - \Gamma_ {0}) ]} _ {\text {Interchange(high order)}} \\ \underbrace {- \frac {Z _ {s} n _ {s 0}}{m _ {s} \Omega_ {s}} \frac {\boldsymbol {b _ {0}} \times \nabla B _ {0}}{B _ {0}} \cdot \nabla \delta \psi \left\{\frac {\omega_ {* n s}}{\omega} \left[ 2 \left(\Gamma_ {0} - 1\right) + b _ {s} \left(\Gamma_ {1} - \Gamma_ {0}\right) \right] + \frac {\omega_ {* T s}}{\omega} \left[ 2 \left(b _ {s} - 1\right) ^ {2} \Gamma_ {0} - 2 + b _ {s} \Gamma_ {1} \left(3 - 2 b _ {s}\right) \right] \right\}} \\ \end{array}
$$

Interchange(high order)

$$
\underbrace {- i \frac {Z _ {s} \phi}{T _ {s 0}} n _ {s 0} \omega_ {* n s} \Gamma_ {0} + i \frac {Z _ {s} \phi}{T _ {s 0}} n _ {s 0} \omega_ {* T s} \left[ b _ {s} \Gamma_ {0} - b _ {s} \Gamma_ {1} \right]} _ {\text { Diamagnetic   drift }} + \underbrace {\delta \boldsymbol {B} \cdot \nabla \left(\frac {1}{Z _ {s}} \frac {\langle J _ {| | s 0} \rangle}{B _ {0}}\right)} _ {\text { Kink }}
$$

$$
\underbrace {+ \left\langle \boldsymbol {v} _ {\boldsymbol {d}} \cdot \nabla \delta K _ {s} \right\rangle_ {v}} = 0.
$$

Nonadiabatic response

1. 场线弯曲项严格一致

2.GTC作  $\delta B_{\parallel}$  修正，Kink项与M3D-C1-K严格一致

3.惯性项中GTC包含全动理学、带FLR修正的

极化电流，M3D-C1-K包含流体极限下的极化电流，这一区别在Fishbone/Kink线性阶段中影响较小

4. 交换项GTC和M3D-C1-K对于主阶严格一致；高阶项体现FLR效应，需要对比M3D-C1-K kinetic对压强的修正，对于线性阶段影响较小

5.GTC线性涡量方程不包含平衡流及其演化，但M3D-C1K可以包含因平衡流产生的Doppler频移和Shear Flow/PVG效应，因此可以考虑等离子体旋转带来的影响

6. GTC线性涡量方程中包含抗磁漂移项，而目前包括M3D-C1-K的所有MHD-Kinetic混合模拟程序(如NIMROD)均未在磁流体垂直动量方程中考虑抗磁漂移速度修正项  $V_{*pi} \cdot \nabla V$ ，其中  $V_{*P_i} = b_0 \times \nabla P_i / B_\parallel^*$ ；M3D-C1-K在加入抗磁漂移修正项后和GTC线性涡量方程中的抗磁漂移项只相差温度梯度的FLR修正，对于线性阶段目前的分析来说影响较小。这与G.Brochard et.al 22NF中GTC和M3D-C1-K，XTOR-K模拟得到的Kink增长率差异表现一致