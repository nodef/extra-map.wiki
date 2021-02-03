Creates a map from values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [from], [from$], [fromLists], [fromValues].

<br>

```javascript
map.fromValues(vs, [fm]);
// vs: values
// fm: map function (v, i, x)
```

```javascript
const map = require("extra-map");

var vs = [1, 2, 3, 4];
map.fromValues(vs);
// Map(4) { 1 => 1, 2 => 2, 3 => 3, 4 => 4 }

map.fromValues(vs, v => v % 2);
// Map(2) { 1 => 3, 0 => 4 }
```

<br>
<br>


## References

- [Array.prototype.from: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)

[from]: https://github.com/nodef/extra-map/wiki/from
[from$]: https://github.com/nodef/extra-map/wiki/from$
[fromLists]: https://github.com/nodef/extra-map/wiki/fromLists
[fromValues]: https://github.com/nodef/extra-map/wiki/fromValues
[:running:]: https://npm.runkit.com/@extra-map/from-values
[:vhs:]: https://asciinema.org/a/343516
[:package:]: https://www.npmjs.com/package/@extra-map/from-values
[:moon:]: https://www.npmjs.com/package/@extra-map/from-values.min
[:ledger:]: https://unpkg.com/@extra-map/from-values/
