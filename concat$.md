Appends entries from maps, preferring last.
[:package:](https://www.npmjs.com/package/@extra-map/concat-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/concat-update)
[:vhs:](https://asciinema.org/a/338990)
[:moon:](https://www.npmjs.com/package/@extra-map/concat-update.min)
[:scroll:](https://unpkg.com/@extra-map/concat-update/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [concat], [concat$].

<br>

```javascript
map.concat$(x, ...ys);
// x:  a maps (updated)
// ys: other maps
// → x
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2]]);
var y = new Map([["c", 3], ["d", 4]]);
map.concat$(x, y);
// Map(4) { "a" => 1, "b" => 2, "c" => 3, "d" => 4 }

x;
// Map(4) { "a" => 1, "b" => 2, "c" => 3, "d" => 4 }

var x = new Map([["a", 1], ["b", 2]]);
var z = new Map([["d", 40], ["e", 50]]);
map.concat$(x, y, z);
// Map(5) { "a" => 1, "b" => 2, "c" => 3, "d" => 40, "e" => 50 }
```

<br>
<br>


## References

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [Array.add: sugarjs](https://sugarjs.com/docs/#/Array/add)

[concat]: https://github.com/nodef/extra-map/wiki/concat
[concat$]: https://github.com/nodef/extra-map/wiki/concat$
