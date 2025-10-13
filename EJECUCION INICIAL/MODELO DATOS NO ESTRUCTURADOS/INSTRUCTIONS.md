# MODELO NO ESTRUCTURADO - EJECUCIÓN INICIAL

## Propósito

Esta carpeta implementa el modelo basado únicamente en información no estructurada mediante embeddings de Transformers, utilizando OpenAI text-embedding-3-large para generar representaciones vectoriales de 3,072 dimensiones de las notas clínicas concatenadas de los pacientes.

---

## Notebooks

### 1. `CI_Modelado_Embeddings.ipynb`

**Propósito:** Generar embeddings vectoriales de alta dimensionalidad a partir de notas clínicas utilizando la API de OpenAI (text-embedding-3-large).

**Características:**
- Procesamiento por fragmentos del dataset (control de memoria y estabilidad)
- Sistema de checkpointing automático (retoma desde interrupciones)
- Manejo de fragmentación automática para textos largos (límite 8,191 tokens)
- Consolidación mediante promediado aritmético de embeddings

**Configuración requerida:** API key de OpenAI configurada antes de la ejecución.

**Ejecución:** Ejecutar todas las celdas secuencialmente.

---

### 2. `CI_Modelado_Reconstruccion_Embeddings.ipynb`

**Propósito:** Consolidar múltiples archivos `.npz` generados por fragmentos en un dataset único con embeddings y etiquetas alineadas.

**Validación:** Verificación de integridad cruzada con dataset original para confirmar completitud.

**Ejecución:** Ejecutar tras completar generación de todos los fragmentos (DF1-DF10).

---

### 3. `CI_Analisis_Exploratorio_Embeddings.ipynb`

**Propósito:** Evaluar capacidad de separabilidad de clases mediante análisis exploratorio exhaustivo de los embeddings, incluyendo proyecciones dimensionales, correlaciones y métricas de separabilidad.

**Análisis incluidos:**
- Distribuciones estadísticas de embeddings
- Proyecciones PCA y t-SNE
- Métricas de separabilidad entre clases (LRA vs. No LRA)
- Análisis de correlaciones
- Recomendaciones para selección de clasificadores

**Ejecución:** Ejecutar tras consolidación de embeddings.

---

### 4. `CI_Modelo_Embeddings.ipynb`

**Propósito:** Entrenar y evaluar clasificadores externos (Regresión Logística con regularización L2 y XGBoost) utilizando los embeddings como features para predicción de LRA.

**Modelos evaluados:**
- Regresión Logística con normalización L2 (múltiples configuraciones de C)
- XGBoost (baseline de comparación)

**Grid search:** Optimización de hiperparámetro de regularización (C) basado en validación.

**Ejecución:** Ejecutar tras análisis exploratorio, utilizando splits predefinidos del modelo estructurado.

---

## Archivos de Entrada

### Requeridos (carpeta `entradas/`):

**Desde preprocesamiento:**
- `filtered_final_dataset.csv` - Notas clínicas preprocesadas con ICUSTAY_ID, TEXT_CONCAT, LABEL, TEXT_LENGTH

**Desde modelo estructurado:**
- `train_ids.csv` - IDs de entrenamiento
- `val_ids.csv` - IDs de validación
- `test_ids.csv` - IDs de prueba

---

## Archivos de Salida

### Generados (carpeta `salidas/`):

**Del notebook 1:**
- Archivos `.npz` por fragmento (DF1-DF10) conteniendo:
  - `icustay_ids`: Identificadores de estancias
  - `labels`: Etiquetas de LRA
  - `embeddings`: Arrays de 3,072 dimensiones
- Checkpoints intermedios (automáticos cada 100 filas)

**Del notebook 2:**
- `final_embeddings_dataset.csv` - Dataset consolidado (23,667 × 3,074 columnas)
- `ids_premodel.csv` - ICUSTAY_ID + LABEL para alineación

**Del notebook 3:**
- Visualizaciones (distribuciones, PCA, t-SNE)
- Análisis de correlaciones
- Métricas de separabilidad
- Recomendaciones de modelado

**Del notebook 4:**
- Pipeline entrenado (`.joblib`) con normalización L2 + Regresión Logística
- `metrics_lr_tuned.csv` - Métricas por split (AUROC, AUPRC, F1, Precision, Recall)
- `embedding_columns.csv` - Columnas de embeddings utilizadas
- `model_metadata.json` - Hiperparámetros y configuración

---

## Orden de Ejecución

```
1. CI_Modelado_Embeddings.ipynb
   ↓ (genera DF1-DF10/*.npz)
2. CI_Modelado_Reconstruccion_Embeddings.ipynb
   ↓ (consolida en CSV único)
3. CI_Analisis_Exploratorio_Embeddings.ipynb
   ↓ (caracteriza embeddings)
4. CI_Modelo_Embeddings.ipynb
   (entrena clasificadores)
```

---

## Notas Importantes

⚠️ **API Key requerida:** El notebook 1 requiere API key válida de OpenAI. Se recomienda solicitar acceso al programa de créditos académicos de OpenAI ($500 USD disponibles).

💰 **Costo estimado:** Procesamiento completo de ~23,667 pacientes con text-embedding-3-large tiene un costo aproximado de $80-100 USD con los créditos académicos.

⏱️ **Tiempo de procesamiento:** La generación de embeddings puede tomar varias horas dependiendo de límites de API y tamaño del dataset. El sistema de checkpointing garantiza recuperación ante interrupciones.

📊 **Fragmentación textual:** Textos que exceden 8,191 tokens se dividen automáticamente y sus embeddings se consolidan mediante promediado aritmético, preservando información semántica global.

🔧 **Ventaja sobre estructurado:** Los embeddings no presentan valores faltantes, simplificando el modelado y permitiendo evaluación de algoritmos diversos sin restricciones de imputación.

🎯 **Comparación crítica:** El desempeño de este modelo se compara directamente con el baseline estructurado para evaluar el valor agregado de la información textual procesada por Transformers.