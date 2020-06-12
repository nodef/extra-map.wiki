Picks an arbitrary value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [value], [values], [isValue].

```javascript
object.value(x, [r]);
// x: an object
// r: random seed 0->1
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
map.value(x);
// 3

map.value(x, 0.5);
// 2
```

### references

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[:running:]: https://npm.runkit.com/@extra-map/value
[:package:]: https://www.npmjs.com/package/@extra-map/value
[:moon:]: https://www.npmjs.com/package/@extra-map/value.min
[:ledger:]: https://unpkg.com/@extra-map/value/
[value]: https://github.com/nodef/extra-map/wiki/value
[values]: https://github.com/nodef/extra-map/wiki/values
[isValue]: https://github.com/nodef/extra-map/wiki/isValue
[:vhs:]: https://asciinema.org/a/338790
