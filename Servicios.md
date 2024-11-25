se documentaron 3 servicios para la recopilación de información:
 | **API**               | **Caso de Uso Principal**                  | **Ventajas**                                                                                 |
|------------------------|--------------------------------------------|---------------------------------------------------------------------------------------------|
| **MediaStack API**     | Noticias agrícolas y sostenibilidad.      | Amplia cobertura de noticias en tiempo real, personalizable por región e idioma.           |
| **Climate Data Store** | Análisis de impacto climático en agricultura. | Acceso a datos detallados y confiables sobre clima y proyecciones futuras.                 |
| **AMIS API**           | Información de mercados agrícolas globales. | Datos económicos precisos para decisiones de mercado agrícola.                             |

# MediaStack API

## Descripción
MediaStack proporciona noticias en tiempo real y de archivo de múltiples fuentes, en varios idiomas y con categorías específicas como negocios, agricultura, clima, entre otras. Es ideal para enriquecer boletines con contenido reciente y categorizado.
- URL: https://mediastack.com/

## Endpoint Principal
### `GET /v1/news`
**Descripción:** Permite buscar noticias de acuerdo a palabras clave, idiomas, regiones, fuentes, y categorías.

**Parámetros:**
- `access_key`: (obligatorio) Tu clave de API.
- `keywords`: Palabras clave para buscar noticias específicas (ej. "sostenibilidad agrícola").
- `categories`: Categorías a filtrar (ej. "agriculture").
- `languages`: Idiomas de las noticias (ej. "es" para español).
- `countries`: Países de origen de las noticias (ej. "us", "es").
- `limit`: Número máximo de resultados.
- `sort`: Orden de resultados (ej. "popularity", "published_desc").

### Ejemplo de URL Completa
`GET http://api.mediastack.com/v1/news?access_key=YOUR_API_KEY&keywords=agriculture&languages=es&limit=5`

## Respuesta (json):
![repuesta 1](https://github.com/user-attachments/assets/192bb970-b86b-41f9-96fc-5c391007bd3a)

## Código de Respuesta:
- `200 OK`: Solicitud procesada exitosamente.
- `401 Unauthorized`: Clave de API inválida.
- `422 Unprocessable Entity`: Parámetros inválidos.
- `429 Too Many Request`: Límite de solicitudes alcanzado.

# Climate Data Store API (Copernicus)

## Descripción
Copernicus Proporciona acceso a datos climáticos globales, incluyendo temperaturas, precipitaciones, humedad del suelo y proyecciones climáticas. Ideal para incluir análisis y predicciones relacionadas con el cambio climático en boletines agrícolas.
- URL: https://cds.climate.copernicus.eu/

##Endpoint Principal
### `GET /api/v2/resources/{resource_id}`
**Descripción:** Recupera datos de recursos climáticos específicos.

**Parámetros:**
- `resource_id`: (obligatorio) Identificador único del conjunto de datos (ej., “reanalysis-era5-single-levels”).
- `variable`: Variables específicas a obtener (ej., "precipitation", "temperature_2m").
- `time_range`: Rango de tiempo para los datos (ej., “2024-01-01/2024-11-30”).
- `area`: Área geográfica delimitada (ej., coordenadas [lat_min, lon_min, lat_max, lon_max]).
- `format`: Formato del resultado (ej., JSON o CSV).

### Ejemplo de URL Completa
`GET https://cds.climate.copernicus.eu/api/v2/resources/reanalysis-era5-single-levels?variable=temperature_2m&time_range=2024-01-01/2024-11-30&area=50,-10,60,10&format=JSON
`

## Respuesta (json):
![respuesta 2](https://github.com/user-attachments/assets/4a5d6bf8-b75e-418a-b230-835ea5c0c124)

## Código de Respuesta:
- `200 OK`: Datos recuperados exitosamente.
- `400 Bad Request`: Parámetros inválidos.
- `401 Unauthorized`: Clave de API inválida o falta de autenticación.
- `404 Not Found`: Recurso no disponible.

# Agriculture Market Information System (AMIS) API

## Descripción
AMIS proporciona información de mercados agrícolas globales, como precios de alimentos, producción, oferta y demanda. Es útil para boletines sobre comercio agrícola y análisis de mercados.
- URL: http://www.amis-outlook.org/

##Endpoint Principal
### `GET /amis/api/market-outlook`
**Descripción:**  Recupera datos del panorama de mercados agrícolas, como precios, consumo y oferta global.

**Parámetros:**
- `commodity`: Tipo de producto agrícola (ej., “wheat”, “maize”).
- `country`: País o región específica (opcional).
- `time_period`: Rango de fechas (ej., “2024-01:2024-11”).

### Ejemplo de URL Completa
`GET https://amis-outlook.org/amis/api/market-outlook?commodity=wheat&time_period=2024-01:2024-11
`

## Respuesta (json):
![Respuesta 3](https://github.com/user-attachments/assets/79f39d14-59ce-40c7-aa47-f242fcd9beeb)

## Código de Respuesta:
- `200 OK`: Datos recuperados exitosamente.
- `400 Bad Request`: Parámetros inválidos.
- `403 Forbidden`: Acceso denegado.
- `404 Not Found`: Recurso no disponible.
