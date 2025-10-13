## Rol 1 


|Item | Contenido concreto para este proyecto|
-- | --
Usuario / rol principal | Analista de Política Pública en Alcaldía/Secretaría de Planeación (o agencia multilateral). Roles secundarios: Coordinador de Salud Pública (ODS3), Líder de Programas Educativos (ODS4), Equipo de Ciencia de Datos (operación del modelo y reentrenos).
Problema que enfrenta | Gran volumen de documentos y reportes (actas, diagnósticos, encuestas, noticias, minutas) difíciles de clasificar manualmente por ODS para priorizar políticas y presupuestos.
Aplicación (qué hace) | 1) Predice el ODS de uno o varios textos (ODS1/ODS3/ODS4). 2) Mostrar métricas de la predicción de los textos
Importancia para el rol | Reduce tiempos de lectura/clasificación; estandariza criterios; acelera la formulación, seguimiento y evaluación de políticas sectoriales alineadas a ODS.
Conexión con el proceso de negocio | Se inserta en el ciclo de gestión de proyectos: Recepción de informes → Clasificación ODS → Priorización y asignación presupuestal → Monitoreo de indicadores.

| Pregunta                            | Respuesta (concreta al caso ODS)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **¿Utilidad para el usuario?**      | - **Clasificación automática** de textos por ODS para **triage** y **enrutamiento** (p.ej., reportes de salud → ODS3).<br>- **Tablero rápido** para validar resultados y **descargar métricas** tras cada reentrenamiento, mejorando la trazabilidad de decisiones.<br>- **Estandarización**: criterios homogéneos entre dependencias y turnos, evitando sesgos manuales.                                                                                                                                                                                                     |
| **¿Riesgos al usar la aplicación?** | - **Error de clasificación** en textos ambiguos o fuera de dominio → se mitiga mostrando casos dudosos para revisión humana y con **reentrenos periódicos**.<br>- **Desbalance / drift** de datos (nuevos temas) → monitoreo de métricas y **alertas** cuando F1 baja del umbral acordado (p.ej. 0.75).<br>- **Privacidad**: textos con PII → uso de normalización que **enmascara PII** y políticas de acceso por rol.<br>- **Dependencia tecnológica**: incompatibilidad de versiones → contenedores **Docker** con versiones fijadas; CI para pruebas de carga del modelo. |
| **¿Beneficios para el proceso**     | - **Productividad**: hasta **70–90%** menos tiempo en clasificación inicial de documentos (según volumen).<br>- **Trazabilidad**: histórico de **métricas** y **versionado del modelo** después de cada reentrenamiento (ej: `svm_pipeline_etapa2.joblib`).<br>- **Mejor foco**: más tiempo del analista en **revisión de casos críticos** y **diseño de intervenciones** (no en etiquetar).<br>- **Alineación ODS**: evidencia más rápida para **KPIs** sectoriales y **reportes interinstitucionales**.                                                                     |

## Rol 2


|Item | Contenido concreto para este proyecto|
-- | --
Usuario / rol principal | Experto / Analista-Experto técnico (Equipo de Ciencia de Datos o profesional con permisos avanzados).
Problema que enfrenta | El modelo puede degradarse (drift), recibir datos fuera de dominio o etiquetas inconsistentes; necesita incorporar nuevos ejemplos locales y mantener desempeño estable.
Aplicación (qué hace) | 1) Carga datasets etiquetados (CSV/JSON/JSONL) para validación previa. 2) Ejecuta reentrenamiento desde el panel (/expert) con estrategias full, ensemble o incremental. 3) Persiste el modelo (.joblib) y visualiza métricas (Precision, Recall, F1) con timestamp y estrategia usada.|
Conexión con el proceso de negocio | Se integra al ciclo de calidad del proceso analítico: Curaduría → Carga (/upload) → Reentreno (/retrain) → Publicación del nuevo modelo → Monitoreo de métricas → Soporte a predicción (/predict) para áreas operativas.|




