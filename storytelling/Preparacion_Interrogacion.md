# Preparación de Interrogación (6 minutos, día del examen)

> El enunciado especifica que la interrogación cubrirá: **CRISP-DM, métricas, overfitting/underfitting, validación, decisiones de visualización y narrativa.** Respuestas ensayadas por tema, con referencias exactas a lo hecho en el proyecto.

---

## 1. CRISP-DM

**P: ¿Cómo aplicaron CRISP-DM en este proyecto?**
- **Comprensión del negocio:** la pregunta "¿la IA reduce o intensifica el impacto ambiental?", motivada por el debate IEA/OECD sobre eficiencia tecnológica vs. efecto rebote.
- **Comprensión de los datos:** Taller 2 — EDA univariado/bivariado, identificación de asimetrías y correlaciones.
- **Preparación de datos:** integración por clave `(iso3, año)`, imputación de `var_deforestacion_pct`, binarización para Apriori, One-Hot para variables categóricas.
- **Modelado:** 6 técnicas aplicadas secuencialmente (Talleres 3–7), cada una construida sobre los hallazgos de la anterior.
- **Evaluación:** métricas específicas por tarea (ver sección 2) con partición holdout consistente (`random_state=42`).
- **Despliegue:** este paper + el post de LinkedIn + la presentación oral.

**P: ¿Por qué no aplicaron las fases en un solo ciclo?**
- CRISP-DM es iterativo. Volvimos a "comprensión de datos" cada vez que un taller reveló una nueva variable relevante (p. ej., las variables político-institucionales del Taller 5 obligaron a re-explorar correlaciones antes de modelar).

---

## 2. Métricas

**P: ¿Por qué eligieron cada métrica?**

| Tarea | Métrica | Por qué es adecuada |
|---|---|---|
| Reglas de asociación | Support, Confidence, Lift | Estándar del algoritmo; el lift controla que la asociación no sea solo azar estadístico (lift=1) |
| Regresión | R², MAE, RMSE | R² mide varianza explicada (interpretable 0–1); MAE y RMSE dan el error en unidades originales (Mt/EJ, Mha) — MAE es robusto a outliers, RMSE penaliza errores grandes |
| Clasificación binaria (Bayes) | Accuracy | Las clases están balanceadas (75/75), por lo que accuracy no es engañosa; no se necesitó F1 |
| Clasificación (Árboles/RF) | Accuracy + F1-score | F1 se añadió porque, aunque el split es balanceado, nos interesa el equilibrio entre precisión y recall dado el costo asimétrico de los falsos negativos (no alertar de impacto alto real) |
| Clustering | Inercia + Silhouette Score | Inercia para la técnica del codo (cuánto se compacta cada cluster); Silhouette para comparar calidad entre distintos K de forma normalizada (−1 a 1) |

**P: ¿Por qué no reportaron intervalos de confianza o varianza?**
- Limitación reconocida en el paper (Sección 5.2): con n=150 y datos simulados, priorizamos la comparación de point-estimates entre técnicas. Un trabajo futuro con validación cruzada k-fold permitiría reportar desviación estándar de las métricas entre folds.

---

## 3. Overfitting / Underfitting

**P: ¿Cómo controlaron el sobreajuste?**
- **Árboles:** `max_depth=5` limita la profundidad para evitar que el árbol memorice el ruido de las 150 observaciones.
- **Random Forest:** `n_estimators=100` + `max_depth=6` — el promedio de 100 árboles reduce varianza sin aumentar sesgo (ver Breiman, 2001, sobre el mecanismo de bagging).
- **Partición 70/30 con `random_state=42`:** todas las métricas se reportan sobre el conjunto de test, nunca sobre entrenamiento.
- **Evidencia de que funcionó:** en clasificación, RF (Acc=0.844) superó al árbol individual (Acc=0.733) — señal de que el ensamble generaliza mejor.

**P: ¿Encontraron algún caso de underfitting?**
- Sí — es uno de los hallazgos más interesantes del Taller 6: en la tarea de **regresión**, el árbol individual (R²=0.908) superó al Random Forest (R²=0.879). Esto no es un error, es una interacción real: `poblacion_M` domina el target con particiones muy nítidas (países grandes vs. pequeños), y el promediado de 100 árboles con subconjuntos aleatorios de features **suaviza en exceso** esas fronteras nítidas — el RF pierde precisión por sobre-regularización en este caso específico, no por sobreajuste.

**P: ¿Y en la regresión lineal del Taller 4?**
- Ahí el "underfitting" es estructural: R²≈0.68 frente a R²>0.87 de los árboles confirma que la relación entre IA, región e intensidad de CO₂ **no es lineal** — la regresión lineal es un modelo demasiado simple para el patrón real, motivo por el cual pasamos a modelos de árboles en el Taller 6.

---

## 4. Validación

**P: ¿Qué esquema de validación usaron y por qué?**
- **Holdout simple (70/30)** en todos los modelos supervisados, con `random_state=42` fijo para reproducibilidad total entre ejecuciones.
- **Por qué no k-fold cross-validation:** con 150 observaciones y 15 países (10 años cada uno), un k-fold aleatorio simple rompería la estructura de panel (mezclaría años del mismo país entre train y test, inflando artificialmente el rendimiento por fuga de información temporal dentro-país). Un CV correctamente diseñado requeriría *group k-fold* por país o validación temporal (train en 2015–2019, test en 2020–2024) — señalado como trabajo futuro.
- **Clustering:** no aplica partición train/test (es no supervisado); se validó con Silhouette Score comparando K=3 vs. K=4.

**P: ¿Cómo verificaron que no hubiera fuga de datos (data leakage)?**
- En clasificación (`impacto_alto`), excluimos explícitamente `co2_industrial_Mt`, `perdida_forestal_Mha` e `intensidad_co2` — son componentes directos del target `impacto_ambiental`.
- En regresión (`intensidad_co2`), excluimos `co2_industrial_Mt` porque es el numerador exacto de la fórmula del target.
- En regresión lineal (Taller 4), excluimos `co2_norm`/`forest_norm` por ser transformaciones lineales de variables ya incluidas (colinealidad perfecta).

---

## 5. Decisiones de visualización y narrativa

**P: ¿Por qué eligieron estas figuras y no otras?**
- **Figura 1 (histograma+boxplot):** elegida para mostrar asimetría — un solo número (skewness=+3.08) es abstracto; la figura lo hace visualmente obvio.
- **Figura 2 (series de tiempo dual-eje):** necesaria para mostrar que **no hay desacoplamiento temporal** — un scatter estático no puede mostrar evolución en el tiempo.
- **Figura 3 (scatter país-año 2024):** la figura más "traducible" a audiencia no técnica — cada punto es un país reconocible, ideal para el post de LinkedIn.
- **Figura 4 (feature importance side-by-side):** el corazón del paper — comparar dos barras horizontales lado a lado hace visualmente evidente la asimetría 46% vs 4.6% que ningún texto explica tan rápido.
- **Figura 5 (clusters):** elegida sobre un gráfico de barras de centroides porque el scatter permite ver simultáneamente la separación espacial y detectar visualmente que "ningún punto cae en la esquina superior derecha" (alta IA + alto impacto).

**P: ¿Por qué la paleta de colores azul/rojo?**
- Convención adoptada desde el primer entregable del curso (EV1): azul (`#4878CF`) para valores positivos/deseables, rojo (`#D65F5F`) para negativos/indeseables — consistencia visual a través de todo el semestre para que un lector que vea cualquier gráfica del proyecto entienda la codificación sin leer la leyenda.

**P: ¿Por qué estructuraron la narrativa en el orden Apriori → Regresión → Bayes → Árboles → K-Means?**
- Es un orden de **complejidad creciente y de especificidad creciente**: Apriori da asociaciones cualitativas; regresión las cuantifica; Bayes añade texto; árboles dan importancia relativa (el hallazgo más rico); K-Means confirma todo desde un ángulo no supervisado independiente. Cada técnica responde una pregunta que la anterior dejó abierta — no es una lista arbitraria de algoritmos del curso.

---

## 6. Preguntas trampa / honestidad de datos (anticipadas)

**P: Los datos son simulados — ¿esto invalida sus conclusiones?**
- No las invalida, las **acota**. Las relaciones y direcciones (IA↔eficiencia, regulación↔impacto) tienen respaldo conceptual en literatura real (IPCC, OECD), pero las magnitudes exactas (R²=0.68, lift=4.17, etc.) son propias de esta simulación y no deben citarse como medición empírica real. Esto se declara explícitamente en la Sección 5.2 y en Ética y Reproducibilidad del paper.

**P: Si tuvieran datos reales, ¿qué cambiarían primero?**
- Reemplazaríamos la generación sintética por descargas reales de IEA, Global Forest Watch y WIPO Patentscope (mencionado como trabajo futuro #1), y aplicaríamos validación temporal en lugar de holdout aleatorio simple, dado que con datos reales la autocorrelación temporal dentro de cada país sería una amenaza real a la validez (con datos simulados es una amenaza teórica, pero menos severa).
