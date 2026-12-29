# Guía de instalación y uso — Parte A: Doñana

Este proyecto analiza la evolución de la superficie inundada en Doñana mediante mosaicos de imágenes Sentinel-2. El análisis se realiza localmente a partir de archivos GeoTIFF, utilizando Python.

## 1. Requisitos e instalación de paquetes

### Entorno de trabajo

El código se ha desarrollado en **Visual Studio Code (VS Code)**, utilizando Python mediante un entorno de **Anaconda**.

Para ejecutar el Notebook es necesario disponer de las siguientes librerías y paquetes:

| Paquete | Utilidad |
|---|---|
| `numpy` | Operaciones numéricas y tratamiento de matrices de datos. |
| `pandas` | Organización, tratamiento y exportación de tablas y catálogos. |
| `rasterio` | Lectura, escritura y tratamiento de imágenes ráster GeoTIFF. |
| `matplotlib` | Generación de gráficos y representaciones de las imágenes. |
| `ipywidgets` | Controles interactivos para la visualización temporal. |
| `ipympl` | Soporte para el modo interactivo de Matplotlib en el Notebook. |
| `pillow` | Tratamiento de imágenes y generación de animaciones GIF. |
| `imageio-ffmpeg` | Proporciona FFmpeg para exportar la animación a formato MP4. |
| `ipykernel` | Permite utilizar el entorno Python como kernel del Notebook. |

Las bibliotecas `pathlib`, `re`, `time` e `IPython` también se utilizan en el código. Las tres primeras forman parte de la biblioteca estándar de Python e IPython se instala como dependencia del entorno de Jupyter.

### Instalación mediante Anaconda

Se recomienda instalar los paquetes desde **Anaconda Prompt**, con el entorno de trabajo activado.

Por ejemplo, para crear un entorno nuevo:

```bash
conda create -n donana python=3.11
conda activate donana
```

A continuación, instalar las dependencias:

```bash
conda install -c conda-forge numpy pandas rasterio matplotlib ipywidgets ipympl pillow imageio-ffmpeg ipykernel
```

Si ya se dispone de un entorno de Python preparado, no es necesario crear otro: basta con activarlo e instalar en él los paquetes que falten.

En VS Code deben estar instaladas las extensiones **Python** y **Jupyter**. Al abrir el Notebook, hay que seleccionar como kernel el entorno de Anaconda en el que se han instalado las dependencias.

## 2. Organización de las carpetas del proyecto

Para que el Notebook encuentre correctamente las imágenes, es importante mantener la siguiente estructura de directorios:

```text
Parte_A_Donana/
│
├── Parte_A_Donana_local_reproducible_documentado.ipynb
│
├── datos/
│   └── imagenes/
│       ├── MOSAICO_....tif
│       ├── MOSAICO_....tif
│       └── ...
│
└── resultados/
```

**Elementos necesarios:**

- `Parte_A_Donana_local_reproducible_documentado.ipynb`: Notebook que contiene el código y las explicaciones del análisis.
- `datos/imagenes/`: carpeta que debe contener todos los mosaicos originales Sentinel-2 en formato `.tif`. Estos archivos son los datos de entrada necesarios para reproducir el análisis.
- `resultados/`: carpeta donde se guardan las tablas, gráficos, imágenes y animaciones generadas durante la ejecución.

### Carpetas y archivos que se generan automáticamente

El código localiza la carpeta `datos/imagenes` buscando en el directorio de trabajo actual y en sus carpetas superiores. A partir de ella establece las rutas del proyecto y crea las carpetas de salida necesarias.

Durante la ejecución se generan, entre otros, los siguientes elementos:

```text
Parte_A_Donana/
│
├── datos/
│   ├── imagenes/
│   │   └── ... mosaicos originales ...
│   │
│   ├── catalogo_local_mosaicos.csv
│   │
│   └── imagenes_preparadas/
│       ├── ... mosaicos preparados ...
│       └── mascaras/
│           └── ... máscaras de nubes ...
│
└── resultados/
    ├── ... tablas y archivos CSV ...
    ├── ... gráficos e imágenes ...
    ├── ... animaciones GIF ...
    └── evolucion_inundacion_donana_interactiva.mp4
```

El catálogo local y las imágenes preparadas se generan a partir de los mosaicos originales. No es necesario incorporarlos previamente a la carpeta del proyecto.

**Importante:** hay que conservar los nombres y la ubicación de las carpetas indicadas. En particular, los mosaicos originales deben permanecer dentro de `datos/imagenes/`, ya que el Notebook utiliza esa ruta para localizarlos automáticamente.

## 3. Ejecución del Notebook

Una vez preparado el entorno y organizada la estructura de carpetas:

1. Abrir en VS Code la carpeta `Parte_A_Donana` como carpeta del proyecto.
2. Abrir el archivo `Parte_A_Donana_local_reproducible_documentado.ipynb`.
3. Seleccionar el kernel de Python correspondiente al entorno de Anaconda preparado.
4. Ejecutar las celdas siguiendo el orden del Notebook, desde el principio hasta el final (hay alguna celda de ilustración de resultados que se pueden omitir su ejecución, pero como mucho tarda 5 minutos una que representa todos los mosaicos clasificados una lista a elección resultado del cribado).

El funcionamiento de cada fase se va explicando a lo largo del propio archivo, mediante apartados de texto que describen el objetivo de las operaciones y los resultados que se van obteniendo.

Por tanto, se recomienda leer las explicaciones que preceden a cada bloque de código y ejecutar las celdas de forma secuencial, ya que algunas utilizan variables y resultados generados en las fases anteriores.

### Selección de mosaicos mediante índices

Durante la ejecución aparecen algunas celdas que solicitan introducir un número entero para seleccionar el mosaico que se desea visualizar.

En concreto, hay tres selecciones de este tipo:

- **Primera selección:** permite elegir un mosaico del inventario completo de imágenes originales.
- **Segunda selección:** permite elegir una posición dentro de la lista de mosaicos que han superado el cribado por nubes, para comparar distintas composiciones espectrales.
- **Tercera selección:** permite elegir una posición dentro de esa misma lista para comprobar visualmente la preparación de la imagen y la máscara de nubes.

En cada caso, el propio Notebook muestra el intervalo de números válidos. Hay que introducir un valor comprendido entre los límites indicados.

Como combinación ilustrativa para realizar estas tres selecciones se pueden introducir:

| Selección | Valor de ejemplo |
|---|---:|
| Primera selección | `60` |
| Segunda selección | `17` |
| Tercera selección | `17` |

Estos valores son orientativos: se puede introducir cualquier otro número válido dentro del intervalo que muestre cada celda.

## 4. Resultados y visualización interactiva

A medida que se ejecutan las celdas, el Notebook genera los resultados del análisis y los guarda en las carpetas correspondientes.

Entre ellos se encuentran:

- Catálogos e inventarios de los mosaicos originales.
- Tablas con las métricas de calidad y los resultados del cribado por nubes.
- Imágenes preparadas y máscaras de nubes.
- Comparaciones visuales de las composiciones espectrales.
- Tablas y gráficos con la evolución de la superficie inundada.
- Animaciones GIF y una película en formato MP4.

Al final del Notebook se incluye una visualización interactiva de la evolución temporal. Esta permite reproducir y pausar la animación, avanzar o retroceder entre fechas y seleccionar distintos momentos mediante un deslizador.

La película interactiva utiliza imágenes con una resolución reducida exclusivamente para facilitar su reproducción. Esta reducción no modifica los datos ni los cálculos empleados para estimar la superficie inundada.

Los archivos generados se guardan en la carpeta `resultados` del proyecto, mientras que los mosaicos originales se mantienen sin modificar.
