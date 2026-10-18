# 💬 2. The Multimodal Super-Chat, RAG, and Prompt Architect

Garty's Architect Super-Chat is not just a simple conversational dialog box; it is the application's central multimodal operations console. From this single interface you can converse with local models, extract text from documents (OCR), check internet data in real-time, schedule dynamic wildcards (*Wildcards*), and trigger direct rendering commands to the graphics card.

---

## 2.1. Multimodal Interaction (Documents, OCR, and Deep Vision)

The chat is designed to ingest text, documents, and images simultaneously, processing them with the Main LLM Model you have selected in the top dropdown (e.g., `qwen2.5-vl`, `gemma3:27b`, or `deepseek-r1`).

*   📄 **Document Analysis (PDF, DOCX, TXT, MD):**
    *   You can attach or drag documents directly into the chat. The system will extract the full text and package it structured within the model's context along with your instruction.
    *   *Use cases:* "Summarize this contract in 5 key points", "Extract all tables from this document in Markdown format", or "Read this chapter of my novel and propose 5 visual descriptions to illustrate it."
*   👁️ **Deep Vision and OCR Extraction (Images):**
    *   When attaching a photograph or screenshot to the chat, the system encodes the image and sends it directly to your active multimodal model.
    *   *Key difference from SYS_VISION:* While the internal `SYS_VISION` role works in the background extracting quick tags for graphic tools (like IP-Adapter), the Super-Chat model performs a complete cognitive, literary, or technical analysis.
    *   *Use cases:* "Decipher and translate into English all the technical text in this image (OCR)", "Analyze the lighting scheme of this portrait and tell me how to replicate it", or "Review this code error screenshot and tell me how to fix it."

---

## 2.2. 🌐 "Sniper RAG" Engine (Real-Time Internet Connection)

Local language models have a training cutoff date and can invent data (hallucinations) if you ask them about recent events or very specific encyclopedic data. To solve this without depending on paid APIs, Super-Chat incorporates the **Web Search (Sniper RAG)** switch.

When you activate the globe icon (🌐) next to your message, Garty's Architect executes a two-phase search sequence before the LLM responds:

1. **Smart Query Cleaning (Stopwords):** The system filters conversational filler ("Tell me about...", "What is...", "Search the internet...") to keep only the key entity or concept.
2. **Engine 1 — Official Wikipedia API (Encyclopedic Priority):** Queries in real-time the Wikipedia corresponding to your interface language (`es`, `en`, `ca`, etc.) and extracts the first 7 pure sentences of the exact article without HTML garbage.
3. **Engine 2 — DuckDuckGo Lite (News Fallback):** If the searched term is recent news or does not appear on Wikipedia, the engine automatically jumps to DuckDuckGo Lite, captures the 4 most relevant *snippets* from the current web, and injects them into the system prompt under the `[REAL-TIME SEARCH RESULTS]` directive, forcing the LLM to respond based strictly on those verified data.

---

## 2.3. Quick Rendering Commands (`/img` and `/gpu`)

The true agility of Super-Chat lies in being able to jump from a conversation to graphic generation without changing tabs. You can use two slash commands at the beginning of your message:

### 🪄 The `/img` Command (Architect-Assisted Generation)
*   **Syntax:** `/img An astronaut drinking espresso on a Mars terrace at sunset`
*   **What it does inside:** It intercepts your phrase and awakens the Architect engine. It takes your raw idea, translates it to English, expands it by adding technical vocabulary (lenses, volumetric lighting, textures, composition), separates the Positive Prompt from the Negative Prompt respecting the exact syntax of the graphic model you have selected, and sends the job directly to the ComfyUI queue.
*   **When to use it:** When you have a quick concept in Spanish (or your language) and you want the AI to write the perfect technical prompt for you before rendering.

### ⚡ The `/gpu` Command (Direct Raw Shot)
*   **Syntax:** `/gpu 1girl, solo, cyberpunk street, neon lights, (masterpiece:1.2), best quality, score_9`
*   **What it does inside:** It bypasses and completely deactivates Ollama. It takes your text string literally character by character and injects it seamlessly into ComfyUI's conditioning node.
*   **When to use it:** When you already have a technical prompt written in English (for example, copied from Civitai or your own history) and you don't want any LLM to alter a single comma or numerical weight.

> 📌 **Note:** Both `/img` and `/gpu` will use the Graphic Model, Resolution/Ratio, LoRAs, and Batch Size that you have configured at that moment in the side panel.

---

## 2.4. 🏛️ The Prompt Architect and the "Auto-Architect"

In addition to free chat, the main bar features the Architecture Selector (`[SD15]`, `[SDXL]`, `[NATURAL_IMAGE]` / Flux, `[VIDEO]`, `[LLM]`) and the Magic Wand button (Auto-Architect).

### 1. How the Architect Hierarchy Works (3 Layers of Rules)
When you ask Garty's Architect to design a prompt for image or video, the system assembles in milliseconds a three-layer system prompt to guarantee surgical precision:

1. **Layer 1 — Base Rules (`core_architect`):** Activates machine mode, forcing the LLM to return a clean JSON structure with `prompt` and `negative_prompt`.
2. **Layer 2 — Style Rule by Family (`estilo_sd15`, `estilo_sdxl`, `estilo_flux`, `estilo_video`):**
   * If you choose `[SD15]`, it demands tags (Booru style tags) separated by commas.
   * If you choose `[SDXL]`, it builds a hybrid structure of sentences + photographic tags.
   * If you choose `[NATURAL_IMAGE]` (Flux / DiT), it writes dense descriptive paragraphs in natural language and automatically empties the negative prompt (since negatives damage coherence in distilled models like Flux).
   * If you choose `[VIDEO]`, it prioritizes subject action, physics, and camera movement (*panning*, *tracking shot*, *zoom*).
3. **Layer 3 — Absolute Model Directive (`reglas_arquitecto` + `default_negative`):**
   * If the specific model you have selected (e.g., Anima Base, Pony Diffusion, Wan 2.2) has its own rules saved in its Model Manager record, these are injected with top priority (`[ABSOLUTE DIRECTIVE FOR THIS SPECIFIC MODEL]`). In addition, if the model has a Default Negative in the database, this overrides any generic negative to guarantee optimal results.

### 2. The `[LLM]` Mode (Meta-Prompt Engineering)
If you select the `[LLM]` category in the Architect and write an idea (e.g., "I want a marketing plan for a guitar shop"), the Architect will not answer the task: it will act as a Prompt Engineer, writing in your same language a structured mega-prompt with `[ROLE]`, `[CONTEXT]`, `[TASK]`, and `[CONSTRAINTS]` blocks that you can then execute with a single click using the **Execute LLM** button.

### 3. 🤖 The Auto-Architect (1-Click Semantic Routing)
Designed to get the best result with "Zero Configuration":
1. You write your idea in natural language and click the Auto-Architect button.
2. Your `SYS_LLM` model semantically analyzes what you want to create (a realistic portrait, a vector logo, an anime character, an action scene) and cross-references it with the Usage Tags (`tags_uso`) of all active graphic models in your database.
3. **Chained magic:** Automatically selects the ideal graphic model, adjusts the optimal aspect ratio (portrait, landscape, or square), loads the model's recommended parameters (*Steps*, *CFG*, *Sampler*), writes the professional prompt, and triggers rendering in ComfyUI automatically.

---

## 2.5. 🎲 Dynamic Prompts and YAML Wildcards

Garty's Architect includes a Dynamic Prompt preprocessor engine that works both in the Architect and in GPU submissions. It allows you to introduce infinite variability into your creations through two syntaxes:

1. **Inline Options ({A|B|C} Brace Syntax):**
   * You can enclose variants between braces separated by vertical bars. In each generation, the engine will choose one at random. It even supports nesting:
   * *Example:* A `{medieval|futuristic|viking}` warrior in a `{snowy|burning|{daytime|nighttime}}` forest
2. **YAML Wildcard Files (`__path/file__`):**
   * You can organize massive lists of locations, styles, clothing, or characters inside structured `.yaml` files by categories and call them using double underscores (for example, `__corn-flakes-location__`). The engine will read the YAML tree and replace the tag with a random element before sending it to the LLM or ComfyUI.

---

## 2.6. 🎭 Personalities, Roles, and Dynamic Temperature (PRO / Admin Mode)

In `[CHAT]` mode, your conversations are completely independent of graphic models (they never get contaminated with image rules). By default, you are served by the "Chat Assistant - Default" personality (Garty), but you can transform the LLM's cognitive behavior by selecting or creating Characters from **Admin Panel > Prompts & Personalities**.

### How to Design a Professional Character Step by Step
1. Open **Admin Panel > Prompts & Personalities**.
2. Click on **Draft New Personality / Prompt**.
3. Under **Type**, select *Chat Personality* (`chat_personality`) and choose the Language.
4. **Dynamic Temperature Adjustment (Parameters JSON Field):**
   * Unlike other programs where temperature is fixed, in Garty's Architect each character can define their own inference temperature in JSON format:
     * For an **OCR Analyst, Translator, or Programmer**, use `{"temperature": 0.1}` or `{"temperature": 0.2}`. This makes the model surgical, deterministic, and 100% faithful to the original document without inventing anything.
     * For a **Creative Writer, Screenwriter, or Art Director**, use `{"temperature": 0.7}` or `{"temperature": 0.85}`.
5. **System Prompt Drafting:** Use clear blocks to bound its behavior.

#### Example 1: Technical / Documentary Role (`{"temperature": 0.1}`)
```text
You are a specialist in text extraction (OCR), document analysis, and technical translation.
BEHAVIOR RULES:
1. When the user attaches an image with text or a document, your absolute priority is to extract, transcribe, or analyze its content with 100% fidelity, without inventing, omitting, or summarizing data.
2. Maintain the visual structure of the original document using clean Markdown format (headers, lists, bolds, and tables).
3. Directly deliver the requested transcription or translation without robotic introductions.
```

#### Example 2: Creative / Cinematic Role (`{"temperature": 0.75}`)
```text
[ROLE]: You are an expert cinematic Director of Photography working as a visual advisor.
[CONTEXT]: The user will pitch ideas for sequences or illustrations.
[TASK]: Propose framings, real optics (e.g., Anamorphic 35mm, 85mm f/1.4), lighting schemes (Chiaroscuro, Rembrandt, Cyberpunk), and color palettes.
[CONSTRAINTS]: Respond directly, passionately, and structured in English using real cinematic terminology.
```

---

## 2.7. 🧠 Memory Management, Reasoning Models (`<think>`), and Semantic Search

Under the hood, Super-Chat includes three transparent technologies that guarantee fluency and stability in long sessions:

*   **Sliding Context Window (Smart Token Limit):**
    *   The chat maintains an 8192 token context window (`num_ctx`). To prevent a long conversation from saturating VRAM or crashing Ollama, the system evaluates your history in reverse order and reserves exactly the last 16,000 characters (~4,000 tokens) of recent conversation, always leaving another 4,000 tokens free for the model to draft extensive responses without cutting off mid-sentence.
*   **Automatic Cleaning of Reasoning Models (DeepSeek R1 / Qwen):**
    *   If you use deep thinking models (*Chain-of-Thought*) that output `<think>...</think>` blocks or internal `thinking` channels, Garty's Architect keeps the connection alive in streaming with FrankenPHP and automatically filters internal monologues when saving to the database, leaving only the clean final response.
*   **Automatic Vector Indexing (`nomic-embed-text`):**
    *   Every time you generate a prompt or receive a chat response, the system automatically generates its vector footprint (*embedding*) in the background. Thanks to this, from the **History** section you can search by semantic meaning (for example, searching for "space vehicles" and finding an old prompt that talked about "a ship orbiting Saturn" even if it doesn't contain the word "vehicle").