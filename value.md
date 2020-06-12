Picks an arbitrary value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [value], [values], [isValue].

```javascript
object.value(x, [r]);
// x: an object
// r: random seed 0->1
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3};
object.value(x);
// 3

object.value(x, 0.5);
// 2
```

### references

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[:running:]: https://npm.runkit.com/@extra-object/value
[:package:]: https://www.npmjs.com/package/@extra-object/value
[:moon:]: https://www.npmjs.com/package/@extra-object/value.min
[:ledger:]: https://unpkg.com/@extra-object/value/
[value]: https://github.com/nodef/extra-object/wiki/value
[values]: https://github.com/nodef/extra-object/wiki/values
[isValue]: https://github.com/nodef/extra-object/wiki/isValue
[:vhs:]: https://asciinema.org/a/338790
