Checks if value is map.
[:package:](https://www.npmjs.com/package/@extra-map/is)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-map)
[:running:](https://npm.runkit.com/@extra-map/is)
[:vhs:](https://asciinema.org/a/339019)
[:moon:](https://www.npmjs.com/package/@extra-map/is.min)
[:scroll:](https://unpkg.com/@extra-map/is/)
[:newspaper:](https://nodef.github.io/extra-map/)
[:blue_book:](https://github.com/nodef/extra-map/wiki/)

<br>

```javascript
map.is(v);
// v: value
```

```javascript
const map = require("extra-map");

map.is(new Map([["a", 1], ["b", 2]]));
// true

map.is(new Map());
// true

map.is(1);
// false
```

<br>
<br>


## References

- [Array.isArray: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
- [Array.isArray: sugarjs](https://sugarjs.com/docs/#/ES5/Array/isArray)
