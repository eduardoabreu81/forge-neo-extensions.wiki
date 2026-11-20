# 🚀 Model Engines

New models that Forge Neo doesn't run on its own yet, and extras for two that it does. Each extension works with the checkpoint list, preset and Generate button you already know.

They need an up-to-date Forge Neo. On an older version they stay disabled and say so in the console, and Forge Neo keeps working as usual.

## Models Forge Neo doesn't run yet

| Extension | What it does | Author |
| --- | --- | --- |
| [FIBO 2 for Forge Neo](https://github.com/eduardoabreu81/fibo2-forge-neo) | Bria's FIBO 2.0 Dev and Edit Turbo: structured JSON captions, text rendering, edits in img2img and inpaint, INT8 and GGUF. | eduardoabreu81 |
| [Iris-3B for Forge Neo](https://github.com/eduardoabreu81/iris-3b-forge-neo) | An image model that paints every pixel directly, with no VAE. [Guide](https://github.com/eduardoabreu81/iris-3b-forge-neo/wiki) | eduardoabreu81 |
| [MiniMax H3 for Forge Neo](https://github.com/eduardoabreu81/minimax-h3-forge-neo) | Videos with sound: describe the scene and its sounds, start from a first or last frame, add reference pictures, videos and sounds, or control the motion. Work in progress, and it runs on a 16 GB card with 32 GB of RAM. [Guide](https://github.com/eduardoabreu81/minimax-h3-forge-neo/wiki) | eduardoabreu81 |
| [Idol for Forge Neo](https://github.com/eduardoabreu81/idol-forge-neo) | Turns one picture into a 3D Gaussian splat, with Idol Turbo, `.ply`, `.spz` and `.glb` export and a 3D viewer. [Guide](https://github.com/eduardoabreu81/idol-forge-neo/wiki) | eduardoabreu81 |

## Extras for models Forge Neo already runs

Forge Neo runs **Qwen-Image 2.1** and **MOSS-Image** by itself, so you don't need an extension to use them. These two stay in the index for what they add on top of the built-in support.

| Extension | What it adds to the built-in support | Author |
| --- | --- | --- |
| [Qwen-Image 2.1 for Forge Neo](https://github.com/eduardoabreu81/qwen2.1-forge-neo) | The Viggle Turbo and Qwen Base schedules, Remove VAE grid, a Transparent background checkbox, edits that really change a picture made with the same seed, faster fp16 generation and VAE decoding on cards without bf16 (RTX 20xx, GTX 16xx), and tiled VAE decoding that doesn't crash at the end. When Forge Neo loads the model, the extension leaves it to Forge Neo and keeps only these extras. [Guide](https://github.com/eduardoabreu81/qwen2.1-forge-neo/wiki) | eduardoabreu81 |
| [MOSS-Image for Forge Neo](https://github.com/eduardoabreu81/moss-image-forge-neo) | A LoRA tagged inside a box of a layout acts only in that box, so two people in one picture can each get their own LoRA. This works with Forge Neo's built-in MOSS-Image too. The extension can also run the model itself, chosen in **Settings → MOSS-Image → Backend**, with its own reference settings for image editing. | eduardoabreu81 |

---

**See also:** [Regional Boxes](Composition-Reference-and-Editing#regions--layout) to draw layouts for Qwen-Image 2.1 and MOSS-Image.
