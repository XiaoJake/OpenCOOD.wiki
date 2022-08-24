[Welcome to the OpenCOOD wiki!](https://mp.weixin.qq.com/s?__biz=MzU1MjY4MTA1MQ==&mid=2247599200&idx=2&sn=3a2124e85a418d6bf2cc96c853b2bc23&chksm=fbfd6f54cc8ae64266a56be4b60f98782e4b88d94484f1bf20da50add7830d24dccc9e6212e4&mpshare=1&scene=1&srcid=0225ZIhKSsmsWqQHA9Xmggp4&sharer_sharetime=1645761307150&sharer_shareid=040ce859203a3ad6dcf8281210787564&version=4.0.12.6015&platform=win#rd)

该文章除了数据集与benchmark之外，还开源了首个协同感知代码框架 OpenCOOD (https://github.com/DerrickXuNu/OpenCOOD。该代码框架的主要特征有：

提供了一套简易易用地API，方便用户读取OPV2V数据并转化为相应的格式供pytorch模型直接使用。
提供了多个SOTA 3D点云检测模型代码，包括PointPillar, VoxelNet, Pixor, SECOND
支持多种常见地多智能体融合策略，包括后融合，前融合，中间层融合。
提供多种协同感知SOTA模型，包括Cooper, F-Cooper, Attentive Fusion (本文的中间层融合方法)等，并且作者承诺会持续更新所有市面上的最新算法
提供使用的log replay工具来回放OPV2V数据，并支持用户在不改变原数据的基础上增加新事件。
代码库还提供了详细的文档和tutorial, 方便用户更好理解。
