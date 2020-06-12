Counts occurrences of values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [count], [countAs].

```javascript
object.countAs(x, fn, [ths]);
// x:   an object
// fn:  map function (v, k, x)
// ths: this argument
// --> Map {value => count}
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 1], ['c', 2], ['d', 2], ['e', 4]]);
map.countAs(x);
// Map(3) { 1 => 2, 2 => 2, 4 => 1 }

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
map.countAs(x, v => v % 2);
// Map(2) { 1 => 2, 0 => 2 }
```

### references

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[:running:]: https://npm.runkit.com/@extra-map/count-as
[:package:]: https://www.npmjs.com/package/@extra-map/count-as
[:moon:]: https://www.npmjs.com/package/@extra-map/count-as.min
[:ledger:]: https://unpkg.com/@extra-map/count-as/
[count]: https://github.com/nodef/extra-map/wiki/count
[countAs]: https://github.com/nodef/extra-map/wiki/countAs
[:vhs:]: https://asciinema.org/a/338718
