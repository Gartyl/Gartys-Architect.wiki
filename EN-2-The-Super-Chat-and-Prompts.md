# 💬 2. The Super-Chat and Prompts

The Super-Chat is not just a simple conversational assistant; it is the multimodal command center of Garty's Architect. From this interface, you can analyze documents, brainstorm ideas, and send rendering commands directly to the graphics card without touching a single visual setting.

## 1. Multimodal Interaction (Files and Vision)

The chat is designed to ingest multiple data types and process them using your Main LLM Model (the one selected in the top dropdown, such as gemma-27b or qwen2.5-vl).

    Document Analysis (PDF, Word, TXT): You can drag and drop or attach text files. The application will extract the content and inject it into the AI's context. This is ideal for asking the assistant: "Read this PDF and extract 5 key scenes to generate illustrations."

    Deep Vision (Images): If you attach an image to the chat, the application will call your main multimodal model. Unlike SYS_VISION (which only extracts tags in the background for other tools), the chat model will perform a literary and conversational analysis. You can ask: "Analyze the lighting style of this photo and compare it to 80s cinema."

## 2. Direct Rendering Commands

The magic of the Super-Chat lies in its ability to jump from text to graphic generation instantly. To do this, there are two essential commands you must type at the beginning of your message:

    🪄 The /img command (Assisted Generation)

        Usage: /img An astronaut drinking coffee on Mars

        What it does: Intercepts your message and sends it to your AI. It takes your basic idea, amplifies it, adds technical lighting, camera, and texture details, structures it (separating the positive prompt from the negative one), and finally sends that professional prompt to the GPU.

        When to use it: When you have a general idea and want the AI to do the hard work of writing the "Perfect Prompt" using the graphic model you have previously selected.

    ⚡ The /gpu command (Raw Generation)

        Usage: /gpu 1girl, cinematic lighting, masterpiece, 8k, highly detailed

        What it does: Completely bypasses the AI's brain. It takes the text exactly as you wrote it and sends it directly to the ComfyUI queue.

        When to use it: When you already have a super specific and tested prompt (e.g., copied from Civitai) and you don't want the LLM to alter a single comma of your text.
        (Note: Both commands will respect the Graphic Model, Aspect Ratio, and Batch Size you currently have selected in the panel).

## 3. 🤖 The Auto-Architect (Autopilot)

While the previous commands require you to manually choose which graphic model to use, the Auto-Architect (the magic wand button in the text panel) is designed for users who want perfect results with "Zero Configuration".

    How does Semantic Routing work?: When you type an idea and click the Auto-Architect, the system wakes up the SYS_LLM (your logical system AI). This AI analyzes your request and reads the Tags of all the models you have installed in your database.

    Chain reaction magic:

        The AI automatically chooses the best model for the job (e.g., if you ask for a "logo", it will select a model with the "graphic design" tag).

        It automatically changes the interface and adjusts the perfect resolution (square, portrait, or landscape).

        It writes the professional prompt.

        It triggers the GPU on its own, delivering the final image without you having to touch a single technical setting.

## 4. Personalities and Roles (Prompt Engineering)

By default, the chat uses the "General Assistant" role. However, the true orchestrating power (especially useful for advanced users) is unleashed by creating your own Roles from the Administration Panel.

How to create an Advanced Role

    Go to the Admin Panel > Prompts & Personalities.

    Click on Write New Personality / Prompt.

    Select the Type: Chat Personality.

    In the text area, you must be extremely clear. Golden rule: Use modular structures to avoid hallucinations from the local model.

Recommended Structure:
Plaintext

[ROLE]: You are an expert Director of Photography working as an AI assistant.
[CONTEXT]: The user will ask you for movie scene ideas.
[TASK]: You must propose framing, lens types (e.g., 35mm, 50mm), and cinematic color schemes.
[CONSTRAINTS]: ALWAYS respond in a professional tone, using technical film jargon, strictly in English.

When you save this prompt, it will automatically appear in the "ASSISTANT CHARACTER / ROLE" dropdown of your main interface. Everything you discuss with the model from that moment on, or the images you ask it to structure with /img, will be heavily influenced by these master rules.