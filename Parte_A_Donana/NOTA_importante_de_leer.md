# Parte A - Doñana

Análisis de la evolución de la superficie inundada mediante imágenes Sentinel-2.

## Sobre el código:

El código está hecho en VS-Code con un entorno de python creado en anaconda. Desde el cmd.exe de anaconda se descargaron distintas librerías y paquetes para preparar el entorno.
Estas quedan indicadas junto con la explicación del uso de este código en el archivo de esta carpeta llamado Instruciones_Del_Codigo.

En un principio se pretendía entregar ya ejecutado para ver los resultados sin esperar al tiempo de ejecución pero como genera imágenes y gifs, sobrepasa el límite de envió de un archivo de Github.

También es importante a la hora de ejecutarlo, como hace uso de rutas dentro de los archivos locales del ordenador que lo ejecute, que para que funcione ha de detener una carpeta en su mismo nivel llamada datos y dentro de ella otra carpeta llamada imágenes que contendrá las imágenes de estudio, tal y como he pretendido reproducir en este repositorio, pero no estoy seguro de como se trabaja en GitHub.
Si se prefiere se me puede solicitar por correo el archivo .rar que al extraer conserva la estructura local deseada.

En caso de ejecutarlo, fijarse sobre todo en los textos de los Markdown y en los resultados de las celdas al ejecutarlas. El código en si parece muy largo por la metodología de trabajo que hice. Se podría haber optimizado algo más definiendo muchas funciones al principio pues se repiten su uso en varias celdas, sin embargo hubiera seguido siendo largo por el resultado cuidado que quería obtener de cada celda.
El trabajo está más desarrollado en el archivo de VS-Code que en la memoria e cuento a algunas visualizaciones extra.

El código genera información tal como archivos .csv, .gifs, .png y .mp4 en la carpeta de resultados. Dejo adjuntos en esa carpeta algunos resultados obtenidos de una ejecución del código que se hacen referencia en la memoria, en caso de ejecutar de nuevo el código cambiando algún parámetro se deberían sustituir por los de la nueva ejecución.

## Herramientas externas y referencias utilizadas

### 1. Herramientas de apoyo

**ChatGPT (OpenAI) — GPT-6, plan gratuito**

Se ha utilizado como herramienta de asistencia durante el desarrollo del código Python. El planteamiento conceptual, la metodología de análisis, las decisiones técnicas y la definición de los procedimientos han sido elaborados por el autor.

La utilización de ChatGPT ha consistido principalmente en trasladar progresivamente las ideas y los procedimientos definidos a código Python ejecutable, así como en revisar errores de sintaxis, funcionamiento y ejecución. El código generado se ha ido comprobando y ajustando de forma iterativa, corrigiendo también los errores y propuestas incorrectas que podían surgir durante este proceso.

Por tanto, se ha empleado como apoyo de programación y depuración, no como sustituto del diseño metodológico ni de las decisiones adoptadas durante el trabajo.

**Texmate — Editor de LaTeX con asistencia de inteligencia artificial**

Se ha utilizado para la elaboración y edición de la memoria técnica. Esta herramienta permite trabajar con documentos LaTeX y ofrece asistencia mediante IA para proponer modificaciones en el documento. Su uso se ha centrado principalmente en facilitar ajustes de formato, presentación y organización visual de la memoria.

Página web: https://texmate.es/

### 2. Fuentes de información y referencias

**Google Earth Engine (Google)**

Plataforma utilizada para acceder a la colección de imágenes Sentinel-2 y realizar las operaciones de consulta y preparación de los datos satelitales empleados en el proyecto.

https://earthengine.google.com/

**Copernicus Browser (Copernicus Data Space Ecosystem)**

Herramienta de consulta y visualización de imágenes satelitales del programa Copernicus. Se ha utilizado como recurso de referencia para la inspección visual de imágenes y el contexto de observación de la zona de estudio.

https://browser.dataspace.copernicus.eu/

**EFE:Verde — «La marisma de Doñana, prácticamente inundada tras el tren de borrascas»**

Artículo periodístico consultado como referencia contextual sobre la situación de inundación de la marisma de Doñana tras el episodio de borrascas.

https://efeverde.com/la-marisma-de-donana-practicamente-inundada-tras-el-tren-de-borrascas/

**Consultas e intercambio de conocimientos con compañeros de la Escuela Técnica Superior de Ingeniería Agronómica, Alimentaria y de Biosistemas (ETSIAAB)**

Se han realizado consultas informales a compañeros de la Escuela de Agrónomos para contrastar ideas, resolver dudas y complementar determinados aspectos del trabajo mediante el intercambio de conocimientos.
