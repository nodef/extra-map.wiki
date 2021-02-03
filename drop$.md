Removes first n entries.
[:package:](https://www.npmjs.com/package/@extra-map/drop-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/drop-update)
[:vhs:](https://asciinema.org/a/338996)
[:moon:](https://www.npmjs.com/package/@extra-map/drop-update.min)
[:scroll:](https://unpkg.com/@extra-map/drop-update/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [drop], [drop$].<br>
> Similar: [take], [drop].

<br>

```javascript
map.drop$(x, [n]);
// x: a map (updated)
// n: number of entries (1)
// → x
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4], ["e", 5]]);
map.drop$(x, 2);
// Map(3) { "c" => 3, "d" => 4, "e" => 5 }

x;
// Map(3) { "c" => 3, "d" => 4, "e" => 5 }

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4], ["e", 5]]);
map.drop$(x, 3);
// Map(2) { "d" => 4, "e" => 5 }
```

<br>
<br>


## References

- [Data.List.drop: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:drop)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.drop: lodash](https://lodash.com/docs/4.17.15#drop)

[drop]: https://github.com/nodef/extra-map/wiki/drop
[drop$]: https://github.com/nodef/extra-map/wiki/drop$
[take]: https://github.com/nodef/extra-map/wiki/take
