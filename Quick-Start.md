## CARTO GL Style Guide

### About this Guide
This guide covers the properties, expressions, and functions that are available to style data-driven maps with CARTO GL.

### Acess Layers
Whether an attribute is a string or number, append it with a `$` to access:
```
$category (string)
$amount (number)
```

### Style Properties
There are a set of basic styling properties for visualization.

#### `color`
+ the color of the feature being drawn
+ geometry type: point, line, polygon
+ can be defined in rgb, rgba, hsl, hsla, hsv, hsva, hex values, and named HTML colors
+ accepts CARTOColor and Colorbrewer scheme names
+ default: `rgba(0, 1, 0, 0.5)`

```
color: rgba(133, 75, 227, 1) 
color: hsv(0.7, 0.6, 0.8)
color: ramp($category,Prism)
```
_Note: HSV values range from `0-1`_

#### `width`
+ the marker width of points,line width of line features and/or outline width of polygon features
+ geometry type: point, line, polygon
+ default: 0
```
width: 3
```

#### `strokeColor`
+ the outline color of point features
+ geometry: point
+ can be defined in rgb, rgba, hsl, hsla, hsv, hsva, hex values, and named HTML colors
+ default: 

#### `strokeWidth`
+ the outline width of point features
+ geometry: point

### Points

#### Simple
```
width: 3
```
#### Category Color
```
width: 3
color: ramp($species,prism)
```
[example](https://cartodb.github.io/renderer-prototype/example/mapbox.html#eyJhIjoiYnJvb2tseW5fdHJlZXNcbiIsImIiOiI0ZDIxMjM3NTM4NmJhZjFhMDliYjgyNjA4YzY0ODIxODhkYTNhNWIwIiwiYyI6Im1hbWF0YWFrZWxsYSIsImQiOiJjYXJ0by5jb20iLCJlIjoid2lkdGg6IDNcbmNvbG9yOiByYW1wKCRzcGVjaWVzLHByaXNtKVxuXG5cblxuXG5cblxuIiwiZiI6eyJsbmciOi03My45ODM2ODc2MTU2MDI0MywibGF0Ijo0MC42OTA1NDkxMTE5MDV9LCJnIjoxMS41NDY0Mjg5MzczNzI5OTR9)

#### Category Assigned to Color
```
width: 3
color: ramp(buckets($species,"ZESE","UNK","SYRE","PLAC"),prism)
```
[example](https://cartodb.github.io/renderer-prototype/example/mapbox.html#eyJhIjoiYnJvb2tseW5fdHJlZXNcbiIsImIiOiI0ZDIxMjM3NTM4NmJhZjFhMDliYjgyNjA4YzY0ODIxODhkYTNhNWIwIiwiYyI6Im1hbWF0YWFrZWxsYSIsImQiOiJjYXJ0by5jb20iLCJlIjoid2lkdGg6IDNcbmNvbG9yOiByYW1wKGJ1Y2tldHMoJHNwZWNpZXMsXCJaRVNFXCIsXCJVTktcIixcIlNZUkVcIixcIlBMQUNcIikscHJpc20pXG5cblxuXG5cblxuXG4iLCJmIjp7ImxuZyI6LTczLjk3MTg1NzkwOTUwODYzLCJsYXQiOjQwLjY1Njg1OTA0OTA3Nzc1fSwiZyI6MTIuMjYwMzc0NDY5MjYwMjg1fQ==)

#### Most Common Categories

```
width: 5
color: ramp(MODE($species),bold)
```
[example](https://cartodb.github.io/renderer-prototype/example/mapbox.html#eyJhIjoiYnJvb2tseW5fdHJlZXNcbiIsImIiOiI0ZDIxMjM3NTM4NmJhZjFhMDliYjgyNjA4YzY0ODIxODhkYTNhNWIwIiwiYyI6Im1hbWF0YWFrZWxsYSIsImQiOiJjYXJ0by5jb20iLCJlIjoid2lkdGg6IDVcbmNvbG9yOiByYW1wKE1PREUoJHNwZWNpZXMpLGJvbGQpXG5cblxuXG5cblxuXG5cbiIsImYiOnsibG5nIjotNzMuOTQ5NTg1Njk1Mzc0ODIsImxhdCI6NDAuNjczMjU5NDE2MDE2Mjl9LCJnIjoxNC40NDI2MzI0Mzk0MTg1MjN9)

#### Classed Color
```
width: 3
color: ramp(quantiles($diameter,6),emrld)
```
[example](https://cartodb.github.io/renderer-prototype/example/mapbox.html#eyJhIjoiYnJvb2tseW5fdHJlZXNcbiIsImIiOiI0ZDIxMjM3NTM4NmJhZjFhMDliYjgyNjA4YzY0ODIxODhkYTNhNWIwIiwiYyI6Im1hbWF0YWFrZWxsYSIsImQiOiJjYXJ0by5jb20iLCJlIjoid2lkdGg6IDNcbmNvbG9yOiByYW1wKHF1YW50aWxlcygkZGlhbWV0ZXIsNiksZW1ybGQpXG5cblxuXG5cblxuXG4iLCJmIjp7ImxuZyI6LTczLjk3MTg1NzkwOTUwODYzLCJsYXQiOjQwLjY1Njg1OTA0OTA3Nzc1fSwiZyI6MTIuMjYwMzc0NDY5MjYwMjg1fQ==)
#### Classed Size
DAVID HELP
#### Unclassed Color
```
width: 4
color: ramp($diameter,geyser,10,50)
```
[example](https://cartodb.github.io/renderer-prototype/example/mapbox.html#eyJhIjoiYnJvb2tseW5fdHJlZXNcbiIsImIiOiI0ZDIxMjM3NTM4NmJhZjFhMDliYjgyNjA4YzY0ODIxODhkYTNhNWIwIiwiYyI6Im1hbWF0YWFrZWxsYSIsImQiOiJjYXJ0by5jb20iLCJlIjoid2lkdGg6IDRcbmNvbG9yOiByYW1wKCRkaWFtZXRlcixnZXlzZXIsMTAsNTApXG5cblxuXG5cblxuXG5cbiIsImYiOnsibG5nIjotNzMuOTY3MDcxNDU4MTkxMTMsImxhdCI6NDAuNzAzMTkyNDkwNzYwNjd9LCJnIjoxMi4wMjE0MDI2NDkwODkxMDN9)
#### Unclassed Size
DAVID HELP
```
width: sqrt($amount)
```
### Polygons

#### Simple
```
color: hsv(0.6,1,1)
```
#### Categories


#### Classed Choropleth

#### Manual Classification

#### Unclassed Choropleth
```
color: ramp($hispanic_o/$total_pop,ag_sunset)
```
```
color: ramp($perc_asian,ag_grnyl,0,20)
```