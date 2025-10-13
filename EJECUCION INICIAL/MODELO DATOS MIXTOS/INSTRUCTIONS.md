# MODELO MIXTO - EJECUCIÓN INICIAL

## Propósito

Esta carpeta implementa el modelo final que combina información estructurada (signos vitales, laboratorios, estados de soporte) y no estructurada (embeddings de notas clínicas procesadas por Transformers) para evaluar la hipótesis central del proyecto: si la integración de ambas fuentes de información mejora la capacidad predictiva en la detección temprana de LRA.

---

## Notebook

### `CI_Modelo_Mixto.ipynb`

**Propósito:** Entrenar y evaluar modelo XGBoost que integra 928 variables estructuradas con representaciones reducidas de embeddings (3,072 → 256 dimensiones mediante PCA), estableciendo el desempeño máximo alcanzable mediante combinación multimodal.

**Estrategia de integración:**
- Reducción dimensional: PCA sobre embeddings (solo ajustado en train)
- Concatenación horizontal: Variables estructuradas + embeddings reducidos
- Clasificador: XGBoost con early stopping basado en AUPRC

**Configuración ajustable:**
- Hiperparámetros de XGBoost (max_depth, learning rate, regularización)
- Dimensionalidad PCA (default: 256 componentes)

**Ejecución:** Ejecutar todas las celdas secuencialmente.

---

## Archivos de Entrada

### Requeridos (carpeta `entradas/`):

**Desde modelo estructurado:**
- `df_estructurados_final.csv` - Dataset con 928 variables estructuradas
- `train_ids.csv` - IDs de entrenamiento (80%)
- `val_ids.csv` - IDs de validación (10%)
- `test_ids.csv` - IDs de prueba (10%)

**Desde modelo no estructurado:**
- `final_embeddings_dataset.csv` - Embeddings de 3,072 dimensiones + etiquetas

---

## Archivos de Salida

### Generados (carpeta `salidas/`):

**Modelo y artefactos:**
- `mixed_xgb.json` - Modelo XGBoost entrenado
- `emb_scaler.joblib` - StandardScaler para normalización de embeddings
- `emb_pca.joblib` - Modelo PCA con 256 componentes

**Metadatos:**
- `manifest.json` - Hiperparámetros, mejor iteración, métricas de validación, umbrales operativos (t* para F1 máximo, t para Recall≥0.90)
- `struct_feature_columns.csv` - Columnas de features estructuradas
- `embedding_original_columns.csv` - Columnas de embeddings originales

**Evaluación:**
- Métricas finales en test: AUROC, AUPRC, Precisión, Recall, F1-Score
- Visualizaciones:
  - Curvas ROC y Precision-Recall
  - Matriz de confusión
  - Curva de calibración
  - Feature importance

---

## Orden de Ejecución

```
Prerequisitos:
├── Modelo estructurado completo (df_estructurados_final.csv + splits)
└── Modelo no estructurado completo (final_embeddings_dataset.csv)
    ↓
CI_Modelo_Mixto.ipynb
    (entrena modelo multimodal)
```

---

## Notas Importantes

⚠️ **Dependencias críticas:** Este notebook requiere que **ambos pipelines** (estructurado y no estructurado) se hayan ejecutado completamente antes de proceder.

🔧 **Restricción de clasificador:** XGBoost es obligatorio debido al manejo nativo de valores faltantes en el componente estructurado. La alternativa de imputación se descartó para evitar data leakage.

📉 **Reducción dimensional:** PCA reduce embeddings de 3,072 a 256 dimensiones (ajuste solo en train) para:
- Reducir complejidad computacional
- Mitigar maldición de dimensionalidad
- Mejorar eficiencia de entrenamiento

🎯 **Validación de hipótesis:** Este modelo debe superar tanto al baseline estructurado como al modelo de embeddings para confirmar que la integración multimodal aporta valor predictivo incremental.

📊 **Early stopping:** El entrenamiento utiliza AUPRC en validación como métrica de parada temprana, priorizando desempeño en clase minoritaria (crítico en datasets desbalanceados).

🔍 **Feature importance:** El análisis de importancia de features permite identificar si el modelo prioriza información estructurada, embeddings, o ambas de forma balanceada.

💡 **Umbrales operativos:** El archivo `manifest.json` incluye dos umbrales clave:
- **t*:** Umbral que maximiza F1-Score (balance precision-recall)
- **t:** Umbral que garantiza Recall ≥ 0.90 (alta sensibilidad clínica)