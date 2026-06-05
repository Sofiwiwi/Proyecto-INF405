# Clasificación de Enfermedades Respiratorias

Proyecto de Procesamiento de Señales e Imágenes.

## Autores

- Gonzalo Michea
- Sofía Ramírez
- Marco Repetto
## Descripción

Este repositorio contiene el desarrollo de un pipeline para la clasificación automática de enfermedades respiratorias usando audio respiratorio, metadatos clínicos y representaciones multimodales.

Los **6 Objetivos Específicos** del proyecto a desarrollar:

| OE | Descripción |
|----|-------------|
| OE1 | Preprocesamiento de archivos de audio .wav |
| OE2 | Extracción de características acústicas (MFCC, Mel-spectrogram, energía, etc.) |
| OE3 | Comparación de representaciones de audio |
| OE4 | Integración multimodal (audio + metadatos clínicos) |
| OE5 | Evaluación con métricas para clasificación multiclase desbalanceada |
| OE6 | Análisis comparativo: audio crudo vs. embeddings precomputados |

## Estructura del repositorio

```text
repo-respiratorio/
├── README.md
├── requirements.txt
├── .gitignore
└── notebooks/
    ├── outputs/
    └── proyecto_respiratorio.ipynb
```



## Requisitos

- Python 3.10 o superior.
- Git.

## Instalación local

### En Linux / Ubuntu / macOS

1. Clona el repositorio:

bash
git clone https://github.com/GonzaMichea/INF405-Proyecto-Procesamiento-Senales-e-Imagenes.git
cd INF405-Proyecto-Procesamiento-Senales-e-Imagenes


2. Crea y activa un entorno virtual:

bash
python3 -m venv .venv
source .venv/bin/activate


3. Instala las dependencias:

bash
pip install --upgrade pip
pip install -r requirements.txt


### En Windows

1. Clona el repositorio:

powershell
git clone https://github.com/GonzaMichea/INF405-Proyecto-Procesamiento-Senales-e-Imagenes.git
cd INF405-Proyecto-Procesamiento-Senales-e-Imagenes


2. Crea y activa un entorno virtual:

powershell
py -m venv .venv
.venv\Scripts\activate


3. Instala las dependencias:

powershell
python -m pip install --upgrade pip
pip install -r requirements.txt





## Ejecución

1. Abre la carpeta del proyecto.
2. Selecciona el intérprete de Python del entorno .venv.
3. Abre notebooks/proyecto_respiratorio.ipynb.
4. Ejecuta el notebook usando el kernel del entorno virtual.

## Ejecución en Google Colab

Puedes abrir el notebook desde GitHub con este enlace:

[https://colab.research.google.com/github/GonzaMichea/INF405-Proyecto-Procesamiento-Senales-e-Imagenes/blob/main/notebook/proyecto_respiratorio.ipynb](https://colab.research.google.com/github/GonzaMichea/INF405-Proyecto-Procesamiento-Senales-e-Imagenes/blob/main/notebook/proyecto_respiratorio.ipynb)

## Dependencias

Las dependencias del proyecto se encuentran en requirements.txt.


## Uso del dataset

Este proyecto utiliza el dataset de la competencia [Medical Sound Classification Challenge](https://www.kaggle.com/competitions/airs-ai-in-respiratory-sounds) de Kaggle.

El dataset incluye audio respiratorio y metadatos clínicos organizados por `candidateID`. Para cada individuo, se dispone de `train.csv`, `test.csv` y una carpeta con archivos como `cough.wav`, `vowel.wav`, `emb_cough.json` y `emb_vowel.json`.

Debido al tamaño de los archivos, el dataset no se incluye en el repositorio. Antes de ejecutar el notebook, descarga los datos y colócalos en la estructura esperada por el pipeline.