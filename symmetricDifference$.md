Gives entries not present in both maps.
[:package:](https://www.npmjs.com/package/@extra-map/symmetric-difference-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/symmetric-difference-update)
[:vhs:](https://asciinema.org/a/340664)
[:moon:](https://www.npmjs.com/package/@extra-map/symmetric-difference-update.min)
[:scroll:](https://unpkg.com/@extra-map/symmetric-difference-update/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [symmetricDifference], [symmetricDifference$].<br>
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
map.symmetricDifference$(x, y);
// x: a map (updated)
// y: another map
// → x
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4]]);
var y = new Map([["c", 30], ["d", 40], ["e", 50], ["f", 60]]);
map.symmetricDifference$(x, y);
// Map(4) { "a" => 1, "b" => 2, "e" => 50, "f" => 60 }

x;
// Map(4) { "a" => 1, "b" => 2, "e" => 50, "f" => 60 }

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4]]);
var y = new Map([["d", 40], ["e", 50], ["f", 60]]);
map.symmetricDifference$(x, y);
// Map(5) { "a" => 1, "b" => 2, "c" => 3, "e" => 50, "f" => 60 }
```

<br>
<br>


## References

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)
- [_.difference: lodash](https://lodash.com/docs/4.17.15#difference)
- [_.differenceBy: lodash](https://lodash.com/docs/4.17.15#differenceBy)
- [_.differenceWith: lodash](https://lodash.com/docs/4.17.15#differenceWith)
- [Array.remove: sugarjs](https://sugarjs.com/docs/#/Array/remove)

[union]: https://github.com/nodef/extra-map/wiki/union
[intersection]: https://github.com/nodef/extra-map/wiki/intersection
[difference]: https://github.com/nodef/extra-map/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-map/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-map/wiki/isDisjoint
[symmetricDifference$]: https://github.com/nodef/extra-map/wiki/symmetricDifference$
