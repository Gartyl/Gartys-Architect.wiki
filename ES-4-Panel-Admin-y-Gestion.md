🇪🇸 4. Panel Admin y Gestión de Motores

El panel de administración es el centro de control donde conectas tus archivos locales con la interfaz gráfica y personalizas el sistema.

    Descargador Integrado (Civitai): Pega el enlace directo de descarga de la API de Civitai. El sistema guardará el archivo en la carpeta correcta de ComfyUI (Checkpoints, LoRAs, etc.) y lo registrará en la base de datos automáticamente.

    Registro Manual de Motores: Si ya tienes modelos descargados, ve a "Motores IA" y añádelos a la base de datos. Asegúrate de escribir el "Nombre del Archivo Exacto" incluyendo su extensión (ej. juggernaut.safetensors).

    Modelos Desmembrados (UNET): Al registrar modelos DiT puros (como el archivo original de Flux), activa esta casilla. Esto le indica al orquestador que debe usar nodos de ComfyUI separados para el CLIP y el VAE.

    Gestor de Idiomas: Crea o edita archivos de traducción (.php) en tiempo real desde la pestaña "Idiomas". Si detectas un error tipográfico, puedes corregirlo directamente sin tocar el código fuente.