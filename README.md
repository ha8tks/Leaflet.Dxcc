# Leaflet.Dxcc
### What is this?
Draw all 340 [DXCC entities](https://en.wikipedia.org/wiki/DX_Century_Club) on a Leaflet map: coloured areas, borders and the main prefix of each entity.
>*The borders come from OpenStreetMap, clipped to the coastline. A border shared by two entities is stored and drawn once, so neighbours always fit. The data is built into the javascript file: nothing else has to be loaded.*
### Demo anyone?
[Have a look](https://ha8tks.github.io/Leaflet.Dxcc/examples/)
### Usage example
Include the dxcc javascript file:
```html
<script src="https://ha8tks.github.io/Leaflet.Dxcc/src/L.Dxcc.js"></script>
```
After instantiating the map:
```js
L.dxcc().addTo(map);
```
### Options
- **fill**: Fill the entities. Default `true`
- **prefixes**: Show the main prefixes. Default `true`
- **borderColor**: The color of the borders. Default `rgba(90, 20, 20, 0.85)`
- **borderWidth**: The width of the borders. Default `0.8`
- **labelFont**: The font of the prefixes. Default `bold 12px Arial, sans-serif`
- **labelColor**: The color of the prefixes. Default `#1a1a1a`
- **highlightColor**: The fill of the highlighted entity. Default `rgb(255, 210, 60)`
- **color**: `function (index, entity)` returning the fill color of an entity. Default: light, opaque hues
- **url**, **labelsUrl**: load the data from these files instead of the built-in data
### Methods
- **setFill(bool)**, **setPrefixes(bool)**: switch the fill / the prefixes
- **setHighlight(index)**: highlight an entity (`-1`: none)
- **entityAt(latlng)**: index of the entity under a point, or `-1`
- **getEntities()**: `[{ code, name, prefix }]`, the DXCC code, name and main prefix of every entity
### Events
- **load**: the data is ready, **error**: it could not be loaded
### Notes
- Needs a browser with `DecompressionStream` (all current browsers).
- The file is 1.5 MB (1.2 MB when the web server compresses it).
- Islands smaller than about 20 km are left out, except when the island is the entity itself.
### License
- The code: MIT.
- The border data: © OpenStreetMap contributors, [ODbL](https://opendatacommons.org/licenses/odbl/1-0/) (with the osmdata.openstreetmap.de land polygons).
- The main prefixes: from the cty.csv of the [Contest Country Files](https://www.country-files.com/) (MIT-style license).
