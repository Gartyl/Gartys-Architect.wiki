# 🎨 3. Estudio Gráfico y Herramientas PRO

El Estudio Gráfico es el motor de renderizado de Garty's Architect. Aquí es donde los prompts estructurados se convierten en píxeles. Esta interfaz está diseñada para abstraer la complejidad de los nodos de ComfyUI, ofreciendo un panel de control limpio y directo.

---

## 1. Configuración Base de Generación
Antes de aplicar herramientas complejas, debes entender los controles fundamentales del panel superior:

- **Proporción (Aspect Ratio):** El sistema calcula automáticamente las resoluciones óptimas basadas en la arquitectura del modelo. Por ejemplo, un cuadrado (1:1) en SD 1.5 generará `512x512`, mientras que en SDXL o Flux generará `1024x1024`.
- **Semilla (Seed):** Por defecto en `-1` (Aleatorio). Si una imagen te gusta mucho y quieres hacer ligeras variaciones (añadiendo o quitando detalles en el prompt), busca la imagen en tu Historial, copia su Semilla y pégala aquí. El motor mantendrá la misma composición general.
- **Ajustes de Motor (Samplers y Schedulers):** Si despliegas este panel, podrás sobreescribir los ajustes de fábrica del modelo. 
  - *Tip Avanzado:* Para modelos SDXL fotorealistas, usa `dpmpp_2m_sde` + `karras`. Para modelos Flux, mantén siempre `euler` + `simple`.

---

## 2. Generación de Vídeo Cinemático (Wan / LTX / Minimax H3)
La generación de vídeo está desbloqueada en la versión PRO y requiere un control estricto de la memoria de tu tarjeta gráfica (VRAM).

- **FPS (Frames Per Second):** Define la fluidez. `8 FPS` dará un efecto Stop-Motion, mientras que `24 FPS` o `30 FPS` darán un acabado de cine o televisión. A mayor FPS, mayor tiempo de renderizado y consumo de memoria.
- **Formato de Salida:**
  - `WebP`: Ideal para animaciones cortas o para compartir rápidamente en web.
  - `MP4`: El estándar de vídeo. Requiere que tu backend tenga configurado correctamente FFmpeg para ensamblar los fotogramas.

---

## 3. Herramientas de Inyección (PRO)
Estos módulos inyectan información estructural o de estilo directamente en la red neuronal del modelo antes de generar la imagen.

### 🎭 ControlNet Studio
Permite forzar la estructura geométrica de la imagen basándose en una imagen de referencia.
- **Canny / Lineart:** Extrae los bordes de tu referencia. Útil para mantener la forma exacta de un objeto (ej. un coche o un edificio) pero cambiando su material o entorno mediante el prompt.
- **Depth (Profundidad):** Interpreta la imagen en 3D. Ideal para mantener la perspectiva de una escena.
- **DW Pose:** Extrae el "esqueleto" humano. Es la herramienta definitiva para asegurar que el personaje generado tenga exactamente la misma postura que tu foto de referencia.
- **Modo de Control:** Determina quién manda: ¿El Prompt o el ControlNet? Si eliges *Priorizar Forma*, la IA ignorará partes de tu texto con tal de encajar en el esqueleto o los bordes proporcionados.

### 🎨 IP-Adapter (Transferencia de Estilo)
Inyecta el "vibe", los colores y el estilo artístico de una o varias referencias sin necesidad de entrenar un LoRA.
- **Bandeja Multicarga:** Puedes subir hasta 4 imágenes. El sistema las procesará y promediará su estilo.
- **Modo de Inyección (Weight Type):**
  - `Estándar (Lineal)`: Mezcla equitativamente el estilo de tu foto con tu prompt.
  - `Solo Estilo`: Extrae la paleta de colores y el trazo (ej. pintura al óleo, acuarela) pero ignora por completo lo que hay en la foto.
  - `Solo Composicion`: Ignora los colores pero intenta copiar la distribución visual de los elementos de tu referencia.

---

## 4. Herramientas de Edición y Post-Procesado (PRO)

### 👤 ReActor (Clonado de Rostros / Face Swap)
Sustituye la cara del personaje generado por la cara de una foto tuya (o de la galería).
- **Restauración y Fidelidad:** Aplica un segundo pase para mejorar la calidad del rostro inyectado.
- **Modo Purista:** Si marcas la casilla "Modo Puro", el sistema NO generará una imagen nueva. Cogerá la imagen principal que hayas subido arriba, buscará la cara, la sustituirá por la de tu referencia y te devolverá la foto con el fondo 100% intacto.

### 🖌️ Inpaint / Outpaint (Edición Avanzada)
El lienzo de edición te permite arreglar errores o expandir imágenes.
- **Inpaint:** Pinta con el pincel sobre lo que quieras cambiar. Ajusta la **Fuerza (Denoise)**:
  - `0.20 - 0.40`: Cambios sutiles (cambiar el color de una camisa, arreglar un ojo).
  - `0.60 - 0.85`: Cambios estructurales (cambiar un vaso de agua por una taza de café).
- **Outpaint:** Permite añadir píxeles extra a los bordes de la imagen. La IA se inventará lo que hay alrededor basándose en tu prompt y en el contexto de la foto.

### 🔍 ADetailer (Reparador de Rostros Automático)
A diferencia de ReActor (que inyecta una cara específica), ADetailer busca todas las caras generadas en la imagen y les hace un "mini-inpaint" automático a alta resolución para arreglar ojos deformes o caras borrosas en planos lejanos.
- *Advertencia:* Si usas un LoRA de una persona específica, mantén la Fuerza (Denoise) de ADetailer por debajo de `0.30` o la IA destruirá el parecido del LoRA al intentar hacer la cara "demasiado perfecta".

### 🛠️ Utilidades Extra
- **DDColor:** Sube una foto antigua en blanco y negro, activa el "Modo Puro" y la IA la coloreará automáticamente de forma realista.
- **Rembg (Borrador Mágico):** Sube una imagen, activa el "Modo Puro" y te devolverá un PNG transparente con el sujeto perfectamente recortado.
- **Upscale (Escalado por bloques):** Multiplica la resolución de tu imagen (1.5x o 2.0x) añadiendo detalles finos, ideal para imprimir o para pantallas 4K.