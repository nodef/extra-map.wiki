Picks an arbitrary value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [value], [values], [hasValue].

<br>

```javascript
map.value(x, [r]);
// x: a map
// r: random seed 0->1
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
map.value(x);
// 3

map.value(x, 0.5);
// 2
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[:running:]: https://npm.runkit.com/@extra-map/value
[:package:]: https://www.npmjs.com/package/@extra-map/value
[:moon:]: https://www.npmjs.com/package/@extra-map/value.min
[:ledger:]: https://unpkg.com/@extra-map/value/
[value]: https://github.com/nodef/extra-map/wiki/value
[values]: https://github.com/nodef/extra-map/wiki/values
[hasValue]: https://github.com/nodef/extra-map/wiki/hasValue
[:vhs:]: https://asciinema.org/a/339068
