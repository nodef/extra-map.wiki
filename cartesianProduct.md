Lists cartesian product of maps.
[:package:](https://www.npmjs.com/package/@extra-map/cartesian-product)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/cartesian-product)
[:vhs:](https://asciinema.org/a/338987)
[:moon:](https://www.npmjs.com/package/@extra-map/cartesian-product.min)
[:scroll:](https://unpkg.com/@extra-map/cartesian-product/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Similar: [cartesianProduct], [zip].

<br>

```javascript
map.cartesianProduct(xs, fm);
// xs: maps
// fm: map function (vs, i)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
var y = new Map([["d", 10], ["e", 20]]);
[...map.cartesianProduct([x, y])];
// [
//   Map(2) { "a" => 1, "d" => 10 },
//   Map(2) { "a" => 1, "e" => 20 },
//   Map(2) { "b" => 2, "d" => 10 },
//   Map(2) { "b" => 2, "e" => 20 },
//   Map(2) { "c" => 3, "d" => 10 },
//   Map(2) { "c" => 3, "e" => 20 }
// ]

[...map.cartesianProduct([x, y], a => map.max(a))];
// [
//   [ "d", 10 ],
//   [ "e", 20 ],
//   [ "d", 10 ],
//   [ "e", 20 ],
//   [ "d", 10 ],
//   [ "e", 20 ]
// ]
```

<br>
<br>


## References

- [Data.Set.cartesianProduct: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:cartesianProduct)
- [List-Extra.cartesianProduct: elm](https://package.elm-lang.org/packages/elm-community/list-extra/latest/List-Extra#cartesianProduct)
- [itertools.product: Python](https://docs.python.org/3/library/itertools.html#itertools.product)
- [Guava.Lists: Java](https://guava.dev/releases/23.5-jre/api/docs/com/google/common/collect/Lists.html#cartesianProduct-java.util.List-)
- [fast-cartesian-product: @fisker](https://www.npmjs.com/package/fast-cartesian-product)
- [cartesian-product: @izaakschroeder](https://www.npmjs.com/package/cartesian-product)
- [cartesian: @alexindigo](https://www.npmjs.com/package/cartesian)

[cartesianProduct]: https://github.com/nodef/extra-map/wiki/cartesianProduct
[zip]: https://github.com/nodef/extra-map/wiki/zip
