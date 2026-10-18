# 💬 2. El Súper-Chat Multimodal, RAG y el Arquitecto de Prompts

El Súper-Chat de Garty's Architect no es un simple cuadro de diálogo conversacional; es la consola central de operaciones multimodales de la aplicación. Desde esta única interfaz puedes conversar con modelos locales, extraer texto de documentos (OCR), consultar datos de Internet en tiempo real, programar comodines dinámicos (*Wildcards*) y disparar órdenes directas de renderizado hacia la tarjeta gráfica.

---

## 2.1. Interacción Multimodal (Documentos, OCR y Visión Profunda)

El chat está diseñado para ingerir texto, documentos e imágenes simultáneamente, procesándolos con el Modelo LLM Principal que tengas seleccionado en el desplegable superior (por ejemplo, `qwen2.5-vl`, `gemma3:27b` o `deepseek-r1`).

*   📄 **Análisis de Documentos (PDF, DOCX, TXT, MD):**
    *   Puedes adjuntar o arrastrar documentos directamente al chat. El sistema extraerá el texto íntegro y lo empaquetará de forma estructurada dentro del contexto del modelo junto con tu instrucción.
    *   *Casos de uso:* "Resume este contrato en 5 puntos clave", "Extrae todas las tablas de este documento en formato Markdown" o "Lee este capítulo de mi novela y propón 5 descripciones visuales para ilustrarlo".
*   👁️ **Visión Profunda y Extracción OCR (Imágenes):**
    *   Al adjuntar una fotografía o captura de pantalla al chat, el sistema codifica la imagen y la envía directamente a tu modelo multimodal activo.
    *   *Diferencia clave con SYS_VISION:* Mientras que el rol interno `SYS_VISION` trabaja en segundo plano extrayendo etiquetas rápidas para herramientas gráficas (como IP-Adapter), el modelo del Súper-Chat realiza un análisis cognitivo, literario o técnico completo.
    *   *Casos de uso:* "Descifra y traduce al español todo el texto técnico de esta imagen (OCR)", "Analiza el esquema de iluminación de este retrato y dime cómo replicarlo" o "Revisa esta captura de un error de código y dime cómo solucionarlo".

---

## 2.2. 🌐 Motor «RAG Francotirador» (Conexión a Internet en Tiempo Real)

Los modelos de lenguaje locales tienen una fecha de corte en su entrenamiento y pueden inventar datos (alucinaciones) si les preguntas por eventos recientes o datos enciclopédicos muy específicos. Para solucionarlo sin depender de APIs de pago, el Súper-Chat incorpora el interruptor **Búsqueda Web (RAG Francotirador)**.

Cuando activas el icono del globo terráqueo (🌐) junto a tu mensaje, Garty's Architect ejecuta una secuencia de búsqueda en dos fases antes de que el LLM responda:

1. **Limpieza Inteligente de Consulta (Stopwords):** El sistema filtra muletillas conversacionales ("Háblame de...", "¿Qué es...?", "Busca en internet...") para quedarse únicamente con la entidad o concepto clave.
2. **Motor 1 — API Oficial de Wikipedia (Prioridad Enciclopédica):** Consulta en tiempo real la Wikipedia correspondiente al idioma de tu interfaz (`es`, `en`, `ca`, etc.) y extrae las primeras 7 oraciones puras del artículo exacto sin basura HTML.
3. **Motor 2 — DuckDuckGo Lite (Fallback de Actualidad):** Si el término buscado es una noticia reciente o no figura en Wikipedia, el motor salta automáticamente a DuckDuckGo Lite, captura los 4 fragmentos (*snippets*) más relevantes de la web actual y los inyecta en el prompt de sistema bajo la directiva `[REAL-TIME SEARCH RESULTS]`, obligando al LLM a responder basándose estrictamente en esos datos verificados.

---

## 2.3. Comandos Rápidos de Renderizado (`/img` y `/gpu`)

La verdadera agilidad del Súper-Chat reside en poder saltar de una conversación a la generación gráfica sin cambiar de pestaña. Puedes usar dos comandos de barra inclinada al inicio de tu mensaje:

### 🪄 El Comando `/img` (Generación Asistida por el Arquitecto)
*   **Sintaxis:** `/img Un astronauta tomando un café expreso en una terraza de Marte al atardecer`
*   **¿Qué hace por dentro?:** Intercepta tu frase y despierta al motor Arquitecto. Toma tu idea en bruto, la traduce al inglés, la expande añadiendo vocabulario técnico (lentes, iluminación volumétrica, texturas, composición), separa el Prompt Positivo del Prompt Negativo respetando la sintaxis exacta del modelo gráfico que tengas seleccionado, y envía el trabajo directamente a la cola de ComfyUI.
*   **Cuándo usarlo:** Cuando tienes un concepto rápido en español (o tu idioma) y quieres que la IA redacte el prompt técnico perfecto por ti antes de renderizar.

### ⚡ El Comando `/gpu` (Disparo Directo en Crudo / Raw)
*   **Sintaxis:** `/gpu 1girl, solo, cyberpunk street, neon lights, (masterpiece:1.2), best quality, score_9`
*   **¿Qué hace por dentro?:** Puentea y desactiva por completo a Ollama. Toma tu cadena de texto literalmente carácter por carácter y la inyecta sin escalas en el nodo de condicionamiento de ComfyUI.
*   **Cuándo usarlo:** Cuando ya tienes un prompt técnico redactado en inglés (por ejemplo, copiado de Civitai o de tu propio historial) y no quieres que ningún LLM altere ni una sola coma ni peso numérico.

> 📌 **Nota:** Tanto `/img` como `/gpu` utilizarán el Modelo Gráfico, la Resolución/Proporción, los LoRAs y el Tamaño de Lote (*Batch*) que tengas configurados en ese momento en el panel lateral.

---

## 2.4. 🏛️ El Arquitecto de Prompts y el «Auto-Arquitecto»

Además del chat libre, la barra principal cuenta con el Selector de Arquitectura (`[SD15]`, `[SDXL]`, `[NATURAL_IMAGE]` / Flux, `[VIDEO]`, `[LLM]`) y el botón de la Varita Mágica (Auto-Arquitecto).

### 1. Cómo funciona la Jerarquía del Arquitecto (3 Capas de Reglas)
Cuando pides a Garty's Architect que diseñe un prompt para imagen o vídeo, el sistema ensambla en milisegundos un prompt de sistema de tres capas para garantizar una precisión quirúrgica:

1. **Capa 1 — Reglas Base (`core_architect`):** Activa el modo máquina, obligando al LLM a devolver una estructura JSON limpia con `prompt` y `negative_prompt`.
2. **Capa 2 — Regla de Estilo por Familia (`estilo_sd15`, `estilo_sdxl`, `estilo_flux`, `estilo_video`):**
   * Si eliges `[SD15]`, exige etiquetas (*tags* estilo Booru) separadas por comas.
   * Si eliges `[SDXL]`, construye una estructura híbrida de frases + tags fotográficos.
   * Si eliges `[NATURAL_IMAGE]` (Flux / DiT), redacta párrafos descriptivos densos en lenguaje natural y vacía automáticamente el prompt negativo (ya que los negativos dañan la coherencia en modelos destilados como Flux).
   * Si eliges `[VIDEO]`, prioriza la acción del sujeto, las físicas y el movimiento de cámara (*panning*, *tracking shot*, *zoom*).
3. **Capa 3 — Directiva Absoluta del Modelo (`reglas_arquitecto` + `default_negative`):**
   * Si el modelo concreto que tienes seleccionado (ej. Anima Base, Pony Diffusion, Wan 2.2) tiene reglas propias guardadas en su ficha del Gestor de Modelos, estas se inyectan con prioridad máxima (`[ABSOLUTE DIRECTIVE FOR THIS SPECIFIC MODEL]`). Además, si el modelo tiene un Negativo por Defecto en la base de datos, este machaca cualquier negativo genérico para garantizar resultados óptimos.

### 2. El Modo `[LLM]` (Ingeniería de Meta-Prompts)
Si seleccionas la categoría `[LLM]` en el Arquitecto y escribes una idea (ej. "Quiero un plan de marketing para una tienda de guitarras"), el Arquitecto no responderá a la tarea: actuará como un Ingeniero de Prompts, redactando en tu mismo idioma un mega-prompt estructurado con bloques `[ROLE]`, `[CONTEXT]`, `[TASK]` y `[CONSTRAINTS]` que luego podrás ejecutar con un solo clic mediante el botón **Ejecutar LLM**.

### 3. 🤖 El Auto-Arquitecto (Enrutamiento Semántico en 1-Clic)
Diseñado para obtener el mejor resultado con "Cero Configuración":
1. Escribes tu idea en lenguaje natural y pulsas el botón del Auto-Arquitecto.
2. Tu modelo `SYS_LLM` analiza semánticamente qué quieres crear (un retrato realista, un logo vectorial, un personaje anime, una escena de acción) y lo cruza con las Etiquetas de Uso (`tags_uso`) de todos los modelos gráficos activos en tu base de datos.
3. **Magia en cadena:** Selecciona automáticamente el modelo gráfico idóneo, ajusta la relación de aspecto óptima (retrato, paisaje o cuadrado), carga los parámetros recomendados del modelo (*Steps*, *CFG*, *Sampler*), redacta el prompt profesional y dispara la renderización en ComfyUI automáticamente.

---

## 2.5. 🎲 Prompts Dinámicos y Wildcards YAML

Garty's Architect includes un motor preprocesador de Prompts Dinámicos que funciona tanto en el Arquitecto como en los envíos a GPU. Te permite introducir variabilidad infinita en tus creaciones mediante dos sintaxis:

1. **Opciones en Línea (Sintaxis de Llaves `{A|B|C}`):**
   * Puedes encerrar variantes entre llaves separadas por barras verticales. En cada generación, el motor elegirá una al azar. Incluso soporta anidamiento:
   * *Ejemplo:* Un guerrero `{medieval|futurista|vikingo}` en un bosque `{nevado|en llamas|{de día|de noche}}`
2. **Archivos Wildcard YAML (`__ruta/archivo__`):**
   * Puedes organizar listas masivas de ubicaciones, estilos, ropa o personajes dentro de archivos `.yaml` estructurados por categorías y llamarlos usando dobles guiones bajos (por ejemplo, `__corn-flakes-location__`). El motor leerá el árbol YAML y sustituirá la etiqueta por un elemento aleatorio antes de enviarlo al LLM o a ComfyUI.

---

## 2.6. 🎭 Personalidades, Roles y Temperatura Dinámica (Modo PRO / Admin)

En el modo `[CHAT]`, tus conversaciones son totalmente independientes de los modelos gráficos (nunca se contaminan con las reglas de imagen). Por defecto, te atiende la personalidad «Asistente Chat - Por defecto» (Garty), pero puedes transformar el comportamiento cognitivo del LLM seleccionando o creando Personajes desde **Panel Admin > Prompts & Personalidades**.

### Cómo diseñar un Personaje Profesional Paso a Paso
1. Abre **Panel de Administración > Prompts & Personalidades**.
2. Pulsa en **Redactar Nueva Personalidad / Prompt**.
3. En **Tipo**, selecciona *Personalidad de Chat* (`chat_personality`) y elige el Idioma.
4. **Ajuste de Temperatura Dinámica (Campo JSON Parámetros):**
   * A diferencia de otros programas donde la temperatura es fija, en Garty's Architect cada personaje puede definir su propia temperatura de inferencia en formato JSON:
     * Para un **Analista OCR, Traductor o Programador**, usa `{"temperature": 0.1}` o `{"temperature": 0.2}`. Esto vuelve al modelo quirúrgico, determinista y fiel al 100% al documento original sin inventar nada.
     * Para un **Escritor Creativo, Guionista o Director de Arte**, usa `{"temperature": 0.7}` o `{"temperature": 0.85}`.
5. **Redacción del Prompt de Sistema:** Utiliza bloques claros para acotar su comportamiento.

#### Ejemplo 1: Rol Técnico / Documental (`{"temperature": 0.1}`)
```text
Eres un especialista en extracción de texto (OCR), análisis documental y traducción técnica.
REGLAS DE ACTUACIÓN:
1. Cuando el usuario adjunte una imagen con texto o un documento, tu prioridad absoluta es extraer, transcribir o analizar su contenido con fidelidad del 100%, sin inventar, omitir ni resumir datos.
2. Mantén la estructura visual del documento original utilizando formato Markdown limpio (encabezados, listas, negritas y tablas).
3. Entrega directamente la transcripción o traducción solicitada sin introducciones robóticas.
```

#### Ejemplo 2: Rol Creativo / Cinematográfico (`{"temperature": 0.75}`)
```text
[ROL]: Eres un Director de Fotografía de cine experto trabajando como asesor visual.
[CONTEXTO]: El usuario te planteará ideas para secuencias o ilustraciones.
[TAREA]: Propón encuadres, ópticas reales (ej. Anamórfico 35mm, 85mm f/1.4), esquemas de iluminación (Chiaroscuro, Rembrandt, Cyberpunk) y paletas de color.
[RESTRICCIONES]: Responde de forma directa, apasionada y estructurada en español usando terminología cinematográfica real.
```

---

## 2.7. 🧠 Gestión de Memoria, Modelos Razonadores (`<think>`) y Búsqueda Semántica

Bajo el capó, el Súper-Chat incluye tres tecnologías transparentes que garantizan fluidez y estabilidad en sesiones largas:

*   **Ventana Deslizante de Contexto (Límite Inteligente de Tokens):**
    *   El chat mantiene una ventana de contexto de 8192 tokens (`num_ctx`). Para evitar que una conversación larga sature la VRAM o haga colapsar a Ollama, el sistema evalúa tu historial en orden inverso y reserva exactamente los últimos 16.000 caracteres (~4.000 tokens) de conversación reciente, dejando siempre otros 4.000 tokens libres para que el modelo redacte respuestas extensas sin cortarse a mitad de frase.
*   **Limpieza Automática de Modelos Razonadores (DeepSeek R1 / Qwen):**
    *   Si utilizas modelos de pensamiento profundo (*Chain-of-Thought*) que emiten bloques `<think>...</think>` o canales internos `thinking`, Garty's Architect mantiene la conexión viva en streaming con FrankenPHP y filtra automáticamente los monólogos internos al guardar en la base de datos, dejándote únicamente la respuesta final limpia.
*   **Indexación Vectorial Automática (`nomic-embed-text`):**
    *   Cada vez que generas un prompt o recibes una respuesta en el chat, el sistema genera automáticamente su huella vectorial (*embedding*) en segundo plano. Gracias a esto, desde la sección **Historial** puedes buscar por significado semántico (por ejemplo, buscar "vehículos espaciales" y encontrar un prompt antiguo que hablaba de "una nave orbitando Saturno" aunque no contenga la palabra "vehículo").