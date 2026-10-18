# 🛠️ 5. Solución de Problemas (Troubleshooting) y Preguntas Frecuentes

Incluso con un sistema optimizado, trabajar con inteligencias artificiales locales y motores gráficos en una sola máquina puede generar pequeños conflictos de puertos, rutas o memoria. Aquí tienes las soluciones directas a los problemas más comunes al utilizar Garty's Architect:

---

## 5.1. Pantalla de Bienvenida: «Motor No Detectado» (Ollama / ComfyUI)

* **El Síntoma:** Al arrancar `GartysArchitect.exe` y entrar en `http://localhost:8000`, la pantalla de Onboarding muestra una cruz roja indicando que Ollama o ComfyUI no están accesibles.
* **La Causa y la Solución:**
  * **Garty's Architect es un orquestador, no un emulador:** La aplicación no enciende los motores por ti. Debes asegurarte de abrir Ollama (icono de la llama en la barra de tareas de Windows) y ComfyUI de forma manual antes o al mismo tiempo que inicias el orquestador.
  * **Puertos bloqueados:** Comprueba que ambos programas están escuchando en sus puertos estándar de red local:
    * *Ollama:* `11434` (puedes verificarlo abriendo `http://localhost:11434/api/tags` en tu navegador).
    * *ComfyUI:* `8188` (puedes verificarlo abriendo `http://127.0.0.1:8188/system_stats`).
  * **Alternativa:** Si un motor está apagado pero solo quieres usar el otro (por ejemplo, chatear con Ollama sin encender ComfyUI), pulsa el botón «Omitir y entrar» en el Onboarding para acceder al panel principal.

---

## 5.2. Mis modelos no aparecen en los desplegables de la interfaz

* **El Síntoma:** Tienes decenas de gigabytes de Checkpoints, LoRAs o UNETs en tus carpetas de ComfyUI, pero los desplegables de Garty's Architect aparecen vacíos o faltan archivos.
* **La Causa y la Solución:**
  * **Paso 1 (Ruta de enlace):** Abre tu archivo `config.php` en la raíz de la aplicación y verifica que la constante `COMFY_MODELS_DIR` apunta exactamente a la ruta absoluta correcta de tu disco duro (ej. `C:/ComfyUI/models` o `G:/ComfyUI/models` con barras normales `/`).
  * **Paso 2 (Registro en base de datos):** Por motivos de rendimiento y para evitar lecturas constantes de disco, Garty's Architect no escanea automáticamente todo tu disco duro en cada clic. Debes ir al **Panel de Administración > Motores IA** y dar de alta tus modelos (o usar el Descargador de Civitai integrado), indicando su categoría y nombre de archivo exacto para que el orquestador sepa que están disponibles.

---

## 5.3. Error de Memoria: «CUDA Out of Memory» (OOM)

* **El Síntoma:** El proceso de renderizado se detiene de golpe y la consola negra o los logs de ComfyUI muestran un error crítico de desbordamiento de VRAM (*CUDA Out of memory*).
* **La Causa y la Solución:**
  * **Saturación de la GPU:** Estás intentando ejecutar arquitecturas pesadas (como vídeo con Wan/LTX, modelos Flux, o MiniMax H3) en tarjetas gráficas con memoria ajustada (8 GB a 12 GB VRAM) mientras compiten con Ollama o con otras aplicaciones de Windows.
  * **Cómo solucionarlo:**
    1. **Revisa el parámetro *Keep Alive* de Ollama:** Asegúrate de configurar tus modelos `SYS_LLM` con `Keep Alive = 0` en el Panel Admin para que Ollama libere el 100% de la VRAM al instante en cuanto termine de redactar tu prompt, cediendo todo el músculo gráfico a ComfyUI.
    2. **Reduce la resolución:** Baja la proporción (*Aspect Ratio*) a tamaños más discretos (ej. de 1344x768 a 1024x768 o 512x512).
    3. **Lotes individuales:** Genera de 1 en 1 imagen (`Batch Size = 1`) en lugar de lotes múltiples.
    4. **Cierra aplicaciones concurrentes:** Navegadores web pesados con muchas pestañas abiertas, visores de vídeo o videojuegos en segundo plano pueden robarte 2–3 GB críticos de VRAM.

---

## 5.4. Las herramientas PRO (Inpaint, ReActor, ControlNet) devuelven error

* **El Síntoma:** Las generaciones de imágenes estándar funcionan perfectamente, pero al activar módulos avanzados como ReActor (FaceSwap), ControlNet, IP-Adapter o ADetailer, el sistema se congela o devuelve un error de nodo no encontrado en ComfyUI.
* **La Causa y la Solución:**
  * Garty's Architect envía las órdenes y genera los flujos de datos dinámicos, pero es ComfyUI quien debe ejecutar los nodos físicos. Si tu instalación limpia de ComfyUI no tiene instaladas las extensiones correspondientes, el flujo fallará.
  * **Cómo solucionarlo:** Abre tu ComfyUI nativo, accede a **ComfyUI Manager** y asegúrate de instalar las extensiones clave requeridas:
    * `ComfyUI-ReActor` (para FaceSwap).
    * `ComfyUI-IPAdapter-Plus` (para transferencia de estilo).
    * `ComfyUI-ControlNet` y los modelos de preprocesamiento (Canny, Depth, DWPose).
    * `ComfyUI-Impact-Pack` (necesario para el funcionamiento óptimo de ADetailer e Inpaint avanzado).
    * `ComfyUI-VideoHelperSuite` (indispensable para guardar y renderizar vídeos y combinar audio).

---

## 5.5. Problemas con la clonación de voz o MiniMax H3

* **El Síntoma:** Al generar audio con MiniMax H3, la voz no se clona correctamente, se duplica el audio de entrada o se escuchan balbuceos extraños al final.
* **La Causa y la Solución:**
  * **Duración de la muestra:** Las muestras de voz demasiado largas (por ejemplo, audios de más de 10 segundos con pausas o música de fondo) pueden confundir al codificador latente de audio. Asegúrate de usar muestras limpias de entre 3 y 4.5 segundos de voz pura hablando de forma continua. El preprocesador interno de Garty's Architect se encarga de recortar y limpiar los silencios iniciales automáticamente mediante FFmpeg.
  * **Dependencia de FFmpeg:** Asegúrate de que `ffmpeg` está correctamente instalado en el sistema y accesible desde la línea de comandos de Windows, ya que el sistema lo requiere para extraer y normalizar las pistas de audio y sincronizarlas con los vídeos MP4.