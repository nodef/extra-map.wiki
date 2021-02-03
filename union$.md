Gives entries present in any map.
[:package:](https://www.npmjs.com/package/@extra-map/union-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/union-update)
[:vhs:](https://asciinema.org/a/339065)
[:moon:](https://www.npmjs.com/package/@extra-map/union-update.min)
[:scroll:](https://unpkg.com/@extra-map/union-update/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [union], [union$].<br>
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
map.union$(x, y, [fc]);
// x:  a map (updated)
// y:  another map
// fc: combine function (a, b)
// → x
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
var y = new Map([["b", 20], ["c", 30], ["d", 40]]);
map.union$(x, y);
// Map(4) { "a" => 1, "b" => 2, "c" => 3, "d" => 40 }

x;
// Map(4) { "a" => 1, "b" => 2, "c" => 3, "d" => 40 }

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
map.union$(x, y, (a, b) => b);
// Map(4) { "a" => 1, "b" => 20, "c" => 30, "d" => 40 }
```

<br>
<br>


## References

- [Data.Set.union: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [Set.union: Python](https://www.programiz.com/python-programming/methods/set/union)
- [_.union: lodash](https://lodash.com/docs/4.17.15#union)
- [_.unionBy: lodash](https://lodash.com/docs/4.17.15#unionBy)
- [_.unionWith: lodash](https://lodash.com/docs/4.17.15#unionWith)
- [Array.union: sugarjs](https://sugarjs.com/docs/#/Array/union)

[union]: https://github.com/nodef/extra-map/wiki/union
[union$]: https://github.com/nodef/extra-map/wiki/union$
[intersection]: https://github.com/nodef/extra-map/wiki/intersection
[difference]: https://github.com/nodef/extra-map/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-map/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-map/wiki/isDisjoint
