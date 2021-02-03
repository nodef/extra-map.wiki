Creates map from entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [from], [from$], [fromLists], [fromValues].

<br>

```javascript
map.from$(es);
// es: entries (updatable if map)
```

```javascript
const map = require("extra-map");

var es = [["a", 1], ["b", 2], ["c", 3]];
map.from$(es);
// Map(3) { "a" => 1, "b" => 2, "c" => 3 }

var x = new Map(es);
var a = map.from$(x);
// a === x (map is reused)

a.set("a", 10);
x;
// Map(3) { "a" => 10, "b" => 2, "c" => 3 }
```

<br>
<br>


## References

- [Array.prototype.from: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)

[from]: https://github.com/nodef/extra-map/wiki/from
[fromLists]: https://github.com/nodef/extra-map/wiki/fromLists
[from$]: https://github.com/nodef/extra-map/wiki/from$
[:running:]: https://npm.runkit.com/@extra-map/from-update
[:package:]: https://www.npmjs.com/package/@extra-map/from-update
[:moon:]: https://www.npmjs.com/package/@extra-map/from-update.min
[:ledger:]: https://unpkg.com/@extra-map/from-update/
[:vhs:]: https://asciinema.org/a/340662
[fromValues]: https://github.com/nodef/extra-map/wiki/fromValues
