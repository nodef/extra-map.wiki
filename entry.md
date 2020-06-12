Picks an arbitrary entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [entry], [entries], [isEntry].

```javascript
object.entry(x, [r]);
// x: an object
// r: random seed 0->1
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
map.entry(x);
// [ 'c', 3 ]

map.entry(x, 0.5);
// [ 'b', 2 ]
```

### references

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[:running:]: https://npm.runkit.com/@extra-map/entry
[:package:]: https://www.npmjs.com/package/@extra-map/entry
[:moon:]: https://www.npmjs.com/package/@extra-map/entry.min
[:ledger:]: https://unpkg.com/@extra-map/entry/
[entry]: https://github.com/nodef/extra-map/wiki/entry
[entries]: https://github.com/nodef/extra-map/wiki/entries
[isEntry]: https://github.com/nodef/extra-map/wiki/isEntry
[:vhs:]: https://asciinema.org/a/338723
