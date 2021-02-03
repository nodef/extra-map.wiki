Picks an arbitrary key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [key], [keys], [has].

<br>

```javascript
map.key(x, [r]);
// x: a map
// r: random seed 0->1
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
map.key(x);
// "c"

map.key(x, 0.5);
// "b"
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[:running:]: https://npm.runkit.com/@extra-map/key
[:package:]: https://www.npmjs.com/package/@extra-map/key
[:moon:]: https://www.npmjs.com/package/@extra-map/key.min
[:ledger:]: https://unpkg.com/@extra-map/key/
[key]: https://github.com/nodef/extra-map/wiki/key
[keys]: https://github.com/nodef/extra-map/wiki/keys
[has]: https://github.com/nodef/extra-map/wiki/has
[:vhs:]: https://asciinema.org/a/339028
