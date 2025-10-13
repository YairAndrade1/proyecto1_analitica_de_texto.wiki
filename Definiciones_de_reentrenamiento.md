# Estrategias de Reentrenamiento del Modelo

En el proceso de mantenimiento y mejora continua del modelo de clasificación de textos basado en SVM (Support Vector Machine), se evaluaron tres estrategias de reentrenamiento distintas. Cada una presenta diferentes niveles de complejidad, dependencia del modelo histórico y capacidad de adaptación a nuevos datos. A continuación, se describen sus fundamentos técnicos, ventajas y limitaciones.

## 1. Reentrenamiento completo (Full Retrain)

**Definición:**
El reentrenamiento completo implica descartar completamente el modelo actual y entrenar uno nuevo desde cero, utilizando únicamente los datos recién ingresados por el experto.
En esta modalidad, se instancia un nuevo pipeline (create_pipeline_svm()), que aplica las etapas de preprocesamiento (ColumnMapper, TextNormalizer y TfidfVectorizer) y entrena un clasificador LinearSVC exclusivamente con las muestras nuevas.

**Ventajas:**

- Elimina posibles sesgos acumulados en versiones anteriores del modelo.
- Permite comenzar con una base limpia, ideal cuando los datos históricos son obsoletos o no representativos de la distribución actual.
- Su implementación es sencilla y rápida, ya que no depende de la carga ni combinación de datasets previos.

**Desventajas:**

- Pierde por completo el conocimiento previo del modelo, reduciendo la capacidad de generalización ante casos antiguos.
- Si los nuevos datos son escasos o poco variados, puede producir sobreajuste.
- No aprovecha la información previamente curada ni el dataset balanceado histórico.

## 2. Reentrenamiento por ensamblaje (Ensemble Retrain)

**Definición:**
La estrategia de ensamblaje combina el modelo histórico existente con un nuevo modelo entrenado únicamente con los datos recientes, utilizando una votación mayoritaria para determinar las predicciones finales.
Esta lógica se implementa mediante la clase SimpleEnsemble, que recibe dos modelos (old_model y new_model), realiza las predicciones de ambos y selecciona, para cada muestra, la etiqueta más frecuente.

**Ventajas:**

- Permite integrar el conocimiento previo del modelo histórico sin necesidad de reentrenarlo.
- Reduce el riesgo de degradación del desempeño frente a un dataset altamente cambiante.
- Favorece la estabilidad del sistema al mantener una referencia con el modelo previo.

**Desventajas:**

- Incrementa la complejidad computacional, ya que requiere ejecutar ambos modelos en paralelo.
- Dificulta la interpretabilidad de las predicciones individuales.
- No actualiza directamente los parámetros internos del modelo base, sino que combina resultados de forma superficial.
- Depende del modelo anterior, lo que puede ser un inconveniente si este no es confiable.

## 3. Reentrenamiento acumulativo (Cumulative Retrain)

**Definición:**
El reentrenamiento acumulativo busca preservar el conocimiento previo del modelo sin renunciar a la incorporación de nuevos datos. Para ello, carga los datos históricos almacenados en un archivo CSV (docs/dataset_balanceado_etapa2.csv), los concatena con los nuevos ejemplos y reentrena un modelo completamente desde cero, utilizando el conjunto combinado.

Técnicamente, la función cumulative_retrain():

- Carga el dataset histórico, si existe.

- Une los textos y etiquetas nuevas con las previas mediante pd.concat().

- Aplica el mismo pipeline (create_pipeline_svm()) y ajusta un modelo LinearSVC con la totalidad de las instancias.

- Reporta la distribución de clases y las métricas de evaluación macro (Precision, Recall, F1-Score).

**Ventajas:**

- Preserva el conocimiento previo al mantener todos los ejemplos históricos.

- Permite que el modelo evolucione progresivamente con la incorporación de nuevos patrones.

- Minimiza el riesgo de olvido catastrófico (catastrophic forgetting) presente en los modelos entrenados únicamente con datos recientes.

- Genera un modelo confiable, pues conserva conocimiento anterior, que sabemos que es valioso, por los resultados que se obtuvieron en la primera y segunda etapa.

**Desventajas:**
- Requiere almacenar y acceder al dataset histórico completo, lo cual puede ser costoso en términos de espacio y tiempo de entrenamiento.
- Aumenta el tiempo total de reentrenamiento en comparación con las otras estrategias.

## Conclusión: Estrategia Implementada en el Proyecto

Tras evaluar las tres estrategias, se seleccionó la estrategia acumulativa (Cumulative Retrain) como la más adecuada para este proyecto.
Esta decisión se fundamenta en su capacidad para mantener la información histórica sin perder la posibilidad de incorporar nuevos datos etiquetados, garantizando así la continuidad del aprendizaje del modelo y la consistencia en la clasificación de textos a lo largo del tiempo.

**Nota:** Las tres estrategias fueron implementadas y se pueden usar en la aplicación. Pero se recomienda usar cumulative retrain.