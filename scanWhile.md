Finds key of first entry not passing a test.
[:package:](https://www.npmjs.com/package/@extra-map/scan-while)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/scan-while)
[:vhs:](https://asciinema.org/a/339046)
[:moon:](https://www.npmjs.com/package/@extra-map/scan-while.min)
[:scroll:](https://unpkg.com/@extra-map/scan-while/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [scanWhile], [scanUntil].

<br>

```javascript
map.scanWhile(x, ft);
// x:  a map
// ft: test function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 2]]);
map.scanWhile(x, v => v % 2 !== 0);
// "b"                       ^

map.scanWhile(x, v => v % 8 !== 0);
// undefined
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[scanWhile]: https://github.com/nodef/extra-map/wiki/scanWhile
[scanUntil]: https://github.com/nodef/extra-map/wiki/scanUntil
