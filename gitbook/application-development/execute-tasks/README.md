# Execute Tasks

Crynux Network executes work as typed Raw Tasks. Each task carries a `task_type` and a `task_args` JSON string that matches the schema for that type. Applications usually submit tasks through [Crynux AS](https://crynux-as.xyz), which prices the job, reserves Credits, and forwards the task to the network.

For more direct control over the application wallet, Relay fees, repeat-task settings, or Bridge-owned Raw / Batch APIs, you can deploy your own [Crynux Bridge](../crynux-bridge.md). Self-hosting Bridge is a more advanced option; [Crynux AS](https://crynux-as.xyz) is usually easier for application development.

## Crynux AS Raw Task endpoints

Under your project Base URL from [Crynux AS](https://crynux-as.xyz):

| Operation | Method and path |
| --- | --- |
| Create one task | `POST /inference_tasks` |
| Create up to 100 tasks | `POST /inference_tasks/batch` |
| Get status | `GET /inference_tasks/<client_task_id>` |
| Batch status | `POST /inference_tasks/batch/status` |
| Download LLM JSON | `GET /inference_tasks/<client_task_id>/llm` |
| Download image PNG | `GET /inference_tasks/<client_task_id>/images/<index>` |
| Download video MP4 | `GET /inference_tasks/<client_task_id>/video` |
| List all loaded models | `GET /models` |
| List loaded LLM models | `GET /models/chat` |
| List loaded image models | `GET /models/image` |
| List loaded video models | `GET /models/video` |

Common top-level create fields (outside `task_args`):

* `task_type` — `0` for Image, `1` for LLM, `3` for Video
* `task_args` — JSON string of the task schema
* `min_vram` — optional minimum GPU VRAM in GB
* `task_version` — optional task version string
* `queue_timeout` — optional queue wait budget in seconds (Flexible Pricing)

See also [How to Run LLM using Crynux Network](../how-to-run-llm-using-crynux-network/README.md), [OpenAI-Compatible Image API](../openai-compatible-image-api.md), and [Model Quantization](../quantization.md).

## Task guides

{% content-ref url="image-generation-and-edit.md" %}
[Image Generation and Image Edit](image-generation-and-edit.md)
{% endcontent-ref %}

{% content-ref url="llm-task.md" %}
[LLM Task](llm-task.md)
{% endcontent-ref %}

{% content-ref url="video-generation.md" %}
[Video Generation](video-generation.md)
{% endcontent-ref %}

{% content-ref url="fine-tuning-task.md" %}
[Fine-Tuning Task](fine-tuning-task.md)
{% endcontent-ref %}

{% content-ref url="text-to-music-task.md" %}
[Text-to-Music Task](text-to-music-task.md)
{% endcontent-ref %}
