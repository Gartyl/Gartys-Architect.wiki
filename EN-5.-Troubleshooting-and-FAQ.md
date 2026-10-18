# 🛠️ 5. Troubleshooting and FAQ

Even with an optimized system, working with local artificial intelligences and graphic engines on a single machine can spawn minor port, path, or memory conflicts. Here are direct solutions to the most common issues when using Garty's Architect:

---

## 5.1. Welcome Screen: «Motor No Detectado» (Ollama / ComfyUI)

* **The Symptom:** Upon launching `GartysArchitect.exe` and opening `http://localhost:8000`, the Onboarding screen shows a red cross indicating Ollama or ComfyUI are unreachable.
* **The Cause and Solution:**
  * **Garty's Architect is an orchestrator, not an emulator:** The application does not boot engines for you. You must make sure to open Ollama (llama icon in the Windows taskbar) and ComfyUI manually before or alongside launching the orchestrator.
  * **Blocked ports:** Check that both programs listen on their local network standard ports:
    * *Ollama:* `11434` (verify by opening `http://localhost:11434/api/tags` in your browser).
    * *ComfyUI:* `8188` (verify by opening `http://127.0.0.1:8188/system_stats`).
  * **Alternative:** If one engine is off but you only want to use the other (e.g., chat with Ollama without booting ComfyUI), click the «Skip and enter» button on Onboarding to access the main panel.

---

## 5.2. My models don't appear in interface dropdowns

* **The Symptom:** You have tens of gigabytes of Checkpoints, LoRAs, or UNETs in your ComfyUI folders, but Garty's Architect dropdowns show up empty or files are missing.
* **The Cause and Solution:**
  * **Step 1 (Path binding):** Open your `config.php` file in the application root and check that the `COMFY_MODELS_DIR` constant points precisely to your hard drive's correct absolute path (e.g., `C:/ComfyUI/models` or `G:/ComfyUI/models` using regular slashes `/`).
  * **Step 2 (Database registration):** For performance reasons and to avoid constant disk reads, Garty's Architect does not automatically scan your entire hard drive on every click. You must go to **Admin Panel > AI Engines** and register your models (or use the built-in Civitai Downloader), specifying their category and exact filename so the orchestrator knows they are available.

---

## 5.3. Memory Error: «CUDA Out of Memory» (OOM)

* **The Symptom:** The rendering process stops cold and the black console or ComfyUI logs display a critical VRAM overflow error (*CUDA Out of memory*).
* **The Cause and Solution:**
  * **GPU Saturation:** You are trying to run heavy architectures (like video with Wan/LTX, Flux models, or MiniMax H3) on tight-memory graphics cards (8 GB to 12 GB VRAM) while competing with Ollama or background Windows apps.
  * **How to fix it:**
    1. **Check Ollama's *Keep Alive* parameter:** Make sure to set your `SYS_LLM` models with `Keep Alive = 0` in the Admin Panel so Ollama releases 100% of VRAM instantly upon finishing prompt writing, ceding all graphics muscle to ComfyUI.
    2. **Reduce resolution:** Lower Aspect Ratio to more discreet sizes (e.g., from 1344x768 down to 1024x768 or 512x512).
    3. **Single batches:** Generate 1 image at a time (`Batch Size = 1`) instead of multiple batches.
    4. **Close concurrent apps:** Heavy web browsers with many tabs, video viewers, or background games can steal 2–3 critical GBs of VRAM.

---

## 5.4. PRO tools (Inpaint, ReActor, ControlNet) throw errors

* **The Symptom:** Standard image generations run flawlessly, but activating advanced modules like ReActor (FaceSwap), ControlNet, IP-Adapter, or ADetailer freezes the system or throws a node-not-found error in ComfyUI.
* **The Cause and Solution:**
  * Garty's Architect dispatches commands and generates dynamic data flows, but ComfyUI must execute the physical nodes. If your clean ComfyUI installation lacks the corresponding extensions, the flow will fail.
  * **How to fix it:** Open your native ComfyUI, go to **ComfyUI Manager**, and make sure to install the required key extensions:
    * `ComfyUI-ReActor` (for FaceSwap).
    * `ComfyUI-IPAdapter-Plus` (for style transfer).
    * `ComfyUI-ControlNet` and preprocessing models (Canny, Depth, DWPose).
    * `ComfyUI-Impact-Pack` (necessary for optimal ADetailer and advanced Inpaint behavior).
    * `ComfyUI-VideoHelperSuite` (indispensable for saving/rendering videos and merging audio).

---

## 5.5. Issues with voice cloning or MiniMax H3

* **The Symptom:** When generating audio with MiniMax H3, the voice doesn't clone properly, input audio gets duplicated, or strange babbling sounds at the end.
* **The Cause and Solution:**
  * **Sample duration:** Voice samples that are too long (e.g., audios over 10 seconds with pauses or background music) can confuse the latent audio encoder. Make sure to use clean samples between 3 and 4.5 seconds of pure speech talking continuously. Garty's Architect's internal preprocessor handles trimming and cleaning initial silences automatically via FFmpeg.
  * **FFmpeg dependency:** Make sure `ffmpeg` is correctly installed on the system and accessible from the Windows command line, as the system requires it to extract and normalize audio tracks and sync them with MP4 videos.