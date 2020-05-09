Sets value at key. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.set(x, k, v);
// x: a map
// k: key
// v: value
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2]]);
map.set(x, 'A', -1);
// Map(2) { 'A' => -1, 'B' => 2 }

map.set(x, 'B', -2);
// Map(2) { 'A' => 1, 'B' => -2 }
```

[:running:]: https://npm.runkit.com/@extra-map/set
[:vhs:]: https://asciinema.org/a/X3rkcYitq44DWbBxBqtM136PK
[:package:]: https://www.npmjs.com/package/@extra-map/set
[:moon:]: https://www.npmjs.com/package/@extra-map/set.min
