Breaks map into chunks of given size.
[:package:](https://www.npmjs.com/package/@extra-map/chunk)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/chunk)
[:vhs:](https://asciinema.org/a/338988)
[:moon:](https://www.npmjs.com/package/@extra-map/chunk.min)
[:scroll:](https://unpkg.com/@extra-map/chunk/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

<br>

```javascript
map.chunk(x, [n], [s]);
// x: a map
// n: chunk size (1)
// s: chunk step (n)
```

```javascript
const map = require("extra-map");

var x = new Map([
  ["a", 1], ["b", 2], ["c", 3], ["d", 4],
  ["e", 5], ["f", 6], ["g", 7], ["h", 8]
]);
map.chunk(x, 3);
// [
//   Map(3) { "a" => 1, "b" => 2, "c" => 3 },
//   Map(3) { "d" => 4, "e" => 5, "f" => 6 },
//   Map(2) { "g" => 7, "h" => 8 }
// ]

map.chunk(x, 2, 3);
// [
//   Map(2) { "a" => 1, "b" => 2 },
//   Map(2) { "d" => 4, "e" => 5 },
//   Map(2) { "g" => 7, "h" => 8 }
// ]

map.chunk(x, 4, 3);
// [
//   Map(4) { "a" => 1, "b" => 2, "c" => 3, "d" => 4 },
//   Map(4) { "d" => 4, "e" => 5, "f" => 6, "g" => 7 },
//   Map(2) { "g" => 7, "h" => 8 }
// ]
```

<br>
<br>


## References

- [List-Extra.groupsOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#groupsOf)
- [iterable_chunk: PHP](https://www.php.net/manual/en/function.iterable-chunk.php)
- [array_chunk: PHP](https://www.php.net/manual/en/function.array-chunk.php)
- [str_split: PHP](https://www.php.net/manual/en/function.str-split.php)
- [numpy.split: Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.split.html)
- [_.chunk: lodash](https://lodash.com/docs/4.17.15#chunk)
- [Array.inGroupsOf: sugarjs](https://sugarjs.com/docs/#/Array/inGroupsOf)
- [Array.inGroups: sugarjs](https://sugarjs.com/docs/#/Array/inGroups)
- [even-chunks: @addaleax](https://www.npmjs.com/package/even-chunks)
- [chunk: @ryancole](https://www.npmjs.com/package/chunk)
- [iterable.chunk: @zhiyelee](https://www.npmjs.com/package/iterable.chunk)
- [chunk-iterable: @haio](https://www.npmjs.com/package/chunk-iterable)
