# AMD GPU 模型部署配方（中文说明）

> English version: [README.md](README.md)

本仓库记录在 AMD Instinct GPU（MI325x8 / MI350x8 节点）上使用 vLLM 与 SGLang 部署和调优大语言模型的实践过程，包含各阶段的 Kubernetes YAML 部署清单、基准测试数据（CSV）、分析 Notebook 以及结论笔记。

## 关键分析 Notebook（ipynb）

| Notebook | 简介 |
|---|---|
| [`DeepSeek-R1-MXFP4/analysis.ipynb`](DeepSeek-R1-MXFP4/analysis.ipynb) | DeepSeek-R1-MXFP4 首轮分析：vLLM dev 镜像（dsfp4_1120）与 vllm-openai-rocm:v0.15.1 在同一 MI350x8 节点上的对比 |
| [`DeepSeek-R1-MXFP4/analysis-20260318.ipynb`](DeepSeek-R1-MXFP4/analysis-20260318.ipynb) | SGLang 与 vLLM 共 6 种服务端配置（TP4/TP8、MTP 等）在 MI350x8 上的评测，使用 sglang.bench_serving 压测 |
| [`DeepSeek-R1-MXFP4/analysis-20260421.ipynb`](DeepSeek-R1-MXFP4/analysis-20260421.ipynb) | 不同固件版本（FW 1.25.16.3 / 1.25.17.7）环境下 SGLang 镜像的性能对比 |
| [`Qwen3-235B-A22B-Instruct-2507-FP8/analysis.ipynb`](Qwen3-235B-A22B-Instruct-2507-FP8/analysis.ipynb) | Qwen3-235B FP8：两个 vLLM 版本（0.11.1 vs 0.15.1）在同一 MI325x8 节点、各占 4 GPU 的对比 |
| [`Qwen3-235B-A22B-Instruct-2507-FP8/analysis_20260218.ipynb`](Qwen3-235B-A22B-Instruct-2507-FP8/analysis_20260218.ipynb) | 单卡 Llama 实例与 4-GPU Qwen 实例共节点的 GPU 分配/显存占用实验分析 |
| [`Llama/analysis_2026-0225-2.ipynb`](Llama/analysis_2026-0225-2.ipynb) | MI325x8 单节点上 8 个单卡 vLLM Llama 实例（无 NUMA 对齐）的基准分析，每个配置 20 个样本 |
| [`Llama/analysis_2026-0225-3.ipynb`](Llama/analysis_2026-0225-3.ipynb) | 同上场景的扩展实验：40 个样本、并发 1–40，输入输出长度变化 |
| [`Numa/analysis_20260226.ipynb`](Numa/analysis_20260226.ipynb) | NUMA 系列之一：4-GPU Pod（DP1×TP4）无显式 NUMA 亲和时 CPU/内存/GPU 分配问题分析 |
| [`Numa/analysis_20260227.ipynb`](Numa/analysis_20260227.ipynb) | NUMA 系列之二：识别 vLLM 实例产生的 5 类流量，发现 EngineCore 进程的 NUMA 对齐影响大于 Worker_TP |
| [`Numa/analysis-20260301.ipynb`](Numa/analysis-20260301.ipynb) | NUMA 系列之三：延续上一轮分析，量化跨 NUMA GPU 分配对 TP 通信的影响 |
| [`Numa/analysis-20260304.ipynb`](Numa/analysis-20260304.ipynb) | NCCL_IGNORE_CPU_AFFINITY 研究：Worker_TP 进程衍生的 NCCL/RCCL 通信线程与 CPU 亲和性的关系 |

## 仓库结构

| 目录 | 内容 |
|---|---|
| `DeepSeek-R1-MXFP4/` | [amd/DeepSeek-R1-MXFP4](https://huggingface.co/amd/DeepSeek-R1-MXFP4) 在 MI350x8 上的部署与调优：vLLM（dev/latest 镜像）与 SGLang（TP4/TP8、MTP、EP/DP、NUMA 绑定等多种配置）、逐步迭代的问题排查记录、基准数据与分析图表（QPS / TTFT / ITL） |
| `Qwen3-235B-A22B-Instruct-2507-FP8/` | Qwen3-235B FP8 在 MI325x8 上的部署：vllm-0.11.1 与 vllm-0.15.1 镜像对比、单卡×8 实验、GPU 连续（0–3 / 4–7）与碎片化（0246 / 1357）分配方式对比 |
| `Llama/` | Llama-3.1-70B-Instruct 在 MI325 上的部署与基准测试 |
| `Numa/` | NUMA 拓扑对性能影响的研究：跨 NUMA GPU 分配、NUMA 感知部署（DP1×TP4、DP2×TP4）、流量倾斜（skew）实验、TP 通信瓶颈的微基准脚本（`cross_numa.py`、`TP_example.py`）与分析图 |
| `vllm-benchmarker/` | 自动化压测工具：以 CPU Pod 形式运行在 DOKS 集群中，读取测试用例 CSV，压测多个 vLLM 服务，结果写入 MongoDB 供后续分析（详见 [`README-benchmarker.md`](README-benchmarker.md)） |

## 主要工作流程

1. **部署**：通过 `kubectl apply -f *.yaml` 在 DOKS（DigitalOcean Kubernetes）上创建 GPU Pod 与 Service；每个日期子目录（如 `20260215/`、`20260318/`）对应一轮实验迭代。
2. **压测**：使用 `vllm-benchmarker` 对服务端点发起基准测试，结果存入 MongoDB 并下载为 CSV。
3. **分析**：用 Jupyter Notebook（`analysis*.ipynb`）分析 QPS、TTFT、ITL、吞吐量（tokens/s）等指标，结论记录在各目录的 `notes.txt` / `README.md` 中。

## 许可证

见 [LICENSE](LICENSE)。
