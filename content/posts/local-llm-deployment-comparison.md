---
title: "想在本地跑大模型？Ollama、llama.cpp、vLLM 到底怎么选"
date: 2026-07-05
tags: ["LLM", "Ollama", "llama.cpp", "vLLM", "本地部署", "大模型"]
author: "刘远"
description: "一篇关于 Ollama、llama.cpp、vLLM 三个本地大模型部署方案的对比指南，帮你快速选型。"
---

> 一个周末下午，你决定在本地搭一个 AI 助手。打开搜索引擎，输入"本地部署大模型"，出来的结果让你懵了：Ollama、llama.cpp、vLLM……三个名字，到底该装哪个？更糟的是，装错一个可能浪费半天时间——我就是这么过来的。这篇文章，就是为了让你不用再走我的弯路。

---

## 先说结论：它们不是竞争对手，是三个段位的选手

如果你只有 30 秒，记住这个就够了：

- **Ollama** = 家用轿车，拧钥匙就走，但别指望它拉货
- **llama.cpp** = 越野车，什么路都能跑，尤其擅长 CPU 这种"烂路"
- **vLLM** = 重型卡车，拉得最多跑得最快，但需要"高速公路"（GPU）和驾照（配置门槛）

下面我们一个一个拆开看。

---

## 一、Ollama：五分钟上手的瑞士军刀

### 它到底做了什么？

Ollama 本质上是一个**包装器**——它在底层集成了 llama.cpp 的推理引擎，但在外面包了一层 Docker 风格的用户体验。你用 `ollama pull` 拉模型、`ollama run` 启动对话，就像在用 `docker pull` 和 `docker run` 一样自然。

它的架构很简单：Go 写的 Server 守护进程（监听 11434 端口）+ CLI 客户端。请求进来，Server 把模型交给 llama.cpp 引擎推理，返回结果。同时它内置了 OpenAI 兼容的 REST API，这意味着你可以直接用几乎所有主流 AI 框架的 SDK 来调它。

**为什么重要**：Ollama 解决了大模型部署最大的痛点——**认知门槛**。一个没碰过 AI 的开发者，从下载 Ollama 到跑起第一个模型，只要两条命令：

```bash
# macOS / Linux 一键安装
curl -fsSL https://ollama.com/install.sh | sh

# 启动模型（自动下载）
ollama run qwen3:8b
```

Windows 用户直接下载 exe 安装包，双击即可。

### 优点：快到你怀疑人生

| 方面 | 表现 |
|------|------|
| 安装 | 分钟级，GUI 安装或一行命令 |
| 模型库 | 内置 curated 模型市场，5200 万次月下载 |
| 模型切换 | 热切换，`ollama run` 换模型秒启动 |
| 内存占用 | GGUF 量化格式，7B 模型 q4 只需约 4GB |

### 致命短板：人多就崩

Towards AI 在 2026 年做了一次实战测试（[原文链接](https://pub.towardsai.net/i-tested-ollama-vs-vllm-vs-llama-cpp-the-easiest-one-collapses-at-5-concurrent-users-d4f8e0e84886)），结果触目惊心：

> 单用户下 Ollama 响应只要 3 秒。5 个用户同时请求，响应时间飙升到 1 分钟以上，大量请求直接超时。

原因很简单：Ollama 的**连续批处理**（continuous batching）能力有限，底层虽然依赖 llama.cpp，但调度策略偏向低延迟而非高吞吐。一人一用很爽，多人抢着用就崩。

### 适合谁？

- 个人开发者本地调试验证
- 单用户或少并发（< 5）的推理需求
- 教学演示、快速原型
- 需要频繁切换不同模型对比效果

---

## 二、llama.cpp：低调的幕后大佬

### 它跟 Ollama 什么关系？

很多人不知道：**Ollama 的推理引擎就是 llama.cpp**。llama.cpp 是"发动机"，Ollama 是"整车"。你把引擎直接拿出来用，能做的事情反而更多——只是需要自己动手拼装。

llama.cpp 是一个 **纯 C/C++ 编写的高性能推理引擎**，核心信条是"让大模型在消费级硬件上跑起来"。它不依赖 Python、PyTorch、CUDA Toolkit 等任何外部运行时，编译出来就是一个几十 MB 的二进制文件。

### 为什么说它在 CPU 上是无敌的？

这里有一个硬核的数据点：在 Intel Core i7-13700H（笔记本 CPU）上跑 Qwen2.5-7B，llama.cpp 能跑到 **约 45 tokens/s**——这意味着对话的响应速度比你打字快。换成 24B 的大模型也有约 15 tokens/s，勉强可用。

**为什么重要**：不是每个人都有 GPU。大量的开发者、学生、小微企业只有一台普通笔记本或台式机。llama.cpp 让这些硬件也能跑大模型，而且不只是一个玩具——45 tokens/s 已经可以顺畅对话了。

### 量化选项多到离谱

llama.cpp 生态中最值得讲的是 GGUF 格式和它背后的量化体系。简单理解：GGUF 是把模型权重、分词器、架构配置打包成一个文件，然后你可以用不同的量化级别压缩它。

量化级别超过 30 种，从保守的 q8_0（几乎无损）到激进的 IQ1_S（极限压缩）。7B 模型从 14GB 压到 2GB 以内，质量损失可控。Hugging Face 上 60% 以上的量化模型都用 GGUF 格式发布，生态最庞大。

```bash
# 源码编译（开启 CUDA 加速）
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release

# 启动 OpenAI 兼容的 HTTP 服务
./build/bin/llama-server -m model.gguf --port 8080
```

### 缺点：你得会拧螺丝

纯 C/C++ 既是 llama.cpp 的优势，也是它的"负担"：没有内置模型库、没有一键安装包（需要自己编译）、文档散落在 GitHub Issues 和 Wiki 里。对新手来说，学习曲线比 Ollama 陡不少。

### 适合谁？

- 只有 CPU 或低端 GPU 的开发者
- 嵌入式设备、边缘计算场景
- 需要极致轻量、零外部依赖的环境
- 研究模型量化、自定义压缩策略

---

## 三、vLLM：生产环境的工业级引擎

### PagedAttention 到底解决了什么？

如果你只记住 vLLM 的一个东西，那一定是 **PagedAttention（分页注意力）**。

大模型推理时，KV Cache（键值缓存）占用了大量显存。传统方式要求连续分配一段内存给每个请求——就像早期的 malloc 一样，碎片严重，实际利用率只有 20%-40%。vLLM 把操作系统那套"虚拟内存分页"搬了过来：把 KV Cache 切成固定大小的块，不要求连续存储。

**效果**：显存利用率从 20%-40% 提升到接近 **100%**（浪费低于 4%）。

这还不够。vLLM 还搞了**连续批处理**（Continuous Batching）：推理过程中动态增删请求，不等整个 batch 跑完。传统方式一个 batch 里有一个慢请求，其余 GPU 资源都得干等着；连续批处理让慢请求自己排队，快速请求先走。

### 为什么在生产环境碾压其他方案？

直接上数据：

- 相比 HuggingFace Transformers：吞吐量提升最高 **24 倍**
- 相比 Ollama：同等硬件下吞吐量 **3.2 倍**（Robert McDermott 实测）
- LMSYS（Chatbot Arena）迁移到 vLLM 后：GPU 数量减半，同时服务 2-3 倍请求

还有原生支持**张量并行**（Tensor Parallelism，一张模型跨多 GPU）和**流水线并行**（Pipeline Parallelism，按层拆分到不同 GPU），可以通过 Ray 扩展到多节点集群。

### 代价：很高的进入门槛

```bash
# 你需要这些前置条件
# 1. Linux（官方不支持 Windows）
# 2. NVIDIA GPU（Compute Capability >= 7.0，即 V100/T4/RTX 20xx+）
# 3. CUDA 11.8 或 12.1
# 4. Python 虚拟环境

# 部署命令
pip install vllm
vllm serve Qwen/Qwen3-14B --port 8000 --tensor-parallel-size 2
```

Windows 用户需要 WSL2，CPU 用户直接劝退——vLLM 不支持纯 CPU 推理。而且它用的是 HuggingFace 原生格式（safetensors），不兼容 GGUF，模型加载需要更多显存。

### 适合谁？

- 高并发生产环境的 LLM 推理服务
- 需要同时服务几十到上千用户
- 多 GPU / 多节点集群部署
- 企业级应用（合规要求数据不出本地但需高吞吐）

---

## 一张表看清所有差异

| 维度 | Ollama | llama.cpp | vLLM |
|------|--------|-----------|------|
| **一句话定位** | 个人/学习的"开箱即用"方案 | 消费级硬件的"极致压榨"引擎 | 生产环境的"高并发"引擎 |
| **安装难度** | 🟢 一键安装，5 分钟 | 🟡 需编译，约 30 分钟 | 🔴 复杂环境配置，30-60 分钟 |
| **CPU 支持** | ✅ 自动回退 | ✅ **最佳，45 tok/s (7B)** | ❌ 不支持 |
| **GPU 支持** | CUDA/Metal/ROCm | CUDA/Metal/ROCm/Vulkan/SYCL | CUDA 主力，ROCm 有限 |
| **多 GPU 并行** | 有限 | 有限 | ✅ 张量并行 + 流水线并行 |
| **并发吞吐** | 🟡 5 并发即崩溃 | 🟡 中等 | 🟢 **线性扩展** |
| **首 token 延迟** | 🟢 低 | 🟢 极低 | 🟡 中等 |
| **模型格式** | GGUF | GGUF | HF safetensors |
| **量化选项** | 🟢 多种 GGUF 量化 | 🟢 **30+ 级别，最丰富** | 🟡 AWQ/GPTQ/FP8 |
| **跨平台** | Win/Mac/Linux | **最广（含嵌入式）** | 主力 Linux |
| **API 兼容** | OpenAI 兼容 | OpenAI 兼容 | OpenAI 兼容 |
| **社区规模** | 5200 万月下载 | 10万+ GitHub Stars | 2万+ GitHub Stars |

---

## 三句话选型指南

```
你现在的情况是？
    │
    ├── "我就想自己玩一玩，快速体验" ──→ Ollama（拧钥匙就走）
    │
    ├── "我没有 GPU，只有一台普通电脑" ──→ llama.cpp（CPU 最强）
    │
    ├── "我要搭一个服务，给团队/用户用" ──→ vLLM（高并发首选）
    │
    ├── "我是嵌入式/物联网方向的" ──→ llama.cpp（纯 C++，零依赖）
    │
    ├── "研究量化、追求极限压缩" ──→ llama.cpp（30+ 量化级别）
    │
    └── "开发用 Ollama，上线用 vLLM" ──→ 组合拳，最佳实践 ✨
```

而且三者不是互斥的。实际工程中常见组合：

- **开发 + 生产**：本地用 Ollama 快速实验模型 → 选好最优模型后用 vLLM 部署上线
- **CPU + GPU 混合**：llama.cpp 跑 CPU 上的批量离线推理 → vLLM 跑 GPU 上的在线服务
- **边缘 + 云端**：边缘设备跑 llama.cpp（GGUF q4 量化，4GB 内存跑 7B）→ 云端跑 vLLM 处理重任务

---

## 写在最后

回到最开始的问题："想在本地跑大模型，到底用哪个？"

如果这是你第一次接触本地 LLM——**装 Ollama**。五分钟之内你就能和模型对话，这是任何教程都替代不了的"正反馈"。跑起来之后，如果你发现需要服务多人、或者想在 CPU 上榨取更多性能、再回头来看这篇文章，到那时 llama.cpp 和 vLLM 的区别你会秒懂。

技术选型没有银弹，只有最适合你当前场景的那一把。希望这篇文章帮你省下了踩坑的时间。

---

> **本文基于 2026 年 7 月实测数据和社区公开基准撰写。** 参考来源包括 Ollama 官方文档、llama.cpp GitHub 讨论区、vLLM PagedAttention 论文、Towards AI 并发测试、CEUR 学术基准测试等。具体引用见调研报告。
