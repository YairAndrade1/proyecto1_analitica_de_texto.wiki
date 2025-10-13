# Etapa 1 
## Roles y tareas realizadas

[Link al Excel con seguimiento de tareas](https://uniandes-my.sharepoint.com/:x:/g/personal/lm_munoz23_uniandes_edu_co/EToXK-PPxttHnJEtLDTEaxMB1e5s4I_AiZXsoE--XhCFJA?e=bcihuz)

### Líder de proyecto (Lina Muñoz)

**Tareas:** Definió cronograma de reuniones, repartió tareas equitativamente, consolidó entregables y subió la entrega al repositorio.

**Tiempo dedicado:** ~18 horas.

**Retos enfrentados:** Coordinar los tiempos de todos los integrantes.

**Soluciones planteadas:** Uso de un documento de Excel con asignaciones y recordatorios en WhatsApp.

**Tareas en sí del proyecto:**
* Preparamiento de datos (normalización y stemming).
* Realización y perfeccionamiento del modelo linear SVM.
* Generación de los Pipelines de todos los modelos finales.
* Generación del archivo con datos de prueba compartidos con la etiqueta predecida.
* Elaboración de informe de trabajo en equipo.


### Líder de datos (Yair Andrade)
 
**Tareas:** El encargado revisar los datos de primera mano, y hacer el plan de limpieza sobre ellos.

**Tiempo dedicado:** ~18 horas.

**Tareas en sí del proyecto:**
* Preparamiento de datos (Validación de calidad de datos y realización del Bag of words).
* Realización y perfeccionamiento del modelo linear KNN.
* Análisis de las palabras más importantes en el modelo.
* Realizar el Canvas
* Organización wiki.

### Líder de analítica (Ana Sánchez)

**Tareas:** Encargado de identificar el mejor modelo y hacer el análisis de resultados.

**Tiempo dedicado:** ~18 horas.

**Retos enfrentados:** Decidir cuál era el mejor modelo, no siempre es el de mejores métricas, pues puede estar sobre ajustado y sesgado.

**Tareas en sí del proyecto:**
* Realización y perfeccionamiento del modelo de regresión logística.
* Análisis de los resultados obtenidos
* Realizar la presentación para el video.
* Elaboración de informe.


# Uso de ChatGPT en el proceso

* Ayuda en el entendimiento de algoritmo nuevos usados.

* Apoyo en ideas sobre como mejorar limpieza de datos.

* Ayuda en solución de errores que aparecían al ejecutar.

* Apoyo en la estructura del documento y en la redacción de partes del reporte.

Nota: Al usar colab, este trae incluido Gemini el cual automáticamente genera código; sin embargo, este código fue revisado y modificado según necesidades.

## Distribución de puntos (100)

Lina Muñoz (Líder de proyecto): 33 puntos.

Yair Andrade(Líder de datos): 33 puntos.

Ana Sánchez (Líder de analítica): 33 puntos.



## Puntos a mejorar para la siguiente entrega

* Mejorar la comunicación interna: Usar un tablero colaborativo (Trello/Notion) para seguimiento de tareas.

* Planear con más anticipación: Dejar más tiempo para revisión final antes de la entrega, ya que se hizo el proyecto un poco encima sobre la fecha.

* Rotación de roles: Para la próxima entrega cambiar roles para que todos experimenten distintos tareas.

---

# Etapa 2

## Roles y tareas realizadas

### Líder de proyecto (Lina Muñoz)

**Tareas:** Lideró el diseño del pipeline de datos y la automatización del flujo de entrenamiento y predicción. Además, realizó la comparación de resultados frente al modelo de la etapa 1.

**Tiempo dedicado:** ~20 horas.

**Retos enfrentados:** Mantener la coherencia entre los módulos de datos, el pipeline y la API durante el desarrollo conjunto.

**Soluciones planteadas:** Creación de un pipeline modular y coordinación constante entre los responsables del modelo y la aplicación.

**Tareas en sí del proyecto:**

* Diseño y construcción del pipeline automatizado de preparación de datos y entrenamiento.
* Implementación del proceso de persistencia y reentrenamiento del modelo.
* Integración del pipeline con la API de predicción y reentrenamiento.
* Coordinación general del proyecto y consolidación de entregables.
* Revisión final del documento y del video antes de la entrega.

### Ingeniera de software (Ana Sánchez)

**Tareas:** Responsable del desarrollo de la aplicación web y de los endpoints REST que permiten la comunicación con el modelo analítico.

**Tiempo dedicado:** ~19 horas.

**Retos enfrentados:** Lograr una integración fluida entre la API, el modelo y la interfaz de usuario, garantizando un tiempo de respuesta óptimo.

**Soluciones planteadas:** Uso de un framework ligero para la API (Flask), pruebas con datos controlados y validación del esquema JSON para evitar errores de comunicación.

**Tareas en sí del proyecto:**

* Desarrollo de la aplicación web para la interacción con el modelo analítico.
* Implementación de los endpoints de predicción y reentrenamiento.
* Diseño de la interfaz de usuario y simulación de flujo de uso en el video.
* Pruebas de usabilidad con usuarios externos.
* Documentación de recursos técnicos y del despliegue.

### Líder de datos (Yair Andrade)

**Tareas:** Responsable de la aumentación de datos y el reentrenamiento del modelo.

**Tiempo dedicado:** ~18 horas.

**Retos enfrentados:** Asegurar la calidad de los datos aumentados y mantener el balance adecuado entre clases sin introducir sesgos.

**Soluciones planteadas:** Verificación manual de las muestras generadas mediante prompting y validación con diferentes tasas de aumentación.

**Tareas en sí del proyecto:**

* Aumentación de datos mediante prompting para mejorar la representación de clases minoritarias.
* Reentrenamiento del modelo con los nuevos datos.
* Soporte en la validación del pipeline y pruebas de integración.

**Tareas adicionales:**

* Sección de trabajo en equipo.
* Revisiones del desarrollo de la API.

## Uso de ChatGPT en el proceso

* Apoyo en la depuración del pipeline y la estructura de la API.
* Sugerencias sobre la justificación del rol del usuario final y documentación técnica.
* Asistencia para resolver errores de serialización del modelo y validación JSON.
* Apoyo en la redacción técnica del documento final y organización de secciones.


## Distribución de puntos (100)

* Lina Muñoz (Líder de proyecto / Pipeline y coordinación): **34 puntos**
* Ana Sánchez (Ingeniera de software / Aplicación y API): **33 puntos**
* Yair Andrade (Líder de datos / Aumentación y reentrenamiento): **33 puntos**


## Puntos a mejorar para la siguiente entrega

* Mejorar la integración temprana entre el modelo, la API y la aplicación.
* Fortalecer la documentación técnica y los commits en GitHub.
* Realizar revisiones cruzadas entre integrantes antes del *merge* final.
* Planear con más anticipación las pruebas de usabilidad y la grabación del video.
