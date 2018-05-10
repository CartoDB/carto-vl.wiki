![](https://image.ibb.co/nG9N5d/Selection_156.png)

**Feature 1: red polygon**

```js
{
    type: 'Feature',
    geometry: {
        type: 'Polygon',
        coordinates: [
            [
                [0, 0],
                [40, 0],
                [40, 40],
                [0, 40],
                [0, 0]
            ],
            [
                [10, 10],
                [10, 30],
                [30, 30],
                [30, 10],
                [10, 10]
            ]
        ]
    },
    properties: {}
}
```

**Feature 2: green polygon**

```js
{
    type: 'Feature',
    geometry: {
        type: 'Polygon',
        coordinates: [
            [
                [20, 20],
                [60, 20],
                [60, 60],
                [20, 60],
                [20, 20]
            ]
        ]
    },
    properties: {}
}
```