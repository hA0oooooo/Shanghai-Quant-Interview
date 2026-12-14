
一条策略的平均超额收益为正，可能是策略有稳定的收益来源，也可能只是观察期内碰巧遇到了有利行情。要区分两种解释，需要知道在真实均值为零的条件下，同样长的收益记录会产生多大的样本均值波动

夏普比率（Sharpe ratio）和单样本 t 统计量都从这条收益记录出发。前者用单期收益的标准差衡量平均收益相对于风险的大小，后者用样本均值的标准误衡量观察到的均值离零有多远。把两者联系起来的，是每多观察一期究竟增加了多少信息

##### 均值的标准误

设 $x_t=r_{p,t}-r_{f,t}$，其中 $r_{p,t}$ 是扣除交易成本的单期组合收益率，$r_{f,t}$ 是同期无风险收益率。为避免把两个问题混在一起，先固定一条事前选定的策略，观察 $T$ 个不重叠的时期。记总体均值和方差为 $\mu$ 和 $\sigma^2$，样本统计量为

$$
\bar x=\frac1T\sum_{t=1}^T x_t,\qquad
s^2=\frac1{T-1}\sum_{t=1}^T(x_t-\bar x)^2
$$

$s$ 描述每期收益围绕样本均值的离散程度。标准误描述另取一段长度相同的收益记录时，算出的 $\bar x$ 会有多大波动。若各期同方差且两两不相关，展开均值的方差可得

$$
\begin{aligned}
\operatorname{Var}(\bar x)
&=\frac1{T^2}\left(\sum_{t=1}^T\operatorname{Var}(x_t)
+2\sum_{u<t}\operatorname{Cov}(x_u,x_t)\right)\\
&=\frac{T\sigma^2}{T^2}=\frac{\sigma^2}{T}
\end{aligned}
$$

平均时每个观测都乘了 $1/T$，所以方差前有 $1/T^2$。剩下 $T$ 个方差项，开平方后标准误为 $\sigma/\sqrt T$。用 $s$ 代替未知的 $\sigma$ 就得到估计标准误 $s/\sqrt T$。观察更久提高的是估计均值的精度，明天这笔持仓的单期风险并不会因此降低

##### 夏普比率的统计解释

用未年化的样本夏普比率 $\widehat{SR}=\bar x/s$，并假设 $s>0$。要检验总体均值是否等于给定的 $\mu_0$，经典统计量为

$$
t(\mu_0)=\frac{\bar x-\mu_0}{s/\sqrt T}
=\sqrt T\left(\widehat{SR}-\frac{\mu_0}{s}\right)
$$

只有以零为检验基准时，才直接得到 $t(0)=\sqrt T\,\widehat{SR}$。若比较的是超过一项固定资金成本的能力，可以先把成本从每期收益中扣除，再对新的差额序列检验零均值，不能在收益和检验基准里扣两次

这个等式只用到相同的观测、频率和标准差定义。它没有用到收益的分布。即使收益存在自相关，按上式算出的两个数也满足这个等式。真正需要分布假设的是下一步，怎样判断观察到的统计量是否罕见

##### Student t 分布

假设 $x_t$ 独立同分布于 $N(\mu,\sigma^2)$，且 $\sigma^2>0$。当 $\mu=\mu_0$ 时，若已知总体标准差，可以直接构造标准正态量

$$
Z=\frac{\sqrt T(\bar x-\mu_0)}{\sigma}
$$

实际使用的 $s$ 也从同一份数据估计，分母会随机变化。要得到比值的分布，关键在于样本均值和样本方差为什么独立

把中心化于真实均值的观测向量除以 $\sigma$，得到协方差为单位阵的标准正态向量。沿单位向量 $\mathbf1/\sqrt T$ 的投影系数恰好是 $Z$。扣除这个投影后，第 $t$ 个分量为 $(x_t-\bar x)/\sigma$。这部分向量的坐标和为零，落在与均值方向垂直的 $T-1$ 维空间里

在一组以均值方向为首轴的正交坐标中，标准正态向量的各坐标仍是独立标准正态变量。因此剩余空间中的平方长度是 $T-1$ 个独立标准正态变量的平方和，并与 $Z$ 独立

$$
U=\frac{\sum_t(x_t-\bar x)^2}{\sigma^2}
=\frac{(T-1)s^2}{\sigma^2}\sim\chi^2_{T-1}
$$

代回统计量，未知的 $\sigma$ 恰好消去

$$
t(\mu_0)=\frac{Z}{\sqrt{U/(T-1)}}\sim t_{T-1}
$$

分母偶尔偏小会把比值放大，这解释了小样本 t 分布比标准正态分布更厚的尾部。零均值假设下服从这一分布的是 $\sqrt T\,\widehat{SR}$。若真实均值不为零，分子还会多出 $\sqrt T\,\mu/\sigma$ 的平移量，此时 $t(0)$ 服从非中心 t 分布。平移量由总体夏普比率和样本长度共同决定

##### 检验方向

研究问题若在观察数据前已定为平均超额收益是否为正，使用 $H_0:\mu\le0$ 和 $H_1:\mu>0$。在原假设中，$\mu=0$ 最容易产生大的正统计量，因此用这个边界确定拒绝域。记 $t_{p,\nu}$ 为自由度 $\nu$ 的 t 分布的 $p$ 分位数，则在显著性水平 $\alpha$ 下

$$
t(0)>t_{1-\alpha,T-1}
\quad\Longleftrightarrow\quad
\bar x-t_{1-\alpha,T-1}\frac{s}{\sqrt T}>0
$$

右侧给出了等价的判断，均值的单侧置信下限已经高于零。单侧 p 值是零均值模型产生至少这么大的统计量的概率，不能解释成策略未来亏损的概率。若事先关心任意方向的偏离，则用双侧检验，比较 $\lvert t(0)\rvert$ 和 $t_{1-\alpha/2,T-1}$。看到收益为正后才选择右尾会改变实际的误报率

##### 年化的时间单位

设一年有 $D$ 个观测期，按平方根时间约定报告 $\widehat{SR}_{\mathrm{ann}}=\sqrt D\,\widehat{SR}$。把这个定义代回去就有

$$
t(0)=\sqrt{T/D}\,\widehat{SR}_{\mathrm{ann}}
$$

日频夏普比率对应观测天数，年化夏普比率对应观测年数。已年化的数再乘 $\sqrt T$ 会重复放大。这个换算只是在还原报告的单位。平方根年化能否代表实际持有一年的风险调整表现，取决于各期收益怎样共同变化

##### 收益的序列依赖

回到最初的方差展开。若超额收益弱平稳，令 $\gamma_k=\operatorname{Cov}(x_t,x_{t-k})$。相隔 $k$ 期的观测对有 $T-k$ 个，每对在双重求和中出现两次，所以

$$
\begin{aligned}
\operatorname{Var}(\bar x)
&=\frac{T\gamma_0+2\sum_{k=1}^{T-1}(T-k)\gamma_k}{T^2}\\
&=\frac1T\left[\gamma_0+
2\sum_{k=1}^{T-1}\left(1-\frac{k}{T}\right)\gamma_k\right]
\end{aligned}
$$

重叠持有期可以直接说明交叉项的来源。设基础单期收益 $u_t$ 独立同分布，方差为 $\sigma_u^2$。每天都计算过去 $h$ 期收益之和 $x_t=\sum_{j=0}^{h-1}u_{t-j}$。两条相距 $k<h$ 的记录共享 $h-k$ 个基础收益，因而 $\gamma_k=(h-k)\sigma_u^2$，$k\ge h$ 时才降为零

当 $T$ 远大于固定的 $h$ 时，括号内的量趋近于

$$
\Omega=h\sigma_u^2+2\sum_{k=1}^{h-1}(h-k)\sigma_u^2
=h^2\sigma_u^2
$$

若只用单期方差 $\gamma_0=h\sigma_u^2$，均值标准误大约会被低估 $\sqrt h$ 倍。这里的 $h$ 来自窗口重叠的特定构造。持仓持续 $h$ 天但每日记录独立增量损益的策略，不能照搬这一倍数

##### 长期方差估计

一般不知道自协方差的结构。在自协方差绝对可和且满足相应弱依赖和矩条件时，$\sqrt T(\bar x-\mu)$ 的渐近方差为 $\Omega=\gamma_0+2\sum_{k\ge1}\gamma_k$。Newey–West 方法用递减权重汇总样本自协方差，给出异方差与自相关稳健估计（HAC）

1. 取 $v_t=x_t-\bar x$，依据持有期、数据频率和依赖结构确定截断滞后 $L<T$，不要按哪个显著性最高来选
2. 对 $k=0,\ldots,L$ 计算 $\hat\gamma_k=T^{-1}\sum_{t=k+1}^T v_tv_{t-k}$，各阶统一除以 $T$
3. 计算 $\widehat\Omega=\hat\gamma_0+2\sum_{k=1}^L(1-k/(L+1))\hat\gamma_k$，再用 $\sqrt{\widehat\Omega/T}$ 作为均值的估计标准误

在同一条收益序列上，可以直接看出修正发生在哪里

$$
t_{\mathrm{HAC}}=\frac{\bar x}{\sqrt{\widehat\Omega/T}}
=\sqrt T\,\widehat{SR}\,\frac{s}{\sqrt{\widehat\Omega}}
$$

长期方差大于单期样本方差时，统计量的绝对值下降。若负自协方差占主导，修正方向也可能相反。一般弱依赖过程需要合适的带宽条件保证长期方差估计一致。零均值下通常依靠渐近标准正态近似，不能沿用独立正态样本的精确 t 分布

实际检验时，先固定研究问题，再选择标准误的估计方式

1. 事前确定基准、收益频率、扣费口径、检验方向和显著性水平。把同一期的全部持仓合成一条策略收益，扣除同期基准后得到 $x_t$
2. 在同一段时间上计算 $\bar x$ 和 $s$，保留原始观测频率。检查持有期是否重叠、收益是否有持续性，确认样本长度以时间期数计
3. 满足独立正态假设时按 $s/\sqrt T$ 和 $t_{T-1}$ 计算置信区间。存在弱时间依赖且样本足够长时，改用长期方差标准误和渐近临界值
4. 同时报告净超额收益、置信区间和检验口径。若策略由同一批数据反复筛选得到，单个预先指定检验的临界值已经没有原来的误报率保证

##### 策略比较

同期运行的两条策略共享市场冲击。检验哪条平均收益更高时，可对 $d_t=x_{A,t}-x_{B,t}$ 做均值检验，差额方差自然包含 $-2\operatorname{Cov}(x_A,x_B)$。检验两个总体夏普比率是否相等则还要处理两个波动率的估计误差及其与均值的相关性，不能用两个单样本 t 值相减代替

更常见的偏差发生在检验之前。如果从大量候选中挑出历史夏普最高的一条，实际观察到的是筛选后的极值。HAC 调整的是给定序列的标准误，无法消除筛选偏差。研究时应保留策略搜索范围，冻结选定规则，在未参与选择的样本上重新评价。若市场结构已经改变，还要说明这段均值代表的是哪个时期


##### References

- NIST，[Confidence Limits for the Mean](https://www.itl.nist.gov/div898/handbook/eda/section3/eda352.htm)
- William F. Sharpe，[The Sharpe Ratio](https://web.stanford.edu/~wfsharpe/art/sr/sr.htm)，历史差额收益与均值检验
- Andrew W. Lo，[The Statistics of Sharpe Ratios](https://rpc.cfainstitute.org/research/financial-analysts-journal/2002/the-statistics-of-sharpe-ratios)，序列相关、持有期和年化
- Whitney K. Newey、Kenneth D. West，[A Simple, Positive Semi-Definite, Heteroskedasticity and Autocorrelation Consistent Covariance Matrix](https://www.nber.org/papers/t0055)
