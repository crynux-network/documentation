# How to Generate Videos in ComfyUI with Crynux AS Custom Nodes

[ComfyUI](https://www.comfy.org/) has become the go-to open-source platform for AI video creation. With a wide range of community-built nodes and extensions, video creators can design characters, choreograph a scene and turn it into a finished clip in one workflow.

With the [Crynux AS custom nodes](https://github.com/crynux-network/comfyui-crynux-as), you can replace the video generation nodes in your existing ComfyUI workflow and keep using your favorite nodes for everything else. The [Crynux AS](https://crynux-as.xyz) API generates your videos in the cloud, so you don’t need a local GPU or any model downloads.

Crynux AS supports all major open-source models on Hugging Face and commercial models from Google, OpenAI, and Anthropic. You also get access to a wide range of community-created quantized versions, custom variants, and LoRA adapters for open-source models.

Crynux AS can generate multiple videos in parallel using the decentralized GPU network of Crynux. That gives you more takes of the same shot to choose from in less time.

Crynux AS makes video generation, image generation, and LLM inference **nearly free**, even with commercial models.

{% hint style="info" %}
**You get enough free Credits to start generating videos and images as soon as you [sign up for Crynux AS](https://crynux-as.xyz).** All you need is an Ethereum-compatible wallet, and it can be empty.
{% endhint %}

The example below shows how to generate a video in ComfyUI with the Crynux AS custom nodes.

## Example: Use 3D Previs to Guide Character Movement

In the following example, we will use a short 3D animation of two white mannequins and two character portraits to create a five-second shot of two people high-fiving on a rooftop.

Using 3D previsualization (previs) to plan character movement is a common practice in film production. In AI video production, the same previs clip can serve as a motion reference for the final shot. It shows the blocking — where the two characters stand, how they approach each other and when they raise their hands. Reusing the clip makes it easy to try different locations and lighting without reworking the action for each take.

| Left character | Right character | Previs clip (motion reference) |
| --- | --- | --- |
| ![Woman in an orange jacket](../.gitbook/assets/comfyui-high-five/orange-preview.jpg) | ![Man in a blue jacket](../.gitbook/assets/comfyui-high-five/blue-preview.jpg) | ![Two white mannequins step forward, high-five and step back](../.gitbook/assets/comfyui-high-five/motion.gif) |
| [Save orange.png](../.gitbook/assets/comfyui-high-five/orange.png) | [Save blue.png](../.gitbook/assets/comfyui-high-five/blue.png) | [Save quick-five.mp4](../.gitbook/assets/comfyui-high-five/quick-five.mp4) |

All the reference files and ComfyUI workflows in this tutorial are available to download. To try the example in your local ComfyUI installation, save the two PNGs and the MP4 using the links above, then follow the steps below.

### Step 1. Connect Crynux AS to ComfyUI

Install [**Crynux AS**](https://registry.comfy.org/nodes/comfyui-crynux-as) from **ComfyUI Manager** and restart ComfyUI.

Sign in to [Crynux AS](https://crynux-as.xyz), open **Projects** and create a project.

In ComfyUI, open **Settings → Crynux AS**. Paste your project’s **API Base URL** and **API Key** into the corresponding fields. Click **Test**, then **Save**.

![Crynux AS Settings in ComfyUI with the API Base URL and API Key fields and the Test and Save buttons](../.gitbook/assets/comfyui-high-five/settings.jpg)

### Step 2. Open the High Five Workflow

Put `orange.png`, `blue.png` and `quick-five.mp4` in your ComfyUI `input` folder. [Save high-five.json](../.gitbook/assets/comfyui-high-five/high-five.json) and drag it onto the canvas.

![The two portraits and the mannequin video feed into Crynux AS Reference to Video, followed by Collect Results and Save Video](../.gitbook/assets/comfyui-high-five/workflow.jpg)

The workflow comes with all nodes connected and configured.

- **Load Image** opens each portrait. The two **Upscale Image** nodes resize them to 320 × 480 using Lanczos. The orange jacket goes to `ref_image_1` and the blue jacket to `ref_image_2`.
- **Load Video** sends `quick-five.mp4` to `ref_video_3`.
- **Crynux AS Reference to Video** uses MiniMax-H3 4-bit and a preset prompt that places the woman on the left and the man on the right.
- **Crynux AS Collect Results** passes the finished clip to **Save Video**, which saves it locally.

Here are the settings we used.

| Setting | Value |
| --- | --- |
| Model | MiniMax-H3 · 4-bit · 96 GB |
| Width × height | 896 × 512 |
| Frames | 124 |
| FPS | 24 |
| Steps | 16 |

The 96 GB label refers to the GPU on the Crynux Network. You can run this workflow on a laptop.

### Step 3. Run the Workflow

Click **Run** in the top-right corner. The **Reference to Video** node submits the task and displays its ID. The **Collect Results** node tracks the task’s progress and shows **Running** when generation starts.

![The generation node shows the submitted task and Collect Results shows Running](../.gitbook/assets/comfyui-high-five/running.jpg)

When the task finishes, **Collect Results** shows **Completed** and the video appears in **Save Video**.

![The white mannequins and the two people on the rooftop meet palms in the input and output previews](../.gitbook/assets/comfyui-high-five/completed.jpg)

### Step 4. Watch the High Five

Compare the finished shot with the mannequin animation above. Watch how the two people follow the same sequence of movements, from the first step forward to the step back after the high five.

![The woman in orange and the man in blue high-five on a sunny rooftop court](../.gitbook/assets/comfyui-high-five/high-five.gif)

The GIF preview is silent. Play the video saved in `ComfyUI/output/Crynux` to hear the high five.

## Generate Several Versions in Parallel

The rooftop shot is our first take. To see how the same high five looks on a beach at sunset or in a stadium at night, we can keep the portraits and motion clip and change just the prompt.

The batch workflow sends all three prompts to Crynux AS in one run.

[Save high-five-batch.json](../.gitbook/assets/comfyui-high-five/high-five-batch.json) and drag it onto the canvas. The **Prompts • One per line** node uses **Regex Extract** to turn each nonempty line into a separate prompt. Its `matches` output goes to the `prompt` input on **Reference to Video**.

| Prompt | Setting |
| --- | --- |
| 1 | A sunny rooftop court with the city in the background |
| 2 | A beach at sunset with warm backlighting |
| 3 | A stadium under bright lights at night |

Leave ComfyUI’s **Batch Count** at **1** and click **Run** once. The generation node submits three tasks. **Collect Results** shows how many are queued, running or complete.

![Three high-five prompts share the same two portraits and motion video. The generation node shows three tasks submitted and Collect Results shows their progress.](../.gitbook/assets/comfyui-high-five/batch.jpg)

Click **3 tasks submitted** to see the task ID for each prompt.

![The submission report lists the three tasks in prompt order](../.gitbook/assets/comfyui-high-five/submitted.jpg)

Click the status under **Collect Results** to open the live **Crynux AS task report**. Here you can see which tasks are queued, which are running and which have finished.

![The Crynux AS task report shows the current status of each task in the batch](../.gitbook/assets/comfyui-high-five/report.jpg)

The Crynux Network can run these tasks in parallel across different GPUs. You can send all your ideas at once, then come back to a set of clips in your output folder and pick your favorite take.

## Other Video Generation Modes

In the example above, we used **Reference to Video** to create the high-five shot. Beyond that, Crynux AS supports all major video generation modes in ComfyUI, including the following.

- **Text to Video** creates a video from a written description.
- **Image to Video** brings a still image to life.
- **First Last Frame to Video** generates the motion between two images you choose as the opening and closing frames.
- **Keyframes to Video** lets you guide how a shot unfolds with a sequence of images.
- **Video to Video** lets you change the style of an existing clip or edit selected areas.
- **Character Animation** transfers a performer’s movements from a video to your character.
- **Audio to Video** animates a still image to match an audio track.

## Use Image Generation and LLMs in the Same Workflow

Many of these video generation modes start with a prompt, an image or both. Crynux AS also supports running image generation models and large language models (LLMs) in the cloud, so you can create those inputs in the same ComfyUI workflow.

The image generation nodes can create character portraits, scene references and keyframes. The LLM nodes can turn a short creative brief into detailed video prompts, refine existing prompts and write variations for batch generation.

This tutorial covers just a few of the features available in the Crynux AS custom nodes. [Install Crynux AS](https://registry.comfy.org/nodes/comfyui-crynux-as) through ComfyUI Manager to explore the full set of nodes and build more complex workflows of your own.
