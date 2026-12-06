# Airbnb Buenos Aires — Listings (datos públicos)

Parquet crudos de los anuncios de Airbnb de **Buenos Aires, Argentina**, en cuatro
snapshots de **Inside Airbnb**. Este repositorio es **público** para que cualquier
persona pueda leer los datos por URL, sin token ni credenciales.

## Origen y atribución

- **Fuente:** [Inside Airbnb](https://insideairbnb.com/get-the-data/) — ciudad de Buenos Aires.
- Los datos se redistribuyen sin transformaciones, con fines de análisis.
- Al usarlos, citá la fuente: *Inside Airbnb (insideairbnb.com)*.
- Condiciones de uso: las de Inside Airbnb.

## Snapshots

| Snapshot   | URL directa |
|------------|-------------|
| 2025-12-29 | https://raw.githubusercontent.com/nabarca85-png/airbnb_ba_data/main/data/raw/2025-12-29/listings.parquet |
| 2026-03-30 | https://raw.githubusercontent.com/nabarca85-png/airbnb_ba_data/main/data/raw/2026-03-30/listings.parquet |
| 2026-06-29 | https://raw.githubusercontent.com/nabarca85-png/airbnb_ba_data/main/data/raw/2026-06-29/listings.parquet |
| 2026-09-23 | https://raw.githubusercontent.com/nabarca85-png/airbnb_ba_data/main/data/raw/2026-09-23/listings.parquet |

> Las URLs apuntan a la rama `main`. Para una versión inmutable, usá la URL con el
> hash del commit en lugar de `main`.

## Estructura

```
airbnb_ba_data/
├── README.md
├── .gitignore
└── data/raw/
    ├── 2025-12-29/listings.parquet
    ├── 2026-03-30/listings.parquet
    ├── 2026-06-29/listings.parquet
    └── 2026-09-23/listings.parquet
```

## Esquema

- Todas las columnas son **texto** (`string`).
- La última columna es **`snapshot`** e identifica la extracción.
- Convertí tipos explícitamente al analizar (`pd.to_numeric`, `pd.to_datetime`).

## Leer directo desde GitHub con pandas

```python
import pandas as pd

URL = "https://raw.githubusercontent.com/nabarca85-png/airbnb_ba_data/main/data/raw/2025-12-29/listings.parquet"

df = pd.read_parquet(URL)
print(df.shape)
print(df["snapshot"].head())
```

Si `pd.read_parquet(URL)` falla por falta de soporte HTTP, instalá
`fsspec` y `aiohttp`, o usá esta variante con `requests`:

```python
import io

import pandas as pd
import requests

URL = "https://raw.githubusercontent.com/nabarca85-png/airbnb_ba_data/main/data/raw/2025-12-29/listings.parquet"

resp = requests.get(URL, timeout=60)
resp.raise_for_status()
df = pd.read_parquet(io.BytesIO(resp.content))
```

### Leer los cuatro snapshots juntos

```python
import pandas as pd

BASE = "https://raw.githubusercontent.com/nabarca85-png/airbnb_ba_data/main/data/raw"
FECHAS = ["2025-12-29", "2026-03-30", "2026-06-29", "2026-09-23"]

df = pd.concat(
    [pd.read_parquet(f"{BASE}/{f}/listings.parquet") for f in FECHAS],
    ignore_index=True,
)
print(df["snapshot"].value_counts())
```
