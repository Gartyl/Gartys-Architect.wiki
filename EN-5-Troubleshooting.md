# 🛠️ 5. Troubleshooting

If something isn't working as it should, don't worry. Here are the solutions to the most common issues when using Garty's Architect.

---

## 1. Welcome Screen: "Engine Not Detected"
**The Problem:** When opening `localhost:8000`, the app shows a red cross saying Ollama or ComfyUI are not connected.
**The Solution:** 
- Garty's Architect does not start these programs for you. You must manually launch Ollama and ComfyUI on your computer before using the interface.
- Ensure they are running on their default ports: Ollama (`11434`) and ComfyUI (`8188`).

## 2. My models are not showing up in the dropdowns
**The Problem:** You have hundreds of gigabytes of models in your ComfyUI folder, but the Garty's Architect interface is empty.
**The Solution:**
- **Step 1:** Check your `config.php` file. Ensure the `COMFY_MODELS_PATH` is correct and absolute (e.g., `C:\ComfyUI\models`).
- **Step 2:** The system doesn't constantly scan your hard drive to save performance. You must go to the **Admin Panel > AI Engines** and register your models so the app knows they exist.

## 3. Memory Error (CUDA Out of Memory)
**The Problem:** The generation process stops abruptly, and the ComfyUI terminal shows an "OOM" or "CUDA Out of memory" error.
**The Solution:**
- Your graphics card (GPU) ran out of VRAM. This is common when using heavy modules (like Wan/LTX Video or Flux models) on cards with 8GB or less.
- **What to do:** Reduce the Aspect Ratio to smaller sizes, generate only 1 image at a time, or make sure to close video games, browsers, or video editing software that are consuming video memory in the background.

## 4. Generation fails when using PRO tools (Inpaint, ReActor...)
**The Problem:** Generating normal images works, but when activating ReActor, ControlNet, or IP-Adapter, the system does nothing or throws an error.
**The Solution:**
- Garty's Architect sends the commands, but your ComfyUI backend needs to have the custom nodes installed to execute them.
- Open your native ComfyUI, go to the **ComfyUI Manager**, and make sure to install key extensions like `ComfyUI-ReActor`, `IPAdapter plus`, or `ControlNet Node`.