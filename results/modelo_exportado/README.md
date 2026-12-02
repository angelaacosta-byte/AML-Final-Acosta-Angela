# Modelo de pronóstico de demanda — LSTM

Pronostica el total de unidades de cada producto para los próximos 7 días de venta, a partir de sus últimos 56 días.

```python
import keras, numpy as np, pandas as pd
modelo = keras.models.load_model("modelo.keras")
prods = pd.read_csv("productos.csv", dtype={"StockCode": str})
# serie: array (n, 56, 6) con las variables de config.json, en ese orden
# indices: columna "indice" de productos.csv para cada fila de serie
pred = modelo.predict({"serie": serie, "producto": indices}).ravel()
unidades_7_dias = pred * prods.set_index("indice").loc[indices, "unidades_promedio_dia"].to_numpy()
```
