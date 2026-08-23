# 💬 2. The Super-Chat and Prompts

The Super-Chat is not just a conversational assistant; it is the **multimodal command center** of Garty's Architect. From this interface, you can analyze documents, brainstorm ideas, and send render commands directly to the graphics card without touching a single visual setting.

---

## 1. Multimodal Interaction (Files & Vision)
The chat is designed to ingest multiple data types and process them using your **Main LLM Model** (the one selected in the top dropdown, such as `gemma-27b` or `qwen2.5-vl`).

- **Document Analysis (PDF, Word, TXT):** You can drag and drop or attach text files. The app will extract the content and inject it into the AI's context. This is perfect for asking the assistant: *"Read this PDF and extract 5 key scenes to generate illustrations"*.
- **Deep Vision (Images):** If you attach an image to the chat, the app will call your main multimodal model. Unlike `SYS_VISION` (which only extracts hidden tags for other tools), the chat model will perform a **literary and conversational analysis**. You can ask: *"Analyze the lighting style of this photo and compare it to 80s cinema"*.

---

## 2. Direct Render Commands
The magic of the Super-Chat lies in its ability to jump from text to graphic generation instantly. To do this, there are two essential commands you must type at the beginning of your message:

### 🪄 The `/img` command (Assisted Generation)
**Usage:** `/img An astronaut drinking coffee on Mars`
- **What it does:** Intercepts your message and sends it to the **`SYS_LLM`** (The Prompt Engineer). The AI takes your basic idea, amplifies it, adds technical details of lighting, camera, and textures, structures it (separating the positive from the negative prompt), and finally sends that professional prompt to the GPU.
- **When to use it:** When you have a general idea and want the AI to do the hard work of writing the "Perfect Prompt".

### ⚡ The `/gpu` command (Raw Generation)
**Usage:** `/gpu 1girl, cinematic lighting, masterpiece, 8k, highly detailed`
- **What it does:** Completely bypasses the AI brain (`SYS_LLM`). It takes the text exactly as you wrote it and sends it directly to the ComfyUI queue.
- **When to use it:** When you already have a highly specific, tested prompt (e.g., copied from Civitai) and you don't want the LLM to alter a single comma of your text.

*(Note: Both commands will respect the Graphic Model, Aspect Ratio, and Amount of images currently selected in the top panel).*

---

## 3. Personalities and Roles (Prompt Engineering)
By default, the chat uses the "General Assistant" role. However, the true orchestration power (especially useful for advanced users) is unleashed when you create your own **Roles** from the Admin Panel.

### How to Create an Advanced Role
1. Go to the Admin Panel > **Prompts & Personalities**.
2. Click on **Write New Personality / Prompt**.
3. Select the Type: **Chat Personality**.
4. In the text area, you must be extremely clear. **Golden Rule:** Use modular structures to prevent local model hallucinations.

**Recommended Structure:**
```text
[ROLE]: You are an expert Director of Photography working as an AI assistant.
[CONTEXT]: The user will ask you for movie scene ideas.
[TASK]: You must propose framing, lens types (e.g., 35mm, 50mm), and cinematic color schemes.
[CONSTRAINTS]: ALWAYS reply in a professional tone, using technical film jargon, strictly in English.
```

Once saved, this prompt will automatically appear in the "ASSISTANT PERSONA / ROLE" dropdown on your main interface. Everything you discuss with the model from that moment on, or the images you ask it to structure using `/img`, will be heavily influenced by these master rules.