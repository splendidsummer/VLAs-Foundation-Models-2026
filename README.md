# VLAs-Foundation-Models-2026

# ICLR 2025 VLA 与具身智能 (Embodied AI) 核心论文总结

这份文档总结了 ICLR 2025 中关于 **Vision-Language-Action (VLA)** 模型与具身智能领域最具代表性的研究成果。

---

## 1. 基础 VLA 模型 (Foundational VLA Models)
*这些模型致力于提升机器人的高层推理与底层控制的协同能力。*

* **Vlaser: Vision-Language-Action Model with Synergistic Embodied Reasoning**
    * **核心创新：** 将 VLM 的空间推理能力与 Flow-matching 动作专家解耦，提升了复杂任务的成功率。
    * **链接：** [OpenReview 页面](https://openreview.net/forum?id=8xTDnj39Ti)
* **VLAS: Vision-Language-Action Model with Speech Instructions**
    * **核心创新：** 首个集成原生语音模态的端到端 VLA，支持语音指令的语义与音色识别。
    * **链接：** [arXiv 预印本](https://arxiv.org/abs/2502.13508)
* **EF-VLA: Vision-Language-Action Models with Aligned Vision Language Features**
    * **核心创新：** 提出早融合（Early-fusion）机制，在微调过程中保留 CLIP 的泛化语义特征。
    * **链接：** [OpenReview 页面](https://openreview.net/forum?id=mFmYqO8M2S)



---

## 2. 跨具身与模型扩展 (Cross-Embodiment & Scaling)
*研究如何让一个模型同时控制不同形态的机器人（如机械臂、四足机器人等）。*

* **X-VLA: Soft-Prompted Transformer as Scalable Cross-Embodiment VLA**
    * **核心创新：** 使用可学习的“软提示（Soft-prompting）”令牌来适配不同的机器人硬件架构。
    * **链接：** [arXiv 预印本](https://arxiv.org/abs/2510.10274)
* **HiMoE-VLA: Hierarchical Mixture-of-Experts for Generalist Policies**
    * **核心创新：** 引入分层混合专家架构，根据当前操作的机器人动态调整模型参数。
    * **链接：** [OpenReview 页面](https://openreview.net/forum?id=53f4642fa5)
* **XR-1: Learning Unified Vision-Motion Representations**
    * **核心创新：** 提出 UVMC 编码，在共享潜空间中统一视觉动力学与动作序列。
    * **链接：** [arXiv 预印本](https://arxiv.org/abs/2511.02776)



---

## 3. 动作解码与扩散模型趋势 (Action Decoding & Diffusion)
*从自回归预测转向更高效、更平滑的扩散模型生成。*

| 论文名称 | 核心技术 | 链接 |
| :--- | :--- | :--- |
| **dVLA** | 离散扩散 (Discrete Diffusion) + 多模态 CoT | [arXiv Link](https://arxiv.org/abs/2508.20072) |
| **DIVA** | 并行化动作生成 (Parallelized Generation) | [OpenReview Link](https://openreview.net/forum?id=1f8441ce4c) |
| **Discrete Diffusion VLA** | 动作块生成 (Action Chunking) | [arXiv Link](https://arxiv.org/abs/2508.20072) |

---

## 4. 空间感知与物理基准 (Spatial Representation & Benchmarking)
*解决模型在 3D 空间理解和物理法则认识上的缺陷。*

* **SPA: 3D Spatial-Awareness Enables Effective Embodied Representation**
    * **核心创新：** 通过可微神经渲染为 ViT 注入 3D 空间感。
    * **链接：** [OpenReview 页面](https://openreview.net/forum?id=6TLdqAZgzn)
* **PhysBench: Benchmarking Vision-Language Models for Physical World Understanding**
    * **核心创新：** 建立了首个系统化评估 VLM 对物理世界（如重力、摩擦力）理解的基准测试。
    * **链接：** [OpenReview 页面](https://openreview.net/forum?id=Q6a9W6kzv5)

---
*文档生成日期：2026年2月*
