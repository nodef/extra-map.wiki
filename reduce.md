Reduces values to a single value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

```javascript
object.reduce(x, fn, [acc]);
// x:   an object
// fn:  reduce function (acc, v, k, x)
// acc: initial value
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
object.reduce(x, (acc, v) => acc+v);
// 10

object.reduce(x, (acc, v) => acc+v, 100);
// 110
```

### references

- [Data.List.reduce: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:reduce)
- [Array.prototype.reduce: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [iterable_reduce: PHP](https://www.php.net/manual/en/function.iterable-reduce.php)
- [Array.reduce: sugarjs](https://sugarjs.com/docs/#/ES5/Array/reduce)

[:running:]: https://npm.runkit.com/@extra-object/reduce
[:package:]: https://www.npmjs.com/package/@extra-object/reduce
[:moon:]: https://www.npmjs.com/package/@extra-object/reduce.min
[:ledger:]: https://unpkg.com/@extra-object/reduce/
[map]: https://github.com/nodef/extra-object/wiki/map
[reduce]: https://github.com/nodef/extra-object/wiki/reduce
[filter]: https://github.com/nodef/extra-object/wiki/filter
[filterAt]: https://github.com/nodef/extra-object/wiki/filterAt
[reject]: https://github.com/nodef/extra-object/wiki/reject
[rejectAt]: https://github.com/nodef/extra-object/wiki/rejectAt
[:vhs:]: https://asciinema.org/a/338760
