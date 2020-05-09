Gives entries present in any map. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.union(...xs);
// xs: maps
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2]]);
var y = new Map([['C', 3], ['A', -1]]);
map.union$(x, y);
// Map(3) { 'A' => 1, 'B' => 2, 'C' => 3 }

var z = new Map([['D', 4], ['B', -2]]);
map.union$(x, y, z);
// Map(4) { 'A' => 1, 'B' => 2, 'C' => 3, 'D' => 4 }
```

[:running:]: https://npm.runkit.com/@extra-map/union
[:vhs:]: https://asciinema.org/a/Iidq8LGs4vCk9KdXvX0ClYhBW
[:package:]: https://www.npmjs.com/package/@extra-map/union
[:moon:]: https://www.npmjs.com/package/@extra-map/union.min
