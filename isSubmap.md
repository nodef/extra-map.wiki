Checks if map is part of all maps. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.isSubmap(x, ...ys);
// x:  a map
// ys: other maps
```

```javascript
const map = require('extra-map');

var x = new Map([['B', 2]]);
var y = new Map([['A', 1], ['B', 2]]);
var z = new Map([['B', 2], ['C', -3]]);
map.isSubmap(x, y, z);
// true

var z = new Map([['B', 20], ['C', -3]]);
map.isSubmap(x, y, z);
// false
```

[:running:]: https://npm.runkit.com/@extra-map/is-submap
[:vhs:]: https://asciinema.org/a/iqmdqGQPIrspeh5IWmQ74e9dB
[:package:]: https://www.npmjs.com/package/@extra-map/is-submap
[:moon:]: https://www.npmjs.com/package/@extra-map/is-submap.min
