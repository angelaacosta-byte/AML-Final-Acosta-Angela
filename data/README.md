# Datos: Online Retail II

Los datos **no se suben a este repositorio**. Se descargan de su fuente oficial y el notebook los lee desde Google Drive.

## Fuente

| Campo | Detalle |
|---|---|
| Dataset | Online Retail II |
| URL oficial | https://archive.ics.uci.edu/dataset/502/online+retail+ii |
| Licencia | Creative Commons Attribution 4.0 International (CC BY 4.0) |
| Cita | Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D |
| Archivo | `online_retail_ii.zip` (45.6 MB), que contiene `online_retail_II.xlsx` con dos hojas |
| Tamaño | **1,067,371 registros** y 8 variables (525,461 + 541,910 por hoja); 1,033,036 únicos tras quitar duplicados |
| Periodo | 01/12/2009 – 09/12/2011 |
| Datos personales | No contiene: el cliente aparece solo como un número anónimo |

## Cómo obtenerlo y cargarlo en Colab

1. Descargar el ZIP desde la URL oficial (botón *Download*).
2. En Google Drive, crear la carpeta `MyDrive/capstone_retail/raw/` y subir ahí `online_retail_ii.zip`, sin descomprimir.
3. Ejecutar `notebooks/final_project.ipynb` en Colab. La etapa de ingesta:
   - toma el ZIP de esa carpeta (si no lo encuentra, intenta descargarlo de UCI);
   - registra su hash SHA-256 para verificar que siempre se usan los mismos datos;
   - convierte el Excel a Parquet (`raw/transacciones_raw.parquet`) y lo reutiliza en las siguientes ejecuciones.

## Variables

| Variable | Tipo | Descripción |
|---|---|---|
| Invoice | Nominal | Número de factura; si empieza con "C" es una cancelación |
| StockCode | Nominal | Código del producto (normalmente 5 dígitos) |
| Description | Texto | Nombre del producto |
| Quantity | Entero | Unidades en la línea de factura |
| InvoiceDate | Fecha y hora | Momento de la factura |
| Price | Real | Precio unitario en libras esterlinas |
| Customer ID | Nominal | Identificador anónimo del cliente |
| Country | Nominal | País del cliente |

## Notas de preprocesamiento

El detalle de cada paso está en [`results/bitacora_limpieza.csv`](../results/bitacora_limpieza.csv).

| Paso | Registros restantes | Eliminados |
|---|---|---|
| Registros originales | 1,067,371 | — |
| Sin duplicados exactos (incluye la superposición de las hojas del 1 al 9 de diciembre de 2010) | 1,033,036 | 34,335 |
| Sin cancelaciones, ajustes contables, cantidades ni precios ≤ 0 | 1,007,912 | 25,124 |
| Sin ventas anuladas por una cancelación exacta posterior | 1,001,581 | 6,331 |
| Solo códigos de producto (se quitan envíos, comisiones y ajustes) | 997,035 | 4,546 |

- Las filas sin `Customer ID` (22.7%) **se conservan**: son ventas reales y el pronóstico es por producto.
- Se modelan los 611 productos vendidos en al menos el 40% de los días de Train, que concentran el 58.5% de sus unidades.
