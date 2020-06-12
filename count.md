Counts values which satisfy a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [count], [countAs].

```javascript
object.count(x, fn, [ths]);
// x:   an object
// fn:  test function (v, k, x)
// ths: this argument
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 1], ['c', 2], ['d', 2], ['e', 4]]);
map.count(x, v => v % 2 === 1);
// 2

map.count(x, v => v % 2 === 0);
// 3
```

### references

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [Array.count: sugarjs](https://sugarjs.com/docs/#/Array/count)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[:running:]: https://npm.runkit.com/@extra-map/count
[:package:]: https://www.npmjs.com/package/@extra-map/count
[:moon:]: https://www.npmjs.com/package/@extra-map/count.min
[:ledger:]: https://unpkg.com/@extra-map/count/
[count]: https://github.com/nodef/extra-map/wiki/count
[countAs]: https://github.com/nodef/extra-map/wiki/countAs
[:vhs:]: https://asciinema.org/a/338717
