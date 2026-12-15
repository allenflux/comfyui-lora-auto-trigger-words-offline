# LoRA Auto Trigger Words · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### autotrigger

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [FusionText](ports-01.md#node-1) | `FusionText` | 2 / 0 | `STRING` |
| [LoraListNames](ports-01.md#node-2) | `LoraListNames` | 1 / 0 | `STRING` |
| [LoraLoaderAdvanced](ports-01.md#node-3) | `LoraLoaderAdvanced` | 6 / 2 | `MODEL` · `CLIP` · `LIST` … |
| [LoraLoaderStackedAdvanced](ports-01.md#node-4) | `LoraLoaderStackedAdvanced` | 4 / 2 | `LIST` · `LORA_STACK` · `STRING` |
| [LoraLoaderStackedVanilla](ports-01.md#node-5) | `LoraLoaderStackedVanilla` | 4 / 2 | `LIST` · `LORA_STACK` · `STRING` |
| [LoraLoaderVanilla](ports-01.md#node-6) | `LoraLoaderVanilla` | 6 / 2 | `MODEL` · `CLIP` · `LIST` … |
| [LoraTagsOnly](ports-01.md#node-7) | `LoraTagsOnly` | 3 / 1 | `LIST` |
| [Randomizer](ports-01.md#node-8) | `Randomizer` | 3 / 2 | `STRING` · `LORA_STACK` |
| [TagsFormater](ports-01.md#node-9) | `TagsFormater` | 1 / 0 | `STRING` |
| [TagsSelector](ports-01.md#node-10) | `TagsSelector` | 4 / 2 | `STRING` |
| [TextInputBasic](ports-02.md#node-11) | `TextInputBasic` | 1 / 2 | `STRING` |
