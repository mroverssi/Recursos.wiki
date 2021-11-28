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
# ETL


```python

from pyspark.sql import SparkSession
from pyspark.sql import functions
from pyspark.sql.types import StructType
from pyspark import SparkContext, SparkConf, SQLContext
from pyspark.sql.types import FloatType
from pyspark.sql.types import StringType
from pyspark.sql.functions import udf
import numpy as np
from pyspark.sql.functions import isnan, when, count, col
from pyspark.rdd import RDD
import copy
import pandas as pd
from pyspark.sql.functions import row_number, monotonically_increasing_id
from pyspark.sql import Window
from pyspark.sql.functions import regexp_replace
from pyspark.sql.functions import udf, isnan, when, count, col, to_date, regexp_replace, concat_ws, abs
from pyspark.sql import functions as f
from pyspark.sql.functions import monotonically_increasing_id, upper, concat 

import datetime
from pyspark.sql.functions import year, month, dayofmonth
```

# Tutorial: creación de ETLs con PySpark


```python
spark_context = SparkContext()
sql_context = SQLContext(spark_context)
spark = sql_context.sparkSession
```


```python
# Cargar las bases de datos 
dfv = sql_context.read.format("csv").option("header", "true").option("infersSchema", "true").load("vuelosEtapa3.csv")
dfa = sql_context.read.format("csv").option("header", "true").option("infersSchema", "true").load("aeropuertosEtapa3.csv")

```


```python
dfe = sql_context.read.format("csv").option("header", "true").option("infersSchema", "true").load("doc8643AircraftTypes.csv")
```


```python
#Dimension fecha
fecha = dfv.alias("fecha")
```


```python
#Transformació, dimensión fecha
fecha= fecha.select("ano","mes")
```


```python
#Eliminar duplicados
fecha=fecha.drop_duplicates()

```


```python
fecha= fecha.withColumn("mes", fecha["mes"].cast("integer"))
```


```python
#Ordenar

fecha=fecha.sort("ano","mes")
```


```python
#Agregar columna key
fecha = fecha.withColumn(
    "fecha_key",
    row_number().over(Window.orderBy(monotonically_increasing_id()))
)
```


```python
fecha.summary().show()
fecha.head(5)

```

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




```python
fecha.printSchema()
```

    root
     |-- ano: string (nullable = true)
     |-- mes: integer (nullable = true)
     |-- fecha_key: integer (nullable = true)
    



```python
#Exportar
fecha.toPandas().to_csv('fecha_v4.csv',index=False)
```


```python
#Dimension empresa
empresa=dfv.alias("empresa")
```


```python
#Transformación, dimensión empresa
empresa= empresa.select("empresa")
```


```python
#Eliminar duplicados
empresa=empresa.drop_duplicates()
```


```python
#Ordenar

empresa=empresa.sort("empresa")
```


```python
#Agregar columna key
empresa = empresa.withColumn(
    "empresa_key",
    row_number().over(Window.orderBy(monotonically_increasing_id()))
)


```


```python
#Exportar
empresa.toPandas().to_csv('empresa_v4.csv',index=False)


```


```python
empresa.summary().show()
empresa.head(5)
```

    +-------+--------------------+-----------------+
    |summary|             empresa|      empresa_key|
    +-------+--------------------+-----------------+
    |  count|                 162|              162|
    |   mean|                null|             81.5|
    | stddev|                null|46.90948731333567|
    |    min|"SERVICIO AÉREO R...|                1|
    |    25%|                null|               41|
    |    50%|                null|               81|
    |    75%|                null|              122|
    |    max|      WESTERN GLOBAL|              162|
    +-------+--------------------+-----------------+
    





    [Row(empresa='"SERVICIO AÉREO REGIONAL ""REGAIR"" CIA. LTDA."', empresa_key=1),
     Row(empresa='21 AIR', empresa_key=2),
     Row(empresa='ABSA', empresa_key=3),
     Row(empresa='ABX AIR INC SUCURSAL COLOMBIANA', empresa_key=4),
     Row(empresa='AER CARIBE LIMITADA', empresa_key=5)]




```python
empresa.printSchema()
```

    root
     |-- empresa: string (nullable = true)
     |-- empresa_key: integer (nullable = true)
    



```python
#Dimension tipo de vuelo
tipo_de_vuelo = dfv.alias("tipo_de_vuelo")
```


```python
#Transformación tipo de vuelo
tipo_de_vuelo= tipo_de_vuelo.select("tipo_vuelo")
```


```python
#Eliminar duplicados
tipo_de_vuelo=tipo_de_vuelo.drop_duplicates()
```


```python
#Ordenar
tipo_de_vuelo=tipo_de_vuelo.sort("tipo_vuelo")
```


```python
#Agregar columna key
tipo_de_vuelo = tipo_de_vuelo.withColumn(
    "tipo_de_vuelo_key",
    row_number().over(Window.orderBy(monotonically_increasing_id()))
)

```


```python
#Exportar
tipo_de_vuelo.toPandas().to_csv('tipo_de_vuelo_v4.csv',index=False)
```


```python
tipo_de_vuelo.summary().show()
tipo_de_vuelo.head(5)
```

    +-------+----------+------------------+
    |summary|tipo_vuelo| tipo_de_vuelo_key|
    +-------+----------+------------------+
    |  count|         4|                 4|
    |   mean|      null|               2.5|
    | stddev|      null|1.2909944487358056|
    |    min|         A|                 1|
    |    25%|      null|                 1|
    |    50%|      null|                 2|
    |    75%|      null|                 3|
    |    max|         T|                 4|
    +-------+----------+------------------+
    





    [Row(tipo_vuelo='A', tipo_de_vuelo_key=1),
     Row(tipo_vuelo='C', tipo_de_vuelo_key=2),
     Row(tipo_vuelo='R', tipo_de_vuelo_key=3),
     Row(tipo_vuelo='T', tipo_de_vuelo_key=4)]




```python
tipo_de_vuelo.printSchema()
```

    root
     |-- tipo_vuelo: string (nullable = true)
     |-- tipo_de_vuelo_key: integer (nullable = true)
    



```python
#Dimension tráfico
trafico = dfv.alias("trafico")
```


```python
#Transformación tipo de vuelo
trafico= trafico.select("trafico")
```


```python
#Eliminar duplicados
trafico=trafico.drop_duplicates()
```


```python
#Sustituir "nan" por "desconocido"
trafico=trafico.withColumn('trafico', regexp_replace('trafico', 'nan', 'desconocido')) 
```


```python
#Ordenar

trafico=trafico.sort("trafico")
```


```python
#Agregar columna key
trafico = trafico.withColumn(
    "trafico_key",
    row_number().over(Window.orderBy(monotonically_increasing_id()))
)

```


```python
#Exportar
trafico.toPandas().to_csv('trafico_v4.csv',index=False)
```


```python
trafico.summary().show()
trafico.head(5)
```

    +-------+-------+------------------+
    |summary|trafico|       trafico_key|
    +-------+-------+------------------+
    |  count|      2|                 2|
    |   mean|   null|               1.5|
    | stddev|   null|0.7071067811865476|
    |    min|      I|                 1|
    |    25%|   null|                 1|
    |    50%|   null|                 1|
    |    75%|   null|                 2|
    |    max|      N|                 2|
    +-------+-------+------------------+
    





    [Row(trafico='I', trafico_key=1), Row(trafico='N', trafico_key=2)]




```python
trafico.printSchema()
```

    root
     |-- trafico: string (nullable = true)
     |-- trafico_key: integer (nullable = true)
    



```python
#Dimension aeropuertos
df_aeropuertos = dfa.alias("df_aeropuertos")
```


```python
df_aeropuertos
```




    DataFrame[sigla: string, iata: string, nombre: string, municipio: string, departamento: string, categoria: string, latitud: string, longitud: string, propietario: string, explotador: string, longitud_pista: string, ancho_pista: string, pbmo: string, elevacion: string, resolucion: string, fecha_construccion: string, fecha_vigencia: string, clase: string, tipo: string, numero_vuelos_origen: string, gcd_departamento: string, gcd_municipio: string, Ano: string]




```python
#Cambiar el tipo de las columnas
df_aeropuertos = df_aeropuertos.withColumn("longitud_pista",df_aeropuertos["longitud_pista"].cast(FloatType()))
df_aeropuertos = df_aeropuertos.withColumn("ancho_pista",df_aeropuertos["ancho_pista"].cast(FloatType()))
df_aeropuertos = df_aeropuertos.withColumn("pbmo",df_aeropuertos["pbmo"].cast(FloatType()))
df_aeropuertos = df_aeropuertos.withColumn("numero_vuelos_origen",df_aeropuertos["numero_vuelos_origen"].cast('int'))
df_aeropuertos = df_aeropuertos.withColumn("gcd_departamento",df_aeropuertos["gcd_departamento"].cast(StringType()))
df_aeropuertos = df_aeropuertos.withColumn("gcd_municipio",df_aeropuertos["gcd_municipio"].cast(StringType()))
df_aeropuertos = df_aeropuertos.withColumn('fecha_construccion',to_date(df_aeropuertos.fecha_construccion, 'yyyy-mm-dd'))
df_aeropuertos = df_aeropuertos.withColumn('fecha_vigencia',to_date(df_aeropuertos.fecha_vigencia, 'yyyy-mm-dd'))
df_aeropuertos = df_aeropuertos.withColumn("resolucion",df_aeropuertos["resolucion"].cast(StringType()))
df_aeropuertos = df_aeropuertos.withColumn("latitud",df_aeropuertos["latitud"].cast(FloatType()))
df_aeropuertos = df_aeropuertos.withColumn("longitud",df_aeropuertos["longitud"].cast(FloatType()))
df_aeropuertos = df_aeropuertos.withColumn("Ano",df_aeropuertos["Ano"].cast(StringType()))
```


```python
#Eliminar columnas y otros ajustes
df_aeropuertos = df_aeropuertos.fillna({'pbmo': 0, 'resolucion': 0, 'propietario': 0})
```


```python
#Ordenar por nombres
df_aeropuertos=df_aeropuertos.sort("nombre")
```


```python
#Agregar columna key
df_aeropuertos = df_aeropuertos.withColumn(
    "aeropuertos_key",
    row_number().over(Window.orderBy(monotonically_increasing_id()))
)

```


```python
df_aeropuertos = df_aeropuertos.select('aeropuertos_key','iata','sigla','nombre','categoria','clase', 'tipo','municipio',
                                       'departamento','propietario', 'explotador','resolucion','fecha_construccion',
                                       'fecha_vigencia','Ano','latitud','longitud','elevacion','numero_vuelos_origen',
                                       'longitud_pista','ancho_pista','pbmo')
```


```python
#Copia del dataframe
df2_aeropuertos = df_aeropuertos.alias('df2_aeropuertos')
```


```python
#Se utiliza un Window para extraer, del dataframe pasado por parámetro #Es decir, por cada llave natural, extrae la última versión.
window = Window.partitionBy(df2_aeropuertos['sigla']).orderBy(df2_aeropuertos['Ano'].desc())
df2_aeropuertos = df2_aeropuertos.select('*', f.rank().over(window).alias('rank')).filter(f.col('rank') == 1) 
df2_aeropuertos = df2_aeropuertos.drop('rank')
```


```python
#Ajustar nombres en nuevo DF para poder hacer el join con el df original
df2_aeropuertos = df2_aeropuertos.selectExpr('aeropuertos_key','Ano as Ano_2')
```


```python
#Realiza left join entre df_aeropuertos y df2_aeropuertos
df = df_aeropuertos.join(df2_aeropuertos, how = 'left', on ='aeropuertos_key')

```


```python
df.show()
```

    +---------------+----+-----+--------------------+---------+-----+----------+--------------+------------+-------------------+--------------------+----------+------------------+--------------+----+-------+--------+---------+--------------------+--------------+-----------+------+-----+
    |aeropuertos_key|iata|sigla|              nombre|categoria|clase|      tipo|     municipio|departamento|        propietario|          explotador|resolucion|fecha_construccion|fecha_vigencia| Ano|latitud|longitud|elevacion|numero_vuelos_origen|longitud_pista|ancho_pista|  pbmo|Ano_2|
    +---------------+----+-----+--------------------+---------+-----+----------+--------------+------------+-------------------+--------------------+----------+------------------+--------------+----+-------+--------+---------+--------------------+--------------+-----------+------+-----+
    |              1|null|  ACP|            ACAPULCO|Aeródromo|   1A| Aerocivil|       Nunchía|    Casanare| YOLANDA CAMACHO V.|MARIA A. PACHECO ...|  4895,000|        2011-01-06|    2014-01-09|2014| 5.4086|-71.8694|    656.0|                   0|          84.0|       15.0|2000.0| null|
    |              2|null|  ACP|            ACAPULCO|Aeródromo|   1A|   Privado|       Nunchía|    Casanare| YOLANDA CAMACHO V.|MARIA A. PACHECO ...|  4895,000|        2011-01-06|    2014-01-09|2015| 5.4086|-71.8694|    656.0|                   0|          43.0|       15.0|2000.0| null|
    |              3|null|  ACP|            ACAPULCO|Aeródromo|   1A|   Público|       Nunchía|    Casanare| YOLANDA CAMACHO V.|MARIA A. PACHECO ...|  4895,000|        2011-01-06|    2014-01-09|2016| 5.4086|-71.8694|    656.0|                   0|          10.0|       23.0|2000.0| null|
    |              4|null|  ACP|            ACAPULCO|Aeródromo|   1A|   Público|       Nunchía|    Casanare| YOLANDA CAMACHO V.|MARIA A. PACHECO ...|  4895,000|        2011-01-06|    2014-01-09|2017| 5.4086|-71.8694|    656.0|                   0|        1502.0|       16.0|2000.0| null|
    |              5|null|  ACP|            ACAPULCO|Aeródromo|   1A| Aerocivil|       Nunchía|    Casanare| YOLANDA CAMACHO V.|MARIA A. PACHECO ...|  4895,000|        2011-01-06|    2014-01-09|2018| 5.4086|-71.8694|    656.0|                   0|        1903.0|       27.0|2000.0| 2018|
    |              6|null|  AER|  AEROFLANDES - C.A.|Aeródromo|   UL|Fumigación|       Flandes|      Tolima|        AEROFLANDES|CLUB.ULTR-LA LIBE...|  1211,000|        2013-01-20|    2016-01-10|2014| 4.2171|-74.8454|   1049.0|                   0|         417.0|       17.0| 500.0| null|
    |              7|null|  AER|  AEROFLANDES - C.A.|Aeródromo|   UL|   Público|       Flandes|      Tolima|        AEROFLANDES|CLUB.ULTR-LA LIBE...|  1211,000|        2013-01-20|    2016-01-10|2015| 4.2171|-74.8454|   1049.0|                   0|         526.0|       29.0| 500.0| null|
    |              8|null|  AER|  AEROFLANDES - C.A.|Aeródromo|   UL|   Público|       Flandes|      Tolima|        AEROFLANDES|CLUB.ULTR-LA LIBE...|  1211,000|        2013-01-20|    2016-01-10|2016| 4.2171|-74.8454|   1049.0|                   0|         726.0|       54.0| 500.0| null|
    |              9|null|  AER|  AEROFLANDES - C.A.|Aeródromo|   UL|Fumigación|       Flandes|      Tolima|        AEROFLANDES|CLUB.ULTR-LA LIBE...|  1211,000|        2013-01-20|    2016-01-10|2017| 4.2171|-74.8454|   1049.0|                   0|         254.0|        7.0| 500.0| null|
    |             10|null|  AER|  AEROFLANDES - C.A.|Aeródromo|   UL|Fumigación|       Flandes|      Tolima|        AEROFLANDES|CLUB.ULTR-LA LIBE...|  1211,000|        2013-01-20|    2016-01-10|2018| 4.2171|-74.8454|   1049.0|                   0|         486.0|        2.0| 500.0| 2018|
    |             11|null|  9MY|          AFGANISTAN|Aeródromo|   1A|   Público|Paz de Ariporo|    Casanare|JOSE IVAN CORTES P.|SANDRA PATRICIA YATE|  2131,000|        2014-01-25|    2017-01-06|2014|  5.886| -71.408|    577.0|                   0|        1700.0|       14.0|2000.0| null|
    |             12|null|  9MY|          AFGANISTAN|Aeródromo|   1A|Fumigación|Paz de Ariporo|    Casanare|JOSE IVAN CORTES P.|SANDRA PATRICIA YATE|  2131,000|        2014-01-25|    2017-01-06|2015|  5.886| -71.408|    577.0|                   0|        1765.0|       22.0|2000.0| null|
    |             13|null|  9MY|          AFGANISTAN|Aeródromo|   1A|   Privado|Paz de Ariporo|    Casanare|JOSE IVAN CORTES P.|SANDRA PATRICIA YATE|  2131,000|        2014-01-25|    2017-01-06|2016|  5.886| -71.408|    577.0|                   0|        2265.0|       33.0|2000.0| null|
    |             14|null|  9MY|          AFGANISTAN|Aeródromo|   1A|Fumigación|Paz de Ariporo|    Casanare|JOSE IVAN CORTES P.|SANDRA PATRICIA YATE|  2131,000|        2014-01-25|    2017-01-06|2017|  5.886| -71.408|    577.0|                   0|         125.0|       13.0|2000.0| null|
    |             15|null|  9MY|          AFGANISTAN|Aeródromo|   1A|   Privado|Paz de Ariporo|    Casanare|JOSE IVAN CORTES P.|SANDRA PATRICIA YATE|  2131,000|        2014-01-25|    2017-01-06|2018|  5.886| -71.408|    577.0|                   0|          89.0|       14.0|2000.0| 2018|
    |             16|null|  9MJ|AGROFORESTAL MATA...|Aeródromo|   1A|   Público| Santa Rosalía|     Vichada|                  0|RIOPAILA CASTILLA...|  1478,000|        2012-01-23|          null|2014| 5.2897|-70.6337|    118.0|                   0|        1489.0|       29.0|6500.0| null|
    |             17|null|  9MJ|AGROFORESTAL MATA...|Aeródromo|   1A|   Privado| Santa Rosalía|     Vichada|                  0|RIOPAILA CASTILLA...|  1478,000|        2012-01-23|          null|2015| 5.2897|-70.6337|    118.0|                   0|        2162.0|       43.0|6500.0| null|
    |             18|null|  9MJ|AGROFORESTAL MATA...|Aeródromo|   1A|Fumigación| Santa Rosalía|     Vichada|                  0|RIOPAILA CASTILLA...|  1478,000|        2012-01-23|          null|2016| 5.2897|-70.6337|    118.0|                   0|        2515.0|       49.0|6500.0| null|
    |             19|null|  9MJ|AGROFORESTAL MATA...|Aeródromo|   1A|   Público| Santa Rosalía|     Vichada|                  0|RIOPAILA CASTILLA...|  1478,000|        2012-01-23|          null|2017| 5.2897|-70.6337|    118.0|                   0|        1352.0|        4.0|6500.0| null|
    |             20|null|  9MJ|AGROFORESTAL MATA...|Aeródromo|   1A| Aerocivil| Santa Rosalía|     Vichada|                  0|RIOPAILA CASTILLA...|  1478,000|        2012-01-23|          null|2018| 5.2897|-70.6337|    118.0|                   0|        1603.0|        3.0|6500.0| 2018|
    +---------------+----+-----+--------------------+---------+-----+----------+--------------+------------+-------------------+--------------------+----------+------------------+--------------+----+-------+--------+---------+--------------------+--------------+-----------+------+-----+
    only showing top 20 rows
    



```python
#estado_actual = No, registros anteriores de modificación del aerorpuerto
#estado_actual = Si, último registro de modificación del aeropuerto
df = df.withColumn('estado_actual', f.when(df['Ano_2'].isNull(), 'No').otherwise('Si'))
df = df.withColumn('fecha_vigencia_final', f.when(df['estado_actual'] == 'Si', f.to_date(f.lit('2199-12-31'), 'yyyy-MM-dd')).
                   otherwise(f.to_date(concat(col('Ano'),f.lit('-12-31')), 'yyyy-MM-dd')))
```


```python
# IDENTIFICAR PRIMER REGISTRO PARA ASIGNAR FECHA VIGENCIA INICIAL
#Se utiliza un Window para extraer, del dataframe pasado por parámetro #Es decir, por cada llave natural, extrae la última versión.
df2_aeropuertos = df_aeropuertos.alias('df2_aeropuertos')
window = Window.partitionBy(df2_aeropuertos['sigla']).orderBy(df2_aeropuertos['Ano'].asc())
df2_aeropuertos = df2_aeropuertos.select('*', f.rank().over(window).alias('rank')).filter(f.col('rank') == 1) 
df2_aeropuertos = df2_aeropuertos.drop('rank')
```


```python
#Ajustar nombres en nuevo DF para poder hacer el join con el df original
df2_aeropuertos = df2_aeropuertos.selectExpr('aeropuertos_key','fecha_construccion as fecha_vigencia_inicial','Ano as Ano_3')
#Realiza left join entre df_aeropuertos y df2_aeropuertos
df = df.join(df2_aeropuertos, how = 'left', on ='aeropuertos_key')
```


```python
#estado_inicial = No, registros posteriores de modificación del aerorpuerto
#estado_inicial = Si, primer registro de construcción del aeropuerto
df = df.withColumn('estado_inicial', f.when(df['Ano_3'].isNull(), 'No').otherwise('Si'))
df = df.withColumn('fecha_vigencia_inicial', f.when(df['estado_inicial'] == 'Si', df['fecha_construccion']).
                   otherwise(f.to_date(concat(col('Ano'),f.lit('-01-01')), 'yyyy-MM-dd')))
```


```python
# Seleccionar columnas para archivo csv
df_aeropuertos = df.select('aeropuertos_key','iata','sigla','nombre','categoria','clase','tipo','municipio','departamento',
 'propietario','explotador','resolucion','fecha_construccion','fecha_vigencia','Ano',
          'latitud','longitud','elevacion','numero_vuelos_origen','longitud_pista','ancho_pista','pbmo',
          'estado_actual','fecha_vigencia_inicial','fecha_vigencia_final',year("fecha_vigencia_inicial").alias("ano_inicial"),year("fecha_vigencia_final").alias("ano_final"))
```


```python
df_aeropuertos.select('nombre','fecha_construccion','Ano','fecha_vigencia_inicial','fecha_vigencia_final',"ano_inicial", "ano_final").show(20)
```

    +--------------------+------------------+----+----------------------+--------------------+-----------+---------+
    |              nombre|fecha_construccion| Ano|fecha_vigencia_inicial|fecha_vigencia_final|ano_inicial|ano_final|
    +--------------------+------------------+----+----------------------+--------------------+-----------+---------+
    |            ACAPULCO|        2011-01-06|2014|            2011-01-06|          2014-12-31|       2011|     2014|
    |            ACAPULCO|        2011-01-06|2015|            2015-01-01|          2015-12-31|       2015|     2015|
    |            ACAPULCO|        2011-01-06|2016|            2016-01-01|          2016-12-31|       2016|     2016|
    |            ACAPULCO|        2011-01-06|2017|            2017-01-01|          2017-12-31|       2017|     2017|
    |            ACAPULCO|        2011-01-06|2018|            2018-01-01|          2199-12-31|       2018|     2199|
    |  AEROFLANDES - C.A.|        2013-01-20|2014|            2013-01-20|          2014-12-31|       2013|     2014|
    |  AEROFLANDES - C.A.|        2013-01-20|2015|            2015-01-01|          2015-12-31|       2015|     2015|
    |  AEROFLANDES - C.A.|        2013-01-20|2016|            2016-01-01|          2016-12-31|       2016|     2016|
    |  AEROFLANDES - C.A.|        2013-01-20|2017|            2017-01-01|          2017-12-31|       2017|     2017|
    |  AEROFLANDES - C.A.|        2013-01-20|2018|            2018-01-01|          2199-12-31|       2018|     2199|
    |          AFGANISTAN|        2014-01-25|2014|            2014-01-25|          2014-12-31|       2014|     2014|
    |          AFGANISTAN|        2014-01-25|2015|            2015-01-01|          2015-12-31|       2015|     2015|
    |          AFGANISTAN|        2014-01-25|2016|            2016-01-01|          2016-12-31|       2016|     2016|
    |          AFGANISTAN|        2014-01-25|2017|            2017-01-01|          2017-12-31|       2017|     2017|
    |          AFGANISTAN|        2014-01-25|2018|            2018-01-01|          2199-12-31|       2018|     2199|
    |AGROFORESTAL MATA...|        2012-01-23|2014|            2012-01-23|          2014-12-31|       2012|     2014|
    |AGROFORESTAL MATA...|        2012-01-23|2015|            2015-01-01|          2015-12-31|       2015|     2015|
    |AGROFORESTAL MATA...|        2012-01-23|2016|            2016-01-01|          2016-12-31|       2016|     2016|
    |AGROFORESTAL MATA...|        2012-01-23|2017|            2017-01-01|          2017-12-31|       2017|     2017|
    |AGROFORESTAL MATA...|        2012-01-23|2018|            2018-01-01|          2199-12-31|       2018|     2199|
    +--------------------+------------------+----+----------------------+--------------------+-----------+---------+
    only showing top 20 rows
    



```python
df_aeropuertos_csv=df_aeropuertos.alias("df_aeropuertos_csv")
```


```python
df_aeropuertos_csv=df_aeropuertos_csv.drop("ano_inicial","ano_final")
```


```python
df_aeropuertos_csv.printSchema()
df_aeropuertos_csv.summary().show()
df_aeropuertos_csv.head(5)
```

    root
     |-- aeropuertos_key: integer (nullable = true)
     |-- iata: string (nullable = true)
     |-- sigla: string (nullable = true)
     |-- nombre: string (nullable = true)
     |-- categoria: string (nullable = true)
     |-- clase: string (nullable = true)
     |-- tipo: string (nullable = true)
     |-- municipio: string (nullable = true)
     |-- departamento: string (nullable = true)
     |-- propietario: string (nullable = false)
     |-- explotador: string (nullable = true)
     |-- resolucion: string (nullable = false)
     |-- fecha_construccion: date (nullable = true)
     |-- fecha_vigencia: date (nullable = true)
     |-- Ano: string (nullable = true)
     |-- latitud: float (nullable = true)
     |-- longitud: float (nullable = true)
     |-- elevacion: string (nullable = true)
     |-- numero_vuelos_origen: integer (nullable = true)
     |-- longitud_pista: float (nullable = true)
     |-- ancho_pista: float (nullable = true)
     |-- pbmo: float (nullable = false)
     |-- estado_actual: string (nullable = false)
     |-- fecha_vigencia_inicial: date (nullable = true)
     |-- fecha_vigencia_final: date (nullable = true)
    
    +-------+------------------+----+-----+---------+---------+-----+---------+---------+------------+------------------+-----------------+----------+------------------+-----------------+------------------+------------------+--------------------+------------------+------------------+-----------------+-------------+
    |summary|   aeropuertos_key|iata|sigla|   nombre|categoria|clase|     tipo|municipio|departamento|       propietario|       explotador|resolucion|               Ano|          latitud|          longitud|         elevacion|numero_vuelos_origen|    longitud_pista|       ancho_pista|             pbmo|estado_actual|
    +-------+------------------+----+-----+---------+---------+-----+---------+---------+------------+------------------+-----------------+----------+------------------+-----------------+------------------+------------------+--------------------+------------------+------------------+-----------------+-------------+
    |  count|              1461| 323| 1461|     1461|     1461| 1461|     1461|     1461|        1461|              1461|             1461|      1461|              1461|             1461|              1461|              1461|                1461|              1461|              1461|             1461|         1461|
    |   mean|             731.0|null| null|     null|     null|  4.0|     null|     null|        null|               0.0|             null|       0.0|2016.0465434633813|5.656007543685582|-73.09078672436473| 988.6413415468857|  13264.461327857633|1145.0082135523614|21.677618069815196|3972.075975359343|         null|
    | stddev|421.89868452034784|null| null|     null|     null|  0.0|     null|     null|        null|               0.0|             null|       0.0|1.3973642126523005|2.342837334130854|2.2161840674625197|1461.0524293854064|  157415.06779095015| 1381.206819420859|24.350538770879627|7101.937589395999|         null|
    |    min|                 1| ACD|  7FO| ACAPULCO|Aeródromo|   0B|Aerocivil|  Acacías|    Amazonas|                 0|             ACAF|     2,279|              2014|          -1.7525|          -81.7113|               0.0|                   0|               0.0|               0.0|              0.0|           No|
    |    25%|               366|null| null|     null|     null|  4.0|     null|     null|        null|               0.0|             null|       0.0|            2015.0|           4.3625|          -74.8308|             377.0|                   0|             209.0|               4.0|            500.0|         null|
    |    50%|               731|null| null|     null|     null|  4.0|     null|     null|        null|               0.0|             null|       0.0|            2016.0|           5.2897|          -72.7478|             567.0|                   2|             702.0|              14.0|           2000.0|         null|
    |    75%|              1096|null| null|     null|     null|  4.0|     null|     null|        null|               0.0|             null|       0.0|            2017.0|           6.8964|          -71.6004|             796.0|                 250|            1535.0|              30.0|           3500.0|         null|
    |    max|              1461| VVC|  ZPS|YARIGUIES| Regional|   UL|  Público| Zapatoca|     Vichada|YOLANDA CAMACHO V.|VITIS OLEI S.A.S.|         0|              2018|          13.3572|          -67.0776|             992.0|             5057074|           12279.0|             169.0|          63196.0|           Si|
    +-------+------------------+----+-----+---------+---------+-----+---------+---------+------------+------------------+-----------------+----------+------------------+-----------------+------------------+------------------+--------------------+------------------+------------------+-----------------+-------------+
    





    [Row(aeropuertos_key=1, iata=None, sigla='ACP', nombre='ACAPULCO', categoria='Aeródromo', clase='1A', tipo='Aerocivil', municipio='Nunchía', departamento='Casanare', propietario='YOLANDA CAMACHO V.', explotador='MARIA A. PACHECO OCHOA', resolucion=' 4895,000', fecha_construccion=datetime.date(2011, 1, 6), fecha_vigencia=datetime.date(2014, 1, 9), Ano='2014', latitud=5.408599853515625, longitud=-71.86940002441406, elevacion='656.0', numero_vuelos_origen=0, longitud_pista=84.0, ancho_pista=15.0, pbmo=2000.0, estado_actual='No', fecha_vigencia_inicial=datetime.date(2011, 1, 6), fecha_vigencia_final=datetime.date(2014, 12, 31)),
     Row(aeropuertos_key=2, iata=None, sigla='ACP', nombre='ACAPULCO', categoria='Aeródromo', clase='1A', tipo='Privado', municipio='Nunchía', departamento='Casanare', propietario='YOLANDA CAMACHO V.', explotador='MARIA A. PACHECO OCHOA', resolucion=' 4895,000', fecha_construccion=datetime.date(2011, 1, 6), fecha_vigencia=datetime.date(2014, 1, 9), Ano='2015', latitud=5.408599853515625, longitud=-71.86940002441406, elevacion='656.0', numero_vuelos_origen=0, longitud_pista=43.0, ancho_pista=15.0, pbmo=2000.0, estado_actual='No', fecha_vigencia_inicial=datetime.date(2015, 1, 1), fecha_vigencia_final=datetime.date(2015, 12, 31)),
     Row(aeropuertos_key=3, iata=None, sigla='ACP', nombre='ACAPULCO', categoria='Aeródromo', clase='1A', tipo='Público', municipio='Nunchía', departamento='Casanare', propietario='YOLANDA CAMACHO V.', explotador='MARIA A. PACHECO OCHOA', resolucion=' 4895,000', fecha_construccion=datetime.date(2011, 1, 6), fecha_vigencia=datetime.date(2014, 1, 9), Ano='2016', latitud=5.408599853515625, longitud=-71.86940002441406, elevacion='656.0', numero_vuelos_origen=0, longitud_pista=10.0, ancho_pista=23.0, pbmo=2000.0, estado_actual='No', fecha_vigencia_inicial=datetime.date(2016, 1, 1), fecha_vigencia_final=datetime.date(2016, 12, 31)),
     Row(aeropuertos_key=4, iata=None, sigla='ACP', nombre='ACAPULCO', categoria='Aeródromo', clase='1A', tipo='Público', municipio='Nunchía', departamento='Casanare', propietario='YOLANDA CAMACHO V.', explotador='MARIA A. PACHECO OCHOA', resolucion=' 4895,000', fecha_construccion=datetime.date(2011, 1, 6), fecha_vigencia=datetime.date(2014, 1, 9), Ano='2017', latitud=5.408599853515625, longitud=-71.86940002441406, elevacion='656.0', numero_vuelos_origen=0, longitud_pista=1502.0, ancho_pista=16.0, pbmo=2000.0, estado_actual='No', fecha_vigencia_inicial=datetime.date(2017, 1, 1), fecha_vigencia_final=datetime.date(2017, 12, 31)),
     Row(aeropuertos_key=5, iata=None, sigla='ACP', nombre='ACAPULCO', categoria='Aeródromo', clase='1A', tipo='Aerocivil', municipio='Nunchía', departamento='Casanare', propietario='YOLANDA CAMACHO V.', explotador='MARIA A. PACHECO OCHOA', resolucion=' 4895,000', fecha_construccion=datetime.date(2011, 1, 6), fecha_vigencia=datetime.date(2014, 1, 9), Ano='2018', latitud=5.408599853515625, longitud=-71.86940002441406, elevacion='656.0', numero_vuelos_origen=0, longitud_pista=1903.0, ancho_pista=27.0, pbmo=2000.0, estado_actual='Si', fecha_vigencia_inicial=datetime.date(2018, 1, 1), fecha_vigencia_final=datetime.date(2199, 12, 31))]




```python
#Exportar
df_aeropuertos_csv.toPandas().to_csv('aeropuertos_v4.csv',index=False)


```


```python
#Tipo de equipo
```


```python
df_tipo_equipo_fuente = dfe.alias("df_tipo_equipo_fuente")
```


```python
df_tipo_equipo_fuente.show(5)
```

    +-------------------+-----------+----------+-----------+----------+--------------------+--------------+---+
    |AircraftDescription|Description|Designator|EngineCount|EngineType|    ManufacturerCode| ModelFullName|WTC|
    +-------------------+-----------+----------+-----------+----------+--------------------+--------------+---+
    |          LandPlane|        L2J|      J328|          2|       Jet|328 SUPPORT SERVICES|Dornier 328JET|  M|
    |          LandPlane|        L1P|      UL45|          1|    Piston|              3XTRIM|     450 Ultra|  L|
    |          LandPlane|        L1P|      UL45|          1|    Piston|              3XTRIM|         Ultra|  L|
    |          LandPlane|        L1P|      TR55|          1|    Piston|              3XTRIM|    550 Trener|  L|
    |          LandPlane|        L1P|      TR55|          1|    Piston|              3XTRIM|      Trener  |  L|
    +-------------------+-----------+----------+-----------+----------+--------------------+--------------+---+
    only showing top 5 rows
    



```python
# Verificación de datos nulos
df_tipo_equipo_fuente.select([count(when(isnan(c) | col(c).isNull(), c)).alias(c) for c in df_tipo_equipo_fuente.columns]).show()
```

    +-------------------+-----------+----------+-----------+----------+----------------+-------------+---+
    |AircraftDescription|Description|Designator|EngineCount|EngineType|ManufacturerCode|ModelFullName|WTC|
    +-------------------+-----------+----------+-----------+----------+----------------+-------------+---+
    |                  0|          0|         0|          0|         0|               0|            0|  0|
    +-------------------+-----------+----------+-----------+----------+----------------+-------------+---+
    



```python
df_tipo_equipo_fuente = df_tipo_equipo_fuente.selectExpr('Designator as tipo_equipo','AircraftDescription as tipo_aeronave',
                                                         'Description as codigo_descripcion', 'EngineCount',
                                                         'EngineType as numero_motores', 'ManufacturerCode as fabricante',
                                                         'WTC')
df_tipo_equipo_fuente = df_tipo_equipo_fuente.distinct()

#Se utiliza un Window para extraer, del dataframe pasado por parámetro #Es decir, por cada llave natural, extrae la última versión.
df2_tipo_equipo_fuente = df_tipo_equipo_fuente.alias('df2_tipo_equipo_fuente')
window = Window.partitionBy(df2_tipo_equipo_fuente['tipo_equipo']).orderBy(df2_tipo_equipo_fuente['fabricante'].desc())
df2_tipo_equipo_fuente = df2_tipo_equipo_fuente.select('*', f.rank().over(window).alias('rank')).filter(f.col('rank') == 1) 
df2_tipo_equipo_fuente = df2_tipo_equipo_fuente.drop('rank')
print((df2_tipo_equipo_fuente.count(), len(df2_tipo_equipo_fuente.columns)))
df2_tipo_equipo_fuente.schema.names
```

    (2640, 7)





    ['tipo_equipo',
     'tipo_aeronave',
     'codigo_descripcion',
     'EngineCount',
     'numero_motores',
     'fabricante',
     'WTC']




```python
df_tipo_equipo_fuente =df_tipo_equipo_fuente.sort("tipo_equipo")
```


```python
#Agregar columna key
df_tipo_equipo_fuente = df_tipo_equipo_fuente.withColumn(
    "tipo_equipo_key",
    row_number().over(Window.orderBy(monotonically_increasing_id()))
)

```


```python
df_tipo_equipo_fuente.summary().show()

df_tipo_equipo_fuente.head(5)
```

    +-------+-----------+-------------+------------------+------------------+--------------------+--------------------+----+------------------+
    |summary|tipo_equipo|tipo_aeronave|codigo_descripcion|       EngineCount|      numero_motores|          fabricante| WTC|   tipo_equipo_key|
    +-------+-----------+-------------+------------------+------------------+--------------------+--------------------+----+------------------+
    |  count|       4113|         4113|              4113|              4113|                4113|                4113|4113|              4113|
    |   mean|       null|         null|              null|1.3782534663099002|                null|                null|null|            2057.0|
    | stddev|       null|         null|              null|0.6746749888689957|                null|                null|null|1187.4651573835756|
    |    min|       A002|    Amphibian|               A1P|                 1|            Electric|328 SUPPORT SERVICES|   H|                 1|
    |    25%|       null|         null|              null|               1.0|                null|                null|null|              1029|
    |    50%|       null|         null|              null|               1.0|                null|                null|null|              2057|
    |    75%|       null|         null|              null|               2.0|                null|                null|null|              3085|
    |    max|       ZULU|    Tilt-wing|               T2T|                 C|Turboprop/Turboshaft|       ZLIN AVIATION|   M|              4113|
    +-------+-----------+-------------+------------------+------------------+--------------------+--------------------+----+------------------+
    





    [Row(tipo_equipo='A002', tipo_aeronave='Gyrocopter', codigo_descripcion='G1P', EngineCount='1', numero_motores='Piston', fabricante='IRKUT', WTC='L', tipo_equipo_key=1),
     Row(tipo_equipo='A1', tipo_aeronave='LandPlane', codigo_descripcion='L1P', EngineCount='1', numero_motores='Piston', fabricante='DOUGLAS', WTC='M', tipo_equipo_key=2),
     Row(tipo_equipo='A10', tipo_aeronave='LandPlane', codigo_descripcion='L2J', EngineCount='2', numero_motores='Jet', fabricante='FAIRCHILD (1)', WTC='M', tipo_equipo_key=3),
     Row(tipo_equipo='A109', tipo_aeronave='Helicopter', codigo_descripcion='H2T', EngineCount='2', numero_motores='Turboprop/Turboshaft', fabricante='DENEL', WTC='L', tipo_equipo_key=4),
     Row(tipo_equipo='A109', tipo_aeronave='Helicopter', codigo_descripcion='H2T', EngineCount='2', numero_motores='Turboprop/Turboshaft', fabricante='LEONARDO', WTC='L', tipo_equipo_key=5)]





```python
#Exportar
df_tipo_equipo_fuente.toPandas().to_csv('tipo_equipo_v4.csv',index=False)
```


```python
#Tabla de hechos
fact_vuelos = dfv.alias("fact_vuelos")

```


```python
#Cambio del tipo de columna
fact_vuelos = fact_vuelos.withColumn("vuelos",fact_vuelos["vuelos"].cast('int'))
fact_vuelos = fact_vuelos.withColumn("sillas",fact_vuelos["sillas"].cast('int'))
fact_vuelos = fact_vuelos.withColumn("pasajeros",fact_vuelos["pasajeros"].cast('int'))
fact_vuelos = fact_vuelos.withColumn("carga_ofrecida",fact_vuelos["carga_ofrecida"].cast(FloatType()))
fact_vuelos = fact_vuelos.withColumn("carga_bordo",fact_vuelos["carga_bordo"].cast(FloatType()))
fact_vuelos = fact_vuelos.withColumn("ano",fact_vuelos["ano"].cast(StringType()))
fact_vuelos = fact_vuelos.withColumn("mes",fact_vuelos["mes"].cast(StringType()))
```


```python
#
fact_vuelos = fact_vuelos.fillna({'sillas': 0, 'pasajeros': 0})
fact_vuelos = fact_vuelos.withColumn('trafico', regexp_replace('trafico', 'nan', 'N'))
```


```python
ajuste_mes = {'1':'01', '2':'02', '3':'03', '4':'04', '5':'05', '6':'06', '7':'07', '8':'08', '9':'09'}
fact_vuelos = fact_vuelos.na.replace(ajuste_mes,2,'mes')
```


```python
#Incluir foreign keys
key_fecha=fecha.alias("fecha")


```


```python
#Fecha
fact_vuelos = fact_vuelos.join(key_fecha, ["ano","mes"] )


```


```python
#Empresa
key_empresa=empresa.alias("key_empresa")
```


```python
fact_vuelos = fact_vuelos.join(key_empresa, ["empresa"] )

```


```python
#Tipo de vuelo
key_tipo_de_vuelo=tipo_de_vuelo.alias("key_tipo_de_vuelo")
```


```python
fact_vuelos = fact_vuelos.join(key_tipo_de_vuelo, ["tipo_vuelo"] )
```


```python
#Trafico
key_trafico=trafico.alias("key_trafico")
```


```python
fact_vuelos = fact_vuelos.join(key_trafico, ["trafico"] )
```


```python
#Aeropuertos
key_aeropuertos=df_aeropuertos.alias("key_aeropuertos")
```


```python
key_aeropuertos =key_aeropuertos.selectExpr("iata as origen_b","aeropuertos_key as origen_key", "ano_inicial","ano_final") 
```


```python
fact_vuelos=fact_vuelos.join(key_aeropuertos, [(fact_vuelos.origen==key_aeropuertos.origen_b)&(fact_vuelos.ano >= key_aeropuertos.ano_inicial)&(fact_vuelos.ano <= key_aeropuertos.ano_final)])
```


```python
fact_vuelos = fact_vuelos.drop("origen_b","ano_inicial","ano_final" )
```


```python
key_aeropuertos2=df_aeropuertos.alias("key_aeropuertos2")
```


```python
key_aeropuertos2 =key_aeropuertos2.selectExpr("iata as destino_b","aeropuertos_key as destino_key","ano_inicial","ano_final") 
```


```python
fact_vuelos=fact_vuelos.join(key_aeropuertos2, [(fact_vuelos.destino==key_aeropuertos2.destino_b)&(fact_vuelos.ano >= key_aeropuertos2.ano_inicial)&(fact_vuelos.ano <= key_aeropuertos2.ano_final)])
```


```python
fact_vuelos = fact_vuelos.drop("origen_b","ano_inicial","ano_final" )
```


```python
#Tipo de equipo
key_tipo_equipo=df_tipo_equipo_fuente.alias("key_tipo_equipo")

```


```python
fact_vuelos = fact_vuelos.join(key_tipo_equipo,["tipo_equipo"] )
```


```python
#Transformación tabla de hechos
fact_vuelos= fact_vuelos.select("vuelos","sillas","pasajeros","carga_ofrecida","carga_bordo","fecha_key", "empresa_key", "tipo_de_vuelo_key", "trafico_key", "origen_key", "destino_key", "tipo_equipo_key")
```


```python
#Agregar columna key
fact_vuelos = fact_vuelos.withColumn(
    "vuelos_key",
    row_number().over(Window.orderBy(monotonically_increasing_id()))
)

```

```python
fact_vuelos.toPandas().to_csv('fact_vuelos_v4.csv',index=False)

```



## Parte 3: Resultado final de la base de datos.
* Estadísticas sobre filas y columnas
* Ejemplos de los registros insertados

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
