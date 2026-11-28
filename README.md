<p align="center">
  <img src="assets/banner.svg" alt="Awesome Machine Learning Compression & Pruning Banner" width="100%">
</p>

# Awesome Machine Learning Compression & Pruning ⚡✂️

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Machine-Learning-Compression-Pruning/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Machine-Learning-Compression-Pruning?style=social" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Machine-Learning-Compression-Pruning/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Machine-Learning-Compression-Pruning?style=social" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Machine-Learning-Compression-Pruning/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Machine-Learning-Compression-Pruning" alt="GitHub Issues" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Machine-Learning-Compression-Pruning/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Machine-Learning-Compression-Pruning" alt="License" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

---

## 📖 Overview & SEO Summary 🔍

> **High-Performance Deep Learning Model Optimization, Neural Network Pruning, Low-Bit Quantization, and Edge Deployment Directory** 🚀

Welcome to the definitive, SEO-indexed, curated repository dedicated to **Machine Learning Model Compression**, **Structural & Unstructured Neural Network Pruning**, **Extreme Low-Bit Quantization (FP8, INT4, 2-Bit, 1-Bit BitNet)**, **Knowledge Distillation**, and **Hardware-Aware Edge ML Compilers**. 

Whether you are scaling large language models (LLMs) with vLLM, compressing Vision Transformers (ViTs) for on-device Apple/Android NPUs, reducing inference VRAM footprints via AWQ/GPTQ/GGUF, or deploying TinyML on microcontrollers, this guide bridges cutting-edge **Commercial SaaS / Hosted Platforms** with battle-tested **Open-Source (FOSS) Libraries**. 💡

---

## 📑 Table of Contents 📌

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS & Hosted Commercial Platforms](#-saas--hosted-commercial-platforms)
- [💻 Open-Source Equivalents & Toolkits](#-open-source-equivalents--toolkits)
  - [✂️ Neural Network Pruning, Sparsity & Structural Compression](#️-neural-network-pruning-sparsity--structural-compression)
  - [⚡ Low-Bit Quantization & Mixed-Precision Inference Engines](#-low-bit-quantization--mixed-precision-inference-engines)
  - [🧊 Ultra-Low-Bit (1-Bit, Ternary & Bonsai Models)](#-ultra-low-bit-1-bit-ternary--bonsai-models)
  - [🚀 Hardware-Aware Compilers, Kernels & Edge Optimization Suites](#-hardware-aware-compilers-kernels--edge-optimization-suites)
  - [🎓 Knowledge Distillation, Model Merging & Shrinkage Recipes](#-knowledge-distillation-model-merging--shrinkage-recipes)
- [📈 Star History](#-star-history)
- [🤝 Contributing](#-contributing)
- [💖 Support & Sponsorship](#-support--sponsorship)

---

## 📊 Sector Overview & Market Dynamics 🌐

The **AI Model Compression and Inference Optimization** market is estimated at **$4.2B–$5.4B in 2025/2026** and projected to surge past **$48.8B by 2034–2035 at a ~27.8% CAGR**, propelled by surging enterprise inference costs and ubiquitous on-device edge AI demands. 

The sector exhibits **high concentration at the hardware acceleration layer** dominated by mega-cap silicon vendors (e.g., NVIDIA, Intel, Qualcomm acquiring pioneer startups like Deci AI, OctoAI, CentML, and Neural Magic), while remaining **moderately fragmented across software tooling and quantization algorithms** where active research and open-source communities drive rapid paradigm shifts. 📈

---

## 🏢 SaaS & Hosted Commercial Platforms ☁️

The table below compiles leading hosted model optimization, automated quantization, and sparsity compilation platforms. 

*Sorted in descending order by company valuation / market capitalization.* 📊

| 🏢 Platform / Vendor | 💰 Valuation / Enterprise Scale | 🏷️ Starting Pricing (Tiered / Self-Serve) | 🎁 Free Tier Limit / Free Trial Plan | 🛠️ Core Capabilities & Hardware Focus |
| :--- | :--- | :--- | :--- | :--- |
| **[NVIDIA TensorRT & NIM Cloud](https://build.nvidia.com)** | **$3.5T+ Market Cap** (Public: NVDA; ~$130B+ AI Revenue) | **$1.00 / GPU-hour** (Pay-as-you-go marketplace) or **$4,500 / GPU / year** (NVIDIA AI Enterprise license) | **Free hosted prototyping API** with 1,000 free inference credits on `build.nvidia.com` | High-throughput FP8/INT4/INT8 containerized microservices, Triton server integration, TensorRT engines |
| **[Qualcomm AI Hub](https://aihub.qualcomm.com)** | **$180B+ Market Cap** (Public: QCOM; ~$39B Annual Revenue) | **Free Developer Tier**; Custom enterprise integration licensing | **100% Free Developer Tier** via Qualcomm ID (Run hosted compilation, profiling & test benchmarks on cloud Snapdragon NPU/DSP device farms) | Automated quantization (AdaRound, CLE) & on-device compilation for Snapdragon 8 Gen-series, X Elite PC, & IoT chips |
| **[Intel Tiber Developer Cloud](https://cloud.intel.com)** | **$90B+ Market Cap** (Public: INTC; ~$53B Annual Revenue) | **$10.42 / hour** (Habana Gaudi 2 nodes) / **$13.00 / hour** (Intel Data Center GPU Flex/Max) | **Standard Free Tier** (Free Jupyter notebook environment with limited compute hours on 4th/5th Gen Xeon Scalable CPUs & Arc GPUs) | Neural Network Compression Framework (NNCF), OpenVINO cloud compilation, dynamic 8-bit quantization & structured pruning |
| **[Neural Magic (Red Hat AI)](https://neuralmagic.com)** | **Acquired by IBM / Red Hat** (~$50M raised pre-exit; IBM ~$210B Market Cap) | Included in **Red Hat OpenShift AI** subscriptions starting at **$250 / compute node / month** (or cloud hourly add-on) | **30-day Free Trial** of Red Hat OpenShift AI on AWS/Azure/GCP with full nm-vLLM access | Deep sparse LLM inference (nm-vLLM), 50-70% sparsity execution, GPU-class performance on commodity x86 CPUs |
| **[CentML (NVIDIA)](https://centml.ai)** | **$400M+ Acquisition** by NVIDIA (2025; raised $27M Seed round) | **$0.75 / GPU-hour** on managed cluster optimizer or custom enterprise SLA | **14-day Free Trial** with 50 free GPU compute hours for cluster profiling | Automated compiler optimization, token-throughput maximization, and memory footprint reduction for large-scale GPU clusters |
| **[Deci AI (NVIDIA AutoNAC)](https://deci.ai)** | **$300M Acquisition** by NVIDIA (May 2024; Series B was $200M) | Incorporated into **NVIDIA AI Enterprise** ($1.00/GPU-hr or $4,500/GPU/yr) | **14-day Free Trial** of Deci Studio with 5 free neural architecture optimization runs | Automated Neural Architecture Construction (AutoNAC), hardware-aware structural pruning, latency-constrained compilation |
| **[OctoAI / OctoML (NVIDIA)](https://octo.ai)** | **$250M Acquisition** by NVIDIA (Sept 2024; peak $900M valuation) | **$0.05 per 1,000 compute-seconds** or $0.0015 / 1k input tokens (managed endpoints) | **$10 in free startup compute credits** valid for 30 days upon email registration | Apache TVM-based automated model compilation, dynamic low-bit quantization, and ultra-fast serverless LLM/SDXL endpoints |
| **[Edge Impulse](https://edgeimpulse.com)** | **$120M+ Valuation** (Series B, $54M total raised) | **Enterprise Plan** from **$3,000 / month** (billed annually) for scaled fleet deployment | **Developer Free Plan forever**: 3 private projects, unlimited public projects, 60 min GPU compute time/job, 16GB CPU RAM, FOMO & EON compiler | TinyML and microcontroller edge optimization, EON Compiler RAM/ROM minimization for ARM Cortex-M, ESP32, and Nordic NPUs |
| **[Pruna AI](https://pruna.ai)** | **$25M+ Valuation** (Seed stage, backed by top European & US AI angels) | **$0.005 / image output** or **$1.80 per 1,000 training steps** (pay-as-you-go API) | **$20 in free credits** upon signup, scalable up to **$300+ free trial credits** via the Pruna Build Program | Automated 1-click model compression combining quantization, pruning, kernel caching, and ONNX/TensorRT compilation |

---

## 💻 Open-Source Equivalents & Toolkits 🛠️

Discover top-tier open-source neural network pruning, quantization, low-bit inference, and hardware compiler libraries. 

*Each category is sorted strictly by repository stargazers in descending order.* 🌟

### ✂️ Neural Network Pruning, Sparsity & Structural Compression

Pruning eliminates redundant weights, neurons, channels, or attention heads to dramatically minimize model parameters, latency, and FLOPs.

| 📦 Repository & Project | 🌟 GitHub_Stars_Badge | 📝 Architecture & Description |
| :--- | :--- | :--- |
| **[microsoft/DeepSpeed](https://github.com/microsoft/DeepSpeed)** | [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/DeepSpeed?style=social&color=white)](https://github.com/microsoft/DeepSpeed/stargazers) | Modular deep learning optimization library featuring DeepSpeed Compression: weight/activation quantization, layer reduction, and sparse attention. |
| **[microsoft/nni](https://github.com/microsoft/nni)** | [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/nni?style=social&color=white)](https://github.com/microsoft/nni/stargazers) | Microsoft's AutoML toolkit providing exhaustive pruning algorithms (L1/L2, Taylor FO, Movement, Slimming) and quantization-aware training. |
| **[NVIDIA/TensorRT-Model-Optimizer](https://github.com/NVIDIA/TensorRT-Model-Optimizer)** | [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/TensorRT-Model-Optimizer?style=social&color=white)](https://github.com/NVIDIA/TensorRT-Model-Optimizer/stargazers) | NVIDIA's official ModelOpt library for post-training pruning, 2:4 semi-structured sparsity, and FP8 calibration for TensorRT engines. |
| **[vllm-project/llm-compressor](https://github.com/vllm-project/llm-compressor)** | [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/llm-compressor?style=social&color=white)](https://github.com/vllm-project/llm-compressor/stargazers) | SOTA compression library (built by Neural Magic & vLLM) applying 2:4 sparsity, FP8, INT8, and INT4 directly to Hugging Face LLMs for vLLM inference. |
| **[VainF/Torch-Pruning](https://github.com/VainF/Torch-Pruning)** | [![GitHub_Stars](https://img.shields.io/github/stars/VainF/Torch-Pruning?style=social&color=white)](https://github.com/VainF/Torch-Pruning/stargazers) | Foundational structural pruning library for PyTorch (CVPR 2023 DepGraph) supporting LLMs, Vision Transformers, ConvNets, and Diffusion models. |
| **[pytorch/ao](https://github.com/pytorch/ao)** | [![GitHub_Stars](https://img.shields.io/github/stars/pytorch/ao?style=social&color=white)](https://github.com/pytorch/ao/stargazers) | Official PyTorch Architecture Optimization library for native 2:4 semi-structured sparsity, block sparsity, and low-bit quantization. |
| **[prunaai/pruna](https://github.com/prunaai/pruna)** | [![GitHub_Stars](https://img.shields.io/github/stars/prunaai/pruna?style=social&color=white)](https://github.com/prunaai/pruna/stargazers) | Open-source core Python engine providing a unified `smash` API wrapping structural channel pruning, graph simplifications, and kernel compilation. |
| **[horseee/LLM-Pruner](https://github.com/horseee/LLM-Pruner)** | [![GitHub_Stars](https://img.shields.io/github/stars/horseee/LLM-Pruner?style=social&color=white)](https://github.com/horseee/LLM-Pruner/stargazers) | Task-agnostic structural pruning framework for LLMs (NeurIPS 2023) removing non-critical coupled structures with fast LoRA recovery. |
| **[IST-DASLab/sparsegpt](https://github.com/IST-DASLab/sparsegpt)** | [![GitHub_Stars](https://img.shields.io/github/stars/IST-DASLab/sparsegpt?style=social&color=white)](https://github.com/IST-DASLab/sparsegpt/stargazers) | Landmark one-shot post-training pruning algorithm capable of executing 50%+ unstructured and 2:4 sparsity on 175B parameter models in hours. |
| **[locuslab/wanda](https://github.com/locuslab/wanda)** | [![GitHub_Stars](https://img.shields.io/github/stars/locuslab/wanda?style=social&color=white)](https://github.com/locuslab/wanda/stargazers) | Fast pruning metric evaluating Weights and Activations simultaneously; induces sparsity in LLMs without requiring second-order Hessian calculations. |

---

### ⚡ Low-Bit Quantization & Mixed-Precision Inference Engines

Quantization converts floating-point weights and activations (FP32/FP16/BF16) into low-bit representations (FP8, INT8, INT4, INT2), accelerating arithmetic and slashing memory by up to 80%.

| 📦 Repository & Project | 🌟 GitHub_Stars_Badge | 📝 Architecture & Description |
| :--- | :--- | :--- |
| **[ggerganov/llama.cpp](https://github.com/ggerganov/llama.cpp)** | [![GitHub_Stars](https://img.shields.io/github/stars/ggerganov/llama.cpp?style=social&color=white)](https://github.com/ggerganov/llama.cpp/stargazers) | Gold-standard pure C/C++ inference runtime inventing the GGUF ecosystem with 1.5-bit to 8-bit K-quants and importance-matrix calibration. |
| **[bitsandbytes-foundation/bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes)** | [![GitHub_Stars](https://img.shields.io/github/stars/bitsandbytes-foundation/bitsandbytes?style=social&color=white)](https://github.com/bitsandbytes-foundation/bitsandbytes/stargazers) | Widely adopted library powering 8-bit vector quantization (`LLM.int8()`) and 4-bit `NF4`/`FP4` NormalFloat QLoRA fine-tuning in Hugging Face. |
| **[PanQiWei/AutoGPTQ](https://github.com/PanQiWei/AutoGPTQ)** | [![GitHub_Stars](https://img.shields.io/github/stars/PanQiWei/AutoGPTQ?style=social&color=white)](https://github.com/PanQiWei/AutoGPTQ/stargazers) | User-friendly 4-bit/3-bit post-training quantization package for LLMs leveraging second-order error minimization and fast Triton/CUDA kernels. |
| **[turboderp/exllamav2](https://github.com/turboderp/exllamav2)** | [![GitHub_Stars](https://img.shields.io/github/stars/turboderp/exllamav2?style=social&color=white)](https://github.com/turboderp/exllamav2/stargazers) | High-speed local LLM execution engine featuring EXL2 format (variable quantization bitrate from 2.2-bit to 8-bit per layer). |
| **[mit-han-lab/llm-awq](https://github.com/mit-han-lab/llm-awq)** | [![GitHub_Stars](https://img.shields.io/github/stars/mit-han-lab/llm-awq?style=social&color=white)](https://github.com/mit-han-lab/llm-awq/stargazers) | MLSys 2024 Best Paper award-winning Activation-aware Weight Quantization protecting the top 1% salient weights for lossless 4-bit LLMs. |
| **[huggingface/optimum](https://github.com/huggingface/optimum)** | [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/optimum?style=social&color=white)](https://github.com/huggingface/optimum/stargazers) | Hugging Face's official model acceleration library integrating ONNX Runtime, OpenVINO NNCF, Habana Gaudi, and AWS Neuron quantizers. |
| **[intel/neural-compressor](https://github.com/intel/neural-compressor)** | [![GitHub_Stars](https://img.shields.io/github/stars/intel/neural-compressor?style=social&color=white)](https://github.com/intel/neural-compressor/stargazers) | Intel's flagship open-source compression suite supporting INT8/FP8/MXFP4 quantization, SmoothQuant, and Weight-Only Quantization (WOQ). |
| **[casper-hansen/AutoAWQ](https://github.com/casper-hansen/AutoAWQ)** | [![GitHub_Stars](https://img.shields.io/github/stars/casper-hansen/AutoAWQ?style=social&color=white)](https://github.com/casper-hansen/AutoAWQ/stargazers) | Production-ready AWQ implementation with high-speed fused W4A16 GEMM and GEMV CUDA/Marlin kernels. |
| **[mit-han-lab/smoothquant](https://github.com/mit-han-lab/smoothquant)** | [![GitHub_Stars](https://img.shields.io/github/stars/mit-han-lab/smoothquant?style=social&color=white)](https://github.com/mit-han-lab/smoothquant/stargazers) | Accurate 8-bit weight and 8-bit activation (W8A8) quantization migrating activation outlier difficulty into weights via per-channel scaling. |
| **[Vahe1994/AQLM](https://github.com/Vahe1994/AQLM)** | [![GitHub_Stars](https://img.shields.io/github/stars/Vahe1994/AQLM?style=social&color=white)](https://github.com/Vahe1994/AQLM/stargazers) | Additive Quantization for Large Language Models achieving state-of-the-art accuracy at extreme 2-bit compression via multi-codebook vector quantization. |
| **[ModelCloud/GPTQModel](https://github.com/ModelCloud/GPTQModel)** | [![GitHub_Stars](https://img.shields.io/github/stars/ModelCloud/GPTQModel?style=social&color=white)](https://github.com/ModelCloud/GPTQModel/stargazers) | Modern post-training quantization toolkit supporting GPTQ, Marlin, dynamic activation quantization, and cross-platform hardware backends. |
| **[openvinotoolkit/nncf](https://github.com/openvinotoolkit/nncf)** | [![GitHub_Stars](https://img.shields.io/github/stars/openvinotoolkit/nncf?style=social&color=white)](https://github.com/openvinotoolkit/nncf/stargazers) | Neural Network Compression Framework providing PyTorch/ONNX/OpenVINO post-training 8-bit quantization, 4-bit weight compression, and filter pruning. |
| **[mobiusml/hqq](https://github.com/mobiusml/hqq)** | [![GitHub_Stars](https://img.shields.io/github/stars/mobiusml/hqq?style=social&color=white)](https://github.com/mobiusml/hqq/stargazers) | Half-Quadratic Quantization: exceptionally fast, zero-calibration quantization supporting 4-bit, 3-bit, 2-bit, and 1-bit weights in seconds. |
| **[Cornell-RelaxML/quip-sharp](https://github.com/Cornell-RelaxML/quip-sharp)** | [![GitHub_Stars](https://img.shields.io/github/stars/Cornell-RelaxML/quip-sharp?style=social&color=white)](https://github.com/Cornell-RelaxML/quip-sharp/stargazers) | 2-bit inference engine exploiting randomized Hadamard transformations and 8D $E_8$ lattice codebooks for high-fidelity 2-bit LLMs. |

---

### 🧊 Ultra-Low-Bit (1-Bit, Ternary & Bonsai Models)

1-Bit and ternary parameterization compress weights to $\{-1, 0, +1\}$, replacing expensive floating-point matrix multiplications with ultra-efficient integer additions and bitwise logic.

| 📦 Repository & Project | 🌟 GitHub_Stars_Badge | 📝 Architecture & Description |
| :--- | :--- | :--- |
| **[microsoft/BitNet](https://github.com/microsoft/BitNet)** | [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/BitNet?style=social&color=white)](https://github.com/microsoft/BitNet/stargazers) | Official inference framework (`bitnet.cpp`) for 1-bit LLMs (`BitNet b1.58`), achieving dramatic CPU speedups and energy reductions. |
| **[PrismML-Eng/Bonsai-demo](https://github.com/PrismML-Eng/Bonsai-demo)** | [![GitHub_Stars](https://img.shields.io/github/stars/PrismML-Eng/Bonsai-demo?style=social&color=white)](https://github.com/PrismML-Eng/Bonsai-demo/stargazers) | Ultra-compact, sub-billion parameter Bonsai language model demonstration engineered for micro-footprint edge edge deployment. |
| **[xuyuzhuang11/OneBit](https://github.com/xuyuzhuang11/OneBit)** | [![GitHub_Stars](https://img.shields.io/github/stars/xuyuzhuang11/OneBit?style=social&color=white)](https://github.com/xuyuzhuang11/OneBit/stargazers) | Pioneering 1-bit weight framework decomposing high-precision linear layers into sign matrices and FP16 value vectors for extreme compression. |

---

### 🚀 Hardware-Aware Compilers, Kernels & Edge Optimization Suites

Deep learning compilers lower high-level graphs into hardware-specific machine code, performing operator fusion, layout transformation, and memory buffer re-use.

| 📦 Repository & Project | 🌟 GitHub_Stars_Badge | 📝 Architecture & Description |
| :--- | :--- | :--- |
| **[vllm-project/vllm](https://github.com/vllm-project/vllm)** | [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers) | Industry-standard high-throughput LLM serving engine featuring PagedAttention, FP8 KV cache, AWQ, GPTQ, and compressed execution kernels. |
| **[NVIDIA/TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)** | [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/TensorRT-LLM?style=social&color=white)](https://github.com/NVIDIA/TensorRT-LLM/stargazers) | NVIDIA's open-source library for compiled GPU inference, delivering state-of-the-art FP8, INT4 AWQ, SmoothQuant, and in-flight batching. |
| **[apache/tvm](https://github.com/apache/tvm)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/tvm?style=social&color=white)](https://github.com/apache/tvm/stargazers) | Open machine learning compiler framework compiling and optimizing models across CPUs, GPUs, DSPs, and specialized accelerators. |
| **[openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)** | [![GitHub_Stars](https://img.shields.io/github/stars/openvinotoolkit/openvino)](https://github.com/openvinotoolkit/openvino/stargazers) | Intel's open-source toolkit optimizing and deploying deep learning models across Intel CPUs, integrated/discrete GPUs, and NPUs. |
| **[linkedin/Liger-Kernel](https://github.com/linkedin/Liger-Kernel)** | [![GitHub_Stars](https://img.shields.io/github/stars/linkedin/Liger-Kernel?style=social&color=white)](https://github.com/linkedin/Liger-Kernel/stargazers) | Collection of Triton kernels designed for LLM training and compression, reducing GPU memory by 20% and boosting throughput by 20%. |
| **[pytorch/executorch](https://github.com/pytorch/executorch)** | [![GitHub_Stars](https://img.shields.io/github/stars/pytorch/executorch?style=social&color=white)](https://github.com/pytorch/executorch/stargazers) | PyTorch's native on-device runtime enabling edge AI deployment with KleidiAI, XNNPACK, and quantized delegate backends. |
| **[quic/aimet](https://github.com/quic/aimet)** | [![GitHub_Stars](https://img.shields.io/github/stars/quic/aimet?style=social&color=white)](https://github.com/quic/aimet/stargazers) | Qualcomm Innovation Center's AI Model Efficiency Toolkit providing advanced quantization (AdaRound, Cross-Layer Equalization) and SVD pruning. |
| **[mit-han-lab/tinyml](https://github.com/mit-han-lab/tinyml)** | [![GitHub_Stars](https://img.shields.io/github/stars/mit-han-lab/tinyml?style=social&color=white)](https://github.com/mit-han-lab/tinyml/stargazers) | TinyML and MCUNet research repository enabling deep learning model compression and execution on tiny microcontrollers with 256KB SRAM. |

---

### 🎓 Knowledge Distillation, Model Merging & Shrinkage Recipes

Distillation transfers knowledge from large teacher networks to small student networks, while model merging combines multiple specialized checkpoints without additional training.

| 📦 Repository & Project | 🌟 GitHub_Stars_Badge | 📝 Architecture & Description |
| :--- | :--- | :--- |
| **[arcee-ai/mergekit](https://github.com/arcee-ai/mergekit)** | [![GitHub_Stars](https://img.shields.io/github/stars/arcee-ai/mergekit?style=social&color=white)](https://github.com/arcee-ai/mergekit/stargazers) | Leading toolkit for merging pre-trained LLMs via SLERP, DARE, TIES, and passthrough Frankensharing without requiring GPU gradient compute. |
| **[airaria/TextBrewer](https://github.com/airaria/TextBrewer)** | [![GitHub_Stars](https://img.shields.io/github/stars/airaria/TextBrewer?style=social&color=white)](https://github.com/airaria/TextBrewer/stargazers) | Flexible PyTorch knowledge distillation toolkit designed for compressing Transformer and NLP architectures with diverse distillation losses. |
| **[arcee-ai/DistillKit](https://github.com/arcee-ai/DistillKit)** | [![GitHub_Stars](https://img.shields.io/github/stars/arcee-ai/DistillKit?style=social&color=white)](https://github.com/arcee-ai/DistillKit/stargazers) | Open-source toolkit for distilling large foundation models into compact student models using logit and intermediate hidden-state matching. |
| **[princeton-nlp/LLM-Shearing](https://github.com/princeton-nlp/LLM-Shearing)** | [![GitHub_Stars](https://img.shields.io/github/stars/princeton-nlp/LLM-Shearing?style=social&color=white)](https://github.com/princeton-nlp/LLM-Shearing/stargazers) | Structured LLM pruning and dynamic data-scheduled continual pre-training technique shearing 7B models down to 1.3B/3B dense variants. |
| **[NVlabs/Minitron](https://github.com/NVlabs/Minitron)** | [![GitHub_Stars](https://img.shields.io/github/stars/NVlabs/Minitron?style=social&color=white)](https://github.com/NVlabs/Minitron/stargazers) | NVIDIA's structured weight and embedding pruning recipes distilling Llama 3.1 8B into accurate 4B and 2B compact variants. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Machine-Learning-Compression-Pruning&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Machine-Learning-Compression-Pruning&type=date&legend=top-left)

---

## 🤝 Contributing 💡

Contributions, suggestions, and corrections are warmly welcomed! 

1. **Fork** the repository 🍴
2. **Create a branch** for your feature or tool (`git checkout -b feature/cool-compression-tool`)
3. **Add the project** under the appropriate category with an informative description and stargazers badge
4. **Submit a Pull Request** 🚀

Please ensure your contribution aligns with the high-quality, practical standard of the list!

---

## 💖 Support & Sponsorship ☕

If this curated repository saved you GPU compute costs, accelerated your inference deployments, or assisted your research, please consider supporting the project:

- 🌟 **Star this repository** on GitHub to help others discover it!
- 🍴 **Fork and share** with colleagues and ML engineering teams.
- ☕ **Buy me a coffee / Sponsor the project**: Support continuous curation and maintenance via the **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**!

Thank you to all contributors, researchers, and developers pushing the frontier of efficient, accessible AI! 🙏✨
