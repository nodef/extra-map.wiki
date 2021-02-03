Keeps entries which pass a test.
[:package:](https://www.npmjs.com/package/@extra-map/filter-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/filter-update)
[:vhs:](https://asciinema.org/a/339001)
[:moon:](https://www.npmjs.com/package/@extra-map/filter-update.min)
[:scroll:](https://unpkg.com/@extra-map/filter-update/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [filter], [filter$].<br>
> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

<br>

```javascript
map.filter$(x, ft);
// x:  an map (updated)
// ft: test function (v, k, x)
// → x
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4], ["e", 5]]);
map.filter$(x, v => v % 2 === 1);
// Map(3) { "a" => 1, "c" => 3, "e" => 5 }

x;
// Map(3) { "a" => 1, "c" => 3, "e" => 5 }

var x = new Map([["a", 1], ["b", 2], ["c", 3], ["d", 4], ["e", 5]]);
map.filter$(x, v => v % 2 === 0);
// Map(2) { "b" => 2, "d" => 4 }
```

[filter]: https://github.com/nodef/extra-map/wiki/filter
[filter$]: https://github.com/nodef/extra-map/wiki/filter$
[map]: https://github.com/nodef/extra-map/wiki/map
[reduce]: https://github.com/nodef/extra-map/wiki/reduce
[filterAt]: https://github.com/nodef/extra-map/wiki/filterAt
[reject]: https://github.com/nodef/extra-map/wiki/reject
[rejectAt]: https://github.com/nodef/extra-map/wiki/rejectAt
