Gets value at key.
[:package:](https://www.npmjs.com/package/@extra-map/get)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/get)
[:vhs:](https://asciinema.org/a/339014)
[:moon:](https://www.npmjs.com/package/@extra-map/get.min)
[:scroll:](https://unpkg.com/@extra-map/get/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

> Similar: [get], [set], [remove].

<br>

```javascript
map.get(x, k);
// x: a map
// k: key
```

```javascript
const map = require("extra-map");

var x = new Map([["a", 2], ["b", 4], ["c", 6], ["d", 8]]);
map.get(x, "b");
// 4

map.get(x, "d");
// 8
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[get]: https://github.com/nodef/extra-map/wiki/get
[set]: https://github.com/nodef/extra-map/wiki/set
[remove]: https://github.com/nodef/extra-map/wiki/remove
