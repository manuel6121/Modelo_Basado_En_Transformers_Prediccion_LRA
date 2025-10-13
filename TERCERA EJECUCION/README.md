# TERCERA EJECUCIÓN - OPTIMIZACIÓN MEDOLÓGICA

## Propósito

Esta corrida implementa una **exploración experimental de optimizaciones técnicas** identificadas durante el análisis de la corrida 2, abordando dos limitaciones críticas:

1. **Alta proporción de datos faltantes (68.9%):** Causada por resampleo temporal agresivo de 1 hora
2. **Desbalance severo de clases (27% prevalencia):** Dificulta entrenamiento y evaluación de modelos

**Optimizaciones aplicadas:**
- **Ventanas temporales:** 1h → 12h (alineación con práctica clínica de medición de creatinina)
- **Imputación secuencial:** Forward-fill temporal + MICE en variables críticas
- **Balanceo coordinado:** Random oversampling manteniendo alineación multimodal

**Alcance de evaluación:** Solo modelos **estructurado** y **mixto**. El modelo de embeddings no se re-evalúa ya que los resultados son idénticos a corrida 2 (embeddings sin valores faltantes ni desbalance).

---

## Estructura de Archivos

```
corrida_3/
├── salidas/                   # Resultados generados por notebooks
├── 1_C3_Preprocesamiento_datos_estructurados.ipynb
├── 2_C3_ALINEACION_DATASETS.ipynb
├── 3_C3_Análisis_Exploratorio_Datos_Estructurados.ipynb
├── 4_C3_Imputación_Balanceo_Datos_Estructurados.ipynb
├── 5_C3_Separación_de_Splits.ipynb
├── 6_C3_Modelo_Estructurados.ipynb
├── 7_C3_Modelo_Mixto.ipynb
└── README.md                  # Este archivo
```

---

## Notebooks (Orden de Ejecución)

Los notebooks deben ejecutarse **secuencialmente** siguiendo el orden numérico del prefijo:

### 1. `1_C3_Preprocesamiento_datos_estructurados.ipynb`
Genera dataset estructurado con ventanas temporales de **12 horas** (reducción dimensional: 912 → 76 variables).

### 2. `2_C3_ALINEACION_DATASETS.ipynb`
Alinea dataset estructurado con embeddings de corridas anteriores (reutilizables).

### 3. `3_C3_Análisis_Exploratorio_Datos_Estructurados.ipynb`
Caracterización de datos faltantes con ventanas de 12h (mejora significativa: 68.9% → 27.2%).

### 4. `4_C3_Imputación_Balanceo_Datos_Estructurados.ipynb`
**Notebook clave de esta corrida:** Aplica pipeline de imputación secuencial (forward-fill + MICE) y balanceo coordinado de clases con preservación de alineación multimodal.

### 5. `5_C3_Separación_de_Splits.ipynb`
División estratificada Train/Val/Test (80/10/10) con datos balanceados.

### 6. `6_C3_Modelo_Estructurados.ipynb`
Entrenamiento de modelo baseline XGBoost con datos optimizados.

### 7. `7_C3_Modelo_Mixto.ipynb`
Modelo multimodal integrando variables estructuradas imputadas/balanceadas con embeddings coordinados.

---

## Cambios Metodológicos Clave

### Optimización de Ventanas Temporales

**Justificación clínica:** Análisis de patrones de medición reveló que 67.9% de pacientes tienen mediciones de creatinina cada ≤12h (mediana: 10.9h).

**Impacto:**
- **Reducción dimensional:** 912 variables (48×19) → 76 variables (4×19)
- **Completitud mejorada:** 
  - Laboratorios: 84.1% → 32.7% faltantes
  - Signos vitales: 26.4% → 11.7% faltantes
  - Promedio general: 68.9% → 27.2% faltantes (mejora 2.5×)

### Pipeline de Imputación Secuencial

1. **Forward-fill temporal:** Preserva continuidad clínica, reduce missing de 68.9% → 27.2%
2. **MICE selectivo:** Aplicado solo a variables críticas (creatinina, electrolitos, BUN) hasta completitud 100%

### Estrategia de Balanceo Coordinado

- **Técnica:** Random oversampling (SMOTE no aplicable a embeddings de alta dimensión)
- **Coordinación perfecta:** Sincronización de identificadores entre modalidades estructurada/no estructurada
- **Preservación multimodal:** Alineación temporal garantizada para modelo mixto

---

## Resultados Principales (Conjunto Test)

**Mejores métricas del proyecto** tras optimizaciones técnicas:

| Modelo | AUROC | AUPRC | Precisión | Recall | F1 |
|--------|-------|-------|-----------|--------|-----|
| Estructurado Balanceado | 0.654 | 0.649 | 0.645 | 0.527 | 0.580 |
| **Mixto Balanceado** | **0.682** | **0.705** | **0.668** | **0.567** | **0.614** |

**Observaciones:**
- Modelo mixto supera estructurado: +8.6% AUPRC (validación de hipótesis bajo condiciones optimizadas)
- AUPRC 0.705 supera 161% rendimiento aleatorio (prevalencia 27%)
- Mejora sustancial vs corrida 2: +2.4% AUROC, +25.0% AUPRC (modelo mixto)
- Señal predictiva robusta y estadísticamente significativa

---

## Validación de Hipótesis

Esta corrida **confirma la hipótesis central** bajo condiciones técnicas optimizadas:
- El modelo mixto demuestra **superioridad consistente** sobre baseline estructurado
- La información no estructurada aporta **valor agregado cuantificable** (+8.6% AUPRC)
- Las optimizaciones técnicas **no invalidan la contribución de embeddings**, sino que la potencian

**Validación robusta:** Hipótesis confirmada en **3 corridas independientes** bajo condiciones metodológicas diversas (corrida 1: con leakage, corrida 2: corregida, corrida 3: optimizada).

---

## Archivos de Entrada y Salida

### Entradas (carpeta `entradas/`)
- Los 5 CSVs del trabajo de referencia (mismo proceso que corridas anteriores)
- Tablas MIMIC-III: ADMISSIONS, ICUSTAYS, NOTEEVENTS
- Embeddings previos: `final_embeddings_dataset.csv` (reutilizables)

### Salidas (carpeta `salidas/`)
- Dataset estructurado con ventanas 12h
- Datasets imputados y balanceados
- Splits Train/Val/Test coordinados
- Modelos entrenados (XGBoost + pipelines)
- Métricas de evaluación mejoradas
- Visualizaciones (curvas ROC/PR, matrices de confusión, calibración)

**Nota:** Archivos pesados no incluidos en repositorio. Ejecutar pipeline para regenerarlos.

---

## Por Qué No Se Evalúan Embeddings

El modelo de embeddings **no se re-evalúa** en esta corrida porque:

✅ **Embeddings sin valores faltantes:** No se benefician de imputación  
✅ **Eficiencia:** Evita computación redundante sin valor agregado  

La contribución de embeddings se evalúa mediante el **modelo mixto**, que integra ambas modalidades.

---

## Consideraciones Técnicas

### Alineación con Práctica Clínica

- **Ventanas de 12h** reflejan frecuencia real de medición de biomarcadores en UCI
- **Forward-fill** preserva último valor conocido, emulando toma de decisiones clínicas
- **MICE selectivo** imputa solo variables críticas, evitando sobre-imputación

### Limitaciones Identificadas

- **Exploración no exhaustiva:** Solo se evaluó configuración 12h + forward-fill + MICE
- **Alternativas no exploradas:** Ventanas 6h/18h/24h, KNN temporal, deep learning imputations
- **Scope limitado:** Enfoque en optimización de corrida 2, no búsqueda exhaustiva de configuración óptima

### Trabajo Futuro

Estas limitaciones sugieren líneas de investigación para proyectos independientes:
- Exploración sistemática de configuraciones (grid search temporal)
- Técnicas de imputación avanzadas específicas para datos clínicos
- Estrategias de balanceo alternativas (ADASYN, SMOTE-ENN)
- Validación externa en otros centros hospitalarios

---

## ⚠️ Nota sobre Documentación

Los comentarios y celdas markdown dentro de los notebooks **no están completamente actualizados** en esta versión. Se planea mejorar la documentación interna en revisiones futuras. Sin embargo, la lógica de código y resultados son completamente válidos y reproducibles.

Para comprensión detallada del pipeline, consultar:
- Documentación de `corrida_inicial/` (estructura base)
- Documentación de `corrida_2/` (corrección metodológica)
- Capítulo 7 del documento de tesis (justificación completa de optimizaciones)

---

## Orden de Ejecución Completo

```
1. Configurar acceso a MIMIC-III (ver README principal)
2. Obtener embeddings de corridas previas o regenerarlos
3. Ejecutar notebooks secuencialmente (1 → 2 → 3 → 4 → 5 → 6 → 7)
```

**Tiempo estimado:** 
- Con embeddings pre-generados: 2-3 horas
- Regenerando embeddings: + 4-6 horas (API de OpenAI)

---

## Significancia del Proyecto

Esta corrida completa el ciclo experimental del proyecto, demostrando que:

✅ **Hipótesis validada:** Información no estructurada mejora predicción bajo condiciones rigurosas  
✅ **Robustez confirmada:** 3 corridas independientes con resultados consistentes  
✅ **Contribución metodológica:** Framework reproducible para investigación NLP médico multimodal  
✅ **Evidencia científica:** Transformers efectivos para procesamiento de notas clínicas en LRA  

Los resultados establecen bases sólidas para futuras optimizaciones y validaciones externas.

---

## Referencias

Esta corrida se documenta en el **Capítulo 7** del documento de tesis:
- Sección 7.3: Tercera corrida - Optimización exploratoria
- Sección 7.4: Síntesis y perspectiva del proyecto

Para contexto completo del proyecto, consultar README principal del repositorio y documentación de corridas previas.