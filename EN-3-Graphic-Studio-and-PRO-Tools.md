# 🎨 3. Graphic Studio and PRO Tools

The Graphic Studio is the rendering engine of Garty's Architect. This is where structured prompts become pixels. This interface is designed to abstract the complexity of ComfyUI nodes, offering a clean and straightforward control panel.

---

## 1. Core Generation Settings
Before applying complex tools, you must understand the fundamental controls on the top panel:

- **Aspect Ratio:** The system automatically calculates optimal resolutions based on the model's architecture. For example, a square (1:1) in SD 1.5 will generate `512x512`, while in SDXL or Flux it will generate `1024x1024`.
- **Seed:** Defaults to `-1` (Random). If you love an image and want to make slight variations (adding or removing details in the prompt), find the image in your History, copy its Seed, and paste it here. The engine will keep the same general composition.
- **Engine Settings (Samplers and Schedulers):** By expanding this panel, you can override the model's factory settings. 
  - *Advanced Tip:* For photorealistic SDXL models, use `dpmpp_2m_sde` + `karras`. For Flux models, always stick to `euler` + `simple`.

---

## 2. Cinematic Video Generation (Wan / LTX / Minimax H3)
Video generation is unlocked in the PRO version and requires strict control of your graphics card memory (VRAM).

- **FPS (Frames Per Second):** Defines the fluidity. `8 FPS` will give a Stop-Motion effect, while `24 FPS` or `30 FPS` will provide a cinema or television finish. Higher FPS means longer rendering times and higher memory consumption.
- **Output Format:**
  - `WebP`: Ideal for short animations or quick web sharing.
  - `MP4`: The video standard. Requires your backend to have FFmpeg correctly configured to assemble the frames.

---

## 3. Injection Tools (PRO)
These modules inject structural or style information directly into the model's neural network before generating the image.

### 🎭 ControlNet Studio
Forces the geometric structure of the image based on a reference image.
- **Canny / Lineart:** Extracts the edges of your reference. Useful for maintaining the exact shape of an object (e.g., a car or a building) but changing its material or environment through the prompt.
- **Depth:** Interprets the image in 3D. Ideal for maintaining the perspective of a scene.
- **DW Pose:** Extracts the human "skeleton". It is the ultimate tool to ensure that the generated character has exactly the same posture as your reference photo.
- **Control Mode:** Determines who is in charge: The Prompt or the ControlNet? If you choose *Prioritize Shape*, the AI will ignore parts of your text just to fit into the provided skeleton or edges.

### 🎨 IP-Adapter (Style Transfer)
Injects the "vibe", colors, and artistic style of one or multiple references without the need to train a LoRA.
- **Multi-load Tray:** You can upload up to 4 images. The system will process them and average their style.
- **Injection Mode (Weight Type):**
  - `Standard (Linear)`: Evenly mixes the style of your photo with your prompt.
  - `Style Only`: Extracts the color palette and brushstrokes (e.g., oil painting, watercolor) but completely ignores the content of the photo.
  - `Composition Only`: Ignores colors but tries to copy the visual layout of the elements in your reference.

---

## 4. Editing and Post-Processing Tools (PRO)

### 👤 ReActor (Face Swap)
Replaces the face of the generated character with the face from your photo (or the gallery).
- **Restoration and Fidelity:** Applies a second pass to improve the quality of the injected face.
- **Pure Mode:** If you check the "Pure Mode" box, the system will NOT generate a new image. It will take the main image you uploaded at the top, find the face, swap it with your reference, and return the photo with the background 100% intact.

### 🖌️ Inpaint / Outpaint (Advanced Editing)
The editing canvas allows you to fix mistakes or expand images.
- **Inpaint:** Paint with the brush over what you want to change. Adjust the **Strength (Denoise)**:
  - `0.20 - 0.40`: Subtle changes (changing the color of a shirt, fixing an eye).
  - `0.60 - 0.85`: Structural changes (turning a glass of water into a cup of coffee).
- **Outpaint:** Allows you to add extra pixels to the borders of the image. The AI will invent the surroundings based on your prompt and the context of the photo.

### 🔍 ADetailer (Automatic Face Repair)
Unlike ReActor (which injects a specific face), ADetailer searches for all generated faces in the image and performs an automatic high-resolution "mini-inpaint" to fix deformed eyes or blurry faces in distant shots.
- *Warning:* If you use a LoRA of a specific person, keep the ADetailer Strength (Denoise) below `0.30` or the AI will destroy the LoRA's resemblance by trying to make the face "too perfect".

### 🛠️ Extra Utilities
- **DDColor:** Upload an old black and white photo, activate "Pure Mode", and the AI will automatically colorize it realistically.
- **Rembg (Magic Eraser):** Upload an image, activate "Pure Mode", and it will return a transparent PNG with the subject perfectly cut out.
- **Upscale (Block Scaling):** Multiplies the resolution of your image (1.5x or 2.0x) by adding fine details, ideal for printing or 4K screens.