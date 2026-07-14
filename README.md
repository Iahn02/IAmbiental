# IA y Explotación de Recursos Naturales

Proyecto de análisis de datos del curso **Minería de Datos (BIY7121)**. Estudia la relación
entre la adopción de Inteligencia Artificial en sectores extractivos y el impacto ambiental,
integrando seis técnicas de Machine Learning sobre un mismo panel de datos.

## Pregunta de investigación

> ¿La adopción de IA en sectores extractivos **reduce** o **intensifica** el impacto ambiental?

## Datos

- **Unidad de análisis:** país × año (panel de 15 países × 10 años = 150 filas).
- **Período:** 2015–2024.
- **Países (iso3):** USA, CHN, RUS, AUS, IND, CAN, BRA, IDN, DEU, GBR, NOR, ZAF, NGA, MEX, COD.
- **Variables:** patentes de IA (proxy WIPO G06N), emisiones de CO₂, pérdida forestal,
  gasto en I+D, variables político-institucionales (regulación ambiental, orientación política) y
  features derivadas (`intensidad_co2`, `var_deforestacion_pct`, `impacto_ambiental`, etc.).

> ⚠️ **Nota de honestidad científica:** los datos son **sintéticos** (generados con `numpy`, seed=42),
> calibrados para emular órdenes de magnitud realistas de fuentes públicas (IEA, Global Forest Watch,
> WIPO). No representan mediciones reales; el objetivo es la **demostración metodológica**. Esto se
> declara explícitamente en las secciones de Datos, Limitaciones y Ética del paper.

## Estructura del repositorio

```
.
├── paper/                 Paper científico (formato IMRaD) + figuras
│   ├── Paper_Examen_Final.pdf
│   ├── Paper_Examen_Final.md
│   └── figuras/           5 figuras clave del análisis
├── notebooks/             Un notebook por técnica (Talleres 2–7)
│   ├── Taller_2_Integracion_EDA.ipynb        Integración de fuentes + EDA
│   ├── Taller_3_Reglas_Asociacion.ipynb      Reglas de asociación (Apriori)
│   ├── Taller_4_Regresion_Lineal.ipynb       Regresión lineal múltiple
│   ├── Taller_5_Modelos_Bayesianos.ipynb     Naive Bayes (Gaussian / Multinomial)
│   ├── Taller_6_Arboles_RandomForest.ipynb   Árboles de decisión + Random Forest
│   └── Taller_7_Clustering_KMeans.ipynb      Segmentación K-Means
├── data/                  Datasets derivados
│   └── dataset_binarizado_T3.csv
├── storytelling/          Comunicación de resultados
│   ├── Post_LinkedIn.md
│   ├── Guion_Presentacion.md / .pdf
│   └── Preparacion_Interrogacion.md
└── docs/
    └── Definicion_del_Proyecto.md            Planteamiento, hipótesis y fuentes
```

## Metodología

El proyecto sigue el marco **CRISP-DM** e integra seis técnicas en una sola narrativa:

| Técnica | Aporte |
|---------|--------|
| EDA (Taller 2) | Distribución muy asimétrica: la innovación en IA está concentrada (USA/CHN). |
| Reglas de asociación (Taller 3) | Patrones de co-ocurrencia entre nivel de IA, región y categoría de impacto. |
| Regresión lineal (Taller 4) | Predicción de `intensidad_co2` y `var_deforestacion_pct`. |
| Naive Bayes (Taller 5) | Rol de las variables político-institucionales en la clasificación de impacto. |
| Árboles / Random Forest (Taller 6) | *Feature importance*: lo político-institucional domina la clasificación (~46%). |
| K-Means (Taller 7) | Perfiles de países ("eficiencia ambiental" vs. "acelerador de explotación"). |

**Hallazgo central:** a escala global la IA no ha desacoplado extracción y emisiones, pero
a escala per cápita sí se asocia con menor impacto —y ese efecto positivo aparece **solo cuando
existe una regulación ambiental fuerte que la acompañe**.

## Reproducibilidad

- Los notebooks corren en **Google Colab** sin edición manual (rutas relativas, `!pip install -q`
  para librerías no estándar como `mlxtend`).
- Todos los datasets se **regeneran de forma determinista** con `numpy` (seed=42); si un CSV no
  existe, el notebook lo reconstruye automáticamente.
- Particiones train/test 70/30 con `random_state=42`.

## Requisitos

`python 3.10+`, `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `mlxtend`.
