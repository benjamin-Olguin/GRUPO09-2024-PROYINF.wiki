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
- `429 Too Many Request`s: Límite de solicitudes alcanzado.


### Colaboradores
Los colaboradores tienen un rol intermedio, con acceso ampliado en comparación con los usuarios normales. Estos usuarios pueden **crear nuevos boletines** y, adicionalmente, tienen la capacidad de **editar boletines preexistentes** en la plataforma. Este rol es ideal para usuarios que participan activamente en la generación y mantenimiento de contenido relevante para la comunidad, asegurando que la información esté siempre actualizada y sea de alta calidad.

### Administradores
Los administradores poseen el rol más avanzado y tienen acceso a funciones de gestión de la plataforma. Pueden **cambiar los roles de otros usuarios**, gestionando así los permisos de acceso y capacidades dentro de la aplicación. Los administradores garantizan el buen funcionamiento de la plataforma, manteniendo una estructura organizada y asegurando que cada usuario cuente con los permisos adecuados para sus actividades.
