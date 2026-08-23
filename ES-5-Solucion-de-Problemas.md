# 🛠️ 5. Solución de Problemas (Troubleshooting)

Si algo no funciona como debería, no te preocupes. Aquí tienes las soluciones a los problemas más comunes al usar Garty's Architect.

---

## 1. Pantalla de Bienvenida: "Motor No Detectado"
**El Problema:** Al abrir `localhost:8000`, la aplicación muestra una cruz roja diciendo que Ollama o ComfyUI no están conectados.
**La Solución:** 
- Garty's Architect no arranca estos programas por ti. Debes abrir Ollama y ComfyUI manualmente en tu ordenador antes de usar la interfaz.
- Asegúrate de que están funcionando en sus puertos por defecto: Ollama (`11434`) y ComfyUI (`8188`).

## 2. Mis modelos no aparecen en los desplegables
**El Problema:** Tienes cientos de gigas en modelos en tu carpeta de ComfyUI, pero la interfaz de Garty's Architect aparece vacía.
**La Solución:**
- **Paso 1:** Revisa tu archivo `config.php`. Comprueba que la ruta a `COMFY_MODELS_PATH` es correcta y absoluta (ej. `C:\ComfyUI\models`).
- **Paso 2:** El sistema no lee tu disco duro constantemente para no saturar el rendimiento. Debes ir al **Panel de Administración > Motores IA** y registrar tus modelos para que la aplicación sepa que existen.

## 3. Error de Memoria (CUDA Out of Memory)
**El Problema:** El proceso de generación se detiene de golpe y la terminal de ComfyUI muestra un error de "OOM" o "CUDA Out of memory".
**La Solución:**
- Tu tarjeta gráfica (GPU) se ha quedado sin VRAM. Esto es común al usar módulos pesados (como Vídeo Wan/LTX o modelos Flux) en tarjetas de 8GB o menos.
- **Qué hacer:** Reduce la Proporción (Aspect Ratio) a tamaños más pequeños, genera solo 1 imagen a la vez, o asegúrate de cerrar videojuegos, navegadores o programas de edición de vídeo que estén consumiendo memoria de vídeo en segundo plano.

## 4. La generación falla al usar herramientas PRO (Inpaint, ReActor...)
**El Problema:** Generar imágenes normales funciona, pero al activar ReActor, ControlNet o IP-Adapter, el sistema no hace nada o da error.
**La Solución:**
- Garty's Architect envía las órdenes, pero tu ComfyUI necesita tener instalados los nodos que ejecutan esas órdenes.
- Abre tu ComfyUI nativo, ve al **ComfyUI Manager**, y asegúrate de instalar extensiones clave como `ComfyUI-ReActor`, `IPAdapter plus`, o `ControlNet Node`.