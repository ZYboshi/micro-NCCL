# micro-NCCL

一个从零探索 GPU 集合通信的学习项目。当前处于设计阶段，尚无可运行的实现。

## 从 AllReduce 开始

四个 rank 各有一份数组。怎样让每个 rank 都得到逐元素求和的完整结果？沿着一个环传递数据时，每一轮谁在发送、谁在归约、哪一块数据已经算完？

计划用小规模算例推演数据流，再用正确性测试检验实现。后续性能实验会记录硬件环境、消息大小、计时方式和对照结果。

## 参考资料

- [NVIDIA NCCL 集合通信语义](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/collectives.html)
- [zhoujuan0305/nano-nccl](https://github.com/zhoujuan0305/nano-nccl) 的实现范围与实验方法
