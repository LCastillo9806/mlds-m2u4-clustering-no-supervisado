# Informe técnico — Aprendizaje no supervisado: agrupamiento con K-Means y métodos jerárquicos

| Campo | Detalle |
|---|---|
| Autor | Luis Alberto Castillo Sanabria |
| Programa | Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia |
| Módulo | Módulo 2 · Introducción a Machine Learning con Python |
| Unidad | Unidad 4 · Aprendizaje no supervisado: agrupamiento |
| Periodo | 2023 |
| Repositorio | https://github.com/LCastillo9806/mlds-m2u4-clustering-no-supervisado |

## 1. Resumen

Unidad de agrupamiento: métodos basados en centroides (K-Means) y jerárquicos (aglomerativo), selección del número de grupos con el método del codo y el coeficiente de silueta, y evaluación externa con homogeneidad, información mutua, índice de Rand y matriz de contingencia. Se aplica al Titanic y, en la tarea, al riesgo de crédito alemán interpretando los centroides.

## 2. Objetivos

- Agrupar datos con K-Means y clustering aglomerativo.
- Seleccionar el número de clusters con inercia y silueta.
- Validar grupos con métricas externas cuando hay etiquetas.
- Interpretar los centroides para describir perfiles.

## 3. Metodología

El trabajo se desarrolló en notebooks de Jupyter ejecutados en Google Colab, siguiendo el flujo de la figura. Cada notebook combina explicación conceptual, código y salidas (tablas y gráficas), de modo que el análisis es reproducible.

![Figura 1](../figuras/00_flujo.png)

*Figura 1. Flujo de trabajo de la unidad (diagrama elaborado para este informe).*

Herramientas principales: `scikit-learn`, `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`.

## 4. Desarrollo y resultados

### 4.1 Agrupamiento: K-Means y jerárquico

**Tipo:** Notebook · **Notebook:** [`01_agrupamiento_kmeans_jerarquico.ipynb`](../notebooks/01_agrupamiento_kmeans_jerarquico.ipynb)

K-Means, inercia, silueta, homogeneidad, información mutua, índice de Rand, matriz de contingencia, `AgglomerativeClustering` y aplicación al Titanic con interpretación de centroides.

**Resultados:**

- En el dataset *moons*, K-Means alcanza una silueta de 0,48 pero no separa las lunas; el clustering jerárquico sí sigue la forma no convexa.

![Figura 2](../figuras/01_agrupamiento_kmeans_jerarquico_fig02.png)

*Figura 2. Clusters de K-Means y sus centroides.*

![Figura 3](../figuras/01_agrupamiento_kmeans_jerarquico_fig03.png)

*Figura 3. Método del codo: inercia vs k.*

![Figura 4](../figuras/01_agrupamiento_kmeans_jerarquico_fig05.png)

*Figura 4. Coeficiente de silueta vs k.*

![Figura 5](../figuras/01_agrupamiento_kmeans_jerarquico_fig10.png)

*Figura 5. K-Means sobre *moons* (silueta = 0,481).*

![Figura 6](../figuras/01_agrupamiento_kmeans_jerarquico_fig12.png)

*Figura 6. Clustering aglomerativo sobre *moons*.*

![Figura 7](../figuras/01_agrupamiento_kmeans_jerarquico_fig17.png)

*Figura 7. Inercia vs k en el caso Titanic.*

### 4.2 Tarea 4 — crédito alemán

**Tipo:** Tarea · **Notebook:** [`02_tarea4_credito_aleman_clustering.ipynb`](../notebooks/02_tarea4_credito_aleman_clustering.ipynb)

Separación `X, y`, codificación binaria de etiquetas, preprocesamiento mixto, porcentaje de clientes 'good' por grupo, evaluación interna (silueta) y externa (Rand) e interpretación de centroides.

![Figura 8](../figuras/02_tarea4_credito_aleman_clustering_fig00.png)

*Figura 8. Evaluación de la silueta por número de grupos.*

![Figura 9](../figuras/02_tarea4_credito_aleman_clustering_fig01.png)

*Figura 9. Evaluación externa con el índice de Rand.*

## 5. Conclusiones

1. Inercia y silueta no siempre coinciden: conviene combinarlas con conocimiento del dominio para elegir k.
2. K-Means supone grupos convexos; para formas no convexas el clustering jerárquico da mejores resultados.
3. Los centroides traducen el agrupamiento a perfiles de clientes interpretables, útil en riesgo de crédito.

## 6. Datos

| Conjunto | Fuente |
|---|---|
| titanic.csv | https://raw.githubusercontent.com/JuezUN/datasets/master/titanic.csv |
| credit-german.csv | https://raw.githubusercontent.com/JuezUN/datasets/master/credit-german.csv |

## 7. Créditos

- **Autor:** Luis Alberto Castillo Sanabria ([@LCastillo9806](https://github.com/LCastillo9806)).
- **Programa:** Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia, cohorte 2023.
- Los enunciados, plantillas y textos guía de los talleres son material del equipo docente del diplomado; los créditos originales se conservan al final de cada notebook. Las soluciones, análisis y conclusiones son del autor.
