# Trabajo Práctico N°1 - Análisis Exploratorio de Datos (EDA)

Alumno: Facundo Stoisa
Dataset: Películas TMDB

---

## 1. Objetivo del trabajo

El objetivo de este trabajo es realizar un análisis exploratorio de datos (EDA) sobre un dataset de películas extraído de TMDB. A partir de un conjunto de hipótesis planteadas inicialmente, se busca explorar el dataset, identificar patrones, detectar valores atípicos y obtener conclusiones relevantes sobre la industria cinematográfica.

---

## 2. Contexto del dataset

El dataset utilizado es TMDB Movies Dataset 2023, obtenido desde Kaggle:
(https://www.kaggle.com/datasets/asaniczka/tmdb-movies-dataset-2023-930k-movies)

Los datos provienen de TMDB (The Movie Database), una plataforma colaborativa similar a IMDb donde los usuarios cargan información de películas y las puntúan.

- Tamaño original: aproximadamente 1.4 millones de filas y 24 columnas.
- Tamaño utilizado en el análisis: 17 columnas seleccionadas, 305.875 filas después de la limpieza.

---

## 3. Diccionario de datos

### Columnas originales utilizadas

| Columna | Tipo | Descripción |
| id | int | Identificador único de TMDB |
| title | string | Título de la película |
| original_title | string | Título en idioma original |
| vote_average | float | Puntaje promedio asignado por usuarios (0-10) |
| vote_count | int | Cantidad de votos recibidos |
| status | string | Estado (Released, Post Production, etc.) |
| release_date | datetime | Fecha de estreno |
| revenue | float | Recaudación en taquilla (USD) |
| runtime | int | Duración en minutos |
| adult | bool | Indica si es contenido para adultos |
| budget | float | Presupuesto de producción (USD) |
| original_language | string | Idioma original (código ISO) |
| popularity | float | Índice de popularidad calculado por TMDB |
| genres | string | Géneros separados por coma |
| production_companies | string | Compañías productoras |
| production_countries | string | Países de producción |
| spoken_languages | string | Idiomas hablados en la película |

## 4. Metodología aplicada

El análisis se desarrolló siguiendo las etapas que se detallan a continuación:

### Carga y exploración inicial
Se cargaron las 17 columnas relevantes con "pd.read_csv() utilizando "usecols". Se realizó una exploración inicial con "head()", "info()", "describe()", conteo de nulos y duplicados.

### Limpieza de datos
- Se detectaron y eliminaron 389 filas duplicadas con "drop_duplicates()".
- Se identificaron columnas con valores faltantes disfrazados como ceros: "budget", "revenue", "runtime" y "vote_count" tenían cifras 0 que no eran reales sino datos no cargados.
- Se convirtió "release_date" a tipo "datetime" con "pd.to_datetime()".
- Se aplicó un filtrado contextual, conservando solo películas con:
  - status = Released
  - vote_count > 0
  - runtime > 0
  - Fecha de estreno válida

El dataset se redujo de ~1.4M filas a 305.875 filas representativas.

### Nuevas columnas
Se crearon dos columnas nuevas:
- "year": extraída de "release_date.dt.year".
- "decade": calculada con "(year // 10) * 10".

También se procesó la columna "genres" (que venía como string separado por comas) usando "str.split()" y "explode()" para poder analizar películas individuales por género.

### Planteo de hipótesis
Se plantearon 6 hipótesis cubriendo distintos aspectos del dataset: distribución de puntajes, evolución temporal, variables económicas, géneros, duración e idiomas.

### Análisis exploratorio (EDA)
Se generaron las siguientes visualizaciones, organizadas por hipótesis:
- 1 histogramas sobre distribución de puntajes (con filtro de votos).
- 1 gráfico de barras de puntaje promedio por género.
- 1 histograma de cantidad de películas por año.
- 2 scatterplots sobre variables económicas y popularidad.
- 3 gráficos de barras sobre géneros (cantidad, presupuesto mediano, ROI mediano).
- 2 boxplots sobre duración (general y por década).
- 1 scatterplot de duración vs puntaje.
- 1 gráfico de torta de distribución por idioma.
- 1 boxplot de puntaje por idioma.

### Decisiones metodológicas relevantes

- Filtrado contextual: en lugar de eliminar todas las filas con nulos (lo cual reduciría drásticamente el dataset), se aplicaron filtros específicos según la hipótesis a analizar. Por ejemplo, para análisis de rentabilidad solo se consideraron películas con "budget > 0" y "revenue > 0".

- Uso de mediana en lugar de media: para análisis de rentabilidad por género (ROI), se utilizó la mediana porque hay outliers extremos debido a errores de carga en TMDB.

- Filtro por "vote_count >= 50": se aplicó en todos los análisis que involucran "vote_average" para garantizar muestras representativas, dado que películas con pocos votos generan promedios poco confiables.

- Filtro por género con cantidad mínima de películas: para el ROI por género, se exigió al menos 500 películas con datos económicos por género, asegurando representatividad estadística.

---

## 5. Conclusiones y hallazgos relevantes

### Resultado de las hipótesis

H1: Distribución cercana a la normal en los puntajes.
Se confirma parcialmente. La distribución del puntaje se aproxima a una normal centrada en 6.5 cuando se filtran películas con al menos 50 votos. Sin filtro, aparecen picos artificiales en valores enteros generados por películas con muy pocos votos.

H2: La cantidad de películas aumentó con el tiempo.
Se confirma. El crecimiento es exponencial desde principios del siglo XX hasta 2015-2020. La caída posterior se explica por el impacto del COVID-19 y el rezago en la carga de datos en TMDB.

H3: Mayor inversión = mayor rentabilidad.
Se rechaza. Hay correlación positiva entre presupuesto y recaudación, pero no entre presupuesto y rentabilidad porcentual. El género más rentable es Horror, que tiene presupuestos bajos. Géneros como Animation o Action invierten mucho pero su ROI es menor.

H4: Los géneros más producidos son los más rentables.
Se rechaza. Drama es el género con más producciones pero uno de los menos rentables. Horror tiene pocas producciones en comparación pero es el más rentable. Esto evidencia que la industria del cine no opera con criterios puramente económicos.

H5: El puntaje no se relaciona con duración ni popularidad.
Se confirma parcialmente. No hay correlación lineal con popularidad ni con duración. Sin embargo, la duración muestra un patrón no-lineal interesante: las películas muy cortas y muy largas tienden a recibir mejores puntajes que las de duración estándar.

H6: Predominio del inglés no determina calidad.
Se confirma. El inglés domina ampliamente el dataset (gráfico de torta), pero el boxplot de puntaje por idioma revela que las películas en japonés tienen mediana superior (~7.0) a las películas en inglés (~6.3).

### Hallazgos más relevantes

1. Paradoja Drama-Horror: el género más producido del mundo (Drama) es a la vez uno de los menos rentables. Mientras tanto, Horror, con muchas menos producciones, lidera la rentabilidad. La industria responde a lógicas mixtas: prestigio, accesibilidad y formato comercial.

2. Sesgo en los puntajes por baja cantidad de votos: los picos en valores enteros del puntaje promedio no son un fenómeno real sino un artefacto de películas con pocas reseñas. Filtrar por "vote_count >= 50" cambia completamente la forma de la distribución.

3. Relación no-lineal entre duración y puntaje: los extremos de duración (cortometrajes y películas largas) reciben mejores puntajes que las películas de duración estándar.

4. Calidad vs popularidad: una película puede ser muy popular sin ser excepcionalmente bien valorada. No hay correlación clara entre ambas métricas.

5. El idioma con más producciones no es el mejor valorado: el inglés concentra la mayor cantidad de películas, pero las películas en japonés tienen mejores puntajes promedio (por elección selectiva de estas).

---

## Tecnologías utilizadas

- Python 3
- pandas
- numpy
- matplotlib
- seaborn
- Jupyter Notebook (en VS Code)

---