# Aprendizaje no supervisado: agrupamiento con K-Means y métodos jerárquicos

> **Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia**  
> Módulo 2 · Introducción a Machine Learning con Python · Unidad 4 · Aprendizaje no supervisado: agrupamiento

![Python](https://img.shields.io/badge/Python-informational?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-informational?style=flat-square) ![pandas](https://img.shields.io/badge/pandas-informational?style=flat-square) ![numpy](https://img.shields.io/badge/numpy-informational?style=flat-square) ![scipy](https://img.shields.io/badge/scipy-informational?style=flat-square) ![matplotlib](https://img.shields.io/badge/matplotlib-informational?style=flat-square) ![seaborn](https://img.shields.io/badge/seaborn-informational?style=flat-square)

Unidad de agrupamiento: métodos basados en centroides (K-Means) y jerárquicos (aglomerativo), selección del número de grupos con el método del codo y el coeficiente de silueta, y evaluación externa con homogeneidad, información mutua, índice de Rand y matriz de contingencia. Se aplica al Titanic y, en la tarea, al riesgo de crédito alemán interpretando los centroides.

![Flujo de trabajo](figuras/00_flujo.png)

## Contenido

| # | Notebook | Tipo | Descripción | Colab |
|---|---|---|---|---|
| 1 | [`01_agrupamiento_kmeans_jerarquico.ipynb`](notebooks/01_agrupamiento_kmeans_jerarquico.ipynb) | Notebook | **Agrupamiento: K-Means y jerárquico.** K-Means, inercia, silueta, homogeneidad, información mutua, índice de Rand, matriz de contingencia, `AgglomerativeClustering` y aplicación al Titanic con interpretación de centroides. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m2u4-clustering-no-supervisado/blob/main/notebooks/01_agrupamiento_kmeans_jerarquico.ipynb) |
| 2 | [`02_tarea4_credito_aleman_clustering.ipynb`](notebooks/02_tarea4_credito_aleman_clustering.ipynb) | Tarea | **Tarea 4 — crédito alemán.** Separación `X, y`, codificación binaria de etiquetas, preprocesamiento mixto, porcentaje de clientes 'good' por grupo, evaluación interna (silueta) y externa (Rand) e interpretación de centroides. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m2u4-clustering-no-supervisado/blob/main/notebooks/02_tarea4_credito_aleman_clustering.ipynb) |

## Resultados destacados

- En el dataset *moons*, K-Means alcanza una silueta de 0,48 pero no separa las lunas; el clustering jerárquico sí sigue la forma no convexa.

## Galería

**Clusters de K-Means y sus centroides.**

<img src="figuras/01_agrupamiento_kmeans_jerarquico_fig02.png" width="620">

**Método del codo: inercia vs k.**

<img src="figuras/01_agrupamiento_kmeans_jerarquico_fig03.png" width="620">

**Coeficiente de silueta vs k.**

<img src="figuras/01_agrupamiento_kmeans_jerarquico_fig05.png" width="620">

**K-Means sobre *moons* (silueta = 0,481).**

<img src="figuras/01_agrupamiento_kmeans_jerarquico_fig10.png" width="620">

**Clustering aglomerativo sobre *moons*.**

<img src="figuras/01_agrupamiento_kmeans_jerarquico_fig12.png" width="620">

**Inercia vs k en el caso Titanic.**

<img src="figuras/01_agrupamiento_kmeans_jerarquico_fig17.png" width="620">

**Evaluación de la silueta por número de grupos.**

<img src="figuras/02_tarea4_credito_aleman_clustering_fig00.png" width="620">

**Evaluación externa con el índice de Rand.**

<img src="figuras/02_tarea4_credito_aleman_clustering_fig01.png" width="620">

## Conclusiones

- Inercia y silueta no siempre coinciden: conviene combinarlas con conocimiento del dominio para elegir k.
- K-Means supone grupos convexos; para formas no convexas el clustering jerárquico da mejores resultados.
- Los centroides traducen el agrupamiento a perfiles de clientes interpretables, útil en riesgo de crédito.

## Documentación

| Documento | Markdown | PDF |
|---|---|---|
| Informe técnico (resultados, figuras y conclusiones) | [INFORME.md](docs/INFORME.md) | [INFORME.pdf](docs/INFORME.pdf) |
| Manual técnico (instalación, ejecución, datos, solución de problemas) | [MANUAL_TECNICO.md](docs/MANUAL_TECNICO.md) | [MANUAL_TECNICO.pdf](docs/MANUAL_TECNICO.pdf) |

## Ejecución rápida

**En Google Colab:** usa el botón *Abrir en Colab* de cada notebook en la tabla de contenido.

**En local:**

```bash
git clone https://github.com/LCastillo9806/mlds-m2u4-clustering-no-supervisado.git
cd mlds-m2u4-clustering-no-supervisado
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

## Datos

| Conjunto | Fuente |
|---|---|
| titanic.csv | https://raw.githubusercontent.com/JuezUN/datasets/master/titanic.csv |
| credit-german.csv | https://raw.githubusercontent.com/JuezUN/datasets/master/credit-german.csv |

## Créditos

- **Autor:** Luis Alberto Castillo Sanabria ([@LCastillo9806](https://github.com/LCastillo9806)).
- **Programa:** Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia, cohorte 2023.
- Los enunciados, plantillas y textos guía de los talleres son material del equipo docente del diplomado; los créditos originales se conservan al final de cada notebook. Las soluciones, análisis y conclusiones son del autor.

## Parte del diplomado

Índice general: [diplomado-ml-datascience-unal](https://github.com/LCastillo9806/diplomado-ml-datascience-unal). Otros repositorios del mismo módulo:

- [mlds-m2u1-introduccion-scikit-learn](https://github.com/LCastillo9806/mlds-m2u1-introduccion-scikit-learn) — Introducción al aprendizaje computacional con scikit-learn
- [mlds-m2u2-evaluacion-sobreajuste](https://github.com/LCastillo9806/mlds-m2u2-evaluacion-sobreajuste) — Evaluación del desempeño, complejidad y sobreajuste
- [mlds-m2u3-clasificacion-no-lineal-series-tiempo](https://github.com/LCastillo9806/mlds-m2u3-clasificacion-no-lineal-series-tiempo) — Clasificación no lineal y series de tiempo con redes neuronales
- [mlds-m2u5-pca-pipelines-eigenfaces](https://github.com/LCastillo9806/mlds-m2u5-pca-pipelines-eigenfaces) — Reducción de dimensionalidad (PCA), eigenfaces y pipelines de scikit-learn
- [clasificacion-digitos-mnist-redes-neuronales](https://github.com/LCastillo9806/clasificacion-digitos-mnist-redes-neuronales) — Clasificación de dígitos manuscritos (MNIST) con redes neuronales
