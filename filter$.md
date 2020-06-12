Keeps entries which pass a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [filter], [filter$].<br>
> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

```javascript
object.filter$(x, fn, [ths]);
// x:   an object (updated)
// fn:  test function (v, k, x)
// ths: this argument
// --> x
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4, e: 5};
object.filter$(x, v => v % 2 === 1);
// { a: 1, c: 3, e: 5 }

x;
// { a: 1, c: 3, e: 5 }

var x = {a: 1, b: 2, c: 3, d: 4, e: 5};
object.filter$(x, v => v % 2 === 0);
// { b: 2, d: 4 }
```

[:running:]: https://npm.runkit.com/@extra-object/filter-update
[:package:]: https://www.npmjs.com/package/@extra-object/filter-update
[:moon:]: https://www.npmjs.com/package/@extra-object/filter-update.min
[:ledger:]: https://unpkg.com/@extra-object/filter-update/
[filter]: https://github.com/nodef/extra-object/wiki/filter
[filter$]: https://github.com/nodef/extra-object/wiki/filter$
[map]: https://github.com/nodef/extra-object/wiki/map
[reduce]: https://github.com/nodef/extra-object/wiki/reduce
[filterAt]: https://github.com/nodef/extra-object/wiki/filterAt
[reject]: https://github.com/nodef/extra-object/wiki/reject
[rejectAt]: https://github.com/nodef/extra-object/wiki/rejectAt
[:vhs:]: https://asciinema.org/a/338725
