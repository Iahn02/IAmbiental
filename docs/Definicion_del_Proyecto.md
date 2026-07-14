# Desarrollo Taller 1.1: Minería de Datos

**Equipo:** [Nombres de los integrantes]
**Fecha:** 9 de Abril de 2026

---

## 🚀 Proyecto: IA y Explotación de Recursos Naturales
**¿La IA aumenta o reduce el impacto ambiental de la extracción de recursos?**

### 1. Fase 1: Inspiración (Estado del Arte)
*Investigación sobre proyectos analíticos exitosos y fuentes de datos que sirven como inspiración para nuestra propuesta.*

| Fuente / Dataset | Enlace | Resumen y Problema que Resuelve |
| :--- | :--- | :--- |
| **IEA Data & Statistics** | [iea.org/data-and-statistics](https://www.iea.org/data-and-statistics) | Entrega consumo energético por sector industrial, emisiones de CO₂ y eficiencia energética por país. Permite medir y cruzar el impacto energético por sector. |
| **Global Forest Watch** | [globalforestwatch.org](https://www.globalforestwatch.org/) | Contiene pérdida de cobertura forestal, alertas de deforestación y extracción de madera por país desde 2001 hasta 2024. Rastrea métricas directas de impacto ambiental global. |
| **WIPO Patentes de IA** | [patentscope.wipo.int](https://patentscope.wipo.int) | Textos completos de patentes con código CPC G06N (Machine Learning / IA). Se usa para detectar qué sectores extractivos (minería, energía, agua) concentran la innovación en IA según el país. |

---

### 2. Fase 2: Creatividad y Valor de Negocio
*Definición del propósito, el impacto y los hallazgos esperados de nuestro proyecto.*

* **Descripción General y Objetivos:** Analizar cómo la adopción de inteligencia artificial en sectores extractivos e industriales impacta la forma en que los países explotan sus recursos naturales (detectar patrones globales). Período de análisis: 2015–2024.
* **Variables de Análisis:**
  * **Variable Dependiente:** Índice de extracción de recursos (incluye petróleo, minería, agua y madera).
  * **Variable Independiente:** Nivel de inversión y adopción de IA por sector industrial (medido a través de patentes, gasto en I+D y adopción empresarial).
* **Temas Clave:** Smart mining, precision agriculture, eficiencia energética, deforestación y huella hídrica.
* **Insights Esperados (Hipótesis de Trabajo):**
    Los países con mayor inversión en IA aplicada a sectores extractivos muestran una reducción relativa en la intensidad de extracción por unidad de producción, pero un aumento en el volumen total extraído debido a una mayor eficiencia operativa. *En síntesis: la IA hace la extracción más limpia por unidad, pero también más escalable en su totalidad.*

---

### 3. Fase 3: Prototipado y Diversidad de Fuentes
*Arquitectura de los datos y diseño inicial de nuestra tabla maestra.*

**Fuentes de Datos:**
1. **[Estructurada]** *Structured dataset 1 — IEA Data & Statistics.* Descarga directa en CSV sin registro (filtrando por país, indicador y rango de años).
2. **[Estructurada]** *Structured dataset 2 — Global Forest Watch.* Descarga en CSV o GeoJSON (filtrando por país y tipo de cobertura).
3. **[No Estructurada - Obligatoria]** *Unstructured dataset — WIPO Patentes de IA.* Exportación en bulk XML pre-filtrando por país y año. El valor radica en las descripciones técnicas y reivindicaciones textuales de cada patente.

**Prototipo Visual de Base de Datos Resultante:**

| País | Año | Extracción_Madera (GFW) | Emisiones_Industria (IEA) | Inversión_IA_Patentes | Tópico_Dominante | **Clasificación del Impacto** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| P-01 | 2023 | +15% Volumen | -5% CO2 / Ton | Alta | *Smart Mining* | **Acelerador de Explotación** |
| P-02 | 2021 | -2% Deforestación | -12% Agua / Ton | Baja | *Precision Agriculture* | **Eficiencia Ambiental** |

---

### 4. Fase 4: Metodología, Productos y Resultados

**Técnica Metodológica:**
1. **Estrategia de Análisis:**
   * Utilizar **análisis de series de tiempo combinado con regresión lineal**. Esto medirá si el aumento de IA en un sector específico se correlaciona con mayor o menor extracción a lo largo del tiempo.
   * Si es enfocado en área académica, la opción más robusta es armar un **panel de datos longitudinal** (países × años) para controlar efectos fijos por país.
2. **Procesamiento de Dataset No Estructurado:**
   * Análisis de texto para las patentes (bulk XML de WIPO): Aplicación de **TF-IDF** o **modelado de tópicos con LDA** para detectar clústeres temáticos y conectar el origen tecnológico al impacto ambiental de los países.
3. **Resultado Final Esperado:**
   * **Clasificación comparativa:** Agrupar países validando si la IA es un "factor de eficiencia ambiental" o un "acelerador de la explotación".
   * Visualizaciones en **series de tiempo**.
   * Creación de **Mapas Coropléticos**.
   * Desarrollo de un **heatmap de correlación** entre la adopción de IA versus la variación final de extracción de recursos.

---

### 🛠️ Espacio de Trabajo en Clase
*(Utilicen este apartado para ir anotando desarrollos rápidos y cálculos extra durante el taller).*
