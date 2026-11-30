[Harry Markowitz, Portfolio Selection, Journal of Finance 1952](https://doi.org/10.1111/j.1540-6261.1952.tb01525.x) · [MIT Finance Theory I](https://ocw.mit.edu/courses/15-401-finance-theory-i-fall-2008/resources/lecture-notes/)

##### 均值–方差框架

假设持有 $N$ 种风险资产，组合权重 $w_i$ 是每种资产市值占组合净值的比例，$R$ 是未来一期资产收益率向量。组合收益 $R_p=w^\top R$，其期望与方差分别为

$$
\mu_p=w^\top\mu,\qquad
\sigma_p^2=w^\top\Sigma w
$$

其中 $\mu=\mathbb{E}[R]$，$\Sigma=\operatorname{Cov}(R)$，$\Sigma_{ij}=\rho_{ij}\sigma_i\sigma_j$。约束 $\mathbf{1}^\top w=1$ 表示所有资金分配到这些资产，若允许 $w_i<0$，则可以做空，正负权重的绝对值之和可能大于 1

收益期望是权重的线性函数，而风险不是。两资产组合的方差为

$$
\sigma_p^2=w_1^2\sigma_1^2+w_2^2\sigma_2^2+
2w_1w_2\rho_{12}\sigma_1\sigma_2
$$

只要两资产不是完全正相关且使用适当的正权重，就可能分散部分风险。市场共同风险不会因为增加大量相似股票而消失，因此“多持有股票”不等于“有效分散风险”

均值–方差方法将风险用收益标准差刻画。对具有二次效用的投资者或在若干分布假设下，它有明确的理论依据；当资产有厚尾、跳跃、负偏度时，方差对上涨和下跌赋予对称权重，不充分描述投资者在极端损失下的偏好

##### 最小方差组合

给定预期收益目标 $m$，在不限制卖空且 $\Sigma$ 正定的情形下求解

$$
\min_w \frac{1}{2}w^\top\Sigma w
\quad\mathrm{s.t.}\quad
\mathbf1^\top w=1,\quad \mu^\top w=m
$$

约束分别对应满仓与目标收益。拉格朗日函数为

$$
\mathcal{L}=\frac12 w^\top\Sigma w-
\lambda(\mathbf1^\top w-1)-\gamma(\mu^\top w-m)
$$

令梯度为零，有 $\Sigma w=\lambda\mathbf1+\gamma\mu$，于是先得到最优权重形式

$$
w=\Sigma^{-1}(\lambda\mathbf1+\gamma\mu)
$$

再代入两个约束，设

$$
A=\mathbf1^\top\Sigma^{-1}\mathbf1,\quad
B=\mathbf1^\top\Sigma^{-1}\mu,\quad
C=\mu^\top\Sigma^{-1}\mu,\quad \Delta=AC-B^2
$$

在 $\mu$ 不与 $\mathbf1$ 共线时，$\Delta>0$。约束方程为 $A\lambda+B\gamma=1$ 及 $B\lambda+C\gamma=m$，解得

$$
\lambda=\frac{C-Bm}{\Delta},\qquad
\gamma=\frac{Am-B}{\Delta}
$$

因此只需估计期望收益向量和协方差矩阵，就能得到任意目标收益下的理论最小方差组合。将解代入方差可得

$$
\sigma_{\min}^2(m)=\frac{Am^2-2Bm+C}{\Delta}
$$

对 $m$ 求导，得到全局最小方差点的预期收益 $B/A$、方差 $1/A$，最优权重为

$$
w_{\mathrm{GMV}}=\frac{\Sigma^{-1}\mathbf1}{\mathbf1^\top\Sigma^{-1}\mathbf1}
$$

GMV 不需要估计每种资产的期望收益，只需要协方差，因此与追求最高预期收益的组合相比，少了一类高噪声输入，但依然依赖风险估计

##### 有效前沿

在横轴为组合波动率 $\sigma_p$、纵轴为预期收益 $\mu_p$ 的图中，对于每个给定收益目标，最小方差解形成边界。全局最小方差点以下的分支属于低效组合，因为可以找到方差不更高、期望收益更高的组合。上分支为有效前沿，该分支上若要获得更高的期望收益，必须接受额外风险

考虑资产 A、B 的年化预期收益分别为 5%、10%，波动率分别为 10%、20%，相关系数为 0。令 A 的权重为 $w$，则

$$
\mu_p=0.10-0.05w,\qquad
\sigma_p^2=0.01w^2+0.04(1-w)^2
$$

最小化方差给出 $w=0.8$，即 A、B 权重为 80%、20%。组合预期收益为 6%，波动率为 $\sqrt{0.008}\approx8.94\%$，低于任何单个资产波动率。等权组合预期收益为 7.5%，波动率为 11.18%。若提高 B 的权重，能够提高期望收益，却也增加了波动率

有效前沿和切点组合的经典图表可参看 [CAPM](../asset-pricing/CAPM.md) 中的 MIT Finance Theory I 原图

若再要求所有资产权重非负或设置单资产上限，理论解析曲线不再完全适用，但只要 $\Sigma$ 半正定且约束为线性的，仍可用凸二次规划计算可行的有效边界

##### 无风险资产

假设投资者可以按风险自由利率 $r_f$ 借入或贷出资金，一部分资金投入风险组合 $w$，比例为 $x$，其余 $1-x$ 放在无风险资产，则

$$
\mu_{\mathrm{mix}}=r_f+x(\mu_w-r_f),\qquad
\sigma_{\mathrm{mix}}=|x|\sigma_w
$$

在 $x\ge0$ 时，混合组合位于从 $(0,r_f)$ 出发的直线上，斜率等于风险组合 Sharpe 比率 $(\mu_w-r_f)/\sigma_w$。与风险资产有效前沿相切的直线斜率最高，切点称为切线组合（Tangency Portfolio）

对于无额外约束的风险资产，当归一化分母为正时，最大化这个 Sharpe 比率得到

$$
w_T=\frac{\Sigma^{-1}(\mu-r_f\mathbf1)}
{\mathbf1^\top\Sigma^{-1}(\mu-r_f\mathbf1)}
$$

直观上，先把各资产超额预期收益按整个协方差矩阵做风险调整，再归一化；不是简单挑选独立 Sharpe 比率最高的资产。证明可以令 $v=\Sigma^{1/2}w$，对 $(\Sigma^{-1/2}(\mu-r_f\mathbf1))^\top v/\|v\|$ 应用 Cauchy–Schwarz 不等式

在上述例子中，若 $r_f=2\%$，则 $\Sigma^{-1}(\mu-r_f\mathbf1)=(3,2)^\top$，切线组合权重为 60%、40%，预期收益 7%、波动率 10%，Sharpe 比率为 0.5。全局最小方差组合的 Sharpe 约为 0.447。两者都有效，但最小方差组合不等于最大 Sharpe 组合

资本配置线描述任一风险组合与无风险资产的混合；在 CAPM 均衡假设下，市场组合对应切点，此时线称为资本市场线（CML）。它使用组合总波动率，不能与按市场 Beta 描述个体资产预期收益的证券市场线（SML）混淆

##### 均值–方差目标

另一种表达方式是直接引入风险厌恶系数 $\delta>0$

$$
\max_w\ w^\top\mu-\frac{\delta}{2}w^\top\Sigma w
\quad\mathrm{s.t.}\quad \mathbf1^\top w=1
$$

较大的 $\delta$ 更强调低风险，较小的 $\delta$ 更强调预期收益。目标收益约束法与风险厌恶法在一定条件下对应有效前沿的不同位置。真实部署还会加入换手、费用、风险暴露和流动性约束，使预测信号转化为可以执行的仓位

##### 估计误差和组合约束

可用特征分解理解均值–方差组合为什么对输入敏感。在简化的无预算约束情形 $w^*=\delta^{-1}\Sigma^{-1}(\mu-r_f\mathbf1)$，令 $\Sigma=U\Lambda U^\top$，则

$$
w^*=\frac1\delta\sum_i
\frac{u_i^\top(\mu-r_f\mathbf1)}{\lambda_i}u_i
$$

低方差方向的期望收益除以很小的 $\lambda_i$，容易导致非常大的头寸。假设协方差的两个特征值分别为 0.04 和 0.0004，对某个方向预期收益的 1 bp 估计误差分别产生约 $0.0001/0.04=0.0025$ 与 $0.0001/0.0004=0.25$ 的权重误差（$\delta=1$）。前者相当于净值的 0.25 个百分点，后者相当于 25 个百分点，这说明了收缩估计和杠杆约束的价值

在满仓且仅有非负限制的情形，新的最优条件不再是无约束问题中的精确切线解析式。令最小化目标 $f(w)=\delta w^\top\Sigma w/2-\mu^\top w$，KKT 条件为

$$
\delta\Sigma w-\mu+\nu\mathbf1-\eta=0,\qquad
\eta_i\ge0,\quad w_i\ge0,\quad \eta_iw_i=0
$$

持仓为正的资产有 $\eta_i=0$，即其边际收益减风险成本与资金约束的影子价格一致；持仓为零的资产可以由于边际净收益较低而不进入组合。实际指数增强中还常有主动权重和行业暴露区间，这些约束的影子价格可以揭示到底是风险、持仓还是交易能力限制了预测信号的使用。不能把受约束组合中权重为零的资产简单等同于预期收益为负

理论上权重依赖 $\Sigma^{-1}$；如果风险矩阵存在很小的特征值，预测误差会被放大，导致权重极端。与此同时，股票短期的期望收益极难估计，尤其是低信噪比的截面预测。比较合理的工程处理包括收缩协方差、将收益估计向先验收缩、限制杠杆和集中度，并直接做时间外组合收益评价，而不是仅根据样本内 Sharpe 选择风险偏好参数
