Finds largest entry. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.max(x, [fn]);
// x:  a map
// fn: compare function (a, b)
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
map.max(x);
// [ 'B', 2 ]

map.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 'C', -3 ]
```

[:running:]: https://npm.runkit.com/@extra-map/max
[:vhs:]: https://asciinema.org/a/A7Zx4YQ1gR1qbcviSFOJMjjjL
[:package:]: https://www.npmjs.com/package/@extra-map/max
[:moon:]: https://www.npmjs.com/package/@extra-map/max.min
