Checks if all values satisfy a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [some], [every].

```javascript
object.every(x, fn, [ths]);
// x:   an object
// fn:  test function (v, k, x)
// ths: this argument
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3, d: -4};
object.every(x, v => v > 0);
// false

object.every(x, v => v > -10);
// true
```

### references

- [Array.prototype.every: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)
- [all: Python](https://docs.python.org/3/library/functions.html#all)
- [Array.every: sugarjs](https://sugarjs.com/docs/#/Array/every)
- [Array.none: sugarjs](https://sugarjs.com/docs/#/Array/none)

[:running:]: https://npm.runkit.com/@extra-object/every
[:package:]: https://www.npmjs.com/package/@extra-object/every
[:moon:]: https://www.npmjs.com/package/@extra-object/every.min
[:ledger:]: https://unpkg.com/@extra-object/every/
[some]: https://github.com/nodef/extra-object/wiki/some
[every]: https://github.com/nodef/extra-object/wiki/every
[:vhs:]: https://asciinema.org/a/338724
