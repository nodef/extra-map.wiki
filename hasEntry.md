Checks if map has an entry.
[:package:](https://www.npmjs.com/package/@extra-map/has-entry)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/has-entry)
[:vhs:](https://asciinema.org/a/343625)
[:moon:](https://www.npmjs.com/package/@extra-map/has-entry.min)
[:scroll:](https://unpkg.com/@extra-map/has-entry/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [entry], [entries], [hasEntry].

<br>

```javascript
map.hasEntry(x, e, [fc], [fm]);
// x:  a map
// e:  entry?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", -3]]);
map.hasEntry(x, ["c", 3]);
// false

map.hasEntry(x, ["c", 3], (a, b) => Math.abs(a) - Math.abs(b));
// true

map.hasEntry(x, ["c", 3], null, v => Math.abs(v));
// true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[has]: https://github.com/nodef/extra-map/wiki/has
[hasValue]: https://github.com/nodef/extra-map/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-map/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-map/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-map/wiki/hasPath
[entry]: https://github.com/nodef/extra-map/wiki/entry
[entries]: https://github.com/nodef/extra-map/wiki/entries
