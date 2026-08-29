# 🎨 3. Graphic Studio and PRO Tools

The Graphic Studio is the rendering engine of Garty's Architect. This is where structured prompts turn into pixels. This interface is designed to abstract the complexity of ComfyUI nodes, offering a clean and direct control panel.

## 1. Base Configuration and Styles

Before applying complex tools, you must understand the fundamental controls of the top panel and toolbar:

* Aspect Ratio: The system automatically calculates optimal resolutions based on the model's architecture. For example, a square (1:1) in SD 1.5 will generate 512x512, while in SDXL or Flux it will generate 1024x1024.
* Seed: Defaults to -1 (Random). If you really like an image and want to make slight variations (adding or removing details in the prompt), find the image in your History, copy its Seed, and paste it here. The engine will maintain the same overall composition.
* Engine Settings (Samplers and Schedulers): If you expand this panel, you can override the model's factory settings. Advanced Tip: For photorealistic SDXL models, use dpmpp_2m_sde + karras. For Flux models, always keep euler + simple.
* Personal Styles and Presets (Stackable): Select from a dropdown menu a multitude of predefined visual styles (e.g., Fooocus Cinematic, Masterpiece, Art Deco). You can stack several styles at once, and the AI will automatically combine them into your generation without you having to type them manually into the prompt.
* Bottom Buttons (Wildcards and Multiload):
   * Wildcards: Allows you to inject dynamic variables into your prompts to generate random and creative results with every render.
   * Multiload: Activates the input tray to upload multiple images at once, essential for style-averaging tools.

## 2. Cinematic Video Generation (Wan / LTX / Minimax H3)

Video generation is unlocked in the PRO version and requires strict control of your graphics card memory (VRAM).

* FPS (Frames Per Second): Defines the smoothness. 8 FPS will give a Stop-Motion effect, while 24 FPS or 30 FPS will yield a cinematic or broadcast finish. Higher FPS means longer rendering times and higher memory consumption.
* Output Format:
   * WebP: Ideal for short animations or quick web sharing.
   * MP4: The video standard. Requires your backend to have FFmpeg correctly configured to assemble the frames.

## 3. 🔊 Audio Studio and Voice Cloning (PRO)

A complete standalone module to generate voiceovers, clone voices, and create sound effects, which can also be integrated into your visual generations.

* Voice Studio (TTS):
   * Text to Speech (Script): Type exactly what you want the AI to say.
   * Voice Engines: Choose between IndexTTS-2 (Maximum quality and emotion control), OmniVoice (Zero-Shot), or F5-TTS (Fast, ideal for English).
   * Voice Cloning: Upload a short reference audio of any person. The AI will analyze their vocal timbre and narrate your script with that exact voice. (Optional: add the reference transcript for maximum fidelity).
* Music / SFX: Generate sound effects or ambient musical backing tracks from text descriptions.
* Audiovisual Integration:
   * Attach to generated video: Automatically merges the resulting audio with your MP4 video so they come out of the server combined.
   * Lip Sync (Wav2Lip): The AI will detect the face in your image or video and animate the character's mouth to perfectly articulate the generated audio.

## 4. Injection Tools (PRO)

These modules inject structural or style information directly into the model's neural network before generating the image.

🎭 ControlNet Studio

Allows you to force the geometric structure of the image based on a reference image.

* Canny / Lineart: Extracts the edges of your reference. Useful for maintaining the exact shape of an object (e.g., a car or a building) but changing its material or environment through the prompt.
* Depth: Interprets the image in 3D. Ideal for maintaining the perspective of a scene.
* DW Pose: Extracts the human "skeleton". It is the ultimate tool to ensure the generated character has the exact same posture as your reference photo.
* Control Mode: Determines who is in charge: The Prompt or ControlNet? If you choose Prioritize Shape, the AI will ignore parts of your text in order to fit into the provided skeleton or edges.

🎨 IP-Adapter (Style Transfer)

Injects the "vibe", colors, and art style of one or more references without needing to train a LoRA.

* Multiload Tray: Using the "Multiload" button, you can upload up to 4 images to the tray. The system will process them and average their visual style to create a unified aesthetic.
* Injection Mode (Weight Type):
   * Standard (Linear): Evenly mixes the style of your photo with your prompt.
   * Style Only: Extracts the color palette and stroke (e.g., oil painting, watercolor) but completely ignores what is in the original photo.
   * Composition Only: Ignores the colors but tries to copy the geometric and visual layout of the elements from your reference.

## 5. Editing and Post-Processing Tools (PRO)

👤 ReActor (Face Swap)

Replaces the generated character's face with a face from your photo (or from the gallery).

* Restore and Fidelity: Applies a second neural pass to improve the quality and sharpness of the injected face.
* Pure Mode: If you check the "Pure Mode" box, the system WILL NOT generate a new image. It will take the main image you uploaded, find the face, swap it with your reference, and return the photo with the background 100% intact.

🖌️ Inpaint / Outpaint (Advanced Editing)

The editing canvas allows you to fix mistakes or expand images.
* Inpaint: Paint with the brush over what you want to change. Adjust the Strength (Denoise):
   * 0.20 - 0.40: Subtle changes (changing a shirt color, fixing an eye).
   * 0.60 - 0.85: Structural changes (changing a glass of water to a coffee cup or altering the background).
* Outpaint: Allows you to add extra pixels to the edges of the image. The AI will invent what's around based on your prompt and the context of the original photo.

🔍 ADetailer (Automatic Face Restorer)

Unlike ReActor (which injects a specific face), ADetailer looks for all generated faces in the image and performs an automatic high-resolution "mini-inpaint" to fix deformed eyes or blurry faces in wide shots.

* Warning: If you use a LoRA of a specific person, keep the ADetailer Strength (Denoise) below 0.30, or the AI will destroy the LoRA's likeness by trying to make the face "too perfect".

🛠️ Extra Utilities

* DDColor: Upload an old black and white photo, activate "Pure Mode", and the AI will automatically colorize it realistically using neural colorization.
* Rembg (Magic Eraser): Upload an image, activate "Pure Mode", and it will return a transparent PNG with the subject perfectly cut out from its original background.
* Upscale (Tiled Upscaling): Multiplies your image resolution (1.5x or 2.0x) adding fine details "hallucinated" by the AI, ideal for printing or 4K screens.