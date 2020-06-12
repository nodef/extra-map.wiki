Updates values based on map function. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [map], [map$].<br>
> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

```javascript
object.map$(x, fn, [ths]);
// x:   an object (updated)
// fn:  map function (v, k, x)
// ths: this argument
// --> x
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
map.map$(x, v => v * 2);
// Map(4) { 'a' => 2, 'b' => 4, 'c' => 6, 'd' => 8 }

x;
// Map(4) { 'a' => 2, 'b' => 4, 'c' => 6, 'd' => 8 }
```

### references

- [Data.List.map: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:map)
- [Array.prototype.map: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [array_map: PHP](https://www.php.net/manual/en/function.array-map.php)
- [Array.map: sugarjs](https://sugarjs.com/docs/#/Array/map)
- [filter-collection: @dimd13](https://www.npmjs.com/package/filter-collection)

[:running:]: https://npm.runkit.com/@extra-map/map-update
[:package:]: https://www.npmjs.com/package/@extra-map/map-update
[:moon:]: https://www.npmjs.com/package/@extra-map/map-update.min
[:ledger:]: https://unpkg.com/@extra-map/map-update/
[map]: https://github.com/nodef/extra-map/wiki/map
[map$]: https://github.com/nodef/extra-map/wiki/map$
[reduce]: https://github.com/nodef/extra-map/wiki/reduce
[filter]: https://github.com/nodef/extra-map/wiki/filter
[filterAt]: https://github.com/nodef/extra-map/wiki/filterAt
[reject]: https://github.com/nodef/extra-map/wiki/reject
[rejectAt]: https://github.com/nodef/extra-map/wiki/rejectAt
[:vhs:]: https://asciinema.org/a/338753
