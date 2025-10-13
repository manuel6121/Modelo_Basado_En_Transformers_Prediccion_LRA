# Modelo basado en Transformers para la detección de LRA con notas clínicas de MIMIC-III

Este repositorio contiene la implementación completa del proyecto de investigación sobre predicción temprana de Lesión Renal Aguda (LRA) mediante modelos basados en Transformers, utilizando información no estructurada (notas clínicas) y estructurada (signos vitales, laboratorios) de la base de datos MIMIC-III.

---

## 📋 1. Sobre el Proyecto

La Lesión Renal Aguda (LRA) es una condición crítica en unidades de cuidados intensivos con alta prevalencia y mortalidad. Los criterios diagnósticos actuales (KDIGO) se basan en biomarcadores tardíos como la creatinina sérica y el gasto urinario, limitando la capacidad de intervención temprana.

**Objetivo:** Construir un modelo basado en Transformers que integre información no estructurada (notas clínicas) y estructurada para mejorar la predicción temprana de LRA.

**Hipótesis:** La inclusión de notas clínicas procesadas mediante modelos Transformer mejora la capacidad predictiva en la detección temprana de LRA en comparación con modelos basados únicamente en datos estructurados.

**Estrategia metodológica:** Uso de Transformers como generadores de embeddings + clasificadores externos (XGBoost, Regresión Logística), evitando el fine-tuning completo por limitaciones de recursos computacionales y favoreciendo la reproducibilidad. Se tomo un trabajo de referencia del cual se replico la metodología para obtener un modelo de datos estructurados que posteriormente pueda ser comparado con un modelo de datos no estructurados (notas clínicas) y modelo mixto.

---

## 📁 2. Estructura del Repositorio

Este repositorio documenta tres ejecuciones experimentales independientes. La ejecución inicial constituye el núcleo del proyecto, implementando la comparación directa con el trabajo de referencia y evaluando modelos estructurado, no estructurado (embeddings de Transformers) y mixto. Las ejecuciones 2 y 3 exploran alternativas metodológicas surgidas del análisis crítico de hallazgos encontrados durante la implementación, específicamente: la corrección de data leakage heredado del trabajo guía (ejecución 2) y la optimización de ventanas temporales con balanceo de clases (ejecución 3). Cada ejecución valida consistentemente la hipótesis central del proyecto bajo diferentes condiciones técnicas.


```
.
├── ejecución_inicial/           # Primera implementación (comparación con el trabajo de referencia)
│   ├── preprocesamiento/
│   ├── modelo_estructurado/
│   ├── modelo_no_estructurado/
│   ├── modelo_mixto/
│   └── README.md
│
├── ejecución_2/                 # Ejecución metodológica (eliminación de data leakage)
│   ├── entradas/
│   ├── salidas/
│   ├── 01_*.ipynb
│   ├── 02_*.ipynb
│   └── README.md
│
├── ejecución_3/                 # Optimización (ventanas 12h + balanceo de clases)
│   ├── entradas/
│   ├── salidas/
│   ├── 01_*.ipynb
│   ├── 02_*.ipynb
│   └── README.md
│
└── README.md                  # Este archivo
```

**Nota:** Cada ejecución experimental contiene su propio archivo README con documentación detallada del pipeline específico, justificación metodológica y resultados obtenidos.

---

## 🔧 3. Configuración de Datos

### 3.1. Acceso a MIMIC-III

Para replicar este proyecto es necesario obtener acceso a la base de datos MIMIC-III:

1. **Completar certificación ética:** Curso CITI Program "Data or Specimens Only Research"
2. **Solicitar acceso:** A través de PhysioNet ([https://physionet.org/](https://physionet.org/))
3. **Aceptar Data Use Agreement:** Acuerdo de uso responsable de datos

#### Acceso vía Google BigQuery (Recomendado)

PhysioNet permite exportar MIMIC-III de múltiples formas, su descarga local y su acceso a través de plataformas externas como BigQuery.

Si se utiliza Google BigQuery (`physionet-data.mimiciii_clinical` y `physionet-data.mimiciii_derived`):

**Ventaja principal:** Las tablas derivadas del repositorio MIT (repositorio que se usará en el siguiente paso) ya están disponibles y pre-calculadas en `physionet-data.mimiciii_derived`, incluyendo:
- Tablas KDIGO de estadificación de LRA
- Duraciones de ventilación mecánica y vasopresores
- Variables demográficas y metadatos de UCI

---

### 3.2. Generación de Archivos de Entrada

Los datos de entrada se generan mediante scripts SQL que procesan las tablas de MIMIC-III. Este proceso sigue la metodología del trabajo de referencia:

> Vagliano, I., Lvova, O., de Schepper, T.P.M. et al. *Machine learning, clinical notes and knowledge graphs for early prediction of acute kidney injury in the Intensive Care Unit*. J Transl Med 20, 420 (2022). [https://doi.org/10.1186/s12967-022-03625-5](https://doi.org/10.1186/s12967-022-03625-5)

#### Paso 1: Scripts del Repositorio MIT (Opcional si se usa BigQuery)

**Repositorio:** [https://github.com/MIT-LCP/mimic-code](https://github.com/MIT-LCP/mimic-code)

Si se utiliza una instalación local de PostgreSQL, es necesario ejecutar los siguientes scripts de `mimic-code/mimic-iii/concepts/`:

1. `demographics/icustay_detail.sql`
2. `durations/vasopressor-durations.sql`
3. `durations/ventilation-durations.sql`
4. `fluid-balance/urine-output.sql`
5. `organfailure/kdigo-creatinine.sql`
6. `organfailure/kdigo-stages-48hr.sql`
7. `organfailure/kdigo-stages-7day.sql`
8. `organfailure/kdigo-stages.sql`
9. `organfailure/kdigo-uo.sql`

**Nota:** Si se usa BigQuery, todas estas tablas ya están disponibles en `physionet-data.mimiciii_derived` y **no requieren ejecución manual**.

#### Paso 2: Scripts del Trabajo de Referencia (Obligatorio)

**Repositorio:** [https://github.com/mapo89/continuous-aki-predict](https://github.com/mapo89/continuous-aki-predict)

Los siguientes scripts deben ejecutarse **en orden secuencial** para generar las tablas intermedias y los archivos CSV finales:

**Scripts de preparación (1-6):**

1. `labs.sql` - Tabla pivoteada de valores de laboratorio
2. `vitals.sql` - Tabla pivoteada de signos vitales
3. `sedativedurations.sql` - Duraciones consecutivas de sedación
4. `ventilations_at_kdigo_stages_labs_vitals_charttime.sql` - Estados de ventilación mecánica por tiempo
5. `vasopressor_at_kdigo_stages_labs_vitals_charttime.sql` - Estados de administración de vasopresores
6. `sedatives_at_kdigo_stages_labs_vitals_charttime.sql` - Estados de administración de sedantes

**Script de extracción final (7):**

7. `extract_data.sql` - Genera los archivos CSV finales aplicando criterios de inclusión

Este script produce **5 archivos CSV** con delimitador punto y coma (`;`):



| Archivo | Contenido |
|---------|-----------|
| `kdigo_stages_measured.csv` | Series temporales de AKI stages, creatinina y gasto urinario |
| `icustay_detail-kdigo_stages_measured.csv` | Variables demográficas (edad, género, etnicidad, tipo de admisión) |
| `labs-kdigo_stages_measured.csv` | Valores de laboratorio agregados por charttime |
| `vitals-kdigo_stages_measured.csv` | Signos vitales agregados por charttime |
| `vents-vasopressor-sedatives-kdigo_stages_measured.csv` | Estados binarios de ventilación, vasopresores y sedantes |

---

### 3.3 Archivos Adicionales de MIMIC-III

Además de los archivos CSV generados, el pipeline requiere acceso directo a las tabla **NOTEEVENTS**, **ADMISSIONS** e **ICUSTAYS** de MIMIC-III para procesar las notas clínicas y procesos adicionales.

**Nota importante:** Debido al tamaño de algunos de los CSV generados y de algunas tablas de MIMIC (varios GB), estos archivos **no se incluye en el repositorio**. Debe obtenerse directamente siguiendo los pasos ya explicados.
- **BigQuery:** `physionet-data.mimiciii_notes.noteevents`
- **Descarga local:** A través de PhysioNet tras obtener acceso

**Otros archivos necesarios:**
- Tablas de mapeo y metadatos según los notebooks específicos de cada corrida (ver README de cada corrida para detalles)

---

## 🚀 4. Cómo Usar este Repositorio

### Flujo General

1. **Configurar acceso a MIMIC-III** 
2. **Generar archivos de entrada** ejecutando scripts SQL
3. **Seleccionar una ejecución experimental** según el objetivo:
   - `ejecución_inicial/`: Pipeline original (comparación con el trabajo de referencia)
   - `ejecución_2/`: Corrección metodológica con eliminación de data leakage
   - `ejecución_3/`: Configuración optimizada con ventanas de 12h y balanceo de clases
4. **Seguir el README específico** de la corrida seleccionada para ejecutar el pipeline completo

---

## 📚 5. Referencias

### Trabajo de Referencia Principal

Vagliano, I., Lvova, O., de Schepper, T.P.M. et al. (2022). *Machine learning, clinical notes and knowledge graphs for early prediction of acute kidney injury in the Intensive Care Unit*. Journal of Translational Medicine, 20, 420. [https://doi.org/10.1186/s12967-022-03625-5](https://doi.org/10.1186/s12967-022-03625-5)

### Repositorios Utilizados

- **Repositorio original del trabajo:** [https://bitbucket.org/aumc-kik/ml-cn-kg-4-aki-prediction/src/master/](https://bitbucket.org/aumc-kik/ml-cn-kg-4-aki-prediction/src/master/)
- **Scripts SQL del trabajo:** [https://github.com/mapo89/continuous-aki-predict](https://github.com/mapo89/continuous-aki-predict)
- **Repositorio MIT MIMIC-III:** [https://github.com/MIT-LCP/mimic-code](https://github.com/MIT-LCP/mimic-code)

### Base de Datos

Johnson, A., Pollard, T., & Mark, R. (2016). MIMIC-III Clinical Database (version 1.4). PhysioNet. [https://doi.org/10.13026/C2XW26](https://doi.org/10.13026/C2XW26)

---

## ⚖️ 6. Consideraciones Éticas

Este proyecto utiliza datos de pacientes reales de MIMIC-III. Al replicar o extender este trabajo:

- ✅ Cumplir con todos los requisitos de PhysioNet
- ✅ Mantener la confidencialidad de datos
- ✅ Usar los datos únicamente para investigación
- ✅ No intentar re-identificar pacientes
- ✅ Reportar cualquier problema de seguridad

---

## 📧 7. Contacto

Para preguntas sobre la implementación, metodología o reproducibilidad del proyecto, por favor abrir un issue en este repositorio.