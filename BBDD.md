## Definir estructura de la base de datos

* Diseño de la base: Es recomendable utilizar herramientas como Lucidchart para crear el Diagrama Entidad-Relación (DER), lo que facilitará la visualización y comprensión de la estructura de la base de datos.
* Documentación de la base: Asegúrate de que la documentación sea detallada, incluyendo descripciones de tablas, campos, relaciones y restricciones.
* Scripts de creación de la base: Es importante mantener estos scripts actualizados y versionados en el repositorio para facilitar futuras implementaciones y colaboraciones.

## Completar las tablas básicas de la BBDD con datos consolidados:

* Tabla direcciones completa y consolidada: Verifica la consistencia y normalización de los datos para evitar redundancias y asegurar la integridad referencial.
* Tabla cuis completa y consolidada: Asegúrate de que los datos estén actualizados y sean precisos, implementando validaciones necesarias.
* Base de Padrón Nación vinculada: Establece procedimientos claros para la integración y sincronización de datos con esta base externa.
* Vista de listado de establecimientos creada: Define claramente los criterios de filtrado y ordenamiento para esta vista, asegurando su utilidad para los usuarios finales.



***


## Diseño
Vamos a trabajar en la etapa de desarrollo con una seleccion de 20 cuis cubriendo las distintas dificultades que debe abordar el diseño y el desarrollo, por ejemplo, direcciones en villas.

## Tablas

### edificios

> edificio_id (PK, serial),

> predio_id (int),

> estado_id (int),

> uso_id (int),

> direccion_principal_id (FK a direcciones, int),

> cui (int),

> geom (geometry),

> ultima_edicion_fecha (fecha),

> ultima_edicion_usuario_id (int);

### direcciones 

> direccion_id (PK, serial),

> edificio_id (FK a edificios),

> edificio_direccion_principal (boolean),

> cod_calle (int),

> calle (texto),

> altura (int),

> comuna (texto),

> barrio (texto),

> distrito_escolar (texto),

> comisaria (texto),

> area_hospitalaria (texto),

> region_sanitaria (texto),

> codigo_postal (int),

> codigo_postal_ar (texto),

> x_gkba,

> y_gkba, 

> x_wgs84,

> y_gws84,

> geom (geometry);

### predios

> predio_id (PK, serial),

> nombre (texto);

### estados

> estado_id (PK, serial),

> descripcion (texto);

### usos

> uso_id (PK, serial),

> descripcion (texto);

## Relaciones clave
* Un edificio puede tener varias direcciones, pero solo una es principal; debe tener un único predio, un único estado y un único uso.
* Un establecimiento pertenece a un único edificio y tiene una única dirección.

## Dudas a consultar

* nivomodcui se puede traer de padron nacion? segun esta respuesta diseñemos tablas
* como traemos los datos de establecimientos para no duplicarlos