Checks if any value satisfies a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [some], [every].

```javascript
object.some(x, fn, [ths]);
// x:   an object
// fn:  test function (v, k, x)
// ths: this argument
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3, d: -4};
object.some(x, v => v > 10);
// false

object.some(x, v => v < 0);
// true
```

### references

- [Array.prototype.some: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)
- [any: Python](https://docs.python.org/3/library/functions.html#any)
- [Array.some: sugarjs](https://sugarjs.com/docs/#/Array/some)

[:running:]: https://npm.runkit.com/@extra-object/some
[:package:]: https://www.npmjs.com/package/@extra-object/some
[:moon:]: https://www.npmjs.com/package/@extra-object/some.min
[:ledger:]: https://unpkg.com/@extra-object/some/
[some]: https://github.com/nodef/extra-object/wiki/some
[every]: https://github.com/nodef/extra-object/wiki/every
[:vhs:]: https://asciinema.org/a/338778
