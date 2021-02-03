Finds key with given value.
[:package:](https://www.npmjs.com/package/@extra-map/search-value)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/search-value)
[:vhs:](https://asciinema.org/a/339049)
[:moon:](https://www.npmjs.com/package/@extra-map/search-value.min)
[:scroll:](https://unpkg.com/@extra-map/search-value/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [searchValue], [searchValueAll].<br>
> Similar: [search], [searchValue].

<br>

```javascript
map.searchValue(x, v, [fc], [fm]);
// x:  a map
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", -2], ["c", 3], ["d", 2], ["e", 5]]);
map.searchValue(x, 2);
// "d"                                            ^

map.searchValue(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// "b"                       ^

map.searchValue(x, 2, null, v => Math.abs(v));
// "b"                       ^
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[searchValue]: https://github.com/nodef/extra-map/wiki/searchValue
[searchValueAll]: https://github.com/nodef/extra-map/wiki/searchValueAll
[search]: https://github.com/nodef/extra-map/wiki/search
