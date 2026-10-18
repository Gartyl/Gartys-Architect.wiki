# ⚙️ 4. Panel de Administración, Gestión de Motores y Control de VRAM

El Panel de Administración es la sala de máquinas de Garty's Architect. Desde aquí conectas tus archivos físicos locales con la interfaz gráfica, defines las reglas de ingeniería de prompts de cada modelo, controlas cómo se libera la memoria VRAM entre Ollama y ComfyUI, editas traducciones en vivo y actualizas la plataforma.

---

## 4.1. ⬇️ Descargador Directo Integrado (Civitai API)

Para ahorrarte el proceso manual de descargar archivos pesados en el navegador y moverlos entre carpetas, Garty's Architect incorpora un cliente de descarga directa conectado a Civitai con barra de progreso en tiempo real.

> 📌 **Requisito previo:** Asegúrate de haber introducido tu `API_KEY` de Civitai dentro de tu archivo `config.php` para autorizar descargas de modelos que requieran inicio de sesión.

### ¿Cómo funciona el enrutamiento inteligente de descargas?
1. Introduce el Nombre Visual con el que quieres identificar el modelo, pega la URL de descarga de Civitai y selecciona la Categoría de Destino.
2. El sistema conectará con Civitai mostrando el porcentaje de descarga en vivo y guardará el archivo `.safetensors` directamente dentro de la subcarpeta correspondiente de tu instalación de ComfyUI (`COMFY_MODELS_DIR`):
   * `ckpt_sdxl` / `ckpt_sd15` $\rightarrow$ Se guarda en `/models/checkpoints/` y se registra automáticamente en la base de datos como *Checkpoints*.
   * `unet_flux` / `unet_video` $\rightarrow$ Se guarda en `/models/unet/`, se registra en la base de datos anteponiendo el prefijo `unet/` y activa automáticamente la casilla *Es Unbundled (Desmembrado)* para que el orquestador sepa que debe cargarlo como UNET puro.
   * `lora_sdxl` / `lora_flux` / `lora_sd15` / `lora_video` $\rightarrow$ Se descarga directamente en `/models/loras/` y queda disponible al instante en los selectores de LoRA sin ensuciar el listado de modelos principales.

---

## 4.2. 🧠 Gestión Avanzada de Motores IA (Pestaña «Motores IA»)

Dado que Garty's Architect es 100% agnóstico, desde esta pestaña puedes registrar, editar, encender/apagar (*Activo*) o eliminar cualquier modelo de Ollama o ComfyUI que tengas en tu disco duro.

Al crear o editar un modelo, dispones de un conjunto de parámetros avanzados que automatizan por completo el comportamiento de la aplicación:

### 1. Identificación y Arquitectura (*Unbundled*, VAE y Text Encoders)
* **Nombre Visual y Nombre de Archivo:**
  * Para ComfyUI, escribe el nombre exacto del archivo incluyendo su extensión (ej. `juggernautXL_v9.safetensors` o `minimax_h3_q4_k_m.gguf`). Si está dentro de una subcarpeta de `unet`, indícalo (ej. `unet/flux1-dev.safetensors`).
  * Para Ollama, escribe el tag exacto que devuelve el comando `ollama list` (ej. `qwen2.5-vl:7b` o `deepseek-r1:14b`).
* **Motor y Categoría (Rol del Sistema):**
  * Define si pertenece a `ollama` (`LLM`, `SYS_LLM`, `SYS_VISION`) o a `comfyui` (`Checkpoints`, `Flux / DiT`, `Video`, `SYS_REFINER`).
* **Casilla «Modelo Desmembrado (Unbundled / UNET)»:**
  * *Desmarcada (0):* Para Checkpoints clásicos todo-en-uno (SD 1.5 o SDXL) que llevan el modelo, el CLIP y el VAE empaquetados en un único archivo.
  * *Marcada (1):* Obligatoria para arquitecturas modernas de difusión por transformadores (Flux, Chroma, Z-Image, Qwen-Image, Anima, Wan, Hunyuan, MiniMax). Al activarla, le indicas a Garty's Architect que debe construir el workflow separando el cargador de pesos (`UNETLoader` o `UnetLoaderGGUF`) de los codificadores de texto y del VAE.
* **Campos VAE Requerido y Text Encoders:**
  * Permiten especificar qué archivo VAE exacto (ej. `ae.safetensors`) y qué codificadores de texto (ej. `t5xxl_fp8_e4m3fn.safetensors`, `clip_l.safetensors`) necesita ese modelo concreto. Así puedes convivir con múltiples arquitecturas DiT distintas sin tener que recablear nada a mano.

### 2. Ajustes de Fábrica del Modelo (Autoconfiguración de Interfaz)
Puedes definir los valores óptimos de renderizado para cada modelo:
* **Default Steps, Default CFG, Default Sampler, Default Scheduler y Default Denoise:**
  * Si rellenas estos campos en la ficha de un modelo, cada vez que lo elijas en el Estudio Gráfico la interfaz cambiará sola sus controles a estos valores exactos (por ejemplo, poniendo CFG 1.0 y `euler` + `simple` automáticamente al elegir Flux, y volviendo a CFG 6.0 y `dpmpp_2m_sde` + `karras` al cambiar a un modelo SDXL). Si los dejas en blanco, el sistema respetará los valores generales que tengas en pantalla.

### 3. Inteligencia Específica del Modelo (Tags, Reglas Arquitecto y Negativo Fijo)
Aquí es donde dotas de «cerebro propio» a cada modelo gráfico:
* **Etiquetas de Uso (`tags_uso`):** Palabras clave separadas por comas (ej. `fotorealismo, retratos, cine, piel detallada` o `anime, chibi, ilustración 2D, logos`). El Auto-Arquitecto (Varita Mágica) lee este campo para decidir qué modelo de tu colección es el más adecuado para cada petición del usuario.
* **Reglas del Arquitecto (`reglas_arquitecto`):**
  * Instrucciones de ingeniería de prompts exclusivas para este modelo. Cuando este modelo esté seleccionado y uses el Arquitecto o el comando `/img`, este texto se inyectará con prioridad máxima bajo la etiqueta `[ABSOLUTE DIRECTIVE FOR THIS SPECIFIC MODEL]`.
  * *Ejemplo práctico:* Si tienes un modelo como Anima Base o Pony que exige empezar siempre con `score_9, score_8_up` y usar etiquetas de Gelbooru sin guiones bajos, escríbelo aquí y el LLM obedecerá esa regla únicamente cuando generes con ese modelo.
* **Prompt Negativo por Defecto (`default_negative`):**
  * Prioridad Dios. Si escribes un prompt negativo en esta casilla, Garty's Architect ignorará y machacará cualquier prompt negativo que intente sugerir el LLM, inyectando siempre tu negativo verificado. Si lo dejas vacío, el sistema actuará de forma inteligente (vaciando negativos en Flux/Vídeo o aplicando un negativo universal de seguridad en SD 1.5/SDXL).

---

## 4.3. 🔋 Gestión Inteligente de VRAM (`keep_alive`)

Uno de los mayores problemas al trabajar con IA local en una sola GPU es que Ollama y ComfyUI compiten por la misma memoria de vídeo (VRAM). Garty's Architect resuelve esto mediante el parámetro **Keep Alive** en la ficha de tus modelos de Ollama:

| Valor en Keep Alive | Comportamiento en la Memoria VRAM | ¿Cuándo usarlo? |
| :--- | :--- | :--- |
| **0 (Descarga Inmediata)** | En cuanto Ollama termina de redactar el prompt, expulsa el modelo de la VRAM al instante (0 segundos), dejando el 100% de tu tarjeta gráfica libre para que ComfyUI renderice la imagen o el vídeo sin errores *Out of Memory*. | Recomendado para modelos `SYS_LLM` y `SYS_VISION` cuando vas a generar imagen, vídeo o audio pesado en ComfyUI. |
| **5 o 10m (Temporal)** | Mantiene el modelo cargado en VRAM durante 5 o 10 minutos tras la última pregunta para que te responda al instante en una conversación, y lo descarga después si no lo usas. | Ideal para tus modelos de Chat Principal (es el valor por defecto en modo `[CHAT]`). |
| **-1 (Permanente)** | Clava el modelo en la VRAM de forma indefinida hasta que apagues el ordenador o cierres Ollama. | Solo si tienes una GPU con muchísima VRAM (24 GB+) o usas un modelo ultraligero de 1B–3B parámetros. |

---

## 4.4. 🗑️ Borrado en Doble Capa (Con Protección de Papelera de Windows)

Cuando eliminas un modelo desde la tabla de Motores IA, el sistema te permite elegir entre dos niveles de borrado:

1. **Borrado Lógico (Solo Base de Datos):** Desvincula el modelo de la interfaz de Garty's Architect, pero deja el archivo `.safetensors` intacto en tu disco duro por si lo sigues usando en ComfyUI por separado.
2. **Borrado Físico Completo (Casilla «Borrar también del disco duro»):**
   * *Si el modelo es de Ollama:* Garty's Architect se conecta automáticamente a la API interna de Ollama (`DELETE /api/delete`) y purga los archivos blob del disco para liberar tus gigabytes al instante.
   * *Si el modelo es de ComfyUI:* En lugar de destruir el archivo de forma irreversible con un borrado agresivo, Garty's Architect invoca un comando nativo de PowerShell (`SendToRecycleBin`) que envía el archivo `.safetensors` a la Papelera de Reciclaje de Windows. Así liberas espacio o limpias tu catálogo con la tranquilidad de poder restaurarlo de la papelera si te equivocaste de modelo.

---

## 4.5. 🎭 Gestor de Prompts, Reglas de Sistema y Personalidades

En la pestaña **Prompts & Personalidades**, tienes acceso completo a la tabla maestra (`personalidades_prompts`) que gobierna el comportamiento lingüístico de toda la aplicación:

* **Tipos de Prompts Gestionables:**
  * `core_architect` (Reglas Base): El núcleo JSON del Arquitecto de Prompts.
  * `estilo_sd15`, `estilo_sdxl`, `estilo_flux`, `estilo_video`: Las directrices estilísticas de cada familia de generación.
  * `sys_prompt_chat` (Sistema Chat Directo) y `chat_default` (Asistente por Defecto): Los prompts base para cada idioma activo.
  * `chat_personality` (Personalidades de Chat): Tus especialistas personalizados (Ingeniero, Analista OCR, Director de Cine, etc.).
  * `seed_video`: Plantillas de movimiento y dinámicas cinematográficas para vídeo.
* **Funciones Rápidas:** Puedes Activar/Desactivar cualquier prompt con un interruptor sin borrarlo, ajustar sus **Parámetros JSON** (como `{"temperature": 0.2}`) o usar el botón **Duplicar (Copia)** para experimentar con variaciones de un prompt de sistema teniendo siempre una copia de respaldo desactivada.

---

## 4.6. 🌍 Editor de Idiomas en Caliente (Localización Sin Código)

Garty's Architect es nativamente multilingüe y almacena sus diccionarios en la carpeta `/lang/` junto con sus metadatos en `idiomas_meta.json`.

Desde la pestaña **Idiomas** (exclusiva para el rol Administrador):
* **Edición en Tiempo Real:** Selecciona cualquier idioma instalado (`es`, `en`, `ca`, etc.) para cargar su diccionario completo en el editor integrado. Puedes cambiar cualquier texto, botón o mensaje de error y guardar al instante (el sistema incorpora un validador de seguridad que impide guardar si se borra por accidente la cabecera `<?php`).
* **Creación de Nuevos Idiomas:** ¿Quieres traducir la interfaz al francés (`fr`), alemán (`de`) o italiano (`it`)? Simplemente introduce el código ISO de 2 letras, el nombre legible del idioma, pega la estructura traducida y el nuevo idioma aparecerá automáticamente en el selector superior de toda la aplicación.

---

## 4.7. 🔄 Actualizador Automático Blindado (GitHub OTA Updater)

Para que nunca tengas que reinstalar el programa ni perder tus configuraciones cuando salga una nueva versión:

1. **Comprobación Silenciosa (`check_update`):** Al iniciar, el sistema consulta con un timeout ultrarrápido (3 segundos, para no penalizar equipos sin internet) el archivo `version.json` del repositorio oficial en GitHub y lo compara con tu versión local (`APP_VERSION`).
2. **Actualización en 1-Clic con Lista Negra de Protección:**
   * Cuando hay una nueva versión disponible y pulsas *Actualizar*, el motor descarga el paquete `.zip` oficial y actualiza todos los módulos, scripts e interfaces saltándose estrictamente tus archivos y carpetas personales:
     * 🛡️ **Archivos Intocables:** `config.php`, `database.sqlite`, `ia_prompts.sqlite` e `ia_prompts.db`.
     * 🛡️ **Carpetas de Usuario Blindadas:** `/data/` (tu base de datos), `/galeria/` (todas tus imágenes, vídeos y audios) y `/voces/` (tus muestras de clonación vocal).