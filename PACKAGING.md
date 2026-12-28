# comfyui-lora-auto-trigger-words-offline 1.1.3

基于 1.1.2 版本的离线包，源包 SHA-256 为 `217793f404d25962b5455a8864cad1e7e3bec655783d676b123acecc6cda0843`。保留节点 ID、工作流参数、依赖与许可证。使用 Linux x86_64、CPython 3.12 和 ComfyUI 0.48.1，安装选项 `--mode local --no-deps --exit-on-fail`。

## 内存预检

按类型提升和输出缓冲区宽度估算 cat 和 stack，按填充值推断 full 的默认类型。repeat_interleave 按实际重复总量和每项元素数计算。沿用原来 64 MiB 的预检门槛和 ComfyUI 的内存检查接口。预检针对输出张量，不涵盖所有算子的内部临时空间。

补丁在 2.5 GiB 无网络 CPU 容器通过类型、输出尺寸、拒绝与恢复回归。每个适用模块覆盖 9 个生产阈值边界，超预算场景用拦截后端验证。GPU 异步路径只做接口检查。最终 ZIP 的 SHA-256、单包断网启动、注册核验与签名状态见按版本配套的外部发布记录。未单独承诺所有业务模型推理均通过。

## 上一版打包记录

# Packaging & Hardening Summary — `comfyui-lora-auto-trigger-words-offline`

| Field | Value |
| --- | --- |
| Package Name | `comfyui-lora-auto-trigger-words-offline` |
| Version | `1.1.2` |
| PublisherId | `allenflux` |
| Upstream Source | `https://github.com/idrirap/ComfyUI-Lora-Auto-Trigger-Words` (`unknown`) |
| Python Files Modified | `0` / `4` |
| OOM Preflight Call Sites Guarded | `0` |
| HuggingFace Calls Hardened (`local_files_only=True`) | `0` |
| Runtime `pip` Calls Neutralized | `0` |
| `torch.cuda.empty_cache()` Guarded | `0` |
| Top-Level `PromptServer.instance` Guarded | `0` |
| Remote Web Assets Localized | `all local / no remote runtime assets` |
| Built-in Offline Fallbacks | `none required` |
| Non-Runtime Bloat / Cache Files Stripped | `0` |
| Syntax Check (`compile` all `.py`) | **PASS** (`0` compiled, `0` pre-existing upstream non-Py3 skipped) |
| Public Safety Scan | **PASS** (0 internal paths/domains/tokens) |
| Live ComfyUI Acceptance | Deferred to batch real-GPU-host verification |

## Upstream license evidence

The upstream project's pinned `pyproject.toml` declares MIT. The original upstream files are reproduced without changes below. The source tree lists no standalone root license notice. See the [official source commit](https://github.com/idrirap/ComfyUI-Lora-Auto-Trigger-Words/tree/38e89f95671e1dcdca86c9baf57ac2e1cb2f89e1) and [MIT license terms](https://spdx.org/licenses/MIT.html).

| Archived declaration or documentation | Pinned public source | SHA-256 |
| --- | --- | --- |
| `UPSTREAM-NOTICES/README.md` | [Upstream file](https://raw.githubusercontent.com/idrirap/ComfyUI-Lora-Auto-Trigger-Words/38e89f95671e1dcdca86c9baf57ac2e1cb2f89e1/README.md) | `baf58b445bd92bf2a1a726b3e26dd6d03756d4976c7ffff3865b3bef54e87c59` |
| `UPSTREAM-NOTICES/pyproject.toml` | [Upstream file](https://raw.githubusercontent.com/idrirap/ComfyUI-Lora-Auto-Trigger-Words/38e89f95671e1dcdca86c9baf57ac2e1cb2f89e1/pyproject.toml) | `aaa0383128f5e70f7a0e5353d2421c17d8c71f2a2c6d916c1a195c9ddb23a041` |

This repackaging updates Registry metadata and preserves the source attribution. Runtime and model verification are pending.

## Security Hardening (1.1.4, 2026-12-26)

- Added connect/read/wall-clock timeout (5s/15s/20s) and 8 MiB response size cap to `utils.py:get_model_version_info`.
