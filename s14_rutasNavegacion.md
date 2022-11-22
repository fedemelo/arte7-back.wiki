Se incluye el diseño grupal, consolidado, de la página principal hecho en Figma:

<img width="960" alt="image" src="https://user-images.githubusercontent.com/88688814/206166350-2b8af1e4-6ab2-4597-be52-6c84ef9cf55f.png">

A continuación se muestra el funcionamiento de las rutas de navegación:
![Final](https://user-images.githubusercontent.com/88688814/202956809-a43ba7df-e77a-4513-ade8-ad1ceccfc00e.gif)

Esa página principal ya contempla:

<ol>
  <li>La navegación:</li>
    <ol type="a">
      <li>Los conceptos principales de la aplicación que están siempre disponibles para el usuario son:</li>
        <ol type="i">
          <li>Un menú principal superior que permite acceder a la página principal, a la vista de películas, a la de actores y a la de directores.</li>
          <li>Un menú lateral expandible que permite colocar filtros sobre las películas.</li>
        </ol>
      <li>Cuando el usuario selecciona uno de los botones del menú principal superior, se cambia el contenido en pantalla. </li>
    </ol><br>
  <li>El despliegue de la información:</li>
    <ol type="a">
      <li>Lo primero que ven los usuarios que ingresan a la aplicación es la vista principal, de la que hay imágenes arriba. Se muestra mediante el despliegue del componente vista-principal.</li>
      <li>En la página principal se integra la colección de películas, mediante cards de las 5 películas más populares del momento, que incluyen la foto de portada de la película, su título y su calificación.</li>
      <li>El usuario selecciona un detalle del recurso haciendo clic sobre la card del recurso, sobre la foto. Esto es así en la vista principal pero también en los listados de películas, actores y directores. El detalle se muestra reemplazando el contenido en pantalla. </li>
    </ol>
</ol>