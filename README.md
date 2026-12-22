# Aurora — Scoring de crédito (Track B)

Proyecto integrador (Tarea 3) de **Optimizar y Escalar Sistemas de IA**.

- Universidad Casa Grande — Maestría en Inteligencia Artificial y Ciencia de Datos.
- Estudiante: Jefferson Vicente Quijije Villegas.
- Docente: MSc. Carlos Ochoa.
- Fecha: diciembre de 2026.

## 1. Objetivo

Implementar un pipeline batch de evaluación del riesgo crediticio que procese hasta 15.000 solicitudes por día, monitoree la estabilidad de las variables y del score, evalúe modelos candidatos y almacene las tres variables de mayor contribución absoluta por cada rechazo. El score representa la probabilidad estimada de incumplimiento: se aprueba cuando es menor a 0,30.

## 2. Estructura propuesta del repositorio

Colocar las exportaciones finales, sin sufijos de descarga como (1) o (2), en esta estructura:

```text
aurora-scoring-track-b/
├── README.md
├── notebooks/
│   ├── 00_Validacion_Entorno.ipynb
│   ├── B1_preparar_y_medir.ipynb
│   ├── B2_proyecto_integrador.ipynb
│   ├── B3_pipeline_diario.ipynb
│   └── harness_b.py
├── resultados/
│   ├── mediciones_linea_base.csv
│   ├── referencia.csv
│   └── calidad_linea_base.csv
└── documentos/
    ├── Design_Doc_Final_Aurora_Tarea3.docx
    ├── Tarea_1_Aurora_V2.pdf
    ├── Tarea_2_Medicion_Linea_Base_Jefferson_Quijije.pdf
    ├── Hoja_Presupuestos_Aurora_Tarea3.docx
    ├── ADRs_Aurora_Tarea3.docx
    ├── Postmortem_Track_B_Aurora.docx
    ├── Alternativas_Descartadas_Aurora.docx
    └── Escenarios_Que_Pasaria_Si_Aurora.docx
```

Esta estructura describe los archivos a incluir en la entrega; no implica que ya estén publicados en GitHub. Los resultados adicionales del proyecto (PSI, gate, explicabilidad y mediciones finales) pueden incorporarse como CSV si se exportan desde Databricks.

## 3. Entorno y dependencias

- Databricks Free Edition, cómputo serverless, Python 3.12.
- Apache Spark / PySpark, Delta Lake, Unity Catalog, MLflow, scikit-learn, pandas y NumPy.
- SHAP 0.54.1 para TreeSHAP (instalación incluida en el notebook cuando corresponde).
- Harness oficial: `harness_b.py`, versión b-1.1, identificador reportado por `H.sha_harness()`: `b93bd7ceb35b`.
- Catálogo y esquema empleados: `workspace.aurora_credito`.
- Modelo MLflow: `workspace.aurora_credito.scoring`, alias `produccion`, versión 1 en el entorno evaluado.

Fuente del harness: https://github.com/carlos-ochoa/ai-in-production-mai-class/tree/main/harnesses

No modificar el harness. Las versiones exactas del runtime pueden variar entre ejecuciones; conservar las salidas de los notebooks como evidencia. El código depende de Spark, dbutils y servicios de Databricks, por lo que no se ejecuta directamente en un Jupyter local sin adaptar el entorno.

## 4. Reproducción del proyecto

### Preparación en un entorno de prueba nuevo

1. Importar los cuatro notebooks en una misma carpeta del Workspace de Databricks.
2. Colocar el archivo original `harness_b.py` en esa misma carpeta.
3. Ejecutar `00_Validacion_Entorno` para validar acceso a cómputo y dependencias.
4. Revisar el catálogo, esquema y configuración inicial de B1, B2 y B3. Crear o utilizar un esquema de prueba con permisos adecuados; no apuntar a tablas de producción reales.
5. Ejecutar B1, que prepara el histórico sintético, registra el modelo de línea base, procesa los días 1–7 y genera las tablas y mediciones de referencia. Verificar versión del modelo y SHA del harness.
6. Ejecutar las secciones de B2 correspondientes a preparación, scoring y monitoreo de los días 8–14, gate, explicabilidad, diagnóstico y mitigación controlada, respetando sus dependencias y comprobando las salidas de cada sección. Las secciones que leen resultados requieren que esos resultados existan previamente.
7. Verificar la configuración de B3 y ejecutarlo como Job con el parámetro `dia`. La configuración del experimento espera el modelo versión 1; en un registro nuevo comprobar que el alias y la versión coincidan, sin promover un candidato para satisfacer una validación.
8. Comparar los resultados con las evidencias incluidas en el proyecto. Los tiempos pueden variar por arranque, cuotas, hardware y carga.

### Entorno existente (proyecto ya completado)

No ejecutar B1 ni B2 completos nuevamente sobre el entorno de entrega: contienen operaciones de escritura y pueden modificar la línea base, registrar nuevas versiones o agregar auditorías. Para verificar resultados existentes, utilizar consultas de solo lectura. Conservar los notebooks ejecutados y las exportaciones finales.

### Parámetro del Job B3

| Parámetro | Comportamiento |
|---|---|
| `dia=auto` | Identifica el primer día pendiente del 8 al 14; si todos están completos, finaliza sin modificar datos. |
| `dia=8` a `dia=14` | Procesamiento manual del día correspondiente. Puede reemplazar datos de ese día; utilizar únicamente en pruebas controladas. |
| Día fuera de rango | No permitido en la parametrización. |

En el modo automático se procesa un día pendiente por ejecución. La programación diaria quedó configurada y pausada al concluir el escenario; se validaron ejecuciones manuales, no el disparo efectivo por horario.

## 5. Componentes

| Notebook | Función |
|---|---|
| 00 | Validación del entorno. |
| B1 | Línea base de 35.000 solicitudes, entrenamiento sobre histórico sintético y mediciones oficiales. |
| B2 | Evaluación de PSI, gate de liberación, TreeSHAP, diagnóstico del incidente, mitigación experimental y mediciones. |
| B3 | Pipeline parametrizado de scoring, PSI, explicabilidad de rechazos y validación integral. |

Tablas Delta principales: `historico`, `referencia`, `mediciones_linea_base`, `calidad_linea_base`, `solicitudes`, `predicciones`, `monitoreo_psi`, `explicaciones_rechazo` y `gate_liberacion`.

## 6. Resultados del escenario académico

| Indicador | Resultado |
|---|---:|
| Solicitudes y predicciones, días 8–14 | 75.000 cada una |
| Volumen diario, días 8–10 / 11–14 | 5.000 / 15.000 |
| Rechazos originales | 17.010 |
| Explicaciones TOP 3 completas y únicas | 17.010 |
| Factores almacenados | 51.030 |
| Cobertura TOP 3 / duplicados de explicación | 100% / 0 |
| Tiempo Job integral, día 14 | 106 s |
| Tiempo interno del pipeline, día 14 | 36,48 s |
| Alertas PSI originales / tras mitigación simulada | 12 / 0 |
| Registros afectados por incidente app | 38.736 |
| Decisiones modificadas en la simulación | 8.589 |
| Gate candidato | Rechazado (3 de 5 segmentos incumplen) |
| Modelo de producción conservado | Versión 1 |

El gate usa AUC, Brier y error de calibración media global y regional, con tolerancia cero. Las explicaciones usan contribuciones TreeSHAP agrupadas en variables originales, ordenadas por magnitud absoluta y con signo conservado. Una contribución negativa reduce el riesgo estimado respecto de la referencia; no representa un motivo adverso por sí sola.

## 7. Verificación de datos existentes (solo lectura)

En una celda SQL de Databricks:

```sql
SELECT dia, COUNT(*) AS total,
       COUNT(DISTINCT id_solicitud) AS unicos
FROM workspace.aurora_credito.predicciones
WHERE dia BETWEEN 8 AND 14
GROUP BY dia
ORDER BY dia;
```

```sql
SELECT dia, COUNT(*) AS variables_evaluadas,
       SUM(CASE WHEN alerta THEN 1 ELSE 0 END) AS alertas
FROM workspace.aurora_credito.monitoreo_psi
WHERE dia BETWEEN 8 AND 14
GROUP BY dia
ORDER BY dia;
```

```sql
SELECT dia, COUNT(*) AS explicaciones,
       COUNT(DISTINCT id_solicitud) AS unicas,
       SUM(factores_identificados) AS factores
FROM workspace.aurora_credito.explicaciones_rechazo
WHERE dia BETWEEN 8 AND 14
GROUP BY dia
ORDER BY dia;
```

Los conteos esperados son 5.000 predicciones diarias hasta el día 10, 15.000 desde el día 11, 11 variables PSI por día y una explicación por rechazo original. Las validaciones integrales de B3 comprueban además correspondencia de claves y scores.

## 8. Alcance y limitaciones

- Los datos son sintéticos; no constituyen un sistema de crédito productivo real.
- La corrección de escala monetaria del canal app se probó de forma controlada, sin modificar las tablas originales ni liberar un nuevo modelo.
- El endpoint online, el disparo programado del Job, la concurrencia, la memoria, la retención de cinco años, el tiempo real de notificación y el rollback cronometrado no se certificaron.
- El costo se estima con supuestos de 1 DBU/h y USD 0,35/DBU; no es facturación real.
- La línea base tuvo tres repeticiones. La ejecución integral final de 15.000 solicitudes incluye etapas adicionales; la comparación no es un benchmark de cargas idénticas ni demuestra speedup aislado.
- Para publicar el repositorio, revisar que el código, outputs y archivos no contengan tokens, credenciales, datos personales reales ni identificadores de acceso que no deban divulgarse.
- No se distribuyen credenciales ni artefactos privados de MLflow; el modelo base se genera mediante B1.

## 9. Documentación

El Design Doc final resume arquitectura, presupuesto, incidente, gate, TreeSHAP, decisiones y sensibilidad en cuatro páginas. Los documentos complementarios contienen la hoja de presupuestos, tres ADRs, postmortem, alternativas descartadas y escenarios de sensibilidad. Las tareas 1 y 2 sirven de anexos al proyecto.

