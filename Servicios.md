# News API

News API es una API que permite acceder a noticias de múltiples fuentes y categorías. Esta nos proporcionara datos actualizados de titulares, artículos, y categorías como deportes, tecnología, política, entre otros. Ocuparemos esta API para dar a conocer mas noticias relacionadas al objetivo de negocio planteado, esto quiere decir que se mostraran mas noticias en la pagina web relacionadas a la agricultura.
* URL de la pagina: https://newsapi.org

# Llamado a la API

El llamado a la **News API** incluye varios parámetros de entrada, el URI de acceso, los verbos HTTP permitidos y los códigos de respuesta posibles.

#### Entradas y salidas

- **Formato de respuesta**: Las respuestas de la API están en formato JSON e incluyen datos como el título de la noticia, la descripción, la URL, la fuente, y la fecha de publicación.

### URL
- **URL Base**: `https://newsapi.org/v2/everything`
- **Ejemplo de URL completo**: `https://newsapi.org/v2/everything?q=technology&from=2024-11-01&sortBy=popularity&search=chile&language=en&apiKey=YOUR_API_KEY`

- **Parámetros**: 
  - `q`: Término de búsqueda.
  - `from`: Fecha desde la cual buscar noticias (formato `YYYY-MM-DD`).
  - `sortBy`: Método de ordenamiento (ej., `popularity`, `relevancy`).
  - `search`: Filtro de noticias con palabra clave (ej. `agriculture`).
  - `language`: Idioma de las noticias (ej., `en` para inglés).
  - `apiKey`: La clave API personal.

### Verbos HTTP
- **GET**: La News API se accede mediante el método `GET`, ya que se trata de obtener datos de noticias.

### Códigos de respuesta