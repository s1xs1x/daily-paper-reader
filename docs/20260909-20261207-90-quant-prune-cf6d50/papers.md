# quant-prune · 90天

以下为本次精选论文最终清单，按相关性评分降序排列。

- **研究需求**：请帮我查找有关模型量化、剪枝、蒸馏相关的论文 保留原需求全部核心边界；本次聚焦已有关键词：quantization aware training 该关键词原语义：Quantization-aware training methods that optimize models for low-precision inference.
- **本次细化**：本次仅聚焦原有关键词「quantization aware training」，不扩展原范围。
- **覆盖范围**：arXiv 2026-09-09 ~ 2026-12-07

## 精读区（50 篇）

1. [Group-regularized Adaptive Structured Pruning](https://arxiv.org/abs/2612.06744v1) · `Arxiv2612` · 分数 9.0
   - 中文标题：组正则化自适应结构化剪枝
   - 核心亮点：通过组正则自适应稀疏实现结构化剪枝以压缩网络
2. [Quantization Everywhere with Rotated Fourier Surrogate](https://arxiv.org/abs/2612.00568v2) · `Arxiv2612` · 分数 9.0
   - 中文标题：基于旋转傅里叶代理的普适量化
   - 核心亮点：面向量化感知优化的原理化梯度估计器
3. [DIAPASON: Quantization-Aware Self-Distillation for Classification and Dense Prediction on the GAP9 Microcontroller](https://arxiv.org/abs/2611.39696v1) · `Arxiv2611` · 分数 9.0
   - 中文标题：DIAPASON：面向GAP9微控制器上分类与密集预测的量化感知自蒸馏
   - 核心亮点：面向微控制器2比特权重的量化感知自蒸馏训练
4. [Dynamic Hybrid Sparse Pruning via Fine-grained Sensitivity Allocation for Large Language Models](https://arxiv.org/abs/2611.39240v1) · `Arxiv2611` · 分数 9.0
   - 中文标题：面向大语言模型的基于细粒度敏感度分配的动态混合稀疏剪枝
   - 核心亮点：面向大模型敏感度引导的混合稀疏剪枝
5. [Teaching Students to Stand on Their Own: Distilling Vision Foundation Models for Fine-Grained Few-Shot Class-Incremental Learning](https://arxiv.org/abs/2611.33749v1) · `Arxiv2611` · 分数 9.0
   - 中文标题：让学生自立：面向细粒度少样本类增量学习的视觉基础模型蒸馏
   - 核心亮点：将视觉基础模型蒸馏为紧凑学生模型
6. [A Continuous Relaxation of Quantization-Aware Training](https://arxiv.org/abs/2611.27056v1) · `Arxiv2611` · 分数 10.0
   - 中文标题：量化感知训练的连续松弛
   - 核心亮点：通过渐进改变位宽实现量化感知训练的连续松弛
7. [Performance Analysis of Quantization-Aware Neural Channel Estimation with Low-Precision Inference](https://arxiv.org/abs/2611.14757v1) · `Arxiv2611` · 分数 9.0
   - 中文标题：低精度推理条件下量化感知神经信道估计的性能分析
   - 核心亮点：INT8与FP8量化感知训练及低精度推理
8. [SteerDistill: Quantizing LLM Agents via Closed-Loop Teacher Steering](https://arxiv.org/abs/2611.13410v1) · `Arxiv2611` · 分数 9.0
   - 中文标题：SteerDistill：通过闭环教师引导量化LLM智能体
   - 核心亮点：面向低比特LLM智能体的量化感知蒸馏
9. [Sensitivity-Gated Accumulator Caching for On-Device Learning of Low-Bit Hand Networks](https://arxiv.org/abs/2611.10991v1) · `Arxiv2611` · 分数 9.0
   - 中文标题：面向低比特手部网络端侧学习的敏感度门控累加器缓存
   - 核心亮点：低比特端上适应中的量化感知训练开销问题
10. [MACaQ: Fast, Model Agnostic Calibrated Quantization for Low-Precision Weights and Activations](https://arxiv.org/abs/2611.10649v2) · `Arxiv2611` · 分数 9.0
   - 中文标题：MACaQ：面向低精度权重与激活的快速、模型无关校准量化
   - 核心亮点：面向低精度权重和激活的W4A4训练后量化
11. [ResQAdam: Residual-Preserving Adaptive Optimization for Memory-Efficient Quantization Aware Training](https://arxiv.org/abs/2611.08924v1) · `Arxiv2611` · 分数 9.0
   - 中文标题：ResQAdam：面向内存高效量化感知训练的残差保留自适应优化
   - 核心亮点：面向量化感知训练的内存高效优化器
12. [ProQuant: Progressive Quantization-aware Training for Edge MLLMs](https://arxiv.org/abs/2611.08216v1) · `Arxiv2611` · 分数 10.0
   - 中文标题：ProQuant：面向边缘多模态大语言模型的渐进式量化感知训练
   - 核心亮点：面向边缘多模态大模型低比特的渐进式量化感知训练
13. [Structured Channel Network Pruning with Bi-Sparse Matrix Factorization](https://arxiv.org/abs/2611.00566v1) · `Arxiv2611` · 分数 9.0
   - 中文标题：基于双稀疏矩阵分解的结构化通道网络剪枝
   - 核心亮点：基于双稀疏矩阵分解的结构化通道剪枝
14. [SRA: Selective Residual Adaptation for LLM Reasoning Enhancement](https://arxiv.org/abs/2610.34199v1) · `Arxiv2610` · 分数 9.0
   - 中文标题：SRA：面向LLM推理增强的选择性残差适配
   - 核心亮点：面向轻量学生模型推理能力的知识蒸馏校正
15. [SQuAT: Spherical Lattice Vector Quantization-Aware Training](https://arxiv.org/abs/2610.31412v1) · `Arxiv2610` · 分数 9.0
   - 中文标题：SQuAT：球面格向量量化感知训练
   - 核心亮点：面向低比特大模型的向量量化感知训练
16. [TernScope: Model-Hardware Co-Design for Efficient Ternary Endoscopic Segmentation](https://arxiv.org/abs/2610.29617v1) · `Arxiv2610` · 分数 9.0
   - 中文标题：TernScope：面向高效三值内窥镜分割的模型-硬件协同设计
   - 核心亮点：三值渐进量化感知训练
17. [Right On Q: Recovering Reasoning under Quantization via Self-Generated Trajectories](https://arxiv.org/abs/2610.29378v1) · `Arxiv2610` · 分数 9.0
   - 中文标题：Right On Q：通过自生成轨迹恢复量化模型中的推理能力
   - 核心亮点：通过自生成轨迹的量化感知训练恢复低比特大模型推理能力
18. [Building a Nested LADDER for LLM Unstructured Post-Training Pruning](https://arxiv.org/abs/2610.28773v1) · `Arxiv2610` · 分数 9.0
   - 中文标题：为 LLM 非结构化训练后剪枝构建嵌套式 LADDER
   - 核心亮点：大语言模型的非结构化后训练剪枝
19. [E8-QAT: Efficient 2-Bit Quantization-Aware Training with Implicit Lattice Codebooks](https://arxiv.org/abs/2610.27699v1) · `Arxiv2610` · 分数 10.0
   - 中文标题：E8-QAT：基于隐式格码本的高效2比特量化感知训练
   - 核心亮点：基于隐式格码本的二比特量化感知训练
20. [ShiftQAT: Quantization-Aware Training for the Numerical Contract of a Fixed-Function Edge CNN Accelerator](https://arxiv.org/abs/2610.21695v1) · `Arxiv2610` · 分数 9.0
   - 中文标题：ShiftQAT：面向固定功能边缘CNN加速器数值契约的量化感知训练
   - 核心亮点：量化感知训练流程，产出满足边缘加速器整型数值契约的网络
21. [Fractional Power-of-Two Quantization for Efficient and Effective Multiplier-Free LLM Inference](https://arxiv.org/abs/2610.21257v1) · `Arxiv2610` · 分数 9.0
   - 中文标题：用于高效且有效的无乘法器LLM推理的分式二次幂量化
   - 核心亮点：面向高效LLM推理的低比特量化
22. [Recovering Low-Bit Failures in Vision-Language-Action Policies via Quantization-Conditioned Reinforcement Learning](https://arxiv.org/abs/2610.15675v1) · `Arxiv2610` · 分数 9.0
   - 中文标题：通过量化条件强化学习挽救视觉-语言-动作策略中的低比特失败
   - 核心亮点：面向低比特VLA策略部署的量化感知训练
23. [WUSPruner: Second-Moment-Optimal Transforms for Structured Pruning](https://arxiv.org/abs/2610.15394v1) · `Arxiv2610` · 分数 9.0
   - 中文标题：WUSPruner：面向结构化剪枝的二阶矩最优变换
   - 核心亮点：面向大语言模型结构化剪枝的变换框架
24. [FidelityQ: Preserving Predictive Fidelity in Ultra-Low-Bit Language Model Quantization](https://arxiv.org/abs/2610.14934v1) · `Arxiv2610` · 分数 9.0
   - 中文标题：FidelityQ：在超低比特语言模型量化中保持预测保真度
   - 核心亮点：面向大模型高效部署的超低比特量化
25. [OnlineQAT: On-Policy Distillation for Ultra-Low-Bit Large Language Models](https://arxiv.org/abs/2610.09346v1) · `Arxiv2610` · 分数 10.0
   - 中文标题：OnlineQAT：面向超低位大语言模型的同策略蒸馏
   - 核心亮点：结合在策略蒸馏的量化感知训练以恢复超低比特大模型精度
26. [Few Bits, One Law: Toward W2A4KV2](https://arxiv.org/abs/2610.09202v1) · `Arxiv2610` · 分数 9.0
   - 中文标题：少比特，一法则：迈向 W2A4KV2
   - 核心亮点：面向W2A4KV2联合压缩的统一量化感知训练框架
27. [Q-PACE: Dynamic Precision Allocation for Quantization-Aware Training](https://arxiv.org/abs/2610.09183v1) · `Arxiv2610` · 分数 10.0
   - 中文标题：Q-PACE：面向量化感知训练的动态精度分配
   - 核心亮点：直接面向量化感知训练的动态混合精度分配方法
28. [TRACE: Rollout-Guided Quantization-Aware Training for FP4 Reinforcement Learning of MoE Language Models](https://arxiv.org/abs/2610.07767v2) · `Arxiv2610` · 分数 9.0
   - 中文标题：TRACE：面向 MoE 语言模型 FP4 强化学习的 Rollout 引导量化感知训练
   - 核心亮点：面向强化学习的FP4量化感知训练
29. [Q-MINO: A Minimal-Norm Method for Quantization-Aware Training](https://arxiv.org/abs/2610.00738v1) · `Arxiv2610` · 分数 10.0
   - 中文标题：Q-MINO：一种用于量化感知训练的最小范数方法
   - 核心亮点：面向量化感知训练的最小范数优化器
30. [QATFactory: A Versatile, Deployment-Aligned Framework for Quantization-aware Training and Distillation of LLMs](https://arxiv.org/abs/2609.39223v2) · `Arxiv2609` · 分数 9.0
   - 中文标题：QATFactory：一个通用且面向部署对齐的大语言模型量化感知训练与蒸馏框架
   - 核心亮点：面向LLM量化感知训练与蒸馏的框架
31. [Quantization-Aware Pre-Training with Constrained Empirical Weight Distribution](https://arxiv.org/abs/2609.32659v1) · `Arxiv2609` · 分数 9.0
   - 中文标题：基于约束经验权重分布的量化感知预训练
   - 核心亮点：带震荡抑制的量化感知预训练
32. [Floating-Point Microformat Quantization and Pruning for Efficient MU-MIMO Neural Receivers](https://arxiv.org/abs/2609.31177v1) · `Arxiv2609` · 分数 9.0
   - 中文标题：用于高效MU-MIMO神经接收机的浮点微格式量化与剪枝
   - 核心亮点：权重与激活的量化感知训练
33. [Train Where the Quantized Model Goes: On-Policy Distillation for Low-Bit Reasoning](https://arxiv.org/abs/2609.26708v1) · `Arxiv2609` · 分数 9.0
   - 中文标题：在量化模型所到之处训练：面向低比特推理的在线策略蒸馏
   - 核心亮点：量化感知蒸馏结合在线策略训练以适配低比特推理
34. [Real-Time Plasma State Prediction via FPGA-Accelerated Quantized Recurrent Probabilistic Neural Networks](https://arxiv.org/abs/2609.23141v1) · `Arxiv2609` · 分数 9.0
   - 中文标题：基于FPGA加速的量化循环概率神经网络的实时等离子体状态预测
   - 核心亮点：采用QKeras量化感知训练实现低精度FPGA推理
35. [Beyond Shadow Weights: Quantization-Aware Training as Quantized-Endpoint Descent](https://arxiv.org/abs/2609.21834v1) · `Arxiv2609` · 分数 9.0
   - 中文标题：超越影子权重：量化感知训练作为量化端点下降
   - 核心亮点：量化感知训练量化端点动力学的理论分析
36. [Efficient Quantization-Aware Distillation with Cross-Modal Alignment for Edge Vision-Language Models](https://arxiv.org/abs/2609.16689v1) · `Arxiv2609` · 分数 9.0
   - 中文标题：面向边缘视觉-语言模型的高效量化感知蒸馏与跨模态对齐
   - 核心亮点：面向边缘视觉语言模型的量化感知训练与蒸馏结合
37. [Distributional Fidelity Matters: Recovering Low-Bit Diffusion Generators](https://arxiv.org/abs/2612.08127v1) · `Arxiv2612` · 分数 8.0
   - 中文标题：分布保真度至关重要：恢复低比特扩散生成器
   - 核心亮点：基于分布匹配的低比特扩散生成器量化感知恢复
38. [Towards High-performance and Fine-grained SSL Speech Foundation Models Pruning Using Sparsity-Aware Self-Pinching Gates](https://arxiv.org/abs/2611.38714v1) · `Arxiv2611` · 分数 8.0
   - 中文标题：基于稀疏感知自收缩门的高性能细粒度SSL语音基础模型剪枝
   - 核心亮点：语音模型的结构化与非结构化剪枝
39. [Multiplier-less Neural Network Inference for Low-Power Embedded LSTMs](https://arxiv.org/abs/2611.38224v1) · `Arxiv2611` · 分数 8.0
   - 中文标题：面向低功耗嵌入式LSTM的无乘法器神经网络推理
   - 核心亮点：面向低功耗神经网络推理的定点量化框架
40. [Repairing the Trustworthiness of Distilled Language Models](https://arxiv.org/abs/2611.34831v1) · `Arxiv2611` · 分数 8.0
   - 中文标题：修复蒸馏语言模型的可信性
   - 核心亮点：修复教师到学生蒸馏引入的可信性退化
41. [Rethinking Knowledge Distillation for Diffusion Language Models](https://arxiv.org/abs/2611.33670v1) · `Arxiv2611` · 分数 8.0
   - 中文标题：重新思考扩散语言模型的知识蒸馏
   - 核心亮点：面向扩散语言模型的教师到学生知识蒸馏
42. [Quantizing in the Loop: Drift-Aware Ultra-Low-Bit Vision-Language-Action Models](https://arxiv.org/abs/2611.30178v1) · `Arxiv2611` · 分数 8.0
   - 中文标题：在环量化：面向漂移感知的超低比特视觉-语言-动作模型
   - 核心亮点：面向高效部署的超低比特量化
43. [Bridging Teacher-Student Capability Gaps with Recurrent Computation](https://arxiv.org/abs/2611.28603v1) · `Arxiv2611` · 分数 8.0
   - 中文标题：通过循环计算弥合师生能力差距
   - 核心亮点：从大教师到大模型到更小学生的知识蒸馏
44. [Efficient Latent Reasoning for Vision-Language Model via Dynamics-Aware Quantization and Distillation](https://arxiv.org/abs/2611.25670v1) · `Arxiv2611` · 分数 8.0
   - 中文标题：基于动态感知量化与蒸馏的视觉语言模型高效潜在推理
   - 核心亮点：结合量化与蒸馏提升视觉语言模型潜空间推理效率
45. [SilverSpoon-KD: A General-Purpose Toolkit for Knowledge Distillation](https://arxiv.org/abs/2611.22842v1) · `Arxiv2611` · 分数 8.0
   - 中文标题：SilverSpoon-KD：一个通用知识蒸馏工具包
   - 核心亮点：统一多种知识蒸馏范式的开源工具包
46. [LoopPrune: Recurrent Pruning for Looped Diffusion Transformers](https://arxiv.org/abs/2611.22757v2) · `Arxiv2611` · 分数 8.0
   - 中文标题：LoopPrune：面向循环扩散Transformer的循环剪枝
   - 核心亮点：面向循环扩散Transformer的循环结构化剪枝与恢复
47. [NanoNet: Ultra-Lightweight Network for MRI Brain Tumor Classification toward Edge AI](https://arxiv.org/abs/2611.11071v1) · `Arxiv2611` · 分数 8.0
   - 中文标题：NanoNet：面向边缘AI的MRI脑肿瘤分类超轻量级网络
   - 核心亮点：研究INT8量化感知训练并结合结构化剪枝与知识蒸馏
48. [CodeQuant2: Enhanced Outlier Mitigation and Adaptive Clustering for Low-Precision LRMs](https://arxiv.org/abs/2611.09868v1) · `Arxiv2611` · 分数 8.0
   - 中文标题：CodeQuant2：面向低精度 LRM 的增强异常值缓解与自适应聚类
   - 核心亮点：面向大型推理模型的低精度量化
49. [RAPID: Increasing Efficiency of Internal Distillation via Randomized Methods](https://arxiv.org/abs/2611.04081v2) · `Arxiv2611` · 分数 8.0
   - 中文标题：RAPID：通过随机化方法提升内部蒸馏的效率
   - 核心亮点：从大教师到小学生的高效内部激活蒸馏
50. [ZOPGA-KD: Zeroth Order PGA Guided Data Free Knowledge Distillation](https://arxiv.org/abs/2611.00908v1) · `Arxiv2611` · 分数 8.0
   - 中文标题：ZOPGA-KD：零阶PGA引导的无数据知识蒸馏
   - 核心亮点：从教师到学生的无数据知识蒸馏
