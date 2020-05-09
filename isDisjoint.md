Checks if maps no have key in common. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.isDisjoint(...xs);
// xs: maps
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
var y = new Map([['A', -1], ['B', -2]]);
var z = new Map([['B', 20], ['C', 30]]);
map.isDisjoint(x, y, z);
// false

var z = new Map([['B', -2], ['C', -3]]);
map.isDisjoint(x, y, z);
// false
```

[:running:]: https://npm.runkit.com/@extra-map/is-disjoint
[:vhs:]: https://asciinema.org/a/GIWnja9zflQwzYndWGaadqU4S
[:package:]: https://www.npmjs.com/package/@extra-map/is-disjoint
[:moon:]: https://www.npmjs.com/package/@extra-map/is-disjoint.min
