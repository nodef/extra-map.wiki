Checks if map has a key.
[:package:](https://www.npmjs.com/package/@extra-map/has)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/has)
[:vhs:](https://asciinema.org/a/343624)
[:moon:](https://www.npmjs.com/package/@extra-map/has.min)
[:scroll:](https://unpkg.com/@extra-map/has/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [key], [keys], [has].

<br>

```javascript
map.has(x, k);
// x: a map
// k: key?
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 1], ["b", 2], ["c", -3]]);
map.has(x, "d");
// false

map.has(x, "c");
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
[key]: https://github.com/nodef/extra-map/wiki/key
[keys]: https://github.com/nodef/extra-map/wiki/keys
