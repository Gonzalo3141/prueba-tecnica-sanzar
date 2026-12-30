# Guía de instalación y uso — Parte B: Lorca

Este proyecto analiza los desplazamientos verticales del terreno en Lorca mediante datos EGMS (European Ground Motion Service) obtenidos a partir de técnicas InSAR, para el periodo comprendido entre diciembre de 2020 y noviembre de 2025.

El análisis se realiza localmente mediante Python, utilizando un archivo CSV con las mediciones de desplazamiento acumulado de los puntos de observación. El procesamiento incluye la organización espacial de los datos, la representación de la cobertura y las alturas, el cálculo de velocidades medias de desplazamiento, la identificación de zonas con movimientos significativos y la visualización de su evolución temporal.

## 1. Requisitos e instalación de paquetes

### Entorno de trabajo

El código se ha desarrollado en **Visual Studio Code (VS Code)**, utilizando Python mediante un entorno de **Anaconda**.

Para ejecutar el Notebook es necesario disponer de las siguientes librerías:

| Paquete | Utilidad |
|---|---|
| `numpy` | Operaciones numéricas y tratamiento de matrices. |
| `pandas` | Lectura, organización y tratamiento de los datos del archivo CSV. |
| `matplotlib` | Generación de gráficos y representaciones espaciales y temporales. |
| `scipy` | Operaciones científicas y tratamiento de datos espaciales, si se utilizan las funciones correspondientes del Notebook. |
| `pillow` | Tratamiento de imágenes y generación de animaciones GIF. |
| `imageio` | Escritura y exportación de imágenes y animaciones. |
| `ipykernel` | Permite utilizar el entorno Python como kernel del Notebook. |
| `ipywidgets` | Controles interactivos para la visualización, si se utilizan en el entorno Jupyter. |

También se utilizan módulos como `pathlib`, `os` y `time`, que forman parte de la biblioteca estándar de Python y no requieren instalación adicional.

### Instalación mediante Anaconda

Se recomienda instalar los paquetes desde **Anaconda Prompt**, con el entorno de trabajo activado.

Por ejemplo, para crear un entorno nuevo:

```bash
conda create -n lorca python=3.11
conda activate lorca
```

A continuación, instalar las dependencias:

```bash
conda install -c conda-forge numpy pandas matplotlib scipy pillow imageio ipykernel ipywidgets
```

Si ya se dispone de un entorno de Python preparado, no es necesario crear otro: basta con activarlo e instalar en él los paquetes que falten.

En VS Code deben estar instaladas las extensiones **Python** y **Jupyter**. Al abrir el Notebook, hay que seleccionar como kernel el entorno de Anaconda en el que se han instalado las dependencias.

## 2. Organización de las carpetas y datos de entrada

Para ejecutar correctamente el análisis es necesario disponer del archivo original de datos:

`lorca_egms_2020_2025.csv`

Este archivo contiene las coordenadas de los puntos de observación, sus alturas ortométricas y las series temporales de desplazamiento vertical acumulado.

**Importante:** debido al tamaño del archivo CSV, no ha sido posible incorporarlo directamente al repositorio de GitHub. Por tanto, es necesario descargarlo por separado y colocarlo en el mismo directorio que el Notebook de VS Code.

La estructura inicial del proyecto debe ser la siguiente:

```text
Parte_B_Lorca/
│
├── Analisis_Lorca_EGMS_definitivo.ipynb
│
├── lorca_egms_2020_2025.csv
│
└── resultados_lorca/
```

El archivo CSV debe conservar exactamente su nombre y ubicación para que el Notebook pueda localizarlo correctamente.

### Datos de entrada

El archivo contiene:

- `pid`: identificador de cada punto de observación.
- `easting` y `northing`: coordenadas proyectadas de los puntos.
- `height_ortho`: altura ortométrica.
- Columnas temporales: desplazamiento vertical acumulado en milímetros para las distintas fechas de observación.

Las coordenadas se encuentran en el sistema de referencia **ETRS89-LAEA (EPSG:3035)**. Las observaciones temporales tienen una separación aproximada de seis días.

## 3. Parámetros configurables del análisis

Al comienzo del Notebook se definen varios parámetros que permiten modificar determinados criterios del procesamiento.

Entre los más relevantes se encuentran:

- **`MAX_MISSING_FRACTION`**: establece la fracción máxima de observaciones temporales ausentes que puede tener un punto para conservarse en el análisis. En la configuración utilizada se fija en `0.10`, es decir, un 10 %.
- **`MIN_NEIGHBORS_TO_FILL`**: determina el número mínimo de vecinos con altura válida necesario para estimar la altura de una celda sin datos. Se utiliza un mínimo de `4` vecinos.
- **`SUBSIDENCE_THRESHOLD_MM_YEAR`**: define el umbral de velocidad utilizado para seleccionar los puntos con movimientos significativos. El valor empleado en el análisis es `10` mm/año.

Estos parámetros pueden modificarse para estudiar cómo afectan los criterios de selección y representación a los resultados. En particular, cambiar el umbral de velocidad permite analizar subconjuntos de puntos con distintas magnitudes de desplazamiento.

La selección utiliza el valor absoluto de la velocidad, por lo que, en términos generales, puede incluir tanto movimientos ascendentes como descendentes.

## 4. Ejecución del Notebook

Una vez preparado el entorno y descargado el archivo CSV:

1. Abrir en VS Code la carpeta `Parte_B_Lorca` como carpeta del proyecto.
2. Comprobar que el archivo `lorca_egms_2020_2025.csv` se encuentra junto al Notebook.
3. Abrir `Analisis_Lorca_EGMS_definitivo.ipynb`.
4. Seleccionar como kernel el entorno de Anaconda preparado.
5. Ejecutar las celdas siguiendo el orden del Notebook, desde el principio hasta el final.

El funcionamiento de cada fase se explica a lo largo del propio archivo mediante apartados de texto que describen las operaciones realizadas y los resultados obtenidos.

**Importante sobre el tiempo de ejecución:** la última celda del Notebook puede tardar aproximadamente **10 minutos** en completarse, debido al procesamiento necesario para generar la visualización temporal y su animación. Se recomienda esperar a que finalice antes de interrumpir la ejecución.

## 5. Resultados y archivos generados

Durante la ejecución se genera la carpeta `resultados_lorca`, donde se almacenan las representaciones gráficas y los resultados del análisis.

Entre los principales resultados se encuentran:

- `cobertura_altura_y_estimacion.png`: representación de la cobertura espacial de los datos, la distribución de alturas y la estimación de las celdas sin información de altura.
- `mapas_y_evolucion_temporal_umbral.png`: representación conjunta de las velocidades de desplazamiento, los puntos que superan el umbral seleccionado y la evolución temporal media de dicho subconjunto.
- `evolucion_desplazamiento_lorca.gif`: animación de la evolución temporal del desplazamiento vertical.
- `ultimo_fotograma_desplazamiento.png`: imagen correspondiente al último instante representado en la animación.

Los nombres anteriores corresponden a los resultados previstos por el Notebook. La carpeta de resultados se genera durante la ejecución, por lo que no es necesario crear previamente los archivos de salida.
La generación del gif tarda unos 10 minutos debido a la gran cantidad de registros temporales, pretendía adjuntarlo en este repositorio pero por ese mismo motivo ocupa demasiado.
