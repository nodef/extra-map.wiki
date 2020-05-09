Finds smallest and largest entries. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.range(x, [fn]);
// x:  a map
// fn: compare function (a, b)
// --> [min, max]
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
map.range(x);
// [ [ 'C', -3 ], [ 'B', 2 ] ]

map.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ [ 'A', 1 ], [ 'C', -3 ] ]
```

[:running:]: https://npm.runkit.com/@extra-map/range
[:vhs:]: https://asciinema.org/a/qK53C1bpW6OQ6MNbzh4rTn21v
[:package:]: https://www.npmjs.com/package/@extra-map/range
[:moon:]: https://www.npmjs.com/package/@extra-map/range.min
