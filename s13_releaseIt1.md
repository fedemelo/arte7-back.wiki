![Final](https://user-images.githubusercontent.com/88688814/202959112-b6475c1a-1822-47b7-8cdf-e6d3edcf044c.gif)

Se incluye a continuación el enlace al _release_ final de la iteración 1

https://github.com/Uniandes-isis2603/ISIS2603_202220_S3_E1_Arte7_Front/releases/tag/0.1.0

Hay que tener en cuenta que antes de poder correr el proyecto es necesario ejecutar los siguientes comandos 
en una nueva terminal de VS Code (abra el directorio del proyecto en VS Code, 
una vez ahí, abra una nueva terminal con Ctrl+J):

1. npm install -g @angular/cli
2. ng add @angular/material
3. npm install @faker-js/faker --save-dev

La mayoría de las vistas del front pullean los datos del back, de la base de datos.
Si la base de datos no tiene datos o el front no está corriendo, no se verán
películas, actores y directores.