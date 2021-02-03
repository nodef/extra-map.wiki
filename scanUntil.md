Finds key of first entry passing a test.
[:package:](https://www.npmjs.com/package/@extra-map/scan-until)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/scan-until)
[:vhs:](https://asciinema.org/a/339045)
[:moon:](https://www.npmjs.com/package/@extra-map/scan-until.min)
[:scroll:](https://unpkg.com/@extra-map/scan-until/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [scanWhile], [scanUntil].

<br>

```javascript
map.scanUntil(x, ft);
// x:  a map
// ft: test function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 2]]);
map.scanUntil(x, v => v % 2 === 0);
// "b"                       ^

map.scanUntil(x, v => v % 8 === 0);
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
