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