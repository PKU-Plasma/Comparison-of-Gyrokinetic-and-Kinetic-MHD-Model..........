# 3. GTC线性涡量方程 [J.Bao 22 Note] 与 M3D-C1-K垂直动量方程 对照

# M3D-C1-K 垂直动量方程对应涡量方程

Chang Liu et al. (2022) Eq. (2.1):

$$
\rho \left(\frac {\partial \boldsymbol {v}}{\partial t} + \boldsymbol {v} \cdot \nabla \boldsymbol {v}\right) = \boldsymbol {J} \times \boldsymbol {B} - \nabla \cdot \boldsymbol {P} _ {t o t}
$$

# Linearization / 线性化:

假设平衡速度   $v_{0} \neq 0$   （例如环向旋转）。

$\pmb{v} = \pmb{v}_0 + \pmb{v}_1$  展开惯性项（左手边LHS）并保留线性项：

$$
\boldsymbol {B} = \boldsymbol {B} _ {0} + \boldsymbol {B} _ {1} \quad \mathrm{LHS} \approx \rho_ {0} \frac {\partial \boldsymbol {v} _ {1}}{\partial t} + \rho_ {0} (\boldsymbol {v} _ {0} \cdot \nabla \boldsymbol {v} _ {1}) + \rho_ {0} (\boldsymbol {v} _ {1} \cdot \nabla \boldsymbol {v} _ {0})
$$

$$
\boldsymbol {J} = \boldsymbol {J} _ {0} + \boldsymbol {J} _ {1}
$$

$$
\boldsymbol {P} _ {\text { tot }} = \boldsymbol {P} _ {0} + \boldsymbol {P} _ {1}
$$

注：  $\rho_0(\pmb {v}_0\cdot \nabla \pmb {v}_0)$  与平衡力平衡项抵消。

展开力项（右手边RHS）：

$$
\mathrm{RHS} \approx \boldsymbol {J} _ {1} \times \boldsymbol {B} _ {0} + \boldsymbol {J} _ {0} \times \boldsymbol {B} _ {1} - \nabla \cdot \boldsymbol {P} _ {1}
$$

将算符  $\nabla \cdot \left(\frac{B_0}{B_0^2} \times [\ldots]\right)$  作用于整个方程。

使用扰动速度的漂移近似：

$$
\boldsymbol {v} _ {1} \approx \boldsymbol {v} _ {E} = \frac {\boldsymbol {E} _ {1} \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}} = - \frac {\nabla_ {\perp} \phi \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}}
$$

逐项推导

$$
\mathcal {T} _ {\text { inert }} = \nabla \cdot \left(\frac {\boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \times \rho_ {0} \frac {\partial \boldsymbol {v} _ {1}}{\partial t}\right)
$$

代入  $v_{1}$

$$
\mathcal {T} _ {\text { inert }} = - \nabla \cdot \left(\frac {\rho_ {0}}{B _ {0} ^ {2}} \frac {\partial \nabla_ {\perp} \phi}{\partial t}\right)
$$

假设  $\pmb{v}_0$  的空间变化远缓于扰动波数  $k$

$$
\boldsymbol {v} _ {0} \cdot \nabla \boldsymbol {v} _ {1} \approx \boldsymbol {v} _ {0} \cdot \nabla \left(\frac {- \nabla_ {\perp} \phi \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}}\right) \approx - \frac {\nabla_ {\perp} (\boldsymbol {v} _ {0} \cdot \nabla \phi) \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}}
$$

$$
\mathcal {T} _ {\text { conv1 }} \approx - \nabla \cdot \left(\frac {\rho_ {0}}{B _ {0} ^ {2}} \boldsymbol {v} _ {0} \cdot \nabla (\nabla_ {\perp} \phi)\right)
$$

$$
\mathcal {T} _ {\text { conv2 }} = \nabla \cdot \left(\frac {\rho_ {0} \boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \times (\boldsymbol {v} _ {1} \cdot \nabla \boldsymbol {v} _ {0})\right)
$$

代入  $v_{1}$

$$
\mathcal {T} _ {\text { conv2 }} = \nabla \cdot \left[ \frac {\rho_ {0}}{B _ {0} ^ {2}} \boldsymbol {B} _ {0} \times \left(\left(- \frac {\nabla_ {\perp} \phi \times \boldsymbol {B} _ {0}}{B _ {0} ^ {2}}\right) \cdot \nabla \boldsymbol {v} _ {0}\right) \right]
$$

此项代表开尔文-赫姆霍兹不稳定性(KHI)或流剪切驱动源。它依赖于  $\nabla v_0$

来自 RHS 的  $J_{1} \times B_{0}$  项:

$$
\nabla \cdot \left(\frac {\boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \times (\boldsymbol {J} _ {1} \times \boldsymbol {B} _ {0})\right)
$$

由于  $(J_{1} \times B_{0}) \perp B_{0}$ ，叉乘直接提取了垂直电流  $J_{\perp 1}$

$$
\frac {\boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \times (\boldsymbol {J} _ {1} \times \boldsymbol {B} _ {0}) = \boldsymbol {J} _ {\perp 1}
$$

利用准中性条件  $\nabla \cdot \boldsymbol{J} = \nabla \cdot \boldsymbol{J}_{\perp 1} + \nabla \cdot \boldsymbol{J}_{\parallel 1} = 0$

$$
\nabla \cdot \boldsymbol {J} _ {\perp 1} = - \nabla \cdot \left(J _ {\parallel 1} \boldsymbol {b} _ {0}\right) = - \boldsymbol {B} _ {0} \cdot \nabla \left(\frac {J _ {\parallel 1}}{B _ {0}}\right)
$$

来自 RHS 的  $J_{0} \times B_{1}$  项:

$$
\mathcal {T} _ {\text { kink }} = \nabla \cdot \left(\frac {\boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \times (\boldsymbol {J} _ {0} \times \boldsymbol {B} _ {1})\right)
$$

来自 RHS 的   $-\nabla \cdot P_{1}$   项:

$$
\mathcal {T} _ {\text { press }} = - \nabla \cdot \left(\frac {\boldsymbol {B} _ {0}}{B _ {0} ^ {2}} \times (\nabla \cdot \boldsymbol {P} _ {1})\right)
$$

$$
= \nabla \cdot \frac {\mathbf {J} _ {0} \left[ \mathbf {B} _ {0} \cdot \mathbf {B} _ {1} \right] - \mathbf {B} _ {1} \left[ \mathbf {B} _ {0} \cdot \mathbf {J} _ {0} \right]}{B _ {0} ^ {2}}
$$