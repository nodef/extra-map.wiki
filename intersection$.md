Gives entries present in all maps. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.intersection$(x, ...ys);
// x:  a map (updated)
// ys: other maps
// --> x
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
var y = new Map([['A', 1], ['B', 2]]);
var z = new Map([['B', 2], ['C', -3]]);
map.intersection$(x, y, z);
// Map(1) { 'B' => 2 }

x;
// Map(1) { 'B' => 2 }
```

[:running:]: https://npm.runkit.com/@extra-map/intersection-update
[:vhs:]: https://asciinema.org/a/LnRIHkXqJkDrxEoCwx3BZbvEB
[:package:]: https://www.npmjs.com/package/@extra-map/intersection-update
[:moon:]: https://www.npmjs.com/package/@extra-map/intersection-update.min
