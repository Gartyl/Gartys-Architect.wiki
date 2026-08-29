# 💬 2. El Súper-Chat y Prompts

El Súper-Chat no es un simple asistente conversacional; es el centro de mandos multimodal de Garty's Architect. Desde esta interfaz puedes analizar documentos, debatir ideas y enviar órdenes de renderizado directamente a la tarjeta gráfica sin tocar un solo ajuste visual.

## 1. Interacción Multimodal (Archivos y Visión)

El chat está diseñado para ingerir múltiples tipos de datos y procesarlos utilizando tu Modelo LLM Principal (el que tengas seleccionado en el desplegable superior, como gemma-27b o qwen2.5-vl).

* Análisis de Documentos (PDF, Word, TXT): Puedes arrastrar o adjuntar archivos de texto. La aplicación extraerá el contenido y lo inyectará en el contexto de la IA. Es ideal para pedirle al asistente: "Lee este PDF y extrae 5 escenas clave para generar ilustraciones".
* Visión Profunda (Imágenes): Si adjuntas una imagen al chat, la aplicación llamará a tu modelo multimodal principal. A diferencia del SYS_VISION (que solo extrae etiquetas en la sombra para otras herramientas), el modelo del chat realizará un análisis literario y conversacional. Puedes pedirle: "Analiza el estilo de iluminación de esta foto y compáralo con el cine de los años 80".

## 2. Comandos de Renderizado Directo

La magia del Súper-Chat reside en su capacidad para saltar del texto a la generación gráfica instantáneamente. Para ello, existen dos comandos esenciales que debes escribir al inicio de tu mensaje:

🪄 El comando /img (Generación Asistida)

* Uso: /img Un astronauta tomando un café en Marte
* ¿Qué hace?: Intercepta tu mensaje y se lo envía a tu IA. Coge tu idea básica, la amplifica, le añade detalles técnicos de iluminación, cámara y texturas, la estructura (separando el prompt positivo del negativo) y, finalmente, envía ese prompt profesional a la GPU.
* Cuándo usarlo: Cuando tienes una idea general y quieres que la IA haga el trabajo duro de redactar el "Prompt Perfecto" usando el modelo gráfico que tú ya has seleccionado previamente.

⚡ El comando /gpu (Generación Cruda)

* Uso: /gpu 1girl, cinematic lighting, masterpiece, 8k, highly detailed
* ¿Qué hace?: Se salta completamente el cerebro de la IA. Coge el texto exactamente como lo has escrito y lo envía a la cola de ComfyUI.
* Cuándo usarlo: Cuando ya tienes un prompt súper específico y probado (por ejemplo, copiado de Civitai) y no quieres que el LLM altere ni una sola coma de tu texto.

(Nota: Ambos comandos respetarán el Modelo Gráfico, la Proporción y la Cantidad de imágenes que tengas seleccionados en el panel).

## 3. 🤖 El Auto-Arquitecto (Piloto Automático)

Mientras que los comandos anteriores requieren que tú elijas qué modelo gráfico usar, el Auto-Arquitecto (el botón de la varita mágica en el panel de texto) está diseñado para usuarios que quieren resultados perfectos con "Cero Configuración".

* ¿Cómo funciona el Enrutamiento Semántico?: Al escribir una idea y pulsar el Auto-Arquitecto, el sistema despierta al SYS_LLM (tu IA lógica de sistema). Esta IA analiza tu petición y lee las etiquetas (Tags) de todos los modelos que tienes instalados en tu base de datos.
* Magia en cadena:

1. La IA elige automáticamente el mejor modelo para el trabajo (ej. si pides un "logo", seleccionará un modelo con el tag "diseño gráfico").
1. Cambia automáticamente la interfaz y ajusta la resolución perfecta (cuadrada, retrato o paisaje).
1. Redacta el prompt profesional.
1. Dispara la GPU por sí sola, entregándote la imagen final sin que hayas tenido que tocar ni un solo ajuste técnico.

## 4. Personalidades y Roles (Prompt Engineering)

Por defecto, el chat utiliza el rol "Asistente General". Sin embargo, el verdadero poder orquestador (especialmente útil para usuarios avanzados) se despliega al crear tus propios Roles desde el Panel de Administración.

Cómo crear un Rol Avanzado

1. Ve al Panel de Administración > Prompts & Personalidades.
1. Haz clic en Redactar Nueva Personalidad / Prompt.
1. Selecciona el Tipo: Personalidad de Chat.
1. En el área de texto, debes ser extremadamente claro. Regla de oro: Usa estructuras modulares para evitar alucinaciones del modelo local.

Estructura Recomendada:

`[ROLE]: You are an expert Director of Photography working as an AI assistant.`

`[CONTEXT]: The user will ask you for movie scene ideas.`

`[TASK]: You must propose framing, lens types (e.g., 35mm, 50mm), and cinematic color schemes.`

`[CONSTRAINTS]: ALWAYS respond in a professional tone, using technical film jargon, strictly in English.`

[ROL]: Eres un Director de Fotografía experto trabajando como asistente de IA.
[CONTEXTO]: El usuario te pedirá ideas para escenas de películas.
[TAREA]: Debes proponer encuadres, tipos de lentes (ej. 35mm, 50mm) y esquemas de color cinematográficos.
[RESTRICCIONES]: Responde SIEMPRE en un tono profesional, usando jerga técnica de cine, de forma estricta en español.

Al guardar este prompt, aparecerá automáticamente en el desplegable "PERSONAJE / ROL DEL ASISTENTE" de tu interfaz principal. Todo lo que hables con el modelo a partir de ese momento, o las imágenes que le pidas estructurar con /img, estarán fuertemente influenciadas por estas reglas maestras.