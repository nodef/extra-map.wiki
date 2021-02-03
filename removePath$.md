Deletes value at path in a nested map.
[:package:](https://www.npmjs.com/package/@extra-map/remove-path-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/remove-path-update)
[:vhs:](https://asciinema.org/a/343620)
[:moon:](https://www.npmjs.com/package/@extra-map/remove-path-update.min)
[:scroll:](https://unpkg.com/@extra-map/remove-path-update/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [remove], [remove$], [removePath$].<br>
> Similar: [hasPath], [getPath], [setPath$], [removePath$].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
map.removePath$(x, p);
// x: a nested map (updated)
// p: path
// → x
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 2], ["b", 4], ["c", 6]]);
var y = new Map([["x", x], ["e", 10], ["f", 12]]);
map.removePath$(y, ["e"]);
// Map(2) { "x" => Map(3) { "a" => 2, "b" => 4, "c" => 6 }, "f" => 12 }

y;
// Map(2) { "x" => Map(3) { "a" => 2, "b" => 4, "c" => 6 }, "f" => 12 }

map.removePath$(y, ["x", "b"]);
// Map(2) { "x" => Map(2) { "a" => 2, "c" => 6 }, "f" => 12 }

map.removePath$(y, ["x", "b", "c"]);
// Map(2) { "x" => Map(2) { "a" => 2, "c" => 6 }, "f" => 12 } (no effect)
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[remove]: https://github.com/nodef/extra-map/wiki/remove
[remove$]: https://github.com/nodef/extra-map/wiki/remove$
[removePath$]: https://github.com/nodef/extra-map/wiki/removePath$
[get]: https://github.com/nodef/extra-map/wiki/get
[set]: https://github.com/nodef/extra-map/wiki/set
[hasPath]: https://github.com/nodef/extra-map/wiki/hasPath
[getPath]: https://github.com/nodef/extra-map/wiki/getPath
[setPath$]: https://github.com/nodef/extra-map/wiki/setPath$
