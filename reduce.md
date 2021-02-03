Reduces values to a single value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

<br>

```javascript
map.reduce(x, fr, [acc]);
// x:   a map
// fr:  reduce function (acc, v, k, x)
// acc: initial value
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4]]);
map.reduce(x, (acc, v) => acc+v);
// 10

map.reduce(x, (acc, v) => acc+v, 100);
// 110
```

<br>
<br>


## References

- [Data.List.reduce: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:reduce)
- [Array.prototype.reduce: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [iterable_reduce: PHP](https://www.php.net/manual/en/function.iterable-reduce.php)
- [Array.reduce: sugarjs](https://sugarjs.com/docs/#/ES5/Array/reduce)

[:running:]: https://npm.runkit.com/@extra-map/reduce
[:package:]: https://www.npmjs.com/package/@extra-map/reduce
[:moon:]: https://www.npmjs.com/package/@extra-map/reduce.min
[:ledger:]: https://unpkg.com/@extra-map/reduce/
[map]: https://github.com/nodef/extra-map/wiki/map
[reduce]: https://github.com/nodef/extra-map/wiki/reduce
[filter]: https://github.com/nodef/extra-map/wiki/filter
[filterAt]: https://github.com/nodef/extra-map/wiki/filterAt
[reject]: https://github.com/nodef/extra-map/wiki/reject
[rejectAt]: https://github.com/nodef/extra-map/wiki/rejectAt
[:vhs:]: https://asciinema.org/a/339038
