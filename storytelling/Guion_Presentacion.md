# Guion de Presentación — Examen Final (6 minutos, cronómetro estricto)

**Arco narrativo:** problema → análisis/modelos → resultados → insight/impacto.
**Penalización:** −10 pts por exceder 6 minutos. Ensayar con cronómetro real al menos 2 veces antes del examen.

---

## Reparto de tiempo (10 slides, 6:00 min total)

| # | Slide | Tiempo | Acumulado |
|---|---|---|---|
| 1 | Portada + pregunta de investigación | 0:20 | 0:20 |
| 2 | Problema y contribución | 0:35 | 0:55 |
| 3 | Datos: fuentes, período, panel | 0:35 | 1:30 |
| 4 | Metodología: 6 técnicas, CRISP-DM | 0:35 | 2:05 |
| 5 | Resultado 1 — EDA + Apriori (paradoja de escala) | 0:40 | 2:45 |
| 6 | Resultado 2 — Regresión + Bayes (cuantificación) | 0:40 | 3:25 |
| 7 | Resultado 3 — Random Forest (hallazgo central: 46% vs 4.6%) | 0:50 | 4:15 |
| 8 | Resultado 4 — K-Means (perfiles de país) | 0:40 | 4:55 |
| 9 | Insight / impacto de política pública | 0:45 | 5:40 |
| 10 | Conclusión + trabajo futuro | 0:20 | 6:00 |

---

## Guion palabra por palabra (orientativo, adaptar al hablar natural)

### Slide 1 — Portada (0:20)
"Buenos días/tardes. Somos Daniel Elgueta, Humberto León, Iahn Vera y Sebastián La Rosa. Nuestro proyecto pregunta algo simple pero urgente: ¿la inteligencia artificial ayuda o empeora la explotación de recursos naturales?"

### Slide 2 — Problema y contribución (0:35)
"Los organismos internacionales no se ponen de acuerdo: para algunos la IA acelera la eficiencia industrial; para otros, cualquier ganancia de eficiencia termina compensada por más volumen de producción — el llamado efecto rebote. Nuestra contribución no es una técnica más: es cruzar **seis técnicas de minería de datos independientes** sobre el mismo caso para ver si todas apuntan a la misma respuesta."

### Slide 3 — Datos (0:35)
"Construimos un panel de 15 países con alta actividad extractiva, 10 años, 2015 a 2024 — 150 observaciones país-año. Integramos tres fuentes inspiradas en IEA, Global Forest Watch y patentes WIPO de IA, más variables político-institucionales que añadimos en talleres posteriores. Somos transparentes: los datos son simulados con semilla fija, calibrados para representar órdenes de magnitud reales, no descargas oficiales."

### Slide 4 — Metodología (0:35)
"Seguimos CRISP-DM de punta a punta. Empezamos con EDA, seguimos con reglas de asociación, regresión lineal, clasificadores bayesianos, árboles y Random Forest, y cerramos con clustering K-Means. Cada técnica se construyó sobre los hallazgos de la anterior — no son seis análisis sueltos, son una sola historia que se profundiza."

### Slide 5 — EDA + Apriori (0:40)
"El primer hallazgo es contraintuitivo: los países que más patentan IA en términos absolutos —China, Estados Unidos— también son los que más CO₂ emiten, con una correlación de +0.79. Pero cuando medimos IA por habitante, la relación se invierte a −0.37. Apriori confirmó esto con una regla de altísima confianza: alta extracción más alta IA absoluta predicen alto CO₂ con un lift de 4.1."

### Slide 6 — Regresión + Bayes (0:40)
"La regresión lineal puso un número exacto a esa mejora: cada unidad adicional de IA per cápita reduce la intensidad de carbono en 0.297 megatoneladas por exajulio. Los modelos bayesianos, incorporando incluso el texto de las políticas de gobierno, alcanzaron hasta 78% de accuracy prediciendo adopción de IA — confirmando que el discurso político también es señal, no solo ruido."

### Slide 7 — Random Forest: el hallazgo central (0:50)
"Aquí está el resultado más importante de todo el proyecto. Cuando el Random Forest predice si un país tendrá impacto ambiental alto, el 46% de esa predicción viene de variables político-institucionales — lidera la regulación ambiental con 21%. Pero cuando predice la magnitud exacta de la intensidad de carbono, esas mismas variables apenas explican el 5% — ahí manda el tamaño de la población, con 56%. Es decir: la regulación decide **si** un país cruza el umbral de impacto alto; el tamaño de su economía decide **cuánto**."

### Slide 8 — K-Means (0:40)
"El clustering, sin usar ninguna etiqueta, encontró tres perfiles: un grupo avanzado tecnológico-institucional con la IA más alta y el menor impacto; un grupo frágil de baja institucionalidad con alto impacto; y China sola, en su propio cluster, por su volumen extractivo extremo. Ningún país combina mucha IA con poca regulación y bajo impacto — esa combinación no existe en los datos."

### Slide 9 — Insight e impacto (0:45)
"Nuestra conclusión de política pública es esta: invertir en IA extractiva sin fortalecer la regulación ambiental produce beneficios limitados. El binomio IA más regulación es más potente que cualquiera de sus componentes por separado. Para un país como los que estudiamos, la prioridad no es solo tecnología — es construir la institucionalidad que la haga funcionar."

### Slide 10 — Conclusión (0:20)
"En resumen: la IA sí reduce el impacto ambiental relativo, pero no compensa sola el efecto de escala, y necesita regulación fuerte para traducirse en resultados. Gracias — quedamos atentos a sus preguntas."

---

## Checklist de ensayo

- [ ] Cronometrar cada slide individualmente al menos una vez.
- [ ] Ensayo completo con cronómetro visible (no confiar en "sentir" el tiempo).
- [ ] Practicar transición entre personas si la exposición se reparte entre los 4 integrantes (recomendado: 1-2 slides por persona para repartir tiempo de palabra equitativamente).
- [ ] Tener las figuras del paper (`figuras/`) listas para proyectar en las slides 5, 7 y 8.
- [ ] Preparar respuesta corta si preguntan por qué los datos son simulados (ver `Preparacion_Interrogacion.md`).
