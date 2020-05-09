Finds smallest entry. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.min(x, [fn]);
// x:  a map
// fn: compare function (a, b)
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
map.min(x);
// [ 'C', -3 ]

map.min(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 'A', 1 ]
```

[:running:]: https://npm.runkit.com/@extra-map/min
[:vhs:]: https://asciinema.org/a/JIa4Ns8rTj8RBllqvTKRubhQz
[:package:]: https://www.npmjs.com/package/@extra-map/min
[:moon:]: https://www.npmjs.com/package/@extra-map/min.min
