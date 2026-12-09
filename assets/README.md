# Assets

仅收录有助于理解机制的论文图表、作者官方架构图及正式教材图示。所有图片均来自原始公开资料，不使用自行绘制的示意图；图中公式、坐标与图例保留原样，必要时仅裁取完整图表或转换为白底 PNG

##### 模型与训练

| 图表 | 原始资料 | 许可或复用说明 |
| --- | --- | --- |
| [RNN 展开](dl-rnn-unroll.png) · [LSTM](dl-lstm-gates.png) · [GRU](dl-gru-gates.png) | Zhang、Lipton、Li、Smola, [Dive into Deep Learning](https://github.com/d2l-ai/d2l-en/tree/23d7a5aecceee57d1292c56e90cce307f183bb0a/img)，原 SVG 为 rnn.svg、lstm-3.svg、gru-3.svg | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)，白底 PNG 转换 |
| [Transformer 总体结构](dl-transformer-architecture.png) · [Multi-Head Attention](dl-transformer-multi-head.png) · [Scaled Dot-Product Attention](dl-transformer-scaled-attention.png) | Vaswani et al., [Attention Is All You Need, Fig. 1–2](https://arxiv.org/html/1706.03762v7#S3.F1) | 依该版本注明出处后用于学术作品的图表许可；具体版权声明见原文 |
| [GNN 消息传递](dl-gnn-message-passing.png) | Dwivedi et al., [Benchmarking Graph Neural Networks, Fig. 5](https://www.jmlr.org/papers/volume24/22-0567/22-0567.pdf#page=15)，原图改编自 Bresson 与 Laurent（2017） | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，原图裁取 |
| [HIST 总体架构](dl-paper-hist-framework.png) · [HIST 概念传播](dl-paper-hist.png) | Xu et al., [HIST, Fig. 2–3](https://arxiv.org/abs/2110.13716v2) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，原图裁取 |
| [MASTER](dl-paper-master.png) | Li et al., [论文 Fig. 2 的作者官方架构图](https://github.com/SJTU-Quant/MASTER/blob/de8f58557096abde4216a701b35fc4368158d111/framework.png) | MIT |
| [TRA](dl-paper-tra.png) | Lin et al., [Learning Multiple Stock Trading Patterns with Temporal Routing Adaptor and Optimal Transport, Fig. 4](https://arxiv.org/pdf/2106.12950v2#page=4) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，原图裁取 |
| [PatchTST](dl-paper-patchtst.png) | Nie et al., [论文 Fig. 1 的作者官方架构图](https://github.com/yuqinie98/PatchTST/blob/204c21efe0b39603ad6e2ca640ef5896646ab1a9/pic/model.png) | Apache-2.0 |
| [iTransformer](dl-paper-itransformer.png) | Liu et al., [作者官方架构图](https://github.com/thuml/iTransformer/blob/c2426e68ca13f74aaec08045c5c724d8ad328124/figures/architecture.png) | MIT |
| [TimesNet](dl-paper-timesnet.png) | Wu et al., [作者官方架构图](https://github.com/thuml/TimesNet/blob/2b39e14cd16448e0ed94e4df81c4f5dc86f658d9/pic/timesnet.png) | MIT |

##### 金融与交易

| 图表 | 原始资料 | 许可或复用说明 |
| --- | --- | --- |
| [有效前沿与切点组合](finance-capm-frontier.png) · [证券市场线](finance-capm-sml.png) | Andrew W. Lo, MIT OpenCourseWare 15.401 Finance Theory I, [CAPM and APT, Slide 4、11](https://ocw.mit.edu/courses/15-401-finance-theory-i-fall-2008/411d7d9df37d4d0440b18e17e8cea3a9_MIT15_401F08_lec15.pdf)，© 2007–2008 Andrew W. Lo | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)，原图裁取，仅供非商业学习 |
| [期权支付与损益](finance-option-payoffs.png) | Andrew W. Lo, MIT OpenCourseWare 15.401 Finance Theory I, [Options, Slide 8](https://ocw.mit.edu/courses/15-401-finance-theory-i-fall-2008/c40ecc0cc0dce0fbf2d229bc4027c43b_MIT15_401F08_lec10.pdf)，© 2007–2008 Andrew W. Lo | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)，原图裁取，仅供非商业学习 |
| [订单簿](trading-orderbook.png) | Todd et al., [Crossed and Locked Quotes in a Multi-Market Simulation, Fig. 1](https://doi.org/10.1371/journal.pone.0151096.g001)，© 2016 Todd et al. | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [CAST 预测及控制结构](trading-cast-architecture.png) | Peng、Khushi、Poon，[作者官方架构图](https://github.com/FanBroWell/CAST/blob/2d0ff46104611a47940be11db73717a663a0457a/figures/architecture.png)，© 2026 Yu Peng, Matloob Khushi, and Josiah Poon | Apache-2.0，原文件保留 |
| [Qlib 工作流](coding-qlib-framework.png) | Microsoft Qlib, [官方架构图](https://github.com/microsoft/qlib/blob/54355232463878d2eebb91fe0ee5fa7fa1f5976c/docs/_static/img/framework.png) | MIT |

##### 官方原图在线嵌入

以下图表由原论文或作者官方仓库托管，Markdown 中直接嵌入图像地址，未将图像文件复制至本仓库。这些图片需联网加载，不提供离线副本

| 图表 | 原始资料 | 官方图片 |
| --- | --- | --- |
| TCN 扩张卷积及残差块 | Bai、Kolter、Koltun，[An Empirical Evaluation of Generic Convolutional and Recurrent Networks for Sequence Modeling, Fig. 1(a–b)](https://arxiv.org/html/1803.01271v2#S3.F1) | [扩张卷积](https://arxiv.org/html/1803.01271v2/dilated_causal_conv.svg) · [残差块](https://arxiv.org/html/1803.01271v2/optimized_residual.svg) |
| N-BEATS 双残差堆叠 | Oreshkin et al., [N-BEATS, Fig. 1](https://arxiv.org/html/1905.10437v4#S3.F1) | [架构图](https://arxiv.org/html/1905.10437v4/NBEATS-FinalDiagram.png) |
| StockMixer | Fan、Shen，[官方实现](https://github.com/SJTU-DMTai/StockMixer/tree/cce13598afd3ff33ae317700a85ae08db0554652) | [架构图](https://raw.githubusercontent.com/SJTU-DMTai/StockMixer/cce13598afd3ff33ae317700a85ae08db0554652/framework.png) |
| 归一化统计轴 | Wu、He，[Group Normalization, Fig. 2](https://arxiv.org/html/1803.08494v3#S2.F2) | [归一化对照图](https://arxiv.org/html/1803.08494v3/all_norms.svg) |

第三方作品保留原许可证，许可条件包括署名及适用的非商业使用与相同方式共享限制，不能因为收录在本仓库而视为获得重新授权。MIT、Apache-2.0 原始许可文本见 [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt)
