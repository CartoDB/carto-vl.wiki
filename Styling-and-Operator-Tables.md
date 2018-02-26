# Styling Properties

## Points

| Property      	| Description                            	| Example                   	|
|---------------	|----------------------------------------	|---------------------------	|
| `width`       	| Width of point                         	| `width: 5`                	|
| `color`       	| Color of point                         	| `color: hsv(0.1,1,1)`     	|
| `strokeWidth` 	| Width of point stroke                  	| `strokeWidth: 2`          	|
| `strokeColor` 	| Color of point stroke                  	| `strokeColor: hsv(0,0,0)` 	|
| `resolution`  	| Clustering Resolution                  	| `resolution: 2`           	|
| `order`       	| Drawing order of points based on width 	| `order: desc(width())`    	|

## Polygons
## Lines

# Color Utilities

## Opacity

## Color Constructor

# Operators
+ [Mathematical Operators](https://github.com/CartoDB/renderer-prototype/wiki/Styling-and-Operator-Tables#mathematical-operators)
+ [Cluster Operators](https://github.com/CartoDB/renderer-prototype/wiki/Styling-and-Operator-Tables#cluster-operators)
+ [Classification Operators](https://github.com/CartoDB/renderer-prototype/wiki/Styling-and-Operator-Tables#classification-operators)
+ [Metadata Operators](https://github.com/CartoDB/renderer-prototype/wiki/Styling-and-Operator-Tables#metadata-operators)
+ [Blend Operators](https://github.com/CartoDB/renderer-prototype/wiki/Styling-and-Operator-Tables#blend-operators)

## Mathematical Operators

| Operator      | Description          | Example             |
|---------------|----------------------|---------------------|
| `+`             | Add                  | `width: $amount+100`   |
| `-`             | Subtract             | `width: $amount-100`   |
| `*`             | Multiply             | `width: $amount*100`   |
| `/`             | Divide               | `width: $amount/100`   |
| `^`             | Exponent             | `width: $amount^100`   |
| `sqrt`          | Square Root          | `width: sqrt($amount)` |
| `log`           | Logarithm            | `width: log($amount)`  |
| `sin, cos, tan` | Sin, Cosine, Tangent | `width: sin($amount)`  |
| `sign`          | Signum               | `width: sign($amount)` |

## Cluster Operators

| Operator | Description       | Example |
|----------|-------------------|---------|
| `AVG`    | Average value     |         |
| `MIN`    | Minimum value     |         |
| `MAX`    | Maximum value     |         |
| `MODE`   | Most common value |         |
| `SUM`    | Add values        |         |

## Classification Operators

| Operator    	| Description                                           	| Example                                                                                                                  	|
|-------------	|-------------------------------------------------------	|--------------------------------------------------------------------------------------------------------------------------	|
| `buckets`   	| Assign manual classes for numeric or categorical data 	| `color: ramp(buckets($price,50,100,500,1000),Sunset)`   `color: ramp(buckets($cause_descrip,"Lightning","Arson"),Prism)` 	|
| `quantiles` 	| Quantiles                                             	| `color: ramp(quantiles($total_pop,5),Emrld)`                                                                             	|
| `equal`     	| Equal Interval                                        	|                                                                                                                          	|
| `stdev`     	| Standard Deviation                                    	|                                                                                                                          	|
| `optimal`   	| Optimal                                               	|                                                                                                                          	|

## Metadata Operators

| Operator      | Description                       | Example                                                                      |
|---------------|-----------------------------------|------------------------------------------------------------------------------|
| `viewportMAX` | Maximum value in current viewport | `color: ramp(linear($amount,viewportMAX($amount),viewportMIN($amount)),emrld)` |
| `viewportMIN` | Minimum value in current viewport | `color: ramp(linear($amount,viewportMAX($amount),viewportMIN($amount)),emrld)` |

## Blend Operators

| Operator 	| Description 	| Example 	|
|----------	|-------------	|---------	|
| `linear` 	|             	|         	|
| `cubic`  	|             	|         	|
| `blend`  	|             	|         	|
| `zoom()`   	|             	|         	|