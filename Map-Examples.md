## About this Guide

This guide provides guidance to create a variety of common and more advanced thematic map types with CARTO GL.

## Points
The maps below visualize centroids of fire perimeters in California between 1950-2016. Using these points as an example, we can begin to explore the capabilities inside of CARTO GL for data-driven visualizations. 

_Note: These examples show a subset of the original fire perimeters database from [CAL FIRE](http://frap.fire.ca.gov/data/frapgisdata-sw-fireperimeters_download)._

### Simple Rendering
#### `width`

To adjust the point size, use the `width` property. Other properties like point color render using CARTO GL's [defaults](link). 

```
width: 3
```

![screen shot 2018-02-14 at 2 56 20 pm](https://user-images.githubusercontent.com/1566273/36230312-42eb9d06-1197-11e8-9989-27276334aa13.png)

#### `color`
Use the `color` property to color features with one of CARTO GL's [supported color spaces](LINK).

```
width: 3
color: hsv(0.1,1,1)
```

![screen shot 2018-02-14 at 3 12 01 pm](https://user-images.githubusercontent.com/1566273/36230948-75b88882-1199-11e8-9d60-713c1e3905e3.png)
and colored (`color:`) equally, simply showing the location of each feature.

color: ramp($cause_descrip,prism)


## Render by Category
### Points
In the map below, we are visualizing centroids ext
![screen shot 2018-02-14 at 2 18 10 pm](https://user-images.githubusercontent.com/1566273/36228777-6d3517c2-1192-11e8-8b73-4bc68b4e0fcf.png)