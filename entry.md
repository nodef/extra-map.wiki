Picks an arbitrary entry.
[:package:](https://www.npmjs.com/package/@extra-map/entry)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/entry)
[:vhs:](https://asciinema.org/a/338999)
[:moon:](https://www.npmjs.com/package/@extra-map/entry.min)
[:scroll:](https://unpkg.com/@extra-map/entry/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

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

[entry]: https://github.com/nodef/extra-map/wiki/entry
[entries]: https://github.com/nodef/extra-map/wiki/entries
[hasEntry]: https://github.com/nodef/extra-map/wiki/hasEntry
