# Pronóstico de demanda semanal con Deep Learning — Online Retail II

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angelaacosta-byte/AML-Final-Acosta-Angela/blob/main/notebooks/final_project.ipynb)

**Capstone Project (TAF)** · Desarrollo y despliegue de un pipeline escalable de Deep Learning para un caso real de negocio
**Autora:** Angela Acosta

Pipeline completo en Google Colab (GPU) que procesa **1,067,371 transacciones** de una tienda online del Reino Unido y entrena redes **LSTM** y **CNN 1D** para pronosticar cuántas unidades venderá cada producto en los próximos 7 días de venta. El objetivo de negocio es decidir cuánto reponer cada semana.

## Resultado principal

El modelo seleccionado, una **LSTM**, reduce el error del pronóstico semanal frente al método simple que usaría la empresa sin modelo (media móvil de 28 días):

| Modelo | WAPE Validation | WAPE Test |
|---|---|---|
| **LSTM (seleccionado)** | **53.4%** | **53.3%** |
| CNN 1D | 53.5% | — |
| MLP | 54.8% | — |
| Media móvil 28 días (referencia) | 60.8% | 58.0% |
| Últimos 7 días (referencia) | 73.5% | 66.8% |

- En Test, la LSTM tiene un **8.0% menos de error** que la media móvil y gana en el **58.3%** de los 611 productos.
- WAPE = error absoluto total ÷ unidades vendidas, sobre el total de 7 días de cada producto.
- Test (oct–dic 2011) se evaluó una sola vez e incluye la temporada navideña.
- El modelo tiende a pronosticar por debajo del total real (sesgo de −10.1% en Test), por lo que en la operación se recomienda sumar un stock de seguridad.

![Comparación de modelos en Validation](figures/validation_comparacion.png)

## Pipeline

| Etapa | Qué hace | Salida |
|---|---|---|
| 1. Ingesta | Toma el ZIP oficial de UCI, registra su SHA-256 y convierte el Excel a Parquet (lectura de ~100 s a 0.5 s) | Parquet en Drive |
| 2. Preprocesamiento | Limpieza con bitácora (1,067,371 → 997,035 transacciones), panel de 611 productos × 604 días, escalado con estadísticas de Train | [`results/bitacora_limpieza.csv`](results/bitacora_limpieza.csv) |
| 3. Entrenamiento acelerado | `tf.data` arma las ventanas al vuelo en GPU; precisión mixta; *early stopping* | Modelos entrenados |
| 4. Evaluación | Partición cronológica; Validation para elegir, Test una sola vez | [`results/`](results/) y [`figures/`](figures/) |
| 5. Almacenamiento | Modelo en formato Keras y SavedModel, con escalas, configuración y métricas | [`results/modelo_exportado/`](results/modelo_exportado/) |

**Decisiones técnicas clave:**
- **Sin fuga de información:** partición por fechas (Train hasta jun-2011, Validation jul–sep 2011, Test oct–dic 2011). La selección de productos y el escalado usan solo Train.
- **Objetivo alineado al negocio:** se pronostica el total semanal con pérdida MAE, coherente con el WAPE. Pronosticar día por día en escala logarítmica mejoraba el error diario, pero empeoraba el total semanal.
- **Modelo global:** un solo modelo para los 611 productos, con un *embedding* por producto.

## Dataset

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) — UCI Machine Learning Repository, licencia CC BY 4.0. Los datos **no se suben** a este repositorio; las instrucciones para obtenerlos están en [`data/README.md`](data/README.md).

> Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D

## Estructura del repositorio

```
notebooks/final_project.ipynb   Notebook principal (pipeline completo, ejecutado en Colab con GPU)
data/README.md                  Fuente, licencia e instrucciones del dataset
results/                        Bitácora de limpieza, métricas de Validation y Test
results/modelo_exportado/       Modelo entrenado (Keras + SavedModel), escalas por producto, configuración
figures/                        Gráficos generados por el notebook
report/                         Informe técnico
requirements.txt                Librerías necesarias
```

## Cómo reproducir

1. Descargar `online_retail_ii.zip` desde la página de UCI (ver [`data/README.md`](data/README.md)) y subirlo a `MyDrive/capstone_retail/raw/` en Google Drive.
2. Abrir el notebook con el botón **Open in Colab**.
3. *Entorno de ejecución → Cambiar tipo de entorno de ejecución → T4 GPU*.
4. *Entorno de ejecución → Ejecutar todas*. El pipeline completo toma unos 4–5 minutos con GPU.

Las cifras pueden variar ligeramente entre ejecuciones por el no determinismo de la GPU; la semilla está fijada en 42.

## Limitaciones

- La serie cubre solo dos años: el modelo vio una sola temporada navideña completa en entrenamiento.
- Se modelan los 611 productos con demanda regular, que concentran el 58.5% de las unidades de Train.
- No hay datos de precios futuros, promociones ni inventario.
