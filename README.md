# LoRA Auto Trigger Words

简体中文 · [English](README.en.md)

## 简介

在加载单个或多组 LoRA 时整理对应的触发词。

**主要功能**

- 分别提取 Civitai 标签和模型元数据标签
- 支持按选择器筛选标签并设置权重
- 可为选中的标签添加前后缀和分隔逗号

<a name="catalog"></a>

[查看全部 11 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>将模型触发词并入提示词</summary>

加载多组微调模型时，可以把关联触发词集中到一个列表，筛选需要的标签后再拼入主体描述。更换模型时也能一起更新提示词。

相关节点　[LoraLoaderStackedAdvanced](docs-cn/ports-01.md#node-4) · [TagsSelector](docs-cn/ports-01.md#node-10) · [TagsFormater](docs-cn/ports-01.md#node-9) · [FusionText](docs-cn/ports-01.md#node-1)

![将模型触发词并入提示词](docs-cn/art/workflow.svg)

![LoraLoaderStackedAdvanced 接线图](docs-cn/art/node-004.svg)

</details>

<details>
<summary>拼接两段提示词</summary>

将 `lunar` 与带前导空格的 ` rover` 直接拼接。

示例节点　[FusionText](docs-cn/ports-01.md#node-1)

![拼接两段提示词](docs-cn/art/node-001.svg)

</details>

<details>
<summary>叠加多个 LoRA 的触发词</summary>

![叠加多个 LoRA 的触发词](images/stackingLoras.png)

</details>

<details>
<summary>从标签列表中筛选触发词</summary>

![从标签列表中筛选触发词](images/TagsSelector.png)

</details>

## ComfyUI 工作流

[拼接两段提示词 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/061-trigger-words-concat.json)

预览文本应包含 `lunar rover`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-lora-auto-trigger-words-offline@1.1.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `LoraLoaderStackedAdvanced`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-lora-auto-trigger-words-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-Lora-Auto-Trigger-Words](https://github.com/idrirap/ComfyUI-Lora-Auto-Trigger-Words) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
