# 🎨 3. Estudio Gráfico y Herramientas PRO

El Estudio Gráfico es el motor de renderizado de Garty's Architect. Aquí es donde los prompts estructurados se convierten en píxeles. Esta interfaz está diseñada para abstraer la complejidad de los nodos de ComfyUI, ofreciendo un panel de control limpio y directo.

## 1. Configuración Base y Estilos

Antes de aplicar herramientas complejas, debes entender los controles fundamentales del panel superior y la barra de herramientas:

* Proporción (Aspect Ratio): El sistema calcula automáticamente las resoluciones óptimas basadas en la arquitectura del modelo. Por ejemplo, un cuadrado (1:1) en SD 1.5 generará 512x512, mientras que en SDXL o Flux generará 1024x1024.
* Semilla (Seed): Por defecto en -1 (Aleatorio). Si una imagen te gusta mucho y quieres hacer ligeras variaciones (añadiendo o quitando detalles en el prompt), busca la imagen en tu Historial, copia su Semilla y pégala aquí. El motor mantendrá la misma composición general.
* Ajustes de Motor (Samplers y Schedulers): Si despliegas este panel, podrás sobreescribir los ajustes de fábrica del modelo. Tip Avanzado: Para modelos SDXL fotorealistas, usa dpmpp_2m_sde + karras. Para modelos Flux, mantén siempre euler + simple.
* Estilos y Presets Personales (Acumulables): Selecciona de un menú desplegable multitud de estilos visuales predefinidos (ej. Fooocus Cinematic, Masterpiece, Art Deco). Puedes apilar varios estilos a la vez y la IA los combinará automáticamente en tu generación sin que tengas que escribirlos a mano en el prompt.
* Botones Inferiores (Wildcards y Multicarga):
        * Wildcards: Te permite inyectar variables dinámicas en tus prompts para generar resultados aleatorios y creativos en cada renderizado.
*         Multicarga: Activa la bandeja de entrada para subir varias imágenes a la vez, esencial para herramientas de promediado de estilo.

2. Generación de Vídeo Cinemático (Wan / LTX / Minimax H3)

La generación de vídeo está desbloqueada en la versión PRO y requiere un control estricto de la memoria de tu tarjeta gráfica (VRAM).

    FPS (Frames Per Second): Define la fluidez. 8 FPS dará un efecto Stop-Motion, mientras que 24 FPS o 30 FPS darán un acabado de cine o televisión. A mayor FPS, mayor tiempo de renderizado y consumo de memoria.

    Formato de Salida:

        WebP: Ideal para animaciones cortas o para compartir rápidamente en web.

        MP4: El estándar de vídeo. Requiere que tu backend tenga configurado correctamente FFmpeg para ensamblar los fotogramas.

3. 🔊 Estudio de Audio y Clonación de Voz (PRO)

Un módulo completo y autónomo para generar locuciones, clonar voces y crear efectos de sonido, que además puede integrarse en tus generaciones visuales.

    Estudio de Voz (TTS):

        Texto a Locutar (Guion): Escribe exactamente lo que quieres que diga la IA.

        Motores de Voz: Elige entre IndexTTS-2 (Máxima calidad y control de emociones), OmniVoice (Zero-Shot) o F5-TTS (Rápido, ideal para inglés).

        Clonación de Voz: Sube un audio corto de referencia de cualquier persona. La IA analizará su timbre y locutará tu guion con esa misma voz. (Opcional: añade la transcripción de la referencia para máxima fidelidad).

    Música / SFX: Genera efectos de sonido o bases musicales ambientales a partir de descripciones de texto.

    Integración Audiovisual:

        Acoplar al vídeo generado: Fusiona automáticamente el audio resultante con tu vídeo MP4 para que salgan unidos del servidor.

        Sincronizar Labios (Wav2Lip): La IA detectará el rostro en tu imagen o vídeo y animará la boca del personaje para que articule perfectamente el audio generado.

4. Herramientas de Inyección (PRO)

Estos módulos inyectan información estructural o de estilo directamente en la red neuronal del modelo antes de generar la imagen.

🎭 ControlNet Studio
Permite forzar la estructura geométrica de la imagen basándose en una imagen de referencia.

    Canny / Lineart: Extrae los bordes de tu referencia. Útil para mantener la forma exacta de un objeto (ej. un coche o un edificio) pero cambiando su material o entorno mediante el prompt.

    Depth (Profundidad): Interpreta la imagen en 3D. Ideal para mantener la perspectiva de una escena.

    DW Pose: Extrae el "esqueleto" humano. Es la herramienta definitiva para asegurar que el personaje generado tenga exactamente la misma postura que tu foto de referencia.

    Modo de Control: Determina quién manda: ¿El Prompt o el ControlNet? Si eliges Priorizar Forma, la IA ignorará partes de tu texto con tal de encajar en el esqueleto o los bordes proporcionados.

🎨 IP-Adapter (Transferencia de Estilo)
Inyecta el "vibe", los colores y el estilo artístico de una o varias referencias sin necesidad de entrenar un LoRA.

    Bandeja Multicarga: Usando el botón "Multicarga", puedes subir hasta 4 imágenes a la bandeja. El sistema las procesará y promediará su estilo visual para crear una estética unificada.

    Modo de Inyección (Weight Type):

        Estándar (Lineal): Mezcla equitativamente el estilo de tu foto con tu prompt.

        Solo Estilo: Extrae la paleta de colores y el trazo (ej. pintura al óleo, acuarela) pero ignora por completo lo que hay en la foto original.

        Solo Composicion: Ignora los colores pero intenta copiar la distribución geométrica y visual de los elementos de tu referencia.

5. Herramientas de Edición y Post-Procesado (PRO)

👤 ReActor (Clonado de Rostros / Face Swap)
Sustituye la cara del personaje generado por la cara de una foto tuya (o de la galería).

    Restauración y Fidelidad: Aplica un segundo pase neuronal para mejorar la calidad y nitidez del rostro inyectado.

    Modo Purista: Si marcas la casilla "Modo Puro", el sistema NO generará una imagen nueva. Cogerá la imagen principal que hayas subido, buscará la cara, la sustituirá por la de tu referencia y te devolverá la foto con el fondo 100% intacto.

🖌️ Inpaint / Outpaint (Edición Avanzada)
El lienzo de edición te permite arreglar errores o expandir imágenes.

    Inpaint: Pinta con el pincel sobre lo que quieras cambiar. Ajusta la Fuerza (Denoise):

        0.20 - 0.40: Cambios sutiles (cambiar el color de una camisa, arreglar un ojo).

        0.60 - 0.85: Cambios estructurales (cambiar un vaso de agua por una taza de café o alterar el fondo).

    Outpaint: Permite añadir píxeles extra a los bordes de la imagen. La IA se inventará lo que hay alrededor basándose en tu prompt y en el contexto de la foto original.

🔍 ADetailer (Reparador de Rostros Automático)
A diferencia de ReActor (que inyecta una cara específica), ADetailer busca todas las caras generadas en la imagen y les hace un "mini-inpaint" automático a alta resolución para arreglar ojos deformes o caras borrosas en planos lejanos.

    Advertencia: Si usas un LoRA de una persona específica, mantén la Fuerza (Denoise) de ADetailer por debajo de 0.30 o la IA destruirá el parecido del LoRA al intentar hacer la cara "demasiado perfecta".

🛠️ Utilidades Extra

    DDColor: Sube una foto antigua en blanco y negro, activa el "Modo Puro" y la IA la coloreará automáticamente de forma realista usando colorización neural.

    Rembg (Borrador Mágico): Sube una imagen, activa el "Modo Puro" y te devolverá un PNG transparente con el sujeto perfectamente recortado de su fondo original.

    Upscale (Escalado por bloques): Multiplica la resolución de tu imagen (1.5x o 2.0x) añadiendo detalles finos "alucinados" por la IA, ideal para imprimir o para pantallas 4K.