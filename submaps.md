Lists all submaps of a map. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.submaps(x, [n]);
// x: a map
// n: number of entries (-1 => any)
// --> ...submaps
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2]]);
[...map.submaps(x)];
// [
//   Map(0) {},
//   Map(1) { 'B' => 2 },
//   Map(1) { 'A' => 1 },
//   Map(2) { 'B' => 2, 'A' => 1 }
// ]

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
[...map.submaps(x)];
// [
//   Map(0) {},
//   Map(1) { 'C' => 3 },
//   Map(1) { 'B' => 2 },
//   Map(2) { 'C' => 3, 'B' => 2 },
//   Map(1) { 'A' => 1 },
//   Map(2) { 'C' => 3, 'A' => 1 },
//   Map(2) { 'B' => 2, 'A' => 1 },
//   Map(3) { 'C' => 3, 'B' => 2, 'A' => 1 }
// ]

[...map.submaps(x, 2)];
// [
//   Map(2) { 'B' => 2, 'C' => 3 },
//   Map(2) { 'C' => 3, 'A' => 1 },
//   Map(2) { 'B' => 2, 'A' => 1 }
// ]
```

[:running:]: https://npm.runkit.com/@extra-map/submaps
[:vhs:]: https://asciinema.org/a/wz4pjHla8PPbzRdOYCeFeTXRO
[:package:]: https://www.npmjs.com/package/@extra-map/submaps
[:moon:]: https://www.npmjs.com/package/@extra-map/submaps.min
