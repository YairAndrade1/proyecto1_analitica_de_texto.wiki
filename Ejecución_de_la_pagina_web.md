# Funcionalidad Central del Sistema

Esta aplicación web está diseñada para automatizar la clasificación de textos según los Objetivos de Desarrollo Sostenible (ODS), proporcionando una herramienta práctica para organizaciones gubernamentales, ONGs y entidades de desarrollo que necesitan procesar y categorizar grandes volúmenes de documentos de manera eficiente.

## Sistema de Predicción

### Capacidades de Procesamiento
La aplicación permite el procesamiento simultáneo de múltiples textos, aceptando desde fragmentos cortos hasta documentos completos. El sistema procesa cada entrada de forma independiente, proporcionando resultados individualizados para cada texto ingresado.

### Algoritmo de Clasificación
Utiliza un modelo SVM (Support Vector Machine) entrenado específicamente para distinguir entre tres categorías principales de ODS:

- **ODS 1 - Fin de la Pobreza**: Identifica textos relacionados con programas sociales, transferencias monetarias, reducción de desigualdades y apoyo a poblaciones vulnerables
- **ODS 3 - Salud y Bienestar**: Detecta contenido sobre servicios médicos, campañas de vacunación, prevención de enfermedades y acceso a atención sanitaria
- **ODS 4 - Educación de Calidad**: Clasifica textos sobre programas educativos, formación docente, infraestructura escolar y acceso a la educación

### Sistema de Confianza mediante Decision Function

El aspecto más crítico del sistema es su capacidad de proporcionar un **score de confianza** para cada predicción. Este score representa la distancia del texto procesado al hiperplano de separación del modelo.

#### Interpretación Técnica del Score:
- **Valores positivos altos (>1.0)**: Indican que el texto presenta características muy claras de la clase asignada. El modelo tiene alta certeza en la clasificación
- **Valores cercanos a cero (-0.5 a 0.5)**: Sugieren que el texto se encuentra en una zona ambigua entre clases. Estos casos requieren revisión manual
- **Valores negativos**: En el contexto multiclase, indican que aunque se eligió una clase, el modelo no está completamente convencido. La clasificación se realizó por eliminación

#### Valor Práctico del Scoring:
Esta métrica permite a los usuarios:
- **Priorizar revisiones**: Enfocar el tiempo humano en textos con scores bajos
- **Automatizar procesos**: Confiar en clasificaciones con scores altos para procesamientos automáticos
- **Detectar casos especiales**: Identificar textos que podrían requerir múltiples etiquetas o categorías nuevas

## Funcionalidad de Reentrenamiento Avanzado

### Propósito y Necesidad
El reentrenamiento es fundamental para mantener la precisión del modelo a medida que evolucionan los contextos de los ODS y aparecen nuevos tipos de textos. Esta funcionalidad permite que organizaciones especializadas adapten el modelo a sus necesidades específicas sin depender de desarrolladores externos.

### Estrategias de Reentrenamiento Implementadas

#### Reentrenamiento Completo (`full`)
- **Funcionalidad**: Reentrena desde cero solo con los datos que ingrese el usuario
- **Uso recomendado**: Cuando se quiere crear un modelo completamente nuevo basado únicamente en datos específicos
- **Ventajas**: Control total sobre los datos de entrenamiento, modelo completamente personalizado
- **Consideraciones**: Requiere un conjunto de datos robusto y representativo para mantener la calidad

#### Reentrenamiento Acumulativo (`cumulative`)
- **Funcionalidad Recomendada**: Reentrenamiento desde cero con datos nuevos + anteriores
- **Uso recomendado**: Para la mayoría de casos donde se quiere mantener el conocimiento previo e incorporar nueva información
- **Ventajas**: Combina lo mejor de ambos mundos: preserva el aprendizaje anterior y adapta a nuevos patrones
- **Tiempo de procesamiento**: Balanceado, garantiza continuidad y mejora del modelo

#### Votación de Modelos  (`ensemble`)
- **Funcionalidad**:  Implementa votación de modelos para combinar predicciones
- **Uso recomendado**: Para mejorar la robustez y precisión general del sistema de clasificación
- **Ventajas**: Reduce la varianza y mejora la estabilidad de las predicciones
- **Impacto**: Mayor confiabilidad en las clasificaciones finales

### Proceso de Validación y Retroalimentación
El sistema de reentrenamiento incluye validación automática que:
- **Verifica la calidad de los datos**: Detecta inconsistencias en etiquetas y formatos
- **Evalúa el rendimiento**: Compara métricas antes y después del reentrenamiento
- **Proporciona métricas detalladas**: Accuracy, precision, recall y F1-score por clase
- **Mantiene respaldo**: Preserva el modelo anterior en caso de degradación del rendimiento

## Caracteristicas Extra del Sistema

### Manejo de Errores y Recuperación
- **Validación de entrada**: Verificación automática de formato y contenido antes del procesamiento
- **Tolerancia a fallos**: El sistema continúa operando incluso si algunos textos no pueden procesarse
- **Logging detallado**: Registro completo de operaciones para diagnóstico y auditoría
- **Rollback automático**: Capacidad de revertir a versiones anteriores del modelo en caso de problemas

### Escalabilidad y Rendimiento
- **Procesamiento batch**: Capacidad de procesar múltiples textos simultáneamente
- **Optimización de memoria**: Gestión eficiente de recursos para manejar documentos grandes
- **Cache de modelos**: Carga única del modelo en memoria para respuestas rápidas
- **API RESTful**: Arquitectura que permite integración con otros sistemas

### Persistencia y Continuidad
- **Guardado automático**: Los modelos reentrenados se guardan automáticamente
- **Versionado**: Mantenimiento de múltiples versiones de modelos para comparación
- **Configuración flexible**: Posibilidad de ajustar parámetros sin modificar código
- **Monitoreo de salud**: Endpoints para verificar el estado del sistema y modelo

