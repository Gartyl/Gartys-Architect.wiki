# ⚙️ 4. Admin Panel, Engine Management, and VRAM Control

The Administration Panel is the engine room of Garty's Architect. From here, you connect your local physical files with the graphical interface, define the prompt engineering rules for each model, control how VRAM memory is released between Ollama and ComfyUI, live-edit translations, and update the platform.

---

## 4.1. ⬇️ Integrated Direct Downloader (Civitai API)

To save you the manual process of downloading heavy files in your browser and moving them between folders, Garty's Architect includes a direct download client connected to Civitai with a real-time progress bar.

> 📌 **Prerequisite:** Make sure you have entered your Civitai `API_KEY` inside your `config.php` file to authorize downloads for models that require login.

### How does intelligent download routing work?

1. Enter the Visual Name you want to give the model, paste the Civitai download URL, and select the Destination Category.
2. The system will connect to Civitai, displaying the live download percentage, and save the `.safetensors` file directly into the corresponding subfolder of your ComfyUI installation (`COMFY_MODELS_DIR`):
   * `ckpt_sdxl` / `ckpt_sd15` $\rightarrow$ Saved in `/models/checkpoints/` and automatically registered in the database as Checkpoints.
   * `unet_flux` / `unet_video` $\rightarrow$ Saved in `/models/unet/`, registered in the database with the `unet/` prefix, and automatically checks the *Is Unbundled* box so the orchestrator knows to load it as a pure UNET.
   * `lora_sdxl` / `lora_flux` / `lora_sd15` / `lora_video` $\rightarrow$ Downloaded directly to `/models/loras/` and instantly available in the LoRA selectors without cluttering the main model list.

---

## 4.2. 🧠 Advanced AI Engines Management («AI Engines» Tab)

Since Garty's Architect is 100% agnostic and features **intelligent automatic fallbacks**, the platform works perfectly right out of the box without requiring you to fill out practically anything manually. Text Encoders, VAEs, etc., use the architecture's default values in the vast majority of cases, so configuring them explicitly is rarely necessary. Similarly, advanced architect rules are optional thanks to the existence of **modular Prompts specific to each architecture type** (`SDXL`, `DiT`, etc.).

When creating or editing a model, you have a set of advanced parameters that fully automate the application's behavior:

### 1. Identification, Automatic Hash, and Interface (*Unbundled*, VAE, and Text Encoders)
* **Visual Name and File Name:**
  * For ComfyUI, write the exact filename including its extension (e.g., `juggernautXL_v9.safetensors` or `minimax_h3_q4_k_m.gguf`). If it is inside a `unet` subfolder, indicate it (e.g., `unet/flux1-dev.safetensors`).
  * For Ollama, write the exact tag returned by the `ollama list` command (e.g., `qwen2.5-vl:7b` or `deepseek-r1:14b`).
* **Engine and Category (System Role):**
  * Define whether it belongs to `ollama` (`LLM`, `SYS_LLM`, `SYS_VISION`) or `comfyui` (`Checkpoints`, `Flux / DiT`, `Video`, `SYS_REFINER`).
* **«Unbundled (UNET)» Checkbox:**
  * *When is it necessary?* After thorough platform testing, this switch is rarely needed for modern models since the system natively detects the structure. It is strictly reserved for very specific architectures or custom compilations that require manually separating the UNET from encoding components.
* **Civitai Hash (Auto-Detection and Manual Mode):**
  * By default, the system internally calculates the file's hash on disk automatically. However, if you are using an **alternative or recompiled build** of the model (whose binary or header differs from the official one on Civitai), you can manually enter and overwrite the hash in this field to ensure proper record recognition.
* **Required VAE and Text Encoders Fields:**
  * Optional. They allow you to specify a specific VAE file or text encoders only if you want to override the architecture's default behavior.

### 2. Factory Settings and Video Chunk Frame Control (`Max Frames`)
You can define optimal rendering values and temporary memory management for each model:
* **Default Steps, Default CFG, Default Sampler, Default Scheduler, and Default Denoise:**
  * Configure default values when selecting the model in the Graphical Studio.
* **Video Chunk Frame Limit (`limites_frames`):**
  * Allows you to customize the maximum size of each frame block per chunk, tailored to each model and resolution (*SD / HD / FHD*). Thanks to the **automatic fallback** system, if you leave this field blank, Garty's Architect will intelligently apply the optimal safe chunks based on the engine's VRAM and architecture without requiring complex manual tuning.

### 3. Model-Specific Intelligence (Tags, Architect Rules, and Fixed Negative)
Thanks to integrated modular prompts, manual configuration here is completely optional:
* **Usage Tags (`tags_uso`):** Keywords for the Auto-Architect to select the ideal model.
* **Architect Rules (`reglas_arquitecto`):** Prompt engineering instructions exclusive to the selected model.
* **Default Negative Prompt (`default_negative`):** Overrides any LLM suggestion by applying a fixed negative prompt.

---

## 4.3. 🔋 Intelligent VRAM Management (`keep_alive`)

One of the biggest challenges when working with local AI on a single GPU is that Ollama and ComfyUI compete for the same video memory (VRAM). Garty's Architect solves this via the **Keep Alive** parameter in your Ollama model profiles:

| Keep Alive Value | Behavior in VRAM Memory | When to Use It? |
| :--- | :--- | :--- |
| **0 (Immediate Unload)** | As soon as Ollama finishes writing the prompt, it ejects the model from VRAM instantly (0 seconds), leaving 100% of your graphics card free for ComfyUI to render images, videos, or audio without Out of Memory errors. | Recommended for `SYS_LLM` and `SYS_VISION` models when you are about to generate heavy images, videos, or audio in ComfyUI. |
| **5 or 10m (Temporary)** | Keeps the model loaded in VRAM for 5 or 10 minutes after the last question so it responds instantly in a conversation, then unloads it if idle. | Ideal for your Main Chat models (default value in `[CHAT]` mode). |
| **-1 (Permanent)** | Pins the model in VRAM indefinitely until you shut down your computer or close Ollama. | Only if you have a GPU with massive VRAM (24GB+) or are running an ultralight 1B–3B parameter model. |

---

## 4.4. 🗑️ Dual-Layer Deletion (With Windows Recycle Bin Protection)

When you delete a model from the AI Engines table, the system lets you choose between two deletion levels:

1. **Logical Deletion (Database Only):** Unlinks the model from Garty's Architect interface while leaving the `.safetensors` file intact on your hard drive in case you still use it separately in ComfyUI.
2. **Full Physical Deletion («Also delete from hard drive» checkbox):**
   * *If it's an Ollama model:* Garty's Architect automatically connects to Ollama's internal API (`DELETE /api/delete`) and purges blob files from disk to free up gigabytes instantly.
   * *If it's a ComfyUI model:* Instead of aggressively destroying the file irreversibly, Garty's Architect triggers a native PowerShell command (`SendToRecycleBin`) that sends the `.safetensors` file to the Windows Recycle Bin. This frees up space or cleans your catalog with the peace of mind that you can restore it if you picked the wrong model.

---

## 4.5. 🎭 Prompts Manager, System Rules, and Personalities

In the **Prompts & Personalities** tab, you have full access to the master table (`personalidades_prompts`) governing the linguistic behavior of the entire application:

* **Manageable Prompt Types:**
  * `core_architect` (Base Rules): The JSON core of the Prompt Architect.
  * `estilo_sd15`, `estilo_sdxl`, `estilo_flux`, `estilo_video`: Stylistic guidelines for each generation family.
  * `sys_prompt_chat` (Direct Chat System) and `chat_default` (Default Assistant): Base prompts for each active language.
  * `chat_personality` (Chat Personalities): Custom specialists (Engineer, OCR Analyst, Film Director, etc.).
  * `seed_video`: Movement templates and cinematographic dynamics for video.
* **Quick Actions:** You can Toggle any prompt on/off without deleting it, adjust its **JSON Parameters** (such as `{"temperature": 0.2}`), or use the **Duplicate (Copy)** button to experiment with variations of a system prompt while keeping a deactivated backup.

---

## 4.6. 🌍 Hot Language Editor (Codeless Localization)

Garty's Architect is natively multilingual and stores its dictionaries inside the `/lang/` folder along with their metadata in `idiomas_meta.json`.

From the **Languages** tab (exclusive to the Administrator role):
* **Real-Time Editing:** Select any installed language (`es`, `en`, `ca`, etc.) to load its complete dictionary into the built-in editor. You can change any text, button, or error message and save instantly (the system includes a safety validator preventing saves if the `<?php` header is accidentally deleted).
* **Creating New Languages:** Want to translate the interface into French (`fr`), German (`de`), or Italian (`it`)? Simply enter the 2-letter ISO code, the readable language name, paste the translated structure, and the new language will automatically appear in the top selector across the entire app.

---

## 4.7. 🔄 Armored Automatic Updater (GitHub OTA Updater)

To ensure you never have to reinstall the program or lose your settings when a new version comes out:

1. **Silent Check (`check_update`):** Upon startup, the system queries the official GitHub repository's `version.json` file with an ultra-fast timeout (3 seconds, to avoid slowing down offline setups) and compares it with your local version (`APP_VERSION`).
2. **1-Click Update with Protection Blacklist:**
   * When a new version is available and you click *Update*, the engine downloads the official `.zip` package and updates all modules, scripts, and interfaces while strictly skipping your personal files and folders:
     * 🛡️ **Untouchable Files:** `config.php`, `database.sqlite`, `ia_prompts.sqlite`, and `ia_prompts.db`.
     * 🛡️ **Protected User Folders:** `/data/` (your database), `/galeria/` (all your images, videos, and audio), and `/voces/` (your voice cloning samples).