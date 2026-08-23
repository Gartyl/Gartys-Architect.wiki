# ⚙️ 4. Panel Admin y Gestión de Motores

El panel de administración es el centro de control donde conectas tus archivos locales con la interfaz gráfica y personalizas el comportamiento general del sistema.

---

## 1. Descargador Integrado (Civitai)
Garty's Architect incluye una conexión directa con Civitai para facilitar la instalación de nuevos recursos.
- Pega el enlace directo de descarga de la API de Civitai.
- El sistema descargará automáticamente el archivo, lo guardará en la carpeta correcta de ComfyUI (Checkpoints, LoRAs, etc.) y lo registrará en la base de datos para que aparezca al instante en tus menús desplegables.

## 2. Registro Manual de Motores
Si prefieres descargar tus modelos manualmente o ya tienes una colección amplia en tus carpetas de ComfyUI, puedes darlos de alta desde la pestaña **"Motores IA"**:
- **Nombre del Archivo Exacto:** Asegúrate de escribir el nombre con su extensión correspondiente (ej. `juggernaut.safetensors`).
- **Modelos Desmembrados (UNET):** Al registrar modelos DiT puros (como el archivo original de Flux.1), activa esta casilla. Esto le indica al orquestador que debe construir el workflow usando nodos separados para los codificadores CLIP (t5xxl, clip_l) y el VAE.

## 3. Gestor de Idiomas
El Architect permite modificar la interfaz sin tocar el código fuente.
- Desde la pestaña **"Idiomas"**, puedes crear, editar o corregir archivos de traducción (`.php`) en tiempo real. 
- Si detectas un error tipográfico en la interfaz, puedes buscar la clave en el editor integrado y corregirla al instante.