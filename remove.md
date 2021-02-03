Deletes an entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [remove], [remove$], [removePath$].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
map.remove(x, k);
// x: a map
// k: key
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 2], ["b", 4], ["c", 6], ["d", 8]]);
map.remove(x, "b");
// Map(3) { "a" => 2, "c" => 6, "d" => 8 }

map.remove(x, "d");
// Map(3) { "a" => 2, "b" => 4, "c" => 6 }
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[:running:]: https://npm.runkit.com/@extra-map/remove
[:package:]: https://www.npmjs.com/package/@extra-map/remove
[:moon:]: https://www.npmjs.com/package/@extra-map/remove.min
[:ledger:]: https://unpkg.com/@extra-map/remove/
[remove]: https://github.com/nodef/extra-map/wiki/remove
[remove$]: https://github.com/nodef/extra-map/wiki/remove$
[get]: https://github.com/nodef/extra-map/wiki/get
[set]: https://github.com/nodef/extra-map/wiki/set
[:vhs:]: https://asciinema.org/a/339044
[removePath$]: https://github.com/nodef/extra-map/wiki/removePath$
