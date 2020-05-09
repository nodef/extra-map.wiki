Checks if all maps are part of a map. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.isSupermap(x, ...ys);
// x:  a map
// ys: other maps
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
var y = new Map([['A', 1], ['B', 2]]);
var z = new Map([['B', 2], ['C', -3]]);
map.isSupermap(x, y, z);
// true

var z = new Map([['B', 2], ['C', 30]]);
map.isSupermap(x, y, z);
// false
```

[:running:]: https://npm.runkit.com/@extra-map/is-supermap
[:vhs:]: https://asciinema.org/a/GXLpYGZqahdiggVkPwZUHmnFm
[:package:]: https://www.npmjs.com/package/@extra-map/is-supermap
[:moon:]: https://www.npmjs.com/package/@extra-map/is-supermap.min
