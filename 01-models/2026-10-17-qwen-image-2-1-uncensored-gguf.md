# Qwen-Image-2.1-Uncensored-GGUF：社区魔改本地生图版，下载破 200 万

- **收藏日期**：2026-10-17
- **来源**：高老三聊AI（微信公众号）
- **分类**：01-models（模型发布）
- **原文**：https://mp.weixin.qq.com/s/8F1OJ4eu5WK3i8csJrJm4g
- **模型地址**：https://huggingface.co/abenzerps/Qwen-Image-2.1-Uncensored-Quantized

## 概述

社区基于阿里 Qwen-Image-2.1 改出 **Qwen-Image-2.1-Uncensored-GGUF**，在 Hugging Face 上下载量超过 200 万次，约 3.8K Likes。

## 关键内容

- **非官方**：社区衍生版本（发布者 abenzerps），不是 Qwen 官方模型，别和阿里官方的 Qwen-Image-2.1 混淆。
- **Uncensored**：减少了生成限制，主打概念设计、角色设计等本地创作的自由度。
- **GGUF 量化**：降低模型加载和显存压力，更适合消费级显卡或统一内存设备（如 Mac）本地运行。
- **支持 ComfyUI**：具体显存占用和速度取决于所选量化档位、分辨率和工作流。
- **社区生态**：围绕 Qwen-Image-2.1 已经出现更小的量化、ComfyUI 部署优化、去限制改版等。官方放出底座，社区继续往上魔改；下载量说明本地生图需求很大。

## 备注

- 去审查的社区模型：输出没有安全过滤，使用者需自行遵守法律与平台规定；许可证以 Hugging Face 页面及 Qwen-Image 原始许可为准。
- 来自第三方仓库的权重，下载前留意文件格式（优先 GGUF/safetensors，避免来路不明的 pickle 文件）。
- 下载量、Likes 数据为原文转述，未核实。
- 部署实测（GGUF/ComfyUI、MLX、Turbo 蒸馏版，16GB Mac 内存与速度数据）见 [Qwen-Image-2.1 本地部署实测](../02-tools/2026-10-19-qwen-image-2-1-local-deploy-16gb-mac.md)。

## 补充：编程论点拆解 + 仓库现状（2026-12-05）

> 来源：微信公众号「编程论点」（夜若幽魂），2026-10-25，《30 天被下载 220 万次：Qwen-Image-2.1 无审查量化包，凭什么成了 ComfyUI 玩家标配》，https://mp.weixin.qq.com/s/tbSZ-U_dSr6W7wv5h0ta5g
> 原文写于 10 月下旬，**仓库在那之后已改名换内容**，下面先写现状，再写原文里仍然有用的部分。

### ⚠️ 仓库现状（2026-12-05 查 Hugging Face API）
- `abenzerps/Qwen-Image-2.1-Uncensored-Quantized` 现在**重定向到 `abenzerps/Qwen-Image-2.1-Turbo-Quantized`**，最后更新 2026-11-15。
- main 分支已换成 **Qwen-Image-2.1-Turbo** 的量化（8 步去噪、CFG=1，模型卡称 GPU 预热后 1024² 约 10–20 秒）：GGUF Q4_0 / Q4_K_M 4.42 / Q5_K_M / Q6_K / Q8_0，FP8 7.13、INT8 ConvRot 7.26、NVFP4 4.20 GB，MLX 4/6/8-bit。原文说的 40 步 UC 系列、BF16 GGUF、uncensored LoRA 在 main 上已经没有了；`base` 分支还在。
- 模型卡现在的说法是：**上游 Qwen-Image-2.1-Turbo 本身就不带安全检查器 / 内容过滤器**，不用特殊设置。
- 当前 30 天下载约 36 万、赞约 5.6K（原文时点是 30 天 223.6 万、5008 赞，本笔记最早记的「200 万+、3.8K」也是那个时期）。
- 许可证仍是 **Qwen Research License**：研究评估可以，不受限的商用不行。

### 原文仍有用的部分
- **基座**：Qwen-Image-2.1（2026-09-20），视觉部分 7B、32 层 Single-Stream DiT（上一代约 20B 双流、BF16 约 40.9GB，这代 BF16 约 14.2GB）；Qwen3-VL 8B 做文本/参考图编码；64 通道、16 倍压缩 VAE，原生 RGBA。能力：文生图与编辑合一、透明贴纸直出、最多 10 张参考图、圈选/涂抹/mask 三种局部编辑。
- **官方 Qwen-Image-Bench 总分 60.28，排第 7**：前六是 GPT Image 2.5 Sunburst、GPT Image 2、Grok Image 2.0、Qwen Image 3 Pro、Muse Image、MAI Image 2.5 Pro；身后有 Nano Banana 2.0、Seedream 5 Pro、32B 的 FLUX 2 Max（55.33）。**是 Qwen 自家榜单，无第三方复测。**
- **「无审查」的含义**：权重是原始上游基座，没被重新训练；所谓无审查是分发版不带安全过滤（当时另附一个 uncensored LoRA）。
- **怎么选格式**：通用选 GGUF Q4_K_M；RTX 50 系选 NVFP4、40 系起可用 FP8、老卡 INT8 ConvRot 兼容面更宽；Mac 选 MLX。
- **显存账**：扩散模型进显存，文本编码器（BF16 17.53GB / int8 9.35GB）卸到内存，8GB 卡（如 3070）可跑 Q4_K_M，吃紧加 `--lowvram`。与 [本地部署实测](../02-tools/2026-10-19-qwen-image-2-1-local-deploy-16gb-mac.md) 的建议一致。
- **ComfyUI 两个坑**：ComfyUI-GGUF 要用 **leejet 的 fork**（city96 老版会报 `Unknown model architecture!`）；GGUF 用 `Unet Loader (GGUF)`，CLIPLoader 选 qwen3vl_8b 后 type 设 `qwen_image`。官方模板 `image_qwen_image_2_1_t2i.json` / `image_qwen_image_2_1_image_edit.json` 换掉加载节点即可。**注意**：现在 main 上是 Turbo 版，步数应按 8 步、CFG 1 调，别照原文的 40 步。
- **冷水**：各量化档位掉多少画质没有独立数据，要自己对照跑样张；NVFP4/FP8 的速度优势要新架构 GPU。
