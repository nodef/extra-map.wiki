Creates map from lists.
[:package:](https://www.npmjs.com/package/@extra-map/from-lists)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/from-lists)
[:vhs:](https://asciinema.org/a/339013)
[:moon:](https://www.npmjs.com/package/@extra-map/from-lists.min)
[:scroll:](https://unpkg.com/@extra-map/from-lists/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [from], [from$], [fromLists], [fromValues].

<br>

```javascript
map.fromLists(ls);
// ls: lists, i.e. [keys, values]
```

```javascript
const map = require("extra-map");

var ls = [["a", "b", "c"], [1, 2, 3]];
map.fromLists(ls);
// Map(3) { "a" => 1, "b" => 2, "c" => 3 }
```

<br>
<br>


## References

- [Array.prototype.from: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)

[from]: https://github.com/nodef/extra-map/wiki/from
[fromLists]: https://github.com/nodef/extra-map/wiki/fromLists
[from$]: https://github.com/nodef/extra-map/wiki/from$
[fromValues]: https://github.com/nodef/extra-map/wiki/fromValues
