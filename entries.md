Lists all key-value pairs.
[:package:](https://www.npmjs.com/package/@extra-map/entries)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/entries)
[:vhs:](https://asciinema.org/a/338998)
[:moon:](https://www.npmjs.com/package/@extra-map/entries.min)
[:scroll:](https://unpkg.com/@extra-map/entries/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Similar: [entry], [entries], [hasEntry].<br>
> Similar: [keys], [values], [entries].

<br>

```javascript
map.entries(x);
// x: a map
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", 3]]);
[...map.entries(x)];
// [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ] ]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)

[keys]: https://github.com/nodef/extra-map/wiki/keys
[values]: https://github.com/nodef/extra-map/wiki/values
[entries]: https://github.com/nodef/extra-map/wiki/entries
[entry]: https://github.com/nodef/extra-map/wiki/entry
[hasEntry]: https://github.com/nodef/extra-map/wiki/hasEntry
