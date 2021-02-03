Checks if nested map has a path.
[:package:](https://www.npmjs.com/package/@extra-map/has-path)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/has-path)
[:vhs:](https://asciinema.org/a/343622)
[:moon:](https://www.npmjs.com/package/@extra-map/has-path.min)
[:scroll:](https://unpkg.com/@extra-map/has-path/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [hasPath], [getPath], [setPath$], [removePath$].

<br>

```javascript
map.hasPath(x, p);
// x: a nested map
// p: path
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 2], ["b", 4], ["c", 6]]);
var y = new Map([["x", x], ["e", 10], ["f", 12]]);
map.hasPath(y, ["e"]);
// true

map.hasPath(y, ["x", "b"]);
// true

map.hasPath(y, ["x", "b", "c"]);
// false
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[hasPath]: https://github.com/nodef/extra-map/wiki/hasPath
[getPath]: https://github.com/nodef/extra-map/wiki/getPath
[setPath$]: https://github.com/nodef/extra-map/wiki/setPath$
[removePath$]: https://github.com/nodef/extra-map/wiki/removePath$
[has]: https://github.com/nodef/extra-map/wiki/has
[hasValue]: https://github.com/nodef/extra-map/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-map/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-map/wiki/hasSubset
