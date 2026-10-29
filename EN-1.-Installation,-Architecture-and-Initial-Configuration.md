# 🚀 1. Installation, Architecture and Initial Configuration

Welcome to the official documentation of **Garty's Architect**! This technical guide will take you step-by-step through the installation, connection of local engines, and optimal configuration of your workspace environment.

---

## 1.1. What Exactly is Garty's Architect? (System Philosophy)

Garty's Architect is neither a closed container nor a cloud service; it is a **high-performance local orchestrator** (Frontend + Intelligent Backend).

It acts as the unified command bridge of an audiovisual production and artificial intelligence studio: it manages prompt databases, vector histories, dynamic workflows (*workflows*), audio clips, on-the-fly node injection, and VRAM memory control. To function, it communicates locally with two independent engines that must be running on your computer (or on your local network):

*   🧠 **The Logic Engine (Ollama):** Responsible for conversational reasoning, prompt engineering (Architect Mode), optical document/image analysis (Vision), musical direction (AI Musical Maestro), and vector indexing for semantic searches.
*   🎨 **The Rendering Engine (ComfyUI):** The graphic and acoustic muscle in the background. Garty's Architect builds and modifies *workflows* in JSON format in real-time and injects them into the ComfyUI API to render images, videos, voice clones, and sound effects without you having to touch a single cable or node.

---

## 1.2. System Prerequisites

Before launching Garty's Architect, make sure you have the following components in your operating system (64-bit Windows 10/11 recommended):

1. **Ollama (Active):**
   * Download it from [ollama.com](https://ollama.com).
   * It must be running in the background (llama icon in the system tray) listening on its default port: `11434`.
2. **ComfyUI (Active):**
   * Compatible with both the Windows Standalone Portable version and manual installations.
   * It must be running and listening on its default port: `8188` (e.g., `http://127.0.0.1:8188`).
   * *Crucial for communication:* Make sure to launch it by adding the `--enable-cors-header "*"` parameter to your startup script (`.bat`) to prevent access denied errors (403) from the web interface.
3. **FFmpeg (Recommended for the Audio/Video Studio):**
   * Required for Garty's Architect's internal engine to perform automatic voice sample clipping (4.5s for MiniMax H3), initial silence cleaning, and audio-to-video track merging.
   * *Note:* If you already use video nodes in ComfyUI (like `VideoHelperSuite`), you most likely already have FFmpeg in your Windows environment variables (`PATH`).

---

## 1.3. Download and Portable Deployment

Garty's Architect is 100% portable and autonomous. You do not need to install Python, Apache/XAMPP servers, MySQL databases, or Docker. The application integrates its own preconfigured high-performance server (`FrankenPHP + SQLite3`) governed by a native launcher.

1. Go to the **Releases** section of the official GitHub repository.
2. Download the `.zip` package corresponding to the latest stable version.
3. Extract all contents into a clean path on your hard drive (for example: `C:\GartysArchitect\` or `D:\IA\GartysArchitect\`).
4. ⚠️ **Important regarding Windows permissions:** NEVER unzip the application inside system-protected folders like `C:\Program Files\`, `C:\Program Files (x86)\`, or `C:\Windows\`. The internal engine needs constant read and write permissions to save your SQLite database, your gallery images, voice samples, and automatic updates.

---

## 1.4. Configuring the `config.php` File (Critical Step)

For Garty's Architect to read your catalog of models, LoRAs, VAEs, and ControlNets directly from your current ComfyUI installation without duplicating gigabytes of files on your hard drive, you must link both paths in the configuration file.

1. Open the root folder where you unzipped Garty's Architect.
2. Locate the template file named `config.sample.php`.
3. Make a copy or rename it so that it is named exactly `config.php`.
4. Open it with any text editor (Notepad, Notepad++, VS Code) and review the following fundamental parameters:

```php
// 1. PHYSICAL PATH TO YOUR COMFYUI 'models' FOLDER (Mandatory)
// Allows the manager to download models and send obsolete files to the Windows Recycle Bin.
define('COMFY_MODELS_DIR', 'C:/ComfyUI/models');

// 2. CONNECTION WITH LOCAL ENGINES (Default values)
define('LLM_IP', '127.0.0.1');
define('LLM_PORT', '11434');
define('COMFY_URL', 'http://127.0.0.1:8188');

// 3. CIVITAI API KEY (Optional but highly recommended)
// Required to use the direct downloader for Checkpoints, UNETs, and LoRAs from the Admin Panel.
define('API_KEY', 'YOUR_CIVITAI_API_KEY_HERE');
```

💡 **Pro Tip:** You can use forward slashes (`/`) in the Windows path (e.g., `'G:/ComfyUI/models'`) to avoid escape errors with backslashes (`\`) in PHP. In addition, the `config.php` file is secure: when you update the application using the integrated automatic updater, your `config.php`, your database, and your personal folders will never be overwritten.

---

## 1.5. First Boot, Folder Structure, and Onboarding

### The Launcher (`GartysArchitect.exe`) and Visual Auto-Cleaning
1. Make sure you have Ollama and ComfyUI open.
2. Double-click on `GartysArchitect.exe`.
3. A console window will open that will start the internal FrankenPHP server and, after 2 seconds, will automatically open your web browser at `http://localhost:8000` (do not close the black console window while using the application; closing it shuts down the server safely).

🔒 **Note on automatic file hiding:** Upon first startup, `GartysArchitect.exe` automatically applies the Windows *Hidden* attribute to the engine's internal folders and scripts (`assets`, `includes`, `modulos`, `system`, `procesar.php`, etc.) to protect system integrity and prevent accidental deletions. In your folder you will only see the elements useful to you:
*   `GartysArchitect.exe` (The launcher)
*   `config.php` (Your configuration)
*   `/galeria` (All your generated images, videos, and audios)
*   `/voces` (Your `.wav` samples for voice cloning)
*   `/data` (Your SQLite database and histories)
*   `/workflows` and `/lang` (JSON templates and language packs)

### The Welcome Wizard (Smart Onboarding)
On your first visit, the Onboarding Modal will appear. The system will perform a silent scan (server-to-server ping to prevent browser CORS blocks) checking the status of Ollama and ComfyUI:

*   **Real-Time Detection:** You will see light indicators for both engines. If you forgot to turn one on, you can start it and click the **«Retry»** button, or click **«Skip and enter»** if that day you only want to use one of the two engines (for example, exclusively using Chat with Ollama with ComfyUI turned off).
*   **1-Click Basic Kit Installation (For New Users):**
    If you just installed Ollama and ComfyUI from scratch and don't have models yet, Onboarding offers you two automatic provisioning buttons:
    1. **Install Base Brain (Llama 3 + Embeddings):** Automatically downloads `llama3:latest` in Ollama, registers it in the database with the `SYS_LLM` role and, in addition, installs `nomic-embed-text:latest` in the background to activate the semantic search of your history.
    2. **Install Base Graphic Engine (Juggernaut X SDXL):** Downloads the `Juggernaut_X_SDXL.safetensors` checkpoint directly to your `ComfyUI/models/checkpoints/` folder (using Civitai if you entered your API Key, or a direct HuggingFace mirror if you don't have it yet) and registers it in the interface.
*   **Advanced Users:** If you already have your own collection of models in Ollama and ComfyUI, simply click **«Start Creating!»** to close the wizard (an annual cookie will be saved) and register your models from the Admin Panel.

---

## 1.6. Role Architecture: System Models (`SYS_*`)

One of the greatest strengths of Garty's Architect is that it is 100% model-agnostic: there are no hardcoded model names in the code. You decide which model runs each task based on your VRAM gigabytes.

For automated functions to work in the background, assign these roles when registering your models in the Admin Panel:

| Role / Category | Engine | What does it actually do in the shadow? | Recommended Models |
| :--- | :--- | :--- | :--- |
| **SYS_LLM** <br>*(The Chief Engineer)* | Ollama | It is the silent brain of the system. It drafts and expands prompts in Architect Mode, translates ideas for graphic engines, and designs acoustic scores in the AI Musical Maestro (Audio/Foley). | **8-12 GB VRAM:** `llama3.1:8b`, `qwen2.5:7b`<br><br>**16+ GB VRAM:** `gemma3:12b`, `deepseek-r1:14b` |
| **SYS_VISION** <br>*(The Optical Analyst)* | Ollama | Analyzes reference images at high speed to extract structural tags and inject them automatically when using modules like IP-Adapter or ControlNet. | `granite3.2-vision:latest`, `llava:7b` or `minicpm-v` |
| **SYS_REFINER** <br>*(The Restorer)* | ComfyUI | Lightweight graphic checkpoint (normally SD 1.5) used in the background by the ADetailer pipeline to automatically reconstruct faces, eyes, and hands, or apply refining passes. | Any realistic SD 1.5 checkpoint (e.g., *Realistic Vision*, *CyberRealistic*) |
| **Multimodal Chat** <br>*(Direct Use)* | Ollama | The models you converse with directly in Super-Chat, use with your Characters (Engineer, OCR Analyst, etc.), or combine with Internet Search (RAG). | **Text:** `qwen2.5:14b`, `gemma3:27b`<br><br>**Vision/OCR:** `qwen2.5-vl:7b` |
| **Semantic Engine** <br>*(Automatic)* | Ollama | Converts every prompt and chat response into mathematical vectors so you can search your history by concepts and ideas and not just by exact words. | `nomic-embed-text:latest` (274 MB, ultrafast) |

### ⚡ Quick Terminal Commands (Recommended Ollama Kit)
If you prefer to prepare your Ollama environment from the Windows console (CMD or PowerShell) before starting, run these commands (they use `pull` to download without locking the console):

```powershell
ollama pull llama3.1:8b
ollama pull granite3.2-vision
ollama pull qwen2.5-vl:7b
ollama pull nomic-embed-text:latest
```

---

## 1.7. PRO License Activation (Optional)

The free version of Garty's Architect is fully functional for chatting with local LLMs, using the basic Prompt Architect, and generating images with classical architectures (SD 1.5 / SDXL).

If you have a PRO license key to unlock the full arsenal of advanced production:

*   **DiT and Unbundled Architectures:** Flux, Chroma, Z-Image, Qwen-Image, Anima, etc.
*   **Next-Gen Video Studio:** Wan 2.1 / 2.2, LTX-Video, Hunyuan Video 2.1, and MiniMax H3 (with GGUF support, multi-LoRA, and multimodal injection of multiple reference images).
*   **Audio Studio and Voice Cloning:** Native voice cloning with MiniMax H3 (20B), OmniVoice (cloning + zero-shot design), IndexTTS-2, F5-TTS, video-synchronized environmental effects via HunyuanVideo-Foley, music with Stable Audio, and the AI Musical Maestro assistant.
*   **Graphic Studio Tools:** ControlNet Studio (multi-layer), IP-Adapter, ReActor (FaceSwap), ADetailer, Inpainting, Rembg (background removal), and DDColor.
*   **Creation and editing** of Chat Personalities and Video Seeds.

### Steps to activate your license:
1. With Garty's Architect open in your browser (`http://localhost:8000`), go to the top navigation bar and click the gold **★ PRO** button.
2. Enter the license key provided by Lemon Squeezy after your purchase.
3. Click on **Validate and Activate**. The system will verify the signature against the license server and permanently update your local account role to PRO in your database.