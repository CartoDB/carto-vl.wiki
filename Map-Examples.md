## About this Guide

This guide provides guidance to create a variety of common and more advanced thematic map types with CARTO GL.

## Points
The maps below visualize centroids of fire perimeters in California between 1950-2016. Using these points as an example, we can begin to explore the capabilities inside of CARTO GL for data-driven visualizations. 

_Note: These examples show a subset of the original fire perimeters database from [CAL FIRE](http://frap.fire.ca.gov/data/frapgisdata-sw-fireperimeters_download)._

### Simple Rendering
#### Size

To adjust the point size, use the `width` property. Other properties like point color render using CARTO GL's [defaults](link). 

```
width: 3
```

![screen shot 2018-02-14 at 2 56 20 pm](https://user-images.githubusercontent.com/1566273/36230312-42eb9d06-1197-11e8-9989-27276334aa13.png)

#### Color
Use the `color` property to color features with one of CARTO GL's [supported color spaces](LINK).

```
width: 3
color: hsv(0.1,1,1)
```
![screen shot 2018-02-14 at 3 12 01 pm](https://user-images.githubusercontent.com/1566273/36230948-75b88882-1199-11e8-9d60-713c1e3905e3.png)

### Color by Value: String
#### Basic

To color features by a string, use a `ramp()` including the attribute name appended with a `$` and a [CARTOColor Scheme](https://github.com/CartoDB/CartoColor/wiki/CARTOColor-Scheme-Names).

`color: ramp($attribute,colorscheme)`
 
The map below assigns a unique color to each category value in the `cause_descrip` field using a qualitative CARTOColor scheme `Prism`.

```
width: 3
color: ramp($cause_descrip,Prism)
```
![screen shot 2018-02-14 at 3 39 06 pm](https://user-images.githubusercontent.com/1566273/36232131-cc1e110c-119d-11e8-81b4-8a70cd066e5a.png)

#### Color by feature type



### Color by Numbers
#### Classed
To classify  

#### Unclassed

#### Manual Classification
 