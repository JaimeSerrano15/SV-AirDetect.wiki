# Manual Técnico

1. Base teórica
2. Desarrollo Web

# Base teórica
## 1.1. Análisis del problema
La exposición a altos niveles de contaminación del aire puede causar una variedad de resultados adversos a la salud. La contaminación del aire puede aumentar el riesgo de infecciones respiratorias, enfermedades cardíacas, accidentes cerebro vasculares y cáncer de pulmón.

A pesar de que El Salvador no pueda ser considerado un país en donde el desarrollo industrial predomine en todo su territorio, si es verdad que los índices de contaminación en general han aumentado en los últimos años, siendo observable en la contaminación presente en ríos y lagos, calles y parques, así como también bosques y montañas. Pero la contaminación del aire no es muy sencilla de detectar, debido a que en primera instancia no es posible detectarla a simple vista.

Es por ello que herramientas como "Air Detect" son muy útiles para conocer el nivel de contaminación, consecuencia de múltiples factores, que se encuentran en el aire que se respira día con día. Air Detect permite observar el cambio de niveles de compuestos presentes en el aire en relación con el tiempo, para así tener una idea de cómo las acciones en los diferentes departamentos del país podrían o no estar afectando al medio ambiente, más en específico, a la calidad del aire.
## 1.2. Recopilación de datos
Air Detect como tal no posee ningún equipo de reconocimiento y/o sensores que se encarguen de monitorear las particulas del aire, sino que la información utilizada se basa en una recopilación de diferentes fuentes tanto nacionales como internacionales que se encargan de la recolección, análisis y presentación de estos datos.

Para la versión 1.0. de Air Detect, se tuvieron en cuenta las siguientes fuentes de datos: 
- [MARN, Ministerio del Medio Ambiente y Recursos Naturales de El Salvador](https://www.snet.gob.sv/ver/meteorologia/monitoreo/calidad+del+aire/)
- [AccuWeather](https://www.accuweather.com/es/sv/san-salvador/130669/air-quality-index/130669)
- [IQAir](https://www.iqair.com/el-salvador/san-salvador)
- [Plume Labs - Air Report](https://air.plumelabs.com/air-quality-in-San%20Salvador-f2c9)
- [Datos Macro](https://datosmacro.expansion.com/energia-y-medio-ambiente/emisiones-co2/el-salvador)

En base a todos estos repertorios de información se hizo un compilado de la misma para así obtener la información que sería utilizada para construir archivo que contiene el modelo de la capa geográfica que contiene los datos relacionados a los elementos a analizar, el año de análisis y el valor obtenido.

## 1.3. Datos seleccionados

El aplicativo Web basa toda su información, tanto como geográfica como de análisis, en un archivo geoJSON (https://cartographyvectors.com/map/1439-el-salvador-with-regions) el cual contiene la información necesaria para renderizar los diferentes departamentos de El Salvador, asignando a su vez información importante como lo es su nombre, densidad y, en relación a la herramienta, datos anuales de compuestos como el nivel de Ozono, el nivel de partícula fina, entre otros.

# Desarrollo Web
## 2.1. Librerías utilizadas

La plataforma Web ha sido construida utilizando diferentes librerías y lenguajes de programación para la elaboración del visor geográfico, el gráfico de análisis y la lógica general del funcionamiento de todo el aplicativo.

Las principales librerías utilizadas fueron las siguientes: 
- [Leaflet](https://leafletjs.com/)
- [ChartJS](https://www.chartjs.org/)

## 2.2. *Templates* de página Web

La plataforma consta de dos páginas principales: 
1. La página *Home* la cual contiene información general acerca del proyecto y el impacto que tiene en el análisis de la calidad del aire
2. La página *Map* que contiene el visor Web junto con todas las funcionalidades de la selección de años y elementos a utilizar, así como también, un diagrama resumen dinámico de la información presentada

## 2.3. Visor Geográfico

El visor geográfico presentado 
