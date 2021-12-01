# Entregable 1. Modelo multidimensional

## Diagrama definitivo de los modelos multidimensionales utilizados en el proyecto
![](https://github.com/mroverssi/Recursos/blob/06cfebb27b72e050be0173eae8ad07d28c71b022/Proyecto%20Final/DatabaseDiagramfinalv2.png)
## Descripción con la justificación de los últimos ajustes realizados
Los últimos ajustes al modelo son los relacionados con la dimensión "Tipo de equipo" y los analísis propuestos a partir de está dimensión. 


# Entregable 2. Últimos análisis desarrollados

* Últimos 3 análisis desarrollados que corresponden a los propuestos durante la semana 7 del curso
* Código para poderlos ejecutar
* Descripción corta del análisis e imágenes de los mismos

## Análisis para identificar rutas con mayor cantidad de sillas desaprovechadas


![OLAP Rutas vs Sillas desaprovechadas](https://github.com/mroverssi/Recursos/blob/main/Rutas_Sillas_desaprovechadas_Wiki.png)

## Análisis para identificar la evolución de la cantidad de vuelos con respecto al nivel de riesgo de aeropuertos


![OLAP Vuelos vs Riesgo aeropuertos](https://github.com/mroverssi/Recursos/blob/main/Vuelos_Riesgo_aeropuerto_Wiki.png)

## Análisis para identificar fabricantes y modelos de avión más recurrentes en aeropuertos


![OLAP Vuelos vs Tipo de avión](https://github.com/mroverssi/Recursos/blob/main/Vuelos_Tipo_avion_Wiki.png)

## Análisis para identificar la evolución de la cantidad de vuelos con respecto al nivel de turbulencia que se genera


![OLAP Vuelos vs WTC](https://github.com/mroverssi/Recursos/blob/main/Vuelos_WTC_Wiki.png)

# Entregable 3. Arquitectura de componentes del proyecto

* Diagrama de arquitectura de componentes del proyecto

La arquitectura contiene cuatro componentes que van desde la ingesta de la data hasta el uso de aplicaciones para su análisis, una vez esta ha explorada y se han validado indicadores de la calidad de los datos.
El modelo de arquitectura propuesto permite realizar los análisis requeridos para responder las preguntas del negocio y generar información que permita tomar decisiones, los análisis se desarrollaron a través de Cubos OALP y Tableros de Control, en las herramientas allí descritas.
Una vez se realizan los procesos de ingesta de datos, estos se consolidan en archivos CSV que posteriormente son llevados al repositorio central o DWH donde estructuran los datos y se crean las dimensiones y tablas definidas en el modelo multidimensional.

![png](Recursos/ArquitecturaProyecto.png at main · mroverssi/Recursos (github.com))


* Propuesta de metodología para realizar la última etapa del proyecto

# Entregable 4. Presentación a la junta directiva

Video de máximo 5 minutos mostrando:
* Uso de los análisis realizados
* Actores beneficiados con los análisis
* Acciones o decisiones que pueden tomar esos actores con los análisis
* Publicar en Padlet


# Entregable 5. Evaluación del video de otro grupo

Publicar evaluación en Padlet. Debe incluir comentarios y calificación asociados a los siguientes criterios:
* (80%) Claridad de los análisis realizados, los actores beneficiados con los análisis y las acciones o decisiones que pueden tomar esos actores con los análisis.
* (20%) Lenguaje utilizado, calidad de las imágenes y del sonido
