Checks if two maps are equal. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.isEqual(x, y, [fn]);
// x:  a map
// y:  another map
// fn: compare function (a, b)
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', -3]]);
var y = new Map([['A', 1], ['B', 2], ['C', 3]]);
map.isEqual(x, y);
// false

map.isEqual(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// true
```

[:running:]: https://npm.runkit.com/@extra-map/is-equal
[:vhs:]: https://asciinema.org/a/re7a9cq6Fy0qyqahENkO39AgG
[:package:]: https://www.npmjs.com/package/@extra-map/is-equal
[:moon:]: https://www.npmjs.com/package/@extra-map/is-equal.min
