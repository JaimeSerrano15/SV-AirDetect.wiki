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
- [Centro de Información y Documentación del MARN](https://cidoc.marn.gob.sv/resultados/)
- [IndexMundi](https://www.indexmundi.com/es/datos/el-salvador/indicador/EN.ATM.PM25.MC.M3)
- [AQI](https://www.aqi.in/dashboard/El-Salvador/san-salvador/San-Salvador)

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

El visor geográfico presentado en la pestaña *Map* fue construido gracias a Leaflet, utilizando el caso de estudio que se basa en la creación de un mapa coroplético, es decir, un tipo de mapa temático en donde las diferentes áreas del mismo se colorean en función de un elemento a analizar.

Leaflet consta de múltiples funciones que hicieron posible el desarrollo de un mapa de ese estilo. A continuación se presentarán las funciones principales utilizadas para la construcción y renderización del mismo.

### Inicialización del mapa
```
var map = L.map('map').setView([13.65, -89.17], 9);
```
### Función para actualizar el controlador de información departamental en el mapa

```
info.onAdd = function (map) {
    this._div = L.DomUtil.create('div', 'info');
    this.update();
    return this._div;
};
```
### Función para devolver la data respectiva a la capa anual y del compuesto seleccionado

```
const selectedLayer = (data) => {
    //console.log(data);
    const labels = mainLayer.split(" ");
    const year_label = labels.length - 1;
    console.log(labels);
    return (data[`${labels[2]}_${labels[year_label]}`])
};
```

### Función que actualiza el controlador de la información departamental para mostrar los datos de la capa seleccionada

```
info.update = function (props) {
    const selLayer = props && selectedLayer(props);
    this._div.innerHTML = `<h4>${mainLayer}</h4>` +  (props ?
        '<b>' + props.name + '</b><br />' + (selLayer ? selLayer : 'X') + ' μg / m<sup>3</sup>' : 'Coloque el cursor sobre el Departamento');
};

```

### Función que devuelve el color relacionado al rango que se encuentra el compuesto analizado

```
function getColor(d) {
    console.log(d);
    return d >= 150  ? '#be21cc' :
        d >= 100  ? '#941f04' :
        d >= 50  ? '#e0570d' :
        d >= 20   ? '#dade0b' :
        d >= 0   ? '#0d99a3' : '#FFEDA0';
}
```
### Funciones para resaltar el departamento el cual se encuentra seleccionado

```
function style({properties}) {
    return {
        weight: 2,
        opacity: 1,
        color: 'white',
        dashArray: '3',
        fillOpacity: 0.7,
        fillColor: getColor(selectedLayer(properties))
    };
}

function highlightFeature(e) {
    var layer = e.target;

    layer.setStyle({
        weight: 5,
        color: '#666',
        dashArray: '',
        fillOpacity: 0.7
    });

    if (!L.Browser.ie && !L.Browser.opera && !L.Browser.edge) {
        layer.bringToFront();
    }

    info.update(layer.feature.properties);
}

function resetHighlight(e) {
    geojson.resetStyle(e.target);
    info.update();
}

function zoomToFeature(e) {
    map.fitBounds(e.target.getBounds());
}
function onEachFeature(feature, layer) {
    layer.on({
        mouseover: highlightFeature,
        mouseout: resetHighlight,
        click: zoomToFeature
    });
}
```
### Extrayendo la información del archivo geoJSON y asignando la capa seleccionada por el usuario

```
geojson = L.geoJson(departamentos, {
    style: style,
    onEachFeature: onEachFeature
}).addTo(map);

map.on("baselayerchange", ({layer}) => {
    mainLayer = document.querySelector("input[class=leaflet-control-layers-selector]:checked + span")
    .innerHTML.trim();
    layer.setStyle(style);
});

geoAux = L.geoJson(departamentos, {
    style: style,
    onEachFeature: onEachFeature
});
```

### Agregando selector de años y compuestos

```
for (let year = 2018; year <= 2022; year++) {
    years_labels.push({
        label: `${year}`,
        collapsed: true,
        children: [
            {label: `Nivel de Ozono ${year}`, layer: geoAux},
            {label: `Nivel de Particula Fina ${year}`, layer: geoAux},
            {label: `Nivel de Materia Particulada ${year}`, layer: geoAux},
            {label: `Nivel de Monoxido de Carbono ${year}`, layer: geoAux},
        ],
    });
}

L.control.layers.tree(years_labels).addTo(map);

```

### Agregando leyenda de rangos

```
var legend = L.control({position: 'bottomleft'});

legend.onAdd = function (map) {

    let div = L.DomUtil.create('div', 'info legend');
    let grades = [0, 20, 50, 100, 150, 250];
    let labels = ["<h3><strong>Rangos</Strong></h3><br>"];
    let colors = ["#0d99a3","#dade0b","#e0570d","#941f04","#be21cc","#3d0342"]
    let from, to;

    for (let i = 0; i < grades.length - 1; i++) {
        from = grades[i];
        to = grades[i + 1];

        labels.push(
            `<i class="material-icons icon" style="font-size:25px;color:${colors[i]};text-shadow:2px 2px 4px #000000;">cloud</i>`
            + "<p> " + from + (to ? ' &ndash; ' + to : '+') + "</p> " + " <br> ");
    }

    div.innerHTML = labels.join('');
    return div;
};

legend.addTo(map);

```

### Agregando leyenda de escalas

```
let legend_scale = L.control({ position: "bottomright"});

legend_scale.onAdd = (map) => {
    let div = L.DomUtil.create('div', 'info legend_scale');
    let labels = ['<h3><strong>Escala de Calidad de Aire</Strong></h3><br>'];

    labels.push(
        "<span> " +
        "Excelente" +
        "</span> " +
        "<span> " +
        "Buena" +
        "</span> " +
        "<span> " +
        "Mala" +
        "</span> " +
        "<span> " +
        "Poco Saludable" +
        "</span> " +
        "<span> " +
        "Muy Poco Saludable" +
        "</span> " +
        "<span> " +
        "Peligrosa" +
        "</span>"
    );
    div.innerHTML = labels.join("<br>");

    return div;
};

legend_scale.addTo(map);
```
## 2.4. Diagrama dinámico

El aplicativo consta con un sencillo pero accesible gráfico de barras, el cual representa el cambio de los compuestos analizados en función de los años, a manera de promedio de estos mismos. Para la construcción de este se utilizaron diferentes funciones de la librería ChartJS.

La funcionalidad se desarrolló de la siguiente manera:

### Definición de la información anual

```
const year_2018 = [
    {x: 'Nivel de Ozono', y:100},
    {x: 'Nivel de Particula Fina', y:200},
    {x: 'Nivel de Materia Particulada', y:300},
    {x: 'Nivel de Monoxido de Carbono', y:400},
];

```

### Definición de la estructura de datos a utilizar

```
const data = {
    datasets: [{
      label: 'Cantidad en el Aire',
      data: year_2018,
      backgroundColor: [
        'rgba(255, 26, 104, 0.2)',
        'rgba(54, 162, 235, 0.2)',
        'rgba(255, 206, 86, 0.2)',
        'rgba(75, 192, 192, 0.2)',
      ],
      borderColor: [
        'rgba(255, 26, 104, 1)',
        'rgba(54, 162, 235, 1)',
        'rgba(255, 206, 86, 1)',
        'rgba(75, 192, 192, 1)',
      ],
      borderWidth: 1
    }]
  };

```
### Definiendo configuración de gráfico

```
const config = {
    type: 'bar',
    data,
    options: {
      scales: {
        x: {
            type: 'category',
        },
        y: {
          beginAtZero: true
        }
      }
    }
  };

```

### Renderización del gráfico

```
const myChart = new Chart(
    document.getElementById('myChart'),
    config
);
```

### Función que actualiza la información del gráfico con el año seleccionado

```
function updateYear() {
    let year = document.getElementById("selected-year").value;

    if (year === 'year_2018') {
        myChart.config.data.datasets[0].data = year_2018;
    }
    if (year === 'year_2019') {
        myChart.config.data.datasets[0].data = year_2019;
    }
    if (year === 'year_2020') {
        myChart.config.data.datasets[0].data = year_2020;
    }
    if (year === 'year_2021') {
        myChart.config.data.datasets[0].data = year_2021;
    }
    if (year === 'year_2022') {
        myChart.config.data.datasets[0].data = year_2022;
    }

    myChart.update();
}
```