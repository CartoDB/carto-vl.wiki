## About this Guide

This guide describes how to create a variety of thematic map types with CARTO GL.

## Styling Properties
In order to take full advantage of styling capabilities inside of CARTO GL, it is important to understand the styling properties available.

### Style Overview
| Property | Example Syntax | Default Value | Map Example | Notes |
|---------------|----------------------------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------|
| `width` | `width: 3` |  | [simple points](https://cartodb.github.io/renderer-prototype/example/mapbox.html#eyJhIjoiYmlnX2RhdGFfZXhhbXBsZVxuIiwiYiI6IjRkMjEyMzc1Mzg2YmFmMWEwOWJiODI2MDhjNjQ4MjE4OGRhM2E1YjAiLCJjIjoibWFtYXRhYWtlbGxhIiwiZCI6ImNhcnRvLmNvbSIsImUiOiJ3aWR0aDogICAzXG5cblxuIiwiZiI6eyJsbmciOi05OC4xMDA4MzUwMjA5MjQwMiwibGF0Ijo0Ny4yNzIzODk5NTY0Nzg2MzR9LCJnIjoyLjc5MzYyMjAwNDA3NDg4MjN9) | only for points and lines |
| `color` | `color: rgba(133, 75, 227, 1)`      `color: hsv(0.73,0.69,0.89)` |  | [rgba](https://cartodb.github.io/renderer-prototype/example/mapbox.html#eyJhIjoiYmlnX2RhdGFfZXhhbXBsZVxuIiwiYiI6IjRkMjEyMzc1Mzg2YmFmMWEwOWJiODI2MDhjNjQ4MjE4OGRhM2E1YjAiLCJjIjoibWFtYXRhYWtlbGxhIiwiZCI6ImNhcnRvLmNvbSIsImUiOiJ3aWR0aDogICAzXG5jb2xvcjogcmdiYSgxMzMsIDc1LCAyMjcsIDEpXG5cblxuXG4iLCJmIjp7ImxuZyI6LTEwMC43MzI4NTE3MjI5NzIxNiwibGF0Ijo0NC4yNDk3Nzg2Njg2MDA0MX0sImciOjMuNzE0NTY1NDc4Mzc5NzcxfQ==)   [hsv](https://cartodb.github.io/renderer-prototype/example/mapbox.html#eyJhIjoiYmlnX2RhdGFfZXhhbXBsZVxuIiwiYiI6IjRkMjEyMzc1Mzg2YmFmMWEwOWJiODI2MDhjNjQ4MjE4OGRhM2E1YjAiLCJjIjoibWFtYXRhYWtlbGxhIiwiZCI6ImNhcnRvLmNvbSIsImUiOiJ3aWR0aDogICAzXG5jb2xvcjogaHN2KDAuNzMsMC42OSwwLjg5KVxuXG5cblxuXG4iLCJmIjp7ImxuZyI6LTEwNS4zMTk5MjAzMDA0MzE3LCJsYXQiOjQ5LjkwOTk5MjQzOTUwMjg0NH0sImciOjIuOTQ4MTk0MTc2NDQ5OTIxOH0=) |  |
| `opacity` | `color: rgba(133, 75, 227,0.5)`  `color: opacity(hsv(0.73,0.69,0.89),0.2)` |  | [rgba](https://cartodb.github.io/renderer-prototype/example/mapbox.html#eyJhIjoiYmlnX2RhdGFfZXhhbXBsZVxuIiwiYiI6IjRkMjEyMzc1Mzg2YmFmMWEwOWJiODI2MDhjNjQ4MjE4OGRhM2E1YjAiLCJjIjoibWFtYXRhYWtlbGxhIiwiZCI6ImNhcnRvLmNvbSIsImUiOiJ3aWR0aDogICAzXG5jb2xvcjogcmdiYSgxMzMsIDc1LCAyMjcsIDAuMilcblxuXG5cbiIsImYiOnsibG5nIjotMTA1LjUwNDAxMTM5NjAyOTk3LCJsYXQiOjUxLjk5NDQ1OTMzNDYwMTEyfSwiZyI6Mi43MjEzMzU4MTE1OTc4MjAzfQ==)   [h,s,v](https://cartodb.github.io/renderer-prototype/example/mapbox.html#eyJhIjoiYmlnX2RhdGFfZXhhbXBsZVxuIiwiYiI6IjRkMjEyMzc1Mzg2YmFmMWEwOWJiODI2MDhjNjQ4MjE4OGRhM2E1YjAiLCJjIjoibWFtYXRhYWtlbGxhIiwiZCI6ImNhcnRvLmNvbSIsImUiOiJ3aWR0aDogICAzXG5jb2xvcjogb3BhY2l0eShoc3YoMC43MywwLjY5LDAuODkpLDAuMilcblxuXG5cblxuIiwiZiI6eyJsbmciOi0xMDMuODQxMzk0ODg5MjAxMzUsImxhdCI6NTEuMDE1MDkxNTkwOTMzMzR9LCJnIjozLjA0MzQ2MjEzNTE1NDA3OX0=) | global marker opacity set with rgba() |
| `strokeWidth` | `strokeWidth: 2` | 0 | [example](https://cartodb.github.io/renderer-prototype/example/mapbox.html#eyJhIjoiYmlnX2RhdGFfZXhhbXBsZVxuIiwiYiI6IjRkMjEyMzc1Mzg2YmFmMWEwOWJiODI2MDhjNjQ4MjE4OGRhM2E1YjAiLCJjIjoibWFtYXRhYWtlbGxhIiwiZCI6ImNhcnRvLmNvbSIsImUiOiJ3aWR0aDogICA1XG5jb2xvcjogaHN2KDAuNzMsMC42OSwwLjg5KVxuc3Ryb2tlV2lkdGg6IDJcblxuXG5cblxuIiwiZiI6eyJsbmciOi04OC42Njk3NTczODMyODgxMywibGF0Ijo0OS45MTYwNTU3OTI1OTE4MzR9LCJnIjoyLjU4Mjg2MDkyNTY5NzA3NH0=) | should be combined with strokeColor |
| `strokeColor` | `strokeColor: hsv(0.73,0.4,0.4)` | transparent | [example](https://cartodb.github.io/renderer-prototype/example/mapbox.html#eyJhIjoiYmlnX2RhdGFfZXhhbXBsZVxuIiwiYiI6IjRkMjEyMzc1Mzg2YmFmMWEwOWJiODI2MDhjNjQ4MjE4OGRhM2E1YjAiLCJjIjoibWFtYXRhYWtlbGxhIiwiZCI6ImNhcnRvLmNvbSIsImUiOiJ3aWR0aDogICA1XG5jb2xvcjogaHN2KDAuNzMsMC42OSwwLjg5KVxuc3Ryb2tlV2lkdGg6IDJcbnN0cm9rZUNvbG9yOiBoc3YoMC43MywwLjQsMC40KVxuXG5cblxuXG4iLCJmIjp7ImxuZyI6LTEwNC45NzQxODQxOTQ2MzI1OCwibGF0IjozOC4xMTU3NTI1NjY3OTk1fSwiZyI6My45ODgzMDczNTYzMTk5MjQ1fQ==) | strokecolor should be combined with strokeWidth |
### Style by Value
[ INSERT TABLE ]

### Style with Expressions
[ INSERT TABLE ]

## Bringing it together

### Points

#### Simple
#### By Value: Color
#### By Value: Size