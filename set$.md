Sets value at key. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.set$(x, k, v);
// x: a map (updated)
// k: key
// v: value
// --> x
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2]]);
map.set$(x, 'A', -1);
// Map(2) { 'A' => -1, 'B' => 2 }

x;
// Map(2) { 'A' => -1, 'B' => 2 }

map.set$(x, 'B', -2);
// Map(2) { 'A' => -1, 'B' => -2 }
```

[:running:]: https://npm.runkit.com/@extra-map/set-update
[:vhs:]: https://asciinema.org/a/giwd6pVxSnvcOf5qzLcvGr8d2
[:package:]: https://www.npmjs.com/package/@extra-map/set-update
[:moon:]: https://www.npmjs.com/package/@extra-map/set-update.min
