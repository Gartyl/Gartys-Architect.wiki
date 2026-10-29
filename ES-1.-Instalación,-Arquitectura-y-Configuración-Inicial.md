# 🚀 1. Instalación, Arquitectura y Configuración Inicial

¡Bienvenido a la documentación oficial de **Garty's Architect**! Esta guía técnica te llevará paso a paso por la instalación, la conexión de motores locales y la configuración óptima de tu entorno de trabajo.

---

## 1.1. ¿Qué es exactamente Garty's Architect? (Filosofía del Sistema)

Garty's Architect no es un contenedor cerrado ni un servicio en la nube; es un **orquestador local de alto rendimiento** (Frontend + Backend inteligente).

Actúa como el puente de mando unificado de un estudio de producción audiovisual e inteligencia artificial: gestiona bases de datos de prompts, historiales vectoriales, flujos de trabajo (*workflows*) dinámicos, recortes de audio, inyección de nodos al vuelo y control de memoria VRAM. Para funcionar, se comunica localmente con dos motores independientes que deben estar ejecutándose en tu equipo (o en tu red local):

*   🧠 **El Motor Lógico (Ollama):** Encargado del razonamiento conversacional, la ingeniería de prompts (Modo Arquitecto), el análisis óptico de documentos/imágenes (Visión), la dirección musical (Maestro Musical IA) y la indexación vectorial para búsquedas semánticas.
*   🎨 **El Motor de Renderizado (ComfyUI):** El músculo gráfico y acústico en segundo plano. Garty's Architect construye y modifica *workflows* en formato JSON en tiempo real y se los inyecta a la API de ComfyUI para renderizar imágenes, vídeos, clonaciones de voz y efectos de sonido sin que tengas que tocar un solo cable ni nodo.

---

## 1.2. Requisitos Previos del Sistema

Antes de iniciar Garty's Architect, asegúrate de contar con los siguientes componentes en tu sistema operativo (Windows 10/11 de 64 bits recomendado):

1. **Ollama (Activo):**
   * Descárgalo desde [ollama.com](https://ollama.com).
   * Debe estar ejecutándose en segundo plano (icono de la llama en la barra de tareas) escuchando en su puerto por defecto: `11434`.
2. **ComfyUI (Activo):**
   * Compatible tanto con la versión *Standalone Portable* de Windows como con instalaciones manuales.
   * Debe estar ejecutándose y escuchando en su puerto por defecto: `8188` (ej. `http://127.0.0.1:8188`).
   * *Importante para la comunicación:* Asegúrate de iniciarlo añadiendo el parámetro `--enable-cors-header "*"` en su archivo de lanzamiento (`.bat`) para evitar errores de acceso denegado (403) desde la interfaz web.
3. **FFmpeg (Recomendado para el Estudio de Audio/Vídeo):**
   * Necesario para que el motor interno de Garty's Architect realice recortes automáticos de muestras vocales (4.5s para MiniMax H3), limpieza de silencios iniciales y fusión de pistas de audio con vídeo.
   * *Nota:* Si ya usas nodos de vídeo en ComfyUI (como `VideoHelperSuite`), es muy probable que ya tengas FFmpeg en las variables de entorno (`PATH`) de tu Windows.

---

## 1.3. Descarga y Despliegue Portátil

Garty's Architect es 100% portátil y autónomo. No necesitas instalar Python, ni servidores Apache/XAMPP, ni bases de datos MySQL, ni Docker. La aplicación integra su propio servidor de alto rendimiento preconfigurado (`FrankenPHP + SQLite3`) gobernado por un lanzador nativo.

1. Dirígete a la sección **Releases** del repositorio oficial en GitHub.
2. Descarga el paquete `.zip` correspondiente a la última versión estable.
3. Extrae todo el contenido en una ruta limpia de tu disco duro (por ejemplo: `C:\GartysArchitect\` o `D:\IA\GartysArchitect\`).
4. ⚠️ **Importante sobre permisos de Windows:** NUNCA descomprimas la aplicación dentro de carpetas protegidas por el sistema como `C:\Archivos de programa\`, `C:\Program Files (x86)\` o `C:\Windows\`. El motor interno necesita permisos de lectura y escritura constantes para guardar tu base de datos SQLite, las imágenes de tu galería, las muestras de voz y las actualizaciones automáticas.

---

## 1.4. Configuración del Archivo `config.php` (Paso Crítico)

Para que Garty's Architect pueda leer tu catálogo de modelos, LoRAs, VAEs y ControlNets directamente desde tu instalación actual de ComfyUI sin duplicar gigabytes de archivos en tu disco duro, debes enlazar ambas rutas en el archivo de configuración.

1. Abre la carpeta raíz donde descomprimiste Garty's Architect.
2. Localiza el archivo plantilla llamado `config.sample.php`.
3. Haz una copia o renómbralo para que se llame exactamente `config.php`.
4. Ábrelo con cualquier editor de texto (Bloc de notas, Notepad++, VS Code) y revisa los siguientes parámetros fundamentales:

```php
// 1. RUTA FÍSICA A LA CARPETA 'models' DE TU COMFYUI (Obligatorio)
// Permite al gestor descargar modelos y enviar archivos obsoletos a la Papelera de Windows.
define('COMFY_MODELS_DIR', 'C:/ComfyUI/models');

// 2. CONEXIÓN CON LOS MOTORES LOCALES (Valores por defecto)
define('LLM_IP', '127.0.0.1');
define('LLM_PORT', '11434');
define('COMFY_URL', 'http://127.0.0.1:8188');

// 3. API KEY DE CIVITAI (Opcional pero muy recomendado)
// Necesaria para usar el descargador directo de Checkpoints, UNETs y LoRAs desde el Panel Admin.
define('API_KEY', 'TU_CLAVE_DE_CIVITAI_AQUI');
```

💡 **Consejo Pro:** Puedes usar barras normales (`/`) en la ruta de Windows (ej. `'G:/ComfyUI/models'`) para evitar errores de escape con la barra invertida (`\`) en PHP. Además, el archivo `config.php` está blindado: cuando actualices la aplicación mediante el actualizador automático integrado, tu `config.php`, tu base de datos y tus carpetas personales jamás serán sobrescritos.

---

## 1.5. Primer Arranque, Estructura de Carpetas y Onboarding

### El Lanzador (`GartysArchitect.exe`) y la Autolimpieza Visual
1. Asegúrate de tener Ollama y ComfyUI abiertos.
2. Haz doble clic en `GartysArchitect.exe`.
3. Se abrirá una ventana de consola que iniciará el servidor interno FrankenPHP y, pasados 2 segundos, abrirá automáticamente tu navegador web en `http://localhost:8000` (no cierres la ventana negra de consola mientras uses la aplicación; cerrarla apaga el servidor de forma segura).

🔒 **Nota sobre la ocultación automática de archivos:** Al arrancar por primera vez, `GartysArchitect.exe` aplica automáticamente el atributo *Oculto* de Windows a las carpetas y scripts internos del motor (`assets`, `includes`, `modulos`, `system`, `procesar.php`, etc.) para proteger la integridad del sistema y evitar borrados accidentales. En tu carpeta solo verás a la vista los elementos útiles para ti:
*   `GartysArchitect.exe` (El lanzador)
*   `config.php` (Tu configuración)
*   `/galeria` (Todas tus imágenes, vídeos y audios generados)
*   `/voces` (Tus muestras `.wav` para clonación de voz)
*   `/data` (Tu base de datos SQLite e historiales)
*   `/workflows` y `/lang` (Plantillas JSON y paquetes de idioma)

### El Asistente de Bienvenida (Onboarding Inteligente)
En tu primera visita aparecerá el Modal de Onboarding. El sistema realizará un escaneo silencioso (ping de servidor a servidor para evitar bloqueos CORS del navegador) comprobando el estado de Ollama y ComfyUI:

*   **Detección en Tiempo Real:** Verás indicadores luminosos para ambos motores. Si olvidaste encender alguno, puedes arrancarlo y pulsar el botón **«Reintentar»**, o bien pulsar **«Omitir y entrar»** si ese día solo deseas utilizar uno de los dos motores (por ejemplo, usar exclusivamente el Chat con Ollama con ComfyUI apagado).
*   **Instalación de Kit Básico en 1-Clic (Para Usuarios Nuevos):**
    Si acabas de instalar Ollama y ComfyUI desde cero y aún no tienes modelos, el Onboarding te ofrece dos botones de aprovisionamiento automático:
    1. **Instalar Cerebro Base (Llama 3 + Embeddings):** Descarga automáticamente `llama3:latest` en Ollama, lo registra en la base de datos con el rol `SYS_LLM` y, además, instala en segundo plano `nomic-embed-text:latest` para dejar activado el buscador semántico de tu historial.
    2. **Instalar Motor Gráfico Base (Juggernaut X SDXL):** Descarga el checkpoint `Juggernaut_X_SDXL.safetensors` directamente en tu carpeta `ComfyUI/models/checkpoints/` (usando Civitai si pusiste tu API Key, o un espejo directo de HuggingFace si aún no la tienes) y lo da de alta en la interfaz.
*   **Usuarios Avanzados:** Si ya tienes tu propia colección de modelos en Ollama y ComfyUI, simplemente pulsa **«¡Empezar a Crear!»** para cerrar el asistente (se guardará una cookie anual) y registra tus modelos desde el Panel de Administración.

---

## 1.6. Arquitectura de Roles: Modelos de Sistema (`SYS_*`)

Una de las mayores fortalezas de Garty's Architect es que es 100% agnóstico respecto a los modelos: no hay nombres de modelos programados "a fuego" en el código. Tú decides qué modelo ejecuta cada tarea según tus gigabytes de VRAM.

Para que las funciones automatizadas trabajen en segundo plano, asigna estos roles al dar de alta tus modelos en el Panel de Administración:

| Rol / Categoría | Motor | ¿Qué hace exactamente en la sombra? | Modelos Recomendados |
| :--- | :--- | :--- | :--- |
| **SYS_LLM** <br>*(El Ingeniero Jefe)* | Ollama | Es el cerebro silencioso del sistema. Redacta y expande prompts en el Modo Arquitecto, traduce ideas para motores gráficos y diseña partituras acústicas en el Maestro Musical IA (Audio/Foley). | **8-12 GB VRAM:** `llama3.1:8b`, `qwen2.5:7b`<br><br>**16+ GB VRAM:** `gemma3:12b`, `deepseek-r1:14b` |
| **SYS_VISION** <br>*(El Analista Óptico)* | Ollama | Analiza imágenes de referencia a gran velocidad para extraer etiquetas estructurales e inyectarlas automáticamente cuando usas módulos como IP-Adapter o ControlNet. | `granite3.2-vision:latest`, `llava:7b` o `minicpm-v` |
| **SYS_REFINER** <br>*(El Restaurador)* | ComfyUI | Checkpoint gráfico ligero (normalmente SD 1.5) utilizado en segundo plano por el conducto ADetailer para reconstruir rostros, ojos y manos automáticamente, o aplicar *passes* de refinado. | Cualquier checkpoint SD 1.5 realista (ej. *Realistic Vision*, *CyberRealistic*) |
| **Chat Multimodal** <br>*(Uso Directo)* | Ollama | Los modelos con los que conversas directamente en el Súper-Chat, usas con tus Personajes (Ingeniero, Analista OCR, etc.) o combinas con búsqueda en Internet (RAG). | **Texto:** `qwen2.5:14b`, `gemma3:27b`<br><br>**Visión/OCR:** `qwen2.5-vl:7b` |
| **Motor Semántico** <br>*(Automático)* | Ollama | Convierte cada prompt y respuesta de chat en vectores matemáticos para que puedas buscar en tu historial por conceptos e ideas y no solo por palabras exactas. | `nomic-embed-text:latest` (274 MB, ultrarrápido) |

### ⚡ Comandos Rápidos de Terminal (Kit Recomendado de Ollama)
Si prefieres preparar tu entorno de Ollama desde la consola de Windows (CMD o PowerShell) antes de empezar, ejecuta estos comandos (usan `pull` para descargar sin bloquear la consola):

```powershell
ollama pull llama3.1:8b
ollama pull granite3.2-vision
ollama pull qwen2.5-vl:7b
ollama pull nomic-embed-text:latest
```

---

## 1.7. Activación de la Licencia PRO (Opcional)

La versión gratuita de Garty's Architect es plenamente funcional para chatear con LLMs locales, usar el Arquitecto de Prompts básico y generar imágenes con arquitecturas clásicas (SD 1.5 / SDXL).

Si dispones de una clave de licencia PRO para desbloquear todo el arsenal de producción avanzada:

*   **Arquitecturas DiT y Desmembradas (*Unbundled*):** Flux, Chroma, Z-Image, Qwen-Image, Anima, etc.
*   **Estudio de Vídeo de Última Generación:** Wan 2.1 / 2.2, LTX-Video, Hunyuan Video 2.1 y MiniMax H3 (con soporte GGUF, multi-LoRA e inyección multimodal de múltiples imágenes de referencia).
*   **Estudio de Audio y Clonación de Voz:** Clonación vocal nativa con MiniMax H3 (20B), OmniVoice (clonación + diseño *zero-shot*), IndexTTS-2, F5-TTS, efectos ambientales sincronizados con vídeo mediante HunyuanVideo-Foley, música con Stable Audio y el asistente Maestro Musical IA.
*   **Herramientas de Estudio Gráfico:** ControlNet Studio (multi-capa), IP-Adapter, ReActor (FaceSwap), ADetailer, Inpainting, Rembg (recorte de fondos) y DDColor.
*   **Creación y edición** de Personalidades del Chat y Semillas de Vídeo.

### Pasos para activar tu licencia:
1. Con Garty's Architect abierto en tu navegador (`http://localhost:8000`), dirígete a la barra de navegación superior y pulsa el botón dorado **★ PRO**.
2. Introduce la clave de licencia proporcionada por Lemon Squeezy tras tu adquisición.
3. Haz clic en **Validar y Activar**. El sistema verificará la firma contra el servidor de licencias y actualizará el rol de tu cuenta local a PRO de forma permanente en tu base de datos.