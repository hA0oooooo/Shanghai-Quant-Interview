# Barra

[MSCI Barra China Equity Model (CNE5) Factsheet](https://www.msci.com/documents/10199/242721/Barra_China_Equity_Model_CNE5.pdf/2935796a-0a80-4050-934a-12966d1e2518) · [MSCI China Local Equity Factor Model Factsheet](https://www.msci.com/downloads/web/msci-com/data-and-analytics/factor-investing/equity-factor-models/MSCI%20China%20Local%20Equity%20Factor%20Model-Factsheet_English.pdf)

##### 模型作用

Barra 是一系列面向投资组合风险分析的多因子模型。核心不是寻找未来涨幅最大的股票，而是从股票收益中分解市场、行业、风格等系统性风险，估计股票之间的共同波动，并把组合的总风险、主动风险以及已实现的收益分别归因到这些因子

常见问题是：一个截面选股模型预测出的高分股票是否实际集中在小市值、低流动性或某几个行业？即便股票数量很多，它们在共同因素上的暴露也可能非常高。Barra 把这些共享风险表达为少量载荷，可用于分析模型选股信号是否只是复制某种风格风险

##### 模型版本

中国市场的 Barra 模型并非一个长期固定的因子表。不同版本可能改变股票覆盖范围、行业分类、风格定义、因子协方差估计以及适用投资期限

| 模型 | 官方资料描述的侧重点 |
|---|---|
| CHE2 | 较早的中国股票模型，9 个风格因子，包括 Volatility、Downside Volatility、Financial Leverage、Growth、Momentum、Shenzhen Market、Size、Trading Activity、Value |
| CNE5 | 2012 年发布的中国股票模型，替代 CHE2，10 个风格因子、32 个 GICS 行业因子，分离市场与行业风险 |
| CXE1 | China International 模型，针对境外上市的中国股票覆盖需求，与中国境内股票模型服务于不同投资范围 |
| All China | MSCI 中国全市场风险分析产品，2023 年公开材料中结合 CNE5 与 CXE1 支持境内外市场联合分析 |
| MSCI China Local Equity Factor Model | 新一代中国境内股票模型，强调本地行业分类、PIT 基本面数据、新风格构造，并提供面向不同期限的风险模型 |

CHE2 可见[官方模型资料](https://www.msci.com/documents/10199/ef7986e4-2d14-4dc7-81fc-6ff0f14bd73b)；CNE5 的更替关系可见[2012 年 MSCI 发布资料](https://www.msci.com/downloads/documents/press-releases/media-room/0b7d7b9d-34d3-4d20-9f37-b1b41d976f6f.pdf)；国际及全市场模型的范围可见 [MSCI 2023 年深圳分析研讨会资料](https://www.msci.com/documents/1296102/41604730/MSCI%2BShenzhen%2BAnalytics%2BSeminar_November%2B29%2C%2B2023.pdf/)

CNE5 常见十个风格维度为 Beta、Momentum、Size、Earnings Yield、Residual Volatility、Growth、Book-to-Price、Leverage、Liquidity 和 Non-linear Size。相对于 CHE2，CNE5 的 Value 被细化为盈利收益率和账面市值比，增加的维度也将市场敏感度、剩余波动率和非线性规模效应区分开

新版 China Local 的公开事实表还包括 State Ownership、Stock Crowding、ML Factor、Peer Similarity 等中国市场本地化风险刻画与新的估计方法，并区分稳定、响应型及交易期限需求。具体模型名称应以所用 MSCI 数据产品的版本说明为准，不宜将任何模型的十因子列表套在所有版本上

##### 因子暴露

令 $B_t\in\mathbb{R}^{N\times K}$ 为 $t$ 日已知的股票风险暴露矩阵，行表示股票，列表示风险因子。$\beta_{i,k,t}$ 是股票 $i$ 对风险因子 $k$ 的暴露，不一定是由收益时序回归得到的 CAPM Beta

市场因子的暴露可取所有股票均为 1；行业因子通常用行业归属表示；Size 的原始描述变量可以是对数市值；Value 的描述变量可包含盈利收益率与账面市值比；Momentum 可以来自不同历史区间的风险调整收益。多个描述变量先按模型规则处理，再形成风格因子暴露，具体权重和正交化取决于版本

暴露是具有截面语义的变量。例如一个已经标准化的 Size 暴露为 1，表示该股票位于特定模型的较大市值一侧，而不是市值占市场 1%。暴露的收益含义来自当期该因子的回报，而不是高暴露本身就意味着预期收益为正

##### 因子收益

利用已知暴露和随后实现的股票收益进行截面回归

$$
r_{t+1}=B_t f_{t+1}+\varepsilon_{t+1}
$$

实际因子收益 $f_{t+1}$ 可按加权最小二乘求解

$$
\hat f_{t+1}=\arg\min_f
(r_{t+1}-B_tf)^\top W_t(r_{t+1}-B_tf)
$$

若设计矩阵满列秩且无额外约束，解为 $(B_t^\top W_t B_t)^{-1}B_t^\top W_t r_{t+1}$。权重选择与异方差、股票可交易规模等有关，具体产品有自身估计规范

存在市场因子和完备的行业哑变量时，各行业列之和等于市场列，不能直接无约束求逆。一种识别方式是要求按某种市场权重汇总的行业因子收益为零，从而将市场共同收益与行业相对收益区分。需要区分“行业股票总收益”和“给定市场、风格等控制条件后的行业因子收益”

$\varepsilon$ 为不能被既定共同因子解释的特异收益，不等同于确定可交易的 Alpha；它包含个股消息、遗漏风险、估计误差和噪声

##### 截面因子收益的例子

假设只有三只资产，当前已知的标准化 Size 暴露为 $x=(-1,0,1)$，下一期已实现收益为 $(1\%,2\%,5\%)$。仅考虑市场截距和这一个风格因子，所有资产等权，根据一元回归可计算

$$
f_{\rm market}=\bar r=\frac83\%,\qquad
f_{\rm Size}=\frac{\sum_i x_i(r_i-\bar r)}{\sum_i x_i^2}=2\%
$$

三资产回归预测分别为约 $(0.667\%,2.667\%,4.667\%)$，残差 $(0.333\%,-0.667\%,0.333\%)$ 的和为零，与 Size 暴露内积也为零。这个教学例说明因子收益是控制其他载荷后，单位暴露对应的截面实现收益差异，而不是直接将大盘股实际收益求平均。市场因子与完备行业因子共同存在时，需要前述约束来唯一识别两者；如果再加入高度共线的风格载荷，截面回归方差还会增大

每一期都使用当时已知的暴露，并重复估计新的因子收益，才形成能用于协方差估计的因子收益时间序列。过去某风格因子刚刚获得正收益并不意味着未来继续为正；用 Barra 控制风险和用风格因子预估 alpha 是两个任务。对构造股票特征和预期因子溢价的统计分析见 [风格因子](../factors/风格因子.md) 与 [Fama-MacBeth](../factors/Fama-MacBeth.md)

##### 风险协方差

对历史因子收益 $f$ 估计未来因子协方差 $F$，对特异收益估计特异风险矩阵 $D$，在因子和特异项不相关、特异风险近似对角的假设下

$$
\Sigma=BFB^\top+D
$$

$\Sigma\in\mathbb{R}^{N\times N}$ 是股票收益协方差。$F\in\mathbb{R}^{K\times K}$ 描述风格、行业等因素如何共同变化，$D\in\mathbb{R}^{N\times N}$ 的对角元素为各股票的特异收益方差

![Barra 因子风险分解](../../assets/finance-invest-barra.svg)

对组合 $w$，因子暴露为 $b_p=B^\top w$，风险有清晰分解

$$
\sigma_p^2=w^\top\Sigma w
=b_p^\top F b_p+w^\top D w
$$

假设两股票只有两个因子暴露

$$
B=\begin{bmatrix}1.2&1\\0.8&-1\end{bmatrix},
\quad F=\begin{bmatrix}0.04&0\\0&0.01\end{bmatrix},
\quad D=\begin{bmatrix}0.01&0\\0&0.0225\end{bmatrix}
$$

资金净敞口为零的示例组合 $w=(0.5,-0.5)^\top$ 的净资金权重为零，但其因子暴露为 $(0.2,1)^\top$，并未实现两个因子的 Beta 中性。因子方差为 $0.2^2\times0.04+1^2\times0.01=0.0116$，特异方差为 $0.25(0.01+0.0225)=0.008125$，总方差为 0.019725，同一收益周期内波动率约为 14.04%。这里第一列可理解为市场 Beta 型连续暴露，而不是固定为 1 的市场截距因子

##### 组合应用

对于追踪基准 $w_b$ 的主动组合 $w_p$，令 $a=w_p-w_b$，则主动因子暴露为 $B^\top a$，主动预测风险（Tracking Error）为 $\sqrt{a^\top\Sigma a}$。组合可仅约束主要风格的主动暴露、在不同风险来源之间分配预算，或对特定行业设置区间。相比事后发现小市值暴露过大，事前直接将风险控制加入优化目标能够减少模型信号和投资权重之间的冲突

风险控制与信号中性化不同。将模型分数残差化得到截面上与风格变量正交的信号，并不保证经过排名、选股、权重上限和交易约束后，最终组合仍保持相同的中性暴露

Barra 风险模型的价值在于解释和维度压缩，但因子列表、行业定义、特异风险近似及历史协方差仍需要检验。市场结构突然改变、交易拥挤、流动性不足时，历史因子协方差可能低估共同尾部损失；模型输出是条件风险预测，不能代替压力测试或认为残差独立这一近似必然成立
