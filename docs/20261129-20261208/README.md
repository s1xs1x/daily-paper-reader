# 日报 · 2026-11-29 ~ 2026-12-08

- 最近生成时间：2026-12-08 06:46:52 UTC
- 今日累计更新：1 次
- 今日累计推荐总数：24
- 精读区：13
- 速读区：11

## 今日简报（AI）
2026-11-29至12-08共筛出24篇论文（精读13篇、速读11篇），主线集中在模型量化与端侧部署。最值得看的是满分10.0的DIAPASON——把量化感知自蒸馏用到GAP9微控制器上，同时做分类和稠密预测；以及9.0的CMPQ——用输入感知的Hessian阻尼实现补偿量化。普通读者可先从DIAPASON切入理解端侧量化落地，再顺着速读中的量化噪声剪枝、Greedy Hadamard对齐等方向补齐背景。

## 精读区
1. [DIAPASON: Quantization-Aware Self-Distillation for Classification and Dense Prediction on the GAP9 Microcontroller](/20261129-20261208/2611.39696v1-diapason-quantization-aware-self-distillation-for-classification-and-dense-prediction-on-the-gap9-microcontroller) （10.0/10）
2. [CMPQ: Compensatory Quantization via Input-Aware Hessian Damping](/20261129-20261208/2611.39190v1-cmpq-compensatory-quantization-via-input-aware-hessian-damping) （9.0/10）
3. [NestMSQ: Nested Multi-State Quantization for Fast and Accurate LLM Prefill and Decoding](/20261129-20261208/2611.39201v1-nestmsq-nested-multi-state-quantization-for-fast-and-accurate-llm-prefill-and-decoding) （9.0/10）
4. [Dynamic Hybrid Sparse Pruning via Fine-grained Sensitivity Allocation for Large Language Models](/20261129-20261208/2611.39240v1-dynamic-hybrid-sparse-pruning-via-fine-grained-sensitivity-allocation-for-large-language-models) （9.0/10）
5. [SelfQuant: How Language Models Quantize Themselves Under a Fixed Memory Budget](/20261129-20261208/2611.40586v1-selfquant-how-language-models-quantize-themselves-under-a-fixed-memory-budget) （9.0/10）
6. [KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control](/20261129-20261208/2611.40827v1-kli-quant-task-sensitive-w4a4-quantization-for-diffusion-models-via-decoupled-activation-and-weight-error-control) （9.0/10）
7. [Quantization Everywhere with Rotated Fourier Surrogate](/20261129-20261208/2612.00568v1-quantization-everywhere-with-rotated-fourier-surrogate) （9.0/10）
8. [QWER: Quantized Weights and Errors in Reasoning at Three Bits](/20261129-20261208/2612.01177v1-qwer-quantized-weights-and-errors-in-reasoning-at-three-bits) （9.0/10）
9. [Where Compression Hurts: Function-Space Sensitivity for Mixed-Precision Neural Network Quantization](/20261129-20261208/2612.03270v1-where-compression-hurts-function-space-sensitivity-for-mixed-precision-neural-network-quantization) （9.0/10）
10. [CHALICE: Hardware-Legal Code and Scale Optimization for FP4 Quantization](/20261129-20261208/2612.04850v1-chalice-hardware-legal-code-and-scale-optimization-for-fp4-quantization) （9.0/10）
11. [A Survey of Large Language Model Quantization: Representation, Optimization, System, Evaluation, Application and Frontier](/20261129-20261208/2612.04985v1-a-survey-of-large-language-model-quantization-representation-optimization-system-evaluation-application-and-frontier) （9.0/10）
12. [Remove, Compensate, Fold or Factorize? Benchmarking FFN Neuron Pruning in LLMs](/20261129-20261208/2612.05711v1-remove-compensate-fold-or-factorize-benchmarking-ffn-neuron-pruning-in-llms) （9.0/10）
13. [Group-regularized Adaptive Structured Pruning](/20261129-20261208/2612.06744v1-group-regularized-adaptive-structured-pruning) （9.0/10）

## 速读区
1. [Rethinking Planning Recovery in Quantized Latent World Models](/20261129-20261208/2611.40265v1-rethinking-planning-recovery-in-quantized-latent-world-models) （8.0/10）
2. [Noise as Pruning: Quadratic-Form Minimization for Neural Networks on Noisy Hardware](/20261129-20261208/2611.40982v1-noise-as-pruning-quadratic-form-minimization-for-neural-networks-on-noisy-hardware) （8.0/10）
3. [Less Random, More Incoherent: Greedy Hadamard Alignment for LLM Quantization](/20261129-20261208/2612.01389v1-less-random-more-incoherent-greedy-hadamard-alignment-for-llm-quantization) （8.0/10）
4. [Geometry-Screened Refit-Aware Compression of ReLU Networks](/20261129-20261208/2612.03236v1-geometry-screened-refit-aware-compression-of-relu-networks) （8.0/10）
5. [LoSpAttn: Fast Training-Free Hybrid Attention for Vision and Diffusion Transformers](/20261129-20261208/2611.39521v1-lospattn-fast-training-free-hybrid-attention-for-vision-and-diffusion-transformers) （7.0/10）
6. [Acquire, Preserve, or Abstain: Student-Aware Factual Knowledge Distillation](/20261129-20261208/2612.00676v1-acquire-preserve-or-abstain-student-aware-factual-knowledge-distillation) （7.0/10）
7. [Preserving Regularity in Finite-Precision Transformer Approximation](/20261129-20261208/2612.04218v1-preserving-regularity-in-finite-precision-transformer-approximation) （7.0/10）
8. [Who Should Share a Scale? Correction-Aware Token Regrouping for Multimodal KV Cache Quantization](/20261129-20261208/2612.04275v1-who-should-share-a-scale-correction-aware-token-regrouping-for-multimodal-kv-cache-quantization) （7.0/10）
9. [OOD Generalization using Confidence Aware Multi-Teacher Knowledge Distillation](/20261129-20261208/2611.41533v1-ood-generalization-using-confidence-aware-multi-teacher-knowledge-distillation) （6.0/10）
10. [Pruning Redundant Literals in Tsetlin Machines via Minimal Co-Firing Clauses](/20261129-20261208/2612.01468v1-pruning-redundant-literals-in-tsetlin-machines-via-minimal-co-firing-clauses) （6.0/10）
11. [Dual-Band Attention: Efficient LLM Inference With Lightweight Block Sparsity Estimation](/20261129-20261208/2612.01823v1-dual-band-attention-efficient-llm-inference-with-lightweight-block-sparsity-estimation) （6.0/10）

---
使用键盘方向键可在日报/论文之间快速切换。
