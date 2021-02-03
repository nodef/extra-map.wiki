Lists all key-value pairs. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [entry], [entries], [hasEntry].<br>
> Similar: [keys], [values], [entries].

<br>

```javascript
map.entries(x);
// x: a map
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
[...map.entries(x)];
// [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ] ]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)

[:running:]: https://npm.runkit.com/@extra-map/entries
[:package:]: https://www.npmjs.com/package/@extra-map/entries
[:moon:]: https://www.npmjs.com/package/@extra-map/entries.min
[:ledger:]: https://unpkg.com/@extra-map/entries/
[keys]: https://github.com/nodef/extra-map/wiki/keys
[values]: https://github.com/nodef/extra-map/wiki/values
[entries]: https://github.com/nodef/extra-map/wiki/entries
[:vhs:]: https://asciinema.org/a/338998
[entry]: https://github.com/nodef/extra-map/wiki/entry
[hasEntry]: https://github.com/nodef/extra-map/wiki/hasEntry
