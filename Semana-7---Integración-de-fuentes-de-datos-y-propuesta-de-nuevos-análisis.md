# Entregable1: Nuevas fuentes de datos

## Parte 1: Fuentes candidatas

### Fuente 1: The OpenSky Network - Características de tipos de aeronave
#### 1. Descripción corta
En este portal se encuentra el archivo [doc8643AircraftTypes.csv](https://opensky-network.org/datasets/metadata/), el cual contiene características generales de los tipos de aeronaves más comunes, como el fabricante, tipo de areonave, tipo de motor, número de motores, la categoría WTC (nivel de turbulencia que genera el avión durante el despegue o aterrizaje) y un código estándar que describe el fabricante y modelo de cada avión. Este último código se encuentra regisrado en la columna _tipo_equipo_ de la tabla de vuelos suministrada por Infraestructura Visible. 

Es de particular interés conocer las características técnicas de los tipos de avión que transitan por el territorio nacional porque esta información puede ser útil para las empresas que prestan servicios de mantenimiento en el país, entendiendo que es un sector especializado, con altos estándares de calidad y de una responsabilidad importante.


#### 2. Proveedor de la fuente
_The OpenSky Network_ es un portal sin ánimo de lucro que tiene como objetivo ayudar a mejorar la seguridad, confiabilidad y eficiencia del uso del espacio aéreo.

#### 3. Características generales de la fuente
* Volumen de datos: contiene 10.020 registros y 8 columnas
* Frecuencia de generación: actualización mensual.
* Confiabilidad de la información suministrada: el archivo tiene maneja categorías estándar para las descripciones y no contiene datos nulos. Tiene algunos inconvenientes en el campo _ModelFullName_ dado que, para un mismo tipo de avión, puede llegar a tener varios registros con diferente descripción del nombre completo del modelo. Por esta razón se descarta el uso de este campo.


### Fuente 2: OurAirports
#### 1. Descripción corta: 
En este portal (https://ourairports.com/) se encuentra el archivo [airports.csv](https://davidmegginson.github.io/ourairports-data/airports.csv), el cual contiene principalmente el codigo IATA de los aeropuertos, el tipo de aeropuertos ( si esta cerrado, si es un aeropuerto grande, intermedio o pequeño) tiene su georeferenciacion (latitud, longitud), asi como la elevación, continente al que pertenece, municipalidad, nombre del aeropuerto, el codigo iso de la region.

Es de particular interes para nuestro estudio, conocer las caracteristicas anteriores mencionadas acerca de los aeropuertos internacionales con los que se conecta desde colombia, y asi tener diferentes indicadores, como pueden ser: Continente al que se viaja más, Ubicacion geografica, tipo de aeropuerto, entre otros.

#### 2. Proveedor de la fuente
[El portal OurAirports](https://ourairports.com/about.html), es un sitio dedicado a pasajero y pilotos. OurAirports existe principalmente como un bien público. Cuando Australia obligó al gobierno de EE.UU. a cerrar el acceso público a su servicio Digital Aeronautical Flight Information File (DAFIF) en 2006, dejó de haber una buena fuente de datos de aviación mundial. OurAirports se creó en 2007 principalmente para llenar ese vacío: animamos a los miembros a crear y mantener registros de datos de aeropuertos de todo el mundo, y gestionan más de 40.000 de ellos. Muchos sitios web, aplicaciones para teléfonos inteligentes y otros servicios se basan en los datos de OurAirport, que son de dominio público (no se requiere permiso).


#### 3. Características generales de la fuente
* Volumen de datos (filas y columnas): contiene 69063 filas, y 18 columnas
* Frecuencia de generación: [actualizacion diaria](https://datahub.io/core/airport-codes#automation)
* Confiabilidad de la información suministrada: El archivo tiene unos campos con descripcion universal como es la iata_code que permite relacionar la informacion con la demas, por otra parte tiene algunos inconvenietes en los campos home_link, wikipedia_link, keywords, los cuales continen muchos valores nulos, por lo que se decidio no utilizarlos. Por otra parte los campos gps_code, local_code, no se consideraron relevantes para el estudio, por lo que no seran tenido encuenta.

### Fuente 3: 
[El portal OurAirports](https://ourairports.com/about.html), es un sitio dedicado a pasajero y pilotos. OurAirports existe principalmente como un bien público. Cuando Australia obligó al gobierno de EE.UU. a cerrar el acceso público a su servicio Digital Aeronautical Flight Information File (DAFIF) en 2006, dejó de haber una buena fuente de datos de aviación mundial. OurAirports se creó en 2007 principalmente para llenar ese vacío: animamos a los miembros a crear y mantener registros de datos de aeropuertos de todo el mundo, y gestionan más de 40.000 de ellos. Muchos sitios web, aplicaciones para teléfonos inteligentes y otros servicios se basan en los datos de OurAirport, que son de dominio público (no se requiere permiso).

#### 1. Descripción corta:
En este portal (https://ourairports.com/) se encuentra el archivo [runways.csv](https://davidmegginson.github.io/ourairports-data/runways.csv), el cual contiene principalmente la informacion acerca de algunos aspectos principales importantes en la infraestructura de los aeropuertos, donde, por medio de la columna airport_indent, podemos relacionar la informacion con la fuente 2 de los aeropuertos. La fuente tiene un id, que identifica cada fila del DataSet, una columna airport_ref que lo relaciono con la fuente 2, asi como la columna airport_id. Tambien tiene el ancho y largo de la pista, en pies, por lo que se debera pasar a metros con el fin de hacer relaciones con las fuentes que venimos manejando en el estudio. 

#### 2. Proveedor de la fuente
[El portal OurAirports](https://ourairports.com/about.html), es un sitio dedicado a pasajero y pilotos. OurAirports existe principalmente como un bien público. Cuando Australia obligó al gobierno de EE.UU. a cerrar el acceso público a su servicio Digital Aeronautical Flight Information File (DAFIF) en 2006, dejó de haber una buena fuente de datos de aviación mundial. OurAirports se creó en 2007 principalmente para llenar ese vacío: animamos a los miembros a crear y mantener registros de datos de aeropuertos de todo el mundo, y gestionan más de 40.000 de ellos. Muchos sitios web, aplicaciones para teléfonos inteligentes y otros servicios se basan en los datos de OurAirport, que son de dominio público (no se requiere permiso).

#### 3. Características generales de la fuente
* Volumen de datos (filas y columnas): la fuente contiene 42895 filas y 20 columnas.
* Frecuencia de generación: [actualizacion diaria](https://datahub.io/core/airport-codes#automation)
* Confiabilidad de la información suministrada: El archivo tiene unos campos que lo relacionan con la fuente 2 como es la airport_ref, airport_ident, tiene campos de interes que complementan a la fuente 2 con el fin de poder realzar comparaciones con nuestros datos en el proyecto, como son los datos de ancho, y largo de la pista; por otra parte tiene algunos inconvenietes en los campos hle_latitude_deg, le_longitude_deg, le_elevation_ft, le_heading_degT, le_displaced_threshold_ft, he_ident, he_latitude_deg, he_longitude_deg, he_elevation_ft, he_heading_degT, he_displaced_threshold_ft, los cuales continen muchos valores nulos, por lo que se decidio no utilizarlos. Finalmente, los campos surface, lighted, closed, le_ident, no se consideraron relevantes para el estudio, por lo que no seran tenido encuenta.

## Parte 2: Perfilamiento de datos de la fuente seleccionada

Se selecciona el archivo descrito en la Fuente 1, The OpenSky Network, la cual presenta las siguientes características:

| Nombre columna | Descripción | Tipo de dato | Descripción de datos | Calidad de datos |
| -------------- | ----------- | ------------ | -------------------- | ---------------- |
| AircraftDescription | Descripción de aeronave | Categórico | LandPlane, SeaPlane, Gyrocopter, Helicopter, Tilt-wing, Amphibian | No tiene datos nulos |
| Description | Tipo de aeronave | Categórico | 37 categorías | No tiene datos nulos |
| Designator | Código con fabricante y modelo del avión (_tipo_equipo_) | Categórico | 2.640 categorías | No tiene datos nulos |
| EngineCount | Número de motores | Categórico | 1, 2, 3, 4, 6, 8 | No tiene datos nulos. Algunos datos son "C" |
| EngineType | Tipo de motor | Categórico | Turboprop/Turboshaft, Rocket, Jet, Electric, Piston | No tiene datos nulos |
| ManufacturerCode | Fabricante | Texto | Nombre de la empresa fabricante | No tiene datos nulos |
| ModelFullName | Nombre del modelo | Texto | Nombre del modelo del avión | No tiene datos nulos. En varios casos, para una misma referencia se encuentran diferentes nombres del modelo |
| WTC | Wake Turbulence Category | Categórico | L (bajo), L/M (bajo/medio), M (medio), H (alto) | No tiene datos nulos |

El archivo fuente contiene 10.020 registros. No están asociados a un periodo de tiempo, consolidan las características técnicas de cada tipo de avión. A continuación, un resumen de los datos categóricos del archivo: 
![Tablas_resumen_Fuente_1]( https://github.com/mroverssi/Recursos/blob/main/historia/Tablas_Fuente_1.jpg)

# Entregable 2: Modelo dimensional y proceso ETL

## Parte 1: Modelo dimensional
### Imagen del modelo dimensional
![](https://github.com/mroverssi/Recursos/blob/6a45858a11cf15e3758decafc8ee0ce7ee9d73d5/Proyecto%20Final/DatabaseDiagramfinalv2.png)
### Descripción de los nuevos elementos
![](https://github.com/mroverssi/Recursos/blob/2453e2f005a47344e64006eea58f830023f5dd99/Proyecto%20Final/nueva%20dimension.png)
Se agregó una nueva dimensión llamada **Tipo de equipo** que incluye los atributos _tipo_aeronave_, _EngineCount_, _numero_motores_, _fabricante_ y _WTC_. La descripción de estás variables las puede encontrar en la sección de [Perfilamiento](https://github.com/mroverssi/Recursos/wiki/Semana-7---Integraci%C3%B3n-de-fuentes-de-datos-y-propuesta-de-nuevos-an%C3%A1lisis#parte-2-perfilamiento-de-datos-de-la-fuente-seleccionada)
### Scripts de creación de tablas que cambiaron
```sql

CREATE TABLE tipo_equipo (
    tipo_equipo_key INT NOT NULL,
    tipo_aeronave VARCHAR(255),
    EngineCount FLOAT,
    numero_motores INT,
    fabricante VARCHAR(255),
    WTC VARCHAR(255),
    PRIMARY KEY(tipo_equipo_key)
)
CREATE TABLE fact_vuelos (
    vuelos_key INT NOT NULL,
    vuelos INT,
    sillas INT,
    pasajeros INT,
    carga_ofrecida FLOAT,
    carga_bordo FLOAT,
    fecha_key INT,
    empresa_key INT,
    tipo_vuelo_key INT,
    trafico_key INT,
    origen_key INT,
    destino_key INT,
    tipo_equipo_key INT,
    PRIMARY KEY(vuelos_key),
    FOREIGN KEY (fecha_key) REFERENCES fecha(fecha_key),
    FOREIGN KEY (empresa_key) REFERENCES empresa(empresa_key),
    FOREIGN KEY (tipo_de_vuelo_key) REFERENCES tipo_de_vuelo(tipo_de_vuelo_key),
    FOREIGN KEY (trafico_key) REFERENCES trafico(trafico_key),
    FOREIGN KEY (origen_key) REFERENCES aeropuertos(aeropuertos_key),
    FOREIGN KEY (destino_key) REFERENCES aeropuertos(aeropuertos_key),
    FOREIGN KEY (tipo_equipo_key) REFERENCES tipo_equipo(tipo_equipo_key),
	
)
```
[Puede consultar el archivo completo de SQL acá](https://github.com/mroverssi/Recursos/blob/f51475b599ade63f647a6521268c519e5b2c14c0/Proyecto%20Final/SQLQuery%20creacion%20de%20tablas%20semana%207.sql)
### Backup de la base de datos 
[Back up de la base de datos SQL Server](https://github.com/mroverssi/Recursos/blob/main/VUELOS_DB_V4.zip)

## Parte 2: Código asociado al proceso de ETL

[Consultar el código asociado al proceso de ETL en este enlace](https://github.com/mroverssi/Recursos/blob/47bf1ee719e06606f2cc2831b252f7374651d4c6/Proyecto%20Final/C%C3%B3digo%20asociado%20al%20proceso%20de%20ETL.py)

## Parte 3: Resultado final de la base de datos.
### Dimensión fecha

    +-------+-----------------+------------------+-----------------+
    |summary|              ano|               mes|        fecha_key|
    +-------+-----------------+------------------+-----------------+
    |  count|              108|               108|              108|
    |   mean|           2014.0|               6.5|             54.5|
    | stddev|2.594026207002917|3.4681461017635296|31.32091952673165|
    |    min|             2010|                 1|                1|
    |    25%|           2012.0|                 3|               27|
    |    50%|           2014.0|                 6|               54|
    |    75%|           2016.0|                 9|               81|
    |    max|             2018|                12|              108|
    +-------+-----------------+------------------+-----------------+
        [Row(ano='2010', mes=1, fecha_key=1),
     Row(ano='2010', mes=2, fecha_key=2),
     Row(ano='2010', mes=3, fecha_key=3),
     Row(ano='2010', mes=4, fecha_key=4),
     Row(ano='2010', mes=5, fecha_key=5)]

    root
     |-- ano: string (nullable = true)
     |-- mes: integer (nullable = true)
     |-- fecha_key: integer (nullable = true)
    


# Entregable 3: Documentación de nuevos análisis
Proponer y publicar la documentación de dos nuevos análisis centrados en la nueva fuente de datos externa a integrar, usando análisis OLAP o tableros de control. Revisar los análisis propuestos por los otros grupos con el fin de ajustar la propuesta realizada.

## Parte 1: Documentar los análisis siguiendo el siguiente formato
![](https://misovirtual.virtual.uniandes.edu.co/codelabs/etl-integracionFuentes/img/dc489255403206b3.png) 

Se propone realizar los siguientes análisis con la información descrita en la Fuente 3: _The OpenSky Network_:

| Tema Analítico | Análisis requeridos o inferidos | Categoría del análisis | Procesos de negocio | Fuentes de datos y datos |
| -------------- | ------------------------------- | ---------------------- | ------------------- | ------------------------ |
| 1. Tipos de aeronaves en Colombia | Cantidad de vuelos por departamento, aeropuerto y por fabricante de aeronaves | Análisis OLAP | Logística en mantenimiento de aeronaves | The OpenSky Network (ver Fuente 3) |
| 2. Tipos de aeronaves en Colombia | Cantidad de vuelos por aeropuerto y por categoría WTC (_Wake Turbulence Category_) | Análisis OLAP | Logística en operación de aeropuertos | The OpenSky Network (ver Fuente 3) |

A continuación, se presenta la justificación de los dos análisis propuestos:

| Análisis requeridos o inferidos | Rol o cargo dentro de una organización que se beneficia | Dos acciones o decisiones que puede tomar el rol/cargo | Posibles beneficios para la organización |
| ------------------------------- | ---------------------- | ------------------- | ------------------------ |
| 1. Cantidad de vuelos por departamentos y por fabricante de aeronaves | Gerentes y planeadores de mantenimiento de aeronaves en aeropuertos | Ajustar planes de entrenamiento de técnicos de mantenimiento y actualizar la gestión de repuestos según los fabricantes y modelos de aviones que circulan en aeropuertos del país | Asegurar la confiabilidad de las aeronaves luego de las intervenciones rutinarias de mantenimiento y anticiparse a la demanda de repuestos para evitar retraso en vuelos por falta de ellos |
| 2. Cantidad de vuelos por aeropuerto y por categoría WTC (nivel de turbulencia que genera el avión) | Coordinadores de operación de vuelos en aeropuertos | Revisar o ajustar el nivel de riesgo en la operación del aeropuerto según los cambios en la cantidad de vuelos y la categoría de turbulencia asociada a cada tipo de avión. También, según esta evaluación de riesgo, puede revisar o ajustar los controles operativos asociados a la frecuencia de llegada y salida de vuelos en el aeropuerto | Establecer acciones de control para reducir riesgos operativos en aeropuertos ocasionados por la turbulencia que generan los aviones durante el despegue y el aterrizaje |
