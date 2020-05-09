Lists all values. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.values(x);
// x: a map
// --> ...values
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2]]);
[...map.values(x)];
// [ 1, 2 ]

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
[...map.values(x)]
// [ 1, 2, 3 ]
```

[:running:]: https://npm.runkit.com/@extra-map/values
[:vhs:]: https://asciinema.org/a/xvn0gwAcqAiAmTiIrx9WmuEZZ
[:package:]: https://www.npmjs.com/package/@extra-map/values
[:moon:]: https://www.npmjs.com/package/@extra-map/values.min
