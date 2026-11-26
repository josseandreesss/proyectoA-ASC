# Detección preictal específica por paciente en CHB-MIT

Proyecto final para la asignatura **Aplicaciones de Soft Computing** (Universidad de Sevilla).

Este repositorio contiene el código y la memoria final de un flujo de trabajo (*pipeline*) específico por paciente y libre de fugas de datos para la discriminación preictal/interictal sobre EEG de cuero cabelludo, comparando **potencia de banda relativa** (línea base), **entropía espectral** (biomarcador) y una **red neuronal convolucional compacta (estilo EEGNet)** sobre la señal cruda bajo validación dejando una crisis fuera (*Leave-One-Seizure-Out*, LOSO).

## Contenido del repositorio

* `Informe_Final_EEG.pdf`: Memoria completa del proyecto con la metodología, resultados, análisis de errores y discusión. *(Ajustar el nombre al de tu archivo PDF)*.
* `pipeline_chbmit.ipynb`: Cuaderno de Jupyter/Colab con el procesamiento completo (lectura de archivos `.edf`, filtrado, etiquetado SOP/SPH, extracción de características, entrenamiento de modelos y evaluación estadística mediante *bootstrap*). *(Ajustar al nombre real de tu notebook/script)*.
* `report/`: Código fuente en LaTeX (`.tex`) y figuras generadas. *(Opcional, si decides subirlo)*.

## Conjunto de datos

Los experimentos utilizan cinco pacientes (`chb01`, `chb03`, `chb06`, `chb10`, `chb13`) de la base de datos pública **CHB-MIT Scalp EEG Database** (v1.0.0), disponible en PhysioNet:
* Enlace de descarga: https://physionet.org/content/chbmit/1.0.0/
* DOI: `10.13026/C2K01R`

*(Los archivos `.edf` originales no se incluyen en este repositorio por su tamaño; el notebook está preparado para descargarlos directamente o leerlos desde Google Drive).*

## Requisitos e instalación

El código está desarrollado en Python 3 y ejecutado en Google Colab con aceleración GPU. Las dependencias principales son:

```bash
pip install mne numpy scipy pandas scikit-learn torch matplotlib
