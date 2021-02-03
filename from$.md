Creates map from entries.
[:package:](https://www.npmjs.com/package/@extra-map/from-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/from-update)
[:vhs:](https://asciinema.org/a/340662)
[:moon:](https://www.npmjs.com/package/@extra-map/from-update.min)
[:scroll:](https://unpkg.com/@extra-map/from-update/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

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
[fromValues]: https://github.com/nodef/extra-map/wiki/fromValues
