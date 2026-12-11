# 2026 高性能开源无审查 AI 模型存档

原帖来源：[@dubidubabap](https://x.com/dubidubabap/status/2131054340744118714)

## 重要说明

这些模型体积巨大（单个 Q4 量化常为 15–50GB，完整权重更大），**GitHub 无法直接托管模型文件**。本仓库仅保存链接列表与下载建议。

**如果后续 Hugging Face 链接失效或要求认证**：

1. 立即下载并本地备份到外部硬盘/NAS。
2. 关注社区量化作者（huihui-ai、OS-Software、mradermacher、Unsloth 等）的重新上传。
3. 使用 `huggingface-cli` 或 `aria2c` 进行断点续传下载。
4. 优先保存 GGUF 格式的 Q4_K_M / Q5_K_M 版本，便于本地运行。

## 推荐无审查模型（优先下载）

| 模型 | 推荐链接 | 大致大小（Q4） | 备注 |
|------|----------|----------------|------|
| Qwen4-35B-A3B Uncensored Heretic V2 | https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v2-GGUF | ~25GB | 最新通用推荐 |
| Qwen4-35B-A3B Uncensored (AtomicChat) | https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF | - | 原帖后续推荐 |
| Qwen3.8-27B Abliterated | 搜索 huihui-ai 或 windowsxp811203 相关仓库 | ~17GB | 适合普通高性能 PC |
| Qwen3-Coder-Next 80B Uncensored | https://huggingface.co/mradermacher/Qwen3-Coder-Next-Uncensored-Heretic-GGUF | 45–50GB | 编码专用 |
| 其他 | 见原帖 t.co 链接或社区搜索 Uncensored / Abliterated / Heretic | - | - |

## 下载工具建议

```bash
# 安装 huggingface-cli
pip install -U huggingface_hub

# 下载示例（替换为实际 repo 和文件）
huggingface-cli download OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v2-GGUF --include "*.gguf" --local-dir ./models/qwen4-uncensored
```

或使用 LM Studio / Ollama 直接搜索下载。

## 存储建议

- 个人起步：1–2TB 外部 SSD/HDD 即可覆盖常用 9B–35B 模型。
- 长期归档：额外保存官方 BF16 / Safetensors 权重、tokenizer、config、license。
- 优先 Q4_K_M，测试后再决定是否下载更高精度。

本仓库公开，无需认证即可访问。实际模型请尽早从 Hugging Face 等平台下载并自行备份。
