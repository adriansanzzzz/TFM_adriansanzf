# Estudio de la generacion de explicaciones contrafactuales zero-shot en LLMs en la tarea de inferencia del lenguaje natural

Trabajo de Fin de Máster (TFM) — Máster Universitario en Ciencia de Datos  
Universitat Oberta de Catalunya (UOC)  
Autor: Adrián Sanz Fernández

## Estructura del repositorio

```text
├── 01_FA/
│   ├── FA_GPT.ipynb
│   ├── FA_LLAMA.ipynb
│   ├── requirements_gpt.txt
│   ├── requirements_llama.txt
│   └── Results/
├── 02_CF/
│   ├── CF_ZEROSHOT_GPT.ipynb
│   ├── CF_ZEROSHOT_LLAMA.ipynb
│   ├── requirements_gpt.txt
│   ├── requirements_llama.txt
│   └── Results/
└── README.md
```

Los directorios `Results/` contienen los resultados experimentales obtenidos y los registros de las consultas realizadas a los LLMs.

## Entorno de ejecución

Los notebooks están diseñados para ejecutarse en [Google Colab](https://colab.research.google.com/). Se recomienda utilizar un entorno con GPU. Para las ejecuciones de GPT es necesario tener una API KEY de Open AI.

## 01. Atribución de características (FA)

En primera fase se implementa el método de atribución de características propuesto.

- [FA_GPT.ipynb](01_FA/FA_GPT.ipynb): experimentos con GPT-4.1 mini.
- [FA_LLAMA.ipynb](01_FA/FA_LLAMA.ipynb): experimentos con Llama 3.1 8B.

Se utiliza el conjunto de datos [Counterfactually Augmented Data (CAD)](https://github.com/acmi-lab/counterfactually-augmented-data), cuya descarga y preparación se realizan desde los notebooks de esta fase.

## 02. Generación de explicaciones contrafactuales (CF)

En la segunda fase estudia la generación de explicaciones contrafactuales en un escenario *zero-shot*, manteniendo fija la premisa y modificando únicamente la hipótesis para obtener un cambio de clase de *entailment* a *contradiction*.

Se comparan los siguientes métodos:

- **CF-BERT-NLI**: generación guiada por atribuciones de RoBERTa obtenidas mediante LIME.
- **CF-LLM-NLI**: generación guiada por atribuciones de la variante heurística del método propuesto.
- **CF-LLM-NLI-C**: variante anterior que incorpora el historial de clasificación.
- **SCE-Unconstrained, SCE-Rationale y SCE-CoT**: generación de explicaciones contrafactuales autogeneradas por el LLM sin atribuciones externas.

### Orden de ejecución y archivos necesarios

Para reproducir los experimentos desde cero, debe ejecutarse primero el notebook de `01_FA/` correspondiente al modelo elegido. A continuación, deben copiarse los siguientes archivos de resultados al directorio de trabajo del notebook de `02_CF/`:

| Modelo | Archivo de clasificaciones | Archivo de atribuciones heurísticas |
| --- | --- | --- |
| GPT-4.1 mini | `clasificaciones_gpt-4.1-mini.csv` | `a_h_final_95_4_gpt-4.1-mini.jsonl` |
| Llama 3.1 8B | `clasificaciones_llama3.18b.csv` | `a_h_final_100_2_llama3.18b.jsonl` |

Los sufijos `95_4` y `100_2` identifican las configuraciones de umbral de Spearman y paciencia seleccionadas para GPT-4.1 mini y Llama 3.1 8B, respectivamente.

Una vez disponibles, ejecutar el notebook dependiendo el modelo que se requiera evaluar:

- [CF_ZEROSHOT_GPT.ipynb](02_CF/CF_ZEROSHOT_GPT.ipynb).
- [CF_ZEROSHOT_LLAMA.ipynb](02_CF/CF_ZEROSHOT_LLAMA.ipynb).


## Resultados

Los resultados de los experimentos se encuentran en los directorios
`Results/` de cada fase, organizados por modelo de lenguaje.

### 01_FA — Atribución de características

- `hyperparameters/`: resultados de las distintas configuraciones
  de hiperparámetros evaluadas para la variante heurística y
  resultados de referencia de la variante completa.
- `llm_logs/`: registro de las consultas realizadas al LLM durante
  los experimentos.
- `a_*.jsonl`: resultados de las atribuciones de características
  obtenidas mediante los distintos métodos evaluados.
- `clasificaciones_*.csv`: resultados de la clasificación NLI.
- `df_pares.csv`: conjunto de pares utilizados en los experimentos.
- `df_train.csv`: conjunto de datos de entrenamiento.
- `fidelidad_final_*.csv`: resultados de la evaluación de la
  fidelidad de las atribuciones obtenidas.

### 02_CF — Explicaciones contrafactuales

- `llm_logs/`: registro de las consultas realizadas al LLM durante
  la clasificación, generación y evaluación de contrafactuales.
- `a_h_final_*.jsonl`: atribuciones heurísticas obtenidas en la
  primera fase del trabajo.
- `a_LIME_*.jsonl`: atribuciones obtenidas mediante LIME sobre
  RoBERTa-large-MNLI.
- `clasificaciones_*.csv`: resultados de clasificación y selección
  de las instancias utilizadas en los experimentos.
- `contrafactuales_*.csv`: contrafactuales generados para cada
  método y configuración evaluada.
- `evaluacion_contrafactuales_*.csv`: métricas de evaluación
  individuales de los contrafactuales generados.
- `resumen_evaluacion_contrafactuales_*.csv`: resultados agregados
  por método y configuración.
- `ejemplos_representativos_comunes.csv`: ejemplos comunes a ambos
  LLM seleccionados para el análisis cualitativo.
