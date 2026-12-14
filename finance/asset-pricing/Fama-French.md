
价值股的平均收益较高，可能来自规模分布，也可能是在相似规模内依然存在的价差。Fama–French 模型先用交叉排序构造可观测的多空组合，再用它们的收益解释其他组合的共同波动和平均收益。股票的账面市值比、价值组合的当期收益、回归估计的价值暴露是三个不同的量

##### 三因子模型

令资产 $i$ 在 $t$ 期的实际收益为 $r_{i,t}$，无风险收益为 $r_{f,t}$，则三因子回归为

$$
r_{i,t}-r_{f,t}
=\alpha_i+\beta_i(r_{M,t}-r_{f,t})+s_iSMB_t+h_iHML_t+\epsilon_{i,t}
$$

三个解释变量都是按观察时间排列的因子收益序列

- MKT-RF：市场组合超额收益，反映广泛的市场方向风险
- SMB（Small Minus Big）：规模因子收益，由小市值股票组合表现减去大市值股票组合表现
- HML（High Minus Low）：价值因子收益，由高账面市值比股票组合表现减去低账面市值比股票组合表现

$s_i,h_i$ 是估计得到的风险暴露，表示资产收益对这两类因子收益变动的线性敏感度。单个股票的市值、账面市值比属于资产特征；由多项股票特征构成分组投资组合后产生的收益才是上述回归中的因子时间序列

##### 因子构造

以经典美国股票 2×3 分组方法为例，按照公司市值划分 Small 与 Big，再按照账面市值比（Book-to-Market）划分 Growth、Neutral、Value。两个维度交叉形成六个股票组合

组合内部的股票收益一般按照因子数据规则作市值加权，组合之间求差时采用规定的组别权重。设这六个组合在一个期间的收益分别为

用 $S,B$ 表示小盘和大盘，$G,N,V$ 表示账面市值比从低到高的三组。$R_{SV}$ 就是小盘高账面市值比组合在本期的收益，其余符号按相同顺序定义

规模因子在三种不同账面市值比层次内平均比较大小盘收益

$$
SMB=\frac{R_{SG}+R_{SN}+R_{SV}}3
-\frac{R_{BG}+R_{BN}+R_{BV}}3
$$

价值因子在两个规模层内分别比较价值股和成长股，再对两组差额等权平均

$$
HML=\frac{R_{SV}+R_{BV}}2-\frac{R_{SG}+R_{BG}}2
$$

分组方法试图减少大小盘与价值特征自然相关造成的交叉混淆，但不能保证因子收益在统计上完全不相关。组合的实际资产池、规模断点和财务数据可得时间都会影响生成结果。应用公开因子时应使用与市场和频率对应的版本，构造细节

##### 分组断点和财务数据口径

以 French 数据库的美国 2×3 组合为例，每年 6 月末形成组合，规模断点使用当年 6 月末纽约证券交易所（NYSE）股票市值的中位数；账面市值比的分母使用上一年 12 月的股票市值，分子使用上一年结束的有关财务年度账面权益，断点取 NYSE 对应比率的 30% 和 70% 分位。满足数据条件的 NYSE、AMEX 和 Nasdaq 股票再根据这些断点进入六个组。该年度分组适用于当年 7 月至次年 6 月

分组时先锁定可获得的报表和对应市场价格，随后在规定持有期内跟踪组合。若按最终修订后的账面权益回填整个历史，股票可能在披露前就被归入价值组。相同公式在不同数据库里产生不同结果时，应先核对公告日期、断点样本和组合内权重

采用滞后的财务年度信息可以减少直接使用尚未完成财务周期信息的问题。自行研究不同市场时仍需核对财报的实际披露时点和可得版本，不能自动认为所有上一年会计值都已在某一固定日期发布。分组断点、年内重构规则及价值加权的选择也应视为构造定义的一部分

##### 五因子模型

五因子模型在前三类共同因素基础上加入盈利能力和投资特征

$$
r_{i,t}-r_{f,t}=\alpha_i+\beta_i(r_{M,t}-r_{f,t})
+s_iSMB_t+h_iHML_t+r_i^{\rm op}RMW_t+c_iCMA_t+\epsilon_{i,t}
$$

公式中的 $r_i^{\rm op}$ 是盈利因子暴露系数，并非当期投资收益。RMW（Robust Minus Weak）由较强盈利能力股票组收益减去较弱盈利能力股票组收益；CMA（Conservative Minus Aggressive）由相对保守投资股票组收益减去较积极投资股票组收益

在 French 数据库给出的五因子 2×3 版本中，分别由市值和 B/M、市值和经营盈利能力、市值和投资特征构成三组六个市值加权组合。五因子 SMB 是三个相关规模收益差的平均，而 HML、RMW、CMA 各自对两个规模组的特征极端组合进行平均比较。因此从三因子增加两项解释变量时，实际采用的公开 SMB 序列也可能需要切换至五因子定义

##### 盈利和投资指标

经营盈利能力（Operating Profitability）在 French 美国组合中采用特定会计口径：收入减销售成本、销售及管理费用和利息支出，再除以此前财年账面权益；投资特征则以两个连续财年之间总资产相对变化衡量

##### 估计载荷和 Alpha

给定一段历史因子收益矩阵 $X\in\mathbb R^{T\times K}$（每行为一日或一月的共同因子收益），和被解释组合收益序列 $y\in\mathbb R^T$，可加入常数项构造 $\tilde X=[\mathbf1,X]$，用 OLS 得到

$$
\begin{bmatrix}\hat\alpha\\\hat b\end{bmatrix}
=(\tilde X^T\tilde X)^{-1}\tilde X^T y
$$

上式要求设计矩阵列满秩，也可以通过数值稳定的线性代数方法求解。$\hat b$ 表示在控制其他因子收益后组合的暴露，而 $\hat\alpha$ 是给定模型无法解释的样本平均超额收益

若用包含截距的同一段样本做普通最小二乘回归，残差样本均值为零，故 $\hat\alpha=\overline{r_i-r_f}-\hat b_i^\top\bar f$。增加盈利和投资因子时，原有暴露也会重新估计，截距的变化不能只按两个新增系数乘以因子均值计算

在多因子回归中，某因子载荷可能因因子相关性而估计不稳定。不同周期、地区和资产池的经济关系也可能改变。因子回归的较高样本 $R^2$ 表示对同期收益变化具有较好解释力，不能直接证明事前收益预测能力或均衡定价的正确性

##### 特征和收益的两种研究

Fama–French 回归是一种时间序列因子模型。在资产定价研究中还可以使用横截面方法，考察不同资产的Beta、价值特征或历史预测值与未来收益之间的联系。两类回归的样本轴与目标不同

例如先用过去一段日收益估计每个资产的载荷 $\hat b_i$，再在下一期横截面上拟合

$$
r_{i,t+1}=\gamma_{0,t+1}+\hat b_i^T\gamma_{t+1}+u_{i,t+1}
$$

$\gamma_{t+1}$ 可用来估计该截面的单位暴露收益价格。连续时期估计其均值，再分析统计显著性和时变性。这是与 Fama–MacBeth 类型检验相关的基本思路，需区分估计载荷的误差与第二阶段回归误差

实际风格风险模型（例如 Barra）侧重以资产特征和行业信息刻画暴露，并估计因子协方差和资产特异风险；Fama–French 因子收益序列侧重共同定价因素及收益解释。两者可以联系，但具体变量、标准化方式和使用目的不同 [Barra](../portfolio/Barra.md)

##### 因子基准的证据边界

采用因子模型对机器学习策略做归因，有助于判断预测优势来自新的相对收益信号，还是来自已有市场、规模、价值等风格暴露。比较模型时可以在统一资产池和验证期内固定基准，观察因子暴露控制后预期收益、组合净收益和风险是否仍有增量

原始 Fama–French 研究来自特定市场和历史数据，构造方式需要结合本地财务科目披露、市场制度及交易约束。某个特征只是其经济含义相近，并不保证直接移植分组断点和收益预测关系仍然有效。对因子模型的检验重点在于定义、样本外证据及经济解释，而非仅依赖模型名称


##### References

- [Common risk factors in the returns on stocks and bonds, Fama and French (1993)](https://doi.org/10.1016/0304-405X%2893%2990023-5)
- [Kenneth R. French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library.html)
- [Description of Fama/French Factors](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_factors.html)
- [US 6 Portfolios Formed on Size and Book-to-Market](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/six_portfolios.html)
- [Description of Fama/French 5 Factors (2x3)](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html)
- [Kenneth R. French，6 Portfolios Formed on Size and Operating Profitability](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/six_portfolios_me_op.html)
- [Kenneth R. French，6 Portfolios Formed on Size and Investment](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/six_portfolios_me_inv.html)
