Finds smallest and largest entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [min], [max], [range].

```javascript
object.range(x, [fc], [fm]);
// x:  an object
// fc: compare function (a, b)
// fm: map function (v, k, x)
// --> [smallest, largest]
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3, d: -4};
object.range(x);
// [ [ 'd', -4 ], [ 'b', 2 ] ]

object.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ [ 'a', 1 ], [ 'd', -4 ] ]

object.range(x, null, v => Math.abs(v));
// [ [ 'a', 1 ], [ 'd', -4 ] ]
```

### references

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)

[:running:]: https://npm.runkit.com/@extra-object/range
[:package:]: https://www.npmjs.com/package/@extra-object/range
[:moon:]: https://www.npmjs.com/package/@extra-object/range.min
[:ledger:]: https://unpkg.com/@extra-object/range/
[min]: https://github.com/nodef/extra-object/wiki/min
[max]: https://github.com/nodef/extra-object/wiki/max
[range]: https://github.com/nodef/extra-object/wiki/range
[:vhs:]: https://asciinema.org/a/338759
