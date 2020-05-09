Finds smallest and largest entries. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.rangeOn(x, [fn], [ths]);
// x:   a map
// fn:  map function (v, k, x)
// ths: this argument
// --> [min, max]
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
map.rangeOn(x);
// [ [ 'C', -3 ], [ 'B', 2 ] ]

map.rangeOn(x, v => Math.abs(v));
// [ [ 'A', 1 ], [ 'C', -3 ] ]
```

[:running:]: https://npm.runkit.com/@extra-map/range-on
[:vhs:]: https://asciinema.org/a/vBDAiQtdCSYBfdba47XuMGHcI
[:package:]: https://www.npmjs.com/package/@extra-map/range-on
[:moon:]: https://www.npmjs.com/package/@extra-map/range-on.min
