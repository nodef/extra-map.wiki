Finds largest entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [min], [max], [range].

```javascript
object.max(x, [fc], [fm]);
// x:  an object
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3, d: -4};
object.max(x);
// [ 'b', 2 ]

object.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 'd', -4 ]

object.max(x, null, v => Math.abs(v));
// [ 'd', -4 ]
```

### references

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)

[:running:]: https://npm.runkit.com/@extra-object/max
[:package:]: https://www.npmjs.com/package/@extra-object/max
[:moon:]: https://www.npmjs.com/package/@extra-object/max.min
[:ledger:]: https://unpkg.com/@extra-object/max/
[min]: https://github.com/nodef/extra-object/wiki/min
[max]: https://github.com/nodef/extra-object/wiki/max
[range]: https://github.com/nodef/extra-object/wiki/range
[:vhs:]: https://asciinema.org/a/338755
