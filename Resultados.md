# Resultados

El modelo final es una **SVM lineal** sobre representaciones **TF-IDF**. En validación alcanzó **accuracy 0.991** y **F1-macro 0.989**, con desempeño alto y equilibrado por clase: **ODS1 0.978**, **ODS3 0.994** y **ODS4 0.995**. La matriz de confusión es prácticamente diagonal y solo se observan errores puntuales, principalmente cruces entre ODS1 y las otras dos clases cuando los textos combinan pobreza con salud o educación.

La lectura de coeficientes confirma que el modelo utiliza señales lingüísticas coherentes con el dominio. Para **ODS1** predominan términos relacionados con protección social e ingresos; para **ODS3** aparecen salud, atención, paciente, hospital y tratamiento; para **ODS4** destacan educación, escuela, estudiante, aprendizaje, docente y profesor. Los pesos negativos de cada clase suelen corresponder a vocabulario característico de las otras dos, reforzando fronteras nítidas y explicando el buen equilibrio en F1 por clase.

Comparado con los baselines, **SVM lineal** supera a **KNN** y **Regresión Logística** por un margen pequeño pero consistente en validación. **KNN** resultó competitivo con distancia coseno, y **Regresión Logística** quedó muy cerca del mejor desempeño, por lo que ambos sirven como referencias sólidas y como alternativas si se requieren probabilidades calibradas.

Como nota de transparencia, estas métricas corresponden a **validación interna**. Si se requiere un resultado completamente virgen, debe reservarse o construirse un **final\_test** y evaluar una sola vez el pipeline seleccionado. La reproducibilidad está asegurada mediante el uso de una semilla fija y el entrenamiento dentro de un pipeline que encadena normalización, TF-IDF y estimador.

Los detalles numéricos, métricas ampliadas, gráficas y ejemplos de errores pueden consultarse en el notebook. En la **Sección 5. Modelo final** se reportan las métricas globales, F1 por clase y las matrices de confusión. En la **Sección 6. Interpretación de resultados** se presentan los términos más influyentes por ODS y el análisis cualitativo que conecta estas señales con el comportamiento del modelo.
