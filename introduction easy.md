# 1. Introduction

M3D-C1-K Drift-MHD Corrections and Benchmark ofKinetic-MHD and Gyrokinetic Simulations for 1/1 Mode

# 1. Introduction

#### 1.1.1 Internal Kink Mode/Fishbone in hybrid scenarios

混合先进运行模式通过主动控制等离子体电流剖面和压力剖面，可以实现高比压、高约束和长脉冲稳态运行，是 ITER和未来聚变堆的关键候选方案。该模式的核心特征是具有中心安全因子非常平坦、且接近 1 的弱磁剪切剖面，这有助于内部输运垒（ITB）的形成。[1-5]由于通常在等离子体芯部存在内扭曲模、鱼骨模等磁流体不稳定性, 可以阻碍芯部的安全因子进一步降低, 维持一个较长时间稳定的芯部约束改善的高约束等离子体平衡[1]，且也有可能实现完全非感应的稳态运行[6]。

内扭曲模和鱼骨模之间存在的深刻的内在联系，且会与平衡剖面相互深刻影响，在混合先进运行模式中起关键作用。它们既是需要控制的潜在威胁，又在特定条件下成为促进高性能约束状态（如内部输运垒形成）的有益机制。因此对内扭曲模和鱼骨模的理论、模拟、实验研究，对其性质的准确理解以及之后进行主动智能化调控在混合先进运行模式中就极为重要：

内扭曲模和鱼骨模对约束改善和 ITB形成的促进作用是广泛且多方面的：

In the past decades ,Internal Kink Mode and Fishbone have been found in

PDX[[1]K. McGuire et al.Study of High-Beta Magnetohydrodynamic Modes andFast-Ion Losses in PDX[J].Phys. Rev. Lett. 50, 891 (1983)

[2]Chen L, White R B, Rosenbluth M N. Excitation of internal kink modes by trappedenergetic beam ions. Physical Review Letters, 1984, 52(13): 1122.]，

TFTR[Nazikian, R., et al. "High‐frequency core localized modes in neutral beamheated plasmas on TFTR." Physics of Plasmas 3.2 (1996): 593-605.]

JET[P. Buratti et al 2012 Nucl. Fusion 52 023006]

，JT-60U[Matsunaga G. et al. 2009 Phys. Rev. Lett. 103 045001]，

DⅢD[W.W. Heidbrink and G. Sager 1990 Nucl. Fusion 30 1015],

KSTAR[Wonjun Lee, Jaewook Kim, Semin Joung, G. J. Choi, J. Kim, M. Woo, T. Rhee,K. D. Lee, J. G. Bak, J. S. Kang, Y.-C. Ghim; Non-monotonic radial structures offluctuating temperatures and densities associated with fishbone activities in KSTAR.Phys. Plasmas 1 February 2023; 30 (2): 022502. https://doi.org/10.1063/5.0134354]

ASDEX-U[Günter S., Gude A., Hobirk J., Maraschek M., Saarelma S., Schade S.,Wolf R.C. and ASDEX Upgrade Team 2001 MHD phenomena in advanced scenarios on ASDEXUpgrade and the influence of localized electron heating and current drive Nucl.Fusion 41 1283]

,EAST[Z.X. Liu et al 2020 Nucl. Fusion 60 122001]，

HL-2A[Pei-Wan Shi et al 2021 Chinese Phys. Lett. 38 035202]....

实验证据和模拟分析表明，鱼骨活动能促进剪切流和带状流的形成，显著抑制等离子体核心区域的湍流并改善约束。

[2003 Taro Matsumoto POP Generation of radial electric field induced bycollisionless internal kink mode with density gradient ][1999 TaroMastumoto Journalof Plasma and Fusion Research Gyro-Kinetic Particle Simulation of m=1 Internal KinkMode in the Presence of Density Gradient；Brochard24PRL；YuehaoMa26PRL]。

鱼骨活动（连同长寿命模）有助于在混合先进运行模式下整个 ITB阶段维持平坦或弱剪切的中心 q剖面，对于维持核心区域的稳态 ITB也非常重要

[7,WeiDeng22POP；Liu_2020, Wanling Ge 2023, Zhaoyang Liu 2023]；

而这种剖面连同等离子体旋转和 Flow又会对内扭曲模和鱼骨模的稳定性、饱和过程和非线性演化起重要的调制作用

[2006 POP Kinetic stability of the internal kink mode in ITER]

[Z. Li, X. Wang, and X. Wang (2015)Effects of q-profiles of a weak magnetic shearon energetic ion excited q= 1 mode in tokamak plasmas.Chinese Physics B 25 (1),pp. 015203.;

Weikang Cai 2026 axriv Weak and reversed magnetic shear effects on internal kinkand fishbone modes]

[Weichao Xie PRE 2022]

[2000 C.Wahlberg POP Stabilization of the internal kink mode in a tokamak bytoroidal plasma rotation]

1980 W.Kerner PRL Numerical Study of the Internal Kink Mode in Tokamaks;

BoHu 2006 POP Kinetic stability of the internal kink mode in ITER]

[2024 XueBai NF A new mechanism for internal kink stabilization by plasma flowand anisotropic thermal transport]

内扭曲模和鱼骨模相关实验是非常丰富的，且与内部输运垒之间表现出高度耦合的非线性动态反馈机制，主要涵盖触发、反馈抑制与位形维持三个阶段：

在 JET 的低中心磁剪切放电中，内扭曲模（在 q=2 或 q=3有理面附近）通过模耦合过程在触发 ITB 中扮演关键角色，该过程被认为可能局部增强了 E×B 剪切率

[E Joffrin et al MHD internal transport barrier Triggering in LowPositive Magnetic Shear Scenarios in JET EFDA–JET–PR(01)08]。

在 EAST托卡马克的高 betaN 放电中，鱼骨模的非线性演化会引起快离子的径向重排，进而于 q=1有理面附近诱发局域径向电场与强 E×B 带状流（Zonal flow），抑制湍流输运促进 ITB 的形成 [1-3]。相比之下 ITB 的形成受鱼骨模直接影响较小，主要依赖于中心平坦的 q分布与充分的电子加热 [4]。ITB 建立后，其局部陡峭的压力梯度会驱动强烈的离轴自举电流，改变总电流密度分布并使得中心 q 值升高，最终导致 q=1有理面的消失。同时，ITB 改善了粒子约束，使得快离子分布展宽，削弱了驱动鱼骨模的自由能。这两种效应共同导致了鱼骨模在 ITB 完全发展后的自发淬灭 [1, 2]。最新实验观测指出，在低环向磁场（Bt~1.6T）与强 NBI 注入条件下，巨大的环向旋转速度可直接提供足以抑制湍流的 E×B剪切，使得 ITB 的触发时间早于鱼骨模的出现 [5,6]。在此过程中，鱼骨模并未参与触发，而是发挥“维持器”的作用——通过抑制中心电流峰化，将芯部安全因子钳制在 q~1的平坦状态，从而为 ITB 的长期稳定维持提供理想的磁位形条件 [4-6]。

参考文献（用于论文引用的格式对照）：



[1] Z.X. Liu, W.L. Ge, F. Wang, et al., Nucl. Fusion, 60 (2020) 122001.





[2] W. Ge, Z.X. Wang, F. Wang, et al., Nucl. Fusion, 63 (2023) 016007.





[3] X. Zhang, M.Q. Wu, G. Li, et al., Phys. Lett. A, 462 (2023) 128646.





[4] Y.Q. Chu, H.Q. Liu, S.B. Zhang, et al., Plasma Phys. Control. Fusion, 63 (2021)105003.





[5] L. Yu, G.S. Li, M.Q. Wu, et al., Plasma Phys. Control. Fusion, 66 (2024) 115006.





[6] X. Zhang, M.Q. Wu, G. Li, et al., Phys. Lett. A, 462 (2023) 128646. (注: 张学希 2023 年文章亦讨论了强旋转优先触发及鱼骨模维持效应)





在 HL-2A 托卡马克上，离子鱼骨模和长寿命模在中性束加热放电中频繁被观测到，且一些结论和 EAST上结果相同或相反；实验观测证实，IKMs 通常在 ITB 形成之后被激发，并非 ITB 的初始触发诱因。 [1]。IKMs 被激发后，抑制芯部微观湍流促进 ITB形成的现象和 EAST类似 [2, 3]。尽管 IKMs 有助于维持 ITB，但它们同时也极大限制了 ITB 的进一步发展。IKMs 阻碍 ITB 边界向外径向扩展，并将其严格钳制在 q=1 有理面附近；同时抑制了离子温度和旋转速度梯度的持续增长。由于鱼骨模的扰动强度高于 LLM，其导致的 ITB 边界收缩和梯度限制效应也更为剧烈 [1]。





参考文献（用于论文引用的格式对照）：





[1] X.X. He, L.W. Yan, D.L. Yu, et al., "The ITB dynamics controlled by internalkink modes on HL-2A tokamak," Plasma Phys. Control. Fusion, 64 (2022) 015007.





[2] W. Deng, Y. Liu, W.L. Ge, et al., "Investigation of the role of fishboneactivity in the formation of internal transport barrier in HL-2A plasma," Phys.Plasmas, 29 (2022) 102106.





[3] X.T. Ding and W. Chen, "Review of the experiments for energetic particlephysics on HL-2A," Plasma Sci. Technol., 20 (2018) 094008.





[4] P.W. Shi, W. Chen, X.R. Duan, "Energetic Particle Physics on the HL-2ATokamak: A Review," Chin. Phys. Lett., 38 (2021) 035202.





#### 1.1.2 different effects of Internal Kink mode and problems in nowadaysInternal Kink Mode theories and simulations





随着托卡马克等离子体参数的提升，内扭曲模（IKM）与鱼骨模的研究已突破理想磁流体（MHD）奇异层理论的局限，必须纳入多尺度动理学、双流体效应及湍流耦合等复杂物理机制。在奇异层物理中，有限拉莫尔半径（FLR）与离子温度梯度（∇Ti）会显著展宽奇异层并削弱抗磁稳定化效应，导致模式线性增长率高于流体理论预期





[Pegoraro et al., 1986, 1989]；





同时，双流体效应激发的有限平行电场可破坏 FLR修正的 MHD稳定边界，提供新的失稳驱动 [Zheng & Tessarotto, 1994]。





面向 ITER 等未来聚变堆，高能粒子（如α粒子）进一步复杂化了模式的稳定性。动理学能量原理分析表明，动理学效应显著修正了模式惯性与扰动势能：离子朗道阻尼虽能抑制低频 MHD分支，但高频鱼骨模分支将随β值和 q=1磁面半径的增大而失稳





[Bo-Hu et al., 2006]。





为细致理解低 n模式的宏观演化，Connor 等人结合回旋动理学离子与半碰撞电子构建了统一理论，成功界定了 IKM向撕裂模转换的参数边界，为解释“鱼骨模触发锯齿崩塌”提供了关键物理图像 [ Cowley et al., 1986；Connor et al., 2012]。





尽管线性与准线性理论已相对完善，当前对于 low-MHD 模式的理论模拟的核心挑战在于：如何全物理要素、自洽地处理模式的线性激发、非线性饱和、相空间带状结构（PSZS）演化及其与高能粒子和湍流的长时间非线性耦合。 L. Chen等人 提出的非线性陀螺动理学涡度方程，通过统筹非线性极化、麦克斯韦应力及雷诺应力，为此提供了通用的理论基石 [Chen,2016]。然而，该框架在 low-n MHD模式及其与带状流耦合方面的应用仍待拓展，在三维环几何下亟待突破的问题在于：精确捕捉带状流（0/0模式）的生成机制，揭示其对内扭曲模



/鱼骨模非线性饱和及相空间结构演化的调制作用，进而准确预测高能粒子的非线性输运与约束水平。

在现有的实验与理论框架下，内扭曲模与鱼骨模的物理图像已逐渐清晰，但深入揭示其与内部输运垒（ITB）耦合、非线性饱和及高能粒子输运等复杂过程的本质，仍需依赖于高保真、多物理场数值模拟。目前针对内扭曲模和鱼骨模，已经有四种主要的模拟方式如下面表格所示；


内扭曲模/鱼骨模主流数值模拟方法对比总结


<table><tr><td>模拟模型分类</td><td>代表性代码(文献)</td><td>模拟得到的主要结论/重点关注的物理效应</td><td>模型的优势</td><td>模型的劣势/局限性</td></tr><tr><td>全回旋动理学模拟(Global Gyrokinetic)</td><td>GTC[Brochard 2022,2024]</td><td>物理效应:完整的有限拉莫尔半径(FLR)效应、有限平行电场(<eq>\delta E_{i}</eq>)、磁压缩扰动(<eq>\delta E_{j}</eq>)、带状流(Zonal Flows)。主要结论:1. 热离子温度梯度与平行电场会引入额外的失稳驱动;2. 鱼骨模的非线性饱和可由自发产生的“带状流(0/0模式)”主导,带状流通过调节相空间共振结构限制了高能粒子的非线性输运。</td><td>物理机制最完备:1. 无需流体闭合假设,自洽保留了所有的微观/介观波粒共振(如朗道阻尼);2. 能够自洽处理宏观MHD模式与微观湍流(Drift-wave)的跨尺度耦合及带状湍反馈。</td><td>计算成本极其高昂:1. 极耗费计算资源,难以进行长演化周期的非线性模拟(如完整锯齿周期);2. 处理宏观平衡电流(Kink drive)较困难,常需要无质量流体电子等假设以避免数值不稳定性。</td></tr><tr><td>磁流体-动理学混合模拟(Kinetic-MHD Hybrid)</td><td>M3D-C1-K[Liu 2022]XTOR-K[Brochard 2020]MEGA [Han 2025]M3D-K[Shen 2015]</td><td>物理效应:高能粒子共振驱动(进动/俘获)、热离子动理学效应(有限轨道宽度FOW、压力各向异性)、大尺度MHD拓扑演化。主要结论:1. 热离子动理学效应(如朗道阻尼、FOW)对内扭曲模有强烈的稳定作用;2. 高能粒子的非线性相空间动力学(hole-clump)会导致模式频率扫频(Chirping)及大尺度输运(Avalanche)。</td><td>效率与物理的绝佳平衡:1. 能准确描述MHD宏观拓扑演化(如磁岛生成、随机化);2. 能处理高能粒子的长时非线性相空间输运;3. 借助GPU与慢流形(Slow manifold)算法,可实现高效的长周期模拟。</td><td>缺失部分微观物理:1. 通常策略<eq>\delta f_{i}</eq>,无法描述动理学剪切阿尔芬波及漂移波湍流物理;2. 压力/电流耦合方案(Fluid closure)在极端条件下可能引入数值寄生模或不自洽;3. 常忽略电子动理学效应。</td></tr><tr><td>双流体/扩展磁流体模拟(Two-fluid / Extended MHD)</td><td>CLT[Zhang 2025]JOREK [Antilitz 2026]NIMROD[Sovinec 2009]</td><td>物理效应:电子/离子抗磁漂移(Diamagnetic drift)、霍尔效应(Hall term)、有限电子惯性、等离子体旋转。主要结论:1. 抗磁源移会诱导内扭曲模发生旋转,并可能降低其线性增长率;2. 在低电阻率下,双流体效应会引发多X线重联(Plasmoids),导致主磁岛X点位置突变,引起非线性阶段模式频率的剧烈变化或反转。</td><td>擅长宏观流体动力学:1. 非常适合研究磁重联物理(如锯齿崩塌快相、次级磁岛演化);2. 能较好地处理真实的托卡马克复杂几何与宏观旋转;3. 计算速度远快于动理学模拟。</td><td>无波粒共振效应:1. 无法描述波粒共振(如朗道阻尼、高能粒子进动共振);2. 无法捕捉相空间带状结构;3. 依赖唯象或简化的热流/粘性闭合模型,可能高估或低估某些参数区间的稳定性。</td></tr><tr><td>本征值与微扰动理学模拟(Eigenvalue &amp; Perturbative)</td><td>MARS-K[Wu 2019]NOVA-K[Brochard 2022]CASTOR3D[Strumberger 2023]GAM-solver</td><td>物理效应:精确的线性稳定性边界、环向旋转剪切(科里奥利力/离心力)、各向异性热输运、连续谐阻尼。主要结论:1. 亚音速环向旋转与各向异性热输运的协同作用可以完全稳定内扭曲模;2. 识别了模式在复平面上的分叉与转换(如转换为稳定的剪切阿尔芬波)。</td><td>极致的精度与速度:1. 计算极快,无数值噪声,极其适合进行大规模参数扫描和寻找稳定性阈值;2. 能够提供最精确的线性本征模结构和本征频率。</td><td>仅限于线性/准线性范畴:1. 无法模拟大幅度非线性演化及饱和机制;2. 无法描述平衡剖面的非线性弛豫(Profile relaxation)及高能粒子的大尺度重排。</td></tr></table>

对这两类模式开展细致可靠的模拟研究，其重要性体现在以下三个层面：

1. 弥补实验诊断的时空分辨率不足当前实验诊断（如 ECE、SXR、中子相机等）虽能捕捉到内扭曲模/鱼骨模的宏观演化特征（如频率扫频、振幅变化及 ITB 的触发时间），但难以直接解析模式在相空间中的精细结构（如 hole-clump 对）、带状流（Zonal Flow）的瞬时生成以及高能粒子在共振面附近的非线性输运过程。数值模拟可以以远高于实验的时间、空间分辨率重构这些动力学细节，为实验观测提供物理诠释。

2. 填补理论模型从线性/准线性到非线性的鸿沟

现有的线性与准线性理论（如动理学能量原理、统一色散关系）能够较好地预测模式的稳定性边界与初始增长率，但难以描述模式的非线性饱和后相空间带状结构非线性演化过程、频率扫频、模式转换以及由此引发的大尺度剖面弛豫（如锯齿崩塌）。通过回旋动理学（Gyrokinetic）或动理学-MHD混合模拟，可以自洽地纳入波粒共振、有限拉莫尔半径效应、平行电场及非线性压强张量等关键物理，实现从线性激发到非线性饱和及非线性相空间输运的完整链条模拟。

3. 为未来聚变堆（ITER、CFETR 等）的预测与调控提供可靠依据

实验表明，内扭曲模/鱼骨模既可以降低约束（如触发巨锯齿、快离子损失），也可以在特定条件下通过激发带状流提升约束（促进 ITB形成）。这种“双刃剑”效应使得仅依赖经验定标率或简化模型进行预测存在极高风险。唯有通过经过有效性验证（validation）的多代码对比（verification）模拟，才能准确评估在反应堆参数下（高β、高 Ti、强α粒子加热）这两类模式的稳定性、诱发输运的幅度以及可能的控制窗口。

####1.1.3 why we need Kinetic-MHD and Gyrokinetic simulation model comparisonof internal kink mode / and what we have found for now

因此，开展动理学-MHD混合模拟（如 M3D-C1-K）与全回旋动理学模拟（如 GTC、ORB5）以及本征值模拟的系统性基准对比，不仅是为了消除不同模型间的数值偏差，更是为了建立一个能够可靠预测 ITER 及未来聚变堆中芯部 MHD行为的、具有预测能力的模拟体系。这也是本工作的核心动机与科学价值所在。前人的类似工作如

G.Brochard22NF,F.N.Antiliz26POP 在内扭曲模的 ideal MHD 模拟中进行了程序和程序之间的 Benchmark，对模拟结果进行了系统性的比较，但模拟结果是模拟模型本身在特定场景下的计算，前人的工作中没有或者只是简要地对程序模拟模型本身进行对比，因此为了从本源上理清程序和程序之间模拟模型本身包含的物理效应的异同点，我们受到回旋动理学涡量方程的启发，从回旋动理学程序 GTC的线性回旋动理学弗拉索夫方程、泊松方程、安培定律和M3D-C1-K的 Kinetic方程、MHD平行和垂直方向动量方程出发，推导出了二者对应的涡量方程，并结合其他方程进行了细致的模拟模型对比；我们发现在内扭曲模线性增长阶段

M3D-C1-K从涡量方程的角度相比GTC只相差一个抗磁漂移的有限拉莫尔半径效应项的修正，因此我们对 M3D-C1-K程序进行了 Drift-MHD 修正的程序升级，并进一步进行了内扭曲模和鱼骨模的对照模拟研究

####1.1.4 results are shown as follow：

2.是模拟模型的比较，2.1介绍了 GTC,M3D-C1-K,MAS的模拟模型，2.2比较了这些模拟模型在内扭曲模线性增长阶段的异同点，给出了 M3D-C1-K的 Drift-MHD 修正项。3.是这些程序在 1/1模的对照模拟研究以及对抗磁漂移效应的研究，3.1对 D3D#141216 和

F.N.Antiliz26POP 中的内扭曲模进行了 ideal MHD 和动理学的对照模拟研究，3.2 对D3D#178631鱼骨模进行了对照模拟研究，研究了快离子和热离子的抗磁漂移效应对鱼骨模的影响。4.是结论

2. simulation model comparison

2.1 simulation model

2.2.1 GTC

2.2.2 M3D-C1-K

2.2.3 MAS

2.2 simulation model comparison

2.2.1 Kinetic equation

2.2.2 parallel momentum equation

2.2.3 vorticity equation

3. Benchmark of

Kinetic-MHD and Gyrokinetic Simulations for 1/1 Mode

4. Conclusion