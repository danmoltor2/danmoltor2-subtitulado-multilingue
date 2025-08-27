### Descripción del Proyecto

Este proyecto tiene como objetivo el desarrollo de un sistema automatizado e integral capaz de transcribir, corregir, traducir y generar subtítulos a partir de vídeos en distintos idiomas. El propósito final es obtener subtítulos tanto en la lengua original como en español, respetando la naturalidad del discurso y adaptando el estilo a contextos profesionales como el doblaje audiovisual.

Para lograrlo, se ha adoptado un enfoque híbrido que combina técnicas avanzadas de procesamiento de audio con el uso de modelos de inteligencia artificial especializados en comprensión y generación de lenguaje natural. La transcripción del audio se realiza mediante **Whisper-timestamped**, que permite realizar una transcripción del audio para el idioma configurado, así como generar marcas temporales precisas para los diálogos. Por su parte, la corrección lingüística y la traducción al español se llevan a cabo mediante **modelos LLM**, siendo capaces de interpretar el contexto de la escena.

Respecto al pipeline, el sistema realiza los siguientes pasos: extrae el audio del vídeo, lo procesa para optimizar su claridad, lo segmenta en fragmentos adecuados, lo transcribe con precisión y lo traduce manteniendo la fidelidad semántica. Finalmente, se genera automáticamente un archivo de subtítulos en formato `.srt`, gracias a las marcas de tiempo generadas durante la transcripción.

Este enfoque permite automatizar el proceso de subtitulación multilingüe con un alto grado de calidad, reduciendo significativamente el tiempo y el esfuerzo necesarios en tareas habitualmente manuales dentro del flujo de trabajo audiovisual.

---

### Contenido del Repositorio

El proyecto está estructurado de la siguiente manera:

- **`/subtitulos`**:
  - Contiene los archivos `.srt` exportados.
  - Se incluyen archivos de audio separados en `vocals` y `background music`.

- **`/videos`**:
  - Almacena vídeos de ejemplo para el sistema de pruebas.
  - Cada vídeo incluye el doblaje original, subtítulos en turco y subtítulos en español.

- **`Memoria del proyecto`**:
  - Documento detallado que describe el desarrollo, metodología y resultados del proyecto.

- **`requirements.txt`**:
  - Lista de todas las librerías de Python necesarias para ejecutar el proyecto.

- **`Whisper_APIConCuota.ipynb`**:
  - Una implementación anterior del *pipeline* que funciona perfectamente utilizando la API de Gemini.

- **`Whisper_timestamped.ipynb`**:
  - *Pipeline* más robusto, diseñado para procesar vídeos de mayor longitud.
  - Incluye nuevas consultas a la API y correcciones en el *prompt*.