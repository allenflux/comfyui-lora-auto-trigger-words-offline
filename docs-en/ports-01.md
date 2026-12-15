# LoRA Auto Trigger Words · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [FusionText](#node-1) | `FusionText` | 2 / 0 | `STRING` |
| [LoraListNames](#node-2) | `LoraListNames` | 1 / 0 | `STRING` |
| [LoraLoaderAdvanced](#node-3) | `LoraLoaderAdvanced` | 6 / 2 | `MODEL` · `CLIP` · `LIST` … |
| [LoraLoaderStackedAdvanced](#node-4) | `LoraLoaderStackedAdvanced` | 4 / 2 | `LIST` · `LORA_STACK` · `STRING` |
| [LoraLoaderStackedVanilla](#node-5) | `LoraLoaderStackedVanilla` | 4 / 2 | `LIST` · `LORA_STACK` · `STRING` |
| [LoraLoaderVanilla](#node-6) | `LoraLoaderVanilla` | 6 / 2 | `MODEL` · `CLIP` · `LIST` … |
| [LoraTagsOnly](#node-7) | `LoraTagsOnly` | 3 / 1 | `LIST` |
| [Randomizer](#node-8) | `Randomizer` | 3 / 2 | `STRING` · `LORA_STACK` |
| [TagsFormater](#node-9) | `TagsFormater` | 1 / 0 | `STRING` |
| [TagsSelector](#node-10) | `TagsSelector` | 4 / 2 | `STRING` |

<a name="node-1"></a>

### FusionText

Workflow ID `FusionText` · Menu `autotrigger`

![FusionText · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text_1` | `STRING` | Connected input |
| Required | `text_2` | `STRING` | Connected input |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-2"></a>

### LoraListNames

Workflow ID `LoraListNames` · Menu `autotrigger`

![LoraListNames · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `lora_name` | `COMBO` | Dropdown |
| Output 1 | `lora_name` | `STRING` | Text |

<a name="node-3"></a>

### LoraLoaderAdvanced

Workflow ID `LoraLoaderAdvanced` · Menu `autotrigger`

![LoraLoaderAdvanced · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `strength_model` | `FLOAT` | -10.0 to 10.0 |
| Required | `strength_clip` | `FLOAT` | -10.0 to 10.0 |
| Required | `force_fetch` | `BOOLEAN` | Boolean |
| Required | `append_loraname_if_empty` | `BOOLEAN` | Boolean |
| Optional | `clip` | `CLIP` | Text encoder |
| Optional | `override_lora_name` | `STRING` | Connected input |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |
| Output 3 | `civitai_tags_list` | `LIST` | — |
| Output 4 | `meta_tags_list` | `LIST` | — |
| Output 5 | `lora_name` | `STRING` | Text |

<a name="node-4"></a>

### LoraLoaderStackedAdvanced

Workflow ID `LoraLoaderStackedAdvanced` · Menu `autotrigger`

![LoraLoaderStackedAdvanced · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `lora_weight` | `FLOAT` | -10.0 to 10.0 |
| Required | `force_fetch` | `BOOLEAN` | Boolean |
| Required | `append_loraname_if_empty` | `BOOLEAN` | Boolean |
| Optional | `lora_stack` | `LORA_STACK` | — |
| Optional | `override_lora_name` | `STRING` | Connected input |
| Output 1 | `civitai_tags_list` | `LIST` | — |
| Output 2 | `meta_tags_list` | `LIST` | — |
| Output 3 | `LORA_STACK` | `LORA_STACK` | — |
| Output 4 | `lora_name` | `STRING` | Text |

<a name="node-5"></a>

### LoraLoaderStackedVanilla

Workflow ID `LoraLoaderStackedVanilla` · Menu `autotrigger`

![LoraLoaderStackedVanilla · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `lora_weight` | `FLOAT` | -10.0 to 10.0 |
| Required | `force_fetch` | `BOOLEAN` | Boolean |
| Required | `append_loraname_if_empty` | `BOOLEAN` | Boolean |
| Optional | `lora_stack` | `LORA_STACK` | — |
| Optional | `override_lora_name` | `STRING` | Connected input |
| Output 1 | `civitai_tags_list` | `LIST` | — |
| Output 2 | `meta_tags_list` | `LIST` | — |
| Output 3 | `LORA_STACK` | `LORA_STACK` | — |
| Output 4 | `lora_name` | `STRING` | Text |

<a name="node-6"></a>

### LoraLoaderVanilla

Workflow ID `LoraLoaderVanilla` · Menu `autotrigger`

![LoraLoaderVanilla · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `strength_model` | `FLOAT` | -10.0 to 10.0 |
| Required | `strength_clip` | `FLOAT` | -10.0 to 10.0 |
| Required | `force_fetch` | `BOOLEAN` | Boolean |
| Required | `append_loraname_if_empty` | `BOOLEAN` | Boolean |
| Optional | `clip` | `CLIP` | Text encoder |
| Optional | `override_lora_name` | `STRING` | Connected input |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |
| Output 3 | `civitai_tags_list` | `LIST` | — |
| Output 4 | `meta_tags_list` | `LIST` | — |
| Output 5 | `lora_name` | `STRING` | Text |

<a name="node-7"></a>

### LoraTagsOnly

Workflow ID `LoraTagsOnly` · Menu `autotrigger`

![LoraTagsOnly · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `lora_name` | `COMBO` | Dropdown |
| Required | `force_fetch` | `BOOLEAN` | Boolean |
| Required | `append_loraname_if_empty` | `BOOLEAN` | Boolean |
| Optional | `override_lora_name` | `STRING` | Connected input |
| Output 1 | `civitai_tags_list` | `LIST` | — |
| Output 2 | `meta_tags_list` | `LIST` | — |

<a name="node-8"></a>

### Randomizer

Workflow ID `Randomizer` · Menu `autotrigger`

![Randomizer · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text_1` | `STRING` | Connected input |
| Required | `text_2` | `STRING` | Connected input |
| Required | `seed` | `INT` | Integer |
| Optional | `lora_1` | `LORA_STACK` | — |
| Optional | `lora_2` | `LORA_STACK` | — |
| Output 1 | `text` | `STRING` | Text |
| Output 2 | `lora stack` | `LORA_STACK` | — |

<a name="node-9"></a>

### TagsFormater

Workflow ID `TagsFormater` · Menu `autotrigger`

![TagsFormater · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `tags_list` | `LIST` | — |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-10"></a>

### TagsSelector

Workflow ID `TagsSelector` · Menu `autotrigger`

![TagsSelector · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `tags_list` | `LIST` | — |
| Required | `selector` | `STRING` | Text |
| Required | `weight` | `FLOAT` | -10.0 to 10.0 |
| Required | `ensure_comma` | `BOOLEAN` | Boolean |
| Optional | `prefix` | `STRING` | Connected input |
| Optional | `suffix` | `STRING` | Connected input |
| Output 1 | `STRING` | `STRING` | Text |

[Node index](nodes.md) · [Next](ports-02.md)
