Flattens nested map, using map function.
[:package:](https://www.npmjs.com/package/@extra-map/flat-map)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/flat-map)
[:vhs:](https://asciinema.org/a/339010)
[:moon:](https://www.npmjs.com/package/@extra-map/flat-map.min)
[:scroll:](https://unpkg.com/@extra-map/flat-map/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [flat], [flatMap].

<br>

```javascript
map.flatMap(x, [fm], [ft]);
// x:  a nested map
// fm: map function (v, k, x)
// ft: test function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([
  ["ab", new Map([
    ["a", 1],
    ["b", 2]
  ])],
  ["cde", new Map([
    ["c", 3],
    ["de", new Map([
      ["d", 4],
      ["e", new Map([
        ["e", 5]
      ])]
    ])]
  ])]
]);
map.flatMap(x);
// Map(4) {
//   "a" => 1,
//   "b" => 2,
//   "c" => 3,
//   "de" => Map(2) { "d" => 4, "e" => Map(1) { "e" => 5 } }
// }

map.flatMap(x, v => map.flat(v, 1));
// Map(5) {
//   "a" => 1,
//   "b" => 2,
//   "c" => 3,
//   "d" => 4,
//   "e" => Map(1) { "e" => 5 }
// }

map.flatMap(x, v => map.flat(v));
// Map(5) { "a" => 1, "b" => 2, "c" => 3, "d" => 4, "e" => 5 }
```

<br>
<br>


## References

- [Array.prototype.flat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
- [_.flatten: lodash](https://lodash.com/docs/#flatten)
- [_.flattenDeep: lodash](https://lodash.com/docs/4.17.15#flattenDeep)
- [_.flattenDepth: lodash](https://lodash.com/docs/4.17.15#flattenDepth)
- [Array.flatten: sugarjs](https://sugarjs.com/docs/#/Array/flatten)

[flat]: https://github.com/nodef/extra-map/wiki/flat
[flatMap]: https://github.com/nodef/extra-map/wiki/flatMap
