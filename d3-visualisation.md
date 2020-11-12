# Interactieve map

![concept sketch](images/concept_sketch.PNG)

Check [hier](https://github.com/SimonPlanje/frontend-data/wiki/Debrief) de omschrijving van mijn concept zodat je de visualisatie goed kan volgen en snapt welke keuzes ik maak in mijn proces.

## Opschonen van de RDW data

Ik ben begonnen met het opschonen en formateren van de RDW data zodat ik deze kan gebruiken binnen mijn visualisatie. De code hiervan is [hier](https://github.com/SimonPlanje/frontend-data/blob/c3733c91b64363f0b74466aba990f7e7ed010f93/index.js#L20) te vinden, en mijn documentatie en leerdoelen [hier](https://github.com/SimonPlanje/frontend-data/wiki/Opschonen-Data#rdw-data).

## d3: Nederland weergeven als svg

Ik wil een map gaan maken, mijn eerste stap is het weergeven van Nederland als geoKaart, zodat ik hierop mijn datapunten kan gaan plotten.
Voor deze stappen heb ik [deze](https://www.youtube.com/watch?v=Qw6uAg3EO64&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=15) Curran Course gevolgd en de nuttige stappen betrokken op mijn eigen project.

Als eerste stap worden alle svg items geselecteerd om hier later de data aan te kunnen koppelen. Ook wordt hier bepaald hoe de kaart er uit komt te zien 'projectiontype' en wordt de kaart geschaald naar een zichtbare grootte.

```js
//Hier worden alle svg geselecteerd zodat je daar later de data aan kan koppelen
const svg = d3.select("svg");

//hier wordt de variable van de projection aan gemaakt om aan te geen hoe je de map wil weergeven ('projectiontype'). geoMercator is een d3 functie die een platte kaart terug geeft.

const projection = d3
  .geoMercator()
  .center([6, 52]) // en met center kan je de volledige kaart verplaatsen naar waar nodig
  .scale(5000); // Scale wordt gebruikt om wat in te zoomen
const pathGenerator = d3.geoPath().projection(projection);

// geoPath will convert the data path into an svg path string that we can use on svg paths
```

Ik heb in plaats van de wereldkaart een API gevonden die de Nederlandse kaart als svg weergeeft.  
source: https://cartomap.github.io/nl/wgs84/gemeente_2020.topojson

In het volgnde stuk code wordt de dataset gecombineerd met de svg selectie. Er wordt een path toegevoegd met als waarde de data uit de dataset. Ook wordt een class toegevoegd zodat de svg kan worden gestyled in de css, en een title (naam van de gemeente) zodat je in de visualisatie iets per gemeente zou kunnen doen.

```js
d3.json("https://cartomap.github.io/nl/wgs84/gemeente_2020.topojson").then(
  (data) => {
    const gemeentes = topojson.feature(data, data.objects.gemeente_2020);

    g.selectAll("path")
      .data(gemeentes.features)
      .enter()
      .append("path")
      .attr("class", "gemeente")
      .attr("d", pathGenerator)
      .append("title")
      .text((d) => d.properties.statnaam);
  }
);
```

Zo ziet het object er uit van 1 gemeente in de dataset. De arcs worden gebruikt om de gemeente te tekenen met d3 en de statsnaam wordt als tilte toegevoegd aan dit figuur.

```json
{
   "statcode":"GM0184",
   "statnaam":"Urk",
   "jrstatcode":"2020GM0184",
   "rubriek":"gemeente",
   "FID":"cbs_gemeente_2020_gegeneraliseerd.43"
},
"id":"GM0184"
},
{
   "arcs":[
      [
         -121,
         -176,
         184,
         185,
         186,
         -139,
         187,
         -178
      ]
   ]}
```
