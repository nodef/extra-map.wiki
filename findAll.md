Finds values of entries passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [find], [findAll].<br>
> Similar: [find], [search], [searchValue].

```javascript
object.findAll(x, fn, [ths]);
// x:   an object
// fn:  test function (v, k, x)
// ths: this argument
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
map.findAll(x, v => v % 2 === 0);
// [ 2, 4 ]                      ^                   ^

map.findAll(x, v => v % 8 === 0);
// []
```

### references

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)
- [Array.find: sugarjs](https://sugarjs.com/docs/#/Array/find)

[:running:]: https://npm.runkit.com/@extra-map/find-all
[:package:]: https://www.npmjs.com/package/@extra-map/find-all
[:moon:]: https://www.npmjs.com/package/@extra-map/find-all.min
[:ledger:]: https://unpkg.com/@extra-map/find-all/
[find]: https://github.com/nodef/extra-map/wiki/find
[findAll]: https://github.com/nodef/extra-map/wiki/findAll
[search]: https://github.com/nodef/extra-map/wiki/search
[searchValue]: https://github.com/nodef/extra-map/wiki/searchValue
[:vhs:]: https://asciinema.org/a/338730
