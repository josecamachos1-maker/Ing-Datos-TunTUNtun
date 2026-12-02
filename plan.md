Code for this project is at `..\recuperatorio`  or in `..C:\Users\josec\Downloads\recuperatorio\recuperatorio\src\recuperatorio\__init__.py`

## Descripción general

El sitio web `https://blog.howlanders.com/latam/lagos-mas-grandes-de-sudamerica/` tiene información sobre los lagos mas grandes de LATAM 


## Objetivo

- Obtener el nombre y extensión en kilómetros cuadrados en un archivo csv ordenado por el tamaño del lago.



## Diseño top-down

Archivo `src/scraping_demo/__init__.py` con una función `main()` lista para ejecutarse desde la línea de comandos.

Crea las siguientes funciones:

- Carga el diseño html: `load_html(url) -> BeautifulSoup`
- Extraer los datos necesarios para lograr el objetivo: `prepare_data(soup: BeautioulSoup) -> list(dict)`
- Crear csv en base a los datos necesarios: `create_dataframe(list(dict)) -> pl.Dataframe`
- Obtener el nombre y extensión en kilómetros cuadrados en un archivo csv ordenado por el tamaño del lago. `Obtain_name_and_extension(report: pl.Dataframe) -> pl.Dataframe`