# Escenario 15 · Rendimiento agrícola

Primera fase del proyecto de Machine Learning de la Universidad del Valle.
El proyecto estudia el rendimiento agrícola en kg/ha. Esta entrega cubre el
análisis exploratorio y prepara los datos para el modelado.

## Dataset

Crop Yield Prediction Dataset reúne observaciones por distrito, año y cultivo
de India entre 1966 y 2017. La variable objetivo es **Yield**, en kg/ha.
La documentación atribuye los datos a ICRISAT, NASA POWER y FAOSTAT y describe
las estimaciones de pH y los valores climáticos completados con normales históricas.
[Repositorio fuente](https://github.com/sid09008mane/crop-yield) ·
[Diccionario, metodología y condiciones de atribución](https://github.com/sid09008mane/crop-yield/blob/main/DATASET_README.md).

1. Abre el [CSV original](https://github.com/sid09008mane/crop-yield/blob/main/crop_yield_dataset.csv)
   y selecciona **Download raw file**.
2. Guárdalo en `data/raw/crop_yield_dataset.csv`.
3. Ejecuta todas las celdas de los dos notebooks en el orden indicado abajo.

El CSV original, la variante con procedencia y los CSV generados están
excluidos de Git.

## Instalación en Windows

Se verificó la ejecución con Python 3.14.3. Desde la raíz del repositorio,
usa PowerShell para preparar el entorno si todavía no existe.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyter lab
```

Si ya tienes las dependencias instaladas en `.venv`, ejecuta solo el último
comando. En VS Code también puedes abrir los notebooks y elegir el kernel de
`.venv`.

## Orden de ejecución

| Notebook | Qué hace |
|---|---|
| [01 · Análisis exploratorio](notebooks/01_EDA.ipynb) | Revisa dimensiones, tipos, nulos, duplicados, distribuciones y correlaciones. |
| [02 · Preprocesamiento](notebooks/02_preprocessing.ipynb) | Normaliza texto, comprueba rangos y genera el CSV limpio y las particiones con semilla 42. |

El EDA verificó **198 369 filas y 15 columnas** (11 numéricas y 4 categóricas),
con cero nulos, textos vacíos y duplicados exactos. La limpieza conservó todas
las filas. El preprocesamiento separó **158 695** filas de entrenamiento y
**39 674** de prueba, aproximadamente 80 % y 20 %. Algunos pares de región
y año aparecen en ambos conjuntos.

El notebook 02 genera `data/processed/crop_yield_clean.csv`,
`data/processed/train.csv` y `data/processed/test.csv`.
