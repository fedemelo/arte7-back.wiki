## Modelo Grupal

| Criterio | Cumple |
| :---------: | :-------: |
|**Modelo grupal**|✔|
|**Video explicativo**|✔|

## Modelos Individuales

| Estudiante | Cumple |
| :---------: | :-------: |
|Federico Melo Barrero|✔|
|Mariana Ruiz Giraldo|✔|
|Juan Esteban Cuellar Argotty|✔|
|Frank Worman García Eslava|✔|
|Juan Diego Ortega Medina|✔|
|Cristian Bernardo Acuña Silva|✔|



### Modelo conceptual de Frank Worman Garcia Eslava
![class-diagram (1)](https://user-images.githubusercontent.com/69653221/186515632-ec852654-ee7f-4fed-9dc6-64197c2556da.jpg)

**Comentarios:**

Recuerda que las relaciones UML deben tener un nombre significativo de la asociación a cada extremo asociado, es decir el "nombre de la relación"; esto ayuda mucho a saber qué significa y recordar después cuáles son las decisiones de diseño que se tomaron. Con respecto a las clases "Actor" y "Director", te recomendaría replantear qué tan necesarias son estas herencias, ya que no tienen ningún atributo adicional a "Persona".

### Modelo conceptual de Federico Melo Barrero
![Arte7 - UML Individual Fede](https://user-images.githubusercontent.com/88688814/186536241-bdecb967-0d6d-4e38-a3f0-2e6f66d2a0e0.jpeg)

**Comentarios:**

Ten cuidado con las clases que heredan por ejemplo de "Persona" y "Premio", dado que no les estás poniendo ningún atributo adicional, con eso, puede que estas herencias estén sobrando o no sean necesarias. El hecho de que la clase "Premio" tenga directamente dos relaciones con "Pelicula" es un poco confuso, podrías tal vez asociar cada una a las clases que heredaron precisamente.

### Modelo conceptual de Mariana Ruiz Giraldo
![Diapositiva1](https://user-images.githubusercontent.com/85649102/186547598-c2716f46-d7aa-40d1-8d5c-298eebabcb00.JPG)

**Comentarios:**

Recuerda que en los modelos UML, las relaciones bidireccionales se representan con una línea sin flechas a ningún extremo, en vez de dos flechas en las dos direcciones. Ten cuidado con las clases que heredan por ejemplo de "Persona" y "Premio", dado que no les estás poniendo ningún atributo adicional, con eso, puede que estas herencias estén sobrando o no sean necesarias. Dado que la clase "Genero" solo tiene un atributo, tal vez sería bueno replantearte cuál sería la función de esta clase o si se podría modelar como un atributo.

### Modelo conceptual de Juan Esteban Cuellar
![image](https://user-images.githubusercontent.com/78111224/186779895-e018b5a0-7eab-44f3-b2af-2cd280933951.png)

**Comentarios:**

Ten cuidado con la presentación del diagrama, digamos las clases "Interface" y "Arte7" creo que las pusiste por error. Recuerda que en UML, las asociaciones que hagas, ya sean unidireccionales o bidireccionales deben llevar una cardinalidad y nombre significativo a cada extremo que se esté asociando, dado que si no se pone, no queda muy claro el porqué de esa asociación. Las clases "Nominación" y "Premio" tienen los mismos atributos, valdría la pena mirar si en realidad son dos clases diferentes, o si es la misma.

### Modelo conceptual de Cristian Acuña
![Screenshot 2022-08-25 173133](https://user-images.githubusercontent.com/98497136/186780139-9269aa0c-dfb8-46fb-93db-3f61afa3ae11.png)

**Comentarios:**

Ten cuidado con la presentación, el diagrama está incompleto y las clases "Director" y "Actor" no son muy dicientes, de igual forma que la clase "ActoresODirectores", las relaciones están superpuestas y eso dificulta la lectura del diagrama.

### Modelo conceptual de Juan Diego Ortega
![class-diagram](https://user-images.githubusercontent.com/69549283/186784342-89eb86bf-f50e-4d1e-be15-7f48ef260909.jpeg)

**Comentarios:**

Ten cuidado con las clases que heredan por ejemplo de "Persona" y "Premio", dado que no les estás poniendo ningún atributo adicional, con eso, puede que estas herencias estén sobrando o no sean necesarias. Tal vez sería bueno considerar otros atributos importantes para las demás clase, ya que la mayoría de atributos lo tiene "Pelicula" y las demás clases no tienen muchos atributos.


