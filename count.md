Counts values which satisfy a test.
[:package:](https://www.npmjs.com/package/@extra-map/count)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/count)
[:vhs:](https://asciinema.org/a/338992)
[:moon:](https://www.npmjs.com/package/@extra-map/count.min)
[:scroll:](https://unpkg.com/@extra-map/count/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [count], [countAs].

<br>

```javascript
map.count(x, fn);
// x:  a map
// fn: test function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 1], ["c", 2], ["d", 2], ["e", 4]]);
map.count(x, v => v % 2 === 1);
// 2

map.count(x, v => v % 2 === 0);
// 3
```

<br>
<br>


## References

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [Array.count: sugarjs](https://sugarjs.com/docs/#/Array/count)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[count]: https://github.com/nodef/extra-map/wiki/count
[countAs]: https://github.com/nodef/extra-map/wiki/countAs
