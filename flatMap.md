Flattens nested object, using map function. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [flat], [flatMap].

```javascript
object.flatMap(x, [fn], [ths]);
// x:   a nested object
// fn:  map function (v, k, x)
// ths: this argument
```

```javascript
const map = require('extra-map');

var x = new Map([
  ['ab', new Map([
    ['a', 1],
    ['b', 2]
  ])],
  ['cde', new Map([
    ['c', 3],
    ['de', new Map([
      ['d', 4],
      ['e', new Map([
        ['e', 5]
      ])]
    ])]
  ])]
]);
map.flatMap(x);
// Map(4) {
//   'a' => 1,
//   'b' => 2,
//   'c' => 3,
//   'de' => Map(2) { 'd' => 4, 'e' => Map(1) { 'e' => 5 } }
// }

map.flatMap(x, v => map.flat(v, 1));
// Map(5) {
//   'a' => 1,
//   'b' => 2,
//   'c' => 3,
//   'd' => 4,
//   'e' => Map(1) { 'e' => 5 }
// }

map.flatMap(x, v => map.flat(v));
// Map(5) { 'a' => 1, 'b' => 2, 'c' => 3, 'd' => 4, 'e' => 5 }
```

### references

- [Array.prototype.flat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
- [_.flatten: lodash](https://lodash.com/docs/#flatten)
- [_.flattenDeep: lodash](https://lodash.com/docs/4.17.15#flattenDeep)
- [_.flattenDepth: lodash](https://lodash.com/docs/4.17.15#flattenDepth)
- [Array.flatten: sugarjs](https://sugarjs.com/docs/#/Array/flatten)

[:running:]: https://npm.runkit.com/@extra-map/flat-map
[:package:]: https://www.npmjs.com/package/@extra-map/flat-map
[:moon:]: https://www.npmjs.com/package/@extra-map/flat-map.min
[:ledger:]: https://unpkg.com/@extra-map/flat-map/
[flat]: https://github.com/nodef/extra-map/wiki/flat
[flatMap]: https://github.com/nodef/extra-map/wiki/flatMap
[:vhs:]: https://asciinema.org/a/338732
