Sets value at path in a nested map.
[:package:](https://www.npmjs.com/package/@extra-map/set-path-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/set-path-update)
[:vhs:](https://asciinema.org/a/343621)
[:moon:](https://www.npmjs.com/package/@extra-map/set-path-update.min)
[:scroll:](https://unpkg.com/@extra-map/set-path-update/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [set], [set$], [setPath$].<br>
> Similar: [hasPath], [getPath], [setPath$], [removePath$].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
map.setPath$(x, p, v);
// x: a nested map (updated)
// p: path
// v: value
// → x
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 2], ["b", 4], ["c", 6]]);
var y = new Map([["x", x], ["e", 10], ["f", 12]]);
map.setPath$(y, ["e"], 100);
// Map(3) {
//   "x" => Map(3) { "a" => 2, "b" => 4, "c" => 6 },
//   "e" => 100,
//   "f" => 12
// }

y;
// Map(3) {
//   "x" => Map(3) { "a" => 2, "b" => 4, "c" => 6 },
//   "e" => 100,
//   "f" => 12
// }

map.setPath$(y, ["x", "b"], 40);
// Map(3) {
//   "x" => Map(3) { "a" => 2, "b" => 40, "c" => 6 },
//   "e" => 100,
//   "f" => 12
// }

map.setPath$(y, ["x", "b", "c"], 60);
// Map(3) {  (no effect)
//   "x" => Map(3) { "a" => 2, "b" => 40, "c" => 6 },
//   "e" => 100,
//   "f" => 12
// }
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[set]: https://github.com/nodef/extra-map/wiki/set
[set$]: https://github.com/nodef/extra-map/wiki/set$
[setPath$]: https://github.com/nodef/extra-map/wiki/setPath$
[get]: https://github.com/nodef/extra-map/wiki/get
[remove]: https://github.com/nodef/extra-map/wiki/remove
[hasPath]: https://github.com/nodef/extra-map/wiki/hasPath
[getPath]: https://github.com/nodef/extra-map/wiki/getPath
[removePath$]: https://github.com/nodef/extra-map/wiki/removePath$
