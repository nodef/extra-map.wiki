Searches a value throughout. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.searchAll(x, v, [fn]);
// x:  a map
// v:  search value
// fn: compare function (a, b)
// --> keys of value
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
map.searchAll(x, 3);
// [ 'C' ]

map.searchAll(x, 3, (a, b) => a % 2 - b % 2);
// [ 'A', 'C' ]
```

[:running:]: https://npm.runkit.com/@extra-map/search-all
[:vhs:]: https://asciinema.org/a/msP2udE6GRGwgAna6QqCR5Q6S
[:package:]: https://www.npmjs.com/package/@extra-map/search-all
[:moon:]: https://www.npmjs.com/package/@extra-map/search-all.min
