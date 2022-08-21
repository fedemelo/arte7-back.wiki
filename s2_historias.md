> Incluya acá el listado de historias de usuario

## Listado de historias de usuario

| Código | Nombre       | Asignada a   | Revisada por |
| ------ | ------------ | ------------ | ------------ |
| HU_01  | Ver listado de películas | Mariana Ruiz | ...      |
| HU_02  | Consultar información sobre una película | Mariana Ruiz | ...       |
| HU_03  | Información de un actor           | Frank Garcia         | ...          |
| HU_04  | Información de un director           | Juan Cuellar        | ...          |
| HU_05  | Buscar película por título          | Cristian Acuña         | ...          |
| HU_06  | Barra de búsqueda actores y directores            | Frank Garcia         | ...          |
| HU_07  | Conocer películas con participación de actor| Federico Melo | ...          |
| HU_08  | Conocer películas dirigidas por director           | Cristian Acuña         | ...          |
| HU_09  | Ver reseñas           | Juan Diego Ortega         | ...          |
| HU_10  | Calificación por película            | Juan Cuellar         | ...          |
| HU_11  | Filtrar películas por datos de las películas| Federico Melo | ...          |
| HU_12  | Filtrar películas por calidad y popularidad           | Juan Diego Ortega         | ...          |

> Por cada historia de usuario que haya definido en la lista anterior incluya este formato de detalle

| Item                      | Detalle                                       |
| ------------------------- | --------------------------------------------- |
| Código                    | HU_01                                         |
| Nombre                    | Ver listado de películas                                 |
| Descripción               | Como cinéfilo quiero que al entrar a la vista principal de la aplicación pueda ver un listado de películas organizadas por popularidad con el propósito de conocer sugerencias de películas que están en tendencia. La popularidad se entiende como la cantidad de visitas que haya tenido la vista con el detalle sobre la película. |
| Criterios de aceptación   | Al entrar a la página, el usuario debe ver un listado de al menos 5 películas organizadas por popularidad. Por cada película su póster y su nombre en español.|
|                           | Si una película no tiene póster, se debe poner un rectángulo de las mismas dimensiones de los demás poster en su lugar |
|                           | En caso de no haber ninguna película, debe indicarse que hay 0 películas para mostrar. |
|                           | La popularidad se medirá con un contador en las visitas de cada página del detalle de una película. Así, la película más popular es la que haya tenido más visitas en las últimas 24 horas |
| Mockup (Vista principal)                   | ![image](https://user-images.githubusercontent.com/85649102/185771521-183e86f0-5f47-4b4b-a716-01d6b8777836.png)          |
| Revisión criterios INVEST |                                               |
| Independiente                           | La HU se centra en el listado de películas. Es independiente de las demás y no necesita tener implementada otra HU                                  |
| Negociable                            | Los detalles que se muestran de cada película y la forma en que se muestran son negociables. Por ejemplo, si se quiere incluir la calificación o si se quiere mostrar solo el título en el idioma original. Por otro lado, la definición de popularidad también podría estar sujeta a cambios acordes al desarrollo del proyecto                                          |
| Valiosa                            | Esta HU es de las más importantes para la aplicación porque será la primera página que verá el usuario.                                   |
| Estimable                           | Su especificidad hace que sea perfecta para ser desarrollada en el marco de una semana                                   |
| Pequeña                           | La HU tiene límites claros. Su alcance y duranción pueden ser evaluados                                   |
| Testeable                            | La HU se puede probar con facilidad al dar un conjunto de datos de películas que incluyan su popularidad para comprobar su despliegue                                  |

| Item                      | Detalle                                       |
| ------------------------- | --------------------------------------------- |
| Código                    | HU_02                                         |
| Nombre                    | Consultar información sobre una película                                  |
| Descripción               | Como usuario quiero que al dar clic a una película pueda conocer su nombre, su póster, sus géneros, su duración, sus directores, el país, un listado de sus actores principales, la fecha de estreno, sus nominaciones y premios, y enlace al trailer en YouTube. El país de la película se entiende como el país al que pertenece la compañía productora de la misma.   |
| Criterios de aceptación   | El nombre de la película debe estar en español, en el idioma original o en ambos                                    |
|                           | Si la película tiene varios póster, se eligirá uno de ellos.                                    |
|                           | Una pelicula puede tener más de un género y más de un director                                          |
|                           | La duración debe estar en formato hh:mm                                    |
|                           | El nombre del país debe estar escrito en inglés o español                                     |
|                           | En el listado de actores principales pueden aparecer tantos como haya en la película. Además, no es necesario que aparezca una foto de los actores en esta lista                                     |
|                           | Las nominaciones y premios pueden aparecer en la misma lista siempre y cuando se indique para caso si fue un premio o una nominación.                                     |
|                           | Si la película no tiene un enlace al trailer en Youtube se debe informar al usuario de su inexistencia                                     |
| Mockup (Detalle Película)                   | ![image](https://user-images.githubusercontent.com/85649102/185772299-cb8bd74f-409b-4f56-a926-fa5fc0f7e525.png)           |
| Revisión criterios INVEST |                                               |
| Independiente                          | La HU se centra en la información particular de cada película. Es independiente de las demás y no necesita tener implementada otra HU                                  |
| Negociable                            | La forma en que se muestra la información de la película es negociable. Por ejemplo, si se quiere incluir imagenes de los actores o el año en el que se ganó cierto premio                                           |
| Valiosa                            | Esta HU es de la más importante para la aplicación porque será la que le proporcionará información a los usuarios sobre las películas para que las vean.                                   |
| Estimable                           | Su especificidad hace que sea perfecta para ser desarrollada en el marco de una semana                                   |
| Pequeña                           | La HU tiene límites claros. Su alcance y duranción pueden ser evaluados                                   |
| Testeable                            | La HU se puede probar con facilidad a partir de datos específicos de una película, para verificar su despliegue                                  |


| Item                      | Detalle                                       |
| ------------------------- | --------------------------------------------- |
| Código                    | HU_03                                         |
| Nombre                    | Consultar información de un actor                                 |
| Descripción               | Yo como usuario me gustaría que al dar click sobre un actor pueda conocer Nombre, edad, bibliofria y fotografía para conocer más sobre un actor. |
| Criterios de aceptación   |  La información debe ser presentada de manera clara al usuario, con un buen contraste entre texto y fondo, se entiende al campo que pertenece la descripción.                                  |
|                           |  El espacio de información de bibliografia no podra superar un maximo de 250 palabras.                                 |
| Mockup                    | ![Desktop - 1 (3)](https://user-images.githubusercontent.com/69653221/185754911-2036eaa7-822e-4f16-9285-ba382ef44220.png)|
| Mockup (pagina actor)     | ![Desktop - 1](https://user-images.githubusercontent.com/69653221/185813867-a95cf6ca-d338-4c27-bde5-9d5cb17311f5.png)|
| Revisión criterios INVEST |                                               |
| Independiente                           | El HU es independiente pues solo esta enfocado en una funcionalidad en especifico de la aplicación y además este requerimiento aporta bastante valor a las funcionalidades.  |
| Negociable                            |Puede ser negociada a lo largo de la implementación de la aplicación, pues se pueden agregar nuevas formas de desplegar información o se puede simplificar la visualización planteada y la información especificada.                                         |
| Valiosa                            | Esta HU es valiosa pues lo que pretende implementar es una función básica en un catálogo de películas.                                   |
| Estimable                           |HU es estimable pues las funciones de despliegue y la implementación grafica pueden ser tenidas en cuenta en el tiempo requerido para implementarlas en código.                                          |
| Pequeña                           | La HU busca implementar una funcanalidad en especifico sobre uno de los servicios de la app                                |
| Testeable                            | La HU es testeable pues se puede probar con facilidad haciendo click en el nombre del actor y comprobando que los datos requeridos aparezcan en pantalla. |

| Item                      | Detalle                                       |
| ------------------------- | --------------------------------------------- |
| Código                    | HU_04                                         |
| Nombre                    | Información de un director                    |
| Descripción               | Como cinéfilo quiero que al dar click en un director pueda conocer su nombre, su nacionalidad, su fecha de nacimiento,  ver su fotografía y una breve biografía en 280 caracteres o menos. |
| Criterios de aceptación   | Todas las películas mostradas en el catalogo deben tener la opción de clickear el respectivo director,                                   |
|                           | La información debe ser presentada de manera clara al usuario, con un buen contraste entre texto y fondo.                                  |
| Mockup                    | ![image](https://user-images.githubusercontent.com/78111224/185771963-f3c00122-47bb-4467-95a3-ad9e5664c6e6.png)          |
| Mockup (pagina director)                  |![image](https://user-images.githubusercontent.com/78111224/185771976-6a121206-85b6-490f-bacc-f5e913b84079.png)|
| Revisión criterios INVEST ||
||  Es `Independiente` debido a que en ninguna otra HU es posible ver información detallada de los directores. |
| |  Es `Negociable` puesto que el lugar de ubicación de cada uno de los datos y la foto se puede poner en el lugar que mejor convenga.|
| | `Valiosa` Esta HU tiene gran importancia en tanto que da a esta página la ventaja de que un cinéfilo puede verdaderamente averiguar más acerca de un director en especifico.|
| |  `Estimable` La HU es estimable porque su especificidad hace que sea perfecta para ser desarrollada en el marco de una semana. |
| |  `Pequeña` La HU tiene un propósito claro y se enfoca únicamente en un director a la vez.|
| |  `Testeable` La HU se puede probar con facilidad haciendo clic en el nombre del director y comprobando que los datos necesarios aparezcan en pantalla. |

| Item                      | Detalle                                       |
| ------------------------- | --------------------------------------------- |
| Código                    | HU_05                                         |
| Nombre                    | Buscar película por título                                 |
| Descripción               | Como usuario quiero que la aplicación tenga una barra de búsqueda en la que pueda buscar películas para poder conocer la información de una película de la que tenga curiosidad.  |
| Criterios de aceptación   | Se muestran todas las películas que contengan la palabra buscada en su nombre |                                 
|                           | -	Después de la búsqueda el usuario puede hacer click sobre la película de la cual desee conocer más información sobre la película|                                  |
|                           | -	Las películas se mostrarán con su póster |
| Mockup                    | ![image](https://user-images.githubusercontent.com/98497136/185773442-1066dafb-9acb-4904-9ff5-c753146a0876.png) |
| Revisión criterios INVEST |                                               |
|Independiente:| Esta historia de usuario no interfiere con ninguna otra historia de usuario |
|Negociable: |Será negociable que tanta información de la película se mostrará al mostrar los resultados de la búsqueda, por ejemplo si solo se mostrará el nombre de la película, o si también se mostrarán la duración, el director, el género o demás detalles de la película que pudieran ser relevantes. También podrá ser negociable el nivel de filtros aplicables a esta selección, es decir que si se podrán filtrar películas por género, duración, etc. en el listado de películas encontradas.|
|Valioso: |Debido a que la página está dirigida a personas amantes del cine y consideramos que es valioso para un amante del cine buscar una película en específico para observar su información|
|Estimable:| Se estima que se puede lograr esta historia de usuario en una semana|
|Pequeña:| Esta historia de usuario no requiere un gran número de líneas de código ni se vería afectada por demoras en otros aspectos de desarrollo por lo que consideramos que la tarea es pequeña.|
|Testeable:| Se puede testear buscando nombres de películas y comprobando si efectivamente se muestran las películas buscadas|


| Item                      | Detalle                                       |
| ------------------------- | --------------------------------------------- |
| Código                    | HU_06                                         |
| Nombre                    | Barra de búsqueda actores y directores                                  |
| Descripción               | Yo como usuario quiero poder disponer de una  barra de búsqueda que me permita consultar actores y directores por su nombre para acceder fácilmente a su información. |
| Criterios de aceptación   | Disponer de la barra de búsqueda en la interfaz de usuario.                                    |
|                           | La interfaz de usuario debe poder arrojar resultados que concuerden con los parámetros de búsqueda, nombre.  |
|                           | Los resultados de busqueda deberan ser presentados en orden alfabetico. |
|                           | Al dar click sobre una de las imagenes de los actores debe redirigirme a la paginade actor. |
|                           |  En caso de que no se encuentren coincidencias con el nombre de actor introducido la pagina debera dar un mensaje claro de errror al usuario.                                 |                            
| Mockup                    |![Desktop - 1 (2)](https://user-images.githubusercontent.com/69653221/185753586-df42227a-3025-4c26-b51a-5768b8fd0fac.png)|
| Revisión criterios INVEST |                                               |
| Independiente                           | El Mockup se puede entender fácilmente y la idea de barra de búsqueda es bastante intuitiva. |
| Negociable                            |Puede ser negociada a lo largo de la implementación de la aplicación, pues se pueden agregar nuevas cosas o se puede simplificar la visualización planteada.                                          |
| Valiosa                            | Esta HU es valiosa pues lo que pretende implementar es una función básica en un catálogo de películas.                                   |
| Estimable                           |HU es estimable pues las funciones de búsquedas pueden ser tenidas en cuenta en el tiempo requerido para implementarlas en codigo, se espera que no se tarde más de una semana en implementarse el filtro y otra semana en implementar lan interfaz gráfica.                                          |
| Pequeña                           | La HU tiene unos objetivos específicos y no pretende agregar condiciones a otros requisitos.                                |
| Testeable                            | La HU es testeable pues es posible hacer pruebas de busquedas con actores que se encuentren en el catalogo y de acuerdo a esas pruebas determinar si la implementacion es correcta. |

| Item                      | Detalle                                       |
| ------------------------- | --------------------------------------------- |
| Código                    | HU_07                                         |
| Nombre                    | Conocer películas con participación de actor                             |
| Descripción               | Como cinéfilo quiero que al dar clic sobre la fotografía de un actor se despliegue el listado de películas en las que ha actuado para así poder ver su desarrollo actoral. |
| Criterios de aceptación   | En la página en la que se muestra la información del autor debe haber una fotografía en la parte superior derecha a la cual se pueda hacer click.  |
|| Hacer click en la imagen del actor debe llevar a un listado de películas con un formato similar al de la vista principal.|
||En el listado de películas presentado deben exhibirse todas las películas que están en la base de datos de la página en las que el actor ha tenido alguna participación.|
||No deben encontrarse en el listado películas en las que el actor no haya tenido participación directa, es decir, tiempo en pantalla (o, en las películas animadas, voz).|
||Debe informar al usuario de qué actor son las películas que están listadas mediante un bloque de texto.| 
||El usuario debe tener la posibilidad de regresar a la pantalla anterior a esta, en donde estaba la fotografía del actor.|
||La interfaz gráfica de la página debe ser capaz de adaptarse al tamaño del dispositivo en el que se encuentra y de ajustarse al tamaño de la ventana si el usuario lo modifica.|
| Mockup (página actor)|![PeliculasDeAutor (2)](https://user-images.githubusercontent.com/88688814/185768795-bc194239-590c-4a8f-816a-ad06776638b4.png)|
| Mockup (lista de películas)|![PeliculasDeAutor](https://user-images.githubusercontent.com/88688814/185768575-9984e67a-a81f-40b6-9449-5571e3a9b39d.png)|
| Revisión criterios INVEST ||
| `Independiente`| Si bien esta historia de usuario depende de la página en la que se muestra la información del autor, una vez se hace clic en la fotografía y se entra a la vista de películas con participación del actor, esta historia usuarios independiente de cualquier otra. Por ende, su acoplamiento no es muy grande y no es problemático. |
| `Negociable`| La historia de usuario es negociable en dos sentidos: Primero, se puede cambiar la forma de acceso a la vista de películas de un actor, por ejemplo en lugar de hacer clic a la imagen presionar un botón; segundo, se puede modificar la forma en la que se muestran las películas, por ejemplo como una lista de nombres, como una lista de sólo los pósters de la película, o como una lista con ambas.|
| `Valiosa`| Esta historia de usuario tiene gran importancia en tanto que da a esta página la ventaja de que un cinéfilo puede verdaderamente explorar la trayectoria de un actor y su trabajo.|
| `Estimable`| La historia de usuario es estimable en tanto que se sabe que se deben agrupar todas las películas en las que ha participado cada actor y desplegarlas. Se estima su desarrollo para 4 días.|
| `Pequeña`| La historia de usuario tiene un propósito claro y se enfoca únicamente en un actor a la vez.|
| `Testeable`| La historia de usuario se puede probar con facilidad haciendo clic en la imagen de un actor y comprobando que todas las películas que allí aparecen cuenten con su directa participación. Además de eso, se puede revisar la base datos de películas para comprobar que ninguna película que tenga participación de dicho autor se omitió del listado. |


| Item                      | Detalle                                       |
| ------------------------- | --------------------------------------------- |
| Código                    | HU_08                                         |
| Nombre                    | Conocer películas dirigidas por director                              |
| Descripción               | Como usuario quiero que al dar clic sobre la fotografía de un director se despliegue el listado de películas que ha dirigido, para encontrar películas dirigidas por el director|
| Criterios de aceptación   | Se muestran todas las películas que el director ha dirigido después de hacer clic sobre un director específico|                                   |
|                           | -	Después de la búsqueda el usuario puede hacer click sobre la película de la cual desee conocer mas información sobre la película|                                    |
|                           |-	Las películas se mostrarán con su póster |
| Mockup    |![image](https://user-images.githubusercontent.com/78111224/185774589-90e5c0ab-5b85-49fc-b3a2-3c893c6df5ec.png)|
| Revisión criterios INVEST |                                                  |
|Independiente:| Esta historia de usuario no interfiere con ninguna otra historia de usuario |
|Negociable:| Será negociable que tanta información de la película se mostrará al mostrar los resultados de la búsqueda, por ejemplo si solo se mostrará el nombre de la película, o si también se mostrarán la duración, el director, el género o demás detalles de la película que pudieran ser relevantes. También podrá ser negociable el nivel de filtros aplicables a esta selección, es decir que si se podrán filtrar películas por género, duración, etc. en el listado de películas encontradas.|
|Valioso:| Debido a que la página está dirigida a personas amantes del cine y consideramos que es valioso para un amante del cine buscar una las películas de un director determinado|
|Estimable:| Se estima que se puede lograr esta historia de usuario en una semana|
|Pequeña:| Esta historia de usuario no requiere un gran número de líneas de código ni se vería afectada por demoras en otros aspectos de desarrollo por lo que consideramos que la tarea es pequeña.|
|Testeable:| Se puede testear haciendo click sobre los directores y se deberán desplegar las películas dirigidas por el director|


| Item                      | Detalle                                       |
| ------------------------- | --------------------------------------------- |
| Código                    | HU_09                                         |
| Nombre                    | Ver reseñas                                   |
| Descripción               | Como cinéfilo quiero poder ver los comentarios de otros cinéfilos sobre una película, en forma de reseñas de máximo 1000 caracteres, para poder hacerme una idea de cómo es la película |
| Criterios de aceptación   | - Mostrar la portada de la pelicula que se esta reseñando                                  |
|                           | - La reseñas deben tener un límite de 1000 caracteres                                   |
| Mockup                    |![Desktop - 1 (1)](https://user-images.githubusercontent.com/69549283/185771010-34c0d9a7-4238-4f4a-bcb3-6e4bebcd1c87.png)|
| Revisión criterios INVEST |                                               |
| Independiente | Esta HU no requiere información de alguna otra HU, ya que se concentra netamente en las opiniones sobre una película especifica.|              | Negociable | En el MockUp se proporciona una posible vista de como resulta la pestaña de “reseñas”. Ahora bien, se puede negociar con el cliente dicha vista|
| Valioso | Al estar indeciso ante una película no conocida, es fundamental informarse y leer un par de criticas antes para saber si realmente vale la pena, a criterio personal, ver la película. Siempre es útil leer opiniones de personas, ya sean expertas o amateur, que saben de lo que hablan|
| Estimable| Se considera que esta HU, dependiendo con las negociaciones con el cliente, es de mediano desarrollo. Se estima que en una semana estaría listo|
| Pequeña | La HU esta bien definida y se puede delimitar su tiempo de elaboración.|
| Testeable |La forma de probar esta HU es desplegando la pestaña de reseñas y comprobar que la película tenga reseñas escritas (en caso de que no tenga, simplemente saldrá en blanco)

| Item                      | Detalle                                       |
| ------------------------- | --------------------------------------------- |
| Código                    | HU_10                                         |
| Nombre                    | Calificación de la película                                  |
| Descripción               | Como cinéfilo quiero poder ver la calificación de una película en un rango desde 1 estrella hasta 5 estrellas, para poder conocer la opinión sobre la película.  |
| Criterios de aceptación   | La visibilidad de la calificación debe estar a simple vista justo debajo de la caratula de la misma.                                    |
| Mockup                    | ![image](https://user-images.githubusercontent.com/78111224/185772152-47f2c38e-e2d2-4a2d-a87e-1e936df34dc5.png)          |
| Revisión criterios INVEST ||
||  Es `Independiente` debido a que en ninguna otra HU hace referencia a la cantidad de estrellas de la película. |
| |  Es `Negociable` puesto que  la manera en que se presenta la calificación es completamente modificable.|
| | `Valiosa` Esta HU tiene gran importancia debido a que permite al cinéfilo verificar la calidad de la película según el publico antes de verla.|
| |   La HU es `Estimable` porque su especificidad hace que sea perfecta para ser desarrollada en el marco de una semana. |
| |  `Pequeña` La HU tiene un propósito claro y se enfoca únicamente en mostrar la calificación de cada una de las películas.|
| |  `Testeable` La HU se puede probar con facilidad  debido a que tiene que estar presente en la pagina de todas las películas. |

| Item                      | Detalle                                       |
| ------------------------- | --------------------------------------------- |
| Código                    | HU_11                                         |
| Nombre                    |Filtrar películas por sus datos|
| Descripción               |Como cinéfilo quiero poder filtrar las películas de acuerdo a criterios como la fecha de estreno, el género, las disponibles en determinada plataforma de streaming ara poder encontrar las películas con facilidad.|
| Criterios de aceptación| En la vista principal de la aplicación, en la parte superior izquierda, debe haber la posibilidad de abrir un menú en el que aparezcan filtros.|
|| Los filtros por datos disponibles son: filtrar por fecha de estreno, filtrar por género, filtrar por plataforma de streaming.|
|| Al dar clic en filtrar por fecha de estreno se despliega un mensaje que informa que se mostrarán únicamente las películas cuya fecha este no sea posterior a la ingresada, y se permite ingresar una fecha.|
|| Al dar clic en filtrar por género, se muestra una lista de géneros que se pueden marcar para aplicar el filtro.|
|| Al dar clic en filtrar por plataforma de streaming, se muestra una lista de plataformas de streaming que se pueden marcar para aplicar el filtro.|
|| Los filtros no son excluyentes entre sí, se pueden marcar múltiples filtros a la vez.|
||La interfaz gráfica de la página debe ser capaz de adaptarse al tamaño del dispositivo en el que se encuentra y de ajustarse al tamaño de la ventana si el usuario lo modifica.|
|Mockup|![Filtros](https://user-images.githubusercontent.com/88688814/185770642-d68dee9c-ace3-48aa-91ef-ad3b1626c473.png)|
| Revisión criterios INVEST ||
| `Independiente`| La historia de usuario requiere que exista la lista de películas, pero más allá de eso su nivel de acoplamiento es bajo, por lo que no es problemático. |
| `Negociable`| La historia de usuario es negociable en tanto que los filtros que se tienen en la página pueden ser modificados, tanto se pueden añadir filtros como se pueden remover. Adicionalmente, se puede negociar añadir filtros a otras vistas de la página. |
| `Valiosa`| Esta historia de usuario es valiosa en tanto que permite a los usuarios de la aplicación encontrar las películas con mayor facilidad. Por ejemplo, sirve a un usuario para encontrar una película de la que no conoce el nombre a partir de su género y de qué tan reciente es.  |
| `Estimable`| La historia de usuario es estimable. Debido a que se deben aplicar múltiples filtros, que deben modificar el listado de películas que se muestra se estima el desarrollo de esta historia de usuario para una semana. |
| `Pequeña`| la historia de usuario es pequeña en tanto que se enfoca únicamente en filtros por datos. Otros tipos de filtros como aquellos que son por popularidad y otras funcionalidades de búsqueda de películas se abarcan en otras historias de usuario. |
| `Testeable`| la historia de usuario se puede probar haciendo uso de la funcionalidad y comprobando que después de la aplicación de cada filtro ninguna película de las que se muestra transgrede las opciones aplicadas por el usuario en el filtro.|


| Item                      | Detalle                                       |
| ------------------------- | --------------------------------------------- |
| Código                    | HU_12                                         |
| Nombre                    | Filtrar películas por calidad y popularidad                                  |
| Descripción               | Como cinéfilo quiero poder filtrar las películas con base en las mejor calificadas por los demás cinéfilos, por las más premiadas en número total de premios y por popularidad para poder determinar qué película ver con base en la opinión general |
| Criterios de aceptación   | Se filtran las películas de mejor calidad entre en rango de 0 a 5 estrellas                                   |
|                           | Se filaran las películas más populares ordenandolas de mayor a menor cantidad de reseñas                             |
|                           | Se filtran las películas más premiadas dependiendo la cantidad de nominaciones de dicha película (se usarán los premios más destacados de la industria, a saber los Oscar y Globos de Oro )                                  |
| Mockup                    | ![Frame 1 (2)](https://user-images.githubusercontent.com/69549283/185778377-f488f42a-985d-4e8d-a9f4-0c00e7f7e207.png)|
| Revisión criterios INVEST |                                               |
|Independiene|Esta HU no requiere información de alguna otra HU. Aunque la acción de filtrar ya este dentro del programa, los parámetros son diferentes|
|Negociable|En el MockUp se proporciona una posible vista de como son los filtros y de cómo faltar. Se puede negociar con el cliente como quiere que funcionen finalmente los filtros|
|Valioso|Un cinéfilo puede rápidamente decantarse por las opciones que, según la opinión, son las mejores. Usando estos filtros el usuario tiene una experiencia más efectiva y ordenada de lo que quiere consultar, para luego ver|
|Estimable|Se considera que esta HU, dependiendo con las negociaciones con el cliente, es de desarrollo complejo, puesto que se tienen que ejecutar 3 filtros (o menos, dependiendo de las negociaciones). Se estima un tiempo de 12 días.|
|Pequeña|La HU esta bien definida y se puede estimar su tiempo de elaboración. |
|Testeable|La forma de probar esta HU es haciendo clic sobre algún cuadro frente a los filtros, para que así muestre las películas con las condiciones dadas por el usuario|
