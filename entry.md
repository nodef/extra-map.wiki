Picks an arbitrary entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [entry], [entries], [hasEntry].

<br>

```javascript
map.entry(x, [r]);
// x: a map
// r: random seed 0->1
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
map.entry(x);
// [ "c", 3 ]

map.entry(x, 0.5);
// [ "b", 2 ]
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[:running:]: https://npm.runkit.com/@extra-map/entry
[:package:]: https://www.npmjs.com/package/@extra-map/entry
[:moon:]: https://www.npmjs.com/package/@extra-map/entry.min
[:ledger:]: https://unpkg.com/@extra-map/entry/
[entry]: https://github.com/nodef/extra-map/wiki/entry
[entries]: https://github.com/nodef/extra-map/wiki/entries
[hasEntry]: https://github.com/nodef/extra-map/wiki/hasEntry
[:vhs:]: https://asciinema.org/a/338999
