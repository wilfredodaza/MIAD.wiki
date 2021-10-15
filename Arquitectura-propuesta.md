## Arquitectura propuesta.

La arquitectura propuesta para el proyecto de analítica de datos es la que ofrece el proveedor Microsoft [1]

![texto](https://docs.microsoft.com/en-us/azure/architecture/reference-architectures/data/images/enterprise-bi-adf.png "")

## Detalle de los componentes.

En esta arquitectura se encastran diferenciadas las capas de una arquitectura para un proyecto de analítica de datos. 
* **Ingesta de datos**. La cual permite conexión y trasporte de datos a un área de stagging con el producto **Blob storage**
* **Trasformación de datos**. La cual realiza limpieza y normalización de datos provenientes de las fuentes; una vez tratada es transportada al data storage, este tratamiento y transporte de datos se realiza en el producto **Data Factory**
* **Bodega de datos**. A través del producto **Azure Synapse** almacena los datos ya trasformados, con características propias para consulta análisis, permitiendo un mejor desempeño; esto se logra a través de los data marts que ya tiene las reglas propias del negocio.
*  **Análisis**.  Con **Azure analysis services** se provee un modelamiento a los datos, en el cual se construye un cubo propio u orientado para explotación de información.
* **Visualización**. Es una suite de herramientas analíticas para analizar o descubrir la información. Esta se realiza con el componente de **Power BI** 
 
### Componente de orquestacion.

A traves del producto de DataFactory, permite la orquestacion de la bodega de datos con el uso de los Pipeline, con el cual se puede orquestar la ingesta, transporte, trasformacion, carga y ejecucion de los cubos.

![](https://docs.microsoft.com/en-us/azure/architecture/reference-architectures/data/images/adf-pipeline.png)

Adicional a ello, perite a travez de las ELT realizar cargas incrementales y supervisadas, llevando a la bodega de datos solo la data que ha cambiado en el origen.  


[[1] Data warehousing Arquitectura Azure ](https://docs.microsoft.com/en-us/azure/architecture/data-guide/relational-data/data-warehousing%20%20%20)