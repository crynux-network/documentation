---
description: How to define and submit an Image Generation or Image Edit Raw Task
---

# Image Generation and Image Edit

An Image Task is a JSON document (`ImageTaskArgs`) that describes one Diffusers image generation or edit job. Crynux nodes resolve the pipeline from the base model's `model_index.json` and run text-to-image, image-to-image, or native image editing from the same schema.

If you only need a simple OpenAI-style generate or edit call, use the [OpenAI-Compatible Image API](../openai-compatible-image-api.md). Use the Raw Task API when you need full `ImageTaskArgs` control, batch create, long `queue_timeout` Flexible Pricing, or fields such as `steps`, `negative_prompt`, `lora`, and `dtype`.

The examples below use the [Crynux AS](https://crynux-as.xyz) Raw Task API. If you need more complex control—such as setting `task_fee` yourself, owning the application wallet and Relay Account, or configuring Bridge repeat tasks—you can deploy your own [Crynux Bridge](../crynux-bridge.md) and call its Raw / Batch APIs directly.

Unless a section says otherwise, the examples below use a 24 GB configuration: official `Qwen/Qwen-Image-2.1` with BitsAndBytes NF4 on `transformer` and `text_encoder`, and create `min_vram: 24`.

## Sending Image Tasks via Crynux AS (Raw Task API)

{% hint style="info" %}
Replace `<base_url>` and `your-api-key` with your project Base URL and API key from the [Crynux AS](https://crynux-as.xyz) dashboard.
{% endhint %}

| Operation | Method and path |
| --- | --- |
| Create one task | `POST /inference_tasks` |
| Create up to 100 tasks | `POST /inference_tasks/batch` |
| Get status | `GET /inference_tasks/<client_task_id>` |
| Batch status | `POST /inference_tasks/batch/status` |
| Download PNG | `GET /inference_tasks/<client_task_id>/images/<index>` |
| List loaded image models | `GET /models/image` |

Authenticate with `Authorization: Bearer <api-key>`.

When status is `success`, the status view also includes `result_download_urls`: absolute public PNG URLs (one per image index) that do not require `Authorization`.

### Top-level request fields (outside `task_args`)

| Field | Required | Notes |
| --- | --- | --- |
| `task_type` | Yes | Must be `0` for Image tasks |
| `task_args` | Yes | JSON **string** of `ImageTaskArgs` |
| `min_vram` | No | Minimum GPU VRAM in GB. When omitted, [Crynux AS](https://crynux-as.xyz) resolves a default from the Image loaded-models cache. With a concrete `dtype`, an exact cache hit can supply `min_vram`; otherwise AS may use the configured default. With `dtype` omitted or `"auto"`, AS selects a matching loaded-models row and may fill concrete `dtype` / omitted `quantization_config` / `components` from that row |
| `task_version` | No | Task version string, for example `"3.8.0"` |
| `queue_timeout` | No | Queue wait budget in seconds (Flexible Pricing). Positive integer. Not part of `task_args` |

Do not send `task_fee`. [Crynux AS](https://crynux-as.xyz) owns pricing from the project Cost Level.

#### Flexible Pricing with `queue_timeout`

Crynux schedules queued tasks by task fee. A higher Cost Level / task fee ranks higher; a lower Cost Level / task fee ranks lower.

Set a low project Cost Level and a long `queue_timeout` (for example `43200` for 12 hours) so large batches that do not need an immediate result can wait for quieter network periods at lower cost.

Synchronous OpenAI Images APIs hold one HTTP request until the job finishes (about 10 minutes by default). They cannot wait for long queues. For low Cost Level + long `queue_timeout`, use this asynchronous Raw Task API (single create or `POST /inference_tasks/batch`) and poll until `status` is `success` or `failed`.

### Status response fields

| Field | Meaning |
| --- | --- |
| `id` | Public client task ID (`task_jobs.id`) |
| `status` | `running`, `success`, or `failed` |
| `phase` | `queued`, `running`, `validating`, `uploading`, `finalizing`, `success`, or `failed` |
| `estimated_completion_at` | Present when `phase` is `running` and an estimate is known |
| `error_message` | Present only when `status` is `failed` and an error was stored |
| `result_download_urls` | Present when `status` is `success`: absolute public PNG URLs, one per image index |

### Create, poll, and download

{% tabs %}
{% tab title="Python" %}
```python
import json
import time
import requests

BASE = "<base_url>"
HEADERS = {
    "Authorization": "Bearer your-api-key",
    "Content-Type": "application/json",
}

task_args = {
    "version": "3.8.0",
    "base_model": {"name": "Qwen/Qwen-Image-2.1", "revision": None},
    "dtype": "bfloat16",
    "prompt": "A product photo of a white ceramic cup on a wooden table",
    "task_config": {
        "image_width": 1024,
        "image_height": 1024,
        "steps": 8,
        "num_images_per_prompt": 1,
    },
    "quantization_config": {
        "quant_method": "bitsandbytes",
        "components_to_quantize": ["transformer", "text_encoder"],
        "quant_kwargs": {
            "load_in_4bit": True,
            "bnb_4bit_quant_type": "nf4",
            "bnb_4bit_compute_dtype": "bfloat16",
            "bnb_4bit_use_double_quant": False,
        },
    },
}

create = requests.post(
    f"{BASE}/inference_tasks",
    headers=HEADERS,
    json={
        "task_type": 0,
        "task_args": json.dumps(task_args),
        "min_vram": 24,
        "task_version": "3.8.0",
        "queue_timeout": 3600,
    },
    timeout=60,
)
create.raise_for_status()
task_id = create.json()["data"]["id"]
print("created", task_id)

while True:
    status = requests.get(
        f"{BASE}/inference_tasks/{task_id}",
        headers=HEADERS,
        timeout=60,
    )
    status.raise_for_status()
    data = status.json()["data"]
    print(data["status"], data["phase"])
    if data["status"] in ("success", "failed"):
        break
    time.sleep(5)

if data["status"] != "success":
    raise RuntimeError(data.get("error_message") or "task failed")

image = requests.get(
    f"{BASE}/inference_tasks/{task_id}/images/0",
    headers={"Authorization": HEADERS["Authorization"]},
    timeout=120,
)
image.raise_for_status()
with open("output.png", "wb") as f:
    f.write(image.content)
print("saved output.png")
# Or open data["result_download_urls"][0] without Authorization
```
{% endtab %}

{% tab title="JavaScript" %}
```javascript
import fs from "fs";

const BASE = "<base_url>";
const HEADERS = {
  Authorization: "Bearer your-api-key",
  "Content-Type": "application/json",
};

const taskArgs = {
  version: "3.8.0",
  base_model: { name: "Qwen/Qwen-Image-2.1", revision: null },
  dtype: "bfloat16",
  prompt: "A product photo of a white ceramic cup on a wooden table",
  task_config: {
    image_width: 1024,
    image_height: 1024,
    steps: 8,
    num_images_per_prompt: 1,
  },
  quantization_config: {
    quant_method: "bitsandbytes",
    components_to_quantize: ["transformer", "text_encoder"],
    quant_kwargs: {
      load_in_4bit: true,
      bnb_4bit_quant_type: "nf4",
      bnb_4bit_compute_dtype: "bfloat16",
      bnb_4bit_use_double_quant: false,
    },
  },
};

async function sleep(ms) {
  await new Promise((resolve) => setTimeout(resolve, ms));
}

const createRes = await fetch(`${BASE}/inference_tasks`, {
  method: "POST",
  headers: HEADERS,
  body: JSON.stringify({
    task_type: 0,
    task_args: JSON.stringify(taskArgs),
    min_vram: 24,
    task_version: "3.8.0",
    queue_timeout: 3600,
  }),
});
if (!createRes.ok) {
  throw new Error(await createRes.text());
}
const taskId = (await createRes.json()).data.id;
console.log("created", taskId);

let data;
for (;;) {
  const statusRes = await fetch(`${BASE}/inference_tasks/${taskId}`, {
    headers: { Authorization: HEADERS.Authorization },
  });
  if (!statusRes.ok) {
    throw new Error(await statusRes.text());
  }
  data = (await statusRes.json()).data;
  console.log(data.status, data.phase);
  if (data.status === "success" || data.status === "failed") {
    break;
  }
  await sleep(5000);
}

if (data.status !== "success") {
  throw new Error(data.error_message || "task failed");
}

const imageRes = await fetch(`${BASE}/inference_tasks/${taskId}/images/0`, {
  headers: { Authorization: HEADERS.Authorization },
});
if (!imageRes.ok) {
  throw new Error(await imageRes.text());
}
fs.writeFileSync("output.png", Buffer.from(await imageRes.arrayBuffer()));
console.log("saved output.png");
// Or open data.result_download_urls[0] without Authorization
```
{% endtab %}
{% endtabs %}

### Batch create and batch status

{% tabs %}
{% tab title="Python" %}
```python
import json
import requests

BASE = "<base_url>"
HEADERS = {
    "Authorization": "Bearer your-api-key",
    "Content-Type": "application/json",
}

def make_task(prompt: str) -> dict:
    task_args = {
        "version": "3.8.0",
        "base_model": {"name": "Qwen/Qwen-Image-2.1", "revision": None},
        "dtype": "bfloat16",
        "prompt": prompt,
        "task_config": {
            "image_width": 1024,
            "image_height": 1024,
            "steps": 8,
            "num_images_per_prompt": 1,
        },
        "quantization_config": {
            "quant_method": "bitsandbytes",
            "components_to_quantize": ["transformer", "text_encoder"],
            "quant_kwargs": {
                "load_in_4bit": True,
                "bnb_4bit_quant_type": "nf4",
                "bnb_4bit_compute_dtype": "bfloat16",
                "bnb_4bit_use_double_quant": False,
            },
        },
    }
    return {
        "task_type": 0,
        "task_args": json.dumps(task_args),
        "min_vram": 24,
        "queue_timeout": 43200,
    }

batch = requests.post(
    f"{BASE}/inference_tasks/batch",
    headers=HEADERS,
    json={
        "tasks": [
            make_task("A product photo of a white ceramic cup on a wooden table"),
            make_task("A watercolor painting of a mountain lake at sunrise"),
        ]
    },
    timeout=60,
)
batch.raise_for_status()
items = batch.json()["data"]
task_ids = [
    item["client_task"]["id"]
    for item in items
    if item.get("client_task") is not None
]

status = requests.post(
    f"{BASE}/inference_tasks/batch/status",
    headers=HEADERS,
    json={"client_task_ids": task_ids},
    timeout=60,
)
status.raise_for_status()
print(status.json())
```
{% endtab %}

{% tab title="JavaScript" %}
```javascript
const BASE = "<base_url>";
const HEADERS = {
  Authorization: "Bearer your-api-key",
  "Content-Type": "application/json",
};

function makeTask(prompt) {
  const taskArgs = {
    version: "3.8.0",
    base_model: { name: "Qwen/Qwen-Image-2.1", revision: null },
    dtype: "bfloat16",
    prompt,
    task_config: {
      image_width: 1024,
      image_height: 1024,
      steps: 8,
      num_images_per_prompt: 1,
    },
    quantization_config: {
      quant_method: "bitsandbytes",
      components_to_quantize: ["transformer", "text_encoder"],
      quant_kwargs: {
        load_in_4bit: true,
        bnb_4bit_quant_type: "nf4",
        bnb_4bit_compute_dtype: "bfloat16",
        bnb_4bit_use_double_quant: false,
      },
    },
  };
  return {
    task_type: 0,
    task_args: JSON.stringify(taskArgs),
    min_vram: 24,
    queue_timeout: 43200,
  };
}

const batchRes = await fetch(`${BASE}/inference_tasks/batch`, {
  method: "POST",
  headers: HEADERS,
  body: JSON.stringify({
    tasks: [
      makeTask("A product photo of a white ceramic cup on a wooden table"),
      makeTask("A watercolor painting of a mountain lake at sunrise"),
    ],
  }),
});
if (!batchRes.ok) {
  throw new Error(await batchRes.text());
}
const items = (await batchRes.json()).data;
const taskIds = items
  .filter((item) => item.client_task != null)
  .map((item) => item.client_task.id);

const statusRes = await fetch(`${BASE}/inference_tasks/batch/status`, {
  method: "POST",
  headers: HEADERS,
  body: JSON.stringify({ client_task_ids: taskIds }),
});
if (!statusRes.ok) {
  throw new Error(await statusRes.text());
}
console.log(await statusRes.json());
```
{% endtab %}
{% endtabs %}

## `task_args` Schema (`ImageTaskArgs`)

| Field | Notes |
| --- | --- |
| `version` | Schema version string, for example `"3.8.0"` |
| `base_model` | `{"name": "<hf_repo_id>", "revision": null}`. `name` must be a Hugging Face Diffusers repo with `model_index.json`. Absolute URLs are rejected |
| `dtype` | `"float16"`, `"bfloat16"`, `"float32"`, or `"auto"` (default `"auto"`). Concrete values are kept as-is. `"auto"` lets [Crynux AS](https://crynux-as.xyz) / the node resolve a concrete dtype from loaded-models matching when applicable |
| `prompt` | Required positive prompt |
| `negative_prompt` | Optional. Effective when the pipeline supports CFG / true CFG and guidance is greater than 1 |
| `images` | Optional list of data URLs (`"data:image/png;base64,..."`). Empty or omitted → Image Generation. Non-empty → Image Edit / img2img. Total string byte length of all entries must not exceed 1 MB (`1,048,576`) |
| `strength` | Optional float in `0`–`1`. Used only when the resolved img2img pipeline accepts `strength` |
| `task_config` | See below |
| `lora` | Optional `{"model": "<hf_repo_id>", "weight_file_name": "", "weight": 100}` |
| `components` | Optional map of component name → replacement source (`format` `"gguf"` or `"diffusers"`). Use `"gguf"` with `format_kwargs.filename` to replace a component such as `transformer`. See [Model Quantization](../quantization.md) |
| `quantization_config` | Optional object or `null`. On [Crynux AS](https://crynux-as.xyz), Image create accepts `quant_method` `"bitsandbytes"` here. GGUF uses `components`, not this object. See [Model Quantization](../quantization.md) |

### `task_config`

| Field | Notes |
| --- | --- |
| `image_width` | Positive integer. Required for [Crynux AS](https://crynux-as.xyz) create |
| `image_height` | Positive integer. Required for [Crynux AS](https://crynux-as.xyz) create |
| `steps` | Integer `1`–`100`. Required for [Crynux AS](https://crynux-as.xyz) create |
| `seed` | Integer `0`–`2147483647`. If omitted on [Crynux AS](https://crynux-as.xyz) create, AS fills a random value in that range |
| `num_images_per_prompt` | Integer `1`–`10`. When omitted on AS create, AS treats it as `1` |
| `guidance_scale` | Optional float `>= 0`. Mapped at runtime to the pipeline's `guidance_scale` or `true_cfg_scale` |

## Image Generation

Image Generation uses a text `prompt` only. Omit `images`, or leave it empty.

### Basic Text-to-Image

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Qwen/Qwen-Image-2.1", "revision": null},
  "dtype": "bfloat16",
  "prompt": "A product photo of a white ceramic cup on a wooden table",
  "task_config": {
    "image_width": 1024,
    "image_height": 1024,
    "steps": 8,
    "seed": 42,
    "num_images_per_prompt": 1
  },
  "quantization_config": {
    "quant_method": "bitsandbytes",
    "components_to_quantize": ["transformer", "text_encoder"],
    "quant_kwargs": {
      "load_in_4bit": true,
      "bnb_4bit_quant_type": "nf4",
      "bnb_4bit_compute_dtype": "bfloat16",
      "bnb_4bit_use_double_quant": false
    }
  }
}
```

Create with `task_type: 0` and `min_vram: 24`.

### With Negative Prompt

`negative_prompt` is effective when the pipeline supports CFG / true CFG and guidance is greater than 1. Official `Qwen/Qwen-Image-2.1` supports it when `task_config.guidance_scale` is greater than `1` (mapped to Diffusers `true_cfg_scale`). Distilled Turbo checkpoints such as `Qwen/Qwen-Image-2.1-Turbo` do not accept a non-empty `negative_prompt`.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Qwen/Qwen-Image-2.1", "revision": null},
  "dtype": "bfloat16",
  "prompt": "A product photo of a white ceramic cup on a wooden table, studio lighting",
  "negative_prompt": "blurry, low quality, watermark, text",
  "task_config": {
    "image_width": 1024,
    "image_height": 1024,
    "steps": 40,
    "seed": 42,
    "num_images_per_prompt": 1,
    "guidance_scale": 4.0
  },
  "quantization_config": {
    "quant_method": "bitsandbytes",
    "components_to_quantize": ["transformer", "text_encoder"],
    "quant_kwargs": {
      "load_in_4bit": true,
      "bnb_4bit_quant_type": "nf4",
      "bnb_4bit_compute_dtype": "bfloat16",
      "bnb_4bit_use_double_quant": false
    }
  }
}
```

### With LoRA

`lora` is not part of the required model file set and does not cause `model_not_ready`. Use a LoRA trained for the same base as `base_model.name`. Replace the placeholder LoRA repo with a real Hugging Face repository.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Qwen/Qwen-Image-2.1", "revision": null},
  "dtype": "bfloat16",
  "prompt": "A portrait in the style of the loaded LoRA",
  "lora": {
    "model": "<huggingface-lora-repo-for-qwen-image-2.1>",
    "weight_file_name": "pytorch_lora_weights.safetensors",
    "weight": 100
  },
  "task_config": {
    "image_width": 1024,
    "image_height": 1024,
    "steps": 8,
    "seed": 42,
    "num_images_per_prompt": 1
  },
  "quantization_config": {
    "quant_method": "bitsandbytes",
    "components_to_quantize": ["transformer", "text_encoder"],
    "quant_kwargs": {
      "load_in_4bit": true,
      "bnb_4bit_quant_type": "nf4",
      "bnb_4bit_compute_dtype": "bfloat16",
      "bnb_4bit_use_double_quant": false
    }
  }
}
```

### Component Replacement (GGUF)

Replace a pipeline component (commonly `transformer`) with GGUF weights through `components`. Replace the placeholder `repo` and `filename` with the Hugging Face GGUF repository and file you choose. When only GGUF is used, set `quantization_config` to `null` or omit it, unless you also BitsAndBytes-quantize a different unquantized component.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Qwen/Qwen-Image-2.1", "revision": null},
  "dtype": "bfloat16",
  "prompt": "A product photo of a white ceramic cup on a wooden table",
  "components": {
    "transformer": {
      "format": "gguf",
      "repo": "<huggingface-gguf-repo>",
      "revision": null,
      "format_kwargs": {
        "filename": "<transformer-q4_k_m.gguf>"
      }
    }
  },
  "quantization_config": null,
  "task_config": {
    "image_width": 1024,
    "image_height": 1024,
    "steps": 8,
    "seed": 42,
    "num_images_per_prompt": 1
  }
}
```

`components` participates in the required model file set: a different `repo` / `format` / relevant `format_kwargs` can change on-disk readiness and can cause `model_not_ready`. See [Model Quantization](../quantization.md).

### Quantization (BitsAndBytes)

The 24 GB example stack above applies BitsAndBytes NF4 to `transformer` and `text_encoder` through `quantization_config`. On [Crynux AS](https://crynux-as.xyz), Image create accepts `quant_method` `"bitsandbytes"` in this object. Prefer copying a matching row from `GET /models/image` when one exists.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Qwen/Qwen-Image-2.1", "revision": null},
  "dtype": "bfloat16",
  "prompt": "A product photo of a white ceramic cup on a wooden table",
  "task_config": {
    "image_width": 1024,
    "image_height": 1024,
    "steps": 8,
    "seed": 42,
    "num_images_per_prompt": 1
  },
  "quantization_config": {
    "quant_method": "bitsandbytes",
    "components_to_quantize": ["transformer", "text_encoder"],
    "quant_kwargs": {
      "load_in_4bit": true,
      "bnb_4bit_quant_type": "nf4",
      "bnb_4bit_compute_dtype": "bfloat16",
      "bnb_4bit_use_double_quant": false
    }
  }
}
```

For BitsAndBytes, GGUF, Nunchaku Lite, and platform scheduling rules, see [Model Quantization](../quantization.md).

## Image Edit

Image Edit passes one or more reference images in `images` as data URLs.

### Native Image Edit

Use models that natively accept edit / conditioning images through `images` without `strength`. Official `Qwen/Qwen-Image-2.1` (and Turbo) and FLUX.2 klein / FLUX.2 dev use this path. Do not set `strength` on those checkpoints: the worker rejects it with `TaskInvalid` when the resolved pipeline does not expose `strength`.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Qwen/Qwen-Image-2.1", "revision": null},
  "dtype": "bfloat16",
  "prompt": "Change the background to a snowy mountain landscape",
  "images": ["data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA..."],
  "task_config": {
    "image_width": 1024,
    "image_height": 1024,
    "steps": 40,
    "seed": 42,
    "num_images_per_prompt": 1
  },
  "quantization_config": {
    "quant_method": "bitsandbytes",
    "components_to_quantize": ["transformer", "text_encoder"],
    "quant_kwargs": {
      "load_in_4bit": true,
      "bnb_4bit_quant_type": "nf4",
      "bnb_4bit_compute_dtype": "bfloat16",
      "bnb_4bit_use_double_quant": false
    }
  }
}
```

### Classic Image-to-Image (`strength`)

Set `images` and `strength` (`0`–`1`) only when the resolved img2img pipeline exposes `strength` (for example Stable Diffusion 3.5 or Z-Image). This is not the Qwen-Image-2.1 edit path.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Tongyi-MAI/Z-Image-Turbo", "revision": null},
  "dtype": "bfloat16",
  "prompt": "A watercolor painting of the same scene",
  "images": ["data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA..."],
  "strength": 0.7,
  "task_config": {
    "image_width": 1024,
    "image_height": 1024,
    "steps": 9,
    "seed": 42,
    "num_images_per_prompt": 1
  },
  "quantization_config": {
    "quant_method": "bitsandbytes",
    "components_to_quantize": ["transformer"],
    "quant_kwargs": {
      "load_in_4bit": true,
      "bnb_4bit_quant_type": "nf4",
      "bnb_4bit_compute_dtype": "bfloat16",
      "bnb_4bit_use_double_quant": false
    }
  }
}
```

## Choosing Models by VRAM

`min_vram` is the hardware floor for matching. A 96 GB node can run a `min_vram: 24` task; a 24 GB node cannot run `min_vram: 80`. Prefer a row from `GET /models/image` and copy that row's `dtype`, `quantization_config`, and `components` together with `base_model.name`. Set create `min_vram` from the row or from the tier below.

The tiers below use official base repositories with BitsAndBytes or no quantization.

### 24 GB — `Qwen/Qwen-Image-2.1` BitsAndBytes NF4

Create with `min_vram: 24`.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Qwen/Qwen-Image-2.1", "revision": null},
  "dtype": "bfloat16",
  "prompt": "A product photo of a white ceramic cup on a wooden table",
  "task_config": {
    "image_width": 1024,
    "image_height": 1024,
    "steps": 8,
    "seed": 42,
    "num_images_per_prompt": 1
  },
  "quantization_config": {
    "quant_method": "bitsandbytes",
    "components_to_quantize": ["transformer", "text_encoder"],
    "quant_kwargs": {
      "load_in_4bit": true,
      "bnb_4bit_quant_type": "nf4",
      "bnb_4bit_compute_dtype": "bfloat16",
      "bnb_4bit_use_double_quant": false
    }
  }
}
```

### 32 GB — `Qwen/Qwen-Image-2.1` BitsAndBytes NF4

Same stack as 24 GB. Create with `min_vram: 32` when you intentionally restrict matching to larger GPUs.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Qwen/Qwen-Image-2.1", "revision": null},
  "dtype": "bfloat16",
  "prompt": "A product photo of a white ceramic cup on a wooden table",
  "task_config": {
    "image_width": 1024,
    "image_height": 1024,
    "steps": 8,
    "seed": 42,
    "num_images_per_prompt": 1
  },
  "quantization_config": {
    "quant_method": "bitsandbytes",
    "components_to_quantize": ["transformer", "text_encoder"],
    "quant_kwargs": {
      "load_in_4bit": true,
      "bnb_4bit_quant_type": "nf4",
      "bnb_4bit_compute_dtype": "bfloat16",
      "bnb_4bit_use_double_quant": false
    }
  }
}
```

### 80 GB — `black-forest-labs/FLUX.2-klein-4B` bf16

Create with `min_vram: 80`.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "black-forest-labs/FLUX.2-klein-4B", "revision": null},
  "dtype": "bfloat16",
  "prompt": "A product photo of a white ceramic cup on a wooden table",
  "task_config": {
    "image_width": 1024,
    "image_height": 1024,
    "steps": 4,
    "seed": 42,
    "num_images_per_prompt": 1,
    "guidance_scale": 1
  },
  "quantization_config": null
}
```

### 96 GB — `Qwen/Qwen-Image-2.1` bf16

Create with `min_vram: 96`.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Qwen/Qwen-Image-2.1", "revision": null},
  "dtype": "bfloat16",
  "prompt": "A product photo of a white ceramic cup on a wooden table",
  "task_config": {
    "image_width": 1024,
    "image_height": 1024,
    "steps": 8,
    "seed": 42,
    "num_images_per_prompt": 1
  },
  "quantization_config": null
}
```
