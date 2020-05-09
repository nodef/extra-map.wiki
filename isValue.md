Checks if map has a value. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.isValue(x, v, [fn]);
// x:  a map
// v:  value?
// fn: compare function (a, b)
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
map.isValue(x, 3);
// false

map.isValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// true
```

[:running:]: https://npm.runkit.com/@extra-map/is-value
[:vhs:]: https://asciinema.org/a/B1ZFPs3Re4daMIpxrEgerLXtm
[:package:]: https://www.npmjs.com/package/@extra-map/is-value
[:moon:]: https://www.npmjs.com/package/@extra-map/is-value.min
