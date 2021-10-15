### Caracteristicas generales de la arquitectura de un proyecto de análitica descriptiva 1.0.

Las caracteristicas que tiene un proyecto de análitica de datos son los siguientes, basado en la lectura ""Building a Scalable Datawarehouse. Dan Lindstet" y que propone Bill Immon:

![texto](https://ars.els-cdn.com/content/image/3-s2.0-B9780128025109000015-f01-04-9780128025109.jpg "Building a Scalable Datawarehouse. Dan Lindstet. Figure 1.4")



### 1. Origen de datos

Los origenes de datos pueden ser de tipo estructurada, como lo son las bases de datos oracle, SqlServer etc procenientes de la operacion de las empresas como un CRM, ERP etc.
Tambien pueden ser de tipo semi estructurado o estructurado, como archivos de texto, o base de datos no relacionales.

### 2. Ingesta y almacenamiento de datos cruda

Antes de realizar un almacenamiento de datos es hace necesario una ingesta, la cual consite en conectarse a las diferentes fuentes, y transportarlas al un area de stagging que permita una forma mas facil de tratar o transformar los datos.

### 3. Bodega de datos

Donde se aplican diferntes tecnicas para obtener governanza de los datos, a traves de trasformaciones y aplciando o normalizando reglas.

### 4. Reporting y analisis

En este lugar se construyen los modelos o cubos, donde se aplican las reglas de negocio para luego ser expuestas en herramientas de visualizacion com o tableau para su analisis.
