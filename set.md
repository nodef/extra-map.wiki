Sets value at key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [set], [set$], [setPath$].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
map.set(x, k, v);
// x: a map
// k: key
// v: value
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 2], ["b", 4], ["c", 6], ["d", 8]]);
map.set(x, "b", 40);
// Map(4) { "a" => 2, "b" => 40, "c" => 6, "d" => 8 }

map.set(x, "d", 80);
// Map(4) { "a" => 2, "b" => 4, "c" => 6, "d" => 80 }
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[:running:]: https://npm.runkit.com/@extra-map/set
[:package:]: https://www.npmjs.com/package/@extra-map/set
[:moon:]: https://www.npmjs.com/package/@extra-map/set.min
[:ledger:]: https://unpkg.com/@extra-map/set/
[set]: https://github.com/nodef/extra-map/wiki/set
[set$]: https://github.com/nodef/extra-map/wiki/set$
[get]: https://github.com/nodef/extra-map/wiki/get
[remove]: https://github.com/nodef/extra-map/wiki/remove
[:vhs:]: https://asciinema.org/a/339052
[setPath$]: https://github.com/nodef/extra-map/wiki/setPath$
