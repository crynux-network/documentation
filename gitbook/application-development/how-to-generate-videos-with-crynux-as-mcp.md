# How to Generate Videos with Crynux AS MCP

[Crynux AS](https://crynux-as.xyz) uses spare GPU capacity on the Crynux Network to provide low-cost Video Generation, Image Generation and LLM inference services.

With the Crynux AS Model Context Protocol (MCP) server, you can generate videos directly in Claude Desktop, ChatGPT Desktop or any other compatible MCP client. You can also connect compatible web apps to the Crynux AS remote MCP server without installing anything locally.

Describe the video you want in a chat message. Your AI assistant can choose a model and generate the video. With Remote MCP, you get a download link when the video is ready.

## Example: Generate a Video from Two Photos

In this example, we’ll turn two photos of a cup into a five-second video. The camera will move from a front view of the cup to a side view. We’ll start by creating a Crynux AS project, connect it to ChatGPT Desktop using the Auto setup prompt, and generate a video from the two photos.

### Step 1. Sign In to Crynux AS

{% hint style="info" %}
**You get enough free Credits to start generating videos and images as soon as you sign up.** All you need is an Ethereum-compatible wallet, and it can be empty.
{% endhint %}

Open [Crynux AS](https://crynux-as.xyz) and click **Connect** in the top-right corner.

![The Crynux AS homepage with the Connect button in the top-right corner.](../.gitbook/assets/crynux-as-before-connect.jpg)

In the **Connect wallet** dialog, click **Connect**, choose your wallet, and confirm the sign-in request in your wallet. **This step is only to verify your identity. You won't be charged, and no money will be transferred from your wallet.** Crynux AS creates your account the first time you sign in.

![The Connect wallet dialog in Crynux AS.](../.gitbook/assets/crynux-as-connect-wallet.jpg)

### Step 2. Create a Project

Open **Projects** and click **Create project**. Enter `Cup video` as the project name.

![The Create project dialog with Cup video entered as the project name.](../.gitbook/assets/crynux-as-create-project.jpg)

Click **Create**. A window opens with your new API key. Leave it open for the next step.

![The API key dialog after project creation, with the key obscured.](../.gitbook/assets/crynux-as-project-created.jpg)

### Step 3. Copy the Auto Setup Prompt

Save the **API key** somewhere private. It works like a password for your project, and Crynux AS only shows it in full once.

In the same window, find **A quick option: use in your AI client via MCP**. Open **Auto** and click **Copy prompt**. The prompt includes your project API key, so paste it only into the AI client you want to connect.

If you’ve already closed the window, open the project’s MCP setup panel and copy the **Auto** prompt there. The assistant will ask for the API key you saved. If you can’t find it, choose **Reset API Key** in the project and save the new key. Existing connections will need the new key too.

### Step 4. Connect Crynux AS in ChatGPT Desktop

Open the ChatGPT desktop app and start a new conversation from the home screen. Paste the Auto setup prompt and send it.

Once ChatGPT confirms the connection, continue to the next step.

![An example of a completed Crynux AS setup. The API key is partially obscured.](../.gitbook/assets/codex-as-mcp-auto-setup.png)

### Step 5. Choose the First and Last Frames

Save the two sample photos below as `front.png` and `side.png`. The front view is the first frame, and the view from the right is the last frame.

| First frame | Last frame |
| --- | --- |
| ![Front view of the cup](../.gitbook/assets/cup-video/front-preview.jpg) | ![View of the cup from the right](../.gitbook/assets/cup-video/side-preview.jpg) |
| [Save front.png](../.gitbook/assets/cup-video/front.png) | [Save side.png](../.gitbook/assets/cup-video/side.png) |

You can also take your own photos. Keep the cup in place and move the camera to the right for the second photo. Keep the lighting and the size of the cup in the frame as consistent as possible.

### Step 6. Ask ChatGPT to Generate the Video

Attach both photos in the conversation where the Crynux AS connection is available, then send this message.

> Use Crynux AS to make a five-second video. Start with front.png and end with side.png. Move the camera slowly and smoothly around the cup to the right. Keep the cup still and the lighting consistent. Give me the download link when the video is ready.

This example requires a chat that can pass both images to the Crynux AS tool. If ChatGPT asks for permission to call Crynux AS, review the request and confirm it to continue.

![A five-second video generated from the two cup photos, with the MP4 download link in the conversation.](../.gitbook/assets/crynux-as-mcp-video-generation.png)

### Step 7. Download and Play the Video

Use the link ChatGPT returns to download and play the video.

![The finished five-second video showing the camera moving from the front of the cup toward its right side.](../.gitbook/assets/cup-video/cup-video.gif)

If the video is taking longer than expected or the task has failed, ask ChatGPT to check the task status and explain any failure. A low Cost Level can keep a task in the queue until it times out. If ChatGPT reports a queue timeout, review your [Cost Level](#cost-level) before retrying.

## Cost Level

A whole video on Crynux AS can cost as little as **1 Credit (about $0.00067 at the current price)**. That's **less than 1%** of the lowest price below for a comparable Wan 2.1 video.

| Service | Example | Price per video |
| --- | --- | ---: |
| Crynux AS | Wan 2.1 first and last frame, about 5 seconds at 480p | **$0.00067** |
| fal | Wan 2.1 first and last frame, about 5 seconds at 480p | $0.20 |
| WaveSpeedAI | Wan 2.1 first and last frame, 5 seconds at 480p | $0.30 |
| Runway | Gen-4 Turbo, 5 seconds | $0.25 |
| Replicate | Wan 2.1 image to video, 5 seconds at 480p | $0.45 |

Crynux can offer prices this low because it uses spare GPU capacity and the price per video is flexible. The network queues video jobs and gives higher-priced jobs priority. When the queue is empty and a GPU is free, your video can start even at the lowest price.

When many videos are already in the queue, a low-priced job may take longer to start. You can control that trade-off with **Cost Level**. A higher Cost Level costs more and moves your video ahead of lower-priced jobs. A lower Cost Level saves Credits if you can wait.

Use the same chat to ask your AI assistant to check your current Cost Level, see how busy the queue is, and recommend a setting based on where you want your video to sit in the queue. It can tell you how many Credits the video would cost before you submit it and update your project's Cost Level when you ask.

## Supported Models and Video Generation Modes

Crynux AS can run compatible open-source video models from Hugging Face. Examples include **Wan 2.1** for first-and-last-frame video, **Wan 2.2** for generating video from text or images, and **MiniMax H3** for generating video with sound.

### Loaded Models

Ask your AI assistant to list the video models currently loaded on Crynux. The MCP model list shows configurations that have run successfully on the network and whether nodes already have the required files. Choosing a configuration that nodes have already downloaded can shorten the wait because they can skip the download.

If you want to try a model outside the list, give your AI assistant its Hugging Face link. You can try it if it works with the Crynux video runner and fits on a GPU available on the network. The first task can take longer while nodes download the model files.

### Video Generation Modes

The available [video generation modes](execute-tasks/video-generation.md) depend on the model. Tell your AI assistant what you want to make and give it the inputs you have. It can help pick a model and mode.

| Mode | Example |
| --- | --- |
| Text-to-Video (T2V) | Generate a video of a boat sailing across a lake at sunset. |
| Image-to-Video (I2V) | Animate the water and clouds in a landscape photo. |
| First-Last-Frame-to-Video (FLF2V) | Use two photos as the first and last frames of a camera movement. |
| Keyframe-Anchored Generation | Use a sequence of images to control the scene at specific frames. |
| Reference-to-Video (R2V) | Use a product photo as a reference to show the product in a new setting. |
| Video-to-Video (V2V) | Change the style of an existing video or edit a masked area. |
| Character Animation | Animate a character using the motion in a driving video. |
| Audio-Conditioned Video (A2V) | Animate a portrait using a speech recording. |

Some models also support LoRA weights or audio generation. You can ask the AI assistant to check which models support a particular feature before submitting a task.

## Other MCP Tools

The Crynux AS MCP server also supports [Image Generation and Image Edit](openai-compatible-image-api.md), [LLM inference](how-to-run-llm-using-crynux-network/README.md) and batch operations. You can use these tools in the same conversation. For example, you can generate an image and use it as the input for a video:

> Use Crynux AS to generate a photo of a white ceramic cup on a wooden table by a window. Show me the image before generating the video.

> Use this image to generate a video. Keep the camera still and let the morning sunlight move slowly across the table.

You can also ask the AI assistant to run an LLM task, retrieve the generated text, submit up to 100 tasks in a batch, check their status or cancel pending tasks. The local MCP server can save images, videos and LLM results to disk.

## Other MCP Setup Options

There are two ways to connect your AI app to Crynux AS. Choose based on what your app supports and whether you want it to save the finished files directly to your computer.

**Remote MCP.** Connect your AI app using the cloud MCP URL provided by Crynux AS. You do not need to install anything on your computer. For example, Claude Connectors can connect this way. When an image or video is ready, the assistant can give you a download link.

**Local MCP.** Crynux AS provides a ready-to-use MCP package. Your AI app downloads it and runs it on your computer to connect to Crynux AS. The program can save finished files directly to a folder you choose, including the results of several tasks at once. This setup is called **stdio**. It requires an AI app that can run local MCP programs and Node.js 18 or later with `npx`.

Both options generate your videos on the Crynux Network. You can paste the setup prompt from the example into your AI app and ask which option it supports or tell it which one to set up.
