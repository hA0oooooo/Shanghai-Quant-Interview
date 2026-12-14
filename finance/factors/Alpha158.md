
Alpha158 把截至决策日可见的行情压缩为固定长度的特征。价格水平、涨跌方向、变化幅度和趋势稳定程度分别需要不同统计量。理解这些变量要同时核对原始字段、时间窗口和归一化分母

##### 数据设计

Alpha158 是 Qlib 中用于股票收益预测的一套价量特征配置，不是一个基于 158 条独立交易策略的投资组合。它将过去一段时间的价格和成交量压缩成 K 线形状、相对价格、趋势、变动区间、相关性以及成交量变化等统计量。默认特征个数来自 9 个 K 线特征、4 个当期价格特征、29 组滚动特征各计算 5、10、20、30、60 个交易日窗口，即 $9+4+29\times5=158$

每只股票每天得到长度为 158 的输入向量。因此将数据整理为 $(T,N,158)$ 后可直接用于树模型、MLP 或面板网络；历史序列模型还可以在 158 个统计量上再取时序窗口，但信息可能高度重复且增加估计方差

##### K 线和相对价格

记 $O,H,L,C$ 为当前日 OHLC，$\epsilon=10^{-12}$，默认九个 K 线表达式为

| 名称 | 表达式 | 解释 |
|---|---|---|
| KMID | $(C-O)/O$ | 开盘至收盘变化率 |
| KLEN | $(H-L)/O$ | 当日振幅 |
| KMID2 | $(C-O)/(H-L+\epsilon)$ | 实体方向及区间占比 |
| KUP | $(H-\max(O,C))/O$ | 相对上影线 |
| KUP2 | $(H-\max(O,C))/(H-L+\epsilon)$ | 上影线区间占比 |
| KLOW | $(\min(O,C)-L)/O$ | 相对下影线 |
| KLOW2 | $(\min(O,C)-L)/(H-L+\epsilon)$ | 下影线区间占比 |
| KSFT | $(2C-H-L)/O$ | 收盘相对振幅中点位移 |
| KSFT2 | $(2C-H-L)/(H-L+\epsilon)$ | 区间内收盘位置 |

当期 OPEN0、HIGH0、LOW0、VWAP0 均除以当期收盘价 $C_t$，以减少不同股票名义价格尺度的影响。若 $O=100,C=103,H=104,L=98$，则 KMID 为 3%、KLEN 为 6%、KMID2 为 0.5，KSFT2 为 $(206-104-98)/6=2/3$。这些值描述已经结束的当日行情，不可在当日开盘时使用

##### 滚动窗口

令 $d\in\{5,10,20,30,60\}$，$C,V$ 分别是收盘价和成交量，以下统计均沿单资产时间轴计算

| 组别 | 特征名 | 主要定义及含义 |
|---|---|---|
| 趋势 | ROC | $C_{t-d}/C_t$，逆向历史价格比；不是传统的 ROC 减 1 |
| 趋势 | MA、STD | 历史收盘价均值、标准差除以当期收盘价，STD 不是日收益波动率 |
| 线性拟合 | BETA、RSQR、RESI | 窗口内价格对时间线性拟合的斜率（除以当期价格）、决定系数和末端残差（除以当期价格） |
| 区间 | MAX、MIN、QTLU、QTLD | 窗口最高价的最大值、最低价的最小值、收盘价 80% 与 20% 分位，分别除以当期收盘价 |
| 区间 | RANK、RSV | 当期收盘价在自身窗口的秩、在最高最低区间中的位置 |
| 极值 | IMAX、IMIN、IMXD | 最高价、最低价极值在各自窗口的相对位置，以及位置差 |
| 价量 | CORR、CORD | 价格与对数成交量相关性、相邻价格比与对数成交量比相关性 |
| 方向 | CNTP、CNTN、CNTD | 上涨天数比例、下跌天数比例、比例差 |
| 幅度 | SUMP、SUMN、SUMD | 正、负价格变动量和两者差，除以绝对价格变动总量 |
| 成交量 | VMA、VSTD、WVMA | 历史成交量均值与标准差相对当期成交量；绝对日收益乘成交量的变异系数 |
| 成交量 | VSUMP、VSUMN、VSUMD | 成交量增加、减少和二者差，除以成交量绝对变动总量 |

##### 价量类表达式

原 loader 中 CORR 和 CORD 分别是

$$
\operatorname{CORR}_d=\operatorname{Corr}_d(C,\log(V+1))
$$

$$
\operatorname{CORD}_d=\operatorname{Corr}_d
\left(\frac{C_t}{C_{t-1}},
\log\left(\frac{V_t}{V_{t-1}}+1\right)\right)
$$

CORD 引入相对变动，减少价格趋势和绝对成交量尺度对相关分析的影响；成交量为零时仍须依据真实数据和运算库行为处理无效比值。RSV 则为

$$
\operatorname{RSV}_d=
\frac{C_t-\min_{s\in W_d}L_s}
{\max_{s\in W_d}H_s-\min_{s\in W_d}L_s+\epsilon}
$$

实际 WVMA 不是简单的成交量加权收益方差。令 $Z_s=|C_s/C_{s-1}-1|V_s$，则

$$
\operatorname{WVMA}_d=\frac{\operatorname{Std}_d(Z)}
{\operatorname{Mean}_d(Z)+\epsilon}
$$

它表示大额绝对价格变化与成交量乘积在窗口内的相对波动。不同滚动特征可能依赖窗口外一日的 Ref。例如五日价格增量求和需要计算五个日变化量，而非四个

##### 方向计数和幅度

设 $\Delta C_s=C_s-C_{s-1}$，Qlib 的 CNTP 与 CNTN 分别统计窗口内正、负价格变动占比，SUMP、SUMN 则统计它们对累计绝对变化量的贡献

$$
\begin{aligned}
G_d&=\sum_{s\in W_d}\max(\Delta C_s,0)\\
D_d&=\sum_{s\in W_d}\max(-\Delta C_s,0)\\
\operatorname{SUMP}_d&=\frac{G_d}{G_d+D_d+\epsilon}\\
\operatorname{SUMD}_d&=\frac{G_d-D_d}{G_d+D_d+\epsilon}
\end{aligned}
$$

由于 $G_d+D_d$ 就是绝对变化量总和，当分母远离零时，SUMP 和 SUMN 近似互补，SUMD 近似 $2\operatorname{SUMP}-1$。这三项不是三个独立信息来源，成交量的 VSUMP、VSUMN、VSUMD 也有类似关系。一个线性模型若同时使用这些近似线性相关列，可能产生不稳定系数；树模型和神经网络可以保留这些输入以便表达有用阈值，但应把同类算子作为整体检查其增量，而非误以为单纯增加维数必然带来更多信息

##### 价格趋势拟合和窗口长度

令窗口内的时间下标为 $u$，收盘价为 $C_u$。最小二乘直线含截距时，时间先去均值，斜率为

$$
\hat b=\frac{\sum_u(u-\bar u)(C_u-\bar C)}{\sum_u(u-\bar u)^2}
$$

斜率除以当期收盘价后，整段价格等比例缩放不会改变结果。拟合优度刻画直线解释的窗口内变动比例，末端残差则刻画当前价格相对趋势线的偏离。趋势强度相同的两组序列，仍可因中途回撤或最后一期跳变在另两项上分开

较短窗口对市场结构变化敏感，长窗口平滑历史噪声。Alpha158 为每类算子使用五个统一窗口，方便固定特征基线；但高度重叠的窗口意味着额外统计量未必带来等量的独立预测信息。将同一类趋势、波动、成交量特征按窗口分组比较，或者让学习模型对多尺度特征进行带正则的组合，可以区分信息长度和表征复杂度的影响

##### 标签和样本处理

Qlib Alpha158 默认 handler 的收盘价标签表达式为 `Ref($close,-2)/Ref($close,-1)-1`，其中负数 Ref 表示未来位置。实际标签为

$$
y_{i,t}=\frac{C_{i,t+2}}{C_{i,t+1}}-1
$$

即特征日期之后一日收盘到再后一日收盘的收益，而不是 $t$ 日收盘到 $t+1$ 日收盘。这样可与延后一日交易的设定对齐；具体策略仍必须核对执行价、预测时刻以及回测执行规则。训练时用于标签处理的截面归一化和用于特征处理的估计区间是额外配置，不能光由 Alpha158 名称推断

默认配置也能通过 windows、include、exclude 等参数修改。如果将 60 日窗口扩展为更多窗口、增添基本面信息或替换表达式，就应单独登记特征版本。标准化常数须在训练期估计或当前时点因果地计算，训练/验证/测试边界要按标签的完整未来区间划分

#####和Alpha360、Alpha101 的区别

Alpha360 主要将 OPEN、HIGH、LOW、CLOSE、VWAP、VOLUME 各 60 个历史位置以当前价格或当前成交量归一化，保留 360 个时间位置相关的输入；Alpha158 主要用固定算子压缩长期历史。前者让模型更自由学习局部时间关系，后者提供有金融意义的归纳偏置，小样本时可能更容易估计

Alpha101 多为交叉组合的经验信号，部分包含截面 rank 和行业中性化；Alpha158 默认表达式主要是逐资产滚动特征。二者可以作为特征集合的基准，但并不能代替有效样本时钟、风险控制和严格的费用后评估。尤其当输入同时含有多个高度重叠时间窗口时，应通过分块消融比较整类算子的增量价值，而非以单次特征重要度判断某个时间尺度永久最优


##### References

- [microsoft/qlib，qlib/contrib/data/loader.py](https://github.com/microsoft/qlib/blob/main/qlib/contrib/data/loader.py)
- [microsoft/qlib，qlib/contrib/data/handler.py](https://github.com/microsoft/qlib/blob/main/qlib/contrib/data/handler.py)
- [Qlib: An AI-oriented Quantitative Investment Platform](https://arxiv.org/abs/2009.11189)
