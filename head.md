Gets first entry.
[:package:](https://www.npmjs.com/package/@extra-map/head)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/head)
[:vhs:](https://asciinema.org/a/339015)
[:moon:](https://www.npmjs.com/package/@extra-map/head.min)
[:scroll:](https://unpkg.com/@extra-map/head/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Similar: [head], [tail].

<br>

```javascript
map.head(x, [ed]);
// x:  a map
// ed: default entry
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
map.head(x);
// [ "a", 1 ]

var x = new Map();
map.head(x);
// [ undefined, undefined ]
```

<br>
<br>


## References

- [Data.List.head: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:head)
- [_.head: lodash](https://lodash.com/docs/4.17.15#head)
- [Array.first: sugarjs](https://sugarjs.com/docs/#/Array/first)

[head]: https://github.com/nodef/extra-map/wiki/head
[tail]: https://github.com/nodef/extra-map/wiki/tail
