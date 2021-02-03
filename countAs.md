Counts occurrences of values.
[:package:](https://www.npmjs.com/package/@extra-map/count-as)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/count-as)
[:vhs:](https://asciinema.org/a/338993)
[:moon:](https://www.npmjs.com/package/@extra-map/count-as.min)
[:scroll:](https://unpkg.com/@extra-map/count-as/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [count], [countAs].

<br>

```javascript
map.countAs(x, fm);
// x:  a map
// fm: map function (v, k, x)
// → Map {value => count}
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 1], ["c", 2], ["d", 2], ["e", 4]]);
map.countAs(x);
// Map(3) { 1 => 2, 2 => 2, 4 => 1 }

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4]]);
map.countAs(x, v => v % 2);
// Map(2) { 1 => 2, 0 => 2 }
```

<br>
<br>


## References

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[count]: https://github.com/nodef/extra-map/wiki/count
[countAs]: https://github.com/nodef/extra-map/wiki/countAs
