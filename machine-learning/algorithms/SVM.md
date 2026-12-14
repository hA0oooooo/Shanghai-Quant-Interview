
支持向量机（SVM）从许多可行的分类平面中选择距最近样本更远的一个。训练的关键在于给平面的尺度一个约定，否则把法向量和截距同时放大就能增加函数值，却没有改变任何样本到边界的实际距离

##### 最大间隔

支持向量机（Support Vector Machine）是一类通过控制决策超平面和训练误差来获得泛化能力的模型。对于二元标签 $y_i\in\{-1,1\}$，设分界面

$$
f(x)=w^\top x+b=0
$$

点 $x_i$ 到超平面的有符号距离为 $(w^\top x_i+b)/\|w\|_2$。同时扩大 $w,b$ 不改变超平面，因此在线性可分时可以把最靠近边界的样本规范化为 $y_if(x_i)=1$，得到两侧支持超平面间距 $2/\|w\|_2$

硬间隔 SVM 最大化间隔，等价于以下凸优化

$$
\min_{w,b}\frac12\|w\|_2^2
\quad \text{s.t. }y_i(w^\top x_i+b)\ge1,\ \forall i
$$

到超平面的带符号几何距离为 $y_i(w^\top x_i+b)/\lVert w\rVert$。可分时，把最小函数间隔固定为一，最近点的距离就变成 $1/\lVert w\rVert$。这一推导依赖输入空间中的距离。若某列从小数改成基点，欧氏距离和对应系数的惩罚都会改变，所以标准化需要在训练折内完成

##### 软间隔和 Hinge Loss

真实样本经常重叠或存在离群点，硬间隔约束未必可行。允许松弛量 $\xi_i\ge0$ 后，

$$
\begin{aligned}
\min_{w,b,\xi}\quad&\frac12\|w\|_2^2+C\sum_i\xi_i\\
\text{s.t.}\quad& y_i(w^\top x_i+b)\ge1-\xi_i
\end{aligned}
$$

最优 $\xi_i=\max(0,1-y_if(x_i))$，将其代入得到正则化 Hinge Loss

$$
\frac12\|w\|_2^2+
C\sum_i\max(0,1-y_if(x_i))
$$

若样本被正确分类且 functional margin 大于等于 1，则损失为 0；正确但接近边界或分类错误的样本继续贡献损失。$C$ 越大越重视误分类及间隔违规，越小则相对更强调大间隔和低范数。与 Logistic 回归不同，SVM 直接控制分类间隔，原始输出并非概率

##### 对偶和核函数

在软间隔问题中，引入拉格朗日乘子 $\alpha_i$，对 $w,b,\xi$ 消元得到对偶

$$
\begin{aligned}
\max_\alpha\quad&\sum_i\alpha_i-
\frac12\sum_{i,j}\alpha_i\alpha_jy_iy_jx_i^\top x_j\\
\text{s.t.}\quad&0\le\alpha_i\le C,\quad
\sum_i\alpha_i y_i=0
\end{aligned}
$$

并且 $w=\sum_i\alpha_i y_i x_i$。非零 $\alpha_i$ 对应支持向量。仅依赖样本内积的对偶形式允许用正半定核函数 $K(x_i,x_j)=\langle\phi(x_i),\phi(x_j)\rangle$ 替换原空间内积，不显式构建高维特征 $\phi$

$$
f(x)=\sum_i\alpha_i y_iK(x_i,x)+b
$$

常见 RBF 核 $K(x,z)=\exp(-\gamma\|x-z\|_2^2)$。$\gamma$ 小时，距离较远的点仍有较高相似度，决策面更平滑；$\gamma$ 大时，相似度迅速下降，边界可能变成大量局部区域。输入特征的尺度直接影响距离，所以通常需要使用训练集估计的标准化参数

##### 对偶推导和支持向量

软间隔问题的完整拉格朗日函数为

$$
\mathcal L=\frac12\|w\|^2+C\sum_i\xi_i
+\sum_i\alpha_i[1-\xi_i-y_i(w^\top x_i+b)]
-\sum_i\gamma_i\xi_i
$$

其中 $\alpha_i,\gamma_i\ge0$。对 $w,b,\xi_i$ 分别置梯度为零，得到

$$
w=\sum_i\alpha_i y_i x_i,\quad
\sum_i\alpha_i y_i=0,\quad
C-\alpha_i-\gamma_i=0
$$

第三项与乘子非负性共同给出 $0\le\alpha_i\le C$。将上述等式代回拉格朗日函数，就消去了原问题的连续参数，只剩前文给出的对偶二次规划

互补松弛条件为

$$
\alpha_i[y_if(x_i)-1+\xi_i]=0,\qquad
\gamma_i\xi_i=0
$$

因而若 $0<\alpha_i<C$，第二式及 $\gamma_i=C-\alpha_i>0$ 给出 $\xi_i=0$，第一式给出 $y_if(x_i)=1$，即样本恰好在间隔边界上。可利用这些样本恢复截距 $b=y_i-\sum_j\alpha_jy_jK(x_j,x_i)$。若 $\alpha_i=0$，样本不进入最终核展开；若 $\alpha_i=C$，样本可能处在间隔内部，也可能被分类错误，但不能断言所有达到上界的样本都误分类

核方法可直接利用具有非线性交互能力的特征空间。以 XOR 为例，输入 $x=(x_1,x_2)$，$x_1,x_2\in\{-1,1\}$，令类别 $y=-x_1x_2$；原二维线性超平面无法分开标签。加入乘积特征后，只需在第三维使用系数 $-1$ 就能分开。二阶多项式核 $(x^\top z+1)^2$ 隐式包含相应线性、平方及乘积项，而无需手工展开高维输入；对金融数据，大量无关高维乘积项也可能增加过拟合，且核复杂度对数据标准化非常敏感

若一组样本已严格位于间隔之外，其对偶系数为零，预测函数中不再出现这些样本。金融标签高度重叠时，大量观测可能集中在边界附近，支持向量集合随训练历史增长，核预测的存储和延迟也会随之增加

##### SVR

支持向量回归（Support Vector Regression）将间隔思想用于连续目标。常见 $\varepsilon$-insensitive loss 为

$$
L_\varepsilon(y,f(x))=\max(0,|y-f(x)|-\varepsilon)
$$

在误差不超过 $\varepsilon$ 时不惩罚；超出后以线性方式罚差。这可以忽略小范围噪声并控制模型复杂度，但 $\varepsilon$ 的单位与标签相同，需要考虑训练标签尺度。高频金融标签中，大量小收益可能包含经济上重要的方向和幅度信息，因此忽略它们是否有益取决于实际任务，不能单靠抗噪直觉决定

##### 回归的间隔解释

SVR 的一个常见原始问题为

$$
\begin{aligned}
\min_{w,b,\xi,\xi^*}\quad&
\frac12\|w\|^2+C\sum_i(\xi_i+\xi_i^*)\\
\mathrm{s.t.}\quad&
y_i-f(x_i)\le\varepsilon+\xi_i\\
&f(x_i)-y_i\le\varepsilon+\xi_i^*\\
&\xi_i,\xi_i^*\ge0
\end{aligned}
$$

这相当于在拟合函数两侧构造一个宽度 $2\varepsilon$ 的允许误差管，只有触碰或超出管壁的样本可能成为支持向量。设 $\varepsilon=0.02$，预测误差分别为 0.01、−0.02、0.05，则 $\varepsilon$-insensitive loss 分别为 0、0、0.03。与平方损失相比，将误差 0.05 翻倍为 0.10，损失从 0.03 变为 0.08 而不是四倍增长

如果用股价单位变化、基点或标准差归一化收益作为标签，$\varepsilon$ 的数值意义完全不同。需要将超参数解释成标签尺度下可容许的误差，不能把固定参数跨资产类别或预测频率照搬

##### 量化建模

SVM 在样本不太大、特征工程充分且需要非线性边界时可以成为有价值的对照。对于预测订单事件、波动率状态或有限样本金融分类问题，间隔正则化和核函数表达力是其特点

精确核 SVM 往往面临 $n\times n$ 核矩阵导致的内存与训练开销，实际求解器复杂度取决于数据和缓存策略，但通常难以直接用于千万行面板。线性 SVM、随机 Fourier 特征和其他核近似可降低困难，代价是改变表示或优化方式。相较树模型，RBF SVM 对数据尺度、超参数和分布漂移更加敏感；市场新状态可能与所有历史支持向量距离较远，核响应趋近于零，预测接近截距却未必代表可靠的低风险判断

对于经济意义依赖幅度或事件概率的任务，SVM decision score 不应直接解释为预期收益或事件概率，需要时间外校准。实现细节


##### References

- [Support-Vector Networks](https://doi.org/10.1007/BF00994018)
- [scikit-learn SVM](https://scikit-learn.org/stable/modules/svm.html)
