Lists all entries. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.entries(x);
// x: a map
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2]]);
[...map.entries(x)];
// [ [ 'A', 1 ], [ 'B', 2 ] ]

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
[...map.entries(x)]
// [ [ 'A', 1 ], [ 'B', 2 ], [ 'C', 3 ] ]
```

[:running:]: https://npm.runkit.com/@extra-map/entries
[:vhs:]: https://asciinema.org/a/FDGBDJUrTvVOFFbmlWXkWO3k8
[:package:]: https://www.npmjs.com/package/@extra-map/entries
[:moon:]: https://www.npmjs.com/package/@extra-map/entries.min
