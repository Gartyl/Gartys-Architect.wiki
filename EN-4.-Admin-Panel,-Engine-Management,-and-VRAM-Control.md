# ⚙️ 4. Admin Panel, Engine Management, and VRAM Control

The Admin Panel is Garty's Architect's machine room. From here you connect your physical local files with the graphic interface, define each model's prompt engineering rules, control how VRAM memory is freed between Ollama and ComfyUI, edit live translations, and update the platform.

---

## 4.1. ⬇️ Integrated Direct Downloader (Civitai API)

To save you the manual process of downloading heavy files in the browser and moving them between folders, Garty's Architect incorporates a direct download client connected to Civitai with a real-time progress bar.

> 📌 **Prerequisite:** Make sure you have entered your Civitai `API_KEY` inside your `config.php` file to authorize downloads of models requiring login.

### How does smart download routing work?
1. Enter the Visual Name you want to identify the model with, paste the Civitai download URL, and select the Destination Category.
2. The system will connect to Civitai displaying the live download percentage and save the `.safetensors` file directly inside the corresponding subfolder of your ComfyUI installation (`COMFY_MODELS_DIR`):
   * `ckpt_sdxl` / `ckpt_sd15` $\rightarrow$ Saved in `/models/checkpoints/` and automatically registered in the database as *Checkpoints*.
   * `unet_flux` / `unet_video` $\rightarrow$ Saved in `/models/unet/`, registered in the database prefixing `unet/`, and automatically checks the *Is Unbundled* box so the orchestrator knows to load it as pure UNET.
   * `lora_sdxl` / `lora_flux` / `lora_sd15` / `lora_video` $\rightarrow$ Downloaded directly to `/models/loras/` and instantly available in LoRA selectors without cluttering the main model list.

---

## 4.2. 🧠 Advanced AI Engine Management («AI Engines» Tab)

Since Garty's Architect is 100% agnostic, from this tab you can register, edit, turn on/off (*Active*), or delete any Ollama or ComfyUI model residing on your hard drive.

When creating or editing a model, you have a set of advanced parameters that completely automate application behavior:

### 1. Identification and Architecture (*Unbundled*, VAE, and Text Encoders)
* **Visual Name and File Name:**
  * For ComfyUI, type the exact file name including extension (e.g., `juggernautXL_v9.safetensors` or `minimax_h3_q4_k_m.gguf`). If it's inside a `unet` subfolder, indicate it (e.g., `unet/flux1-dev.safetensors`).
  * For Ollama, type the exact tag returned by the `ollama list` command (e.g., `qwen2.5-vl:7b` or `deepseek-r1:14b`).
* **Engine and Category (System Role):**
  * Define whether it belongs to `ollama` (`LLM`, `SYS_LLM`, `SYS_VISION`) or `comfyui` (`Checkpoints`, `Flux / DiT`, `Video`, `SYS_REFINER`).
* **«Dismembered Model (Unbundled / UNET)» Checkbox:**
  * *Unchecked (0):* For classic all-in-one checkpoints (SD 1.5 or SDXL) packing model, CLIP, and VAE into a single file.
  * *Checked (1):* Mandatory for modern transformer diffusion architectures (Flux, Chroma, Z-Image, Qwen-Image, Anima, Wan, Hunyuan, MiniMax). By activating it, you instruct Garty's Architect to build the workflow separating the weight loader (`UNETLoader` or `UnetLoaderGGUF`) from text encoders and VAE.
* **Required VAE and Text Encoders Fields:**
  * Allow specifying which exact VAE file (e.g., `ae.safetensors`) and text encoders (e.g., `t5xxl_fp8_e4m3fn.safetensors`, `clip_l.safetensors`) that specific model needs. This lets you coexist with multiple distinct DiT architectures without manual rewiring.

### 2. Model Factory Settings (Interface Auto-configuration)
You can define optimal rendering values for each model:
* **Default Steps, Default CFG, Default Sampler, Default Scheduler, and Default Denoise:**
  * If you fill out these fields in a model's profile, every time you pick it in the Graphic Studio the interface will automatically switch its controls to these exact values (for instance, setting CFG 1.0 and `euler` + `simple` automatically when choosing Flux, and returning to CFG 6.0 and `dpmpp_2m_sde` + `karras` when switching to an SDXL model). If left blank, the system will respect general on-screen values.

### 3. Model-Specific Intelligence (Tags, Architect Rules, and Fixed Negative)
This is where you endow each graphic model with its own "brain":
* **Usage Tags (`tags_uso`):** Comma-separated keywords (e.g., `photorealism, portraits, cinema, detailed skin` or `anime, chibi, 2D illustration, logos`). The Auto-Architect (Magic Wand) reads this field to decide which model in your collection best fits each user request.
* **Architect Rules (`reglas_arquitecto`):**
  * Prompt engineering instructions exclusive to this model. When this model is selected and you use the Architect or `/img` command, this text is injected with top priority under the `[ABSOLUTE DIRECTIVE FOR THIS SPECIFIC MODEL]` label.
  * *Practical example:* If you have a model like Anima Base or Pony that requires starting every prompt with `score_9, score_8_up` and using underscore-free Gelbooru tags, write it here and the LLM will obey that rule solely when generating with that model.
* **Default Negative Prompt (`default_negative`):**
  * God priority. If you write a negative prompt in this box, Garty's Architect will ignore and override any negative prompt the LLM attempts to suggest, always injecting your verified negative. If left empty, the system acts intelligently (emptying negatives in Flux/Video or applying a universal safety negative in SD 1.5/SDXL).

---

## 4.3. 🔋 Smart VRAM Management (`keep_alive`)

One of the biggest issues when working with local AI on a single GPU is that Ollama and ComfyUI compete for the same video memory (VRAM). Garty's Architect solves this via the **Keep Alive** parameter in your Ollama model profiles:

| Keep Alive Value | VRAM Memory Behavior | When to Use It? |
| :--- | :--- | :--- |
| **0 (Instant Unload)** | As soon as Ollama finishes writing the prompt, it ejects the model from VRAM instantly (0 seconds), leaving 100% of your graphics card free for ComfyUI to render images or video without *Out of Memory* errors. | Recommended for `SYS_LLM` and `SYS_VISION` models when you are going to generate heavy images, video, or audio in ComfyUI. |
| **5 or 10m (Temporary)** | Keeps the model loaded in VRAM for 5 or 10 minutes after the last question so it answers instantly in conversation, unloading it afterward if unused. | Ideal for your Main Chat models (this is the default value in `[CHAT]` mode). |
| **-1 (Permanent)** | Pins the model in VRAM indefinitely until you shut down your PC or close Ollama. | Only if you have a massive VRAM GPU (24 GB+) or use an ultra-lightweight 1B–3B parameter model. |

---

## 4.4. 🗑️ Double-Layer Deletion (With Windows Recycle Bin Protection)

When you delete a model from the AI Engines table, the system lets you choose between two deletion levels:

1. **Logical Deletion (Database Only):** Unlinks the model from Garty's Architect interface while leaving the `.safetensors` file intact on your hard drive in case you still use it separately in ComfyUI.
2. **Full Physical Deletion («Delete from hard drive too» checkbox):**
   * *If it's an Ollama model:* Garty's Architect automatically connects to Ollama's internal API (`DELETE /api/delete`) and purges blob files from disk to reclaim gigabytes instantly.
   * *If it's a ComfyUI model:* Instead of aggressively destroying the file irreversibly, Garty's Architect invokes a native PowerShell command (`SendToRecycleBin`) sending the `.safetensors` file to the Windows Recycle Bin. This frees space or cleans your catalog with the peace of mind of restoring it if you picked the wrong model.

---

## 4.5. Prompt Manager, System Rules, and Personalities

In the **Prompts & Personalities** tab, you have full access to the master table (`personalidades_prompts`) governing linguistic behavior across the application:

* **Manageable Prompt Types:**
  * `core_architect` (Base Rules): The JSON core of the Prompt Architect.
  * `estilo_sd15`, `estilo_sdxl`, `estilo_flux`, `estilo_video`: Stylistic guidelines for each generation family.
  * `sys_prompt_chat` (Direct Chat System) and `chat_default` (Default Assistant): Base prompts for each active language.
  * `chat_personality` (Chat Personalities): Your custom specialists (Engineer, OCR Analyst, Film Director, etc.).
  * `seed_video`: Motion and cinematic dynamics templates for video.
* **Quick Functions:** You can toggle any prompt on/off with a switch without deleting it, adjust its **JSON Parameters** (like `{"temperature": 0.2}`), or use the **Duplicate (Copy)** button to experiment with system prompt variations while keeping a deactivated backup copy.

---

## 4.6. 🌍 Hot Language Editor (Codeless Localization)

Garty's Architect is natively multilingual, storing dictionaries in the `/lang/` folder alongside metadata in `idiomas_meta.json`.

From the **Languages** tab (exclusive to Admin role):
* **Real-Time Editing:** Select any installed language (`es`, `en`, `ca`, etc.) to load its complete dictionary into the built-in editor. You can alter text, buttons, or error messages and save instantly (the system includes a security validator preventing saves if the `<?php` header is accidentally deleted).
* **Creating New Languages:** Want to translate the interface to French (`fr`), German (`de`), or Italian (`it`)? Simply enter the 2-letter ISO code, human-readable language name, paste the translated structure, and the new language will automatically appear in the top selector across the application.

---

## 4.7. 🔄 Shielded Automatic Updater (GitHub OTA Updater)

So you never have to reinstall the program or lose configurations when a new version drops:

1. **Silent Check (`check_update`):** On startup, the system queries GitHub's official repository `version.json` with an ultra-fast timeout (3 seconds, to avoid penalizing offline rigs) and compares it with your local version (`APP_VERSION`).
2. **1-Click Update with Protection Blacklist:**
   * When a new version is available and you click *Update*, the engine downloads the official `.zip` package and updates all modules, scripts, and interfaces while strictly skipping your personal files and folders:
     * 🛡️ **Untouchable Files:** `config.php`, `database.sqlite`, `ia_prompts.sqlite`, and `ia_prompts.db`.
     * 🛡️ **Shielded User Folders:** `/data/` (your database), `/galeria/` (all images, videos, and audio), and `/voces/` (voice cloning samples).