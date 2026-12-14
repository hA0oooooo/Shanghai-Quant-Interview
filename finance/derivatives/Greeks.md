
期权定价函数依赖标的价格、剩余期限、波动率和利率。Greeks 是在其余输入固定时，价格对这些输入的局部导数。用于损益解释时，必须把持仓方向、合约乘数、报价单位和时间变化一起带回去

##### 局部展开及单位

设期权理论价值为 $V(S,t,\sigma,r)$，行权价和到期日固定。若标的价格变化 $dS$、当前时间推进 $dt$、波动率参数变化 $d\sigma$、利率变化 $dr$ 均较小，局部价值变化可近似为

$$
dV\approx \Delta\,dS+\frac12\Gamma(dS)^2+
\Theta\,dt+\mathrm{Vega}\,d\sigma+\rho\,dr
$$

这是针对小变化的多变量 Taylor 近似，保留标的二阶项及其余变量的一阶项。实际大变化时还需要考虑更多高阶项、交叉项及市场状态重新估计

主要风险指标为

| 指标 | 数学定义 | 未换算的单位 |
| --- | --- | --- |
| Delta | $\partial V/\partial S$ | 期权价值变化 / 单位标的价格变化 |
| Gamma | $\partial^2V/\partial S^2$ | Delta 的变化 / 单位标的价格变化 |
| Theta | $\partial V/\partial t$ | 当前时间向前推进一年时的局部变化 |
| Vega | $\partial V/\partial\sigma$ | 波动率绝对量增加 1 时的局部变化 |
| Rho | $\partial V/\partial r$ | 利率绝对量增加 1 时的局部变化 |

注意 Theta 的符号约定：本文以时钟时间 $t$ 向前推进为正，到期剩余期限 $\tau=T-t$ 减少，因而 $\Theta=-\partial V/\partial\tau$。实际终端也可能直接显示剩余期限导数或每日期权价值变化，使用前需检查口径

Vega、Rho 常按 1 个百分点的波动率或利率变化报告。波动率由 20% 上升到 21% 对应 $d\sigma=0.01$，需要将上述未缩放的理论导数除以 100 才得到每个百分点敏感度

##### Delta

在无股息的标准 BSM 模型中，

$$
\Delta_C=\Phi(d_1),\qquad\Delta_P=\Phi(d_1)-1
$$

其中 $d_1=[\log(S/K)+(r+\sigma^2/2)\tau]/(\sigma\sqrt\tau)$，$\Phi$ 为标准正态分布函数，$K$ 是行权价，$\tau$ 是剩余到期年数

看涨期权 Delta 在 0 与 1 之间；深度实值时趋近于 1，深度虚值时趋近于 0。看跌期权 Delta 在 -1 与 0 之间，表达随标的价格上涨而价值下降的性质。含确定连续股息率 $q$ 的模型中，上述 Delta 需要乘以贴现系数 $e^{-q\tau}$，$d_1$ 同时使用相应的股息调整

Delta 衡量局部敏感度，与到期是否行权的现实概率不是同一对象。对于深度实值临近到期的 Call，下一时刻风险可能接近持有标的；在平值附近，随价格变化 Delta 本身也会较快改变

##### Gamma

Gamma 反映 Delta 随标的价格的变化率。无股息标准 BSM 模型中欧式 Call 和 Put 的 Gamma 相等

$$
\Gamma_C=\Gamma_P=\frac{\varphi(d_1)}{S\sigma\sqrt\tau}
$$

$\varphi$ 是标准正态概率密度函数。持有标准欧式多头期权的 Gamma 为正，体现到期支付的凸性；卖出同一合约时风险符号反转

当标的价格从 $S$ 移到 $S+\Delta S$，原来的 Delta 对冲留下约 $\Gamma\Delta S$ 的方向敞口。若持有 $n$ 份乘数为 $M$ 的期权，重新对冲需要约 $-nM\Gamma\Delta S$ 单位标的。正 Gamma 持仓在上涨后卖出、下跌后买入，调仓越频繁，交易费用也越高

##### Vega

Vega 衡量波动率参数变化引起的期权价格变化。无股息理想模型中，

$$
\mathrm{Vega}_C=\mathrm{Vega}_P=S\varphi(d_1)\sqrt\tau
$$

标准欧式期权多头的 Vega 为正。若波动率以小数进入公式，市场报价按波动率百分点变化，则应把导数除以一百再乘以百分点的变化量。把这种报价直接代入按小数计算的导数会系统性高估波动率损益

不同期限、行权价具有不同 Vega。实际市场的隐含波动率曲面变化可能不是统一平移，单个 Vega 数字通常隐含固定波动率变动模式。若一个组合在平行波动率变化情景中 Vega 中性，仍可能暴露于偏斜、期限结构及不同标的波动率的相对变化

##### Theta

Theta 衡量随着当前时间推进、合约剩余期限减少时的价值变化。无股息标准 BSM 模型中，

$$
\Theta_C=-\frac{S\sigma\varphi(d_1)}{2\sqrt\tau}
-rKe^{-r\tau}\Phi(d_2)
$$

$$
\Theta_P=-\frac{S\sigma\varphi(d_1)}{2\sqrt\tau}
+rKe^{-r\tau}\Phi(-d_2)
$$

其中 $d_2=d_1-\sigma\sqrt\tau$。第一项体现剩余不确定性的时间价值消耗，第二项联系行权现金流的现值变化。在常见条件下 Call 的 Theta 为负，但 Put 的 Theta 在某些利率、实值程度下可能为正，不能概括为所有买入期权的时间变化必然为负

若公式按自然年计时，时间推进应换算成年份。用剩余期限 $\tau=T-t$ 求偏导时还要改变符号，因为 $d\tau/dt=-1$。周末的时间衰减、隐含波动率曲面的变化和实际可交易时点需要分别处理

##### Rho

Rho 衡量定价使用的无风险利率变化。无股息标准 BSM 模型中，

$$
\rho_C=K\tau e^{-r\tau}\Phi(d_2),\qquad
\rho_P=-K\tau e^{-r\tau}\Phi(-d_2)
$$

当利率提高时，未来支付行权价 $K$ 的现值下降，标准看涨理论价格趋于提高；对于看跌，到期可能收到的 $K$ 对应现值下降，因此理论价格趋于减小。影响程度与剩余期限及支付状态有关

在实际产品中，资金曲线可能按期限变化，期权还可能受到不同货币利率、股息和远期价格等因素影响。单一平移的 Rho 只是局部摘要

##### Gamma、Theta 和离散对冲损益

标准无股息 BSM 方程可以改写为

$$
\Theta+\frac12\sigma^2S^2\Gamma=r(V-S\Delta)
$$

其中右侧包含期权价值和 Delta 标的头寸之间的融资关系。在无利率的简化模型内，$\Theta=-\sigma^2S^2\Gamma/2$，意味着正 Gamma 带来的凸性伴随时间价值的消耗

设持有一个单位多头期权，同时建立 $-\Delta$ 单位标的头寸，使当前点的一阶标的价格敏感度为零。在很短的离散时间间隔内，若利率和隐含波动率暂时不变、忽略费用和额外交叉项，则包含适当资金账户的对冲组合局部盈亏近似为

$$
d\Pi\approx\frac12\Gamma\left((dS)^2-\sigma^2S^2dt\right)
$$

在无股息、忽略利息且短区间内冻结隐含波动率时，定价方程给出 $\Theta=-\Gamma S^2\sigma_{\rm imp}^2/2$。代回对冲后的损益，得到

$$
\Delta\Pi\approx \frac{\Gamma S^2}{2}\left[\left(\frac{\Delta S}{S}\right)^2-\sigma_{\rm imp}^2\Delta t\right]
$$

累积时各期的权重是当时的 $\Gamma S^2$。即使全段实现方差相同，波动集中在不同时间也会给动态对冲带来不同损益

这个关系用于理解隐含波动与实际实现波动之间的风险定价联系，不是单次观察就能验证的套利机会。真实离散对冲还受到 Delta 随状态变化、隐含波动率重新定价、价差、资金及跳跃风险影响，较大价格变动需完整重估

##### 组合 Greeks 和风险管理

多个期权持仓的 Greeks 在同一输入变化定义下可以按有符号手数和合约乘数求和。设第 $j$ 种合约有 $n_j$ 手及乘数 $M_j$，对应的每单位标的 Delta 为 $\Delta_j$，则组合 Delta 为

$$
\Delta_{\rm portfolio}=\sum_jn_jM_j\Delta_j
$$

Delta 中性只控制给定价格点的一阶风险。由于 Gamma 使 Delta 随标的变化，重新平衡的次数和成本会影响实际对冲损益；Vega、Theta、Rho 等风险仍存在。实际仓位需依据合约数量限制、成交报价、资金条件及风险约束建立，对冲也不能保证没有损失

在研究期权预测模型时，可用 Greeks 解释收益结果来自方向、波动率变化还是时间价值。对于存在跳跃、复杂路径条件、提前行权或流动性不足的期权，局部线性风险分解可能偏离真实损失，应使用完整情景重估并报告模型假设及估计不确定性


##### References

- [Options Industry Council，Understanding Options Greeks](https://prd-web.optionseducation.org/advancedconcepts/understanding-options-greeks)
