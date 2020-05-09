Breaks map into chunks of given size. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.chunk(x, [n]);
// x: a map
// n: chunk size (1)
```

```javascript
const map = require('extra-map');

var x = new Map([
  ['A', 65], ['B', 66], ['C', 67], ['D', 68],
  ['E', 65]
]);
map.chunk(x, 2);
// [
//   Map(2) { 'A' => 65, 'B' => 66 },
//   Map(2) { 'C' => 67, 'D' => 68 },
//   Map(1) { 'E' => 65 }
// ]

map.chunk(x, 3);
// [
//   Map(3) { 'A' => 65, 'B' => 66, 'C' => 67 },
//   Map(2) { 'D' => 68, 'E' => 65 }
// ]
```

### references

- [_.chunk: lodash](https://lodash.com/docs/4.17.15#chunk)
- [even-chunks: @addaleax](https://www.npmjs.com/package/even-chunks)
- [chunk: @ryancole](https://www.npmjs.com/package/chunk)
- [array.chunk: @zhiyelee](https://www.npmjs.com/package/array.chunk)
- [chunk-array: @haio](https://www.npmjs.com/package/chunk-array)
- [array_chunk: PHP](https://www.php.net/manual/en/function.array-chunk.php)
- [List-Extra.groupsOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#groupsOf)

[:running:]: https://npm.runkit.com/@extra-map/chunk
[:vhs:]: https://asciinema.org/a/0NAUAdD8Cx6IeNhBkg1leA2VL
[:package:]: https://www.npmjs.com/package/@extra-map/chunk
[:moon:]: https://www.npmjs.com/package/@extra-map/chunk.min
