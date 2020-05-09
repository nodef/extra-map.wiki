Checks if map has a value. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.includes(x, v);
// x: a map
// v: value?
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
map.includes(x, 2);
// true

map.includes(x, 3);
// false
```

[:running:]: https://npm.runkit.com/@extra-map/includes
[:vhs:]: https://asciinema.org/a/0wkd0A0uVDLEb73WzTW1t8J0A
[:package:]: https://www.npmjs.com/package/@extra-map/includes
[:moon:]: https://www.npmjs.com/package/@extra-map/includes.min
