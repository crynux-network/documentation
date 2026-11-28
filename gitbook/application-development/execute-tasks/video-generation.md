---
description: How to define and submit a Video Generation Raw Task
---

# Video Generation

A Video Task is a JSON document (`VideoTaskArgs`) that describes one Diffusers or Modular video generation job. Crynux nodes resolve the pipeline from the base model's `model_index.json` or `modular_model_index.json` and produce a single `0.mp4` clip.

There is no mode enum field. The active input mode is derived from which media fields you set: Text-to-Video (T2V), Image-to-Video (I2V), First-Last-Frame-to-Video (FLF2V), keyframe-anchored generation, Reference-to-Video (R2V), Video-to-Video (V2V), character animation, or Audio-Conditioned Video (A2V).

Use the Raw Task API for Video Generation. Crynux AS does not expose an OpenAI-compatible Video endpoint.

The examples below use the [Crynux AS](https://crynux-as.xyz) Raw Task API. If you need more complex control—such as setting `task_fee` yourself, owning the application wallet and Relay Account, or configuring Bridge repeat tasks—you can deploy your own [Crynux Bridge](../crynux-bridge.md) and call its Raw / Batch APIs directly.

Unless a section says otherwise, the T2V and I2V examples below use a 24 GB configuration: `Wan-AI/Wan2.2-TI2V-5B-Diffusers` with BitsAndBytes NF4, and create `min_vram: 24`. TI2V is a unified Text+Image checkpoint for both T2V and I2V; it is not a separate input-mode name.

## Sending Video Tasks via Crynux AS (Raw Task API)

{% hint style="info" %}
Replace `<base_url>` and `your-api-key` with your project Base URL and API key from the [Crynux AS](https://crynux-as.xyz) dashboard.
{% endhint %}

| Operation | Method and path |
| --- | --- |
| Create one task | `POST /inference_tasks` |
| Create up to 100 tasks | `POST /inference_tasks/batch` |
| Get status | `GET /inference_tasks/<client_task_id>` |
| Batch status | `POST /inference_tasks/batch/status` |
| Download MP4 | `GET /inference_tasks/<client_task_id>/video` |
| List loaded video models | `GET /models/video` |

Authenticate with `Authorization: Bearer <api-key>`.

When status is `success`, the status view also includes `result_download_url`: an absolute public MP4 URL that does not require `Authorization`.

### Top-level request fields (outside `task_args`)

| Field | Required | Notes |
| --- | --- | --- |
| `task_type` | Yes | Must be `3` for Video tasks |
| `task_args` | Yes | JSON **string** of `VideoTaskArgs` |
| `min_vram` | No | Minimum GPU VRAM in GB. When omitted, [Crynux AS](https://crynux-as.xyz) resolves a default from the Video loaded-models cache |
| `task_version` | No | Task version string, for example `"3.8.0"` |
| `queue_timeout` | No | Queue wait budget in seconds (Flexible Pricing). Positive integer. Not part of `task_args` |

Do not send `task_fee`. [Crynux AS](https://crynux-as.xyz) owns pricing from the project Cost Level.

#### Flexible Pricing with `queue_timeout`

Crynux schedules queued tasks by task fee. A higher Cost Level / task fee ranks higher; a lower Cost Level / task fee ranks lower.

Set a low project Cost Level and a long `queue_timeout` (for example `43200` for 12 hours) so large batches that do not need an immediate result can wait for quieter network periods at lower cost.

### Status response fields

| Field | Meaning |
| --- | --- |
| `id` | Public client task ID (`task_jobs.id`) |
| `status` | `running`, `success`, or `failed` |
| `phase` | `queued`, `running`, `validating`, `uploading`, `finalizing`, `success`, or `failed` |
| `estimated_completion_at` | Present when `phase` is `running` and an estimate is known |
| `error_message` | Present only when `status` is `failed` and an error was stored |
| `result_download_url` | Present when `status` is `success`: absolute public MP4 URL |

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
    "base_model": {"name": "Wan-AI/Wan2.2-TI2V-5B-Diffusers"},
    "dtype": "bfloat16",
    "prompt": (
        "A golden retriever runs across a sunny meadow, camera tracking from "
        "the side, soft wind in the grass, cinematic natural lighting"
    ),
    "negative_prompt": (
        "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts, "
        "deformed, extra limbs, frozen frame, cluttered background"
    ),
    "task_config": {
        "width": 832,
        "height": 480,
        "num_frames": 49,
        "fps": 24,
        "steps": 20,
        "guidance_scale": 5.0,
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
        "task_type": 3,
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

video = requests.get(
    f"{BASE}/inference_tasks/{task_id}/video",
    headers={"Authorization": HEADERS["Authorization"]},
    timeout=180,
)
video.raise_for_status()
with open("output.mp4", "wb") as f:
    f.write(video.content)
print("saved output.mp4")
# Or open data["result_download_url"] without Authorization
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
  base_model: { name: "Wan-AI/Wan2.2-TI2V-5B-Diffusers" },
  dtype: "bfloat16",
  prompt:
    "A golden retriever runs across a sunny meadow, camera tracking from the side, soft wind in the grass, cinematic natural lighting",
  negative_prompt:
    "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts, deformed, extra limbs, frozen frame, cluttered background",
  task_config: {
    width: 832,
    height: 480,
    num_frames: 49,
    fps: 24,
    steps: 20,
    guidance_scale: 5.0,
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
    task_type: 3,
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

const videoRes = await fetch(`${BASE}/inference_tasks/${taskId}/video`, {
  headers: { Authorization: HEADERS.Authorization },
});
if (!videoRes.ok) {
  throw new Error(await videoRes.text());
}
fs.writeFileSync("output.mp4", Buffer.from(await videoRes.arrayBuffer()));
console.log("saved output.mp4");
// Or open data.result_download_url without Authorization
```
{% endtab %}
{% endtabs %}

## `task_args` Schema (`VideoTaskArgs`)

| Field | Notes |
| --- | --- |
| `version` | Schema version string, for example `"3.8.0"` |
| `base_model` | `{"name": "<hf_repo_id>", "revision": null}`. Diffusers or Modular repo with `model_index.json` or `modular_model_index.json` |
| `dtype` | On [Crynux AS](https://crynux-as.xyz) Raw create: concrete `"float16"`, `"bfloat16"`, or `"float32"`. Prefer a catalog row |
| `prompt` | Optional string. At least one of a non-empty `prompt` or conditioning media is required |
| `negative_prompt` | Optional string or `null` |
| `image` / `last_image` | Optional image data URLs. `image` alone → I2V; `image` + `last_image` → FLF2V |
| `keyframes` | Optional array of `{ image, frame_index, strength? }`. Must not be combined with `image` / `last_image` |
| `references` | Optional array of `{ type: "image"\|"video"\|"audio", data }`. Must not be only audio without visual conditioning |
| `video` / `mask_video` / `audio` | Optional data URLs. `mask_video` requires `video` or `animate`. `audio` requires `image` or `references` |
| `strength` | Optional number in `[0, 1]` |
| `conditioning_scale` | Optional number in `[0, 2]` |
| `animate` | Optional object for character animation / replacement. Nested fields below |
| `task_config` | Nested fields below |
| `pipeline_args` | Optional object for model-family-specific kwargs not covered by `task_config` |
| `loras` | Optional list of LoRA adapters. Nested fields below |
| `components` | Optional map of component name → replacement source (`format` `"gguf"` or `"diffusers"`). See [Model Quantization](../quantization.md) |
| `quantization_config` | Optional object or `null`. On [Crynux AS](https://crynux-as.xyz), Video create accepts `quant_method` `"bitsandbytes"` here. GGUF uses `components` |

All media inputs must be self-contained data URLs (`data:image/...;base64,...`, `data:video/...;base64,...`, or `data:audio/...;base64,...`). External HTTP URLs and host filesystem paths are rejected.

### How Input Mode Is Chosen

Clients do not pass a mode field. Relay and the runner derive `input_mode` from conditioning fields in this order:

| Priority | Conditioning present | Derived `input_mode` |
| --- | --- | --- |
| 1 | `animate` is set | `animate` |
| 2 | `video` is set | `v2v` |
| 3 | `references` is non-empty | `r2v` |
| 4 | `keyframes` is non-empty | `keyframes` |
| 5 | `last_image` is set | `flf2v` |
| 6 | `audio` is set with `image` | `a2v` |
| 7 | `image` is set | `i2v` |
| 8 | text-only `prompt` | `t2v` |

`keyframes` must not be combined with `image` or `last_image` in the same request.

### `task_config`

| Field | Notes |
| --- | --- |
| `width` | Optional positive integer, maximum `4096`. For [Crynux AS](https://crynux-as.xyz) fee: when omitted, AS uses the decoded width of the first conditioning image; with no image, AS uses `832` |
| `height` | Optional positive integer, maximum `4096`. Same AS fill order as `width`; default without an image is `480` |
| `num_frames` | Optional positive integer, maximum `1025`. Schema / AS fee default when omitted: `81` |
| `fps` | Optional number in `(0, 120]`. When omitted, the runner uses the pipeline default |
| `steps` | Optional positive integer, maximum `100`. Schema / AS fee default when omitted: `30` |
| `seed` | Integer `0`–`2147483647`. If omitted on AS create, AS fills a random value |
| `guidance_scale` | Optional float `>= 0`, or `null`. Model-specific secondary guidance belongs in `pipeline_args` (for example `guidance_scale_2`) |

AS fee units: `width * height * num_frames * steps`.

### `animate`

| Field | Notes |
| --- | --- |
| `mode` | `"animate"` (default) or `"replace"` |
| `pose_video` | Optional data URL |
| `face_video` | Optional data URL |
| `background_video` | Required when `mode` is `"replace"` |
| `prev_segment_conditioning_frames` | Optional integer in `(0, 16]` |

When `mode` is `"replace"`, `mask_video` is also required on the top-level TaskArgs.

### `pipeline_args`

Optional JSON object for checkpoint-specific generation kwargs (dual-expert guidance, audio guidance, and similar). Must not contain reserved keys that already have first-class TaskArgs fields, including: `prompt`, `negative_prompt`, `image`, `last_image`, `video`, `mask_video`, `width`, `height`, `num_frames`, `fps`, `num_inference_steps`, `guidance_scale`, `true_cfg_scale`, `strength`, `conditioning_scale`, and `generator`.

### `loras`

Omit the field or use `[]` for no LoRA. Otherwise a list of objects:

| Field | Notes |
| --- | --- |
| `model` | Required. Hugging Face LoRA repository id |
| `revision` | Optional string or `null` |
| `weight_file_name` | Optional string. Default `""` |
| `weight` | Optional integer in `(0, 100]`. Default `100` |
| `target` | Optional. One of `auto` (default), `transformer`, `transformer_2`, `transformer_ref`, `both`. Routes the adapter onto MoE / dual-transformer checkpoints |

LoRA entries are not part of the required model file set and do not cause `model_not_ready`.

### `components` and `quantization_config`

`components` replaces named pipeline components. GGUF uses `format: "gguf"` with `format_kwargs.filename`. Diffusers replacements use `format: "diffusers"`.

`quantization_config` applies task-time BitsAndBytes quantization on [Crynux AS](https://crynux-as.xyz) Video create (`quant_method` must be `"bitsandbytes"`). Prefer copying a matching row from `GET /models/video`. See [Model Quantization](../quantization.md).

## Generation Modes

Replace `"data:image/png;base64,..."` / `"data:video/mp4;base64,..."` / `"data:audio/wav;base64,..."` with real media data URLs. Create with `task_type: 3`.

### Text-to-Video (T2V) with TI2V

Prompt only. On 24 GB, use `Wan-AI/Wan2.2-TI2V-5B-Diffusers` with BitsAndBytes NF4. Create with `min_vram: 24`.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Wan-AI/Wan2.2-TI2V-5B-Diffusers"},
  "dtype": "bfloat16",
  "prompt": "A golden retriever runs across a sunny meadow, camera tracking from the side, soft wind in the grass, cinematic natural lighting",
  "negative_prompt": "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts, deformed, extra limbs, frozen frame, cluttered background",
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 49,
    "fps": 24,
    "steps": 20,
    "seed": 42,
    "guidance_scale": 5.0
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

### Image-to-Video (I2V)

`prompt` + `image`. Same 24 GB TI2V-5B stack. Create with `min_vram: 24`.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Wan-AI/Wan2.2-TI2V-5B-Diffusers"},
  "dtype": "bfloat16",
  "prompt": "The yellow sun slowly rises over a calm blue lake, gentle ripples on the water, soft morning mist, smooth camera push-in",
  "negative_prompt": "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts, deformed, frozen frame, cluttered background",
  "image": "data:image/png;base64,...",
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 49,
    "fps": 24,
    "steps": 20,
    "seed": 42,
    "guidance_scale": 5.0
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

### First-Last-Frame-to-Video (FLF2V)

`prompt` + `image` + `last_image`. On 24 GB, use `Wan-AI/Wan2.1-FLF2V-14B-720P-Diffusers` with BitsAndBytes NF4 and about 480p landscape (for example `832x480`). Create with `min_vram: 24`.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Wan-AI/Wan2.1-FLF2V-14B-720P-Diffusers"},
  "dtype": "bfloat16",
  "prompt": "Smooth continuous motion between the first and last frames, cinematic lighting",
  "negative_prompt": "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts, deformed, extra limbs, frozen frame, morphing face, sudden cut, discontinuous motion",
  "image": "data:image/png;base64,...",
  "last_image": "data:image/png;base64,...",
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 81,
    "fps": 16,
    "steps": 30,
    "seed": 42,
    "guidance_scale": 5.5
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

### Keyframe-Anchored Generation

Pin one or more frames at explicit 0-based indices with `keyframes`. Do not also set `image` or `last_image`. The selected checkpoint must support keyframe / condition inputs (for example LTX condition pipelines). Set `min_vram` from the matching `GET /models/video` row for that checkpoint.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "<huggingface-video-checkpoint-with-keyframes-support>"},
  "dtype": "bfloat16",
  "prompt": "A continuous shot that hits each pinned pose in order, cinematic lighting",
  "keyframes": [
    {
      "image": "data:image/png;base64,...",
      "frame_index": 0,
      "strength": 1.0
    },
    {
      "image": "data:image/png;base64,...",
      "frame_index": 40,
      "strength": 0.9
    },
    {
      "image": "data:image/png;base64,...",
      "frame_index": -1,
      "strength": 1.0
    }
  ],
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 81,
    "fps": 24,
    "steps": 30,
    "seed": 42
  }
}
```

`frame_index: -1` means the last frame (`num_frames - 1`).

### Reference-to-Video (R2V)

`prompt` + `references` (ordered image / video / audio items). Order is preserved. The selected checkpoint must support references (for example Wan VACE image references, or multimodal reference pipelines). Set `min_vram` from the matching catalog row.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "<huggingface-video-checkpoint-with-references-support>"},
  "dtype": "bfloat16",
  "prompt": "The referenced character walks through a rainy city street at night",
  "references": [
    {"type": "image", "data": "data:image/png;base64,..."},
    {"type": "image", "data": "data:image/png;base64,..."}
  ],
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 81,
    "fps": 16,
    "steps": 30,
    "seed": 42
  }
}
```

### Video-to-Video (V2V)

`prompt` + `video`, with optional `mask_video`, `strength`, and `conditioning_scale`. Set `min_vram` from the matching catalog row for a V2V-capable checkpoint.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "<huggingface-video-checkpoint-with-v2v-support>"},
  "dtype": "bfloat16",
  "prompt": "Restyle the clip as a watercolor animation while keeping the same motion",
  "video": "data:video/mp4;base64,...",
  "mask_video": "data:video/mp4;base64,...",
  "strength": 0.75,
  "conditioning_scale": 1.0,
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 81,
    "fps": 16,
    "steps": 30,
    "seed": 42
  }
}
```

### Character Animation (Animate)

Use the `animate` object. For `mode: "replace"`, also provide top-level `mask_video` and `animate.background_video`. Set `min_vram` from the matching catalog row for an animate-capable checkpoint.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "<huggingface-video-checkpoint-with-animate-support>"},
  "dtype": "bfloat16",
  "prompt": "Animate the character with the driving pose and face motion",
  "image": "data:image/png;base64,...",
  "animate": {
    "mode": "animate",
    "pose_video": "data:video/mp4;base64,...",
    "face_video": "data:video/mp4;base64,..."
  },
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 81,
    "fps": 16,
    "steps": 30,
    "seed": 42
  }
}
```

Replace mode example shape:

```json
{
  "version": "3.8.0",
  "base_model": {"name": "<huggingface-video-checkpoint-with-animate-support>"},
  "dtype": "bfloat16",
  "image": "data:image/png;base64,...",
  "mask_video": "data:video/mp4;base64,...",
  "animate": {
    "mode": "replace",
    "pose_video": "data:video/mp4;base64,...",
    "face_video": "data:video/mp4;base64,...",
    "background_video": "data:video/mp4;base64,..."
  },
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 81,
    "fps": 16,
    "steps": 30,
    "seed": 42
  }
}
```

### Audio-Conditioned Video (A2V)

`prompt` + `audio` with `image` (or visual items in `references`) for lip-sync / audio-driven generation. Set `min_vram` from the matching catalog row for an A2V-capable checkpoint.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "<huggingface-video-checkpoint-with-a2v-support>"},
  "dtype": "bfloat16",
  "prompt": "The person speaks naturally with lip sync to the audio",
  "image": "data:image/png;base64,...",
  "audio": "data:audio/wav;base64,...",
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 81,
    "fps": 24,
    "steps": 30,
    "seed": 42
  }
}
```

### LoRA Adapters

`loras` is a list and can stack multiple adapters. Replace placeholder LoRA repos with real Hugging Face repositories trained for the base checkpoint. The example below keeps the 24 GB TI2V-5B stack. Create with `min_vram: 24`.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Wan-AI/Wan2.2-TI2V-5B-Diffusers"},
  "dtype": "bfloat16",
  "prompt": "A golden retriever runs across a sunny meadow, cinematic lighting",
  "negative_prompt": "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts",
  "loras": [
    {
      "model": "<huggingface-lora-repo-for-wan-ti2v>",
      "weight_file_name": "pytorch_lora_weights.safetensors",
      "weight": 100,
      "target": "auto"
    }
  ],
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 49,
    "fps": 24,
    "steps": 20,
    "seed": 42,
    "guidance_scale": 5.0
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

On dual-expert checkpoints such as Wan 2.2 A14B, set `target` to `transformer`, `transformer_2`, or `both` when you need explicit routing.

## Choosing Models by VRAM

`min_vram` is the hardware floor for matching. Prefer a row from `GET /models/video` and copy that row's `dtype`, `quantization_config`, `components`, and `loras` together with `base_model.name`.

Do not use Wan 2.2 A14B on a single 24 GB card: BitsAndBytes NF4 peak is about 22–26 GB and can still OOM without CPU offload.

| Tier | T2V | I2V | FLF2V |
| --- | --- | --- | --- |
| 24 GB | `Wan2.2-TI2V-5B` BitsAndBytes NF4 | Same TI2V-5B + `image` | `Wan2.1-FLF2V-14B-720P` BitsAndBytes NF4 |
| 32 GB / 80 GB | `Wan2.2-T2V-A14B` BitsAndBytes NF4 | `Wan2.2-I2V-A14B` BitsAndBytes NF4 | `Wan2.2-I2V-A14B` + `last_image` (or keep Wan2.1 FLF NF4) |
| 96 GB | `Wan2.2-T2V-A14B` bf16 | `Wan2.2-I2V-A14B` bf16 | Same I2V-A14B bf16 + `last_image` |

Full checkpoint names:

- T2V 5B: `Wan-AI/Wan2.2-TI2V-5B-Diffusers`
- T2V A14B: `Wan-AI/Wan2.2-T2V-A14B-Diffusers`
- I2V / FLF A14B: `Wan-AI/Wan2.2-I2V-A14B-Diffusers`
- FLF 24 GB: `Wan-AI/Wan2.1-FLF2V-14B-720P-Diffusers`

### 24 GB — T2V

Create with `min_vram: 24`.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Wan-AI/Wan2.2-TI2V-5B-Diffusers"},
  "dtype": "bfloat16",
  "prompt": "A golden retriever runs across a sunny meadow, camera tracking from the side, soft wind in the grass, cinematic natural lighting",
  "negative_prompt": "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts, deformed, extra limbs, frozen frame, cluttered background",
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 49,
    "fps": 24,
    "steps": 20,
    "seed": 42,
    "guidance_scale": 5.0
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

### 24 GB — I2V

Same TI2V-5B stack with `image`. Create with `min_vram: 24`.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Wan-AI/Wan2.2-TI2V-5B-Diffusers"},
  "dtype": "bfloat16",
  "prompt": "The yellow sun slowly rises over a calm blue lake, gentle ripples on the water, soft morning mist, smooth camera push-in",
  "negative_prompt": "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts, deformed, frozen frame, cluttered background",
  "image": "data:image/png;base64,...",
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 49,
    "fps": 24,
    "steps": 20,
    "seed": 42,
    "guidance_scale": 5.0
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

### 24 GB — FLF2V

Create with `min_vram: 24`. Prefer about 480p landscape on 24 GB.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Wan-AI/Wan2.1-FLF2V-14B-720P-Diffusers"},
  "dtype": "bfloat16",
  "prompt": "Smooth continuous motion between the first and last frames, cinematic lighting",
  "negative_prompt": "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts, deformed, extra limbs, frozen frame, morphing face, sudden cut, discontinuous motion",
  "image": "data:image/png;base64,...",
  "last_image": "data:image/png;base64,...",
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 81,
    "fps": 16,
    "steps": 30,
    "seed": 42,
    "guidance_scale": 5.5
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

### 32 GB / 80 GB — T2V

Create with `min_vram: 32` or `min_vram: 80`. Do not use this A14B stack on 24 GB.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Wan-AI/Wan2.2-T2V-A14B-Diffusers"},
  "dtype": "bfloat16",
  "prompt": "Two anthropomorphic cats in comfy boxing gear fight on a spotlighted stage, dynamic camera orbit, cinematic lighting",
  "negative_prompt": "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts, deformed, extra limbs, frozen frame, cluttered background",
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 81,
    "fps": 16,
    "steps": 40,
    "seed": 42,
    "guidance_scale": 4.0
  },
  "pipeline_args": {"guidance_scale_2": 3.0},
  "quantization_config": {
    "quant_method": "bitsandbytes",
    "components_to_quantize": ["transformer", "transformer_2", "text_encoder"],
    "quant_kwargs": {
      "load_in_4bit": true,
      "bnb_4bit_quant_type": "nf4",
      "bnb_4bit_compute_dtype": "bfloat16",
      "bnb_4bit_use_double_quant": false
    }
  }
}
```

### 32 GB / 80 GB — I2V

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Wan-AI/Wan2.2-I2V-A14B-Diffusers"},
  "dtype": "bfloat16",
  "prompt": "The camera slowly pushes in while the subject turns to smile",
  "negative_prompt": "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts, deformed, frozen frame, cluttered background",
  "image": "data:image/png;base64,...",
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 81,
    "fps": 16,
    "steps": 40,
    "seed": 42,
    "guidance_scale": 4.0
  },
  "pipeline_args": {"guidance_scale_2": 3.0},
  "quantization_config": {
    "quant_method": "bitsandbytes",
    "components_to_quantize": ["transformer", "transformer_2", "text_encoder"],
    "quant_kwargs": {
      "load_in_4bit": true,
      "bnb_4bit_quant_type": "nf4",
      "bnb_4bit_compute_dtype": "bfloat16",
      "bnb_4bit_use_double_quant": false
    }
  }
}
```

### 32 GB / 80 GB — FLF2V

Same I2V-A14B checkpoint with `last_image`. On 32 GB you may also keep the 24 GB Wan2.1 FLF2V BitsAndBytes NF4 stack.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Wan-AI/Wan2.2-I2V-A14B-Diffusers"},
  "dtype": "bfloat16",
  "prompt": "Smooth continuous motion between the first and last frames, cinematic lighting",
  "negative_prompt": "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts, deformed, extra limbs, frozen frame, morphing face, sudden cut, discontinuous motion",
  "image": "data:image/png;base64,...",
  "last_image": "data:image/png;base64,...",
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 81,
    "fps": 16,
    "steps": 30,
    "seed": 42,
    "guidance_scale": 4.0
  },
  "pipeline_args": {"guidance_scale_2": 3.0},
  "quantization_config": {
    "quant_method": "bitsandbytes",
    "components_to_quantize": ["transformer", "transformer_2", "text_encoder"],
    "quant_kwargs": {
      "load_in_4bit": true,
      "bnb_4bit_quant_type": "nf4",
      "bnb_4bit_compute_dtype": "bfloat16",
      "bnb_4bit_use_double_quant": false
    }
  }
}
```

### 96 GB — T2V

Create with `min_vram: 96`.

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Wan-AI/Wan2.2-T2V-A14B-Diffusers"},
  "dtype": "bfloat16",
  "prompt": "Two anthropomorphic cats in comfy boxing gear fight on a spotlighted stage, dynamic camera orbit, cinematic lighting",
  "negative_prompt": "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts, deformed, extra limbs, frozen frame, cluttered background",
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 49,
    "fps": 16,
    "steps": 40,
    "seed": 42,
    "guidance_scale": 4.0
  },
  "pipeline_args": {"guidance_scale_2": 3.0},
  "quantization_config": null
}
```

### 96 GB — I2V

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Wan-AI/Wan2.2-I2V-A14B-Diffusers"},
  "dtype": "bfloat16",
  "prompt": "The camera slowly pushes in while the subject turns to smile",
  "negative_prompt": "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts, deformed, frozen frame, cluttered background",
  "image": "data:image/png;base64,...",
  "task_config": {
    "width": 832,
    "height": 480,
    "num_frames": 49,
    "fps": 16,
    "steps": 40,
    "seed": 42,
    "guidance_scale": 4.0
  },
  "pipeline_args": {"guidance_scale_2": 3.0},
  "quantization_config": null
}
```

### 96 GB — FLF2V

```json
{
  "version": "3.8.0",
  "base_model": {"name": "Wan-AI/Wan2.2-I2V-A14B-Diffusers"},
  "dtype": "bfloat16",
  "prompt": "Smooth continuous motion between the first and last frames, cinematic lighting",
  "negative_prompt": "oversaturated, overexposed, static, blurry, low quality, jpeg artifacts, deformed, extra limbs, frozen frame, morphing face, sudden cut, discontinuous motion",
  "image": "data:image/png;base64,...",
  "last_image": "data:image/png;base64,...",
  "task_config": {
    "width": 480,
    "height": 832,
    "num_frames": 81,
    "fps": 16,
    "steps": 30,
    "seed": 42,
    "guidance_scale": 4.0
  },
  "pipeline_args": {"guidance_scale_2": 3.0},
  "quantization_config": null
}
```
