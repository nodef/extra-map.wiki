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
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4], ['e', 5]]);
map.filter$(x, v => v % 2 === 1);
// Map(3) { 'a' => 1, 'c' => 3, 'e' => 5 }

x;
// Map(3) { 'a' => 1, 'c' => 3, 'e' => 5 }

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4], ['e', 5]]);
map.filter$(x, v => v % 2 === 0);
// Map(2) { 'b' => 2, 'd' => 4 }
```

[:running:]: https://npm.runkit.com/@extra-map/filter-update
[:package:]: https://www.npmjs.com/package/@extra-map/filter-update
[:moon:]: https://www.npmjs.com/package/@extra-map/filter-update.min
[:ledger:]: https://unpkg.com/@extra-map/filter-update/
[filter]: https://github.com/nodef/extra-map/wiki/filter
[filter$]: https://github.com/nodef/extra-map/wiki/filter$
[map]: https://github.com/nodef/extra-map/wiki/map
[reduce]: https://github.com/nodef/extra-map/wiki/reduce
[filterAt]: https://github.com/nodef/extra-map/wiki/filterAt
[reject]: https://github.com/nodef/extra-map/wiki/reject
[rejectAt]: https://github.com/nodef/extra-map/wiki/rejectAt
[:vhs:]: https://asciinema.org/a/338725
