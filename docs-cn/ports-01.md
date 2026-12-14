# LoRA Auto Trigger Words · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `FusionText`　·　菜单 `autotrigger`

![FusionText · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text_1` | `STRING` | 接线输入 |
| 必填 | `text_2` | `STRING` | 接线输入 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-2"></a>

### LoraListNames

工作流标识 `LoraListNames`　·　菜单 `autotrigger`

![LoraListNames · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 输出 1 | `lora_name` | `STRING` | 文本 |

<a name="node-3"></a>

### LoraLoaderAdvanced

工作流标识 `LoraLoaderAdvanced`　·　菜单 `autotrigger`

![LoraLoaderAdvanced · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `strength_model` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `strength_clip` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `force_fetch` | `BOOLEAN` | 布尔值 |
| 必填 | `append_loraname_if_empty` | `BOOLEAN` | 布尔值 |
| 可选 | `clip` | `CLIP` | 文本编码器 |
| 可选 | `override_lora_name` | `STRING` | 接线输入 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 3 | `civitai_tags_list` | `LIST` | — |
| 输出 4 | `meta_tags_list` | `LIST` | — |
| 输出 5 | `lora_name` | `STRING` | 文本 |

<a name="node-4"></a>

### LoraLoaderStackedAdvanced

工作流标识 `LoraLoaderStackedAdvanced`　·　菜单 `autotrigger`

![LoraLoaderStackedAdvanced · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `lora_weight` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `force_fetch` | `BOOLEAN` | 布尔值 |
| 必填 | `append_loraname_if_empty` | `BOOLEAN` | 布尔值 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 可选 | `override_lora_name` | `STRING` | 接线输入 |
| 输出 1 | `civitai_tags_list` | `LIST` | — |
| 输出 2 | `meta_tags_list` | `LIST` | — |
| 输出 3 | `LORA_STACK` | `LORA_STACK` | — |
| 输出 4 | `lora_name` | `STRING` | 文本 |

<a name="node-5"></a>

### LoraLoaderStackedVanilla

工作流标识 `LoraLoaderStackedVanilla`　·　菜单 `autotrigger`

![LoraLoaderStackedVanilla · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `lora_weight` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `force_fetch` | `BOOLEAN` | 布尔值 |
| 必填 | `append_loraname_if_empty` | `BOOLEAN` | 布尔值 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 可选 | `override_lora_name` | `STRING` | 接线输入 |
| 输出 1 | `civitai_tags_list` | `LIST` | — |
| 输出 2 | `meta_tags_list` | `LIST` | — |
| 输出 3 | `LORA_STACK` | `LORA_STACK` | — |
| 输出 4 | `lora_name` | `STRING` | 文本 |

<a name="node-6"></a>

### LoraLoaderVanilla

工作流标识 `LoraLoaderVanilla`　·　菜单 `autotrigger`

![LoraLoaderVanilla · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `strength_model` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `strength_clip` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `force_fetch` | `BOOLEAN` | 布尔值 |
| 必填 | `append_loraname_if_empty` | `BOOLEAN` | 布尔值 |
| 可选 | `clip` | `CLIP` | 文本编码器 |
| 可选 | `override_lora_name` | `STRING` | 接线输入 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |
| 输出 3 | `civitai_tags_list` | `LIST` | — |
| 输出 4 | `meta_tags_list` | `LIST` | — |
| 输出 5 | `lora_name` | `STRING` | 文本 |

<a name="node-7"></a>

### LoraTagsOnly

工作流标识 `LoraTagsOnly`　·　菜单 `autotrigger`

![LoraTagsOnly · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 必填 | `force_fetch` | `BOOLEAN` | 布尔值 |
| 必填 | `append_loraname_if_empty` | `BOOLEAN` | 布尔值 |
| 可选 | `override_lora_name` | `STRING` | 接线输入 |
| 输出 1 | `civitai_tags_list` | `LIST` | — |
| 输出 2 | `meta_tags_list` | `LIST` | — |

<a name="node-8"></a>

### Randomizer

工作流标识 `Randomizer`　·　菜单 `autotrigger`

![Randomizer · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text_1` | `STRING` | 接线输入 |
| 必填 | `text_2` | `STRING` | 接线输入 |
| 必填 | `seed` | `INT` | 整数 |
| 可选 | `lora_1` | `LORA_STACK` | — |
| 可选 | `lora_2` | `LORA_STACK` | — |
| 输出 1 | `text` | `STRING` | 文本 |
| 输出 2 | `lora stack` | `LORA_STACK` | — |

<a name="node-9"></a>

### TagsFormater

工作流标识 `TagsFormater`　·　菜单 `autotrigger`

![TagsFormater · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `tags_list` | `LIST` | — |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-10"></a>

### TagsSelector

工作流标识 `TagsSelector`　·　菜单 `autotrigger`

![TagsSelector · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `tags_list` | `LIST` | — |
| 必填 | `selector` | `STRING` | 文本 |
| 必填 | `weight` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `ensure_comma` | `BOOLEAN` | 布尔值 |
| 可选 | `prefix` | `STRING` | 接线输入 |
| 可选 | `suffix` | `STRING` | 接线输入 |
| 输出 1 | `STRING` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
