# 🎨 3. Graphic Studio, Cinematic Video, Pro Audio, and Advanced Tools

The Multimedia Studio is Garty's Architect's production engine. This is where structured prompts come to life in the form of high-resolution images, cinematic video sequences, cloned voices, and soundscapes. The entire interface has been designed to abstract away the complexity of hundreds of ComfyUI nodes and cables, bringing them to your fingertips via clean, modular, and intelligent panels.

---

## 3.1. Base Configuration, Model Profiles, and Styles

Before deploying neural injection modules, it's wise to master the core controls of the generation panel:

* **Smart Profiles per Model (Auto-configuration):**
  * Every time you select a different model in the main dropdown (whether a classic Checkpoint or an *Unbundled* dismembered architecture like Flux or Chroma), the interface queries the database and automatically adjusts the optimal Steps, CFG Scale, Sampler, Scheduler, and Denoise you saved for that model.

* **Smart Proportion (Dynamic Aspect Ratio):**
  * You don't need to memorize pixel resolutions. By choosing a proportion (1:1 Square, 16:9 Cinema, 9:16 Vertical, 4:3, etc.), the engine calculates the ideal native resolution according to the active model's family:
    * **SD 1.5 Architecture:** Scales on a 512px base (e.g., 512x512 or 512x768).
    * **SDXL, Flux, and DiT Architectures:** Scales on a 1024px base (e.g., 1024x1024, 1344x768, or 832x1216).

* **Seed and Reproducibility:**
  * Defaults to `-1` (Random) to offer an unprecedented result with every trigger. If you love a generation and want to iterate on it (for example, changing only facial expression or lighting while keeping the exact same composition), copy the Seed from your History/Gallery metadata and paste it into this field.

* **Engine Adjustments (`Samplers` and `Schedulers`):**
  * You can open the technical panel to override values at any time:
    * 💡 *Recommendation for Photorealistic SDXL:* `dpmpp_2m_sde` + `karras` (25–35 steps, CFG 5.0–7.0).
    * 💡 *Recommendation for Flux / Distilled Models:* `euler` + `simple` or `beta` (20–28 steps, CFG 1.0–3.5).

* **LoRA Chain (Dynamic Stacking):**
  * Add one or multiple LoRA modifiers simultaneously and regulate their individual weight (*Strength*). The backend will connect the nodes in series within ComfyUI and record which LoRAs and exact weights you used in the resulting image's metadata.

> 💡 Pro Tip (Auto-detection and Custom Trigger Tags):
When loading a LoRA, the system will automatically attempt to scan the file's internal metadata for its keywords (Trigger Words). However, many files do not include them, or you may prefer to define your own master tags. To do this, you can create a plain text file with the same path and exact name as the LoRA, but changing the extension to .txt (for example, my_secret_lora.txt next to my_secret_lora.safetensors). Any instruction, prompt, or keyword you write inside that .txt file will instantly appear as a visual helper in the panel when you load the LoRA from the interface.

* **Accumulable Styles and Presets (Multi-Style Stacking):**
  * Select one or more predefined visual styles from the style selector (e.g., *Fooocus Cinematic*, *Cyberpunk Neon*, *Analogue Film*, *Art Deco*). You can stack several at once: the engine will transparently merge their positive and negative templates with your main prompt at the moment of firing.

* **Bottom Loading Bar (Wildcards and Multi-Tray):**
  * 🎲 **Wildcard Selector:** Inserts dynamic wildcards (`.yaml`) into your prompt with one click for surprise variations in image batches.
  * 🗂️ **Multi-Tray:** Opens a special drawer allowing you to load multiple reference images at once, indispensable both for averaging styles in IP-Adapter and injecting multiple character/object references in MiniMax H3 Video.

---

## 3.2. 🎬 Cinematic Video Studio (Wan 2.1/2.2, LTX, Hunyuan 2.1, and MiniMax H3)

Unlocked in the PRO version, Garty's Architect's video engine dynamically adapts ComfyUI's internal structure according to the selected video architecture, including automatic VRAM management patches (*LowVRAM Attention*, *Chunk FeedForward*, and *SageAttention*).

### 1. Temporal Controls and Export Formats
* **FPS (Frames Per Second) and Duration:**
  * Controls animation tempo (16 FPS, cinematic standard 24 FPS, or 30 FPS).
  * *Smart time translation:* While engines like Wan or Hunyuan work by exact frame counts, when you select MiniMax H3, the backend automatically converts your frames into real seconds and applies the temporal quantization formula (multiples of 17 + 5) required by its internal architecture.
* **Native Output Format:**
  * **MP4 (H.264 / yuv420p):** Professional standard of maximum compatibility with integrated audio track and embedded metadata.
  * **Animated WebP:** Ideal for lightweight looping previews without sound.

### 2. Exclusive Capabilities of the MiniMax H3 Engine in Garty's Architect
When you select any of your MiniMax H3 models in the video selector:
* **Hybrid `.safetensors` and `.gguf` Support:** The system automatically detects the file extension and switches on the fly between the standard `UNETLoader` and the quantized `UnetLoaderGGUF` loader without requiring workflow changes.
* **Smart LoRA Bypassing:** If you add a LoRA from the `minimax_h3/` folder, the engine inserts it into the neural chain; if you use no LoRA, it destroys the intermediate node and bypasses the flow directly to `SageAttention` to avoid wasting memory or causing ComfyUI errors.
* **Multimodal Multi-Tray Injection (`ReferenceToVideo` — Up to 9 Images):**
  * If you generate with text alone, it operates in *Text-to-Video* mode.
  * If you upload a main image or load up to 9 images into the Multi-Tray, Garty's Architect automatically reconfigures the central node to `MiniMaxH3ReferenceToVideo` and connects each photo from your tray as an independent input (`ref_image_0` to `ref_image_8`). This lets you pass the protagonist's photo, a second character's photo, a specific object, and the setting in a single run so the video combines them all into the same scene.

---

## 3.3. 🔊 Audio Studio, Voice Cloning, and Synchronized Foley (PRO)

Much more than a simple text reader: Garty's Architect incorporates a complete sound production station split into two major areas (Voice Studio / Cloning and Music / SFX & Foley Effects) with dedicated artificial intelligence tools.

### 1. 🪄 The «AI Music Maestro» Button (Acoustic Prompt Engineering)
Sound and music generation engines (like Stable Audio or Hunyuan Foley) require detailed English technical descriptions detailing instruments, BPM, reverb, textures, or frequencies.
* Type a simple idea in your language into the audio box (e.g., *"Slow footsteps on wet gravel with a storm in the background"* or *"Melancholic 80s synthwave base"*) and click the **🪄 AI Maestro** button.
* Your `SYS_LLM` model will translate and transform your idea into a professional descriptive English score ready to render.

### 2. 🎙️ Voice Studio (TTS) and the 4 Cloning Engines
You can write any script in *Text to Voice*, choose the pronunciation language (Spanish, English, French, German, Russian, Chinese, etc.), define the Tone/Emotion (Calm, Happy, Sad, Angry, Whisper...), adjust Speed, and activate the *Remove Silences* filter.

Additionally, you have a Saved Voice Library (`/voces`) where you can store your favorite `.wav` samples with their transcription for single-click reuse, or upload a temporary reference audio on the fly.

| Voice Engine | Main Specialty | How it works in Garty's Architect? |
| :--- | :--- | :--- |
| 🌟 **MiniMax H3 (Native 20B Cloning)** | Maximum realism and Cross-Lingual Cloning | Lets you choose among all installed MiniMax models. **Exclusive performance trick:** when used from the Voice Studio, the backend disables video rendering (`VAEDecode` and `VHS_VideoCombine`) to generate only the audio channel at maximum speed and minimal VRAM consumption. Furthermore, includes an automatic FFmpeg preprocessor that cleans initial silences and trims long samples to 4.5s on the fly to guarantee pure cloning without duplication. |
| **OmniVoice (Dual Hybrid: Cloning + Zero-Shot)** | Excellent Spanish diction and Voice Design from scratch | Operates in Smart Dual Mode:<br>- **Without reference audio (*Voice Design*):** Creates a brand-new voice from scratch combining your Gender, Age (Child, Young, Adult, Senior), and Style (Normal / Whisper) dropdowns.<br>- **With reference audio (*Text to Speech*):** Clones your voice sample's timbre applying OmniVoice's multilingual phonetic engine. |
| **IndexTTS-2** | Deep Emotional Control | Clones the reference voice allowing emotional vector modulation (Joy, Sadness, Anger, Calm) over the resulting speech. |
| **F5-TTS (Legacy)** | Ultra-fast Speed | Classic fast cloning engine based on Flow-Matching (requires reference audio and its transcription). |

### 3. 🎸 Music, Effects (SFX), and Video Sonorization (Foley)
By switching the audio panel's top selector to *Music / Effects*, you have access to two specialized engines:
* **🎬 HunyuanVideo-Foley (Video-Synchronized Effects and Ambient):**
  * Designed to bring silent videos to life (generated with Wan, LTX, or uploaded from your PC). Analyzes video frame by frame and generates footstep, impact, wind, water, or ambient noises precisely at the instant they occur on screen, guided by your text description.
* **🎵 Stable Audio Open (Music and Instrumentals):**
  * Generator of musical tracks, loops, synthesizers, and studio-quality instrumental soundscapes up to 47 seconds long.

### 4. 🔗 Audiovisual Fusion and Lip Sync (Lip-Sync)
At the bottom of the Audio Studio you'll find video integration switches:
* **Synchronize / Couple with Current Video:** Takes the video loaded in the main viewer and automatically merges the new voice or Foley effects track inside the `.mp4` container.
* **Lip Synchronization (Wav2Lip):** Detects the character's face in your image or video and animates mouth and jaw movement to articulate every syllable of the generated audio.

---

## 3.4. 🎭 Neural Injection Tools (PRO)

These modules intercept the diffusion flow before the image is formed to force its geometry or transfer a specific artistic style:

### 1. ControlNet Studio (Geometric and Structural Control)
Forces the AI to respect the lines, 3D depth, or human posture of a guide image:
* **Canny / Lineart (Edges and Drawing):** Extracts the linear outline of your reference image. Ideal for redesigning interiors, changing product materials, or coloring sketches while keeping their silhouette intact down to the millimeter.
* **Depth (3D Depth Map):** Calculates a Z-distance map (what is close vs. far). Perfect for preserving architectural perspective and scene volume while completely changing objects and style.
* **DWPose (Skeleton and Human Expression):** Detects body joints, finger positions, and facial expressions. The ultimate tool for making your character adopt the exact same pose as a reference photograph.
* **Control Mode:** Defines priority between text and geometry (*Balanced*, *Prioritize my Prompt*, or *Prioritize Shape/ControlNet*).

### 2. IP-Adapter (Style Transfer and Composition without LoRAs)
Injects visual DNA, color palette, or the aesthetics of one or more images directly into the model:
* **Synergy with SYS_VISION:** When IP-Adapter is active, your local vision model silently analyzes references to reinforce contextual coherence.
* **Style Averaging with Multi-Tray:** You can upload up to 4 different images to the Multi-Tray; the engine will average their visual weights to create a unique hybrid aesthetic.
* **Injection Modes (Weight Type):**
  * **Standard (Linear):** Balances content and aesthetics of the reference image with your prompt.
  * **Style Only (Style Transfer):** Copies pictorial technique, lighting, and color palette (e.g., watercolor, oil painting, cel-shading), but ignores original photo objects to draw whatever you request in your prompt.
  * **Composition Only:** Keeps spatial layout and general framing while ignoring original colors.

---

## 3.5. 🖌️ Editing, Restoration, and Post-Processing Tools (PRO)

### 1. 👤 ReActor (Face Cloning / Face Swap)
Replaces any generated character's face with the exact face from a reference photograph:
* **Integrated Facial Restoration (CodeFormer / GFPGAN):** Applies a neural reconstruction pass over the transferred face to ensure sharp high-resolution pores, eyes, and teeth.
* **Generative Mode vs. Pure Mode (Standalone):**
  * *Unchecking «Pure Mode»:* Generates a brand-new image from scratch with your prompt and injects the chosen face upon completion.
  * *Checking «Pure Mode»:* Doesn't waste time generating a new image. Takes the photograph uploaded to the main canvas, replaces solely the face with your reference, and returns the original photo with background, clothing, and lighting 100% intact.

### 2. 🎨 Interactive Inpaint and Outpaint Canvas
* **Inpaint (Surgical Retouching with Mask):** Paint with the brush directly over the area of the image you want to modify or correct, type what should appear there in the prompt, and regulate change strength (*Denoise*):
  * *0.20 – 0.45 (Subtle):* Changes eye color, fixes a skin defect, or adds a small accessory while respecting original structure.
  * *0.60 – 0.85 (Structural):* Replaces entire objects, changes a character's clothing, or transforms the painted background.
* **Outpaint (Canvas Expansion):** Expands outer margins of a photograph or illustration to change its format (e.g., converting a vertical portrait into a 16:9 panoramic shot), letting the AI imagine and coherently draw the surrounding environment.

### 3. 🔍 ADetailer (Automatic Face Reconstruction)
When generating wide or full-body shots, faces occupy very few pixels in the initial latent and often come out blurry or with asymmetrical eyes.
* When ADetailer is active, a detection network automatically locates every face present in the freshly generated image, crops it internally, re-renders it in high resolution using your `SYS_REFINER` model, and seamless fuses it back into the original image.
* ⚠️ *Critical Tip with Character LoRAs:* If you're using a LoRA of a real person or a very specific character, keep ADetailer's Denoise between `0.20` and `0.30`. A higher value would overwrite features with those of the `SYS_REFINER` model, causing the LoRA's facial likeness to be lost.

### 4. 🛠️ Direct Studio Utilities (DDColor, Rembg, and Upscale)
* **🎨 DDColor (Neural Colorization of Old Photos):** Upload a historical or black-and-white photograph, activate *Pure Mode*, and the neural network will automatically reconstruct natural skin, sky, vegetation, and fabric chrominance.
* **✂️ Rembg (Smart Transparent Background Removal):** Isolates the main subject (people, products, logos, or vehicles) removing the background in seconds and delivering a `.png` file with a transparent alpha channel ready for graphic design or clean reference use in IP-Adapter.
* **📐 Upscale (Block-Based High-Definition Scaling):** Multiplies your work's final resolution (1.5x or 2.0x) via super-resolution models (ESRGAN / Ultimate SD Upscale), adding crisp micro-textures without exhausting VRAM thanks to tile processing (*tiling*).