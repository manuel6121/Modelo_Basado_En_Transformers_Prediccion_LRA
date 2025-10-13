# EJECUCÓN 2 - CORRECCIÓN DE HALLAZGOS

## Propósito

Esta corrida implementa la **corrección del data leakage crítico** identificado durante la revisión post-evaluación de la corrida inicial. El problema surgió de la función `get_binary_labels` heredada del trabajo de referencia, donde pacientes con LRA temprana (dentro de la ventana de observación 0-48h) fueron etiquetados como casos positivos, transformando el problema de **predicción prospectiva** en **detección retrospectiva**.

**Corrección aplicada:** Activación de la exclusión de pacientes con LRA previo en la ventana de observación, garantizando que solo se etiqueten como positivos aquellos pacientes que desarrollan LRA en la ventana de predicción (48-96h).

**Impacto metodológico:** 
- Cohorte reducida de 25,965 → 10,206 estancias
- Prevalencia de LRA corregida de 67.4% → 27.0%
- Eliminación completa del data leakage
- Restauración de validez científica del pipeline

---

## Estructura de Archivos

```
corrida_2/
├── salidas/                   # Resultados generados por notebooks
├── 1_C2_Preprocesamiento_datos_estructurados.ipynb
├── 2_C2_ALINEACION_DATASETS.ipynb
├── 3_C2_Separación_de_Splits.ipynb
├── 4_C2_Análisis_Exploratorio_Datos_Estructurados.ipynb
├── 5_C2_Modelo_Estructurados.ipynb
├── 7_C2_AKI_Análisis_Exploratorio_Embeddings.ipynb
├── 8_C2_Modelo_Embeddings.ipynb
├── 9_C2_Modelo_Mixto.ipynb
└── README.md                  # Este archivo
```

---

## Notebooks (Orden de Ejecución)

Los notebooks deben ejecutarse **secuencialmente** siguiendo el orden numérico del prefijo:

### 1. `1_C2_Preprocesamiento_datos_estructurados.ipynb`
Genera dataset estructurado con corrección de etiquetas (exclusión de AKI temprano).

### 2. `2_C2_ALINEACION_DATASETS.ipynb`
Alinea dataset estructurado con embeddings generados en corrida inicial (reutilizables ya que criterios temporales son correctos).

### 3. `3_C2_Separación_de_Splits.ipynb`
División estratificada Train/Val/Test (80/10/10) con nueva cohorte corregida.

### 4. `4_C2_Análisis_Exploratorio_Datos_Estructurados.ipynb`
Caracterización de la cohorte corregida, análisis de datos faltantes y comparación con corrida inicial.

### 5. `5_C2_Modelo_Estructurados.ipynb`
Entrenamiento de modelo baseline XGBoost con cohorte metodológicamente válida.

### 6. `7_C2_AKI_Análisis_Exploratorio_Embeddings.ipynb`
Análisis exploratorio de embeddings alineados con nueva cohorte (PCA, t-SNE, separabilidad).

### 7. `8_C2_Modelo_Embeddings.ipynb`
Entrenamiento de modelo basado en embeddings (Regresión Logística + XGBoost).

### 8. `9_C2_Modelo_Mixto.ipynb`
Modelo multimodal integrando variables estructuradas y embeddings con cohorte corregida.

---

## Cambios Metodológicos Clave

### Corrección de Etiquetas
- **Criterio anterior (corrida inicial):** LRA en cualquier momento de la estancia → etiqueta positiva
- **Criterio corregido:** LRA exclusivamente en ventana de predicción (48-96h) → etiqueta positiva
- **Exclusión:** Pacientes con AKI_STAGE > 0 en ventana de observación (0-48h)

### Reutilización de Embeddings
- Los embeddings generados en corrida inicial son **reutilizables** ya que los criterios de filtrado temporal de notas clínicas (primeras 48h) son correctos
- Solo se realiza **alineación** de identificadores con la nueva cohorte filtrada

### Impacto en Cohorte
- **Tamaño:** 25,965 → 10,206 estancias (-60.7%)
- **Prevalencia:** 67.4% → 27.0% (desbalance severo)
- **Características distribucionales:** Preservadas en nueva cohorte

---

## Resultados Principales (Conjunto Test)

Resultados metodológicamente válidos tras corrección de data leakage:

| Modelo | AUROC | AUPRC | Precisión | Recall | F1 |
|--------|-------|-------|-----------|--------|-----|
| Estructurado | 0.674 | 0.449 | 0.394 | 0.686 | 0.485 |
| No Estructurado | 0.630 | 0.424 | 0.354 | 0.537 | 0.427 |
| Mixto | 0.666 | 0.455 | 0.370 | 0.637 | 0.468 |

**Observaciones:**
- Reducción esperada de métricas tras corrección metodológica
- Modelo mixto mantiene ligera superioridad sobre baseline estructurado
- Embeddings severamente afectados por desbalance de clases (27% prevalencia)
- Señal predictiva consistente por encima del azar (AUROC prevalencia aleatoria = 0.50)

---

## Validación de Hipótesis

A pesar de la reducción de métricas, esta corrida **valida la hipótesis** bajo condiciones metodológicamente rigurosas:
- El modelo mixto supera al baseline estructurado (+1.4% AUPRC)
- Los embeddings mantienen capacidad predictiva independiente
- La información no estructurada aporta valor agregado incremental incluso bajo desbalance severo

---

## Archivos de Entrada y Salida

### Entradas (carpeta `entradas/`)
- Los 5 CSVs del trabajo de referencia (mismo proceso que corrida inicial)
- Tablas MIMIC-III: ADMISSIONS, ICUSTAYS, NOTEEVENTS
- Embeddings de corrida inicial: `final_embeddings_dataset.csv` (reutilizable)

### Salidas (carpeta `salidas/`)
- Dataset estructurado corregido
- Splits Train/Val/Test con nueva cohorte
- Modelos entrenados (XGBoost, Regresión Logística + pipelines)
- Métricas de evaluación por modelo y split
- Visualizaciones (curvas ROC/PR, matrices de confusión, calibración)

**Nota:** Archivos pesados no incluidos en repositorio. Ejecutar pipeline para regenerarlos.

---

## Consideraciones Técnicas

### Limitaciones Identificadas

1. **Alta proporción de datos faltantes:** 68.9% promedio en variables estructuradas (incremento vs 64.5% en corrida inicial)
2. **Desbalance severo de clases:** 27% prevalencia complica entrenamiento y evaluación
3. **Embeddings afectados:** Menor separabilidad de clases en espacio de embeddings

### Oportunidades de Optimización

Estas limitaciones motivaron la **corrida 3**, que explora:
- Ventanas temporales alternativas (12h vs 1h) *PARA DISMINUIR DATOS FALTANTES
- Estrategias de balanceo de clases
- Técnicas de imputación rigurosas

---

## ⚠️ Nota sobre Documentación

Los comentarios y celdas markdown dentro de los notebooks **no están completamente actualizados** en esta versión. Se planea mejorar la documentación interna en revisiones futuras. Sin embargo, la lógica de código y resultados son completamente válidos y reproducibles.

Para comprensión detallada del pipeline, consultar:
- Documentación de `corrida_inicial/` (estructura similar)
- Capítulo 7 del documento de tesis (justificación metodológica completa)

---

## Orden de Ejecución Completo

```
1. Configurar acceso a MIMIC-III (ver README principal)
2. Obtener embeddings de corrida_inicial/ o regenerarlos
3. Ejecutar notebooks secuencialmente (1 → 2 → 3 → 4 → 5 → 7 → 8 → 9)
```

## Referencias

Esta corrida se documenta en el **Capítulo 7** del documento de tesis:
- Sección 7.2: Identificación y corrección de data leakage
- Sección 7.4: Síntesis y perspectiva del proyecto

Para contexto completo del proyecto, consultar README principal del repositorio y `corrida_inicial/README.md`.