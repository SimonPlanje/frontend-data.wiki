# Smiley maken met d3 en svg

https://vizhub.com/SimonPlanje/efa5c2b41280402f8678ddd19861f669

Zo wordt d3 aangeroepen in de html

```js
<!DOCTYPE html>
<html>
  <head>
    <link rel="stylesheet" href="style.css">
    <title>Lets make a face :)</title>
    <script src="https://unpkg.com/d3@6.2.0/dist/d3.min.js"></script>
    //Latest version of d3 ^^
  </head>
  <body>
  </body>
</html>
```

## Chaining methods d3

```js
circle.attr("r", height / 3);
//^^short for attribute
//r stands for radius wich is the attribute (first argument)
//value that gets assigned to that radius

circle.attr("cx", width / 2);
//width is 960, so 960 / 2 is in the middle

circle.attr("cy", height / 2);
//height is 500, so 500 / 2 is in the middle

//^^dit kan ook korter met "method chaining"
circle
  .attr("r", height / 3)
  .attr("cx", width / 2)
  .attr("cy", height / 2);

//^^ en het kan ook zo (dit is de meest gebruikte d3 method)
const circle = svg
  .append("circle")
  .attr("r", height / 3)
  .attr("cx", width / 2)
  .attr("cy", height / 2)
  .attr("fill", "lime")
  .attr("stroke", "black");
```

## Eind resultaat van de smiley

![Smiley eindresultaat Curran course](images/endResult_smile.PNG)

```js
import { select, arc } from "d3";

const svg = select("svg");
svg.style("background-color", "orange");

const height = +svg.attr("height");
const width = +svg.attr("width");

const g = svg
  .append("g")
  .attr("transform", `translate(${width / 2}, ${height / 2})`);

const circle = g
  .append("circle")
  .attr("r", height / 3)
  .attr("fill", "lime")
  .attr("stroke", "black");

const eyeSpacing = 130;
const eyeYOffset = -40;
const eyeRadius = 50;
const eyebrowWidth = 90;
const eyebrowHeight = 30;
const eyebrowYOffset = -150;

const eyesGroup = g
  .append("g")
  .attr("transform", `translate(0, ${eyeYOffset})`);

const rightEye = eyesGroup
  .append("circle")
  .attr("r", eyeRadius)
  .attr("cx", -eyeSpacing)
  .attr("cy", eyeYOffset);

const leftEye = eyesGroup
  .append("circle")
  .attr("r", eyeRadius)
  .attr("cx", eyeSpacing)
  .attr("cy", eyeYOffset);

const leftEyebrow = eyesGroup
  .append("rect")
  .attr("x", -eyeSpacing - eyebrowWidth / 2)
  .attr("y", eyebrowYOffset)
  .attr("width", eyebrowWidth)
  .attr("height", eyebrowHeight);

const rightEyebrow = eyesGroup
  .append("rect")
  .attr("x", eyeSpacing - eyebrowWidth / 2)
  .attr("y", eyebrowYOffset)
  .attr("width", eyebrowWidth)
  .attr("height", eyebrowHeight);

const mouth = g.append("path").attr(
  "d",
  arc()({
    innerRadius: 90,
    outerRadius: 100,
    startAngle: Math.PI / 2,
    endAngle: (Math.PI * 3) / 2,
  })
);
```

## Making my first barchart using d3 and svg

![FirstBarChart](imagse/barChartdone.PNG)

https://vizhub.com/SimonPlanje/683eb473a3494bb28867dbc1da357df7?edit=files&file=index.js
