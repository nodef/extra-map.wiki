Lists all keys. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
map.keys(x);
// x: a map
// --> ...keys
```

```javascript
const map = require('extra-map');

var x = new Map([['A', 1], ['B', 2]]);
[...map.keys(x)];
// [ 'A', 'B' ]

var x = new Map([['A', 1], ['B', 2], ['C', 3]]);
[...map.keys(x)]
// [ 'A', 'B', 'C' ]
```

[:running:]: https://npm.runkit.com/@extra-map/keys
[:vhs:]: https://asciinema.org/a/GxA1KwlTJJdPG20Iq2wHRSNHF
[:package:]: https://www.npmjs.com/package/@extra-map/keys
[:moon:]: https://www.npmjs.com/package/@extra-map/keys.min
