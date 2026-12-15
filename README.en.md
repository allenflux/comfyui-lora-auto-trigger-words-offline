# LoRA Auto Trigger Words

[简体中文](README.md) · English

## About

Collect trigger words from one or more LoRAs, filter their tags, and merge the selected terms into your prompt.

**Features**

- Keep Civitai tags and model metadata tags in separate lists
- Filter tags by selector and assign weights
- Add prefixes, suffixes, and comma separators to selected tags

<a name="catalog"></a>

[Browse all 11 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Add LoRA trigger words to a prompt</summary>

1. Choose the LoRAs to load.
2. Read their trigger words.
3. Filter and format the tags.
4. Merge with the subject description.

Nodes · [LoraLoaderStackedAdvanced](docs-en/ports-01.md#node-4) · [TagsSelector](docs-en/ports-01.md#node-10) · [TagsFormater](docs-en/ports-01.md#node-9) · [FusionText](docs-en/ports-01.md#node-1)

![Add LoRA trigger words to a prompt (Chinese diagram)](docs-cn/art/workflow.svg)

![LoraLoaderStackedAdvanced wiring diagram](docs-cn/art/node-004.svg)

</details>

<details>
<summary>Join two prompt fragments</summary>

Join `lunar` and ` rover`, keeping the leading space in the second fragment.

Example node · [FusionText](docs-en/ports-01.md#node-1)

![Join two prompt fragments](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Combine trigger words from multiple LoRAs</summary>

![Combine trigger words from multiple LoRAs](images/stackingLoras.png)

</details>

<details>
<summary>Select trigger words from a tag list</summary>

![Select trigger words from a tag list](images/TagsSelector.png)

</details>

## ComfyUI workflow

[Join two prompt fragments · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/061-trigger-words-concat.json)

The preview should contain `lunar rover`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-lora-auto-trigger-words-offline@1.1.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `LoraLoaderStackedAdvanced`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
