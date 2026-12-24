# AI Infra Map · 华为 & 阿里系 AI Infra 开源地图

> 一份写给 AI Infra 工程师的生态地图：把华为（昇腾 / MindSpore）和阿里系（阿里云、淘天、蚂蚁、魔搭等）**公开开源**的 AI Infra 项目，按技术方向整理在一处。
>
> 适合：想系统了解昇腾 / 阿里 AI Infra 技术栈的工程师、准备面试的人、想找准方向的同行。
>
> 说明：项目信息来自各团队公开的 GitHub 仓库，以仓库为准；分类为个人整理，欢迎 Issue / PR 补充。

## 目录

- [训练框架与训练加速](#训练框架与训练加速)
- [推理引擎与模型服务](#推理引擎与模型服务)
- [AI 编译器 / 算子 / IR](#ai-编译器--算子--ir)
- [搜广推 Infra](#搜广推-infra)
- [图计算 / 向量检索 / 评测 / 网关](#图计算--向量检索--评测--网关)
- [怎么用这份地图](#怎么用这份地图)

## 训练框架与训练加速

### 华为 / 昇腾

| 项目 | 一句话说明 |
| --- | --- |
| [Ascend/pytorch](https://github.com/Ascend/pytorch) | TorchNPU：PyTorch 适配昇腾 NPU 的官方插件（torch_npu） |
| [mindspore-ai/mindspore](https://github.com/mindspore-ai/mindspore) | 华为开源的深度学习训练 / 推理框架，原生支持昇腾 AI 处理器 |
| [Ascend/MindSpeed-LLM](https://github.com/Ascend/MindSpeed-LLM) | 基于昇腾生态的大语言模型分布式训练套件（预训练 + 指令微调） |
| [Ascend/MindSpeed](https://github.com/Ascend/MindSpeed) | 面向昇腾设备的大模型训练加速库 |
| [mindspore-ai/hyper-parallel](https://github.com/mindspore-ai/hyper-parallel) | 昇腾 SuperPoD 亲和训练加速框架 |
| [mindspore-ai/hyper-multicore](https://github.com/mindspore-ai/hyper-multicore) | 基于异构多核调度的昇腾 SuperNode Megakernel 开发框架 |
| [Ascend/TransferQueue](https://github.com/Ascend/TransferQueue) | 面向后训练的异步流式数据管理模块 |

### 阿里系

| 项目 | 一句话说明 |
| --- | --- |
| [modelscope/ms-swift](https://github.com/modelscope/ms-swift) | 魔搭开源的大模型微调 / 后训练框架：SFT、LoRA、RLHF、GRPO、Agentic RL |
| [modelscope/modelscope](https://github.com/modelscope/modelscope) | ModelScope 魔搭：模型即服务（MaaS）模型库与工具链 |
| [modelscope/mcore-bridge](https://github.com/modelscope/mcore-bridge) | 为 Megatron-Core 提供主流大模型定义，降低 Megatron 训练门槛 |
| [alibaba/ROLL](https://github.com/alibaba/ROLL) | 面向大语言模型强化学习的 Scaling 库（RL Infra） |
| [alibaba/EasyRec](https://github.com/alibaba/EasyRec) | 大规模推荐算法框架；新版 [TorchEasyRec](https://github.com/alibaba/TorchEasyRec)（PyTorch） |

## 推理引擎与模型服务

| 项目 | 一句话说明 |
| --- | --- |
| [alibaba/MNN](https://github.com/alibaba/MNN) | 阿里巴巴开源的轻量级端侧推理引擎，支持端侧 LLM 与 Edge AI |
| [Ascend/sglang](https://github.com/Ascend/sglang) | 高性能 LLM / 多模态推理框架 SGLang 的昇腾适配 |
| [Ascend/cann-container-image](https://github.com/Ascend/cann-container-image) | 华为昇腾 CANN 的 Docker 镜像 |

## AI 编译器 / 算子 / IR

| 项目 | 一句话说明 |
| --- | --- |
| [Ascend/triton-ascend](https://github.com/Ascend/triton-ascend) | Triton 的昇腾适配 |
| [mindspore-ai/akg](https://github.com/mindspore-ai/akg) | AKG：自动核生成与算子融合优化器 |
| [mindspore-ai/dvm](https://github.com/mindspore-ai/dvm) | 支持动态 shape 与 eager 执行的实时 kernel 融合编译器 |
| [Ascend/AscendNPU-IR](https://github.com/Ascend/AscendNPU-IR) | 昇腾 NPU 中间表示（IR） |
| [alibaba/BladeDISC](https://github.com/alibaba/BladeDISC) | 面向机器学习负载的端到端动态 shape 编译器（更新较少） |

## 搜广推 Infra

| 项目 | 一句话说明 |
| --- | --- |
| [DeepRec-AI/DeepRec](https://github.com/DeepRec-AI/DeepRec) | 大规模稀疏模型训练 / 预测引擎（基于 TensorFlow，LF AI & Data 孵化） |
| [alibaba/x-deeplearning](https://github.com/alibaba/x-deeplearning) | 面向高维稀疏数据的工业级深度学习框架 |
| [alibaba/EasyRec](https://github.com/alibaba/EasyRec) | 大规模推荐算法框架 |
| [alibaba/TorchEasyRec](https://github.com/alibaba/TorchEasyRec) | EasyRec 的 PyTorch 版本，支持 GPU 加速与混合并行 |

## 图计算 / 向量检索 / 评测 / 网关

| 项目 | 一句话说明 |
| --- | --- |
| [alibaba/GraphScope](https://github.com/alibaba/GraphScope) | 一站式大规模图计算系统 |
| [antgroup/vsag](https://github.com/antgroup/vsag) | 向量索引库，用于相似度检索（蚂蚁集团） |
| [modelscope/evalscope](https://github.com/modelscope/evalscope) | 大模型（LLM / VLM / AIGC）评测与性能基准框架 |
| [higress-group/higress](https://github.com/higress-group/higress) | AI Native API 网关（AI Gateway） |

## 怎么用这份地图

- **找方向**：顺着「训练 → 推理 → 编译 → 通信 → 搜广推」看一遍，知道自己缺哪块。
- **找人**：点进任意仓库 → 右侧 **Contributors** 或 **Insights → Contributors**，可以看到活跃贡献者。
- **跟进动态**：Watch 你关心的仓库，或者关注对应组织：`Ascend`、`mindspore-ai`、`alibaba`、`modelscope`。

> 以上信息整理自公开仓库，如有错漏或想补充的项目，欢迎开 Issue 或 PR。

---

**关于我**：Yara ｜ 10 年高端猎头经验，深耕 AI 人才寻访 ｜ 8 年互联网大厂 HR 经验，擅长帮人选做职业规划

📮 563416618@qq.com ｜ 💻 [@wangshuangshaung-jin](https://github.com/wangshuangshaung-jin)

*最后更新：2026-12-24*
