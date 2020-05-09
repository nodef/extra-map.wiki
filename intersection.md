Gives entries present in all maps. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.intersection(...xs);
// xs: maps
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
var y = new Map([['A', 1], ['B', 2]]);
var z = new Map([['B', 2], ['C', -3]]);
map.intersection(x, y, z);
// Map(1) { 'B' => 2 }
```

[:running:]: https://npm.runkit.com/@extra-map/intersection
[:vhs:]: https://asciinema.org/a/duZ3TiXBHo2FxeYpE3X6z2s0a
[:package:]: https://www.npmjs.com/package/@extra-map/intersection
[:moon:]: https://www.npmjs.com/package/@extra-map/intersection.min
