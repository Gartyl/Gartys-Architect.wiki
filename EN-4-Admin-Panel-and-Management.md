# ⚙️ 4. Admin Panel & Engine Management

The admin panel is your control center to link your local physical files to the GUI and customize the overall behavior of the system.

---

## 1. Integrated Downloader (Civitai)
Garty's Architect includes a direct connection to Civitai to make installing new resources a breeze.
- Paste a direct Civitai API download link.
- The system will automatically download the file, save it to the correct ComfyUI folder (Checkpoints, LoRAs, etc.), and register it in the database so it appears instantly in your dropdown menus.

## 2. Manual Engine Registration
If you prefer to download your models manually or already have a large collection in your ComfyUI folders, you can add them from the **"AI Engines"** tab:
- **Exact File Name:** Ensure you type the name including its corresponding extension (e.g., `juggernaut.safetensors`).
- **Unbundled Models (UNET):** When registering pure DiT models (like the original Flux.1 file), check this box. It tells the orchestrator to build the workflow using separate nodes for the CLIP encoders (t5xxl, clip_l) and the VAE.

## 3. Language Manager
The Architect allows you to modify the interface without touching the source code.
- From the **"Languages"** tab, you can create, edit, or fix translation files (`.php`) in real-time. 
- If you spot a typo in the interface, you can search for the key in the built-in editor and fix it instantly.