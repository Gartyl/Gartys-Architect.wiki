# 🚀 1. Instalación y Configuración Inicial

¡Bienvenido a Garty's Architect! Esta guía te llevará paso a paso para configurar tu entorno de trabajo. 

Garty's Architect no es un generador autónomo, sino un **orquestador profesional**. Esto significa que actúa como el puente de mandos de una nave, pero necesita que los "motores" (ComfyUI y Ollama) estén encendidos y funcionando en tu ordenador.

---

## 1. Requisitos Previos (Los Motores)
Antes de ejecutar el Architect, asegúrate de tener instalados y funcionando estos dos programas en tu máquina local:

- 🧠 **El Motor Lógico (Ollama):** Encargado de razonar, estructurar prompts y analizar imágenes. Debe estar ejecutándose en el puerto por defecto (`11434`).
- 🎨 **El Motor Gráfico (ComfyUI):** Encargado de renderizar las imágenes, vídeos y audios. Debe estar ejecutándose en el puerto por defecto (`8188`).

---

## 2. Descarga y Preparación
El programa es totalmente portátil. No requiere instalaciones complejas de Python, Docker ni servidores web, ya que lleva su propio motor integrado (FrankenPHP).

1. Ve a la pestaña **Releases** en este repositorio de GitHub.
2. Descarga el archivo `.zip` de la última versión.
3. Descomprime el contenido en una carpeta de tu disco duro (ej. `C:\GartysArchitect\`). *Consejo: Evita carpetas de sistema protegidas como "Archivos de Programa".*

---

## 3. El archivo `config.php` (Paso Crítico)
Para que el Architect pueda leer tus modelos, LoRAs y ControlNets sin duplicar archivos en tu disco duro, debes indicarle dónde tienes instalado ComfyUI.

1. Dentro de la carpeta donde has descomprimido el programa, busca el archivo llamado `config.sample.php`.
2. **Renómbralo** para que se llame exactamente `config.php`.
3. Ábrelo con el Bloc de Notas (o cualquier editor de texto).
4. Busca la línea que define el `COMFY_MODELS_PATH` y pon la **ruta absoluta** hacia la carpeta `models` de tu ComfyUI.

Debería quedar algo así:
```php
define('COMFY_MODELS_PATH', 'G:\ComfyUI\models');
```
*(Opcional)*: En este mismo archivo puedes añadir tu API Key de Civitai si deseas descargar modelos directamente desde el Panel de Administración de la aplicación. Guarda y cierra el archivo.

---

## 4. Primer Arranque y Onboarding
1. Enciende **Ollama** y arranca **ComfyUI**.
2. Dentro de la carpeta de Garty's Architect, haz doble clic en el archivo **`GartysArchitect.exe`**. Esto abrirá una consola de comandos negra; no la cierres, es el servidor web trabajando en segundo plano.
3. Abre tu navegador web favorito y entra en: `http://localhost:8000`
4. Aparecerá la **Pantalla de Bienvenida (Onboarding)**. El sistema hará un *Ping* silencioso a tus motores. Si todo está correcto, verás dos checks verdes indicando que Ollama y ComfyUI han sido detectados.

### Instalación de Modelos Base (1-Clic)
En la pantalla de bienvenida, verás opciones para instalar un **Kit Básico**. Si eres un usuario nuevo, haz clic en ellos para instalar automáticamente un modelo de lenguaje ligero y tu primer modelo de imagen (Juggernaut SDXL). *Si ya eres un usuario avanzado y tienes tus propios modelos en ComfyUI, puedes saltar este paso pulsando en "¡Empezar a Crear!" y registrarlos luego manualmente en el panel de Administración.*

---

## 5. Modelos de Sistema Ocultos (Total Libertad)
Garty's Architect es **totalmente agnóstico**. Esto significa que puedes (y debes) usar los modelos que mejor se adapten a tu hardware. Sin embargo, para que las herramientas avanzadas funcionen automáticamente, debes asignar estos "Roles" a los modelos desde tu Panel de Administración:

- **`SYS_LLM` (El Ingeniero de Prompts):** Modelo de texto de Ollama que redacta y estructura las ideas en la sombra cuando usas la varita mágica o el Modo Arquitecto. (*Sugerencia básica:* `llama3.1:8b` | *Ejemplo avanzado:* `gemma-4-E4B`).
- **`SYS_VISION` (El Analista Rápido):** Modelo de visión ligero en Ollama para extraer etiquetas estructurales, usado internamente por IP-Adapter y ControlNet. (*Sugerencia recomendada:* `granite3.2-vision`).
- **`SYS_REFINER` (El Restaurador):** Un modelo gráfico de ComfyUI (generalmente un Checkpoint SD 1.5 rápido) usado en segundo plano para restaurar rostros (módulo ADetailer) o refinar detalles en arquitecturas superiores.
- **Chat Multimodal (LLM Principal):** El modelo que usarás activamente en tu Súper-Chat para conversar y analizar las fotos que subas. (*Sugerencias:* `gemma-27b` para texto pesado o `qwen2.5-vl` para visión profunda).

> **Comando Rápido (Para Principiantes):** Si no sabes por dónde empezar, abre tu terminal y ejecuta esto para descargar una base sólida en Ollama: `ollama run llama3.1:8b | ollama run granite3.2-vision | ollama run qwen2.5-vl`

---

## 6. Activar la Licencia PRO (Opcional)
Si has adquirido una licencia PRO para desbloquear módulos avanzados (Flux, Vídeo Wan/LTX, ReActor, Audio F5-TTS, IP-Adapter, etc.):

1. Abre Garty's Architect en tu navegador (`localhost:8000`).
2. Ve al menú superior y haz clic en el botón amarillo **★ PRO**.
3. Pega tu clave de licencia de Lemon Squeezy y haz clic en **Validar y Activar**.
4. ¡Listo! Todas las herramientas exclusivas estarán desbloqueadas de forma permanente en tu máquina.