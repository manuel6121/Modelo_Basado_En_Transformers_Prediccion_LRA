# MODELO ESTRUCTURADO - COMPARACIÓN INICIAL

## Propósito

Esta carpeta implementa el modelo baseline basado únicamente en variables estructuradas (signos vitales, laboratorios, estados de soporte), estableciendo la referencia de desempeño para evaluar el valor agregado de la información no estructurada.

---

## Notebooks

### 1. `CI_Separación_de_Splits.ipynb`

**Propósito:** Dividir la cohorte en conjuntos de entrenamiento (80%), validación (10%) y prueba (10%) con estratificación por paciente, garantizando que ningún paciente aparezca en múltiples splits.

**Estratificación:** Por `SUBJECT_ID` para prevenir data leakage temporal entre splits.

**Ejecución:** Ejecutar todas las celdas secuencialmente. Ajustar rutas de entrada/salida si es necesario.

---

### 2. `CI_Análisis_Exploratorio_Datos_Estructurados.ipynb`

**Propósito:** Caracterizar la cohorte estructurada mediante análisis exploratorio exhaustivo, identificando patrones de datos faltantes, distribuciones temporales y comparación con el trabajo de referencia.

**Ejecución:** Ejecutar secuencialmente tras generar splits.

---

### 3. `CI_Modelo_Estructurado.ipynb`

**Propósito:** Entrenar modelo XGBoost baseline utilizando únicamente variables estructuradas, estableciendo las métricas de referencia para comparaciones posteriores.

**Algoritmo:** XGBoost con manejo nativo de valores faltantes (sin imputación).

**Ejecución:** Ejecutar tras completar notebooks 1 y 2.

---

## Archivos de Entrada

### Requeridos (carpeta `entradas/`):

**Desde preprocesamiento:**
- `dataset_final_struct_CI.csv` - Dataset estructurado con 928 variables
- `ids_premodel.csv` - IDs de estancias con etiquetas (LABEL)

**Desde MIMIC-III:**
- `ICUSTAYS.csv` - Tabla con mapeo ICUSTAY_ID ↔ SUBJECT_ID

---

## Archivos de Salida

### Generados (carpeta `salidas/`):

**Del notebook 1:**
- `train_ids.csv` - IDs de entrenamiento (80%)
- `val_ids.csv` - IDs de validación (10%)
- `test_ids.csv` - IDs de prueba (10%)
- `df_estructurados_final.csv` - Dataset alineado con splits

**Del notebook 2:**
- Tablas descriptivas de la cohorte
- Análisis de datos faltantes (por variable y ventana temporal)
- Visualizaciones de patrones temporales
- Tabla comparativa con trabajo guía

**Del notebook 3:**
- `xgboost_model_structured.json` - Modelo entrenado
- Métricas de evaluación (AUROC, AUPRC, F1, Precision, Recall) por split
- `model_metadata.json` - Configuración e hiperparámetros
- `feature_list.txt` - Lista de features utilizadas

---

## Orden de Ejecución

```
1. CI_Separación_de_Splits.ipynb
   ↓ (genera train/val/test splits)
2. CI_Análisis_Exploratorio_Datos_Estructurados.ipynb
   ↓ (caracteriza cohorte)
3. CI_Modelo_Estructurado.ipynb
   (entrena baseline XGBoost)
```

---

## Notas Importantes

⚠️ **Prevención de data leakage:** La división de splits se realiza a nivel `SUBJECT_ID` (paciente), no `ICUSTAY_ID` (estancia), garantizando separación temporal estricta entre conjuntos.

📊 **Datos faltantes:** El modelo XGBoost maneja valores faltantes de forma nativa sin requerir imputación, preservando la información temporal inherente a la ausencia de mediciones.

🎯 **Baseline crítico:** Este modelo establece las métricas de referencia (AUROC, AUPRC) que deben ser superadas por los modelos no estructurado y mixto para validar la hipótesis del proyecto.

🔧 **Hiperparámetros:** Se utilizan configuraciones conservadoras con early stopping para evitar sobreajuste, priorizando generalización sobre desempeño en entrenamiento.