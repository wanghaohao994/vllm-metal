# vLLM Metal Plugin (MoE & Mamba Support Edition)

> **🚀 Custom Build:** This is a modified version of vllm-metal optimized for **Apple Silicon (M3/M3 Ultra)**.

## 🌟 Key Features (Custom Enhancements)

This fork introduces critical fixes and features to support modern Hybrid/MoE models on macOS:

* ✅ **MoE Model Support**: Fixed critical crashes for Mixture-of-Experts models (e.g., **Qwen-MoE**, DeepSeek-MoE).
* ✅ **Mamba Cache Implemented**: Added full support for Hybrid architectures (Attention + Mamba) by implementing `MambaCache` logic in the Metal runner.
* ✅ **Auto-Patching Mechanism**: The installation script (`install.sh`) automatically applies necessary patches to upstream `vllm` dependencies, ensuring a "clone-and-run" experience without manual file editing.
* ✅ **M3 Optimization**: Tuned for performance on M3 series chips.

## 🚀 Quick Start

To install this custom version on your Mac (no manual patching required):

```bash
# 1. Clone this repository
git clone [https://github.com/wanghaohao994/vllm-metal.git](https://github.com/wanghaohao994/vllm-metal.git)
cd vllm-metal

# 2. Run the installer (Auto-patches included)
# This will set up the environment and apply WSD patches automatically.
./install.sh

# 3. Activate environment
source ~/.venv-vllm-metal/bin/activate
(Below is the original documentation)vLLM Metal PluginHigh-performance LLM inference on Apple Silicon using MLX and vLLMvLLM Metal is a plugin that enables vLLM to run on Apple Silicon Macs using MLX as the primary compute backend. It unifies MLX and PyTorch under a single lowering path.FeaturesMLX-accelerated inference: faster than PyTorch MPS on Apple SiliconUnified memory: True zero-copy operations leveraging Apple Silicon's unified memory architecturevLLM compatibility: Full integration with vLLM's engine, scheduler, and OpenAI-compatible APIPaged attention: Efficient KV cache management for long sequencesGQA support: Grouped-Query Attention for efficient inferenceRequirementsmacOS on Apple SiliconInstallation (Original)If you want to install the standard version (without MoE support), use:Bashcurl -fsSL [https://raw.githubusercontent.com/vllm-project/vllm-metal/main/install.sh](https://raw.githubusercontent.com/vllm-project/vllm-metal/main/install.sh) | bash
Architecture┌─────────────────────────────────────────────────────────────┐
│                          vLLM Core                          │
│          Engine, Scheduler, API Server, Tokenizers          │
└─────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                   vllm_metal Plugin Layer                   │
│ ┌─────────────────┐ ┌────────────────┐ ┌──────────────────┐ │
│ │ MetalPlatform   │ │ MetalWorker    │ │ MetalModelRunner │ │
│ │ (Platform)      │ │ (Worker)       │ │ (ModelRunner)    │ │
│ └─────────────────┘ └────────────────┘ └──────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                   Unified Compute Backend                   │
│ ┌───────────────────────────┐ ┌───────────────────────────┐ │
│ │   MLX Backend             │ │   PyTorch Backend         │ │
│ │   (Primary)               │ │   (Model Loading/Interop) │ │
│ │                           │ │                           │ │
│ │ • SDPA Attention          │ │ • HuggingFace Loading     │ │
│ │ • RMSNorm                 │ │ • Weight Conversion       │ │
│ │ • RoPE                    │ │ • Tensor Bridge           │ │
│ │ • Cache Ops               │ │                           │ │
│ └───────────────────────────┘ └───────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                       Metal GPU Layer                       │
│          Apple Silicon Unified Memory Architecture          │
└─────────────────────────────────────────────────────────────┘

Configuration
Environment variables for customization:

Variable	Default	Description
VLLM_METAL_MEMORY_FRACTION	auto	auto allocates just enough memory plus a minimal KV cache, or 0.? for fraction of memory
VLLM_METAL_USE_MLX	1	Use MLX for compute (1=yes, 0=no)
VLLM_MLX_DEVICE	gpu	MLX device (gpu or cpu)
VLLM_METAL_BLOCK_SIZE	16	KV cache block size
VLLM_METAL_DEBUG	0	Enable debug logging