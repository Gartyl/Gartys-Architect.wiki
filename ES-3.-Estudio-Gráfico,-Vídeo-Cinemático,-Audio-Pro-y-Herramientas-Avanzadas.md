# 🎨 3. Estudio Gráfico, Vídeo Cinemático, Audio Pro y Herramientas Avanzadas

El Estudio Multimedia es el motor de producción de Garty's Architect. Aquí es donde los prompts estructurados cobran vida en forma de imágenes de alta resolución, secuencias de vídeo cinematográfico, voces clonadas y paisajes sonoros. Toda la interfaz ha sido diseñada para abstraer la complejidad de cientos de nodos y cables de ComfyUI, poniéndolos a tu alcance mediante paneles limpios, modulares e inteligentes.

---

## 3.1. Configuración Base, Perfiles de Modelo y Estilos

Antes de desplegar los módulos de inyección neuronal, conviene dominar los controles fundamentales del panel de generación:

* **Perfiles Inteligentes por Modelo (Autoconfiguración):**
  * Cada vez que seleccionas un modelo distinto en el desplegable principal (sea un Checkpoint clásico o una arquitectura desmembrada *Unbundled* como Flux o Chroma), la interfaz consulta la base de datos y ajusta automáticamente los Pasos (*Steps*), el CFG Scale, el Sampler, el Scheduler y el Denoise óptimos que hayas guardado para ese modelo.

* **Proporción Inteligente (Aspect Ratio Dinámico):**
  * No necesitas memorizar resoluciones en píxeles. Al elegir una proporción (1:1 Cuadrado, 16:9 Cine, 9:16 Vertical, 4:3, etc.), el motor calcula la resolución nativa ideal según la familia del modelo activo:
    * **Arquitectura SD 1.5:** Escala sobre base 512px (ej. 512x512 o 512x768).
    * **Arquitecturas SDXL, Flux y DiT:** Escala sobre base 1024px (ej. 1024x1024, 1344x768 o 832x1216).

* **Semilla (`Seed`) y Reproducibilidad:**
  * Por defecto trabaja en `-1` (Aleatoria) para ofrecer un resultado inédito en cada disparo. Si una generación te encanta y deseas iterar sobre ella (por ejemplo, cambiar solo la expresión facial o la iluminación manteniendo exactamente la misma composición), copia la Semilla desde los metadatos de tu Historial/Galería y pégala en este campo.

* **Ajustes de Motor (`Samplers` y `Schedulers`):**
  * Puedes desplegar el panel técnico para sobrescribir los valores en cualquier momento:
    * 💡 *Recomendación para SDXL Fotorealista:* `dpmpp_2m_sde` + `karras` (25–35 pasos, CFG 5.0–7.0).
    * 💡 *Recomendación para Flux / Modelos Destilados:* `euler` + `simple` o `beta` (20–28 pasos, CFG 1.0–3.5).

* **Cadena de LoRAs (Apilamiento Dinámico):**
  * Añade uno o varios modificadores LoRA simultáneamente y regula su peso individual (*Strength*). El backend conectará los nodos en serie dentro de ComfyUI y registrará qué LoRAs y qué pesos exactos utilizaste dentro de los metadatos de la imagen resultante.

> 💡 **Tip Pro (Autodetección y Etiquetas Trigger Personalizadas):**
Al cargar un LoRA, el sistema intentará escanear automáticamente las metadatos internos del archivo en busca de sus palabras clave (Trigger Words). Sin embargo, muchos archivos no las incluyen o prefieres definir tus propias etiquetas maestras. Para ello, puedes crear un archivo de texto plano con la misma ruta y nombre exacto del LoRA, pero cambiando la extensión a .txt (por ejemplo, mi_lora_secreto.txt junto a mi_lora_secreto.safetensors). Cualquier instrucción, prompt o palabra clave que escribas dentro de ese .txt aparecerá reflejada al instante como ayuda visual en el panel cuando cargues el LoRA desde la interfaz.

* **Estilos y Presets Acumulables (Multi-Style Stacking):**
  * Selecciona uno o varios estilos visuales predefinidos desde el selector de estilos (ej. *Fooocus Cinematic*, *Cyberpunk Neon*, *Analogue Film*, *Art Deco*). Puedes apilar varios a la vez: el motor fusionará sus plantillas positivas y negativas con tu prompt principal de forma transparente en el momento del disparo.

* **Barra Inferior de Carga (Wildcards y Bandeja Multicarga):**
  * 🎲 **Selector de Wildcards:** Inserta comodines dinámicos (`.yaml`) en tu prompt con un clic para obtener variaciones sorpresa en lotes de imágenes.
  * 🗂️ **Bandeja Multicarga (Multi-Tray):** Abre un cajón especial que permite cargar múltiples imágenes de referencia a la vez, indispensable tanto para promediar estilos en IP-Adapter como para inyectar múltiples referencias de personajes/objetos en MiniMax H3 Video.

---

## 3.2. 🎬 Estudio de Vídeo Cinemático (Wan 2.1/2.2, LTX, Hunyuan 2.1 y MiniMax H3)

Desbloqueado en la versión PRO, el motor de vídeo de Garty's Architect adapta dinámicamente la estructura interna de ComfyUI según la arquitectura de vídeo seleccionada, incluyendo parches automáticos de gestión de VRAM (*LowVRAM Attention*, *Chunk FeedForward* y *SageAttention*).

### 1. Controles Temporales y Formatos de Exportación
* **FPS (Frames Per Second) y Duración:**
  * Controla la cadencia temporal de la animación (16 FPS, 24 FPS estándar cinematográfico, o 30 FPS).
  * *Traducción inteligente de tiempo:* Mientras motores como Wan o Hunyuan trabajan por número exacto de fotogramas, cuando seleccionas MiniMax H3, el backend convierte automáticamente tus fotogramas a segundos reales y aplica la fórmula matemática de cuantización temporal (múltiplos de 17 + 5) exigida por su arquitectura interna.
* **Formato de Salida Nativo:**
  * **MP4 (H.264 / yuv420p):** El estándar profesional de máxima compatibilidad con pista de audio integrada y metadatos embebidos.
  * **WebP Animado:** Ideal para previsualizaciones ligeras en bucle sin sonido.

### 2. Capacidades Exclusivas del Motor MiniMax H3 en Garty's Architect
Cuando seleccionas cualquiera de tus modelos MiniMax H3 en el selector de vídeo:
* **Soporte Híbrido `.safetensors` y `.gguf`:** El sistema detecta automáticamente la extensión del archivo y conmuta al vuelo entre el cargador estándar `UNETLoader` y el cargador cuantizado `UnetLoaderGGUF` sin que tengas que cambiar de workflow.
* **Puenteo Inteligente de LoRAs:** Si añades un LoRA de la carpeta `minimax_h3/`, el motor lo inserta en la cadena neuronal; si no usas ningún LoRA, destruye el nodo intermedio y puentea el flujo directamente hacia `SageAttention` para no desperdiciar memoria ni provocar errores en ComfyUI.
* **Inyección Multimodal Multicarga (`ReferenceToVideo` — Hasta 9 Imágenes):**
  * Si generas solo con texto, actúa en modo *Text-to-Video*.
  * Si subes una imagen principal o cargas hasta 9 imágenes en la Bandeja Multicarga, Garty's Architect reconfigura automáticamente el nodo central a `MiniMaxH3ReferenceToVideo` y conecta cada foto de tu bandeja como una entrada independiente (`ref_image_0` a `ref_image_8`). Esto te permite pasarle en un mismo disparo la foto del protagonista, la foto de un segundo personaje, un objeto concreto y el escenario para que el vídeo los combine todos en la misma escena.

---

## 3.3. 🔊 Estudio de Audio, Clonación de Voz y Foley Sincronizado (PRO)

Mucho más que un simple lector de texto: Garty's Architect incorpora una estación completa de producción sonora dividida en dos grandes áreas (Estudio de Voz / Clonación y Música / Efectos SFX y Foley) con herramientas de inteligencia artificial dedicadas.

### 1. 🪄 El Botón «Maestro Musical IA» (Prompt Engineering Acústico)
Los motores generadores de sonido y música (como Stable Audio o Hunyuan Foley) exigen descripciones técnicas en inglés detallando instrumentos, BPM, reverberación, texturas o frecuencias.
* Escribe una idea sencilla en tu idioma en la caja de audio (ej. *"Pasos lentos sobre grava mojada con tormenta de fondo"* o *"Base synthwave ochentera melancólica"*) y pulsa el botón **🪄 Maestro IA**.
* Tu modelo `SYS_LLM` traducirá y transformará tu idea en una partitura descriptiva profesional en inglés lista para renderizar.

### 2. 🎙️ Estudio de Voz (TTS) y los 4 Motores de Clonación
Puedes escribir cualquier guion en *Texto a Locutar*, elegir el Idioma de pronunciación (Español, Inglés, Francés, Alemán, Ruso, Chino, etc.), definir el Tono/Emoción (Calmado, Feliz, Triste, Enfadado, Susurro...), ajustar la Velocidad y activar el filtro de *Eliminar silencios*.

Además, cuentas con una Biblioteca de Voces Guardadas (`/voces`) donde puedes almacenar tus muestras `.wav` favoritas con su transcripción para reutilizarlas con un solo clic, o subir un audio de referencia temporal al vuelo.

| Motor de Voz | Especialidad Principal | ¿Cómo funciona en Garty's Architect? |
| :--- | :--- | :--- |
| 🌟 **MiniMax H3 (Clonación Nativa 20B)** | Máximo realismo y Clonación Multilingüe (*Cross-Lingual*) | Te permite elegir entre todos los modelos MiniMax que tengas instalados. **Truco exclusivo de rendimiento:** cuando lo usas desde el Estudio de Voz, el backend desactiva el renderizado de vídeo (`VAEDecode` y `VHS_VideoCombine`) para generar solo el canal de audio a máxima velocidad y mínimo consumo de VRAM. Además, incluye un preprocesador FFmpeg automático que limpia silencios iniciales y recorta muestras largas a 4.5s al vuelo para garantizar una clonación pura sin duplicaciones. |
| **OmniVoice (Híbrido Dual: Clonación + Zero-Shot)** | Excelente dicción en Español y Diseño de Voces desde cero | Funciona en Modo Dual Inteligente:<br>- **Sin audio de referencia (*Voice Design*):** Crea una voz nueva desde cero combinando tus desplegables de Género, Edad (Niño, Joven, Adulto, Anciano) y Estilo (Normal / Susurro).<br>- **Con audio de referencia (*Text to Speech*):** Clona el timbre de tu muestra de voz aplicando el motor fonético multilingüe de OmniVoice. |
| **IndexTTS-2** | Control Emocional Profundo | Clona la voz de referencia permitiendo modular vectores emocionales (Alegría, Tristeza, Ira, Calma) sobre la locución resultante. |
| **F5-TTS (Legacy)** | Velocidad Ultrarrápida | Motor clásico de clonación rápida basada en *Flow-Matching* (requiere audio de referencia y su transcripción). |

### 3. 🎸 Música, Efectos (SFX) y Sonorización de Vídeo (Foley)
Al conmutar el selector superior del panel de audio a *Música / Efectos*, dispones de dos motores especializados:
* **🎬 HunyuanVideo-Foley (Efectos y Ambiente Sincronizados con Vídeo):**
  * Diseñado para dar vida sonora a vídeos mudos (generados con Wan, LTX o subidos desde tu PC). Ve el vídeo fotograma a fotograma y genera los ruidos de pasos, golpes, viento, agua o ambiente exactamente en el instante en que ocurren en pantalla, guiado por tu descripción de texto.
* **🎵 Stable Audio Open (Música e Instrumentales):**
  * Generador de pistas musicales, loops, sintetizadores y paisajes instrumentales de hasta 47 segundos de duración con calidad de estudio.

### 4. 🔗 Fusión Audiovisual y Sincronización Labial (Lip-Sync)
En la parte inferior del Estudio de Audio dispones de los interruptores de integración con vídeo:
* **Sincronizar / Acoplar con el Vídeo actual:** Toma el vídeo que tengas cargado en el visor principal y fusiona automáticamente la nueva pista de voz o de efectos Foley dentro del contenedor `.mp4`.
* **Sincronización de Labios (Wav2Lip):** Detecta el rostro del personaje en tu imagen o vídeo y anima el movimiento de la boca y la mandíbula para que articule cada sílaba del audio generado.

---

## 3.4. 🎭 Herramientas de Inyección Neuronal (PRO)

Estos módulos interceptan el flujo de difusión antes de que se forme la imagen para forzar su geometría o transferir un estilo artístico concreto:

### 1. ControlNet Studio (Control Geométrico y Estructural)
Obliga a la IA a respetar las líneas, la profundidad tridimensional o la postura humana de una imagen guía:
* **Canny / Lineart (Bordes y Dibujo):** Extrae el contorno lineal de tu imagen de referencia. Ideal para rediseñar interiores, cambiar los materiales de un producto o colorear bocetos manteniendo su silueta intacta al milímetro.
* **Depth (Mapa de Profundidad 3D):** Calcula un mapa Z de distancias (qué está cerca y qué está lejos). Perfecto para conservar la perspectiva arquitectónica y el volumen de una escena cambiando por completo los objetos y el estilo.
* **DWPose (Esqueleto y Expresión Humana):** Detecta articulaciones del cuerpo, posición de los dedos de las manos y gestos faciales. Es la herramienta definitiva para que tu personaje adopte exactamente la misma postura que una fotografía de referencia.
* **Modo de Control (Control Mode):** Define la prioridad entre texto y geometría (*Equilibrado*, *Priorizar mi Prompt* o *Priorizar Forma/ControlNet*).

### 2. IP-Adapter (Transferencia de Estilo y Composición sin LoRAs)
Inyecta el ADN visual, la paleta cromática o la estética de una o varias imágenes directamente en el modelo:
* **Sinergia con SYS_VISION:** Al activar IP-Adapter, tu modelo de visión local analiza silenciosamente las referencias para reforzar la coherencia contextual.
* **Promedio de Estilo con la Bandeja Multicarga:** Puedes subir hasta 4 imágenes distintas a la Bandeja Multicarga; el motor promediará sus pesos visuales para crear una estética híbrida única.
* **Modos de Inyección (Weight Type):**
  * **Estándar (Lineal):** Equilibra el contenido y la estética de la imagen de referencia con tu prompt.
  * **Solo Estilo (Style Transfer):** Copia la técnica pictórica, iluminación y paleta de colores (ej. acuarela, óleo, *cel-shading*), pero ignora los objetos de la foto original para dibujar lo que pidas en tu prompt.
  * **Solo Composición:** Mantiene la distribución espacial y el encuadre general ignorando los colores originales.

---

## 3.5. 🖌️ Herramientas de Edición, Restauración y Post-Procesado (PRO)

### 1. 👤 ReActor (Clonado de Rostros / Face Swap)
Sustituye el rostro de cualquier personaje generado por la cara exacta de una fotografía de referencia:
* **Restauración Facial Integrada (CodeFormer / GFPGAN):** Aplica un pase de reconstrucción neuronal sobre la cara transferida para asegurar poros, ojos y dientes nítidos a alta resolución.
* **Modo Generativo vs. Modo Puro (Standalone):**
  * *Desmarcando «Modo Puro»:* Genera una imagen nueva desde cero con tu prompt y le inyecta la cara elegida al terminar.
  * *Marcando «Modo Puro»:* No gasta tiempo generando una imagen nueva. Toma la fotografía que hayas subido al lienzo principal, reemplaza únicamente el rostro por el de tu referencia y te devuelve la foto original con el fondo, la ropa y la iluminación 100% intactos.

### 2. 🎨 Lienzo Interactivo de Inpaint y Outpaint
* **Inpaint (Retoque Quirúrgico con Máscara):** Pinta con el pincel directamente sobre la zona de la imagen que deseas modificar o corregir, escribe en el prompt qué debe aparecer ahí y regula la Fuerza de Cambio (*Denoise*):
  * *0.20 – 0.45 (Sutil):* Cambia el color de unos ojos, corrige un defecto en la piel o añade un pequeño accesorio respetando la estructura original.
  * *0.60 – 0.85 (Estructural):* Reemplaza objetos enteros, cambia la vestimenta de un personaje o transforma el fondo pintado.
* **Outpaint (Expansión de Lienzo):** Amplía los márgenes exteriores de una fotografía o ilustración para cambiar su formato (por ejemplo, convertir un retrato vertical en un plano panorámico 16:9), dejando que la IA imagine y dibuje coherentemente el entorno circundante.

### 3. 🔍 ADetailer (Reconstrucción Automática de Rostros)
Cuando generas planos generales o de cuerpo entero, los rostros ocupan muy pocos píxeles en el latente inicial y suelen salir borrosos o con ojos asimétricos.
* Al activar ADetailer, una red de detección localiza automáticamente cada rostro presente en la imagen recién generada, lo recorta internamente, lo re-renderiza a alta resolución utilizando tu modelo `SYS_REFINER` y lo vuelve a fundir sin costuras en la imagen original.
* ⚠️ *Consejo Crítico con LoRAs de Personajes:* Si estás usando un LoRA de una persona real o un personaje muy específico, mantén el Denoise de ADetailer entre `0.20` y `0.30`. Un valor superior reescribiría las facciones con las del modelo `SYS_REFINER`, haciendo que se pierda el parecido facial del LoRA.

### 4. 🛠️ Utilidades Directas de Estudio (DDColor, Rembg y Upscale)
* **🎨 DDColor (Colorización Neural de Fotos Antiguas):** Sube una fotografía histórica o en blanco y negro, activa el *Modo Puro* y la red neuronal reconstruirá la crominancia natural de pieles, cielos, vegetación y tejidos automáticamente.
* **✂️ Rembg (Recorte Inteligente de Fondo Transparente):** Aísla al sujeto principal (personas, productos, logotipos o vehículos) eliminando el fondo en segundos y entregando un archivo `.png` con canal alfa transparente listo para diseño gráfico o para usar como referencia limpia en IP-Adapter.
* **📐 Upscale (Escalado de Alta Definición por Bloques):** Multiplica la resolución final de tu obra (1.5x o 2.0x) mediante modelos de superresolución (ESRGAN / Ultimate SD Upscale), añadiendo micro-texturas nítidas sin agotar la memoria VRAM gracias al procesado por teselas (*tiling*).