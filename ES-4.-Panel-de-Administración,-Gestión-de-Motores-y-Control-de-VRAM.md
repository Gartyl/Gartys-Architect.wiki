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

Dado que Garty's Architect es 100% agnóstico y cuenta con **fallbacks automáticos inteligentes**, la plataforma funciona a la perfección desde el primer momento sin necesidad de rellenar prácticamente nada de forma manual. Los codificadores de texto (`Text Encoders`), los `VAE`, etc., utilizan los valores predeterminados de la arquitectura en la inmensa mayoría de los casos, por lo que rara vez será necesario configurarlos de forma explícita. Del mismo modo, las reglas avanzadas del arquitecto no son obligatorias gracias a la existencia de **Prompts modulares específicos para cada tipo de arquitectura** (`SDXL`, `DiT`, etc.).

Al crear o editar un modelo, dispones de un conjunto de parámetros avanzados que automatizan por completo el comportamiento de la aplicación:

### 1. Identificación, Hash Automático e Interfaz (*Unbundled*, VAE y Text Encoders)
* **Nombre Visual y Nombre de Archivo:**
  * Para ComfyUI, escribe el nombre exacto del archivo incluyendo su extensión (ej. `juggernautXL_v9.safetensors` o `minimax_h3_q4_k_m.gguf`). Si está dentro de una subcarpeta de `unet`, indícalo (ej. `Flux/flux1-dev.safetensors`).
  * Para Ollama, escribe el tag exacto que devuelve el comando `ollama list` (ej. `qwen2.5-vl:7b` o `deepseek-r1:14b`).
* **Motor y Categoría (Rol del Sistema):**
  * Define si pertenece a `ollama` (`LLM`, `SYS_LLM`, `SYS_VISION`) o a `comfyui` (`Checkpoints`, `Flux / DiT`, `Video`, `SYS_REFINER`).
* **Casilla «Modelo Desmembrado (Unbundled / UNET)»:**
  * *¿Cuándo es necesario?* Tras exhaustivas pruebas en la plataforma, este interruptor raramente es necesario activarlo en los modelos actuales ya que el sistema detecta de forma nativa la estructura interna del archivo físico en disco. Se reserva exclusivamente para casos de arquitecturas muy particulares que exijan separar de forma manual el UNET de los componentes de codificación.
* **Hash de Civitai (Autodetección y Modo Manual):**
  * Por defecto, el sistema calcula automáticamente el hash SHA-256 (`AutoV2`) del archivo en disco de forma interna. No obstante, si estás utilizando una **compilación alternativa o recompilada** del modelo (cuyo binario o cabecera difiere de la oficial en Civitai), puedes introducir y sobrescribir el hash de forma manual en esta casilla para asegurar el reconocimiento de la ficha.
* **Campos VAE Requerido y Text Encoders:**
  * Opcionales. Permiten especificar un archivo VAE o codificadores de texto concretos únicamente si quieres desviar el comportamiento por defecto de la arquitectura.

### 2. Ajustes de Fábrica y Control de Fragmentos de Vídeo (*Max Frames*)
Puedes definir los valores óptimos de renderizado y la gestión de memoria temporal para cada modelo:
* **Default Steps, Default CFG, Default Sampler, Default Scheduler y Default Denoise:**
  * Configuran los valores predeterminados al seleccionar el modelo en el Estudio Gráfico.
* **Límite de Frames por Fragmento de Vídeo (`limites_frames`):**
  * Permite indicar de forma personalizada el tamaño máximo de cada bloque de fotogramas por fragmento adaptado a cada modelo y resolución (*SD / HD / FHD*). Gracias al sistema de **fallbacks automáticos**, si dejas este campo en blanco, Garty's Architect aplicará de manera inteligente los tramos seguros óptimos en función de la VRAM y la arquitectura del motor sin que tengas que convertirlo en una tarea compleja.

### 3. Inteligencia Específica del Modelo (Tags, Reglas Arquitecto y Negativo Fijo)
Gracias a los prompts modulares integrados, la configuración manual aquí es totalmente opcional:
* **Etiquetas de Uso (`tags_uso`):** Palabras clave para que el Auto-Arquitecto seleccione el modelo idóneo.
* **Reglas del Arquitecto (`reglas_arquitecto`):** Instrucciones de ingeniería de prompts exclusivas para el modelo seleccionado.
* **Prompt Negativo por Defecto (`default_negative`):** Sobrescribe cualquier sugerencia del LLM aplicando un negativo fijo.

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