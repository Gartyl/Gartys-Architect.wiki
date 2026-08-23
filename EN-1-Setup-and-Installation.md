# 🚀 1. Setup and Initial Configuration

Welcome to Garty's Architect! This guide will walk you step-by-step through setting up your workspace. 

Garty's Architect is not a standalone generator, but a **professional orchestrator**. Think of it as the command bridge of a ship: it needs the "engines" (ComfyUI and Ollama) to be powered on and running on your local machine.

---

## 1. Prerequisites (The Engines)
Before running the Architect, ensure you have these two programs installed and running locally:

- 🧠 **The Logic Engine (Ollama):** Responsible for reasoning, structuring prompts, and analyzing images. It must be running on its default port (`11434`).
- 🎨 **The Graphic Engine (ComfyUI):** Responsible for rendering images, video, and audio. It must be running on its default port (`8188`).

---

## 2. Download and Preparation
The software is fully portable. It does not require complex Python installations, Docker, or web servers, as it comes with its own embedded engine (FrankenPHP).

1. Go to the **Releases** tab in this GitHub repository.
2. Download the latest `.zip` file.
3. Unzip the contents into a folder on your hard drive (e.g., `C:\GartysArchitect\`). *Tip: Avoid protected system folders like "Program Files".*

---

## 3. The `config.php` File (Critical Step)
For the Architect to read your models, LoRAs, and ControlNets without duplicating files on your hard drive, you must tell it where ComfyUI is installed.

1. Inside the folder where you unzipped the program, find the file named `config.sample.php`.
2. **Rename it** to exactly `config.php`.
3. Open it with Notepad (or any text editor).
4. Find the line that defines `COMFY_MODELS_PATH` and insert the **absolute path** to your ComfyUI `models` folder.

It should look something like this:
```php
define('COMFY_MODELS_PATH', 'G:\ComfyUI\models');
```
*(Optional)*: In this same file, you can add your Civitai API Key if you wish to download models directly from the app's Admin Panel. Save and close the file.

---

## 4. First Boot and Onboarding
1. Turn on **Ollama** and start **ComfyUI**.
2. Inside the Garty's Architect folder, double-click the **`GartysArchitect.exe`** file. A black command console will open; do not close it, as this is the web server working in the background.
3. Open your favorite web browser and go to: `http://localhost:8000`
4. The **Welcome Screen (Onboarding)** will appear. The system will quietly *ping* your engines. If everything is correct, you will see two green checkmarks indicating that Ollama and ComfyUI have been detected.

### Baseline Models Installation (1-Click)
On the welcome screen, you'll see options to install a **Basic Kit**. If you are a new user, click them to automatically install a lightweight language model and your first high-quality graphic model (Juggernaut SDXL). *If you are an advanced user and already have your own models in ComfyUI, you can skip this step by clicking "Start Creating!" and register them manually later in the Admin panel.*

---

## 5. Hidden System Models (Total Freedom)
Garty's Architect is **model-agnostic**. This means you can (and should) use the models that best suit your hardware. However, for the advanced tools to work automatically, you must assign these "Roles" to models in your Admin Panel:

- **`SYS_LLM` (The Prompt Engineer):** An Ollama text model that writes and structures ideas in the background when you use the magic wand or the Architect Mode. (*Basic Suggestion:* `llama3.1:8b` | *Advanced Example:* `gemma-4-E4B`).
- **`SYS_VISION` (The Fast Analyst):** A lightweight Ollama vision model used internally by IP-Adapter and ControlNet to extract structural tags. (*Recommended Suggestion:* `granite3.2-vision`).
- **`SYS_REFINER` (The Restorer):** A ComfyUI graphic model (usually a fast SD 1.5 Checkpoint) used in the background to restore faces (ADetailer module) or refine details on higher architectures.
- **Multimodal Chat (Main LLM):** The model you will actively use in your Super-Chat to converse and deeply analyze uploaded photos. (*Suggestions:* `gemma-27b` for heavy text or `qwen2.5-vl` for deep vision).

> **Quick Command (For Beginners):** If you don't know where to start, open your terminal and run this to download a solid baseline in Ollama: `ollama run llama3.1:8b | ollama run granite3.2-vision | ollama run qwen2.5-vl`

---

## 6. Activate PRO License (Optional)
If you have purchased a PRO license to unlock advanced modules (Flux, Wan/LTX Video, ReActor, F5-TTS Audio, IP-Adapter, etc.):

1. Open Garty's Architect in your browser (`localhost:8000`).
2. Go to the top menu and click the yellow **★ PRO** button.
3. Paste your Lemon Squeezy license key and click **Validate and Activate**.
4. That's it! All exclusive tools will be permanently unlocked on your machine.