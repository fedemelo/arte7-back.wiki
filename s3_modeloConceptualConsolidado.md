# Modelo conceptual consolidado

![Diagrama de clases UML - Arte7](https://user-images.githubusercontent.com/88688814/186793165-ba1a0ea6-c1ba-47c0-b5f0-9e00c3c0a3e6.jpeg)

## Glosario de términos
**Actor**: Clase que modela toda persona que haya actuado en al menos una película. Es una especialización de ***Persona***.

**Director**: Clase que modela toda persona que haya dirigido por lo menos una película. Es una especialización de ***Persona***.

**Género**: Clase que modela las categorías en la que se clasifica una película según su trama, temática y formato.

**Nominación**: Clase que modela todas las nominaciones a algún premio que tenga cualquiera de las películas en la aplicación web. Es una especialización de ***Reconocimiento***.

**Película**: Clase que modela toda película cuya información estará en la aplicación web.

***Persona***: Clase abstracta que modela toda persona que haya trabajado en la realización de una película. Es una generalización de **Actor** y de **Director**.

**Plataforma**: Clase que modela toda plataforma de streaming en la cual se puede ver por lo menos una de las películas de aquellas en la aplicación web.

**Premio**: Clase que modela todos los premios que hayan sido otorgados a cualquiera de las películas en la aplicación web. Es una especialización de ***Reconocimiento***.

***Reconocimiento***: Clase abstracta que modela todos los premios y todas las nominaciones a premio que ha tenido cualquier película de la aplicación web. Es una generalización de **Premio** y de **Nominación**.

## Justificación de las asociaciones más importantes



No tenemos preguntas para el docente. (Aún)