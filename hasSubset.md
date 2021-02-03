Checks if map has a subset.
[:package:](https://www.npmjs.com/package/@extra-map/has-subset)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/has-subset)
[:vhs:](https://asciinema.org/a/343626)
[:moon:](https://www.npmjs.com/package/@extra-map/has-subset.min)
[:scroll:](https://unpkg.com/@extra-map/has-subset/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [subset], [subsets], [hasSubset].

<br>

```javascript
map.hasSubset(x, y, [fc], [fm]);
// x:  a map
// y:  subset?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4]]);
var y = new Map([["b", 2], ["d", 4]]);
map.hasSubset(x, y);
// true

var y = new Map([["b", -2], ["d", -4]]);
map.hasSubset(x, y);
// false

map.hasSubset(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// true

map.hasSubset(x, y, null, v => Math.abs(v));
// true
```

<br>
<br>


## References

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[has]: https://github.com/nodef/extra-map/wiki/has
[hasValue]: https://github.com/nodef/extra-map/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-map/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-map/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-map/wiki/hasPath
[subset]: https://github.com/nodef/extra-map/wiki/subset
[subsets]: https://github.com/nodef/extra-map/wiki/subsets
