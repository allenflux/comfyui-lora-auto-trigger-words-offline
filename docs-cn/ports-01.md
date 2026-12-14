# ComfyUI-Lora-Auto-Trigger-Words · 接线图册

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

```mermaid
flowchart LR
    N["FusionText"]
    A["text_1 · STRING<br/>text_2 · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text_1` | `STRING` | 接线输入 |
| 必填 | `text_2` | `STRING` | 接线输入 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-2"></a>

### LoraListNames

工作流标识 `LoraListNames`　·　菜单 `autotrigger`

```mermaid
flowchart LR
    N["LoraListNames"]
    A["lora_name · COMBO"] -->|必填| N
    N -->|输出| Z["lora_name · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `lora_name` | `COMBO` | 下拉选项 |
| 输出 1 | `lora_name` | `STRING` | 文本 |

<a name="node-3"></a>

### LoraLoaderAdvanced

工作流标识 `LoraLoaderAdvanced`　·　菜单 `autotrigger`

```mermaid
flowchart LR
    N["LoraLoaderAdvanced"]
    A["model · MODEL<br/>lora_name · COMBO<br/>strength_model · FLOAT<br/>strength_clip · FLOAT<br/>另有 2 项"] -->|必填| N
    B["clip · CLIP<br/>override_lora_name · STRING"] -->|可选| N
    N -->|输出| Z["MODEL<br/>CLIP<br/>civitai_tags_list · LIST<br/>meta_tags_list · LIST<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["LoraLoaderStackedAdvanced"]
    A["lora_name · COMBO<br/>lora_weight · FLOAT<br/>force_fetch · BOOLEAN<br/>append_loraname_if_empty · BOOLEAN"] -->|必填| N
    B["lora_stack · LORA_STACK<br/>override_lora_name · STRING"] -->|可选| N
    N -->|输出| Z["civitai_tags_list · LIST<br/>meta_tags_list · LIST<br/>LORA_STACK<br/>lora_name · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["LoraLoaderStackedVanilla"]
    A["lora_name · COMBO<br/>lora_weight · FLOAT<br/>force_fetch · BOOLEAN<br/>append_loraname_if_empty · BOOLEAN"] -->|必填| N
    B["lora_stack · LORA_STACK<br/>override_lora_name · STRING"] -->|可选| N
    N -->|输出| Z["civitai_tags_list · LIST<br/>meta_tags_list · LIST<br/>LORA_STACK<br/>lora_name · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["LoraLoaderVanilla"]
    A["model · MODEL<br/>lora_name · COMBO<br/>strength_model · FLOAT<br/>strength_clip · FLOAT<br/>另有 2 项"] -->|必填| N
    B["clip · CLIP<br/>override_lora_name · STRING"] -->|可选| N
    N -->|输出| Z["MODEL<br/>CLIP<br/>civitai_tags_list · LIST<br/>meta_tags_list · LIST<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["LoraTagsOnly"]
    A["lora_name · COMBO<br/>force_fetch · BOOLEAN<br/>append_loraname_if_empty · BOOLEAN"] -->|必填| N
    B["override_lora_name · STRING"] -->|可选| N
    N -->|输出| Z["civitai_tags_list · LIST<br/>meta_tags_list · LIST"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Randomizer"]
    A["text_1 · STRING<br/>text_2 · STRING<br/>seed · INT"] -->|必填| N
    B["lora_1 · LORA_STACK<br/>lora_2 · LORA_STACK"] -->|可选| N
    N -->|输出| Z["text · STRING<br/>lora stack · LORA_STACK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["TagsFormater"]
    A["tags_list · LIST"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `tags_list` | `LIST` | — |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-10"></a>

### TagsSelector

工作流标识 `TagsSelector`　·　菜单 `autotrigger`

```mermaid
flowchart LR
    N["TagsSelector"]
    A["tags_list · LIST<br/>selector · STRING<br/>weight · FLOAT<br/>ensure_comma · BOOLEAN"] -->|必填| N
    B["prefix · STRING<br/>suffix · STRING"] -->|可选| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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
