# Deep Learning

整理神经网络基础架构、训练方法、通用时间序列预测模型及股票预测模型。架构部分侧重计算流程和表示机制，论文部分介绍具体模型及其实验依据

| 二级目录 | 内容概括 | 笔记 |
| --- | --- | --- |
| [architecture/](architecture/) | 神经网络、时间递推、注意力、因果卷积、图结构和潜在表示 | [ANN](architecture/ANN.md) · [RNN](architecture/RNN.md) · [Transformer](architecture/Transformer.md) · [TCN](architecture/TCN.md) · [GNN](architecture/GNN.md) · [Autoencoder](architecture/Autoencoder.md) |
| [training/](training/) | 共享监督、表示学习及归一化 | [多任务学习](training/多任务学习.md) · [自监督学习](training/自监督学习.md) · [归一化](training/归一化.md) |
| [time-series/](time-series/) | 通用时间序列预测模型及原论文讲解 | [N-BEATS](time-series/N-BEATS.md) · [DLinear](time-series/DLinear.md) · [PatchTST](time-series/PatchTST.md) · [iTransformer](time-series/iTransformer.md) · [TimesNet](time-series/TimesNet.md) |
| [stock-prediction/](stock-prediction/) | 金融面板、跨资产关系及市场状态建模 | [MASTER](stock-prediction/MASTER.md) · [StockMixer](stock-prediction/StockMixer.md) · [HIST](stock-prediction/HIST.md) · [TRA](stock-prediction/TRA.md) |
