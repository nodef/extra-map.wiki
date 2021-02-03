Gets value at path in a nested map. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [hasPath], [getPath], [setPath$], [removePath$].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
map.getPath(x, p);
// x: a nested map
// p: path
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 2], ["b", 4], ["c", 6]]);
var y = new Map([["x", x], ["e", 10], ["f", 12]]);
map.getPath(y, ["e"]);
// 10

map.getPath(y, ["x", "b"]);
// 4

map.getPath(y, ["x", "b", "c"]);
// undefined
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[get]: https://github.com/nodef/extra-map/wiki/get
[getAll]: https://github.com/nodef/extra-map/wiki/getAll
[getPath]: https://github.com/nodef/extra-map/wiki/getPath
[set]: https://github.com/nodef/extra-map/wiki/set
[remove]: https://github.com/nodef/extra-map/wiki/remove
[:running:]: https://npm.runkit.com/@extra-map/get-path
[:vhs:]: https://asciinema.org/a/343619
[:package:]: https://www.npmjs.com/package/@extra-map/get-path
[:moon:]: https://www.npmjs.com/package/@extra-map/get-path.min
[:ledger:]: https://unpkg.com/@extra-map/get-path/
[hasPath]: https://github.com/nodef/extra-map/wiki/hasPath
[setPath$]: https://github.com/nodef/extra-map/wiki/setPath$
[removePath$]: https://github.com/nodef/extra-map/wiki/removePath$
