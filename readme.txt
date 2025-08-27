El archivo zip contiene la siguiente información:
- Directorio 'subtítulos', con los respectivos archivos .srt exportados, y un par de audios que representan la separación en vocals y background music. Comentar que existe un separador más agresivo que dividía mejor el audio de las voces, pero generaba problemas a la hora de transcribir por errores fonéticos.
- Directorio 'videos', donde están almacenados un par de vídeos de ejemplo. Estos vídeos están en el doblaje original, con los subtítulos en turco, y con los subtítulos en español.
- Memoria del proyecto.
- Presentación en formato pdf.
- Archivo requirements.txt con las librerías necesarias.
- Archivo Whisper_APIConCuota.ipynb, el cual es una implementación anterior a la actual, pero donde el pipeline funciona a la perfección usando la API de Gemini. También se adjunta el archivo Whisper_timestamped.ipynb, donde se configura un pipeline mucho más robusto para procesar vídeos de mayor longitud, además de agregar nuevas consultas a API y correcciones en el prompt.