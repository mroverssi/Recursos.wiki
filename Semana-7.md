# Entregable1: Nuevas fuentes de datos

## Parte 1: Fuentes candidatas
### Fuente 1: 
#### 1. Descripción corta:
#### 2. Proveedor de la fuente
#### 3. Características generales de la fuente
* Volumen de datos (filas y columnas)
* Frecuencia de generación
* Confiabilidad de la información suministrada

### Fuente 2: 
#### 1. Descripción corta:
#### 2. Proveedor de la fuente
#### 3. Características generales de la fuente
* Volumen de datos (filas y columnas)
* Frecuencia de generación
* Confiabilidad de la información suministrada

### Fuente 3: 
#### 1. Descripción corta
Es de particular interés conocer las características técnicas de los tipos de avión asociados a los registros de vuelos suministrados por Infraestructura Visible, específicamente en el campo _tipo_equipo_. Este campo contiene un código estándar que describe el fabricante y modelo de cada avión. Esta información puede ser útil para las empresas que prestan servicios de mantenimiento en el país, entendiendo que es un sector especializado, con altos estándares de calidad y de una responsabilidad importante.
#### 2. Proveedor de la fuente
_The OpenSky Network_ es un portal sin ánimo de lucro que tiene como objetivo ayudar a mejorar la seguridad, confiabilidad y eficiencia del uso del espacio aéreo. En este portal se encuentra el archivo [doc8643AircraftTypes.csv](https://opensky-network.org/datasets/metadata/), el cual contiene características generales de los tipos de aeronaves más comunes, como el fabricante, tipo de areonave, tipo de motor, número de motores y la categoría WTC que indica el nivel de turbulencia que genera el avión durante el despegue o aterrizaje.

#### 3. Características generales de la fuente
* Volumen de datos (filas y columnas)
Contiene 10.020 registros y 8 columnas
* Frecuencia de generación
Actualización mensual
* Confiabilidad de la información suministrada
El archivo tiene maneja categorías estándar para las descripciones y no contiene datos nulos. Tiene algunos inconvenientes en el campo _ModelFullName_ dado que, para un mismo tipo de avión, puede llegar a tener varios registros con diferente descripción del nombre completo del modelo. Por esta razón se descarta el uso de este campo.

## Parte 2: Perfilamiento de datos de la fuente seleccionada
* Número de registros
* Periodo de tiempo que reportan los datos
* Cada campo de la fuente incluir: descripción en texto y estadísticas. 
* Columnas numéricas: valor mínimo, máximo, media, mediana, desviación estándar y valores faltantes
* Columnas categóricas: el número de categorías y de valores faltantes y, por cada categoría, el número de registros
* Incluir histogramas
* Calidad de los datos: datos faltantes, datos duplicados y datos inconsistentes con imágenes explicativas. 

# Entregable 2: Modelo dimensional y proceso ETL

## Parte 1: Modelo dimensional
* Imagen del modelo dimensional
* Descripción de los nuevos elementos
* Scripts de creación de tablas que cambiaron

## Parte 2: Código asociado al proceso de ETL

## Parte 3: Resultado final de la base de datos.
* Estadísticas sobre filas y columnas
* Ejemplos de los registros insertados

# Entregable 3: Documentación de nuevos análisis
Proponer y publicar la documentación de dos nuevos análisis centrados en la nueva fuente de datos externa a integrar, usando análisis OLAP o tableros de control. Revisar los análisis propuestos por los otros grupos con el fin de ajustar la propuesta realizada.

## Parte 1: Documentar los análisis siguiendo el siguiente formato
![](https://misovirtual.virtual.uniandes.edu.co/codelabs/etl-integracionFuentes/img/dc489255403206b3.png) 
| Tema Analítico | Análisis requeridos o inferidos | Categoría del análisis | Procesos de negocio | Fuentes de datos y datos |
| -------------- | ------------------------------- | ---------------------- | ------------------- | ------------------------ |
| 1              |                                 |                        |                     |                          |
| 2              |                                 |                        |                     |                          |
| 3              |                                 |                        |                     | 1                        |


Incluir:
* Rol o cargo dentro de una organización que se beneficia de los análisis
* Dos acciones o decisiones que puede tomar el rol/cargo definido
* Posibles beneficios para la organización
