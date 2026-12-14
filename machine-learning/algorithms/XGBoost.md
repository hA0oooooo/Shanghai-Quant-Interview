
XGBoost 给当前预测增加一棵树时，先对每条观测的损失做二阶展开，再把同一叶节点的梯度和曲率相加。候选分裂是否值得保留，取决于允许两个子叶独立更新后，近似损失能多下降多少

##### 二阶树提升

XGBoost 是带正则目标、二阶优化和高效树构建算法的梯度提升系统。第 $t$ 轮模型更新由一棵树完成

$$
\hat y_i^{(t)}=\hat y_i^{(t-1)}+f_t(x_i)
$$

树函数 $f_t(x)=w_{q(x)}$，其中 $q$ 将样本映射到 $T$ 个叶中的一个，$w_j$ 为第 $j$ 个叶的输出。新的树不会改变已训练树的结构，而是在当前预测附近寻找最有利的修正

目标同时对树复杂度施加惩罚

$$
\mathcal L^{(t)}=\sum_i
 l(y_i,\hat y_i^{(t-1)}+f_t(x_i))+\Omega(f_t)
$$

$$
\Omega(f_t)=\gamma T+\frac{\lambda}{2}\sum_{j=1}^{T}w_j^2
$$

$\gamma$ 控制新增叶的代价，$\lambda$ 抑制叶值幅度。对当前预测作二阶 Taylor 展开，定义

$$
g_i=\frac{\partial l(y_i,\hat y_i)}{\partial\hat y_i},\quad
h_i=\frac{\partial^2 l(y_i,\hat y_i)}{\partial\hat y_i^2}
$$

忽略与新树无关的常数，

$$
\tilde{\mathcal L}^{(t)}
=\sum_i\left[g_if_t(x_i)+\frac12h_if_t(x_i)^2\right]
+\gamma T+\frac{\lambda}{2}\sum_j w_j^2
$$

平方误差 $l=\frac12(y-\hat y)^2$ 对应 $g=\hat y-y,h=1$，二元交叉熵在 logit 空间对应 $g=p-y,h=p(1-p)$。非负样本权重 $v_i$ 乘入损失时，对应的 $g_i,h_i$ 都会乘 $v_i$

##### 最优叶权重

对给定树结构，将属于叶 $j$ 的观测记为 $I_j$，令

$$
G_j=\sum_{i\in I_j}g_i,\qquad H_j=\sum_{i\in I_j}h_i
$$

目标可按叶分解

$$
\tilde{\mathcal L}^{(t)}
=\sum_{j=1}^T\left[G_jw_j+
\frac12(H_j+\lambda)w_j^2\right]+\gamma T
$$

对每个 $w_j$ 求导，只要 $H_j+\lambda>0$，就得到

$$
w_j^*=-\frac{G_j}{H_j+\lambda}
$$

$$
\tilde{\mathcal L}^*(q)
=-\frac12\sum_j\frac{G_j^2}{H_j+\lambda}+\gamma T
$$

分裂一个父叶成为左右两个子叶时，目标的减少量即

$$
\operatorname{Gain}=
\frac12\left[
\frac{G_L^2}{H_L+\lambda}+
\frac{G_R^2}{H_R+\lambda}-
\frac{(G_L+G_R)^2}{H_L+H_R+\lambda}
\right]-\gamma
$$

所有梯度随树的训练轮次重新计算，而一轮树内部的候选分裂只需对同一批梯度统计求和，避免对每个阈值重新拟合所有预测。这是理解 Gain、Hessian 和 min_child_weight 的核心

按精确贪心算法搜索一个节点的连续特征时，梯度在整轮建树期间固定

1. 汇总父节点的梯度和曲率，按候选特征值排序。将相同取值的样本作为一组，阈值只能放在两组之间
2. 从小到大移动分界，把经过的整组统计量累加到左侧。右侧统计量等于父节点统计量减去左侧统计量。存在缺失值时分别计算默认向左和向右的得分
3. 排除违反最小子节点曲率等约束的候选，在不同列之间比较扣除分裂惩罚后的增益。若没有可接受的正增益，保留原叶
4. 完成整棵树后，用叶值乘学习率更新当前预测，再为下一棵树重新计算各行梯度和曲率

##### 子节点的分裂条件

先忽略叶权重惩罚和结构惩罚，设两侧曲率和 $H_L,H_R$ 均为正。将父节点的梯度和曲率拆成两项，分裂增益可整理为

$$
\frac12\left[\frac{G_L^2}{H_L}+\frac{G_R^2}{H_R}-\frac{(G_L+G_R)^2}{H_L+H_R}\right]=\frac{H_LH_R}{2(H_L+H_R)}\left(\frac{G_L}{H_L}-\frac{G_R}{H_R}\right)^2
$$

两个子叶偏好的更新值相同时，分开没有收益。即使偏好差很大，曲率很小的一侧也可能只代表少量有效观测。加入叶惩罚后，父叶和两个子叶分别承担惩罚，需回到带正则项的原式重新比较

除了 $L_2$ 惩罚，实现还可为叶值增加 $\alpha|w_j|$，此时最优解为

$$
w_j^*=-\frac{\operatorname{sign}(G_j)
\max(|G_j|-\alpha,0)}{H_j+\lambda}
$$

因此 $L_1$ 惩罚能将总梯度绝对值较弱的叶修正压为 0，但不是简单地把输入特征删除

##### 样本加权后的曲率

在二元交叉熵下，同样有一个样本的梯度绝对值很大，可能是因为模型非常自信却判断错误。此时 Hessian $p(1-p)$ 很小，未经正则的 Newton 更新幅度会很大。最小子节点曲率限制能否分裂，叶值惩罚限制更新大小，学习率则对整轮输出缩放，这三项发生在不同位置

对加权平方误差，令当前残差为 $r_i=y_i-\hat y_i$，叶的更新量为

$$
w^*=\frac{\sum_{i\in I}v_i r_i}{\sum_{i\in I}v_i+\lambda}
$$

这里 $v_i$ 是样本权重。增加一条记录的权重既会拉动叶内均值，也会改变候选分裂的梯度和曲率，因此训练权重的作用不限于最终输出尺度

如果所有样本权重乘同一个常数 $c$，无正则的叶更新和分裂排序通常不变。带固定 $\lambda,\alpha,\gamma$、min_child_weight 时则改变损失与正则化的相对尺度。因此严格比较不同权重变换，最好清楚约定权重总量或均值是否也重新归一化，并检查正则参数口径

##### 缺失值的分裂方向

精确树算法可以按每个特征的取值排序，扫描相邻不同取值之间的阈值，累计两侧的 $G,H$，计算分裂增益。若样本极大，完整排序和逐阈值扫描的代价很高。原论文提出近似分裂和 weighted quantile sketch，按照样本在二阶目标中的权重建立候选分位点，从而避免在每个唯一取值上搜索

现代直方图方法将特征取值预先映射到有限个 bins，对每个 bin 累加梯度、Hessian，再扫描 bin 边界。精确方法与近似方法的主要区别是候选阈值集合，而目标仍是损失下降。减少候选阈值提高速度并可能带来离散化正则，但也可能错过精细的低频阈值。官方 Tree Methods 进一步区分 approx、hist 等方法，不能把原论文的所有技术都当作当前任意训练参数的默认实现

原论文中的 sparsity-aware split finding 对缺失值训练默认方向。对于一个特征，在从非缺失样本累计 $G,H$ 的同时，可分别尝试将全部缺失样本分配到左侧或右侧，比较最优分裂增益。推理时缺失样本沿训练得出的默认方向进入子叶，不需要先填入全局均值

如果数据中零本身具有含义，例如某资产在已观测区间的真实成交数量为零，就不能未经验证将 0 与未知 NaN 混同。稀疏矩阵中未显式存储的元素与稠密矩阵中的数值 0 的处理方式可能不同。部署应遵守训练时一致的数据表示

##### 结构约束

树模型可通过单调性约束限制预测随某个特征变化的方向。若某特征有可信的单调先验，例如特定定义下成交概率应随给定价格条件单调调整，则限制相应分裂后的叶值顺序可减少不合理折返。XGBoost 的 monotone_constraints 可用于指定每个特征的单调方向，interaction_constraints 则限制哪些特征可沿同一路径交互

这些约束是对函数类别的显式先验，而非普通特征重要性筛选。许多 Alpha 信号随市场状态可能由动量切换为反转。强制一个全局方向可能抹去条件异质性。因此约束应有具体统计假设或业务含义，并在不同时间段验证，而非看到全样本相关符号为正便设定单调递增

##### 低信噪比下的参数选择

- $\lambda$（reg_lambda）和 $\alpha$（reg_alpha）控制叶值，不是模型中所有输入系数的传统 Ridge 和 Lasso
- $\gamma$ 限制无法抵偿叶复杂度成本的新分裂
- min_child_weight 限制子节点 Hessian 总和。平方损失无权重时近似限制样本数，而分类、加权目标下并不等于行数
- max_depth、max_leaves 限制结构复杂度，subsample、colsample_bytree 等通过行或特征采样引入随机性
- 学习率和 boosting rounds 配合控制逐步累积的修正，early stopping 根据独立验证指标选择迭代轮数

金融数据中高波动、低流动性状态可能形成梯度很大的少数样本。在原始权重中大权重样本的梯度和 Hessian 都更大，影响候选分裂和叶更新。因此改变训练权重会重塑模型寻找规则时关注的信息，而不仅是训练完成后重新缩放预测。若评测目标固定，不能仅依据训练目标下降判断权重平滑有益

GKY 的 Empirical Asset Pricing via Machine Learning 显示树类及神经网络等非线性模型在其月度美国股票预测设定中具有利用复杂交互的潜力。高频匿名数据不一定共享相同机制。通常先以简单 LightGBM/XGBoost 建立时间外基线，在相同数据、特征和评估下检验训练轮数、树复杂度与残差信息的边际贡献


##### References

- [XGBoost: A Scalable Tree Boosting System](https://arxiv.org/abs/1603.02754)
- [Tree Methods](https://xgboost.readthedocs.io/en/stable/treemethod.html)
- [XGBoost，Monotonic Constraints](https://xgboost.readthedocs.io/en/stable/tutorials/monotonic.html)
- [Empirical Asset Pricing via Machine Learning](https://www.nber.org/papers/w25398)
