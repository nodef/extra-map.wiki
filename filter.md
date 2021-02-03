Keeps entries which pass a test.
[:package:](https://www.npmjs.com/package/@extra-map/filter)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/filter)
[:vhs:](https://asciinema.org/a/339003)
[:moon:](https://www.npmjs.com/package/@extra-map/filter.min)
[:scroll:](https://unpkg.com/@extra-map/filter/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [filter], [filter$].<br>
> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

<br>

```javascript
map.filter(x, ft);
// x:  a map
// ft: test function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4], ["e", 5]]);
map.filter(x, v => v % 2 === 1);
// Map(3) { "a" => 1, "c" => 3, "e" => 5 }

map.filter(x, v => v % 2 === 0);
// Map(2) { "b" => 2, "d" => 4 }
```

<br>
<br>


## References

- [Data.List.filter: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:filter)
- [Array.prototype.filter: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [array_filter: PHP](https://www.php.net/manual/en/function.array-filter.php)
- [_.remove: lodash](https://lodash.com/docs/4.17.15#remove)
- [_.without: lodash](https://lodash.com/docs/4.17.15#without)
- [_.compact: lodash](https://lodash.com/docs/4.17.15#compact)
- [_.pull: lodash](https://lodash.com/docs/4.17.15#pull)
- [_.pullAll: lodash](https://lodash.com/docs/4.17.15#pullAll)
- [_.pullAllBy: lodash](https://lodash.com/docs/4.17.15#pullAllBy)
- [_.pullAllWith: lodash](https://lodash.com/docs/4.17.15#pullAllWith)
- [Array.filter: sugarjs](https://sugarjs.com/docs/#/Array/filter)
- [Array.exclude: sugarjs](https://sugarjs.com/docs/#/Array/exclude)
- [Array.compact: sugarjs](https://sugarjs.com/docs/#/Array/compact)
- [array-tools.where: @75lb](https://www.npmjs.com/package/array-tools)

[filter]: https://github.com/nodef/extra-map/wiki/filter
[filter$]: https://github.com/nodef/extra-map/wiki/filter$
[map]: https://github.com/nodef/extra-map/wiki/map
[reduce]: https://github.com/nodef/extra-map/wiki/reduce
[filterAt]: https://github.com/nodef/extra-map/wiki/filterAt
[reject]: https://github.com/nodef/extra-map/wiki/reject
[rejectAt]: https://github.com/nodef/extra-map/wiki/rejectAt
