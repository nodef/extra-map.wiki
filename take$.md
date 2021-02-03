Keeps first n entries only. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [take], [take$].<br>
> Similar: [take], [drop].

<br>

```javascript
map.take$(x, [n]);
// x: a map (updated)
// n: number of entries (1)
// --> x
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4]]);
map.take$(x, 2);
// Map(2) { "a" => 1, "b" => 2 }

x;
// Map(2) { "a" => 1, "b" => 2 }

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4]]);
map.take$(x, 3);
// Map(3) { "a" => 1, "b" => 2, "c" => 3 }
```

<br>
<br>


## References

- [Data.List.take: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:take)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.take: lodash](https://lodash.com/docs/4.17.15#take)
- [Array.to: sugarjs](https://sugarjs.com/docs/#/Array/to)

[:running:]: https://npm.runkit.com/@extra-map/take-update
[:package:]: https://www.npmjs.com/package/@extra-map/take-update
[:moon:]: https://www.npmjs.com/package/@extra-map/take-update.min
[:ledger:]: https://unpkg.com/@extra-map/take-update/
[take]: https://github.com/nodef/extra-map/wiki/take
[take$]: https://github.com/nodef/extra-map/wiki/take$
[drop]: https://github.com/nodef/extra-map/wiki/drop
[:vhs:]: https://asciinema.org/a/339063
