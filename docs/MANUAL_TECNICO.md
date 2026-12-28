# Manual técnico — Aprendizaje no supervisado: agrupamiento con K-Means y métodos jerárquicos

Repositorio: https://github.com/LCastillo9806/mlds-m2u4-clustering-no-supervisado · Módulo 2 · Introducción a Machine Learning con Python · Unidad 4 · Aprendizaje no supervisado: agrupamiento

## 1. Propósito

Este manual explica cómo instalar el entorno, obtener los datos y ejecutar los notebooks del repositorio, y documenta su estructura técnica y los problemas conocidos.

## 2. Estructura del repositorio

```text
mlds-m2u4-clustering-no-supervisado/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_agrupamiento_kmeans_jerarquico.ipynb
│   ├── 02_tarea4_credito_aleman_clustering.ipynb
├── figuras/            # figuras extraídas de las salidas y diagramas
└── docs/
    ├── INFORME.md / INFORME.pdf
    └── MANUAL_TECNICO.md / MANUAL_TECNICO.pdf
```

## 3. Requisitos

- Python 3.10 o superior (los notebooks se ejecutaron originalmente en Google Colab con Python 3.10).
- Navegador web y cuenta de Google para ejecutar en Colab, o Jupyter Lab en local.

| Paquete | Uso |
|---|---|
| `scikit-learn` | aprendizaje automático |
| `pandas` | manipulación de datos tabulares |
| `numpy` | cómputo numérico con arreglos |
| `scipy` | estadística y pruebas de hipótesis |
| `matplotlib` | visualización 2D/3D |
| `seaborn` | visualización estadística |
| `jupyter` | entorno de notebooks |

## 4. Ejecución en Google Colab (recomendada)

1. Abre el notebook con el botón *Abrir en Colab* (tabla siguiente).
2. Ejecuta las celdas en orden (`Entorno de ejecución → Ejecutar todas`).
3. Si una celda instala paquetes con `!pip install`, reinicia el entorno cuando Colab lo solicite.
4. Las celdas de envío al calificador del curso (`session`, `rlxcrypt`, UNCode) solo funcionaban con credenciales del curso: puedes omitirlas.

| Notebook | Colab |
|---|---|
| 01_agrupamiento_kmeans_jerarquico.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m2u4-clustering-no-supervisado/blob/main/notebooks/01_agrupamiento_kmeans_jerarquico.ipynb) |
| 02_tarea4_credito_aleman_clustering.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/mlds-m2u4-clustering-no-supervisado/blob/main/notebooks/02_tarea4_credito_aleman_clustering.ipynb) |

## 5. Ejecución local

```bash
git clone https://github.com/LCastillo9806/mlds-m2u4-clustering-no-supervisado.git
cd mlds-m2u4-clustering-no-supervisado
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Las celdas propias de Colab (`google.colab.drive.mount`, `files.upload`) deben reemplazarse por rutas locales al ejecutar fuera de Colab.

## 6. Datos

| Conjunto | Fuente |
|---|---|
| titanic.csv | https://raw.githubusercontent.com/JuezUN/datasets/master/titanic.csv |
| credit-german.csv | https://raw.githubusercontent.com/JuezUN/datasets/master/credit-german.csv |

Los datos no se versionan en el repositorio: se descargan desde las celdas de cada notebook o deben ubicarse junto a él.

## 7. Descripción técnica de los notebooks

### `01_agrupamiento_kmeans_jerarquico.ipynb`

Agrupamiento: K-Means y jerárquico — K-Means, inercia, silueta, homogeneidad, información mutua, índice de Rand, matriz de contingencia, `AgglomerativeClustering` y aplicación al Titanic con interpretación de centroides.

| Elemento | Valor |
|---|---|
| Celdas de código | 66 |
| Celdas de texto | 79 |
| Celdas ejecutadas | 66 |
| Figuras en las salidas | 22 |
| Librerías importadas | `IPython`, `google`, `matplotlib`, `numpy`, `pandas`, `seaborn`, `sklearn`, `warnings` |
| Funciones definidas | `experiment_number_of_clusters`, `experiment_hyerarchical`, `plot_cluster_predictions`, `plot_metric`, `plot_extern_metric`, `show_contigency_matrix`, `show_survival_ratios`, `show_centroids` |

### `02_tarea4_credito_aleman_clustering.ipynb`

Tarea 4 — crédito alemán — Separación `X, y`, codificación binaria de etiquetas, preprocesamiento mixto, porcentaje de clientes 'good' por grupo, evaluación interna (silueta) y externa (Rand) e interpretación de centroides.

| Elemento | Valor |
|---|---|
| Celdas de código | 29 |
| Celdas de texto | 52 |
| Celdas ejecutadas | 0 |
| Figuras en las salidas | 2 |
| Librerías importadas | `matplotlib`, `numpy`, `pandas`, `scipy`, `seaborn`, `sklearn`, `warnings` |
| Funciones definidas | `separar_X_y`, `codificar`, `preprocesar`, `proporcion_cluster`, `experimento_silueta`, `experimento_rand`, `centroides` |

## 8. Problemas conocidos y solución

Celdas que quedaron con error en la ejecución guardada (se conservan tal cual para reflejar el trabajo original):

| Notebook | Celda | Error | Detalle |
|---|---|---|---|
| 02_tarea4_credito_aleman_clustering.ipynb | 46 | `SyntaxError` | ignored |

- `ModuleNotFoundError`: instala el paquete indicado con `pip install <paquete>` o revisa `requirements.txt`.
- `FileNotFoundError`: ejecuta primero la celda de descarga de datos o ajusta la ruta del archivo.
- Versiones: los notebooks se escribieron en 2023; si una API cambió (p. ej. parámetros obsoletos de scikit-learn o pandas), consulta el aviso `FutureWarning` y ajusta el argumento.
