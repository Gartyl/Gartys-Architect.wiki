🇬🇧 4. Admin Panel & Engine Management

The admin panel is your control center to link physical files to the GUI and customize the system.

    Integrated Downloader (Civitai): Paste a direct Civitai download link, and the system will save the file to the correct ComfyUI folder and register it in the database automatically.

    Manual Engine Registration: If you already have downloaded models, go to "AI Engines" and add them. Ensure the "Exact File Name" includes the extension (e.g., juggernaut.safetensors).

    Unbundled Models (UNET): When registering pure DiT models (like the original Flux file), check this box. It tells the orchestrator to load the CLIP and VAE nodes separately in ComfyUI.

    Language Manager: Create or edit translation files (.php) in real-time from the "Languages" tab. If you spot a typo, you can fix it directly without touching the source code.