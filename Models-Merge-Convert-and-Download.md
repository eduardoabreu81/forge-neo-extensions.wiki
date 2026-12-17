# 📦 Models: Merge, Convert & Download

Merge checkpoints, change their precision, and find, download and organize models.

> 🟢 Every extension on this page runs on Forge Neo · *classic* = from the original A1111 index, verified on Forge Neo

## Merge & convert

| Extension | What it does | Author |
| --- | --- | --- |
| [SuperMerger](https://github.com/hako-mikan/sd-webui-supermerger) · *classic* | Merge and try the result without saving it, XY merges, LoRA extraction and block weights. | hako-mikan |
| [SuperMerger (ForgeNeo Anima)](https://github.com/kiygskr/sd-webui-supermerger-forgeneo-anima) | SuperMerger with Forge Neo and Anima support. | kiygskr |
| [SuperMerger ForgeNeo Anima, aiai-r fork](https://github.com/aiai-r/sd-webui-supermerger-forgeneo-anima) | A fork of the one above. | aiai-r |
| [Merge Studio](https://github.com/eduardoabreu81/sd-webui-merge-studio) | One tab to merge checkpoints, convert precision, bake LoRAs and VAEs, read metadata, save recipes and repair quantization metadata. Works on the quantized models Forge Neo loads, not only FP16 and BF16, and writes FP8, MXFP8, INT8 and INT8 ConvRot, NVFP4, W4A8 and W6A8, keeping at full precision the same layers as the official builds of the newer models. Also runs on reForge, where it writes the diffusion model only. [Guide](https://github.com/eduardoabreu81/sd-webui-merge-studio/wiki) | eduardoabreu81 |
| [Runtime Merger Neo Anima](https://github.com/darkninjavn/sd-webui-runtime-merger-neo-Anima) | Preview a block-weighted merge before you save it. Anima models only. | darkninjavn |
| [Forge Neo Converter](https://github.com/abzaloff/forge-neo-converter) | Converts diffusion models and text encoders between precision and quantization formats, right from the UI. | abzaloff |
| [Forge Neo Model Converter](https://github.com/AMGarkin/sd-webui-forge-neo-model-converter) | Shrinks diffusion models and text encoders to FP8, INT8, INT8 or INT4 ConvRot, W4A8, W6A8, NVFP4 or MXFP8, from a local file or straight from a Hugging Face repository. Balanced and Thorough modes spend extra time on scale search and learned rounding for better 4-bit results. [Guide](https://github.com/AMGarkin/sd-webui-forge-neo-model-converter/blob/main/docs/USER_GUIDE.md) | AMGarkin |

## Browse & download

| Extension | What it does | Author |
| --- | --- | --- |
| [Civitai Browser Plus NEO](https://github.com/masterofobzene/sd-civitai-browser-plus-NEO) | Civitai inside the WebUI: download, delete, check for updates, list and tag installed models, faster multi-threaded downloads. | masterofobzene |
| [Civitai Browser Neo](https://github.com/eduardoabreu81/sd-civitai-browser-neo) | Civitai Browser Plus rebuilt from the ground up for Forge Neo: automatic organization of downloads, a disk usage dashboard, creator management and the latest model families, such as FLUX and Wan. [Guide](https://github.com/eduardoabreu81/sd-civitai-browser-neo/wiki) | eduardoabreu81 |
| [CivBrowser](https://github.com/SignalFlagZ/sd-webui-civbrowser) · *classic* | Search and download Civitai models in several tabs, save model information and send example settings to txt2img. | SignalFlagZ |
| [SD Hub](https://github.com/gutris1/sd-hub) · *classic* | Download files from many sources one by one or in batch, upload to Hugging Face, and pack or unpack archives. | gutris1 |
| [Civitai Model Info](https://github.com/ukr8b3g-cmyk/Forge-Neo-Civitai-Model-Info) | A Model Browser tab that searches Civitai, Hugging Face, CivArchive and OpenModelDB, and downloads a chosen version with its cover and a metadata file holding the trigger words and example generation data. A Model info button on local model cards shows the saved examples and copies or sends their prompts to txt2img and img2img. English and Japanese. | ukr8b3g-cmyk |
| [Models Info (Neo)](https://github.com/Squibeel/models-info) | Fetches previews, trigger words and base model tags for checkpoints and LoRAs, filters the cards by base model and sorts new LoRAs into subfolders. | Squibeel |

## Online generation

| Extension | What it does | Author |
| --- | --- | --- |
| [NAI API](https://github.com/Metachs/sdwebui-nai-api) | Generate with NovelAI from inside the WebUI: txt2img, img2img and inpainting. Needs a paid NovelAI account. | Metachs |

---

**See also:** [Model Engines](Model-Engines) for new models that Forge Neo doesn't run on its own yet.
