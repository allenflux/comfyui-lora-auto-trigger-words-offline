# LoRA Auto Trigger Words · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### autotrigger

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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
