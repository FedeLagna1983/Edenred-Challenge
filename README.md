# Proyecto Edenred - Automatizacion IMDb

Suite de pruebas en Python para el desafio de Control de Calidad. Cubre flujos UI en IMDb con Playwright y pytest.

## Requisitos

- Python 3.11 o superior.
- Acceso a internet para IMDb y PokeAPI.
- Cuenta de IMDb solo para el escenario que califica una pelicula.

## Instalacion

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m playwright install chromium firefox
```

## Credenciales IMDb

El test que asigna 5 estrellas requiere iniciar sesion. Las credenciales se leen desde variables de entorno y no se guardan en el repositorio.

```powershell
$env:IMDB_EMAIL="tu-correo"
$env:IMDB_PASSWORD="tu-password"
```

Si estas variables no existen, el test marcado como `requires_auth` se omite con un mensaje claro.

## Ejecucion

Por defecto los tests UI abren el navegador visible para facilitar depuracion local.

```powershell
pytest
```

Solo IMDb UI:

```powershell
pytest -m ui
```

Escenarios BDD con behave:

```powershell
behave UI/features
```

BDD en un navegador especifico:

```powershell
behave UI/features -D browser=chromium
behave UI/features -D browser=firefox
```

BDD con navegador visible:

```powershell
behave UI/features -D headed=true
```

Ejecutar en un navegador especifico:

```powershell
pytest -m ui --browser chromium
pytest -m ui --browser firefox
```

Ejecutar headless:

```powershell
pytest -m ui --headless
```

Tambien se puede usar `$env:HEADLESS="true"` si prefieres dejarlo como variable de entorno.

## Organizacion del proyecto

El proyecto esta preparado para escalar por verticales de calidad:

- `API/`: reservado para pruebas de servicios/API.
- `UI/`: pruebas web actuales de IMDb.
- `Performance/`: reservado para pruebas de rendimiento.
- `Mobile/`: reservado para pruebas moviles.

Dentro de `UI/`, la capa `pages/` esta organizada por modulos funcionales del sitio IMDb:

- `UI/pages/Home/`: home de IMDb y entrada a busqueda.
- `UI/pages/Menu/`: navegacion del menu hacia secciones usadas por el challenge.
- `UI/pages/Search/`: resultados y filtros de busqueda de personas.
- `UI/pages/Name/`: perfil de personas, como Nicolas Cage.
- `UI/pages/Charts/`: rankings/listados, como Box Office y Top 250 TV.
- `UI/pages/Title/`: paginas de peliculas/series y acciones sobre titulos.
- `UI/pages/Photos/`: galeria de fotos y filtros de media.
- `UI/pages/Auth/`: login IMDb.
- `UI/pages/base_page.py`: comportamiento comun, como cookies y navegacion por `href`.

Los escenarios ejecutables viven en `UI/tests/test_imdb.py` y componen estos modulos segun el flujo del challenge.

La capa BDD vive en:

- `UI/features/imdb/`: archivos `.feature` escritos en Gherkin.
- `UI/steps/`: step definitions reutilizables en Python.
- `UI/features/steps/`: bridge minimo para que behave descubra los steps sin duplicar logica.

`pytest` se mantiene como suite tecnica rapida y `behave` como suite legible estilo Cucumber.

## Capturas

Las capturas pedidas por el desafio se guardan en `UI/screenshots/` con nombres deterministas:

- `born_yesterday_third_person_<browser>.png`
- `born_40_years_ago_first_description_link_<browser>.png`

Las imagenes generadas no se versionan.

## Escenarios cubiertos

### IMDb

- Buscar Nicolas Cage, abrir su perfil y seleccionar la primera pelicula completada en proximos estrenos.
- Abrir la segunda pelicula de las mas taquilleras y calificarla con 5 estrellas.
- Abrir Breaking Bad desde el Top 250 TV, filtrar fotos de Danny Trejo y abrir la segunda foto.
- Buscar celebridades nacidas ayer, abrir el tercer resultado y tomar captura.
- Buscar celebridades nacidas exactamente hace 40 anos, abrir el primer enlace disponible en la descripcion del primer resultado y tomar captura.

## Notas tecnicas

- IMDb cambia con frecuencia textos, estructura y contenido; los helpers priorizan roles accesibles, enlaces estables y URLs oficiales como respaldo.
- Las fechas se calculan dinamicamente en tiempo de ejecucion.
- Las marcas pytest principales son `ui`, `imdb` y `requires_auth`.
