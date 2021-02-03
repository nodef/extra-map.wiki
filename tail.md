Gets map without the first entry.
[:package:](https://www.npmjs.com/package/@extra-map/tail)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/tail)
[:vhs:](https://asciinema.org/a/339062)
[:moon:](https://www.npmjs.com/package/@extra-map/tail.min)
[:scroll:](https://unpkg.com/@extra-map/tail/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Similar: [head], [tail].

<br>

```javascript
map.tail(x);
// x: a map
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
map.tail(x);
// Map(2) { "b" => 2, "c" => 3 }

var x = new Map([["a", 1]]);
map.tail(x);
// Map(0) {}
```

<br>
<br>


## References

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)

[head]: https://github.com/nodef/extra-map/wiki/head
[tail]: https://github.com/nodef/extra-map/wiki/tail
