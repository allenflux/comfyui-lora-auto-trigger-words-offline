# ComfyUI-Lora-Auto-Trigger-Words · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [TextInputBasic](#node-11) | `TextInputBasic` | 1 / 2 | `STRING` |

<a name="node-11"></a>

### TextInputBasic

工作流标识 `TextInputBasic`　·　菜单 `autotrigger`

```mermaid
flowchart LR
    N["TextInputBasic"]
    A["text · STRING"] -->|必填| N
    B["prefix · STRING<br/>suffix · STRING"] -->|可选| N
    N -->|输出| Z["text · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 可选 | `prefix` | `STRING` | 接线输入 |
| 可选 | `suffix` | `STRING` | 接线输入 |
| 输出 1 | `text` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)
