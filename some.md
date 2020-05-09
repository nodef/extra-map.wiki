Checks if any value satisfies a test. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.some(x, fn, [ths]);
// x:   a map
// fn:  test function (v, k, x)
// ths: this argument
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
map.some(x, v => v % 2 === 0);
// true

map.some(x, (v, k) => (v+k).length > 2);
// false
```

[:running:]: https://npm.runkit.com/@extra-map/some
[:vhs:]: https://asciinema.org/a/ajDJd3pfOMvLyhI3WWSBzSh7V
[:package:]: https://www.npmjs.com/package/@extra-map/some
[:moon:]: https://www.npmjs.com/package/@extra-map/some.min
