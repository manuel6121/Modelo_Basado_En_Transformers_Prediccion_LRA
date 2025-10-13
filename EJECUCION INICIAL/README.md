# EJECUCIÓN INICIAL - IMPLEMENTACIÓN PRINCIPAL DEL PROYECTO

## Descripción General

Esta corrida constituye la **implementación principal del proyecto**, desarrollando la comparación directa con el trabajo de referencia mediante la evaluación de tres arquitecturas de modelado:

1. **Modelo estructurado (baseline):** Variables clínicas tradicionales (signos vitales, laboratorios, estados de soporte)
2. **Modelo no estructurado:** Embeddings de notas clínicas procesadas con Transformers (OpenAI text-embedding-3-large)
3. **Modelo mixto:** Integración multimodal combinando ambas fuentes de información

**Objetivo:** Validar la hipótesis central de que la incorporación de información no estructurada procesada mediante Transformers mejora la capacidad predictiva en la detección temprana de LRA.

**Contexto metodológico:** Esta implementación sigue la estrategia definida en los capítulos iniciales del proyecto: uso de Transformers como **generadores de embeddings** + **clasificadores externos**, evitando fine-tuning completo por limitaciones computacionales y favoreciendo reproducibilidad académica.

---
## Estructura de Carpetas

```
ejecucion inicial/
│
├── preprocesamiento/
│   ├── entradas/              # CSVs del trabajo de referencia + tablas MIMIC-III
│   ├── salidas/               # Datasets estructurado y textual procesados
│   ├── INSTRUCTIONS.md
│   ├── CI_Preprocesamiento_datos_estructurados.ipynb
│   ├── CI_Preprocesamiento_notas_clinicas.ipynb
│   └── CI_Análisis_descriptivo_preprocesamiento.ipynb
│
├── modelo_estructurado/
│   ├── entradas/              # Dataset estructurado + tabla ICUSTAYS
│   ├── salidas/               # Splits, modelo XGBoost, métricas
│   ├── INSTRUCTIONS.md
│   ├── CI_Separación_de_Splits.ipynb
│   ├── CI_Análisis_Exploratorio_Datos_Estructurados.ipynb
│   └── CI_Modelo_Estructurado.ipynb
│
├── modelo_no_estructurado/
│   ├── entradas/              # Notas preprocesadas + splits
│   ├── salidas/               # Embeddings, modelos, métricas
│   ├── INSTRUCTIONS.md
│   ├── CI_Modelado_Embeddings.ipynb
│   ├── CI_Modelado_Reconstruccion_Embeddings.ipynb
│   ├── CI_Analisis_Exploratorio_Embeddings.ipynb
│   └── CI_Modelo_Embeddings.ipynb
│
├── modelo_mixto/
│   ├── entradas/              # Datasets estructurado + embeddings + splits
│   ├── salidas/               # Modelo multimodal, métricas, visualizaciones
│   ├── INSTRUCTIONS.md
│   └── CI_Modelo_Mixto.ipynb
│
└── README.md                  # Este archivo
```

**Nota:** Cada subcarpeta contiene su propio archivo `INSTRUCTIONS.md` con detalles específicos de ejecución, entradas/salidas y consideraciones técnicas.

---

## Pipeline Completo

### Fase 1: Preprocesamiento

**Carpeta:** `preprocesamiento/`

**Propósito:** Transformar datos crudos de MIMIC-III en datasets listos para modelado, tanto para variables estructuradas como notas clínicas.

**Notebooks:**
1. **Datos estructurados:** Genera dataset tabular con 928 variables agregadas por ventanas temporales de 1 hora
2. **Notas clínicas:** Filtra, concatena cronológicamente y preprocesa NOTEEVENTS según categorías relevantes y ventana temporal de 48h
3. **Análisis descriptivo:** Caracteriza cohortes resultantes y valida calidad de datos

**Salidas clave:**
- `dataset_final_struct_CI.csv` (25,965 estancias × 930 columnas)
- `filtered_final_dataset.csv` (23,667 estancias con notas válidas)
- `icustay_ids_CI.csv` (lista de IDs incluidos)

---

### Fase 2: Modelo Estructurado (Baseline)

**Carpeta:** `modelo_estructurado/`

**Propósito:** Establecer baseline de comparación utilizando únicamente variables estructuradas (signos vitales, laboratorios, estados de soporte).

**Notebooks:**
1. **Separación de splits:** División estratificada 80/10/10 a nivel paciente (prevención data leakage temporal)
2. **Análisis exploratorio:** Caracterización de datos faltantes (64.5% promedio), patrones temporales, comparación con trabajo guía
3. **Modelado:** XGBoost con manejo nativo de valores faltantes, early stopping, evaluación completa

**Salidas clave:**
- Splits validados: `train_ids.csv`, `val_ids.csv`, `test_ids.csv`
- Modelo entrenado: `xgboost_model_structured.json`
- Métricas baseline: AUROC, AUPRC, Precision, Recall, F1

---

### Fase 3: Modelo No Estructurado (Embeddings)

**Carpeta:** `modelo_no_estructurado/`

**Propósito:** Evaluar capacidad predictiva de información textual procesada mediante Transformers de última generación.

**Notebooks:**
1. **Generación de embeddings:** text-embedding-3-large de OpenAI (3,072 dimensiones), procesamiento por fragmentos, checkpointing automático
2. **Reconstrucción:** Consolidación de archivos .npz en dataset único con validación de integridad
3. **Análisis exploratorio:** PCA, t-SNE, métricas de separabilidad, análisis de correlaciones
4. **Modelado:** Regresión Logística con regularización L2 (grid search) y XGBoost como comparativa

**Salidas clave:**
- Embeddings consolidados: `final_embeddings_dataset.csv` (23,667 × 3,074 columnas)
- Pipeline entrenado: Normalización L2 + Regresión Logística (C=4.0)
- Métricas de embeddings: AUROC, AUPRC, análisis de separabilidad

---

### Fase 4: Modelo Mixto (Multimodal)

**Carpeta:** `modelo_mixto/`

**Propósito:** Implementar modelo final que integra información estructurada y no estructurada para evaluar validación de hipótesis.

**Notebook:**
1. **Modelado multimodal:** PCA sobre embeddings (3,072 → 256 dim), concatenación con variables estructuradas, XGBoost optimizado con early stopping

**Estrategia de integración:**
- Reducción dimensional de embeddings (solo ajustado en train)
- Concatenación horizontal: 928 variables estructuradas + 256 componentes PCA
- Clasificador: XGBoost con early stopping basado en AUPRC

**Salidas clave:**
- Modelo mixto: `mixed_xgb.json`
- Artefactos: `emb_scaler.joblib`, `emb_pca.joblib`
- Métricas finales: AUROC, AUPRC, curvas ROC/PR, calibración, feature importance
- Umbrales operativos: t* (F1 máximo), t (Recall ≥ 0.90)

---

## Flujo de Ejecución

```
┌─────────────────────────────────────────────────────────────────┐
│                    PREPROCESAMIENTO                              │
│  ┌────────────────────┐         ┌─────────────────────┐         │
│  │ Datos Estructurados│         │  Notas Clínicas     │         │
│  │    (928 vars)      │         │  (NOTEEVENTS)       │         │
│  └─────────┬──────────┘         └──────────┬──────────┘         │
│            │                               │                     │
│            └───────────┬───────────────────┘                     │
│                        │                                         │
│                        ▼                                         │
│              Análisis Descriptivo                                │
└─────────────────────────────────────────────────────────────────┘
                         │
         ┌───────────────┼───────────────┐
         │               │               │
         ▼               ▼               ▼
┌────────────────┐ ┌────────────────┐ ┌────────────────┐
│    MODELO      │ │    MODELO      │ │    MODELO      │
│ ESTRUCTURADO   │ │NO ESTRUCTURADO │ │     MIXTO      │
│   (Baseline)   │ │  (Embeddings)  │ │ (Multimodal)   │
├────────────────┤ ├────────────────┤ ├────────────────┤
│1. Separación   │ │1. Generación   │ │1. Integración  │
│   de Splits    │ │   Embeddings   │ │   PCA+Concat   │
│2. EDA          │ │2. Reconstruc.  │ │2. XGBoost      │
│3. XGBoost      │ │3. EDA          │ │   optimizado   │
│                │ │4. LR + XGBoost │ │                │
└────────────────┘ └────────────────┘ └────────────────┘
         │               │               │
         └───────────────┼───────────────┘
                         ▼
              Comparación y Evaluación
          (AUROC, AUPRC, Calibración)
```

---

## Consideraciones Técnicas

### Ventanas Temporales (Preprocesamiento)

- **Observación:** 0-48h desde ingreso UCI
- **Gap:** 0h (sin gap entre observación y predicción)
- **Predicción:** 48-96h desde ingreso UCI
- **Resampleo:** 1 hora (genera 48 ventanas temporales)

### Criterios de Inclusión

**Pacientes incluidos si:**
- Al menos 1 medición válida de creatinina sérica, O
- Al menos 1 medición válida de gasto urinario (6h, 12h, o 24h)
- Presencia de `aki_stage` calculado según criterios KDIGO

### Manejo de Datos Faltantes

- **Modelo estructurado:** XGBoost con manejo nativo (sin imputación)
- **Modelo no estructurado:** Sin valores faltantes (embeddings completos)
- **Modelo mixto:** XGBoost obligatorio por componente estructurado

### Configuración de Embeddings

- **Modelo:** text-embedding-3-large (OpenAI)
- **Dimensiones:** 3,072 por paciente
- **Fragmentación:** Automática para textos >8,191 tokens
- **Consolidación:** Promediado aritmético de fragmentos
- **Costo estimado:** $80-100 USD con créditos académicos

---

## Resultados Principales (Conjunto Test)

⚠️ **Advertencia:** Estos resultados contienen data leakage y no son metodológicamente válidos. Se presentan únicamente con fines de comparación con corridas corregidas.

| Modelo | AUROC | AUPRC | Precisión | Recall | F1 |
|--------|-------|-------|-----------|--------|-----|
| Estructurado | 0.9227 | 0.9691 | 0.9229 | 0.8569 | 0.8887 |
| No Estructurado | 0.8215 | 0.9035 | 0.8072 | 0.8989 | 0.8506 |
| **Mixto** | **0.9325** | **0.9729** | **0.9216** | **0.8638** | **0.8918** |


- Modelo mixto supera baseline estructurado (+0.0098 AUROC)
- Superioridad vs. trabajo de referencia (+0.1115 AUROC en modelo mixto)
- Todas las métricas artificialmente elevadas
---

## Requisitos de Ejecución

### Software
- Python 3.8+
- Jupyter Notebook / Google Colab
- Librerías: `pandas`, `numpy`, `scikit-learn`, `xgboost`, `openai`, `tiktoken`, `matplotlib`, `seaborn`

### Acceso a Datos
- Credenciales válidas de MIMIC-III (PhysioNet)
- API Key de OpenAI (modelo no estructurado)
---

## Orden de Ejecución Completo

1. **Configurar acceso a datos** (ver README principal del repositorio)
2. **Ejecutar `preprocesamiento/`** siguiendo su INSTRUCTIONS.md
3. **Ejecutar `modelo_estructurado/`** siguiendo su INSTRUCTIONS.md
4. **Ejecutar `modelo_no_estructurado/`** siguiendo su INSTRUCTIONS.md (requiere API Key)
5. **Ejecutar `modelo_mixto/`** siguiendo su INSTRUCTIONS.md

**Nota:** Los modelos estructurado y no estructurado pueden ejecutarse en paralelo tras completar el preprocesamiento. El modelo mixto requiere que ambos estén completos.

---

## Referencias

### Trabajo de Referencia Principal

Vagliano, I., Lvova, O., de Schepper, T.P.M. et al. (2022). *Machine learning, clinical notes and knowledge graphs for early prediction of acute kidney injury in the Intensive Care Unit*. Journal of Translational Medicine, 20, 420. [https://doi.org/10.1186/s12967-022-03625-5](https://doi.org/10.1186/s12967-022-03625-5)

### Metodología de Embeddings

OpenAI. (2024). *Text Embeddings API Documentation*. [https://platform.openai.com/docs/guides/embeddings](https://platform.openai.com/docs/guides/embeddings)

---

## Contacto y Soporte

Para preguntas sobre la implementación específica de esta corrida, consultar:
- `INSTRUCTIONS.md` de cada subcarpeta para detalles técnicos
- README principal del repositorio para contexto general del proyecto

Para mejoras  metdológicas rigurosos, consultar `corrida_2/` (corrección de data leakage) y `corrida_3/` (optimización adicional).