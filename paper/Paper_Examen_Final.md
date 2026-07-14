---
title: "IA y Explotación de Recursos Naturales: ¿Aliada o Acelerante del Impacto Ambiental?"
subtitle: "Un análisis multi-método sobre 15 economías extractivas (2015–2024)"
---

# IA y Explotación de Recursos Naturales: ¿Aliada o Acelerante del Impacto Ambiental?

**Un análisis multi-método sobre 15 economías extractivas (2015–2024)**

**Autores:** Daniel Isaac Elgueta Fuentes, Humberto Jesús León Aponte, Iahn Camilo Vera Moreno, Sebastián Andrés La Rosa Pérez
**Asignatura:** BIY7121 — Minería de Datos, Sección 002V
**Fecha:** 14 de julio de 2026

---

## Resumen

¿La adopción de inteligencia artificial (IA) en sectores extractivos reduce o intensifica el impacto ambiental? Este estudio integra seis técnicas de minería de datos —análisis exploratorio, reglas de asociación (Apriori), regresión lineal múltiple, clasificadores bayesianos, árboles de decisión/Random Forest y clustering K-Means— sobre un panel de 15 países (2015–2024, 150 observaciones país-año) que combina indicadores de extracción energética, deforestación y patentes de IA (clase WIPO G06N), enriquecido con variables político-institucionales. Los datos son sintéticos (`numpy`, semilla=42), calibrados con tendencias realistas por país con fines académicos. Los resultados convergen en un hallazgo central: la IA per cápita se asocia con menor intensidad de carbono (r=−0.37; coeficiente de regresión −0.297 Mt/EJ) y menor probabilidad de "impacto alto" (Random Forest, Accuracy=0.844, F1=0.837), pero **solo cuando coexiste con regulación ambiental fuerte** (46.2% de la importancia en clasificación proviene de variables institucionales, frente a solo 4.6% en la magnitud de la intensidad de CO₂, donde domina `poblacion_M` con 55.7%). El clustering K-Means (K=3, Silhouette=0.358) confirma que ningún país combina alta adopción de IA con baja regulación y bajo impacto. Concluimos que la IA mejora la eficiencia relativa de la extracción pero no compensa, por sí sola, el efecto de escala en economías extractivas masivas.

---

## 1. Introducción

La adopción acelerada de inteligencia artificial en sectores extractivos —minería, energía, silvicultura, agricultura de precisión— plantea una pregunta abierta en la literatura de sostenibilidad: ¿la IA opera como un factor de eficiencia ambiental o como un acelerador de la escala de explotación? Organismos como la OECD (2024) documentan una expansión sostenida de patentes de IA aplicadas a procesos industriales, mientras que el IPCC (2022) advierte que las ganancias de eficiencia tecnológica rara vez se traducen, por sí solas, en una reducción absoluta de emisiones cuando el volumen de actividad económica continúa creciendo (efecto rebote o "paradoja de Jevons").

**Problema.** No existe consenso sobre si el efecto neto de la IA en sectores extractivos es positivo o negativo para el ambiente, y menos aún sobre qué condiciones institucionales median ese efecto.

**Contribución.** Este trabajo aporta una respuesta multi-método: en lugar de aplicar una sola técnica, integramos seis algoritmos de minería de datos —de complejidad creciente— sobre el mismo panel de 15 países × 10 años, permitiendo triangular el hallazgo desde ángulos estadísticamente independientes (asociación, regresión, clasificación probabilística, ensambles de árboles y aprendizaje no supervisado). Esta convergencia de evidencia es, en sí misma, la principal fortaleza metodológica del estudio frente a un análisis de una sola técnica.

**Pregunta de investigación:** ¿La adopción de IA en sectores extractivos reduce o intensifica el impacto ambiental, y qué papel juega el contexto político-institucional en esa relación?

**Hipótesis de trabajo:** los países con mayor inversión en IA aplicada a sectores extractivos muestran una reducción relativa en la intensidad de extracción por unidad de producción, pero el volumen total extraído no necesariamente disminuye — es decir, la IA hace la extracción más limpia por unidad, pero también más escalable en su totalidad.

---

## 2. Datos

### 2.1 Procedencia y período

El estudio simula tres fuentes reales inspiradas en repositorios públicos —**IEA Data & Statistics** (IEA, 2023) para extracción energética y emisiones industriales de CO₂, **Global Forest Watch** (Global Forest Watch, 2024) para pérdida de cobertura forestal, y **WIPO Patentscope**, clase CPC G06N (WIPO, 2024), para patentes de IA— sobre el período **2015–2024** y **15 países** con alta actividad extractiva (USA, CHN, RUS, AUS, IND, CAN, BRA, IDN, DEU, GBR, NOR, ZAF, NGA, MEX, COD). El panel resultante tiene **150 observaciones país-año**.

> **Nota de honestidad científica.** Los datos son **sintéticos**, generados con `numpy` (semilla=42) mediante tendencias país-específicas calibradas para emular órdenes de magnitud y direcciones plausibles (p. ej., China +80 Mt CO₂/año, Alemania −18 Mt CO₂/año), con ruido gaussiano superpuesto. No se realizó descarga de datos reales. Esta decisión responde a una limitación de acceso y tiempo del curso, no a una elección metodológica preferente, y se declara explícitamente en la Sección 5 (Ética y reproducibilidad) para que ninguna cifra de este paper se interprete como medición empírica real.

### 2.2 Diccionario de variables

| Variable | Descripción | Unidad | Fuente |
|---|---|---|---|
| `co2_industrial_Mt` | Emisiones de CO₂ del sector industrial | Megatoneladas | IEA |
| `extraccion_EJ` | Extracción primaria de energía | Exajoules | IEA |
| `perdida_forestal_Mha` | Pérdida anual de cobertura arbórea | Millones de hectáreas | GFW |
| `patentes_ia` | Patentes de IA registradas (clase G06N) | Conteo anual | WIPO |
| `poblacion_M` | Población | Millones de habitantes | Metadato |
| `region` | Región geográfica | Categórica (7 niveles) | Metadato |
| `orientacion_politica` | Orientación del gobierno | Categórica (7 niveles) | Simulada |
| `regulacion_ambiental` | Fortaleza regulatoria ambiental | Escala 0–10 | Simulada |
| `apoyo_gob_ia` | Apoyo gubernamental a la IA | Escala 0–10 | Simulada |
| `indice_regulacion_ia` | Marco regulatorio de IA | Escala 0–10 | Simulada |
| `var_deforestacion_pct` | Variación % anual de pérdida forestal | Derivada | — |
| `intensidad_co2` | CO₂ industrial / extracción EJ | Mt/EJ, derivada | — |
| `patentes_pc` | Patentes de IA / población | Per cápita, derivada | — |
| `impacto_ambiental` | Score compuesto (CO₂ + deforestación normalizados) | 0–1, derivada | — |

### 2.3 Limpieza y tratamiento de nulos/outliers

El único campo con valores faltantes tras la integración fue `var_deforestacion_pct` (15 de 150 filas, 10%): el primer año de cada país no tiene año anterior para calcular variación porcentual, y en dos casos la base fue 0, generando `inf`. Ambos casos se imputaron con 0 y se aplicó `clip(-100, 100)` — límite físico inferior (pérdida forestal no puede caer más de 100%) y de ruido numérico superior. No se identificaron outliers a eliminar: los valores extremos de `co2_industrial_Mt` y `patentes_ia` (China, EE.UU.) son observaciones legítimas de escala, no errores de medición, y se conservaron íntegramente porque son centrales para la pregunta de investigación (la "paradoja de escala").

### 2.4 Justificación de variables y feature engineering

Se excluyeron variables redundantes o generadoras de fuga de información en cada modelo (detallado en la Sección 3). Las cuatro variables derivadas (`var_deforestacion_pct`, `intensidad_co2`, `patentes_pc`, `impacto_ambiental`) se diseñaron para separar **magnitud absoluta** de **magnitud normalizada** — distinción que resultó ser el eje explicativo central de todo el estudio (Sección 4.5).

---

## 3. Metodología

Se siguió el marco **CRISP-DM** (Chapman et al., 2000): (1) comprensión del negocio — la pregunta de investigación y su relevancia de política pública; (2) comprensión de los datos — EDA univariado/bivariado (Taller 2); (3) preparación de datos — integración por clave compuesta `(iso3, año)`, limpieza, binarización para reglas de asociación; (4) modelado — seis técnicas aplicadas secuencialmente, cada una construida sobre los hallazgos de la anterior; (5) evaluación — métricas específicas por tarea con partición holdout; (6) despliegue — síntesis de insights en este paper y su versión de divulgación (Sección 6 del proyecto).

### 3.1 Reglas de Asociación (Apriori)

**Por qué se eligió:** para detectar co-ocurrencias no dirigidas entre nivel de IA, extracción, deforestación, región y periodo, sin asumir una variable objetivo — apropiado como primer paso exploratorio tras el EDA.
**Preparación:** 9 variables continuas discretizadas en terciles (`pd.qcut`), `var_deforestacion_pct` con cortes manuales en ±5%, año en periodo binario (2015–19 / 2020–24) → 30 ítems binarios.
**Hiperparámetros:** `min_support=0.08`, `min_confidence=0.50`, filtro post-hoc `lift > 1.2` y `len(antecedentes) ≤ 2`.
**Validación:** verificación de que ninguna categoría tuviera frecuencia <10% o >95% (evita reglas triviales).

### 3.2 Regresión Lineal Múltiple

**Por qué se eligió:** para cuantificar, en unidades interpretables, la magnitud del efecto de la IA per cápita sobre dos variables continuas de impacto ambiental, controlando por región y tendencia temporal.
**Modelos:** A (target `intensidad_co2`) y B (target `perdida_forestal_Mha`), cada uno con predictores `patentes_pc` + dummies de región (`drop_first=True`, referencia=África) + `año` (+ `extraccion_EJ` solo en A).
**Baseline comparativa:** ninguno de los predictores usados en aislamiento explica más del 45% de la varianza (correlación simple máxima r²≈0.20); el modelo multivariado mejora sustancialmente sobre cualquier predictor individual.
**Validación:** partición holdout, `random_state=42`; se reportan R² train/test, MAE y RMSE.

### 3.3 Modelos Bayesianos (GaussianNB, MultinomialNB)

**Por qué se eligió:** para incorporar, además de variables numéricas, una fuente de texto libre (descripciones de política gubernamental) vía TF-IDF, y clasificar probabilísticamente si un país-año tendrá alta intensidad de CO₂ o alta adopción de IA.
**Modelos:** A (GaussianNB, numéricas) para `alta_intensidad_co2`; B (MultinomialNB, TF-IDF + numéricas) para `adopcion_ia_alta`. Ambos targets binarizados por percentil 50 (75/75 split balanceado).
**Validación:** holdout; métrica principal accuracy (dado el balance de clases).

### 3.4 Árboles de Decisión y Random Forest

**Por qué se eligió:** para capturar relaciones no lineales e interacciones que la regresión lineal no modela, y para obtener **Feature Importance** — el análisis más informativo del estudio para responder la pregunta de investigación.
**Hiperparámetros:** DecisionTree `max_depth=5`; RandomForest `n_estimators=100, max_depth=6`. Partición 70/30, `random_state=42`.
**Prevención de fuga de datos:** en clasificación (`impacto_alto` = `impacto_ambiental` > mediana) se excluyen `co2_industrial_Mt`, `perdida_forestal_Mha`, `intensidad_co2` e `impacto_ambiental` (componentes directos del target); en regresión (`intensidad_co2`) se excluye `co2_industrial_Mt` (numerador directo).
**Baseline comparativa:** ambos modelos de árboles se comparan contra la Regresión Lineal Múltiple de la Sección 3.2 (R²≈0.68), y el Random Forest se compara contra un Árbol de Decisión individual.

### 3.5 Clustering K-Means

**Por qué se eligió:** para descubrir, sin variable objetivo, si existen "perfiles de desarrollo extractivo" latentes que combinen las tres dimensiones del estudio (extracción, IA, institucionalidad).
**Preparación:** 7 variables numéricas estandarizadas (`StandardScaler`): `extraccion_EJ`, `intensidad_co2`, `var_deforestacion_pct`, `impacto_ambiental`, `patentes_pc`, `regulacion_ambiental`, `apoyo_gob_ia`.
**Selección de K:** técnica del codo (K=2..10) más Silhouette Score; se evaluaron K=3 y K=4.
**Validación:** Silhouette Score promedio; inspección de centroides revertidos a escala original.

---

## 4. Resultados

### 4.1 Análisis exploratorio (Taller 2)

La distribución de patentes de IA es fuertemente asimétrica a la derecha (asimetría=+3.08; media=2 049 ≫ mediana=282), concentrada en Estados Unidos y China (Figura 1). A escala global, patentes de IA y emisiones de CO₂ industrial crecen en paralelo durante 2015–2024 sin evidencia de desacoplamiento (Figura 2): mientras las patentes crecen de forma casi exponencial (+207% acumulado), las emisiones industriales agregadas también aumentan, aunque a un ritmo más moderado.

![Figura 1. Distribución de patentes de IA por país-año: histograma y boxplot muestran asimetría positiva pronunciada.](figuras/figura1_distribucion_patentes_ia.png){width=85%}

*Figura 1. Distribución de patentes de IA (G06N) por país-año, 2015–2024 (n=150). La media casi séptuple la mediana, confirmando concentración en pocos países.*

![Figura 2. Series de tiempo globales: patentes de IA vs. CO2 industrial.](figuras/figura2_series_tiempo_ia_vs_co2.png){width=85%}

*Figura 2. Evolución agregada 2015–2024: patentes de IA (eje izquierdo, azul) y emisiones de CO₂ industrial (eje derecho, rojo). Ambas series crecen sin desacoplarse a escala global.*

Sin embargo, al normalizar por población (`patentes_pc`), emerge una correlación negativa con la intensidad de carbono (r=−0.37) y con la pérdida forestal (r=−0.43): la relación cambia de signo según la escala de análisis — la primera evidencia de lo que denominamos **paradoja de escala** a lo largo de este estudio. La Figura 3 ilustra esta relación a nivel de país para el año 2024: con la notable excepción de China (alta IA absoluta, pero baja per cápita e impacto elevado por su volumen extractivo), los países con mayor `patentes_pc` (Noruega, Alemania, Reino Unido, EE.UU.) muestran los menores índices de impacto ambiental compuesto.

![Figura 3. Adopción de IA per cápita vs. impacto ambiental por país en 2024.](figuras/figura3_scatter_ia_impacto.png){width=85%}

*Figura 3. Relación entre patentes de IA per cápita e índice de impacto ambiental compuesto por país, 2024. Los países africanos y asiáticos con baja adopción de IA concentran los mayores índices de impacto; los europeos y Norteamérica, con mayor IA per cápita, los menores.*

### 4.2 Reglas de Asociación

Sobre 30 ítems binarios se identificaron **629 itemsets frecuentes** (min_support=0.08) y **1 969 reglas** con confianza ≥ 0.50, reducidas a **1 185 reglas** tras los filtros de lift>1.2 y antecedentes≤2 (lift promedio=3.11, máximo=9.29). Tres reglas sintetizan el hallazgo central:

1. `{defor_alta, reg_África} → {ia_baja, iapc_baja}`: **soporte=0.107, confianza=1.000, lift=4.17**. Los países que cumplen esta intersección (Brasil, RD Congo, Indonesia, Nigeria) combinan alta deforestación absoluta con baja adopción de IA per cápita.
2. `{ia_alta, extr_alta} → {co2_alto, intens_alta}`: **soporte=0.113, confianza=0.739, lift=4.11**. Confirma la paradoja de escala: China, Alemania, India y EE.UU. —los mayores generadores absolutos de patentes— son también los de mayor CO₂ e intensidad.
3. `{extr_baja, iapc_alta} → {intens_baja, defor_baja}`: **soporte=0.080, confianza=0.522, lift=6.52**. La intensidad de CO₂ media cae de 21.14 (IA per cápita media) a 13.47 Mt/EJ (IA per cápita alta).

### 4.3 Regresión Lineal Múltiple

| Modelo | Target | R² train | R² test | MAE | RMSE | Coef. `patentes_pc` |
|---|---|---|---|---|---|---|
| A | `intensidad_co2` | 0.759 | 0.681 | 3.51 Mt/EJ | 5.01 Mt/EJ | **−0.297** |
| B | `perdida_forestal_Mha` | 0.667 | 0.751 | 0.19 Mha | 0.27 Mha | −0.0015 |

*Tabla 1. Métricas de los dos modelos de Regresión Lineal Múltiple.*

En ambos modelos, las dummies de región tienen mayor magnitud de coeficiente que `patentes_pc`, indicando que la geografía explica más varianza que la adopción de IA sola. Aun así, el coeficiente de `patentes_pc` en el Modelo A es negativo y significativo: cada unidad adicional de patentes per cápita reduce la intensidad en 0.297 Mt/EJ — pero el coeficiente de `extraccion_EJ` es positivo (+0.166), confirmando que el volumen extractivo sigue empujando la intensidad al alza incluso controlando por IA.

### 4.4 Modelos Bayesianos

| Modelo | Target | Accuracy (con TF-IDF) |
|---|---|---|
| A — GaussianNB | `alta_intensidad_co2` | **0.733** |
| B — MultinomialNB | `adopcion_ia_alta` | **0.778** |

*Tabla 2. Accuracy de los clasificadores bayesianos, integrando variables numéricas y texto de política gubernamental.*

Los términos TF-IDF más informativos ("desregulación", "innovación", "fomento") confirman que el **lenguaje de la política pública** contiene señal predictiva no capturada por las variables numéricas por sí solas.

### 4.5 Árboles de Decisión y Random Forest

| Tarea | Modelo | Métrica principal | Valor |
|---|---|---|---|
| Clasificación (`impacto_alto`) | Árbol de Decisión | Accuracy / F1 | 0.733 / 0.700 |
| Clasificación (`impacto_alto`) | **Random Forest** | Accuracy / F1 | **0.844 / 0.837** |
| Regresión (`intensidad_co2`) | **Árbol de Decisión** | R² / RMSE | **0.908 / 2.76** |
| Regresión (`intensidad_co2`) | Random Forest | R² / RMSE | 0.879 / 3.16 |

*Tabla 3. Comparación de modelos de árboles. En clasificación el ensamble supera al árbol simple; en regresión ocurre lo inverso porque `poblacion_M` genera particiones nítidas que un solo árbol replica mejor que un promedio de 100 árboles.*

El resultado más relevante para la pregunta de investigación es la **asimetría en Feature Importance** (Figura 3): en el modelo de clasificación, las variables político-institucionales (`regulacion_ambiental`, `apoyo_gob_ia`, `indice_regulacion_ia`, dummies de orientación política) suman **46.2%** de la importancia total —lideradas por `regulacion_ambiental` con 21.0%—, mientras que en el modelo de regresión apenas alcanzan **4.6%**, dominado por `poblacion_M` (55.7%), `perdida_forestal_Mha` (20.0%) y `extraccion_EJ` (15.8%).

![Figura 4. Comparación de Feature Importance entre clasificación y regresión.](figuras/figura4_feature_importance.png){width=85%}

*Figura 4. Importancia de variables (Random Forest): en clasificación (izquierda) domina el contexto político-institucional (46.2%); en regresión (derecha) domina la escala poblacional/económica (91.5% entre las tres primeras variables).*

Un análisis complementario reemplazando el OneHot de `orientacion_politica` por *embeddings* de `sentence-transformers` (5 componentes PCA, 76.5% de varianza retenida) reprodujo la misma asimetría (40.5% vs. 4.5%), confirmando que el patrón no es un artefacto de la codificación sino una regularidad del dominio, aunque con un costo de −4.4 pp en Accuracy dado el tamaño reducido del dataset (n=150).

### 4.6 Clustering K-Means

La técnica del codo mostró el quiebre más marcado en K=3 (inercia: 756.3 en K=2 → 539.1 en K=3, luego aplanamiento). El Silhouette Score confirmó K=3 como la mejor configuración (**0.358** vs. 0.286 en K=4). Los tres clusters resultantes (Figura 4, Tabla 4) son interpretables directamente en términos de la hipótesis de investigación:

| Cluster | n | `patentes_pc` | `regulacion_ambiental` | `impacto_ambiental` | Perfil | Países dominantes |
|---|---|---|---|---|---|---|
| 0 | 81 | 0.90 | 3.32 | 0.213 | Extractor frágil / baja institucionalidad | BRA, IND, IDN, MEX, NGA, COD, RUS, ZAF |
| 1 | 59 | **28.76** | **7.24** | **0.088** | Avanzado tecnológico-institucional | USA, DEU, GBR, NOR, CAN, AUS |
| 2 | 10 | 9.18 | 2.90 | **0.487** | Extractor masivo de alto impacto | CHN (en solitario) |

*Tabla 4. Centroides K=3 en escala original. El cluster 1 combina máxima IA con mínimo impacto; el cluster 2 aísla a China por volumen extractivo extremo.*

![Figura 5. Segmentación K-Means con K=3.](figuras/figura5_clusters_kmeans.png){width=85%}

*Figura 5. Clusters K=3 en el espacio patentes de IA per cápita × impacto ambiental compuesto. Ningún país combina alta IA per cápita con alto impacto ambiental.*

Ningún cluster combina "alta IA + baja regulación + bajo impacto": la tecnología y la gobernanza ambiental aparecen como complementarias, no sustitutas, corroborando desde una técnica no supervisada el hallazgo de la Sección 4.5.

---

## 5. Discusión

### 5.1 Síntesis de hallazgos

Las seis técnicas —metodológicamente independientes entre sí— convergen en la misma respuesta a la pregunta de investigación: **la IA reduce el impacto ambiental de la extracción a escala relativa (per cápita, por unidad de energía), pero ese efecto está condicionado a un marco regulatorio ambiental fuerte, y no compensa el efecto de escala en las economías extractivas más grandes.** El Apriori detectó la asociación cualitativa; la regresión la cuantificó en unidades (−0.297 Mt/EJ); los bayesianos mostraron que el *lenguaje* de la política predice el resultado; los árboles revelaron que la regulación explica el 46% del *umbral* de impacto pero solo el 5% de su *magnitud*; y el clustering confirmó que ningún país combina alta IA con baja regulación y bajo impacto.

### 5.2 Insights, límites y sesgos

**Insight de política pública más importante:** la regulación ambiental actúa como *interruptor* (determina si un país cruza el umbral de "impacto alto"), mientras que la escala poblacional/económica determina la *magnitud* del impacto una vez cruzado ese umbral. Esto implica que fortalecer la regulación es más costo-efectivo que intentar reducir la escala productiva a corto plazo.

**Límites de validez:**
- **Datos simulados:** todas las magnitudes (R², coeficientes, importancias) reflejan la estructura de la simulación (`seed=42`), no mediciones reales. Un análisis con datos auténticos de IEA/GFW/WIPO podría alterar magnitudes específicas, aunque la dirección de las relaciones tiene respaldo conceptual en la literatura citada.
- **N pequeño (150 país-año, 15 países):** limita la robustez estadística de comparaciones (p. ej., la pérdida de Accuracy de los *embeddings* frente a OneHot en la Sección 4.5 se atribuye parcialmente a este tamaño muestral).
- **Ausencia de causalidad:** todas las técnicas usadas son correlacionales/predictivas, no causales. No se puede afirmar que la regulación *cause* menor impacto; solo que ambas covarían consistentemente en los datos.
- **Sesgo de diseño:** las variables político-institucionales fueron generadas con una regla explícita que ajusta `regulacion_ambiental` según `orientacion_politica` (Taller 5/6), lo que mecánicamente induce parte de la asociación hallada en la Sección 4.5. Este es un límite reconocido de la simulación, no un hallazgo empírico independiente.
- **Alcance geográfico:** 15 países no son representativos de las ~190 economías del mundo; los hallazgos no deben extrapolarse fuera de la muestra sin validación adicional.

### 5.3 Amenazas a la validez

La validez interna del estudio es alta dentro de los datos simulados (todas las particiones usan `random_state=42` y son reproducibles). La validez externa es limitada por el carácter sintético de los datos: se recomienda replicar este pipeline con descargas reales de IEA, Global Forest Watch y WIPO Patentscope antes de derivar recomendaciones de política pública operativas.

---

## 6. Conclusiones y trabajo futuro

Este estudio integró seis técnicas de minería de datos sobre un panel de 15 países (2015–2024) para responder si la IA en sectores extractivos reduce o intensifica el impacto ambiental. La respuesta convergente es matizada: **la IA sí mejora la eficiencia ambiental relativa, pero su efecto depende del marco regulatorio, y no elimina la "trampa de escala" de las economías extractivas más grandes.** Random Forest alcanzó Accuracy=0.844 en clasificación de impacto alto y R²=0.879–0.908 en regresión de intensidad de CO₂; el clustering (Silhouette=0.358) identificó tres perfiles de desarrollo extractivo consistentes con esta narrativa.

**Trabajo futuro:** (1) reemplazar los datos simulados por descargas reales de IEA, Global Forest Watch y WIPO Patentscope para validar externamente las magnitudes; (2) aplicar SHAP values para cuantificar la dirección (no solo la magnitud) del efecto de cada variable; (3) analizar trayectorias de transición de cluster por país entre 2015 y 2024 para identificar economías en proceso de migrar hacia el perfil "tecnológico-regulado"; (4) extender la muestra a más países para robustecer las comparaciones OneHot vs. embeddings.

---

## Agradecimientos

Los autores agradecen al equipo docente de Minería de Datos (BIY7121) por la guía metodológica brindada a lo largo del semestre.

---

## Ética y reproducibilidad

- **Naturaleza de los datos:** sintéticos, generados con `numpy.random.seed(42)`. No se usó información personal ni datos reales de terceros; no aplican consideraciones de privacidad.
- **Sesgos declarados:** (a) las variables político-institucionales se generaron con una regla que liga `regulacion_ambiental` a `orientacion_politica`, lo que induce mecánicamente parte de la asociación reportada en la Sección 4.5; (b) los coeficientes de tendencia por país (p. ej., crecimiento de patentes) fueron fijados manualmente con base en supuestos de los autores, no en series históricas reales.
- **Supuestos del modelado:** independencia entre observaciones de un mismo país a través de los años (violado en la práctica por autocorrelación temporal, no modelada explícitamente); ausencia de variables omitidas relevantes (p. ej., PIB per cápita, acuerdos climáticos internacionales).
- **Hiperparámetros y partición (resumen):** Apriori (`min_support=0.08`, `min_confidence=0.50`, `lift>1.2`, `antecedentes≤2`); Regresión y Bayesianos (holdout, `random_state=42`); Árboles (`max_depth=5`) y Random Forest (`n_estimators=100`, `max_depth=6`), partición 70/30, `random_state=42`; K-Means (`K=3`, `StandardScaler`, `n_init=10`, `random_state=42`).
- **Trazabilidad:** el código fuente completo (scripts de generación de notebooks y notebooks entregables) se organiza por taller en el repositorio del curso; disponible para el equipo docente bajo solicitud.

---

## Referencias

Chapman, P., Clinton, J., Kerber, R., Khabaza, T., Reinartz, T., Shearer, C., & Wirth, R. (2000). *CRISP-DM 1.0: Step-by-step data mining guide*. SPSS Inc.

Global Forest Watch. (2024). *Forest cover loss data*. World Resources Institute. https://www.globalforestwatch.org/

Han, J., Kamber, M., & Pei, J. (2012). *Data mining: Concepts and techniques* (3.ª ed.). Morgan Kaufmann.

International Energy Agency. (2023). *World energy statistics and balances*. IEA. https://www.iea.org/data-and-statistics

Intergovernmental Panel on Climate Change. (2022). *Climate change 2022: Mitigation of climate change. Contribution of Working Group III to the Sixth Assessment Report*. Cambridge University Press.

Organisation for Economic Co-operation and Development. (2024). *OECD AI policy observatory*. OECD Publishing. https://oecd.ai/

Rousseeuw, P. J. (1987). Silhouettes: A graphical aid to the interpretation and validation of cluster analysis. *Journal of Computational and Applied Mathematics*, *20*, 53–65. https://doi.org/10.1016/0377-0427(87)90125-7

World Intellectual Property Organization. (2024). *Patentscope: Full-text patent database*. WIPO. https://patentscope.wipo.int/
