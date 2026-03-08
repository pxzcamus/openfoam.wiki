Welcome to the openfoam wiki!

**Thoughts**
* 研究串联双方柱绕流时，或许关注点更多应该放在下游方柱，研究上游方柱对下游的影响

* 尾流模式和旋涡脱落模式：通过涡脱落的可视化，是否存在稳态脱落频率，瞬时和平均阻力系数，瞬时和平均升力系数，瞬时流场，平均流场，压力脉动（p′2/（ρ 2 U4 0）），x分量速度脉动（u′2/U2 0）和y分量速度脉动（v′2/U2 0）的空间分布和形态判别。
> From the studies, 9 different possible wake patterns and vortex shedding modes were identified based on various criteria including visualization of vortex shedding, existence of stationary shedding frequency, instantaneous and mean drag coefficient, instantaneous and mean lift coefficient, instantaneous flow field, mean flow field, spatial distribution and  patterns of pressure fluctuations (p′2/(ρ2U4  0 )), x-component  velocity fluctuations (u′2/U2  0 ), and y-component velocity fluctuations (v′2/U2  0 ).

* 选择布拉修斯流还是线性剪切流
1. 满足基本物理定律：它是N-S方程的精确解，且满足壁面无滑移条件（均匀流是精确解，但是不满足壁面条件）。
2. 抓住核心物理特征：它成功地模拟了壁面附近最关键的要素——速度梯度。这个梯度导致了圆柱上下两侧流动不对称，从而引发了后续的流体动力学现象（如涡脱落的改变、升力的产生等）。
3. 排除次要因素，突出研究重点：它没有引入“边界层厚度”、“压力梯度”等额外变量，使得研究者可以清晰地探讨“雷诺数”和“柱体形状”这两个核心参数的影响。