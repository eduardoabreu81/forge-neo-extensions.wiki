# 🚀 Model Engines

New image, video and 3D models that Forge Neo doesn't run on its own yet, extras for two that it does, and hosted models in the cloud. Each extension works with the checkpoint list, preset and Generate button you already know.

They need an up-to-date Forge Neo. On an older version they stay disabled and say so in the console, and Forge Neo keeps working as usual.

## Models Forge Neo doesn't run yet

| Extension | What it does | Author |
| --- | --- | --- |
| [FLUX 3 Image for Forge Neo](https://github.com/eduardoabreu81/flux3-image-forge-neo) | Black Forest Labs' FLUX 3 Image Klein: text-to-image, editing with up to 10 reference pictures, and layouts and edits by boxes. INT8 files for 8 GB cards, NVFP4 for RTX 50. [Guide](https://github.com/eduardoabreu81/flux3-image-forge-neo/wiki) | eduardoabreu81 |
| [FIBO 2 for Forge Neo](https://github.com/eduardoabreu81/fibo2-forge-neo) | Bria's FIBO 2.0 Dev and Edit Turbo: structured JSON captions, text rendering, edits in img2img and inpaint, INT8 and GGUF. | eduardoabreu81 |
| [Iris-3B for Forge Neo](https://github.com/eduardoabreu81/iris-3b-forge-neo) | An image model that paints every pixel directly, with no VAE, plus 4× restoration, depth maps and 4-step turbo images. Also runs on reForge. [Guide](https://github.com/eduardoabreu81/iris-3b-forge-neo/wiki) | eduardoabreu81 |
| [Iris-Z for Forge Neo](https://github.com/eduardoabreu81/iris-z-forge-neo) | One model, built on FLUX.2 [klein] 9B, that paints pictures, reads their depth and repaints a scene from a depth map. Uses the same text encoder and VAE as Klein 9B. Also runs on reForge. [Guide](https://github.com/eduardoabreu81/iris-z-forge-neo/wiki) | eduardoabreu81 |
| [P-JiT 21K for Forge Neo](https://github.com/eduardoabreu81/pjit-21k-forge-neo) | Linum's small model that draws directly in pixels, with no VAE: about 30 seconds a picture on an 8 GB card. Experimental, and it can't write text. Also runs on reForge. [Guide](https://github.com/eduardoabreu81/pjit-21k-forge-neo/wiki) | eduardoabreu81 |
| [Ming-Image for Forge Neo](https://github.com/eduardoabreu81/ming-image-forge-neo) | inclusionAI's Ming-Image 0.2 Design: posters and designs with sharp text, layouts written as JSON layers with exact colors, edits from a reference picture, transparent PNGs, and a picture split into RGBA layers with the Layer checkpoint. bf16, INT8 and W4A8 files. [Guide](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki) | eduardoabreu81 |
| [SenseNova-U1.6 for Forge Neo](https://github.com/eduardoabreu81/sensenova-forge-neo) | SenseNova-U1.6, an 8B model that draws directly in pixels: one checkpoint file, with no separate text encoder and no VAE. Text-to-image, edits from reference pictures, a think mode, turbo LoRAs, and INT8, FP8 and GGUF checkpoints. [Guide](https://github.com/eduardoabreu81/sensenova-forge-neo/wiki) | eduardoabreu81 |
| [Ideogram for Forge Neo](https://github.com/eduardoabreu81/ideogram-forge-neo) | Ideogram 4 and Ideogram 4.6 dev: posters, signs and covers with sharp text, layouts as JSON captions with boxes, edits from one sentence that keep every untouched pixel, several pictures combined, a local Magic Prompt that turns a short idea into a full caption, Ideogram 4's own guidance, and a LoRA kept to one box. INT8, GGUF and W4A8 files. [Guide](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki) | eduardoabreu81 |
| [LTX Video for Forge Neo](https://github.com/eduardoabreu81/ltx-video-forge-neo) | Videos with sound with LTX-2.5, LTX-2.3 and LTX-2: from text or from a first and last frame, with a two-stage mode that is sharper and faster. Work in progress. [Guide](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki) | eduardoabreu81 |
| [MiniMax H3 for Forge Neo](https://github.com/eduardoabreu81/minimax-h3-forge-neo) | Videos with sound: describe the scene and its sounds, start from a first or last frame, add reference pictures, videos and sounds, control the motion, or redraw part of a video. Still images and edits too, with MiniMax-H3-Image and P-H3-Image. On reForge it adds what reForge's own H3 lacks. Work in progress, and it runs on a 16 GB card with 32 GB of RAM. [Guide](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki) | eduardoabreu81 |
| [PAN 2 for Forge Neo](https://github.com/eduardoabreu81/pan2-forge-neo) | Videos of up to 20 seconds with PAN 2, the world model by MBZUAI, from text or from a first frame, with the structured scene descriptions it was trained on. A 29-billion-parameter model: plan for a large card and plenty of RAM. Work in progress. [Guide](https://github.com/eduardoabreu81/pan2-forge-neo/wiki) | eduardoabreu81 |
| [Idol for Forge Neo](https://github.com/eduardoabreu81/idol-forge-neo) | Turns one picture into a 3D Gaussian splat, with Idol Turbo, `.ply`, `.spz` and `.glb` export and a 3D viewer. Also runs on reForge, in a tab of its own. [Guide](https://github.com/eduardoabreu81/idol-forge-neo/wiki) | eduardoabreu81 |

## Hosted models in the cloud

| Extension | What it does | Author |
| --- | --- | --- |
| [Cloud API](https://github.com/eduardoabreu81/sd-cloud-api) | Generates in txt2img and img2img with hosted models instead of your GPU: fal, WaveSpeed, Replicate, OpenRouter, Google AI Studio, OpenAI, Civitai (community checkpoints and LoRAs, paid with Buzz) and NovelAI. Images and videos, a cost check before each run, keys in the system keychain. Needs your own key and credit with each provider. Also runs on reForge. [Guide](https://github.com/eduardoabreu81/sd-cloud-api/wiki) | eduardoabreu81 |

## Extras for models Forge Neo already runs

Forge Neo runs **Qwen-Image 2.1** and **MOSS-Image** by itself, so you don't need an extension to use them. These two stay in the index for what they add on top of the built-in support.

| Extension | What it adds to the built-in support | Author |
| --- | --- | --- |
| [Qwen-Image 2.1 for Forge Neo](https://github.com/eduardoabreu81/qwen2.1-forge-neo) | The Viggle Turbo and Qwen Base schedules, Remove VAE grid, a Transparent background checkbox, edits that really change a picture made with the same seed, faster fp16 generation and VAE decoding on cards without bf16 (RTX 20xx, GTX 16xx), and tiled VAE decoding that doesn't crash at the end. When Forge Neo loads the model, the extension leaves it to Forge Neo and keeps only these extras. [Guide](https://github.com/eduardoabreu81/qwen2.1-forge-neo/wiki) | eduardoabreu81 |
| [MOSS-Image for Forge Neo](https://github.com/eduardoabreu81/moss-image-forge-neo) | A LoRA tagged inside a box of a layout acts only in that box, so two people in one picture can each get their own LoRA, also with Forge Neo's built-in MOSS-Image. The **+ LoRA** button of [Regional Boxes](Composition-Reference-and-Editing#regions--layout) is the easiest way to place it, and a layout typed by hand works too. The extension can also run the model itself, chosen in **Settings → MOSS-Image → Backend**, with its own reference settings for image editing. | eduardoabreu81 |

---

**See also:** [Regional Boxes](Composition-Reference-and-Editing#regions--layout) to draw layouts for Qwen-Image 2.1 and MOSS-Image.
