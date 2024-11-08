# News API

* News API es una API que permite acceder a noticias de múltiples fuentes y categorías. Esta nos proporcionara datos actualizados de titulares, artículos, y categorías como deportes, tecnología, política, entre otros. Ocuparemos esta API para dar a conocer mas noticias relacionadas al objetivo de negocio planteado, esto quiere decir que se mostraran mas noticias en la pagina web relacionadas a la agricultura.
* URL de la pagina: https://newsapi.org

# Llamado a la API

El llamado a la **News API** incluye varios parámetros de entrada, el URI de acceso, los verbos HTTP permitidos y los códigos de respuesta posibles.
#### Entradas
- **Parámetros**: Los parámetros comunes incluyen:
  - `q`: Término de búsqueda.
  - `from`: Fecha desde la cual buscar noticias (formato `YYYY-MM-DD`).
  - `sortBy`: Método de ordenamiento (ej., `popularity`, `relevancy`).
  - `language`: Idioma de las noticias (ej., `en` para inglés).
  - `apiKey`: Tu clave API personal.

#### Salida
- **Formato de respuesta**: Las respuestas de la API están en formato JSON e incluyen datos como el título de la noticia, la descripción, la URL, la fuente, y la fecha de publicación.

### URL
- **URL Base**: `https://newsapi.org/v2/everything`
- **Ejemplo de URI completo**: `https://newsapi.org/v2/everything?q=technology&from=2024-11-01&sortBy=popularity&language=en&apiKey=YOUR_API_KEY`

### Verbos HTTP
- **GET**: La News API se accede mediante el método `GET`, ya que se trata de obtener datos de noticias.


# Analisis de Resultado