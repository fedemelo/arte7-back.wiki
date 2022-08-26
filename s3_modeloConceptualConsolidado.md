# Modelo conceptual consolidado

![Diagrama de clases UML - Arte7 (1)](https://user-images.githubusercontent.com/88688814/186977308-53b39ee7-14c0-427a-81ef-9230da2e3020.jpeg)

## Glosario de términos
**Actor**: Clase que modela toda persona que haya actuado en al menos una película. Es una especialización de ***Trabajador***.

**Director**: Clase que modela toda persona que haya dirigido por lo menos una película. Es una especialización de ***Trabajador***.

**Género**: Clase que modela las categorías en la que se clasifica una película según su trama, temática y formato.

**Nominación**: Clase que modela todas las nominaciones a algún premio que tenga cualquiera de las películas en la aplicación web. Es una especialización de ***Reconocimiento***.

**Película**: Clase que modela toda película cuya información estará en la aplicación web.

***Trabajador***: Clase abstracta que modela toda persona que haya trabajado en la realización de una película. Es una generalización de **Actor** y de **Director**.

**Plataforma**: Clase que modela toda plataforma de streaming en la cual se puede ver por lo menos una de las películas de aquellas en la aplicación web.

**Premio**: Clase que modela todos los premios que hayan sido otorgados a cualquiera de las películas en la aplicación web. Es una especialización de ***Reconocimiento***.

***Reconocimiento***: Clase abstracta que modela todos los premios y todas las nominaciones a premio que ha tenido cualquier película de la aplicación web. Es una generalización de **Premio** y de **Nominación**.

**Reseña**: Clase que modela un texto realizado por un usuario con longitud no mayor a 1000 caracteres que hace referencia a una película. Viene acompañada de una calificación desde una estrella a cinco estrellas otorgada por el usuario en alusión a la misma película.

**Usuario**: Clase que modela todo usuario que esté registrado en la aplicación web.

