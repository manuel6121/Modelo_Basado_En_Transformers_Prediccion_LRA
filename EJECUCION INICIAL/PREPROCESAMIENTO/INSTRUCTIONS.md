# PREPROCESAMIENTO - EJECUCIÓN INCIAL

## Propósito

Esta carpeta contiene el preprocesamiento completo de datos estructurados y no estructurados de MIMIC-III para la predicción de LRA, generando los datasets base que alimentarán los tres modelos evaluados en el proyecto.

---

## Notebooks

### 1. `CI_Preprocesamiento_datos_estructurados.ipynb`

**Propósito:** Generar dataset tabular con variables estructuradas (signos vitales, laboratorios, estados de soporte) agregadas por ventanas temporales configurables.

**Parámetros configurables:**
- `OBS_WINDOW`: Ventana de observación (default: 48h)
- `GAP_WINDOW`: Gap entre observación y predicción (default: 0h)
- `PRED_WINDOW`: Ventana de predicción (default: 48h)
- `AKI_THRESHOLD`: Estadio mínimo de AKI (default: 1)
- `SAMPLING_INTERVAL`: Intervalo de resampleo (default: 1h)

**Ejecución:** Ejecutar todas las celdas secuencialmente.

---

### 2. `CI_Preprocesamiento_notas_clinicas.ipynb`

**Propósito:** Preprocesar notas clínicas de NOTEEVENTS aplicando filtros temporales y de categoría, generando corpus textual para procesamiento con Transformers.

**Configuración:** Modificar categorías y tiempo máximo en la celda correspondiente si es necesario.

**Ejecución:** Ejecutar todas las celdas secuencialmente **después** del notebook 1.

---

### 3. `CI_Análisis_descriptivo_preprocesamiento.ipynb`

**Propósito:** Caracterizar cohortes resultantes mediante estadísticas descriptivas, distribuciones demográficas y visualizaciones comparativas.

**Ejecución:** Ejecutar tras completar notebooks 1 y 2.

---

## Archivos de Entrada

### Requeridos (carpeta `entradas/`):

**Desde scripts del trabajo de referencia:**
- `kdigo_stages_measured.csv`
- `icustay_detail-kdigo_stages_measured.csv`
- `labs-kdigo_stages_measured.csv`
- `vitals-kdigo_stages_measured.csv`
- `vents-vasopressor-sedatives-kdigo_stages_measured.csv`

**Desde MIMIC-III:**
- `ADMISSIONS.csv`
- `NOTEEVENTS.csv` (⚠️ **no incluido** por tamaño, obtener desde MIMIC-III)
- `ICUSTAYS.csv`

---

## Archivos de Salida

### Generados (carpeta `salidas/`):

**Del notebook 1:**
- `dataset_final_struct_CI.csv` - Dataset estructurado tabular
- `icustay_ids_CI.csv` - IDs de estancias incluidas

**Del notebook 2:**
- `filtered_final_dataset.csv` - Notas clínicas preprocesadas con targets

**Del notebook 3:**
- Estadísticas descriptivas y visualizaciones (tablas y gráficos)

---

## Orden de Ejecución

```
1. CI_Preprocesamiento_datos_estructurados.ipynb
   ↓ (genera icustay_ids_CI.csv)
2. CI_Preprocesamiento_notas_clinicas.ipynb
   ↓ (usa IDs del paso 1)
3. CI_Análisis_descriptivo_preprocesamiento.ipynb
   (usa salidas de 1 y 2)
```

---

## Notas Importantes

📊 **Dependencias:** El notebook 2 **requiere** que el notebook 1 se haya ejecutado exitosamente, ya que utiliza los IDs de estancias generados como filtro.

🔧 **Configuración:** Los parámetros temporales (OBS, GAP, PRED) en el notebook 1 determinan la estructura completa del dataset y deben ajustarse antes de la ejecución si se desea modificar la estrategia temporal.