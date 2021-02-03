Finds a value passing a test.
[:package:](https://www.npmjs.com/package/@extra-map/find)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/find)
[:vhs:](https://asciinema.org/a/339007)
[:moon:](https://www.npmjs.com/package/@extra-map/find.min)
[:scroll:](https://unpkg.com/@extra-map/find/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [find], [findAll].<br>
> Similar: [find], [search], [searchValue].

<br>

```javascript
map.find(x, ft);
// x:  a map
// ft: test function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4]]);
map.find(x, v => v % 2 === 0);
// 2                             ^

map.find(x, v => v % 8 === 0);
// undefined
```

<br>
<br>


## References

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)
- [Array.find: sugarjs](https://sugarjs.com/docs/#/Array/find)

[find]: https://github.com/nodef/extra-map/wiki/find
[findAll]: https://github.com/nodef/extra-map/wiki/findAll
[search]: https://github.com/nodef/extra-map/wiki/search
[searchValue]: https://github.com/nodef/extra-map/wiki/searchValue
