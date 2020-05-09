Removes first value. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.shift(x);
// x: a map
// --> [[key, value], map]
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2]]);
map.shift(x);
// [ [ 'A', 1 ], Map(1) { 'B' => 2 } ]

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
map.shift(x);
//  [ 'A', 1 ], Map(2) { 'B' => 2, 'C' => 3 } ]
```

[map]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map
[Array.shift()]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift
[:running:]: https://npm.runkit.com/@extra-map/shift
[:vhs:]: https://asciinema.org/a/ShJXKmVaBSyP0la4NB9R4xeLV
[:package:]: https://www.npmjs.com/package/@extra-map/shift
[:moon:]: https://www.npmjs.com/package/@extra-map/shift.min
