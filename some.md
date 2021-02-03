Checks if any value satisfies a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [some], [every].

<br>

```javascript
map.some(x, ft);
// x:  a map
// ft: test function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", -3], ["d", -4]]);
map.some(x, v => v > 10);
// false

map.some(x, v => v < 0);
// true
```

<br>
<br>


## References

- [Array.prototype.some: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)
- [any: Python](https://docs.python.org/3/library/functions.html#any)
- [Array.some: sugarjs](https://sugarjs.com/docs/#/Array/some)

[:running:]: https://npm.runkit.com/@extra-map/some
[:package:]: https://www.npmjs.com/package/@extra-map/some
[:moon:]: https://www.npmjs.com/package/@extra-map/some.min
[:ledger:]: https://unpkg.com/@extra-map/some/
[some]: https://github.com/nodef/extra-map/wiki/some
[every]: https://github.com/nodef/extra-map/wiki/every
[:vhs:]: https://asciinema.org/a/339056
