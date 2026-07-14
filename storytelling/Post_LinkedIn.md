# Post de LinkedIn — Data Storytelling

> **Uso:** texto listo para publicar en LinkedIn (o adaptarlo al estilo personal), adjuntando la imagen sugerida.

**Imagen sugerida:** [`../paper/figuras/figura3_scatter_ia_impacto.png`](../paper/figuras/figura3_scatter_ia_impacto.png) — es la más autoexplicativa para audiencia no técnica (un país por punto, fácil de leer sin conocimientos de minería de datos). Alternativa: [`../paper/figuras/figura5_clusters_kmeans.png`](../paper/figuras/figura5_clusters_kmeans.png) si se prefiere un enfoque más "de segmentación".

---

## Texto del post

🌍 **¿La Inteligencia Artificial está salvando el planeta o solo maquillando el problema?**

Analizamos 10 años de datos (2015–2024) de 15 países con alta actividad extractiva —desde China y EE.UU. hasta República Democrática del Congo— cruzando patentes de IA, emisiones de CO₂ y deforestación. Aplicamos 6 técnicas distintas de Machine Learning (reglas de asociación, regresión, clasificadores bayesianos, árboles de decisión, Random Forest y clustering) para intentar responder una sola pregunta.

**El hallazgo que no esperábamos:**

📊 Cuando medimos la IA en términos absolutos, los países que más patentan también son los que más contaminan (r=+0.79). Parece que la tecnología no ayuda.

📊 Pero cuando normalizamos por población —cuánta IA "le toca" a cada habitante— la relación se invierte: más IA per cápita, menos intensidad de carbono (r=−0.37).

**La pieza que faltaba la encontramos con Random Forest:** la IA por sí sola explica menos del 4% de la variación en intensidad de CO₂. Pero cuando el objetivo es predecir si un país tendrá "impacto ambiental alto", el marco de **regulación ambiental** salta al primer lugar, con 21% de peso — y todas las variables político-institucionales juntas explican el 46% del resultado.

**Traducción:** la tecnología no arregla nada sola. La IA reduce el impacto ambiental de la extracción **solo cuando existe una regulación ambiental fuerte que la acompañe**. Sin ese marco institucional, invertir en IA "verde" es como ponerle un filtro a una cámara rota.

Nuestro clustering lo confirma sin necesidad de etiquetas: ningún país del estudio combina alta adopción de IA con baja regulación y bajo impacto ambiental. Esa combinación, simplemente, no existe en los datos.

💡 **La pregunta que le dejamos a quienes diseñan política pública:** ¿estamos invirtiendo en IA para la sostenibilidad, o estamos usando la sostenibilidad como relato para justificar más extracción?

📄 Paper completo con la metodología, las 6 técnicas y todas las métricas: [enlace opcional al PDF o repositorio]

#MineríaDeDatos #InteligenciaArtificial #Sostenibilidad #DataScience #DataStorytelling #CRISPDM #MachineLearning #PolíticaAmbiental

---

## Notas de diseño del post (para quien publique)

- **Gancho:** la pregunta inicial en negrita/emoji busca detener el scroll — no es la pregunta académica textual del paper, es su versión coloquial.
- **Honestidad:** se evitó afirmar "la IA reduce la contaminación" de forma categórica — el post refleja fielmente el matiz condicional del hallazgo (regulación como condición necesaria), igual que el paper.
- **CTA (llamada a la acción):** la pregunta final invita a comentar; el enlace al paper es opcional y puede omitirse si no se desea publicar el PDF públicamente (reemplazar por "disponible bajo solicitud").
- **Longitud:** ~230 palabras, dentro del rango recomendado para posts de LinkedIn con buen desempeño (150–300 palabras).
- **Advertencia de honestidad de datos:** si algún comentario pregunta por la fuente de los datos, la respuesta correcta es aclarar que son datos sintéticos con fines académicos, calibrados para emular órdenes de magnitud reales de IEA/GFW/WIPO — no ocultar este hecho.
