### Arquitectura propuesta.

La arquitectura propuesta para el proyecto de analítica de datos es la que ofrece el proveedor Microsoft [1]
![texto](https://docs.microsoft.com/en-us/azure/architecture/reference-architectures/data/images/enterprise-bi-adf.png "")

En esta arquitectura se encustran diferenciadas las capas de una arquitectura para un proyecto de analitica de datos. 
* Ingesta de datos. La cual permite conexión y trasporte de datos a un area de stagging con el producto **Blob storage**
* Trasformación de datos. La cual realiza limpieza y normalizacion de datos provenientes de las fuentes; una vez tratada es transportada al data stoge, este tratamiento y transporte de datos se realiza en el producto **Data Factory**
* Bodega de datos. 



[[1] Data warehousing Arquitectura Azure ](https://docs.microsoft.com/en-us/azure/architecture/data-guide/relational-data/data-warehousing%20%20%20)